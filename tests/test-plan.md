# Test Plan

## 1. CPU Alarm Test

**Alarm:** HighCPUUtilization
**Method:** stress tool
**Steps:**
1. Install stress: `sudo yum install stress -y`
2. Run: `stress --cpu 4 --timeout 900s`
3. Monitor state: `aws cloudwatch describe-alarms --alarm-names HighCPUUtilization --query 'MetricAlarms[0].StateValue'`
4. Wait 10+ minutes for 2 evaluation periods to complete
5. Verify email notification received
6. Wait for stress test to complete and verify OK notification

**Expected Result:** Alarm transitions OK → ALARM → OK

---

## 2. Error Rate Alarm Test

**Alarm:** HighErrorRate
**Method:** Generate 404/500 errors via curl
**Steps:**
1. Start application: `node server.js`
2. Generate errors: `for i in {1..20}; do curl http://localhost:5000/error & done`
3. Wait 5 minutes
4. Check alarm state: `aws cloudwatch describe-alarms --alarm-names HighErrorRate`

**Expected Result:** Alarm transitions to ALARM if errors match filter pattern

---

## 3. Alarm History Verification

**Steps:**
```bash
aws cloudwatch describe-alarm-history \
  --alarm-name HighCPUUtilization \
  --history-item-type StateUpdate \
  --max-records 10
```

**Expected Result:** Shows full OK → ALARM → OK transition with timestamps