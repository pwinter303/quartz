---
category: Computer
subcategory: Cloud, Servers & DevOps
publish: true
---
This README summarizes the troubleshooting and configuration steps performed on your Amazon Linux 2 EC2 instance on January 19, 2026, to resolve Apache process management and service authorization issues.
EC2 System & Apache Optimization README
1. Apache Worker Optimization
Issue: ps aux showed 27 processes despite a MaxRequestWorkers setting of 8.
Cause:
Syntax Errors: A missing SSL certificate for stockoptions.paulwinter.co caused Apache to fail its configuration load, reverting to a default limit of 100 workers.
Scoreboard Cache: The Apache shared memory "scoreboard" was holding onto old limits from previous service runs.
Resolution:
Corrected MaxRequestWorkers and ServerLimit settings in /etc/httpd/conf.d/performance.conf.
Removed duplicate LoadModule mpm_prefork_module directives.
Ensured configuration file naming (alphabetical order) and eliminated conflicting values in apache2.conf and php-fpm.conf.
Verification:
curl -s http://localhost/server-status?auto confirms a Scoreboard of exactly 8 characters (e.g., __W.....), proving the physical limit is active.
2. SSL Permission Fixes
Issue: Apache error AH00526: SSLCertificateFile ... does not exist or is empty.
Cause: The Apache user did not have "Execute" (+x) permissions to traverse the Let's Encrypt directory tree or "Read" (+r) permissions for the .pem files.
Resolution:
bash
# Granted traversal permissions to the path
sudo chmod a+x /etc/letsencrypt/live/
sudo chmod a+x /etc/letsencrypt/archive/
sudo chmod a+x /etc/letsencrypt/archive/stockoptions.paulwinter.co/

# Granted read permissions to the actual certificates
sudo sh -c 'chmod a+r /etc/letsencrypt/archive/stockoptions.paulwinter.co/*.pem'
Use code with caution.

3. AWS Systems Manager (SSM) Authorization
Issue: amazon-ssm-agent reporting AccessDeniedException for ssm:UpdateInstanceInformation.
Cause: The IAM Role attached to the EC2 instance (EC2-CloudWatch-Role) lacked the necessary permissions to communicate with the SSM service.
Resolution:
Attached the AWS managed policy AmazonSSMManagedInstanceCore to the EC2-CloudWatch-Role via the IAM Console.
4. Operational Commands Reference
Apache Management
Test Config: sudo apachectl configtest
Hard Restart (Clears Scoreboard):
bash
sudo systemctl stop httpd
sudo systemctl start httpd
Use code with caution.

Check Active Limits: httpd -t -D DUMP_CONFIG | grep -E "MaxRequestWorkers|ServerLimit"
Health Monitoring
View Real-time Scoreboard: curl -s http://localhost/server-status?auto
Check Process Count: ps aux | grep httpd | grep -v grep | wc -l
Check Error Logs: sudo journalctl -u httpd --since "1 hour ago"
Status as of Jan 19, 2026: System is stable. Apache is strictly limited to 8 workers. SSL certificates are accessible. SSM Agent is authorized.