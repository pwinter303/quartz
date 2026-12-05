---
category: Computer
subcategory: Web, CMS & Applications
publish: true
---
# Publishing Obsidian Notes with Quartz + Cloudflare Pages

## Architecture

```
iOS / MacBook → Remotely Save → S3 (source of truth) → EC2 (Quartz build) → Cloudflare Pages (public site)
```

- **Obsidian** on iOS and MacBook with Remotely Save plugin syncing to S3
- **S3** as the single source of truth for all notes
- **EC2** (IPv6) pulls from S3, builds the static site with Quartz, deploys to Cloudflare
- **Cloudflare Pages** serves the site over IPv4 + IPv6 to visitors

## Why This Setup

- No dependency on local machines being on or connected
- EC2 ↔ S3 is fast and free (same region)
- iOS/MacBook workflow unchanged
- Selective publishing — only sync the folders you want public
- Cloudflare Pages free tier: unlimited bandwidth, free SSL, global CDN, IPv4+IPv6 serving
- EC2 stays off the public internet (only outbound to Cloudflare API via IPv6)

## Setup Steps

### 1. Install Quartz on EC2

```bash
git clone https://github.com/jackyzha0/quartz.git /home/ec2-user/quartz
cd /home/ec2-user/quartz
npm install
```

### 2. Configure Quartz

Edit `quartz.config.ts` to match your preferences:

```ts
// Exclude folders you don't want published
ignorePatterns: ["private", "drafts", "templates"]
```

You can also use frontmatter `publish: false` in individual notes to exclude them.

### 3. Install Wrangler (Cloudflare CLI)

```bash
npm install -g wrangler
wrangler login
```

### 4. Create Cloudflare Pages Project

```bash
wrangler pages project create my-notes
```

### 5. Create the Build & Deploy Script

Save as `/home/ec2-user/build-notes.sh`:

```bash
#!/bin/bash
QUARTZ="/home/ec2-user/quartz"
S3_BUCKET="s3://your-obsidian-bucket"
S3_PREFIX="public-notes/"  # adjust to the folder(s) you want published

# Sync selected folders from S3 to Quartz content directory
CHANGES=$(aws s3 sync "$S3_BUCKET/$S3_PREFIX" "$QUARTZ/content/" --delete 2>&1)

# Only rebuild and deploy if something changed
if [ -n "$CHANGES" ]; then
  cd "$QUARTZ"
  npx quartz build
  npx wrangler pages deploy public --project-name=my-notes
  echo "$(date): Deployed" >> /home/ec2-user/build-notes.log
fi
```

Make it executable:

```bash
chmod +x /home/ec2-user/build-notes.sh
```

### 6. Schedule with Cron

```bash
crontab -e
```

Add:

```
*/30 * * * * /home/ec2-user/build-notes.sh
```

Rebuilds every 30 minutes, but only deploys if notes have changed.

## Selective Publishing

You have multiple layers of control over what gets published:

| Method | How |
|--------|-----|
| S3 prefix filtering | Only sync specific folders in the `aws s3 sync` command |
| Quartz ignorePatterns | Exclude folders by name in `quartz.config.ts` |
| Frontmatter flag | Add `publish: false` to any note's YAML frontmatter |

## Cloudflare Pages Free Tier

- 500 deploys/month (48 deploys/day at 30-min intervals = ~1,440/month if always changing — consider hourly if needed)
- Unlimited bandwidth
- Custom domain + free SSL
- Global CDN edge network
- IPv4 + IPv6 serving included at no cost

## Notes

- If deploying every 30 minutes, you'd exceed 500 deploys/month if content changes constantly. The "only deploy on change" logic in the script prevents this. Alternatively, use hourly cron (`0 * * * *`) for a max of ~720 deploys/month worst case.
- Quartz supports Obsidian-specific features: wikilinks, backlinks, callouts, graph view, embedded notes.
- Wrangler API endpoints support IPv6, so your IPv6-only EC2 can deploy without issue.
- Consider adding error handling and notifications to the script for production use.
