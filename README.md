# ansible-role-autorestic

Installs [autorestic](https://github.com/cupcakearmy/autorestic) (a CLI wrapper around
[restic](https://restic.net/)) and configures a scheduled backup of `~/appdata` to a
Backblaze B2 S3 bucket, with optional extra paths, exclusions, and a healthcheck ping.

## What it does

1. Installs `bzip2` and `curl`.
2. Downloads autorestic and restic release archives for the host architecture and
   installs both binaries to `{{ autorestic_bin_dir }}`.
3. Templates `{{ autorestic_home }}/.autorestic.yml` (mode `0600`).
4. Installs a root crontab entry that runs `autorestic backup -a` and, if configured,
   pings a healthcheck URL on success.
5. Optionally persists binaries, config, and cron across reboots via `autorestic_persist_dir`.

## Requirements

- Ansible 2.14+
- Target host with:
  - the `autorestic_user` (default `ansible`) already present
  - `sudo`/become access for package install, binary install, and the root cron entry
- A Backblaze B2 bucket and an application key with read/write access
- Linux `amd64` or `arm64` host

## Role Variables

Defined in `defaults/main.yml`.

| Variable | Default | Description |
| --- | --- | --- |
| `access_key_id` | `""` | S3 / Backblaze key ID |
| `secret_access_key` | `""` | S3 / Backblaze application key (store in vault) |
| `bucket` | `""` | S3 bucket name used in the backend path |
| `backblazeb2` | `""` | S3 endpoint, e.g. `s3.us-west-002.backblazeb2.com` |
| `vm` | `""` | VM identifier; used in the backend path and location name |
| `remote_key` | `""` | restic repository password (store in vault) |
| `autorestic_user` | `"ansible"` | User that owns the config |
| `autorestic_home` | `"/home/{{ autorestic_user }}"` | Directory containing the autorestic config |
| `autorestic_appdata_path` | `"{{ autorestic_home }}/appdata"` | Appdata path to back up |
| `autorestic_manage_packages` | `true` | Install runtime dependencies with the system package manager |
| `autorestic_bin_dir` | `"/usr/local/bin"` | Binary installation directory |
| `autorestic_persist_dir` | `""` | Persistent flash directory (e.g. `/boot/config/autorestic`) |
| `autorestic_persist_boot_script` | `"/boot/config/go"` | Boot script hooked to restore binaries, config, and cron |
| `autorestic_version` | `"1.8.3"` | autorestic release version to install |
| `autorestic_checksum` | `""` | Optional sha256 checksum for the release archive (e.g. `sha256:...`) |
| `autorestic_restic_version` | `"0.20.0"` | restic release version to install |
| `autorestic_restic_checksum` | `""` | Optional sha256 checksum for the restic archive (e.g. `sha256:...`) |
| `autorestic_cron_time` | `"0 2 * * *"` | Backup schedule as a 5-field cron expression |
| `autorestic_healthcheck_url` | `""` | Optional URL pinged after a successful backup (e.g. `https://hc-ping.com/<uuid>`) |
| `autorestic_backup_excludes` | `[]` | Paths to exclude from the backup |
| `autorestic_extra_locations` | `[]` | Extra paths to include in the backup |

## Example Playbook

```yaml
- hosts: servers
  become: true
  roles:
    - role: ansible-role-autorestic
      vars:
        access_key_id: "{{ vault_b2_key_id }}"
        secret_access_key: "{{ vault_b2_app_key }}"
        bucket: "backup-pao"
        backblazeb2: "s3.us-west-002.backblazeb2.com"
        remote_key: "{{ vault_restic_password }}"
        vm: "paoslaptop"
        autorestic_extra_locations:
          - /home/ansible/documents
        autorestic_backup_excludes:
          - /home/ansible/appdata/cache
        autorestic_healthcheck_url: "https://hc-ping.com/00000000-0000-0000-0000-000000000000"
```

## Resulting configuration

`{{ autorestic_home }}/.autorestic.yml`:

- Backend `remote`: S3 at `{{ bucket }}/appdata-{{ vm }}` on `{{ backblazeb2 }}`
- Location `appdata_{{ vm }}`: backs up `autorestic_appdata_path` plus
  `autorestic_extra_locations`, prunes with `keep-last: 5`

Root crontab entry (`autorestic backup`):

```
<autorestic_cron_time> autorestic backup -a -c {{ autorestic_home }}/.autorestic.yml
```

If `autorestic_healthcheck_url` is set, `&& curl -fsS -m 10 --retry 5 -o /dev/null <url>`
is appended.

## Verification

```bash
ssh ansible@<host> 'autorestic check -c ~/.autorestic.yml'
ssh ansible@<host> 'sudo crontab -l | grep autorestic'
```

## License

MIT
