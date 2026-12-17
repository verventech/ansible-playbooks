# ansible-playbooks

Ansible control-repo for Verventech infrastructure. **Do not commit secrets** (`inventory.yml`, `files/.env.production`, `files/.env.lab-password`).

## Verventech LMS VM (GHCR pull mode)

Playbooks under **`deploy/ansible/`** provision Ubuntu **`192.168.1.50`** (or your `inventory.yml` host): Docker, clone `verventech-lms` on the VM, `docker compose pull` from GHCR, optional GitHub Actions runner.

**Prerequisites:** GHCR images published from [verventech-lms](https://github.com/verventech/verventech-lms) CI; deploy key on GitHub; `files/.env.production` on this host.

```bash
git clone git@github.com:verventech/ansible-playbooks.git
cd ansible-playbooks/deploy/ansible
cp inventory.example.yml inventory.yml
cp files/.env.production.example files/.env.production
# Edit inventory.yml and files/.env.production

ansible-galaxy collection install -r requirements.yml
ansible-playbook -i inventory.yml playbook.yml --ask-pass --ask-become-pass
```

Operational runbook (full detail): **verventech-lms** → `docs/sop-lms-vm-github-actions.md`.

Keep `deploy/ansible/` in sync with **verventech-lms** `deploy/ansible/` when the LMS repo changes on `main`.