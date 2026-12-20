<!-- BEGIN_ANSIBLE_DOCS -->
# Ansible Role: calopsys.backups.restic
Version: 1.0.3
This role installs, manages and configures restic on Debian systems.

Tags: backup, restic, s3, systemd

## Requirements

| Platform | Versions |
| -------- | -------- |
| Debian | trixie |

## Role Arguments

### Entrypoint: main

Install and configure a restic instance on Debian systems.

|Option|Description|Type|Required|Default|
|---|---|---|---|---|
| calopsys_restic_repository | The repository's path. Populates the RESTIC_REPOSITORY var value. For now this role only supports s3 repositories. | str | yes |  |
| calopsys_restic_password | The repository's password. Populates the RESTIC_PASSWORD var. | str | yes |  |
| calopsys_restic_s3_access_key | The access key for the S3 bucket. | str | yes |  |
| calopsys_restic_s3_secret_key | The secret key for the S3 bucket. | str | yes |  |
| calopsys_restic_files | A list containing the files to backup on the system. | list of `str` | yes |  |
| calopsys_restic_binary_path | Path to the restic binary. | str | no | `/usr/local/bin/restic` |
| calopsys_restic_force_install | Force the installation of restic even if the binary already exists. | bool | no | `False` |
| calopsys_restic_version | Version of restic to install. | str | no | `0.19.1` |
| calopsys_restic_config_dir | Path to the configuration directory of restic. | str | no | `/etc/restic` |
| calopsys_restic_cache_dir | Path to the cache directory of restic. | str | no | `/var/cache/restic` |
| calopsys_restic_backup_precmd | Command to add to the ExecStartPre field of the restic-backup systemd unit. | str | no |  |
| calopsys_restic_backup_timer | Systemd OnCalendar timer to trigger the restic-backup systemd unit. | str | no | `Mon..Sun 6:00:00` |
| calopsys_restic_forget_timer | Systemd OnCalendar timer to trigger the restic-forget systemd unit. | str | no | `Mon..Sun 18:00:00` |
| calopsys_restic_forget_keep_daily | Number of daily backups to keep. | int | no | `7` |
| calopsys_restic_forget_keep_weekly | Number of weekly backups to keep. | int | no | `4` |
| calopsys_restic_forget_keep_monthly | Number of monthly backups to keep. | int | no | `12` |
| calopsys_restic_forget_keep_yearly | Number of yearly backups to keep. | int | no | `0` |
| calopsys_restic_alert_enabled | Triggers the alerting configuration tasks. Alerts will happen if restic-backup systemd unit fails. | bool | no | `False` |
| calopsys_restic_alert_mattermost_webhook | The mattermost webhook URL to send alerts to. | str | no |  |
| calopsys_restic_setcap_read_search | Add the CAP_DAC_READ_SEARCH ambient capability to the backup systemd unit. This is used when we need the restic user to read anywhere in the system, to backup files from multiple users. | bool | no | `True` |
| calopsys_restic_manage_user | Controls whether the role manages the restic_user and restic_group (true) or if they're created externally (false). | bool | no | `True` |
| calopsys_restic_user | The unix user to create and start the backups with. | str | no | `restic` |
| calopsys_restic_group | The unix group to create associated to restic_user. | str | no | `{{ calopsys_restic_user }}` |
| calopsys_restic_home | Path to the home directory of the restic_user. | str | no | `/var/lib/restic` |

## Dependencies

None.

## Example Playbook

```yaml
- hosts: all
  tasks:
    - name: Importing role: calopsys.backups.restic
      ansible.builtin.import_role:
        name: calopsys.backups.restic
      vars:
        calopsys_restic_repository: # required, type: str
        calopsys_restic_password: # required, type: str
        calopsys_restic_s3_access_key: # required, type: str
        calopsys_restic_s3_secret_key: # required, type: str
        calopsys_restic_files: # required, type: list of `str`
```

## License

MIT

## Author and Project Information

Calopsys @ Calopsys

Issues: [tracker](https://github.com/calopsys/ansible-collection-backups/issues)
<!-- END_ANSIBLE_DOCS -->
