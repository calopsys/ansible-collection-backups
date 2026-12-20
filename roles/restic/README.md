# Restic Role

This role installs, manages and configures restic on Debian systems.

## Usage

### Basic Backup

Back up two directories to an S3 repository:

```yaml
- name: "Deploy restic backup."
  hosts: all
  become: true
  roles:
    - role: calopsys.backups.restic
      vars:
        calopsys_restic_repository: "s3:https://s3.example.com/backups"
        calopsys_restic_password: "{{ vault_restic_password }}"
        calopsys_restic_s3_access_key: "{{ vault_restic_s3_access_key }}"
        calopsys_restic_s3_secret_key: "{{ vault_restic_s3_secret_key }}"
        calopsys_restic_files:
          - /etc
          - /var/log
```

### Alerts and Retention

Send alerts to Mattermost and change the retention policy:

```yaml
calopsys_restic_alert_enabled: true
calopsys_restic_alert_mattermost_webhook: "https://mattermost.example.com/hooks/abc"
calopsys_restic_forget_keep_daily: 14
```

## Variables

See `REFERENCE.md` for complete variable documentation.
