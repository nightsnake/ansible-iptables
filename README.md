# ansible-firewall

An Ansible role that installs and configures an `iptables`/`ip6tables`-based
firewall for Linux (Debian/Ubuntu and RHEL/Rocky/AlmaLinux/Fedora), with
optional [IPSet](https://ipset.netfilter.org/) management.

The firewall is applied through a generated `/etc/firewall.bash` script run by a
`firewall` service (systemd unit or SysV init), so you can control it with
`service firewall [start|stop|restart|status]`.

Originally based on
[geerlingguy.firewall](https://github.com/geerlingguy/ansible-role-firewall).

## Features

* Simple iptables firewall that opens only the ports you declare.
* IPv4 (`iptables`) and IPv6 (`ip6tables`) support, with automatic detection of
  whether IPv6 netfilter is actually available.
* Custom rules for IPv4 and IPv6 — without repeating the `iptables`/`ip6tables`
  binary name in the vars.
* **Syntax validation** of custom rules: any source/destination that is not a
  valid IP address or network (e.g. a hostname or NXDOMAIN) fails the run.
* **IPSet management** — create, update and (optionally) flush ipsets, with
  idempotent add/remove of entries and a restore unit for persistence across
  reboots.
* Disable conflicting firewalls (`ufw`, `firewalld`, `nftables`).
* Port forwarding via NAT `REDIRECT`.

## Requirements

* Ansible-core **2.14+** and the `ansible.utils` collection
  (`ansible-galaxy collection install ansible.utils`).
* Root access — run with `become: true`.
* The `iptables` package (installed automatically); `ipset` is installed
  automatically when ipsets are configured.

## Role variables

### Service control

| Variable | Default | Description |
| --- | --- | --- |
| `firewall_state` | `started` | Desired state of the firewall service. |
| `firewall_enabled_at_boot` | `true` | Enable the firewall service at boot. |
| `firewall_flush_rules_and_chains` | `true` | Flush all rules/chains before applying. Set to `false` if another tool (e.g. Docker) manages iptables. |

### Open ports and forwarding

| Variable | Default | Description |
| --- | --- | --- |
| `firewall_allowed_tcp_ports` | `["22"]` | TCP ports to open for incoming traffic. |
| `firewall_allowed_udp_ports` | `[]` | UDP ports to open for incoming traffic. |
| `firewall_forwarded_tcp_ports` | `[]` | Forward `src` → `dest` TCP ports (`- { src: "80", dest: "8080" }`). |
| `firewall_forwarded_udp_ports` | `[]` | Forward `src` → `dest` UDP ports. |

### Custom rules

| Variable | Default | Description |
| --- | --- | --- |
| `firewall_additional_rules` | `[]` | Extra IPv4 rules (see format below). |
| `firewall_ip6_additional_rules` | `[]` | Extra IPv6 rules. |
| `firewall_block_rules` | `[]` | IPv4 rules applied before the port rules. |

Custom rules are written **without** the binary name — the role prepends
`iptables` for IPv4 rules and `ip6tables` for IPv6 rules:

```yaml
firewall_additional_rules:
  - "-A INPUT -p tcp -m tcp --dport 3306 -s 214.192.48.21 -j ACCEPT"
  - "-A INPUT -p tcp -m tcp --dport {{ zabbix_server_listenport }} -j ACCEPT"
```

Every `-s`/`-d` (or `--source`/`--destination`) value in these rules is
validated: if it is not a valid IP address or CIDR network (for example, a
hostname or NXDOMAIN value), the play fails with a clear error.

### Policies and logging

| Variable | Default | Description |
| --- | --- | --- |
| `firewall_default_drop_input` | `true` | Default INPUT policy is DROP. |
| `firewall_default_drop_forward` | `true` | Default FORWARD policy is DROP. |
| `firewall_default_drop_output` | `false` | Default OUTPUT policy is DROP. |
| `firewall_enable_ipv6` | `true` | Configure ip6tables rules. |
| `firewall_log_dropped_packets` | `false` | Log dropped packets (15/minute max). |

### Disable conflicting firewalls

| Variable | Default | Description |
| --- | --- | --- |
| `firewall_disable_firewalld` | `true` | Stop and disable firewalld (RHEL family). |
| `firewall_disable_ufw` | `true` | Stop and disable ufw (Ubuntu). |
| `firewall_disable_nftables` | `true` | Stop and disable the nftables service. |

### IPSet management

| Variable | Default | Description |
| --- | --- | --- |
| `firewall_ipset_list` | `[]` | Ipsets to create and manage. |
| `firewall_flush_ipsets` | `false` | Remove ipsets not defined in the list. |
| `firewall_ipset_packages` | `[ipset]` | Packages to install (overridden per OS). |
| `firewall_ipset_rules` | `[]` | iptables rules that reference ipsets. |

Each ipset entry accepts:

```yaml
firewall_ipset_list:
  - name: "blocked_networks"     # required
    type: "hash:net"             # optional, default "hash:net"
    list:                        # inline entries (mutually exclusive with file)
      - "192.168.1.0/24"
      - "10.0.0.1"
    # file: "path/on/controller.txt"   # alternatively, one entry per line
```

Entries are validated to be valid IP addresses or CIDR networks. The role is
**idempotent**: entries are added/removed to match the desired state, and
re-running the role produces no changes. The generated
`/etc/ipset/ipset.restore` file and `ipset-restore.service` persist the sets
across reboots.

`firewall_ipset_rules` creates iptables rules that reference the ipsets
(the rule is only applied when the ipset exists):

```yaml
firewall_ipset_rules:
  - ipset: "blocked_networks"
    action: "drop"       # drop | reject | accept
    protocol: "all"      # optional, default "all"
    chain: "INPUT"       # optional, default "INPUT"
```

## Example playbook

```yaml
- name: Configure firewall
  hosts: all
  become: true
  vars:
    firewall_allowed_tcp_ports:
      - "22"
      - "80"
      - "443"
    firewall_additional_rules:
      - "-A INPUT -p tcp -m tcp --dport 3306 -s 10.0.0.0/8 -j ACCEPT"
    firewall_ipset_list:
      - name: "blocked_networks"
        type: "hash:net"
        list:
          - "192.168.1.0/24"
          - "10.0.0.0/8"
    firewall_ipset_rules:
      - ipset: "blocked_networks"
        action: "drop"
  roles:
    - ansible-firewall
```

## Behaviour notes

* The firewall script is syntax-checked with `bash -n` before it is written,
  and IPv6 rules are only applied when `ip6tables` can actually talk to the
  kernel (so hosts with `ipv6.disable=1` or containers without IPv6 netfilter
  do not fail).
* Custom rule source/destination addresses are validated as valid IPs/CIDRs.
* Ipset entries are validated and managed idempotently.

## Testing (molecule)

Two [molecule](https://ansible.readthedocs.io/projects/molecule/) scenarios are
provided:

```bash
# Firewall script, custom rules and disabling of ufw/firewalld/nftables
molecule test -s default      # Debian 12 + Rocky Linux 9

# IPSet creation and idempotency
molecule test -s ipset        # Debian 12
```

The scenarios use the Docker driver with privileged, systemd-in-container
images (required for iptables/ipset netfilter access).

## License

MIT / BSD

## Author

Originally created in 2014 by [Jeff Geerling](https://www.jeffgeerling.com/);
extended and maintained by nightsnake.
