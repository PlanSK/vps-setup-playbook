# VPS Setup Ansible

Ansible playbook for initial configuration of a Debian 13 VPS.

## What is configured

- `base` — package updates, GRUB configuration, swap, BBR, `/etc/hosts`, disabling LLMNR when `systemd-resolved` is present
- `journald` — persistent journal, 500 MB limit
- `users` — admin user, zsh, Oh My Zsh, SSH authorized keys (including YubiKey)
- `ssh_hardening` — configurable SSH port, key-only authentication, root login restrictions, clean `sshd_config.d`, default SSH cryptographic algorithms
- `firewall` — nftables installation; firewall rules are configured individually for each host
- `fail2ban` — SSH jail with nftables ban actions
- `unattended_upgrades` — automatic package updates and security updates, automatic reboot at 02:00 when required
- `docker` — Docker CE, Compose plugin, Docker Registry mirrors (Timeweb and Google)

## Requirements

- Debian 13 target VPS
- Ansible Core >= 2.15 on the control machine
- `ansible`, `ansible-vault` and `ansible-galaxy` available in PATH
- `openssl` for generating the admin password hash when creating a new Vault file

Ansible must be installed separately. Required collections are installed automatically by `bootstrap.sh`.

## Quick start

Make the script executable and run it:

```bash
chmod +x bootstrap.sh
./bootstrap.sh
```

The script will interactively:

- install Ansible collections from `requirements.yml`
- create `.vault_pass` for Ansible Vault or reuse the existing file
- generate and encrypt `vault.yml` containing the admin password hash
- generate `main.yml` with swap size, SSH port and admin username
- collect VPS connection details and generate `hosts.yml`
- optionally create and edit `authorized_keys.pub`
- run `ansible-playbook --syntax-check`

For each VPS, the script requests:
- host name
- IP address or hostname
- SSH username
- authentication method: root password or private SSH key

Default values:
- Admin username: `admin`
- Swap size: `2 GB`
- SSH port: `1111`
- Initial SSH user: `root`

After bootstrap completes, run the playbook:

```bash
ansible-playbook playbooks/site.yml --ask-become-pass
```

To configure a specific host:

```bash
ansible-playbook playbooks/site.yml --limit vps1 --ask-become-pass
```

## Configuration

Local inventory settings:

- `inventories/production/group_vars/all/main.yml` — swap size, SSH port and admin username
- `inventories/production/group_vars/all/vault.yml` — encrypted secrets
- `inventories/production/hosts.yml` — VPS inventory and connection parameters

Role defaults provide public fallback values. Inventory variables override them.

## Idempotency

The playbook is designed to be idempotent. Repeated runs should not reapply unchanged configuration.

## Structure

```text
.
├── ansible.cfg
├── bootstrap.sh
├── requirements.yml
├── inventories/production/
│   ├── hosts.yml
│   └── group_vars/all/
│       ├── main.yml
│       └── vault.yml
├── playbooks/
│   └── site.yml
└── roles/
    ├── base/
    ├── journald/
    ├── users/
    ├── ssh_hardening/
    ├── firewall/
    ├── fail2ban/
    ├── unattended_upgrades/
    └── docker/
```

## Notes

- `hosts.yml`, `main.yml`, `vault.yml` and `.vault_pass` are generated locally and excluded from git via `.gitignore`.
- `umask 077` protects files created by `bootstrap.sh` from access by other local users.
- Example templates (`*.example`) are committed to the repository.
- `roles/users/files/authorized_keys.pub` is excluded from git; use `authorized_keys.pub.example` as a placeholder.
- The firewall role does not impose a universal nftables ruleset. Configure firewall policy separately for each VPS.
- The SSH port can be changed in `main.yml`; the public role default is `22`.
- Docker daemon uses Timeweb and Google registry mirrors.
