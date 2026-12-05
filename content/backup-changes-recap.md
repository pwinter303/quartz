---
category: Computer
subcategory: Cloud, Servers & DevOps
publish: true
---
# Backup Changes Recap — 2026-06-03

Used KIRO to overhaul how backups are done on ec2 and added obsidian to the backups
## Goal
- Add daily/weekly/monthly backups of the Obsidian vault (`notes-wiki-112107364332`) stored in a separate bucket from the live vault
- Replace the manual deletion logic in the EC2 backup script with S3 lifecycle rules
- Keep monthly EC2 backups permanently (lesson learned from past data corruption incident)

---

## 1. `backup-to-s3.sh` (on EC2)

### Removed
- PERM/TEMP prefix logic based on day of month
- Manual `s3cmd del` block that deleted backups older than 2 weeks

### Changed
- EC2 backups now upload to structured prefixes instead of the root of `storage-plw`:
  - `ec2/daily/YYYY-MM-DD/` — on all days except the 1st
  - `ec2/monthly/YYYY-MM-DD/` — on the 1st of each month
- `TodayDate` format changed from `%y-%m-%d` (2-digit year) to `%Y-%m-%d` (4-digit year)

### Added
- Obsidian vault backup block at the end of the script using `aws` CLI (uses EC2 instance role, no config file needed):
  - Copies `s3://notes-wiki-112107364332/` → `s3://storage-plw/obsidian/daily/YYYY-MM-DD/` every day
  - Copies to `obsidian/weekly/YYYY-MM-DD/` on Sundays
  - Copies to `obsidian/monthly/YYYY-MM-DD/` on the 1st of each month

---

## 2. S3 Lifecycle Rules on `storage-plw`

Applied via `aws s3api put-bucket-lifecycle-configuration`. Replaces the old single rule (`TEMP` prefix, 15-day expiry).

| Rule ID            | Prefix              | Expires After |
| ------------------ | ------------------- | ------------- |
| `obsidian-daily`   | `obsidian/daily/`   | 7 days        |
| `obsidian-weekly`  | `obsidian/weekly/`  | 21 days       |
| `obsidian-monthly` | `obsidian/monthly/` | 365 days      |
| `ec2-daily`        | `ec2/daily/`        | 14 days       |
| ec2-monthly        | `ec2/monthly/`      | 365 days      |

---

