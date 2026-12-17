# Ansible — LMS VM bootstrap

Full steps: **[docs/sop-lms-vm-github-actions.md](../../docs/sop-lms-vm-github-actions.md)**

## Example files (copy → edit → keep local)

| Example | Copy to | Purpose |
|---------|---------|---------|
| [inventory.example.yml](inventory.example.yml) | `inventory.yml` | VM IP, SSH user, optional key path |
| [files/.env.production.example](files/.env.production.example) | `files/.env.production` | Production secrets for Docker Compose |
| [files/.env.lab-password.example](files/.env.lab-password.example) | `files/.env.lab-password` | Terminal lab `sudo` password for learners |

```bash
cd deploy/ansible
cp inventory.example.yml inventory.yml
cp files/.env.production.example files/.env.production
cp files/.env.lab-password.example files/.env.lab-password
# Edit the three files, then:
ansible-galaxy collection install -r requirements.yml
ansible-playbook -i inventory.yml playbook.yml --ask-become-pass
```

`inventory.yml`, `files/.env.production`, and `files/.env.lab-password` are gitignored.