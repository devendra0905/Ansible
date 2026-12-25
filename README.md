# AnsibleLabs

Ansible learning and lab repository covering YAML playbooks, role structures, inventories, and CLI commands under `devendra0905`.

## Repository Structure

- `ansible-commands.txt` — Important Ansible CLI commands reference
- `ansible-httpd.yaml` — Playbook to install and configure HTTPD web server
- `ansible-project` — Ansible project structure and lab configuration
- `.github/workflows/` — Centralized CI/CD, lint, security scan, and `gh-pages` workflows
- `README.md` — Project overview and documentation
- `releasenotes.md` — Release notes and update history

## Branch Strategy

- `master` — protected production/main branch
- `release` — working branch for changes and Pull Requests
- `gh-pages` — auto-generated release notes site

## Quick Start

```bash
ansible all -m ping
ansible-playbook ansible-httpd.yaml
```

---

For any query, please contact: [singh.devops2107@gmail.com](mailto:singh.devops2107@gmail.com)
