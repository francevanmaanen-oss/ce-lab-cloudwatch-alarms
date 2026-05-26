# Test Results

## CPU Alarm Test — PASSED

**Date:** 2026-05-26
**Instance:** i-0dae34299b08759cb

**Stress test command:**
stress --cpu 4 --timeout 900s

**Alarm state output:**
[
    "ALARM",
    "Threshold Crossed: 2 out of the last 2 datapoints [100.0 (26/05/26 09:31:00),
    85.76781082452071 (26/05/26 09:26:00)] were greater than the threshold (80.0)
    (minimum 2 datapoints for OK -> ALARM transition)."
]

**Results:**
- CPU reached 100% during stress test
- Alarm triggered after 2 consecutive evaluation periods above 80%
- SNS email notification received
- Alarm returned to OK after stress test completed (900s)
- OK notification received via email

---

## Alarm States Observed

| Alarm | State After Test |
|-------|-----------------|
| HighCPUUtilization | OK (returned after stress test) |
| CPU-Warning | OK |
| CPU-Critical | Insufficient Data (no data above 90%) |
| HighMemoryUtilization | Insufficient Data (agent not collecting memory) |
| LowDiskSpace | Insufficient Data (agent not collecting disk) |
| HighErrorRate | Insufficient Data (no errors generated) |

---

## Notes
- Memory and disk alarms show INSUFFICIENT_DATA because the CloudWatch Agent
  is not configured to collect system-level metrics in this setup.
  To enable, add "metrics" section to the agent config.
- Error rate alarm requires application to emit logs with level="error"
  and enough volume to exceed the threshold of 10 per 5 minutes.