# awx-ops-playbooks

Practical Ansible playbooks for routine Linux operations, written to run from the CLI or as AWX job templates.

## What It Does

- `playbooks/healthcheck.yml`: read-only check of memory usage (`/proc/meminfo`), mount utilization, uptime, and failed systemd units via `roles/common_healthcheck`.
- `playbooks/tls_expiry_check.yml`: reads `.pem` and `.crt` expiration dates with `openssl x509 -enddate`, computes days remaining, and prints `WARNING:` when below `tls_warn_days`.
- `playbooks/log_cleanup.yml`: lists aged log files under `log_cleanup_paths` older than `log_retention_days`; deletes files only when `apply_cleanup=true` and `--check` is not set.
- `playbooks/config_backup.yml`: creates a timestamped `.tar.gz` archive of `backup_paths` inside `backup_dest` and writes a matching `.sha256` sidecar file.

## Repository Layout

```text
.
├── ansible.cfg
├── requirements.yml
├── group_vars/
│   └── all.yml
├── inventories/
│   └── example/
│       └── hosts.ini
├── roles/
│   └── common_healthcheck/
│       └── tasks/
│           └── main.yml
├── playbooks/
│   ├── healthcheck.yml
│   ├── tls_expiry_check.yml
│   ├── log_cleanup.yml
│   └── config_backup.yml
├── docs/
│   └── awx-setup.md
└── .github/
    └── workflows/
        └── ci.yml
```

## Pairing With Other Ops Tools

```text
+--------------------+     host inventory      +--------------------+
| netbox-drift-audit | ----------------------> | awx-ops-playbooks  |
+--------------------+                         | (health, TLS,      |
                                               |  logs, backups)    |
+---------------------+   actionable alerts    +--------------------+
| service-desk-triage | <---------------------  warnings / reports
+---------------------+
```

## Usage

Syntax checks:

```bash
ansible-playbook --syntax-check -i inventories/example/hosts.ini playbooks/healthcheck.yml
```

Run against an inventory:

```bash
ansible-playbook -i inventories/example/hosts.ini playbooks/healthcheck.yml --check
ansible-playbook -i inventories/example/hosts.ini playbooks/tls_expiry_check.yml -e '{"tls_cert_paths":["/etc/ssl/certs/app.pem"],"tls_warn_days":30}'
ansible-playbook -i inventories/example/hosts.ini playbooks/log_cleanup.yml -e '{"log_cleanup_paths":["/var/log/app"],"log_retention_days":14}' --check
ansible-playbook -i inventories/example/hosts.ini playbooks/config_backup.yml -e '{"backup_paths":["/etc/nginx"]}' --become
```

To delete aged logs explicitly:

```bash
ansible-playbook -i inventories/example/hosts.ini playbooks/log_cleanup.yml -e '{"log_cleanup_paths":["/var/log/app"],"log_retention_days":14,"apply_cleanup":true}'
```

For AWX project, credential, inventory, job template, and survey settings, see [docs/awx-setup.md](docs/awx-setup.md).

## Requirements

- `ansible-core` (Python 3 on the control node)
- `openssl`, `tar`, and `awk` on target Linux hosts (plus `systemctl` for failed unit checks)
- Collections listed in `requirements.yml` (`ansible.posix`, `community.general`) if you extend the playbooks; the included playbooks only use `ansible.builtin`.

## Limitations

- Linux-focused defaults: `[windows_servers]` is included in the example inventory as a WinRM placeholder only, and the included playbooks target Linux hosts.
- No automatic reboots, package upgrades, or service restarts.
- `host_key_checking = False` is set in `ansible.cfg` for lab and example use only; enable host key verification for production inventories.
- `tls_expiry_check.yml` and `log_cleanup.yml` print warnings and candidates rather than failing the play automatically.
