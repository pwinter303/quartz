---
category: Computer
subcategory: Web, CMS & Applications
publish: true
---
# SilverBullet Setup Documentation
**Date:** 2026-05-30  
**Server:** EC2 i-0142afacc2fc89772 (t3.micro, Amazon Linux 2, us-east-1a)  
**URL:** https://notes.paulwinter.co  
**S3 Bucket:** notes-wiki-112107364332  

---

## Architecture Overview

```
Browser (HTTPS) → Apache (443) → SilverBullet Docker (127.0.0.1:3000)
                                        ↓
                              /opt/silverbullet/space/ (local disk)
                                        ↕ (cron every 2 min)
                              S3: notes-wiki-112107364332
                                        ↕ (remotely-save plugin)
                              Obsidian on MacBook
```

---

## Part 1: AWS Infrastructure

### 1.1 S3 Bucket

Created bucket with public access blocked:

```bash
aws s3 mb s3://notes-wiki-112107364332 --region us-east-1
aws s3api put-public-access-block \
  --bucket notes-wiki-112107364332 \
  --public-access-block-configuration \
  BlockPublicAcls=true,BlockPublicPolicy=true,IgnorePublicAcls=true,RestrictPublicBuckets=true
```

### 1.2 IAM — EC2 Role S3 Access

The EC2 instance uses the existing role `EC2-CloudWatch-Role`. Added an inline policy `SilverBulletS3Access`:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["s3:GetObject", "s3:PutObject", "s3:DeleteObject", "s3:ListBucket"],
    "Resource": [
      "arn:aws:s3:::notes-wiki-112107364332",
      "arn:aws:s3:::notes-wiki-112107364332/*"
    ]
  }]
}
```

### 1.3 IAM — Obsidian Mac User

Created IAM user `obsidian-s3-sync` with the same S3 policy (`NotesWikiS3Access`) for use with the Obsidian remotely-save plugin:

- **Access Key ID:** `AKIARUGQ6T7WJUCNOF5M`
- **Secret Access Key:** (stored securely — generated during setup)

### 1.4 VPC S3 Gateway Endpoint

The EC2 has no public IPv4 and couldn't reach S3 over the internet. Fixed by adding a VPC Gateway Endpoint:

```bash
aws ec2 create-vpc-endpoint \
  --vpc-id vpc-d93fa4bc \
  --service-name com.amazonaws.us-east-1.s3 \
  --vpc-endpoint-type Gateway \
  --route-table-ids rtb-d1bcd3b4
```

Endpoint ID: `vpce-09d58daf9138781c6`

### 1.5 Security Group Changes (sg-89aa54ed)

**Port 3306 (MySQL):** Restricted from `0.0.0.0/0` to Mac IP only (`72.74.169.16/32`) — "MySQL Workbench - Paul Mac"

**Port 8080 (Apache):** Restricted from `0.0.0.0/0` to Mac IP only (`72.74.169.16/32`) — "Apache 8080 - Paul Mac"

**Ports 80, 443:** Left open to `0.0.0.0/0` and `::/0` for public web access.

---

## Part 2: Docker & SilverBullet

### 2.1 Install Docker on EC2 (Amazon Linux 2)

```bash
sudo yum update -y
sudo yum install -y docker
sudo systemctl enable --now docker
sudo usermod -aG docker ec2-user
```

### 2.2 Pull SilverBullet Image

Note: `ghcr.io` is unreachable from this EC2 (IPv4 blocked, IPv6 DNS fails). Use Docker Hub mirror instead:

```bash
docker pull zefhemel/silverbullet:latest
```

### 2.3 Local Space Directory

SilverBullet uses a local directory (not a direct S3 mount — see Part 3 for why):

```bash
sudo mkdir -p /opt/silverbullet/space
sudo chown -R ec2-user:ec2-user /opt/silverbullet/space
```

### 2.4 Run SilverBullet Container

```bash
docker run -d --restart unless-stopped \
  --name silverbullet \
  -p 127.0.0.1:3000:3000 \
  -v /opt/silverbullet/space:/space \
  -e SB_USER=admin:YOUR_PASSWORD \
  -e SB_REMEMBER_ME_HOURS=720 \
  -e PUID=1000 \
  -e PGID=1000 \
  -e SB_DISABLE_SERVICE_WORKER=true \
  zefhemel/silverbullet:latest
