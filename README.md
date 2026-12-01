# ansible-playbooks

Ansible playbooks for deploying and configuring monitoring agents on Linux hosts.

## Content
- `zabbix-agent.yml`: installs Zabbix Agent 2 on Debian/Ubuntu hosts and points it to a Zabbix server

## Usage
    ansible-playbook -i inventory.ini zabbix-agent.yml -e zabbix_server=zabbix.example.com

Requires the Zabbix apt repository to be configured on the target hosts.
