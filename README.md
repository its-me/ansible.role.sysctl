# ansible role sysctl

Manages kernel parameters on Debian with sysctl.

## What it does

- Writes kernel parameters to a file in `/etc/sysctl.d`, `90-sysctl.conf` by default, creating the directory if needed. With `sysctl_reload` it also applies them right away.
- Removes the parameters listed in `sysctl_removed` from the file. The running value stays until the next reboot or until it's set again.

Files in `/etc/sysctl.d` are applied in name order, so a parameter set in a later file overrides this one.

## Requirements

- `ansible.posix` collection

## Variables

| Variable | Default | Description |
|---|---|---|
| `sysctl_all` | `{}` | Parameters for all hosts |
| `sysctl_env` | `{}` | Parameters for an environment |
| `sysctl_host` | `{}` | Parameters for a host |
| `sysctl_removed` | `[]` | Parameters to remove from the file |
| `sysctl_file` | `/etc/sysctl.d/90-sysctl.conf` | File the parameters are written to |
| `sysctl_reload` | `false` | Apply the file with `sysctl -p` after a change; otherwise the values take effect at the next boot |

Parameters with the same name in `sysctl_all`, `sysctl_env` and `sysctl_host` are merged, host over environment over all. The `sysctl` role parameter replaces them, for use in dependencies of other roles.

## Usage

```yaml
sysctl_all:
  vm.swappiness: 10
  net.core.somaxconn: 1024

sysctl_host:
  net.ipv4.ip_forward: 1

sysctl_removed:
  - net.ipv4.tcp_syncookies
```

As a dependency of another role, with its own file:

```yaml
dependencies:
  - role: sysctl
    sysctl_file: /etc/sysctl.d/80-app.conf
    sysctl:
      fs.file-max: 100000
```

## Tags

| Tag | Tasks |
|---|---|
| `sysctl` | All tasks |
| `set` | Setting parameters |
| `remove` | Removing parameters |

## Testing

The Molecule scenario in `molecule/default` runs the role in an unprivileged Debian container, checks that a second run changes nothing and verifies the files. The container can't change kernel parameters, so the scenario keeps `sysctl_reload` off:

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v "$PWD:$PWD" -w "$PWD" -e HOME=/tmp ghcr.io/its-me/ansible:molecule test
```

## License

[GPL-3.0-or-later](LICENSE)
