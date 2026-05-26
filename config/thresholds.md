# Threshold Decisions and Rationale

## CPU Utilization

| Alarm | Threshold | Rationale |
|-------|-----------|-----------|
| CPU-Warning | 70% | Early warning, time to investigate before impact |
| HighCPUUtilization | 80% | Leaves 20% headroom for burst traffic |
| CPU-Critical | 90% | Immediate action required, performance degrading |

Evaluation periods set to 2 for Warning and Main alarms to avoid false alarms
from temporary spikes. CPU-Critical uses 1 period for fastest response.

## Memory Utilization
Threshold: 85%
Rationale: Node.js applications have variable heap usage. 85% gives room
for normal GC cycles without triggering false alarms, while still
catching genuine memory leaks.

## Disk Space
Threshold: 80%
Rationale: Industry standard. Gives enough time to clean up logs or
expand storage before hitting 100% which would crash the application.

## Error Rate
Threshold: 10 errors per 5 minutes
Rationale: Occasional errors are normal. 10 errors in 5 minutes indicates
a sustained issue worth investigating rather than a one-off event.

## General Approach
1. Observe baseline metrics for several days
2. Identify normal peak values
3. Set threshold 15-20% above normal peak
4. Adjust based on false alarm rate after deployment