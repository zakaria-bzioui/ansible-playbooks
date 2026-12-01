# ansible-playbooks

Ansible code for rolling out monitoring agents on Linux fleets. Built for a supervision (NOC) workflow where Zabbix is the source of truth.

![lint](https://github.com/zakaria-bzioui/ansible-playbooks/actions/workflows/lint.yml/badge.svg)

## Layout
```
site.yml                      entry point
ansible.cfg                   project defaults
inventory/hosts.example.ini   inventory template
roles/zabbix_agent2/          Zabbix Agent 2 role (install, configure, PSK)
zabbix-agent.yml              original single-file playbook, kept for reference
```

## Quick start
```bash
cp inventory/hosts.example.ini inventory/hosts.ini
$EDITOR inventory/hosts.ini
ansible-playbook site.yml --check --diff     # dry run
ansible-playbook site.yml                    # apply
ansible-playbook site.yml --limit web01.example.com --tags zabbix
```

## Conventions
- One role per agent or service, all settings in `defaults/main.yml`.
- Fully qualified module names, `ansible-lint` profile `production`.
- Secrets (PSK values) go in Ansible Vault, never in the repository.
- Handlers restart the agent only when its configuration changes.

## Supported targets
Debian 11 and 12, Ubuntu 22.04 and 24.04 with the Zabbix apt repository enabled.

## Status
The role and CI are written to Zabbix 7.0 conventions. Run `--check` against a test host before production use.

## License
MIT