```

**Key flags:**
- `-p 127.0.0.1:3000:3000` — only accessible locally, Apache proxies to it
- `SB_DISABLE_SERVICE_WORKER=true` — prevents stale JWT token caching in browser (was causing logout every 1-2 min)
- `PUID=1000 / PGID=1000` — pins UID so container doesn't regenerate JWT secret on restart
- `SB_REMEMBER_ME_HOURS=720` — 30-day session when "Remember me" is checked at login

### 2.5 To Update/Restart

```bash
docker stop silverbullet && docker rm silverbullet
# re-run the docker run command above
```

---

## Part 3: S3 Mount Attempt & Why We Abandoned It

### What We Tried

Installed Mountpoint for S3 (transferred RPM via SCP since EC2 can't reach internet via IPv4):

```bash
# On Mac:
curl -O https://s3.amazonaws.com/mountpoint-s3-release/latest/x86_64/mount-s3.rpm
scp -i ~/Documents/paulwinter-key-pair-useast1.pem mount-s3.rpm "ec2-user@[2600:1f18:6627:9100:e7b1:97b9:7fa3:ad27]:~/"

# On EC2:
sudo yum install -y ~/mount-s3.rpm
sudo mkdir -p /mnt/notes-wiki
sudo chmod 755 /mnt/notes-wiki
grep -q user_allow_other /etc/fuse.conf || echo "user_allow_other" | sudo tee -a /etc/fuse.conf
sudo mount-s3 notes-wiki-112107364332 /mnt/notes-wiki --allow-other
```

### Why It Failed

Mountpoint for S3 does not fully emulate a POSIX filesystem. SilverBullet's auth file (`.silverbullet.auth.json`) requires atomic write operations that mount-s3 doesn't support. This caused:

1. Auth file couldn't be written → SilverBullet generated a new JWT secret on every restart
2. Every restart invalidated all browser sessions → forced re-login
3. Constant `Write failed: Could not write file` errors in logs

### Solution

Use local disk for SilverBullet's space and sync to/from S3 via cron (see Part 5).

---

## Part 4: Apache Reverse Proxy & SSL

### 4.1 DNS (NameCheap)

Added AAAA record for `notes.paulwinter.co`:

| Type | Host | Value |
|------|------|-------|
| AAAA | notes | `2600:1f18:6627:9100:e7b1:97b9:7fa3:ad27` |

### 4.2 SSL Certificate (Let's Encrypt / Certbot)

First created a temporary HTTP vhost so Certbot could complete the HTTP-01 challenge:

```bash
sudo tee /etc/httpd/sites-enabled/notes.paulwinter.co.conf << 'EOF'
<VirtualHost *:80>
    ServerName notes.paulwinter.co
    DocumentRoot /var/www/html
</VirtualHost>
EOF
sudo systemctl reload httpd
sudo certbot certonly --webroot -w /var/www/html -d notes.paulwinter.co
```

Certificate saved to:
- `/etc/letsencrypt/live/notes.paulwinter.co/fullchain.pem`
- `/etc/letsencrypt/live/notes.paulwinter.co/privkey.pem`
- Expires: 2026-08-28 (auto-renews via existing certbot cron)

### 4.3 Apache VHost Configuration

File: `/etc/httpd/sites-available/notes.paulwinter.co.conf`  
Symlinked to: `/etc/httpd/sites-enabled/notes.paulwinter.co.conf`

```apache
<VirtualHost *:80>
    ServerName notes.paulwinter.co
    RewriteEngine On
    RewriteRule ^(.*)$ https://%{HTTP_HOST}$1 [R=301,L]
</VirtualHost>

<VirtualHost *:443>
    ServerName notes.paulwinter.co

    SSLEngine on
    SSLCertificateFile /etc/letsencrypt/live/notes.paulwinter.co/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/notes.paulwinter.co/privkey.pem

    RewriteEngine On
    RewriteCond %{HTTP:Upgrade} websocket [NC]
    RewriteRule /(.*) ws://127.0.0.1:3000/$1 [P,L]

    ProxyPreserveHost On
    RequestHeader set X-Forwarded-Proto "https"
    RequestHeader set X-Forwarded-Port "443"
    Header edit Set-Cookie ^(.*)$ "$1; Secure; SameSite=Lax"
    ProxyPass / http://127.0.0.1:3000/
    ProxyPassReverse / http://127.0.0.1:3000/
