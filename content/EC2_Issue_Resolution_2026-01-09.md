---
category: Computer
subcategory: Cloud, Servers & DevOps
publish: true
---
# EC2 Instance Issue Resolution - January 9, 2026

## Problem Summary
- **Issue**: EC2 instance hanging during SSH login (reached splash page but never got Linux prompt)
- **Symptoms**: Websites unresponsive, SSH timeouts, system appeared "hung"
- **Timeline**: Started recently after previous CodeDeploy issue was resolved

## Root Cause Analysis

### Initial Diagnostics
**System State Before Fix**:
- Load average: **28.35** (extremely high for 2-core system)
- Available memory: **35MB** (out of 940MB total)
- Swap usage: **757MB** (out of 1GB)
- Disk usage: **86%** (8.6GB used of 10GB)

### Critical Discovery: Processes Stuck in D State
Multiple processes found in uninterruptible sleep (D state):
```
root       458  kswapd0 (kernel swap daemon) - stuck since Jan 8
root      8743  systemd-udevd - stuck
root      8744  systemd-udevd - stuck  
root      8927  kworker/u4:1 - stuck
```

### Root Cause Identified
**Memory monitoring script** (created during previous optimization) was causing a vicious cycle:

**Script Location**: `/usr/local/bin/memory_monitor.sh`
**Cron Job**: `*/5 * * * * root /usr/local/bin/memory_monitor.sh`

**The Problem**:
1. Script ran every 5 minutes checking memory usage
2. When memory >90%, automatically reloaded Apache
3. In memory-constrained environment, this created more pressure
4. Constant disk I/O on 86% full disk caused kernel processes to get stuck
5. System became increasingly unstable over time

## Resolution Steps

### 1. System Restart
```bash
# Stop instance to clear stuck kernel processes
aws ec2 stop-instances --instance-ids i-0142afacc2fc89772 --region us-east-1

# Wait for full stop, then start
aws ec2 start-instances --instance-ids i-0142afacc2fc89772 --region us-east-1
```

### 2. Disable Problematic Cron Job
```bash
# Remove memory monitoring cron job
sudo sed -i '/memory_monitor.sh/d' /etc/crontab
```

### 3. Verification
**System State After Fix**:
- Load average: **0.24** (normal)
- Available memory: **384MB** (healthy)
- Swap usage: **167MB** (reasonable)
- No processes in D state
- All services active: Apache, MySQL, PHP-FPM, SSH

## Files Modified

### Removed/Disabled
- **Cron job entry**: `*/5 * * * * root /usr/local/bin/memory_monitor.sh` (removed from `/etc/crontab`)

### Files Left Intact (for reference)
- `/usr/local/bin/memory_monitor.sh` - script still exists but disabled
- `/var/log/memory_alerts.log` - historical logs preserved

## Key Lessons Learned

### 1. Monitoring Scripts Can Become the Problem
- Well-intentioned automation can create feedback loops
- Memory-constrained systems are particularly vulnerable
- Auto-remediation should be carefully designed

### 2. D State Processes Indicate I/O Issues
- High load average with low CPU usage = I/O blocking
- Kernel processes stuck in D state = serious system instability
- Disk space pressure (86% full) exacerbates I/O issues

### 3. System Restart Clears Stuck Kernel Processes
- Some kernel-level issues require restart to resolve
- Stop/start is more thorough than reboot for EC2 instances

## Current System Status

### ✅ Resolved Issues
- SSH login works normally
- Websites responsive
- System load normal
- Memory pressure reduced
- No stuck processes

### ⚠️ Remaining Concerns
- **Disk usage still 86%** - should be addressed to prevent future I/O issues
- **t3.micro memory constraints** - consider upgrade to t3.small for better headroom

## Recommended Next Steps

### Immediate (This Week)
1. **Monitor system stability** - ensure no regression
2. **Clean up disk space** - identify and remove unnecessary files
3. **Review other cron jobs** - ensure no similar issues

### Long Term (This Month)
1. **Upgrade to t3.small** - 2GB RAM would eliminate memory constraints
2. **Implement proper monitoring** - CloudWatch alarms instead of local scripts
3. **Disk space management** - log rotation, cleanup policies

## Related Documentation
- `EC2_Daily_Failure_Analysis_Report.md` - Previous CodeDeploy issue resolution
- `EC2_Optimization_README.md` - Contains the problematic memory monitoring script

## Commands for Future Reference

### Check System Health
```bash
# Quick system status
uptime && free -h && df -h /

# Check for stuck processes
ps aux | grep ' D '

# Verify services
systemctl is-active httpd mysqld php-fpm sshd
```

### Emergency Recovery
```bash
# If system becomes unresponsive again
aws ec2 stop-instances --instance-ids i-0142afacc2fc89772 --region us-east-1
aws ec2 start-instances --instance-ids i-0142afacc2fc89772 --region us-east-1
```

---
**Resolution Date**: January 9, 2026  
**Status**: ✅ **RESOLVED**  
**System Stable**: Yes  
**Monitoring Disabled**: Yes
