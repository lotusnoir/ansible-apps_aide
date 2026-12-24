# ansible-apps_aide

[![Galaxy Role](https://img.shields.io/badge/galaxy-apps_aide-purple?style=flat)](https://galaxy.ansible.com/lotusnoir/apps_aide)
[![Version](https://img.shields.io/github/release/lotusnoir/ansible-apps_aide.svg)](https://github.com/lotusnoir/ansible-apps_aide/releases/latest)
[![GitHub repo size](https://img.shields.io/github/repo-size/lotusnoir/ansible-apps_aide?color=orange&style=flat)](https://galaxy.ansible.com/lotusnoir/apps_aide)
[![downloads](https://img.shields.io/ansible/role/d/lotusnoir/apps_aide)](https://galaxy.ansible.com/lotusnoir/apps_aide)
[![License](https://img.shields.io/badge/license-Apache--2.0-brightgreen?style=flat)](https://opensource.org/licenses/Apache-2.0)

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Description

AIDE (Advanced Intrusion Detection Environment) builds a cryptographic snapshot (checksums, permissions, ownership) of the filesystem and compares it against the live system to detect unauthorized changes. This role installs AIDE from the OS packages, tunes the packaged `aide.conf` (checksums, exclusions, auditd tools), initializes the reference database and schedules a daily check (`aide.timer`).

Only the packaged version is supported. The reference database is initialized on first run only, and rebuilt on demand with `aide_db_update`.

## Requirements

none

## Supported platforms

| OS | Versions |
|----|----------|
| Ubuntu | jammy, noble, resolute |
| Debian | bullseye, bookworm, trixie |
| Rocky | 8, 9, 10 |
| OracleLinux | 8, 9, 10 |
| RedHat | 8, 9, 10 |

## Benchmark

Mean time spent in the role during its CI tests, in a container. The second run has nothing to change.

| Distribution | First run | Second run | Tests |
|--------------|----------:|-----------:|------:|
| debian11 | 175.9 s | 21.2 s | 1 |
| debian12 | 156.5 s | 27.8 s | 1 |
| debian13 | 167.8 s | 25.4 s | 1 |
| oraclelinux10 | 27.4 s | 14.0 s | 1 |
| oraclelinux8 | 112.7 s | 52.3 s | 1 |
| oraclelinux9 | 118.6 s | 45.8 s | 1 |
| redhat10 | 48.5 s | 12.4 s | 1 |
| redhat8 | 57.8 s | 39.4 s | 1 |
| redhat9 | 67.4 s | 41.8 s | 1 |
| rocky10 | 65.0 s | 11.5 s | 1 |
| rocky8 | 72.0 s | 41.2 s | 1 |
| rocky9 | 114.5 s | 31.4 s | 1 |
| ubuntu22 | 156.2 s | 24.0 s | 1 |
| ubuntu24 | 149.2 s | 27.8 s | 1 |
| ubuntu26 | 168.4 s | 26.4 s | 1 |
| **Mean** | **110.5 s** | **29.5 s** | 15 |

## Role variables

See [variables](/defaults/main.yml) for the full list with raw defaults.

### Configuration

| Variable | Default | Description |
|----------|---------|--------------|
| `aide_checksums` | `sha512` | Checksum algorithm(s), AIDE group syntax (e.g. `sha256+sha512`). Sets the `Checksums` group; on RedHat the stock groups (NORMAL, CONTENT, CONTENT_EX, DATAONLY) are changed to reference it. |
| `aide_dir_exclusions` | `["/var/lib/docker", "/var/lib/lxcfs", "/var/lib/private/systemd", "/var/log/audit", "/var/log/journal"]` | Paths excluded from monitoring (one `!path` rule each). |

### Schedule

| Variable | Default | Description |
|----------|---------|--------------|
| `aide_timer_on_calendar` | `*-*-* 00:00:00` | systemd `OnCalendar` expression of the daily check. |
| `aide_timer_randomized_delay` | `2h` | Maximum random delay added to each run (`RandomizedDelaySec`), so that all hosts do not read their disks at the same time. |

### Database

| Variable | Default | Description |
|----------|---------|--------------|
| `aide_db_update` | `false` | Rebuild the reference database. **Every file currently on the host is then trusted**: review the last report first, and enable it for a single run (`-e aide_db_update=true`). |

Internal variables (`vars/main.yml`): `_aide_config_file`, `_aide_db_file` and `_aide_db_file_new`, resolved per OS family.

### Notes

> Changing `aide_checksums` or `aide_dir_exclusions` on an existing host does not rebuild the database: the next check reports differences until it is run once with `aide_db_update`.
>
> On Debian family, the check scheduled by the package is disabled (`dailyaidecheck.timer`, or `CRON_DAILY_RUN` in /etc/default/aide), including the mail report it sent to root. Results are in the journal: `journalctl -u aide.service`.
>
> On Debian family, `aide.service` runs as `_aide` when `aideinit` builds the database with this account (AIDE >= 0.18 and `capsh` installed), as root otherwise: some packaged rules depend on the account.
>
> On RedHat family, `num_workers` is set to 1 when present in /etc/aide.conf: with several workers, AIDE 0.19 randomly reports existing files as removed. The check takes about twice as long.
>
> `aide --check` returns a non-zero code when a difference is found: `aide.service` is then in failed state.
>

## Generated files layout

```text
/etc/aide/aide.conf                    (Debian family, packaged file edited in place)
/etc/aide/aide.conf.d/99_aide_*        (Debian family)
/etc/default/aide                      (Debian family, CRON_DAILY_RUN)
/etc/aide.conf                         (RedHat family, packaged file edited in place)
/etc/aide.d/99_aide_*.conf             (RedHat family >= 9)
/var/lib/aide/aide.db                  (Debian family) or aide.db.gz (RedHat family)
/lib/systemd/system/aide.service
/lib/systemd/system/aide.timer

```

## Tags

| Tag | Scope |
|-----|-------|
| `always` | Entire role (distribution support check, OS vars loading, install, configuration, database initialization) — no granular tags exposed yet. |

## Examples

Default package-based installation using the OS repository.

```yaml
---
- hosts: apps_aide
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-apps_aide # or lotusnoir.base.apps_aide
```

Exclude an additional directory and use two checksum algorithms.

```yaml
---
- hosts: apps_aide
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-apps_aide # or lotusnoir.base.apps_aide
  vars:
    aide_checksums: "sha256+sha512"
    aide_dir_exclusions:
      - /var/lib/docker
      - /var/log/audit
      - /var/log/journal
      - /srv/data
```

Rebuild the reference database once, after reviewing the last report.

```yaml
---
- hosts: apps_aide
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-apps_aide # or lotusnoir.base.apps_aide
  vars:
    aide_db_update: true
```

## License

This project is licensed under Apache License. See [LICENSE](/LICENSE) for more details.

## Author Information

- [Philippe LEAL](https://github.com/lotusnoir)