</VirtualHost>
```

**Key fixes applied:**
- WebSocket rewrite rule must come **before** ProxyPass
- `X-Forwarded-Proto: https` required — without it, SilverBullet issues non-Secure cookies that browsers drop, causing session loss
- `Header edit Set-Cookie` ensures cookies are marked Secure

```bash
sudo ln -s /etc/httpd/sites-available/notes.paulwinter.co.conf /etc/httpd/sites-enabled/notes.paulwinter.co.conf
sudo systemctl reload httpd
```

---

## Part 5: S3 Sync (Cron)

Since SilverBullet uses local disk, a cron job syncs bidirectionally with S3 every 2 minutes.

### Sync Script

`/home/ec2-user/s3sync.sh`:

```bash
#!/bin/bash
aws s3 sync s3://notes-wiki-112107364332/ /opt/silverbullet/space/ --exclude '.silverbullet.auth.json' --exclude '.chrome-data/*'
aws s3 sync /opt/silverbullet/space/ s3://notes-wiki-112107364332/ --exclude '.silverbullet.auth.json' --exclude '.chrome-data/*'
```

```bash
chmod +x /home/ec2-user/s3sync.sh
echo '*/2 * * * * /home/ec2-user/s3sync.sh' | crontab -
```

**Important:** `.silverbullet.auth.json` is excluded from sync — if it gets overwritten from S3, SilverBullet regenerates its JWT secret and invalidates all sessions.

### Manual Sync

```bash
/home/ec2-user/s3sync.sh
```

---

## Part 6: Obsidian Integration (Mac)

### Plugin: remotely-save

Install in Obsidian: Settings → Community Plugins → Browse → search "remotely-save" → Install → Enable

**Settings:**
- Remote Service: S3
- Endpoint: `https://s3.amazonaws.com`
- Region: `us-east-1`
- Bucket Name: `notes-wiki-112107364332`
- Access Key ID: `AKIARUGQ6T7WJUCNOF5M`
- Secret Access Key: (from IAM user creation)
- Path prefix: (empty)

Scroll down and do "Check Connectivity". Once that's done, set up is complete. 

In IOS, select three bar hamburger (lower right) scroll down and select "Remotely Save" (it'll have circle with arrow as the icon)
or.. Pull down from Middle or Top of Note, which starts Command Pallette: Search for: Remotely Save: Start Sync


**Sync:** `Cmd+P` → "Remotely Save: Start Sync" or click ribbon icon.

**Flow:** Obsidian syncs to S3 → cron pulls from S3 to local → SilverBullet reads local files.

---

## Part 7: Known Issues & Workarounds

| Issue | Cause | Fix |
|-------|-------|-----|
| `ghcr.io` unreachable | EC2 has no public IPv4 | Use `zefhemel/silverbullet` from Docker Hub |
| `yum install` hangs for external URLs | Same IPv4 issue | Transfer files via SCP from Mac using IPv6 |
| Session logout every 1-2 min | Service worker caching stale JWT | `SB_DISABLE_SERVICE_WORKER=true` |
| Session logout on container restart | JWT secret regenerated | `PUID=1000` pins UID; avoid unnecessary restarts |
| Write failed errors in logs | mount-s3 POSIX limitations | Switched to local disk + cron sync |
| "Something is not right, service worker not active" | Stale browser cache | DevTools → Application → Service Workers → Unregister → reload |
| "Failed to initialize authentication" | Stale browser state | DevTools → Application → Clear storage → Clear site data |
| Certbot HTTP-01 challenge 404 | No vhost for domain yet | Create temporary HTTP vhost with DocumentRoot before running certbot |

---

## Part 8: Useful Commands

```bash
# View SilverBullet logs
docker logs silverbullet --tail 50
docker logs -f silverbullet

# Restart SilverBullet
docker stop silverbullet && docker rm silverbullet
# then re-run docker run command from Part 2.4

# Manual S3 sync
/home/ec2-user/s3sync.sh

# Check cron
crontab -l

# Check mount (legacy - not used)
mount | grep notes-wiki

# Push notes from Mac to S3
aws s3 sync ~/path/to/obsidian/vault s3://notes-wiki-112107364332/ --exclude ".obsidian/*" --exclude ".DS_Store"

# Check what's in S3
aws s3 ls s3://notes-wiki-112107364332/

# Apache config test & reload
sudo httpd -t
sudo systemctl reload httpd
```

---

## Part 9: EC2 Connectivity Notes

- **Public IPv4:** None (private IP only: `10.0.0.237`)
- **IPv6:** `2600:1f18:6627:9100:e7b1:97b9:7fa3:ad27` (public, used for SSH and web traffic)
- **SSH from Mac:** `ssh -i ~/Documents/paulwinter-key-pair-useast1.pem ec2-user@2600:1f18:6627:9100:e7b1:97b9:7fa3:ad27`
- **SCP to EC2:** `scp -i ~/Documents/paulwinter-key-pair-useast1.pem "ec2-user@[2600:1f18:6627:9100:e7b1:97b9:7fa3:ad27]:/home/ec2-user/my_wiki_dump.xml" ~/Downloads/`
- **Outbound internet:** IPv4 blocked (no NAT/IGW for outbound). S3 works via VPC Gateway Endpoint. Docker Hub works (IPv4 resolves). `ghcr.io` does not work.
