# AWX Setup Notes

This repository can be run directly with `ansible-playbook` or registered as an AWX project. The steps below cover the minimal AWX configuration.

## 1. Project

- Name: `awx-ops-playbooks`
- Source Control Type: `Git`
- Source Control URL: repository URL for `awx-ops-playbooks`
- Branch: `main`
- Optional: enable **Update Revision on Launch** if you want AWX to pull the latest commit before each job run.

If your execution environment does not already include `ansible.posix` and `community.general`, AWX installs them automatically from `requirements.yml` during project sync when collection downloads are allowed.

## 2. Credentials

Create a **Machine** credential for Linux targets:

- SSH Username: service account (for example `ops`)
- SSH Private Key: dedicated key for automation
- Privilege Escalation Method: `sudo` (only required for playbooks that write to root-owned directories such as `/var/backups/config` or delete root-owned log files)

For Windows targets under `[windows_servers]`, create a separate Machine credential with WinRM username/password or Kerberos ticket and configure a Windows-capable execution environment.

## 3. Inventory

Create an inventory (for example `lab-servers`) and either:

- Source it from this project at `inventories/example/hosts.ini` as a starting template, or
- Maintain real hosts in a separate inventory repository / dynamic inventory source (such as NetBox) matching the groups `linux_servers`, `web_servers`, and `windows_servers`.

Define host or group variables in AWX for path lists:

```yaml
tls_cert_paths:
  - /etc/ssl/certs/example-app.pem
log_cleanup_paths:
  - /var/log/app
backup_paths:
  - /etc/nginx
  - /etc/systemd/system
backup_dest: /var/backups/config
```

## 4. Job Templates

Create one job template per playbook:

| Template name | Playbook | Limit / Group | Check mode |
| --- | --- | --- | --- |
| `ops-healthcheck` | `playbooks/healthcheck.yml` | `linux` | Safe to run in `Check` or `Run` |
| `ops-tls-expiry-check` | `playbooks/tls_expiry_check.yml` | `web_servers` | Safe to run in `Check` or `Run` |
| `ops-log-cleanup` | `playbooks/log_cleanup.yml` | `linux` | Start with `Check` and `apply_cleanup: false` |
| `ops-config-backup` | `playbooks/config_backup.yml` | `linux` | Use `Run` to write archives |

## 5. Survey Fields

Attach surveys to the templates that accept operator overrides:

| Job Template | Variable | Type | Default | Notes |
| --- | --- | --- | --- | --- |
| `ops-log-cleanup` | `apply_cleanup` | Multiple Choice (`false`, `true`) | `false` | Must be `true` and job must not be in check mode to delete files |
| `ops-log-cleanup` | `log_retention_days` | Integer | `14` | Minimum file mtime age in days |
| `ops-tls-expiry-check` | `tls_warn_days` | Integer | `30` | Threshold in days before a `WARNING:` line is printed |

Avoid setting `apply_cleanup` to `true` on scheduled runs unless the target `log_cleanup_paths` list has been reviewed in dry-run output first.
