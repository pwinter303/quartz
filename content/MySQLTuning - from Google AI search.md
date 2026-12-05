---
category: Computer
subcategory: Programming & Databases
publish: true
---
Server Optimization & Troubleshooting Report
Date: January 2026
Environment: AWS EC2 Tiny Instance (1GB RAM)
Stack: Apache Web Server + MySQL 8.0
1. Problem Diagnosis
The server experienced significant latency ("hanging") when returning web pages. Initial observation showed low CPU usage, which often masks underlying resource bottlenecks.
Primary Cause: Memory Thrashing
The free -m analysis revealed that while physical RAM appeared "low," the Swap usage was excessively high (>500MB).
On a tiny instance, Swap lives on EBS (Elastic Block Store) disks.
Disk I/O is thousands of times slower than RAM.
The system was "thrashing"—constantly moving data between RAM and Disk—causing the CPU to wait (I/O Wait) rather than process requests.
Secondary Cause: MySQL 8.0 Memory Footprint
A process-specific analysis showed mysqld was the primary swap consumer (~423MB). Despite manual limits to the innodb_buffer_pool_size, the MySQL Performance Schema was consuming hundreds of megabytes of "hidden" RAM.
2. Changes Implemented
MySQL Configuration (/etc/my.cnf)
The configuration was tuned to force a minimal memory footprint suitable for a 1GB environment:
Disabled Performance Schema: Set performance_schema = OFF. This is the most impactful change, reclaiming ~100MB–400MB of RAM.
Internal Buffer Limits:
innodb_buffer_pool_size = 32M (Optimized for low-RAM stability).
key_buffer_size = 8M.
Connection Throttling: Reduced max_connections = 20 to prevent memory spikes during traffic bursts.
Logging Cleanup: Consolidated binary logging flags to skip-log-bin.
OS Level Recovery
To move processes out of the slow Swap space and back into the newly freed physical RAM, the following steps were recommended:
Restart the MySQL service to apply the new memory-cap settings.
Execute swapoff -a && swapon -a to clear the disk-based cache (only once physical RAM is available).
3. Maintenance & Monitoring
To ensure the server remains stable through 2026, the following limits should be respected:
Component	Target Limit	Reason
Apache Workers	MaxRequestWorkers 10	Prevents Apache from spawning too many RAM-heavy processes.
Swap Usage	< 100MB	High swap on EC2 will always result in perceived "lag."
EBS Credits	Monitor CloudWatch	Ensure BurstBalance is not depleted, which throttles disk speed.
4. Final System State (Post-Optimization)
After these changes, MySQL should occupy ~150MB-200MB total, leaving enough overhead for Apache and the Operating System to function without relying on Disk Swap, drastically reducing page load times.