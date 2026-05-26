# ce-lab-cloudwatch-alarms

A CloudWatch alerting setup for an EC2 instance running a Node.js web application, with SNS email notifications and tiered CPU alarms.

---

## Overview of Alerting Strategy

This setup implements a multi-layered alerting strategy covering:
- **Infrastructure metrics**: CPU utilization (tiered: warning at 70%, critical at 90%)
- **Application metrics**: Error rate from CloudWatch Logs metric filters
- **System metrics**: Memory and disk usage via CloudWatch Agent (CWAgent namespace)

All alarms notify via an SNS topic (`CloudWatchAlerts`) which sends email notifications on both ALARM and OK state transitions.

---

## Alarms Configured

| Alarm Name | Metric | Threshold | Periods | Namespace |
|------------|--------|-----------|---------|-----------|
| HighCPUUtilization | CPUUtilization | > 80% | 2 of 2 | AWS/EC2 |
| CPU-Warning | CPUUtilization | > 70% | 2 of 2 | AWS/EC2 |
| CPU-Critical | CPUUtilization | > 90% | 1 of 1 | AWS/EC2 |
| HighMemoryUtilization | MemoryUtilization | > 85% | 2 of 2 | CWAgent |
| LowDiskSpace | disk_used_percent | > 80% | 1 of 1 | CWAgent |
| HighErrorRate | ErrorCount | > 10 | 1 of 1 | Application |

---

## Threshold Justifications

- **CPU 80%**: Leaves 20% headroom for burst traffic before degradation
- **CPU Warning 70% / Critical 90%**: Tiered alerting allows time to respond before hitting critical levels
- **Memory 85%**: High enough to avoid false alarms from normal JVM/Node.js heap usage
- **Disk 80%**: Standard industry threshold giving time to clean up before running out of space
- **Error rate 10/5min**: Filters out occasional errors while catching sustained error bursts

---

## Testing Methodology

### CPU Alarm Test
Installed and ran `stress` to generate artificial CPU load across all cores for 15 minutes:

```bash
sudo yum install stress -y
stress --cpu 4 --timeout 900s
```

Monitored alarm state in a second terminal:
```bash
aws cloudwatch describe-alarms \
  --alarm-names HighCPUUtilization \
  --query 'MetricAlarms[0].[StateValue, StateReason]'
```

### Results
- CPU spiked to 100%, crossed the 80% threshold
- Alarm transitioned `OK → ALARM` after 2 evaluation periods (~10 minutes)
- SNS email notification received
- Alarm returned to `OK` after stress test completed

---

## Steps to Deploy

### 1. Create SNS Topic
```bash
TOPIC_ARN=$(aws sns create-topic \
  --name CloudWatchAlerts \
  --query 'TopicArn' \
  --output text)

aws sns subscribe \
  --topic-arn $TOPIC_ARN \
  --protocol email \
  --notification-endpoint your-email@example.com
```

### 2. Set Variables
```bash
INSTANCE_ID="i-0dae34299b08759cb"
TOPIC_ARN=$(aws sns list-topics --query 'Topics[0].TopicArn' --output text)
```

### 3. Create CPU Alarm
```bash
aws cloudwatch put-metric-alarm \
  --alarm-name HighCPUUtilization \
  --metric-name CPUUtilization \
  --namespace AWS/EC2 \
  --statistic Average \
  --period 300 \
  --threshold 80 \
  --comparison-operator GreaterThanThreshold \
  --evaluation-periods 2 \
  --dimensions Name=InstanceId,Value=$INSTANCE_ID \
  --alarm-actions $TOPIC_ARN \
  --ok-actions $TOPIC_ARN \
  --treat-missing-data notBreaching
```

### 4. Create Error Rate Alarm
```bash
aws logs put-metric-filter \
  --log-group-name /aws/application/api \
  --filter-name ErrorCount \
  --filter-pattern '{ $.level = "error" }' \
  --metric-transformations \
    metricName=ErrorCount,metricNamespace=Application,metricValue=1

aws cloudwatch put-metric-alarm \
  --alarm-name HighErrorRate \
  --metric-name ErrorCount \
  --namespace Application \
  --statistic Sum \
  --period 300 \
  --threshold 10 \
  --comparison-operator GreaterThanThreshold \
  --evaluation-periods 1 \
  --alarm-actions $TOPIC_ARN
```

### 5. Set Retention Policy
```bash
aws logs put-retention-policy \
  --log-group-name /aws/application/api \
  --retention-in-days 30
```

---

## Reflection Questions

**1. Why use 2 evaluation periods instead of 1?**
Using 2 periods means the metric has to stay above the threshold for 10 consecutive minutes before firing. A single spike — like a momentary CPU burst during a deployment — won't trigger a false alarm. It filters out noise while still catching real sustained problems.

**2. What's the difference between Average, Maximum, and P95?**
Average smooths everything out and can hide short spikes — if CPU hits 100% for 1 minute and is 10% the rest, the average looks fine. Maximum is the opposite extreme and fires on any single spike, making it too noisy. P95 is the best of both: it ignores the top 5% of outliers while still catching patterns that affect most requests, making it ideal for latency alarms.

**3. When should you use OK actions vs just alarm actions?**
Use OK actions when the team needs to know a problem has resolved — for example, to close an incident ticket or stop an on-call escalation. If you only set alarm actions, people keep investigating something that already fixed itself. For low-priority alarms, OK actions can be skipped to reduce notification noise.

**4. How do you determine appropriate thresholds?**
First establish a baseline by watching normal metrics for a few days — note typical CPU, memory, and error rates during peak and off-peak hours. Then set thresholds above the normal peak (e.g. if CPU normally peaks at 60%, set the alarm at 80%). Too low and you get alert fatigue; too high and you miss real problems.

**5. What's the cost of CloudWatch alarms?**
$0.10 per standard alarm per month. With 7 alarms that's $0.70/month — essentially free. High-resolution alarms (sub-minute) cost $0.30 each. The bigger cost driver is usually the metrics and logs ingestion, not the alarms themselves.