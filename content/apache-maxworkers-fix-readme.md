---
category: Computer
subcategory: Programming & Databases
publish: true
---
# Apache MaxRequestWorkers Issue - Analysis & Resolution

## Problem Summary
EC2 instance (1GB RAM) running Apache with multiple websites became unresponsive via SSH. Apache error logs showed "server reached MaxRequestWorkers setting" errors.

## Root Cause
- **MaxRequestWorkers set to 256** in `/etc/apache2/conf.d/performance.conf`
- **Memory capacity**: 940MB RAM + 1GB swap = 1.9GB total
- **Memory required**: 256 workers × 25MB/worker = ~6.4GB needed
- **Result**: Constant swap usage (138MB observed), system thrashing, SSH unresponsive

## System State Before Fix
```bash
# Memory usage
Mem: 940M total, 511M used (88-94% during peak)
Swap: 1G total, 138M used

# Apache workers
Variable (could spike to 256)

# CPU load
Steady 30-40% (from sar -q)

# Symptoms
- SSH became unresponsive
- Required stop/start of EC2 instance
- MaxRequestWorkers errors in logs
```

## Diagnostic Commands Used

### Check OOM Killer Activity
```bash
dmesg | grep -i "out of memory\|kill"
grep -i "killed process" /var/log/syslog /var/log/messages
```
Result: No OOM kills detected

### Check System Load History
```bash
sar -q | tail -50   # CPU load average history
sar -r | tail -50   # Memory usage history
uptime
last reboot
```

### Check Current Memory State
```bash
free -h
```

### Check Apache Configuration
```bash
# Find MaxRequestWorkers settings
grep -r "MaxRequestWorkers" /etc/apache2/ /etc/httpd/ 2>/dev/null

# Check which MPM is active
apachectl -V | grep MPM
```
Result: MPM prefork

### Check Apache Worker Memory Usage
```bash
ps aux | grep -E 'apache2|httpd' | grep -v grep | awk '{sum+=$6; count++} END {print "Avg MB per worker:", sum/count/1024; print "Total workers:", count; print "Total MB:", sum/1024}'
```
result (after changes): Avg MB per worker: 37

### Monitor Real-time
```bash
watch -n 5 'free -h && echo "---" && ps aux | grep apache2 | wc -l'
```

## Configuration Issues Found

Multiple MaxRequestWorkers settings in different files:
- `/etc/apache2/conf.d/apache2.conf` - set to 4, 5, 6 (for different MPMs)
- `/etc/apache2/conf.d/php-fpm.conf` - set to 25 (PHP-FPM, not Apache)
- `/etc/apache2/conf.d/performance.conf` - **set to 256** ← This was active

**Note**: Last loaded config wins. `performance.conf` was overriding all other settings.

## Solution Implemented

### Edit `/etc/apache2/conf.d/performance.conf`

Changed from:
```apache
MaxRequestWorkers 256
```

To:
```apache
<IfModule mpm_prefork_module>
    StartServers 5
    MinSpareServers 5
    MaxSpareServers 10
    MaxRequestWorkers 40
    ServerLimit 40
    MaxConnectionsPerChild 1000
</IfModule>
```

### Configuration Rationale
- **StartServers 5**: Low startup memory footprint
- **MaxRequestWorkers 40**: Max ~1GB RAM usage (25MB per worker)
- **ServerLimit 40**: Hard limit matching MaxRequestWorkers
- **MaxConnectionsPerChild 1000**: Recycle workers to prevent memory leaks

### Apply Changes
```bash
sudo systemctl restart httpd
```

## Results After Fix

### Idle State
```bash
Memory: 671MB used (270MB headroom)
Apache workers: 13
Swap: Minimal/none
```

### Load Test Results
Ran two simultaneous Apache Bench tests:
```bash
ab -n 300 -c 15 https://wiki.paulwinter.co/index.php/Main_Page
ab -n 300 -c 15 https://stocks.paulwinter.co/stock_detail/F
```

**Results:**
- Workers scaled to 30 (under 40 limit) ✓
- Free memory dropped to 50MB (still stable) ✓
- No swap thrashing ✓
- SSH remained responsive ✓
- System stable ✓

