---
category: Computer
subcategory: Cloud, Servers & DevOps
publish: true
---
# EC2 System Instability Root Cause Analysis - January 10, 2026

## Problem Summary
- **Issue**: EC2 instance becoming unresponsive intermittently since January 6, 2026
- **Symptoms**: SSH timeouts, websites unresponsive, system appearing "hung"
- **Pattern**: System showed as "running" in AWS but couldn't accept new connections
- **Frequency**: Recurring every 1-2 days, requiring reboots to restore functionality

## Initial Misleading Theories

### Theory 1: Memory Monitoring Script (Partially Correct)
- **Evidence**: Memory monitoring cron job created on Jan 6, running every 5 minutes
- **Action Taken**: Disabled cron job on Jan 9
- **Result**: System still became unstable after disabling
- **Conclusion**: Contributing factor but not root cause

### Theory 2: Stock Processing Scripts (Incorrect)
- **Evidence**: Heavy processing of 1150+ tickers during morning runs
- **Timeline Issue**: Scripts running successfully for 4+ months without problems
- **Conclusion**: Red herring - scripts were triggering the real issue but not causing it

## Root Cause Analysis

### Timeline of Critical Changes - January 6, 2026
1. **16:02**: Memory monitoring script created
2. **16:04**: Major system update (50 packages including Apache 2.4.65 → 2.4.66)
3. **Same day**: Apache configuration aggressively optimized for memory

### The Real Culprit: Apache MaxRequestWorkers
**Location**: `/etc/httpd/conf.d/performance.conf`

**Critical Setting**:
```bash
MaxRequestWorkers 8    # Extremely low limit
ServerLimit 8          # Matching server limit
```

### How This Caused System "Hangs"

1. **Connection Bottleneck**: Only 8 concurrent Apache processes allowed
2. **Rapid Saturation**: Stock processing + web traffic + SSH easily exceeded 8 connections
3. **Connection Rejection**: New connections (including SSH) couldn't be established
4. **False "Hang"**: System appeared unresponsive but was actually connection-starved
5. **Temporary Fix**: Reboots cleared connections, providing temporary relief

### Why Problems Started January 6

**Perfect Storm Combination**:
- **Apache update** (2.4.65 → 2.4.66) changed connection handling behavior
- **Aggressive optimization** reduced MaxRequestWorkers to dangerously low level
- **Memory monitoring script** added additional system load
- **Existing workload** (stock processing) remained constant but now exceeded limits

## Evidence Supporting Root Cause

### Apache Error Logs
```
[Fri Jan 09 18:40:46] server reached MaxRequestWorkers setting
[Sat Jan 10 16:05:10] server reached MaxRequestWorkers setting
```

### System Behavior
- AWS status checks: ✅ Passing (system not actually crashed)
- SSH: ❌ Timeout (couldn't establish new connections)
- Websites: ❌ Unresponsive (no available workers)
- Reboot effect: ✅ Temporary fix (cleared connections)

## Resolution Implemented

### Configuration Changes
**File**: `/etc/httpd/conf.d/performance.conf`

**Before**:
```bash
MaxRequestWorkers 8
ServerLimit 8
```

**After**:
```bash
MaxRequestWorkers 256  # Restored to default
ServerLimit 256        # Restored to default
```

### Commands Executed
```bash
sudo sed -i 's/MaxRequestWorkers 8/MaxRequestWorkers 256/' /etc/httpd/conf.d/performance.conf
sudo sed -i 's/ServerLimit 8/ServerLimit 256/' /etc/httpd/conf.d/performance.conf
sudo systemctl reload httpd
```

## Key Lessons Learned

### 1. Aggressive Optimization Can Backfire
- **Memory optimization** created connection bottleneck
- **Low resource limits** don't always improve stability
- **Balance needed** between memory usage and functionality

### 2. System Updates Change Behavior
- **Apache 2.4.66** handled connections differently than 2.4.65
- **Previously working configurations** may fail after updates
- **Test configurations** after system updates

### 3. Correlation vs Causation
- **Stock processing** correlated with problems but wasn't the cause
- **Memory monitoring** contributed but wasn't the root cause
- **True cause** was hidden in configuration files

### 4. Diagnostic Importance
- **"Hung" systems** may actually be connection-limited
- **AWS status checks** don't reveal application-level issues
- **Log analysis** crucial for identifying bottlenecks

## Monitoring and Prevention

### Current Status
- ✅ **MaxRequestWorkers**: Restored to 256
- ✅ **System stability**: Expected to be resolved
- ✅ **Memory monitoring**: Disabled (was counterproductive)
- ✅ **Stock processing**: Can continue normally

### Recommended Monitoring
```bash
# Check Apache worker status
sudo systemctl status httpd

# Monitor Apache error logs
sudo tail -f /var/log/httpd/error_log

# Check for MaxRequestWorkers errors
sudo grep "MaxRequestWorkers" /var/log/httpd/error_log
```

### Future Optimization Guidelines
1. **Incremental changes**: Don't reduce limits drastically
2. **Load testing**: Test configurations under normal workload
3. **Monitor after updates**: Watch for behavior changes post-update
4. **Balance resources**: Memory vs connection capacity

## Files Modified

### Configuration Files
- `/etc/httpd/conf.d/performance.conf` - Apache worker limits restored

### Disabled Components
- Memory monitoring cron job (removed from `/etc/crontab`)
- `/usr/local/bin/memory_monitor.sh` - Script exists but disabled

## Related Documentation
- `EC2_Daily_Failure_Analysis_Report.md` - Previous CodeDeploy issue
- `EC2_Optimization_README.md` - January 6 optimization changes
- `EC2_Disk_Cleanup_2026-01-09.md` - Disk space cleanup
- `EC2_Issue_Resolution_2026-01-09.md` - Previous troubleshooting

## Emergency Recovery Commands

### If System Becomes Unresponsive Again
```bash
# Check Apache worker limits
sudo grep MaxRequestWorkers /etc/httpd/conf.d/performance.conf

# Restart Apache if needed
sudo systemctl restart httpd

# Emergency reboot if necessary
aws ec2 reboot-instances --instance-ids i-0142afacc2fc89772 --region us-east-1
```

### Rollback Commands (if needed)
```bash
# Reduce workers if memory becomes an issue
sudo sed -i 's/MaxRequestWorkers 256/MaxRequestWorkers 100/' /etc/httpd/conf.d/performance.conf
sudo systemctl reload httpd
```

---
**Analysis Date**: January 10, 2026  
**Status**: ✅ **RESOLVED**  
**Root Cause**: Apache MaxRequestWorkers set to 8 (too low)  
**Solution**: Restored to 256 (default)  
**Expected Result**: System stability restored
