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

AIDE (Advanced Intrusion Detection Environment) builds a cryptographic snapshot (checksums, permissions, ownership) of the filesystem and compares it against the live system to detect unauthorized changes. This role installs AIDE (from the OS package manager or from source), manages its main configuration (`aide.conf`), and initializes the reference database.

The same role covers both installation methods — package-based (`aide_install_method: repo`, default, uses the OS package manager) and source-based (`aide_install_method: src`, compiles a specific AIDE release). Database initialization (first `aide --init` + promotion of `aide.db.new` to `aide.db`) is handled automatically on first run only.

## Requirements

none

## Role variables

See [variables](/defaults/main.yml) for the full list with raw defaults.

### Install

| Variable | Default | Description |
|----------|---------|--------------|
| `aide_install_method` | `repo` | Installation source: `repo` uses the OS package manager, `src` compiles AIDE from a release tarball. |
| `aide_install_force` | `false` | Force re-running the install block even if the `aide` binary is already present. |
| `aide_install_dir` | `/usr/bin` (repo) / `/usr/local/bin` (src) | Directory where the `aide` binary is expected/installed, used to build the init/check commands. |

### Source install

| Variable | Default | Description |
|----------|---------|--------------|
| `aide_install_origin` | `internet` | Where to fetch the source tarball from: `internet` (direct download) or `local` (pre-staged file, see `aide_local_files`). |
| `aide_dl_executor` | `host` | Where the download/compilation happens: on the managed `host` or on `localhost` (e.g. for air-gapped targets, with the result pushed afterwards). |
| `aide_version` | `0.19.1` | AIDE release version to compile when `aide_install_method: src`. |
| `aide_pkg_name` | `aide-{{ aide_version }}.tar.gz` | Tarball filename, derived from `aide_version`. |
| `aide_dl_url` | GitHub release URL for the given `aide_version` | Download URL used when `aide_install_origin: internet`. |
| `aide_temp_dir` | `/tmp` | Working directory used to download and extract/compile the source tarball. |
| `aide_local_files` | `~/Downloads/shared-files/{{ role_path | basename }}/{{ aide_pkg_name }}` | Path to the pre-staged tarball when `aide_install_origin: local`, resolved relative to the control node. |

### Configuration

| Variable | Default | Description |
|----------|---------|--------------|
| `aide_config_path` | `/etc/aide` | Directory containing `aide.conf`, rendered from the `aide.conf.j2` template. |
| `aide_db_path` | `/var/lib/aide` | Directory holding the reference database (`aide.db`) and the newly generated one (`aide.db.new`) before promotion. |
| `aide_log_path` | `/var/log/aide` | Directory for AIDE's own log output. |
| `aide_gzip_dbout` | `"yes"` | Compress the generated database (`gzip_dbout` directive). |
| `aide_log_level` | `"warning"` | Verbosity of AIDE runs and reports (`log_level` directive). |

None — all OS-specific behavior (package name, binary path) is resolved through `aide_install_dir` and the first-found OS vars files in `vars/` (`<distribution>-<version>.yml`, `<distribution>-<major_version>.yml`, `<os_family>-<major_version>.yml`, `<distribution>.yml`, `<os_family>.yml`), loaded only if a matching file exists.

### Notes

> The reference database is only initialized automatically on the very first run (when `{{ aide_db_path }}/aide.db` does not yet exist). Subsequent filesystem changes must be reviewed and the database updated manually (`aide --update` then promote `aide.db.new` to `aide.db`) — this role does not run AIDE checks on a schedule by itself.
>
> `aide_install_method: src` requires build tooling (compiler, `make`, AIDE's dependencies) to be present on the target; this role does not install the build toolchain.
>
> Changing `aide_install_origin: local` requires the tarball to already be staged at `aide_local_files` on the control node before running the role.
>

## Generated files layout

```
/etc/aide/aide.conf
/var/lib/aide/aide.db
/var/lib/aide/aide.db.new
/var/log/aide/

```

## Tags

| Tag | Scope |
|-----|-------|
| `always` | Entire role (distribution support check, OS vars loading, install, configuration, database initialization) — no granular tags exposed yet. |

## Handlers

| Handler | Description |
|---------|--------------|
| `Initialize aide database` | Runs `aide --init` to generate the first reference database, triggered only when `{{ aide_db_path }}/aide.db` does not exist yet. |
| `Move new aide database into place` | Promotes the freshly generated `aide.db.new` to `aide.db`, run right after `Initialize aide database`. |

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

Compile AIDE from a tarball pre-staged on the control node, without internet access on the target.

```yaml
---
- hosts: apps_aide
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-apps_aide # or lotusnoir.base.apps_aide
vars:
    aide_install_method: src
    aide_install_origin: local
    aide_version: "0.19.1"
```

## License

This project is licensed under Apache License. See [LICENSE](/LICENSE) for more details.

## Author Information

- [Philippe LEAL](https://github.com/lotusnoir)
