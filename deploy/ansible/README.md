# Ansible — LMS VM bootstrap (GHCR pull mode)

Full steps: **[docs/sop-lms-vm-github-actions.md](../../docs/sop-lms-vm-github-actions.md)**

The VM does **not** run `docker compose build`. Images are built on GitHub-hosted runners and pushed to **GHCR**; Ansible runs `docker compose pull` + `up -d`.

## Prerequisite checklist (on your Ansible control machine)

Do these **once** before `ansible-playbook`:

### 1. GHCR pull token (private packages)

1. GitHub → **Settings** → **Developer settings** → **Personal access tokens** → **Tokens (classic)** → **Generate new token**.
2. Name: `lms-vm-ghcr-pull`, scope **`read:packages`** only. Copy the `ghp_…` token.

**Verify:** token saved; GitHub will not show it again.

Also add repo **Actions secrets** (for deploy workflow on the self-hosted runner):

| Secret | Value |
|--------|--------|
| `GHCR_USERNAME` | Your GitHub username |
| `GHCR_TOKEN` | Same PAT (or another `read:packages` token) |

### 2. Images on GHCR (must exist before VM provision)

1. Merge/push **`main`** with `.github/workflows/ci.yml` (publish job).
2. **Actions** → confirm **CI** is green and **Publish images to GHCR** ran.
3. Repo **Packages** (or org packages) should list:

   - `ghcr.io/verventech/verventech-lms-api:latest`
   - `ghcr.io/verventech/verventech-lms-web:latest`
   - (plus interview-agent, transcriber, lab-runner, lab-linux)

**Verify:** latest cloud build finished green; packages visible.

### 3. GitHub deploy key + runner token

| Item | Action |
|------|--------|
| Deploy key | `~/.ssh/verventech_lms_deploy` mode `600`; `.pub` added as **read-only** deploy key on `verventech/verventech-lms` |
| Runner token (optional) | Repo → **Settings** → **Actions** → **Runners** → **New** → copy `--token` (~1 hour) |

### 4. Local Ansible files

**On the Ansible control server** you typically use a separate **`ansible-playbooks`** repo (not a full `verventech-lms` clone). Keep playbooks in sync with [`verventech-lms/deploy/ansible`](.) when the LMS repo changes.

Example layout after clone:

```text
~/ansible_projects/ansible-playbooks/verventech-lms/deploy/ansible/
  playbook.yml
  inventory.yml          # you create from inventory.example.yml
  files/.env.production  # gitignored
  roles/ ...
```

```bash
cd ~/ansible_projects/ansible-playbooks/verventech-lms/deploy/ansible
cp inventory.example.yml inventory.yml
cp files/.env.production.example files/.env.production
cp files/.env.lab-password.example files/.env.lab-password   # optional
# Edit inventory.yml (ansible_host: 192.168.1.50) and files/.env.production
```

**Verify:**

```bash
ls -l inventory.yml files/.env.production ~/.ssh/verventech_lms_deploy
```

`files/.env.production` must include at least `CREDENTIALS_ENCRYPTION_KEY`, `POSTGRES_PASSWORD`, `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET`, `PUBLIC_BASE_URL`, `LIVEKIT_NODE_IP`.

`inventory.yml`, `files/.env.production`, and `files/.env.lab-password` are gitignored.

## Run the playbook

```bash
ansible-galaxy collection install -r requirements.yml
ansible-playbook -i inventory.yml playbook.yml --syntax-check
ansible-playbook -i inventory.yml playbook.yml --ask-pass --ask-become-pass
```

### Prompts (example: VM `192.168.1.50`, control user `verventech`)

| Prompt | Enter |
|--------|--------|
| SSH password | Ubuntu user password on `192.168.1.50` |
| BECOME password | Same (or Enter if passwordless sudo) |
| `lms_deploy_key_local_path` | `/home/verventech/.ssh/verventech_lms_deploy` |
| `lms_unix_password` | New `lms` password, or Enter to skip |
| `copy_env_from_local` | Enter (yes) |
| `ghcr_username` | Your GitHub username |
| `ghcr_token` | `ghp_…` with `read:packages` |
| `github_runner_registration_token` | Runner token, or Enter to skip |
| `github_runner_labels` | Enter (default labels) |

## Verify

```bash
ssh ubuntu@192.168.1.50 "sudo -u lms -H bash -lc 'cd /opt/verventech-lms && docker compose ps'"
curl -s http://192.168.1.50/health
```

Expect `PLAY RECAP` `failed=0`, containers **Up** / **healthy**, `/health` OK.

After Mac backup restore:

```bash
sudo -u lms bash -lc 'cd /opt/verventech-lms && ./scripts/restore.sh /path/to/lms-backup-...'
```