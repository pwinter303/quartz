---
category: Computer
subcategory: Cloud, Servers & DevOps
publish: true
---
# EC2 Instance Daily Failure Analysis & Resolution

## Problem Summary
- **Issue**: IPv6-only EC2 instance (t3.micro) experiencing daily SSH/web connectivity failures
- **Duration**: Started ~1 week ago after months of stable operation
- **Symptoms**: 
  - SSH timeouts and connection resets
  - Websites unresponsive
  - Required daily stop/start to restore connectivity
  - 100% packet loss on IPv6 ping

## Initial Investigation

### Network Connectivity Tests
```bash
# IPv6 ping test
ping6 -c 3 2600:1f18:6627:9100:e7b1:97b9:7fa3:ad27
# Result: 100% packet loss

# Traceroute analysis  
traceroute6 2600:1f18:6627:9100:e7b1:97b9:7fa3:ad27
# Result: Packets reached AWS infrastructure but timed out at instance level
```

### AWS Infrastructure Verification
- ✅ **Instance Status**: Running and healthy per AWS
- ✅ **Security Groups**: SSH (port 22) allowed from IPv6 (::/0)
- ✅ **Network ACLs**: All IPv6 traffic allowed
- ✅ **Instance Metadata**: IPv6 address properly assigned

### Initial Hypothesis: Memory Exhaustion
- **Memory Usage**: 66% (616MB used of 940MB total)
- **Swap Usage**: 70MB used
- **Services**: Apache (273MB) + MySQL (242MB) = 55% of RAM
- **IPv6 Lease**: Very short (7 minutes) suggesting DHCP issues

## Key Breakthrough: CloudTrail Analysis

### Critical Discovery
CloudTrail logs revealed **abnormal pattern**:
- **Frequent AssumeRole events**: Every hour, 24/7
- **Pattern started recently**: Coinciding with failure timeline
- **Not normal behavior**: Stable instances don't constantly assume roles

```json
"EventName": "AssumeRole"
"EventTime": "2026-01-07T[HOURLY_PATTERN]"
"invokedBy": "ec2.amazonaws.com"
```

### Insight
- If stable for months, **NOT** a fundamental memory issue
- Something **changed recently** causing excessive AWS API calls
- Frequent credential refreshes indicated runaway process

## Root Cause Investigation

### Process Analysis
```bash
# Check processes making AWS calls
ps aux | grep -E '(aws|python|java|node)'

# Results showed:
# - CodeDeploy agent consuming CPU
# - Python stock analysis scripts running
# - Frequent process restarts
```

### CodeDeploy Agent Analysis
```bash
# Check CodeDeploy status
sudo systemctl status codedeploy-agent

# Key findings:
# - "Stopping CodeDeploy agent due to SSL validation error"
# - Constant child process restarts
# - IPv6 connectivity issues to AWS endpoints
```

### Log Analysis
```bash
# CodeDeploy agent logs showed:
# - SSL validation failures
# - Repeated connection attempts to codedeploy-commands.us-east-1.amazonaws.com
# - Child process crashes and respawns
```

## Root Cause Identified

### The Culprit: CodeDeploy Agent IPv6 Issues
1. **CodeDeploy agent** having SSL validation failures on IPv6-only instance
2. **Constant restart cycles** due to failed AWS service connections
3. **Excessive AWS API calls** (AssumeRole every hour) for credential refresh
4. **Memory and CPU pressure** from failed connection attempts
5. **IPv6 stack instability** under sustained load from restart loops

### Why It Started Recently
- IPv6-only configuration exposed CodeDeploy agent connectivity issues
- Agent couldn't properly connect to AWS CodeDeploy endpoints over IPv6
- Resulted in cascading failures affecting entire IPv6 networking stack

## Solution Implemented

### Immediate Fix
```bash
# Stop and disable the problematic CodeDeploy agent
sudo systemctl stop codedeploy-agent
sudo systemctl disable codedeploy-agent
```

### Results
- ✅ **Stopped excessive AWS API calls**
- ✅ **Eliminated memory/CPU pressure from restart loops**
- ✅ **Restored IPv6 stack stability**
- ✅ **Instance connectivity restored**

## Verification

### Before Fix
- Hourly AssumeRole events in CloudTrail
- CodeDeploy agent consuming 1.6% CPU constantly
- IPv6 connectivity failures
- Daily manual restarts required

### After Fix
- No more excessive AWS API calls
- Stable memory and CPU usage
- IPv6 connectivity restored
- Instance stable without intervention

## Long-term Recommendations

### If CodeDeploy is Needed
1. **Add IPv4 address** (dual-stack configuration)
2. **Configure VPC endpoints** for CodeDeploy service
3. **Use CodeDeploy agent with dual-stack endpoint support**

### General Improvements
1. **Upgrade to t3.small** (2GB RAM) for better resource headroom
2. **Implement CloudWatch monitoring** for proactive alerting
3. **Regular log monitoring** for service health
4. **Consider dual-stack** instead of IPv6-only for better compatibility

## Key Lessons Learned

### Investigation Approach
1. **Question assumptions**: Memory wasn't the root cause despite symptoms
2. **Look for patterns**: CloudTrail hourly events were the key clue
3. **Recent changes matter**: Stable systems don't suddenly fail without cause
4. **Process analysis**: Always check what's actually running and consuming resources

### IPv6-Only Considerations
- Some AWS services may have limited IPv6 support
- CodeDeploy agent specifically has IPv6 connectivity issues
- Dual-stack often more reliable than IPv6-only
- Monitor service logs for SSL/connectivity errors

### Monitoring Importance
- CloudTrail analysis revealed the smoking gun
- Process monitoring caught the runaway agent
- Log analysis confirmed the SSL validation failures
- Systematic investigation prevented misdiagnosis

## Files Created During Analysis
- `EC2_Optimization_README.md` - Initial memory optimization attempts
- `Top_Performers_Report.md` - Unrelated stock analysis work
- Various diagnostic scripts and logs

## Timeline
- **Initial Problem**: Daily failures starting ~1 week ago
- **Investigation**: Multiple stop/start cycles, memory optimization attempts
- **Breakthrough**: CloudTrail pattern analysis
- **Root Cause**: CodeDeploy agent IPv6 issues identified
- **Resolution**: Agent disabled, connectivity restored
- **Status**: Problem resolved, instance stable

---

**Final Status**: ✅ **RESOLVED** - CodeDeploy agent disabled, IPv6 connectivity restored, daily failures eliminated.
