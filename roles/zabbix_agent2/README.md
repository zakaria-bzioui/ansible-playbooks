# Role: zabbix_agent2

Installs and configures Zabbix Agent 2 on Debian and Ubuntu.

## Requirements
- Ansible 2.14 or newer
- The Zabbix apt repository configured on the target (see https://www.zabbix.com/download)

## Main variables
See `defaults/main.yml` for the full list.

| Variable | Default | Purpose |
|----------|---------|---------|
| `zabbix_agent2_server` | `127.0.0.1` | Server or proxy allowed for passive checks |
| `zabbix_agent2_server_active` | same as server | Server or proxy for active checks |
| `zabbix_agent2_hostname` | inventory name | Host name in Zabbix |
| `zabbix_agent2_host_metadata` | empty | Metadata for auto-registration |
| `zabbix_agent2_tls_psk_enabled` | `false` | Enable PSK encryption |

## Example
```yaml
- hosts: monitored_linux
  become: true
  roles:
    - role: zabbix_agent2
      vars:
        zabbix_agent2_server: zabbix.example.com
        zabbix_agent2_host_metadata: "linux web"
```
