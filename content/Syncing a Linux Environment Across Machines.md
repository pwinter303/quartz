---
category: Computer
subcategory: Cloud, Servers & DevOps
publish: true
---
A reusable, theoretical approach for keeping Linux dev environments (Python, git,
AWS, MySQL, shell config) in sync across multiple machines, now and in the future.

## Core Principle: Treat Your Environment as Code

Everything that defines your environment should live in version control, so
"setting up a new machine" becomes "clone a repo and run a script."

There are four distinct categories, and each has a different right answer. Don't
try to solve them all with one mechanism.

| Category | Example | Sync mechanism | Commit secrets? |
|---|---|---|---|
| Dotfiles / config | `.bashrc`, aliases, `.gitconfig` | Git repo (dotfiles) | No |
| System packages | git, mysql-client, awscli | Install script / package manifest | No |
| Python environments | venv modules | `requirements.txt` / `pyproject.toml` per project | No |
| Secrets | SSH keys, AWS creds | Secret manager / manual secure copy | Never |

---

## 1. Dotfiles → a Git Repo (the foundation)

This is how you copy aliases, prompt config, git config, etc.

### Option A — Bare repo (no symlinks, nothing to install)

[[BitBucket]] - Need to set up ssh on the new laptop, and add ssh keys to bitbucket so the new laptop can access the BB repos

```bash
# On your current machine, one-time setup
git init --bare "$HOME/.dotfiles"
alias dot='git --git-dir=$HOME/.dotfiles --work-tree=$HOME'
dot config status.showUntrackedFiles no
dot add .bashrc .gitconfig .zshrc .zprofile
dot commit -m "initial dotfiles"
## Example
## dot remote add origin git@github.com:you/dotfiles.git
## Mine: -- NOTE: You must create the dotfiles repo on BitBucket FIRST!
dot remote add origin git@bitbucket.org:pauls_workspace/dotfiles.git
dot push -u origin main

# On a NEW machine
# Example
#git clone --bare git@github.com:you/dotfiles.git "$HOME/.dotfiles"
git clone --bare git@bitbucket.org:pauls_workspace/dotfiles.git "$HOME/.dotfiles"
alias dot='git --git-dir=$HOME/.dotfiles --work-tree=$HOME'
dot checkout
```


### Option B — Symlink / templating manager

`GNU Stow`, `chezmoi`, or `yadm`. **chezmoi** is the most popular for
multi-machine setups because it handles **machine-specific differences** via
templates (e.g., a work email in `.gitconfig` on one box, personal on another)
and has built-in secret handling. That templating is the key feature when you
have multiple environments.

### Key habit (regardless of tool)

Move your aliases into `~/.bash_aliases` — the stock Ubuntu `.bashrc` already
sources it automatically:

```bash
if [ -f ~/.bash_aliases ]; then
    . ~/.bash_aliases
fi
```

Keep the OS-provided `.bashrc` mostly stock and put *your* customizations in
separate sourced files. That way an OS upgrade regenerating `.bashrc` never
clobbers your work.

---

## 2. System Packages → declarative install script

Don't rely on remembering what you installed. Maintain a bootstrap script in the
same dotfiles repo:

```bash
#!/usr/bin/env bash
# bootstrap.sh — idempotent, safe to re-run
set -euo pipefail

sudo apt-get update
sudo apt-get install -y \
  git curl unzip build-essential \
  python3 python3-pip python3-venv pipx \
  mysql-client

# AWS CLI v2 (not in apt; official installer)
if ! command -v aws >/dev/null; then
  curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o /tmp/awscliv2.zip
  unzip -q /tmp/awscliv2.zip -d /tmp
  sudo /tmp/aws/install
fi
```

To capture what you *currently* have as a starting manifest:

```bash
apt-mark showmanual > packages.txt     # your explicitly-installed apt packages
```

Then curate that list by hand — don't blindly reinstall everything, as a lot of
it is base OS cruft (`ubuntu-minimal`, `ubuntu-standard`, etc.).

---

## 3. Python Environments → never copy the venv, recreate it

This is the most important mindset shift. **A venv is not portable** — it
contains absolute paths and compiled binaries tied to the machine. Copying
`.venv/` across machines will break. Instead, commit the *declaration* and
recreate.

### Per project, commit one of:

```bash
# Simple approach
pip freeze > requirements.txt          # exact pinned versions (reproducible)

# On the new machine, per project
###python3 -m venv venv
python3.14 -m venv venv
source venv/bin/activate
##pip install -r requirements.txt
pip install -r requirements-venv.txt
```

### Better long-term

Use a tool that separates "what I asked for" from "the full locked set":

- **uv** (fastest, modern) — `uv.lock` + `pyproject.toml`, recreates envs in seconds
- **Poetry** / **pipenv** — `poetry.lock` / `Pipfile.lock`

### Global CLI tools

For global CLI tools (not project deps), use `pipx` so they get isolated venvs
you can list and reinstall:

```bash
pipx list > pipx-packages.txt
```

### Consistent Python versions

If you want consistent Python *versions* across machines (not just packages),
add `pyenv` to your bootstrap and commit a `.python-version` file.

---

## 4. Secrets → never in Git

Keep these out of your dotfiles repo entirely:

- **SSH keys** (`~/.ssh/id_*`): generate fresh per machine ideally, or copy
  manually over a secure channel. Commit only `~/.ssh/config` (sanitized).
- **AWS credentials** (`~/.aws/credentials`): don't store long-lived keys at all
  if you can avoid it. Prefer **AWS SSO / IAM Identity Center**
  (`aws configure sso`) — then only `~/.aws/config` needs syncing (safe to
  commit, no secrets) and you authenticate per machine via browser login. This
  is the single biggest win for multi-environment AWS work.
- **MySQL passwords**: use `~/.mylogin.cnf` (encrypted) or a secret manager, not
  plaintext `.my.cnf` in a repo.

Add a `.gitignore` in the dotfiles repo covering `*.pem`, `*_rsa`,
`.aws/credentials`, `.env`, etc. as a safety net.

---

## Suggested Repo Layout

```
dotfiles/
├── bootstrap.sh          # installs system packages + tools
├── install.sh            # symlinks/applies dotfiles (or use chezmoi/stow)
├── .gitignore            # blocks secrets
├── home/
│   ├── .bash_aliases     # YOUR aliases live here
│   ├── .gitconfig        # (templated if using chezmoi)
│   ├── .inputrc
│   └── .ssh/config
├── packages/
│   ├── apt.txt
│   └── pipx.txt
└── README.md             # "new machine: clone, run bootstrap.sh, run install.sh"
```

---

## Recommended Stack (for multiple future environments)

Given the goal of reuse across multiple environments with potential per-machine
differences (work vs personal, different OSes):

1. **chezmoi** for dotfiles — templating handles the "slightly different per
   machine" problem that plain git repos don't.
2. **A committed `bootstrap.sh`** for system packages + AWS CLI / mysql-client.
3. **uv** (or Poetry) per-project with committed lockfiles — recreate venvs,
   never copy them.
4. **AWS SSO** instead of static credentials — removes the hardest secret-sync
   problem.
5. **SSH keys generated per machine**, registered to GitHub/servers individually
   (more secure than copying one key everywhere).

### New-machine flow

```
install chezmoi
chezmoi init --apply your-repo
run bootstrap.sh
aws configure sso
per-project: uv sync
```
