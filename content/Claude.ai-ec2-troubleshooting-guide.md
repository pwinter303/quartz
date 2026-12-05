---
category: Computer
subcategory: Cloud, Servers & DevOps
publish: true
---
# EC2 Instance Troubleshooting & CloudWatch Setup Guide

## Overview
This guide documents the investigation and resolution of an EC2 instance that became unreachable, along with the setup of CloudWatch monitoring to prevent future occurrences.

## Instance Details
- **Instance Type**: t3.micro
- **RAM**: 940MB
- **Configuration**: IPv6-only (no IPv4 to avoid charges)
- **Services Running**: MySQL, Apache (httpd), Docker
- **AMI**: Amazon Linux 2

---

## Problem Summary

### Initial Symptom
EC2 instance became unreachable and required a reboot to restore connectivity.

### Root Cause
**Memory exhaustion leading to system-wide service failures:**

1. **Oversized Apache configuration** - 40 MaxRequestWorkers on a 940MB instance
2. **Heavy swap usage** - 446MB of swap in use (43% of available swap)
3. **D-Bus timeout failures** - System message bus became overloaded
4. **systemd-logind failure** - Login service crashed, making SSH impossible

### Timeline of Failure
- **13:34-14:07**: systemd-logind repeatedly failed with connection timeouts
- **14:05:17**: systemd-logind entered failed state
- **14:05-14:35**: Instance metadata service (IMDS) became unreachable
- **Result**: Instance became completely unreachable via SSH

---

## Investigation Steps

### 1. Initial Diagnostics
```bash
# Check system logs for errors
sudo journalctl --since "2 hours ago" | grep -i error
sudo journalctl --since "2 hours ago" | grep -i fail

# Check for out of memory issues
sudo grep -i "out of memory\|oom" /var/log/messages

# Check disk usage
df -h

# Check kernel logs
sudo journalctl -k --since "4 hours ago" | tail -100

# Check network interface issues
sudo journalctl --since "4 hours ago" | grep -i "eth0\|network"
```

### 2. Key Findings from Logs
- Multiple D-Bus timeout errors: `Failed to activate service 'org.freedesktop.login1': timed out`
- systemd-logind repeatedly stopped and restarted
- SSM Agent connectivity failures (secondary issue, not the cause)
- No out-of-memory kills or kernel panics
- Network interface showed heavy metadata service queries

### 3. Resource Analysis
```bash
# Check memory usage
free -h

# Check swap usage
swapon --show

# Check instance type
curl -s http://169.254.169.254/latest/meta-data/instance-type

# Check running processes
ps aux --sort=-%cpu | head -15
ps aux --sort=-%mem | head -10
```

**Critical Discovery:**
- 619MB RAM used (66% of 940MB total)
- 446MB swap in use (heavy swap thrashing)
- 15+ Apache processes running
- Apache configured with MaxRequestWorkers 40 (way too high for available RAM)

---

## Network Configuration Issues

### Problem: No Internet Connectivity
The instance is IPv6-only but couldn't reach AWS services.

```bash
# Test connectivity
ping6 -c 4 2001:4860:4860::8888  # IPv6 works
curl -I https://ssm.us-east-1.amazonaws.com --max-time 10  # Times out
```

### Root Cause
Most AWS service endpoints don't have IPv6 DNS records by default.

### Solution: VPC Endpoints
Created VPC endpoints to allow private connectivity to AWS services without needing public internet access.

---

## Solutions Implemented

### 1. VPC Endpoints Setup

**Created three VPC endpoints for private AWS service access:**

#### CloudWatch Monitoring Endpoint
- **Service**: `com.amazonaws.us-east-1.monitoring`
- **Purpose**: Send metrics to CloudWatch
- **VPC**: Your VPC
- **Subnet**: subnet-3f0dab66 (10.0.0.0/24)
- **Security Group**: Allow inbound HTTPS (443) from 10.0.0.0/24 or 0.0.0.0/0
- **Private DNS**: Enabled

#### CloudWatch Logs Endpoint
- **Service**: `com.amazonaws.us-east-1.logs`
- **Purpose**: Send log data to CloudWatch
- **Configuration**: Same as above

#### EC2 Endpoint
- **Service**: `com.amazonaws.us-east-1.ec2`
- **Purpose**: EC2 API access for tagging and metadata
- **Configuration**: Same as above

**Verification:**
```bash
# DNS should resolve to private IPs (10.0.0.x)
nslookup monitoring.us-east-1.amazonaws.com
nslookup logs.us-east-1.amazonaws.com
nslookup ec2.us-east-1.amazonaws.com

# Test connectivity to VPC endpoint
timeout 5 bash -c 'cat < /dev/null > /dev/tcp/10.0.0.27/443' && echo "Connection successful"
```

---

### 2. CloudWatch Agent Installation

