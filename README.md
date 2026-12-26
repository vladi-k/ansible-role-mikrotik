ansible-role-mikrotik
====

An Ansible role for declaratively configuring MikroTik RouterOS devices using the RouterOS API.

The role uses YAML variables to manage selected RouterOS configuration sections. Configuration is organized into separate variables, allowing each section to be maintained independently.

## Requirements

- Ansible Core
- Python dependencies required by the RouterOS collection
- `community.routeros` collection
- `ansible.netcommon` collection

For certificate transfers, the role uses `network_cli` and SFTP. The Ansible controller must have a supported SSH backend installed, such as `ansible-pylibssh`.

Tested with:

- RouterOS 7.24.7
- ansible-core 2.21.7
- community.routeros 3.24.1

## Role Variables

### Connection

The following variables configure the connection to the MikroTik device:

| Variable | Description |
|---|---|
| `mikrotik_host` | MikroTik IP address or hostname |
| `mikrotik_username` | RouterOS username |
| `mikrotik_password` | RouterOS password |

The playbook targets `localhost` because configuration is performed through the RouterOS API.

Example inventory (`inventory/mikrotik`):

```ini
[mikrotik]
localhost ansible_connection=local
```

### Configuration

Configuration is defined using separate `mikrotik_*` variables. Each variable corresponds to a RouterOS configuration path.

The role currently supports:

| Variable | RouterOS path |
|---|---|
| `mikrotik_interface_bridges` | `/interface bridge` |
| `mikrotik_interface_bridge_ports` | `/interface bridge port` |
| `mikrotik_interface_bridge_vlans` | `/interface bridge vlan` |
| `mikrotik_interface_vlans` | `/interface vlan` |
| `mikrotik_interface_ovpn_clients` | `/interface ovpn-client` |
| `mikrotik_interface_lists` | `/interface list` |
| `mikrotik_interface_list_members` | `/interface list member` |
| `mikrotik_ip_addresses` | `/ip address` |
| `mikrotik_ip_pools` | `/ip pool` |
| `mikrotik_ip_dhcp_clients` | `/ip dhcp-client` |
| `mikrotik_ip_dhcp_servers` | `/ip dhcp-server` |
| `mikrotik_ip_dhcp_server_networks` | `/ip dhcp-server network` |
| `mikrotik_ip_dhcp_server_leases` | `/ip dhcp-server lease` |
| `mikrotik_ip_dhcp_server_options` | `/ip dhcp-server option` |
| `mikrotik_ip_dns_statics` | `/ip dns static` |
| `mikrotik_ip_dns` | `/ip dns` |
| `mikrotik_ip_firewall_filters` | `/ip firewall filter` |
| `mikrotik_ip_firewall_nats` | `/ip firewall nat` |
| `mikrotik_ip_services` | `/ip service` |
| `mikrotik_ip_ssh` | `/ip ssh` |


Only configuration sections with a defined, non-empty variable are processed.

It is recommended to keep configuration in separate YAML files under `group_vars` or `host_vars`.

Example directory structure:

```text
inventory/
└── mikrotik

group_vars/
└── mikrotik/
    ├── ip_addresses.yml
    ├── ip_dhcp_server_leases.yml
    ├── ip_dns.yml
    ├── ip_dns_statics.yml
    ├── ip_firewall_filters.yml
    ├── ip_firewall_nats.yml
    ├── ip_pools.yml
    ├── ip_services.yml
    └── interface_ovpn_clients.yml
```

Example configuration (`group_vars/mikrotik/ip_dns_statics.yml`):

```yaml
---
mikrotik_ip_dns_statics:
  - name: freedns.controld.com
    address: 76.76.2.11
```

Example DNS configuration (`group_vars/mikrotik/ip_dns.yml`):

```yaml
---
mikrotik_ip_dns:
  - servers: ""
    use-doh-server: https://freedns.controld.com/p2
    verify-doh-cert: true
    allow-remote-requests: true
```

When configuring DNS-over-HTTPS, make sure the required CA certificate is imported and trusted before enabling certificate verification. Also configure a static DNS entry for the DoH hostname if it must be resolved before the DoH service becomes available.

### Configuration behavior

By default, the role uses non-destructive configuration:

- Existing entries matching the supplied configuration are updated.
- Missing entries are added.
- Entries not specified in the YAML configuration are left untouched.
- Properties not specified in the YAML configuration are left untouched.

Some configuration sections support additional options:

| Option | Description |
|---|---|
| `match_by` | Identifies existing entries using one or more fields. Useful when an entry must be updated even if other properties change. |
| `ensure_order` | Enforces the order and complete content of a configuration section. Entries not specified in the YAML configuration may be removed. |
| `ignore_builtin` | Controls whether built-in entries are excluded from matching. |

Example using `match_by`:

```yaml
- variable: mikrotik_ip_dns_statics
  path: ip dns static
  match_by:
    - name
```

Example using `ensure_order`:

```yaml
- variable: mikrotik_ip_firewall_filters
  path: ip firewall filter
  ensure_order: true
```

**Important:** When `ensure_order` is enabled, the YAML configuration becomes authoritative for that section. Include all entries that should remain on the device. Use particular care with firewall rules to avoid losing remote access.

The `/ip service` section uses matching by service name, allowing selected built-in services to be modified without managing the entire service list.

## Certificates

Certificates can be defined using the `mikrotik_certs` variable.

The role supports uploading and importing certificate files, including:

- `.crt` files containing CA or other certificates.
- `.p12` files containing a certificate and its private key.

Example:

```yaml
---
mikrotik_certs:
  - src: files/certificates/doh-ca.crt.vault
    dest: doh-ca.crt
    name: doh-ca
    trusted: true

  - src: files/certificates/vpn-client.p12.vault
    dest: vpn-client.p12
    name: vpn-client
    passphrase: "{{ vault_mikrotik_cert_passphrase }}"
    trusted: false
```

The CA certificate in this example must be the appropriate trust anchor for the DoH server's TLS certificate. The exact CA certificate depends on the certificate chain presented by the DoH provider.

Encrypted certificate files can be stored using Ansible Vault.

Decrypted certificate files are temporarily created in `/dev/shm` on the Ansible controller and removed after processing.

Certificates are checked by name before import. Existing certificates with the same name are skipped.

Certificate processing is skipped when Ansible runs in check mode.

## Dependencies

None.

## Example Playbook

```yaml
---
- name: Configure MikroTik
  hosts: localhost
  gather_facts: false

  vars_prompt:
    - name: mikrotik_password
      prompt: MikroTik password
      private: true

  roles:
    - ansible-role-mikrotik
```

Run the playbook:

```bash
ansible-playbook -i inventory/mikrotik playbook.yml
```

Run in check mode:

```bash
ansible-playbook -i inventory/mikrotik playbook.yml --check --diff
```

Certificate processing is skipped in check mode.

## License

GPLv3

## Author Information

Vladimir Vasilev (@vladi-k)
