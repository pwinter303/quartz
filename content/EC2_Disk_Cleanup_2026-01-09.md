---
category: Computer
subcategory: Cloud, Servers & DevOps
publish: true
---
# EC2 Disk Space Cleanup - January 9, 2026

## Problem Summary
- **Issue**: EC2 instance at 86% disk usage (8.6GB used of 10GB)
- **Risk**: High disk usage contributing to I/O bottlenecks and system instability
- **Context**: Part of broader system performance issues resolved earlier

## Disk Usage Analysis

### Initial State
```
Filesystem      Size  Used Avail Use% Mounted on
/dev/nvme0n1p1   10G  8.6G  1.5G  86% /
```

### Major Space Consumers Identified
1. **Journal logs**: 1009MB (`/var/log/journal/`)
2. **YUM cache**: 531MB (`/var/cache/yum/`)
3. **CodeDeploy logs**: 91MB (`/var/log/aws/codedeploy-agent/`)
4. **Apache logs**: 72MB (`/var/log/httpd/`)
5. **Other system logs**: Various smaller amounts

## Cleanup Actions Performed

### 1. YUM Package Cache Cleanup
- As of 2026-09: This typically frees up 1GB of space
```bash
sudo yum clean all
sudo rm -rf /var/cache/yum
```
**Result**: ~531MB freed

### 2. CodeDeploy Logs Removal
```bash
sudo rm -rf /var/log/aws/codedeploy-agent/*
```
**Result**: ~91MB freed
**Rationale**: CodeDeploy agent was disabled in previous troubleshooting

### 3. Journal Logs Cleanup
```bash
# Keep only last 2 days
sudo journalctl --vacuum-time=2d

# Limit to 100MB max
sudo journalctl --vacuum-size=100M
```
**Result**: ~640MB freed (1009MB → 112MB)

### 4. Permanent Journal Size Limits
Created `/etc/systemd/journald.conf.d/size-limit.conf`:
```ini
[Journal]
SystemMaxUse=100M
MaxRetentionSec=7day
```
**Purpose**: Prevent journal logs from growing uncontrolled

## Results Summary

### Final State
```
Filesystem      Size  Used Avail Use% Mounted on
/dev/nvme0n1p1   10G  7.1G  3.0G  71% /
```

### Cleanup Results
- **Total space freed**: ~1.5GB
- **Disk usage**: 86% → 71% (15% improvement)
- **Available space**: 1.5GB → 3.0GB (doubled)
- **Journal logs**: 1009MB → 112MB (89% reduction)

## Impact on System Performance

### Before Cleanup
- **High I/O pressure** from 86% disk usage
- **Journal logs consuming 1GB** of limited space
- **Risk of I/O bottlenecks** contributing to system instability

### After Cleanup
- **Healthy disk usage** at 71%
- **Doubled available space** (3GB vs 1.5GB)
- **Permanent limits** prevent log growth
- **Reduced I/O pressure** improving system stability

## Preventive Measures Implemented

### 1. Journal Size Management
- **Max size**: 100MB total
- **Retention**: 7 days maximum
- **Auto-cleanup**: Systemd will maintain limits

### 2. Regular Maintenance Commands
```bash
# Check disk usage
df -h /

# Check journal size
sudo journalctl --disk-usage

# Manual cleanup if needed
sudo yum clean all
sudo journalctl --vacuum-time=7d
```

## Recommendations

### Short Term (This Week)
1. **Monitor disk usage** - ensure cleanup holds
2. **Verify journal limits** - check logs don't grow beyond 100MB
3. **Watch system performance** - confirm I/O improvements

### Long Term (This Month)
1. **Set up log rotation** for Apache and other services
2. **Consider EBS volume expansion** if growth continues
3. **Implement automated cleanup** via cron jobs (carefully designed)
4. **Monitor with CloudWatch** for proactive alerts

## Files Modified

### Created
- `/etc/systemd/journald.conf.d/size-limit.conf` - Journal size limits

### Cleaned
- `/var/cache/yum/` - Removed entirely
- `/var/log/aws/codedeploy-agent/` - All logs removed
- `/var/log/journal/` - Reduced from 1009MB to 112MB

## Monitoring Commands

### Check Current Status
```bash
# Overall disk usage
df -h /

# Journal log usage
sudo journalctl --disk-usage

# Largest directories
sudo du -h --max-depth=2 / 2>/dev/null | sort -hr | head -10
```

### Emergency Cleanup (if needed)
```bash
# Clean package cache
sudo yum clean all

# Clean old journal logs
sudo journalctl --vacuum-time=3d

# Check for large log files
sudo find /var/log -type f -size +10M -ls
```

## Related Issues

### Connection to Previous Problems
- **High disk usage** contributed to I/O bottlenecks
- **I/O pressure** caused processes to get stuck in D state
- **System instability** was partially due to resource constraints
- **Memory monitoring script** made situation worse by adding I/O load

### Prevention Strategy
- **Disk usage below 80%** reduces I/O pressure
- **Log size limits** prevent uncontrolled growth
- **Regular maintenance** keeps system healthy

---
**Cleanup Date**: January 9, 2026  
**Status**: ✅ **COMPLETED**  
**Disk Usage**: 71% (was 86%)  
**Space Freed**: 1.5GB  
**Preventive Measures**: Active