#### Step 1: Create IAM Role
1. Go to **IAM Console → Roles → Create role**
2. Select **AWS service → EC2**
3. Attach policy: `CloudWatchAgentServerPolicy`
4. Name: `EC2-CloudWatch-Role`
5. Attach role to EC2 instance: **Actions → Security → Modify IAM role**

#### Step 2: Install CloudWatch Agent
```bash
# Install the agent
sudo yum install amazon-cloudwatch-agent -y

# Run configuration wizard
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-config-wizard
```

**Configuration Wizard Answers:**
- OS: Linux
- EC2 or On-Premises: EC2
- User to run agent: Default (cwagent)
- StatsD daemon: No
- CollectD: No (unless installed)
- Monitor CPU per core: No (simpler)
- Add EC2 dimensions: Yes
- Memory metrics: **Yes - collect mem_used_percent**
- Disk metrics: **Yes - collect disk_used_percent** (select root partition)
- Log files: Add `/var/log/messages`
- **SSM Parameter Store**: Choose **No** (store locally due to connectivity issues)

#### Step 3: Start the Agent
```bash
# Start the agent with local config
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
    -a fetch-config \
    -m ec2 \
    -s \
    -c file:/opt/aws/amazon-cloudwatch-agent/bin/config.json

# Verify agent is running
ps aux | grep amazon-cloudwatch-agent | grep -v grep

# Check logs
sudo tail -50 /opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log
```

#### Step 4: Fix Log File Permissions (Optional)
```bash
# Allow agent to read system logs
sudo chmod 644 /var/log/messages
```

---

### 3. Apache Configuration Optimization

**Problem:** Apache configured with 40 MaxRequestWorkers on a 940MB instance
- Each worker uses 40-50MB RAM
- 40 workers = 1.6-2GB potential RAM usage
- Instance only has 940MB total RAM

**Solution:** Reduce to appropriate values for t3.micro

```bash
# Backup existing config
sudo cp /etc/httpd/conf.d/performance.conf /etc/httpd/conf.d/performance.conf.backup

# Edit configuration
sudo nano /etc/httpd/conf.d/performance.conf
```

**Updated Configuration:**
```apache
<IfModule mpm_prefork_module>
    StartServers              2
    MinSpareServers           2
    MaxSpareServers           4
    MaxRequestWorkers         8
    MaxConnectionsPerChild    1000
</IfModule>
```

**Rationale:**
- 8 workers = ~320-400MB for Apache
- Leaves room for MySQL, system services, and CloudWatch agent
- Still handles moderate traffic
- Prevents memory exhaustion

```bash
# Restart Apache
sudo systemctl restart httpd

# Verify it's running
sudo systemctl status httpd

# Check process count
ps aux | grep httpd | wc -l
```

**Results:**
- Memory usage dropped from 619MB to 430MB (189MB freed)
- Available memory increased from 183MB to 371MB
- Swap usage reduced from 446MB to 424MB
- System much more responsive

---

### 4. CloudWatch Alarms Setup

#### Step 1: Create SNS Topic for Notifications
1. Go to **SNS Console → Topics → Create topic**
2. Type: Standard
3. Name: `EC2-Critical-Alerts`
4. Click **Create topic**

#### Step 2: Create Email Subscription
1. Click **Create subscription**
2. Protocol: Email
3. Endpoint: your-email@example.com
4. Click **Create subscription**
5. **Check email and confirm subscription**

#### Step 3: Create Alarms

**Alarm 1: High Memory Usage**
1. **CloudWatch Console → Alarms → Create alarm**
2. Select metric: **CWAgent → mem_used_percent** (for your instance)
3. Conditions:
   - Threshold type: Static
   - Whenever mem_used_percent is: **Greater than 80**
   - Datapoints to alarm: **2 out of 2** (2 consecutive minutes)
4. Configure actions:
   - Alarm state: In alarm
   - SNS topic: `EC2-Critical-Alerts`
5. Name: `high-memory-usage-t3micro`
6. Description: "Alert when memory usage exceeds 80% for 2 minutes"