## Monitoring Scripts Created

### One-time Diagnostic Script
File: `apache-monitor.sh`
```bash
#!/bin/bash
LOG_DIR="/var/log/apache-monitor"
mkdir -p $LOG_DIR
TIMESTAMP=$(date +%Y%m%d_%H%M%S)

echo "=== Apache Health Check - $TIMESTAMP ===" | tee -a $LOG_DIR/monitor.log

# Worker count
ps aux | grep -E 'apache2|httpd' | grep -v grep | wc -l | tee -a $LOG_DIR/monitor.log

# Memory usage
free -h | tee -a $LOG_DIR/monitor.log

# Connection states
netstat -an | grep ':80\|:443' | awk '{print $6}' | sort | uniq -c | sort -rn | tee -a $LOG_DIR/monitor.log

# Top IPs
tail -1000 /var/log/apache2/access.log | awk '{print $1}' | sort | uniq -c | sort -rn | head -20 | tee -a $LOG_DIR/monitor.log

# Top URLs
tail -1000 /var/log/apache2/access.log | awk '{print $7}' | sort | uniq -c | sort -rn | head -20 | tee -a $LOG_DIR/monitor.log

# Recent errors
tail -50 /var/log/apache2/error.log | grep -i "maxrequestworkers\|maxclients" | tee -a $LOG_DIR/monitor.log

# Top memory processes
ps aux --sort=-%mem | head -15 | tee -a $LOG_DIR/monitor.log
```

### Continuous Monitoring Script
File: `apache-continuous-monitor.sh`
```bash
#!/bin/bash
while true; do
    /path/to/apache-monitor.sh
    
    WORKERS=$(ps aux | grep -E 'apache2|httpd' | grep -v grep | wc -l)
    if [ $WORKERS -gt 35 ]; then
        echo "ALERT: High worker count ($WORKERS) at $(date)" >> /var/log/apache-monitor/alerts.log
    fi
    
    sleep 300  # Run every 5 minutes
done
```

Run with: `nohup ./apache-continuous-monitor.sh &`

## Load Testing

### Apache Bench (ab) Commands
```bash
# Light load
ab -n 50 -c 10 http://your-site.com/

# Medium load
ab -n 200 -c 25 http://your-site.com/

# Heavy load
ab -n 500 -c 40 http://your-site.com/

# Stress test (should hit limit)
ab -n 1000 -c 50 http://your-site.com/
```

### Check for errors after testing
```bash
tail -50 /var/log/apache2/error.log | grep -i maxrequest
```

## Ongoing Monitoring

### Quick Health Check
```bash
free -h && ps aux | grep apache2 | wc -l
```

### Watch for Issues
Monitor these indicators:
- **Workers consistently at 40**: Need to upgrade instance
- **Swap usage increasing**: Memory pressure
- **Memory over 800MB**: Approaching capacity
- **MaxRequestWorkers errors in logs**: Traffic exceeds capacity

### Check Logs
```bash
tail -f /var/log/httpd/error.log | grep -i maxrequest
```

## Long-term Recommendations

### If Issues Persist
1. **Upgrade to t3.small (2GB RAM)** - ~$15/month, doubles capacity
2. **Offload static content** - Use CloudFront/S3 for images, CSS, JS
3. **Reduce sites on server** - Move some websites to another instance
4. **Switch to mpm_event** - More memory efficient than mpm_prefork
5. **Enable caching** - Reduce backend processing load

### Alternative: Add Swap (Temporary)
```bash
# Create 2GB swap file
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```
**Note**: This is a band-aid. Swap is slow and doesn't solve the root issue.

## Key Takeaways

1. **1GB instance can support ~40 Apache prefork workers maximum**
2. **256 MaxRequestWorkers was 6x over capacity**
3. **Swap usage = performance degradation and potential SSH lockout**
4. **Configuration files load order matters** - last one wins
5. **Load testing validates configuration changes**

## Status: RESOLVED ✓

System is now stable with appropriate limits for available memory. Continue monitoring for one week to ensure no issues during peak traffic periods.

---
**Date**: January 16, 2026  
**Instance**: EC2 1GB RAM  
**Apache MPM**: prefork  
**Sites**: Multiple websites on single server