**Alarm 2: Critical Memory Usage**
(Alternative if swap metrics aren't available)
1. Select metric: **CWAgent → mem_used_percent**
2. Conditions: **Greater than 90**
3. Datapoints: **2 out of 2**
4. SNS topic: `EC2-Critical-Alerts`
5. Name: `critical-memory-usage-t3micro`

**Alarm 3: EC2 Status Check Failure**
1. Select metric: **EC2 → Per-Instance Metrics → StatusCheckFailed**
2. Conditions: **Greater/Equal than 1**
3. Datapoints: **2 out of 2**
4. SNS topic: `EC2-Critical-Alerts`
5. Name: `status-check-failed`
6. Description: "Alert when EC2 status checks fail"

---

## Monitoring & Maintenance

### Regular Checks
```bash
# Monitor memory usage
watch -n 5 'free -h'

# Check Apache process count
ps aux | grep httpd | wc -l

# Monitor CloudWatch agent
sudo systemctl status amazon-cloudwatch-agent

# View agent logs
sudo tail -f /opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log
```

### CloudWatch Metrics to Watch
- **mem_used_percent**: Should stay below 80%
- **disk_used_percent**: Should stay below 85%
- **swap_used**: Should be minimal (< 100MB ideally)

### When Alarms Trigger

**High Memory Alarm (>80%):**
1. Check what's consuming memory: `ps aux --sort=-%mem | head -10`
2. Restart services if needed: `sudo systemctl restart httpd`
3. Consider upgrading instance size if this is frequent

**Critical Memory Alarm (>90%):**
1. Immediate action required
2. Kill non-essential processes if needed
3. Restart Apache/MySQL to free memory
4. Plan instance upgrade

**Status Check Failure:**
1. Check system logs: `sudo journalctl -xe`
2. Verify services are running: `sudo systemctl status httpd mysql`
3. Check D-Bus status: `sudo systemctl status dbus`
4. May require instance reboot if services won't start

---

## Long-Term Recommendations

### 1. Instance Size Upgrade
**Current**: t3.micro (940MB RAM, 2 vCPU)
**Recommended**: t3.small (2GB RAM, 2 vCPU)

**Cost Impact:**
- t3.micro: ~$0.0104/hour (~$7.50/month)
- t3.small: ~$0.0208/hour (~$15/month)
- Additional cost: ~$7.50/month

**Benefits:**
- Double the RAM (2GB vs 940MB)
- Room for traffic growth
- Less risk of memory exhaustion
- Better performance under load

### 2. MySQL Memory Optimization
If staying on t3.micro, tune MySQL:
```bash
# Check current MySQL settings
sudo grep -E "innodb_buffer_pool_size|key_buffer_size|max_connections" /etc/my.cnf /etc/my.cnf.d/*.cnf

# Recommended for t3.micro:
# innodb_buffer_pool_size = 128M
# max_connections = 50
```

### 3. Additional VPC Endpoints
Consider adding for better reliability:
- `com.amazonaws.us-east-1.ssm` (Systems Manager)
- `com.amazonaws.us-east-1.ssmmessages` (Session Manager)
- `com.amazonaws.us-east-1.ec2messages` (SSM Agent communication)

### 4. Backup Strategy
- Enable automated EBS snapshots
- Document instance configuration
- Keep CloudWatch agent config backed up

---

## Troubleshooting Common Issues

### CloudWatch Agent Not Sending Metrics

**Check agent status:**
```bash
sudo systemctl status amazon-cloudwatch-agent
```

**Check logs:**
```bash
sudo tail -100 /opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log
```

**Common issues:**
- IAM role missing `CloudWatchAgentServerPolicy`
- VPC endpoints not configured (timeouts to AWS APIs)
- Agent not started after configuration

**Restart agent:**
```bash
sudo systemctl restart amazon-cloudwatch-agent
```

### VPC Endpoints Not Working

**Verify endpoint is available:**
- VPC Console → Endpoints
- Status should be "Available"

**Check Private DNS is enabled:**
- Click endpoint → Details tab
- "Private DNS names enabled" should be "Yes"

**Test DNS resolution:**
```bash
nslookup monitoring.us-east-1.amazonaws.com
# Should return a private IP (10.0.0.x)
```

**Check security group:**
- Endpoint security group must allow inbound HTTPS (443)
- From source: 10.0.0.0/24 or 0.0.0.0/0

### Instance Becomes Unresponsive Again

**Immediate actions:**
1. Check CloudWatch metrics for memory/CPU
2. Reboot instance if necessary
3. After reboot, check logs: `sudo journalctl --since "2 hours ago"`
4. Identify what consumed resources

**Post-incident:**
1. Review Apache access logs for traffic spikes
2. Check MySQL slow query log
3. Adjust Apache MaxRequestWorkers lower if needed
4. Seriously consider instance upgrade

---

## Key Takeaways

1. **Right-sizing is critical**: t3.micro (940MB RAM) is too small for MySQL + Apache in production
2. **VPC Endpoints are essential** for IPv6-only instances to access AWS services
3. **Monitoring prevents outages**: CloudWatch alarms provide early warning
4. **Memory exhaustion cascades**: Low memory → swap thrashing → D-Bus timeouts → systemd failures → unreachable instance
5. **Configuration matters**: Apache MaxRequestWorkers must match available RAM

---

## Quick Reference Commands

```bash
# Check memory
free -h

# Check swap
swapon --show

# Check processes
ps aux --sort=-%mem | head -10

# CloudWatch agent status
sudo systemctl status amazon-cloudwatch-agent

# CloudWatch agent logs
sudo tail -f /opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log

# Apache status
sudo systemctl status httpd

# MySQL status
sudo systemctl status mysqld

# System logs
sudo journalctl -xe

# Check D-Bus
sudo systemctl status dbus
```

---

## Document Version
- **Created**: January 18, 2026
- **Instance**: i-0142afacc2fc89772
- **Region**: us-east-1
- **Last Updated**: January 18, 2026