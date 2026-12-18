# ansible role sysctl

Manages kernel parameters on Debian with sysctl.

## What it does

- Writes kernel parameters to `<sysctl_dir>/<sysctl_file>`, `/etc/sysctl.d/90-sysctl.conf` by default. Applies them right away unless `sysctl_reload` is off.
- Removes the parameters listed in `sysctl_removed` from the file. The running value stays until the next reboot or until it's set again.

Files in `/etc/sysctl.d` are applied in name order, so a parameter set in a later file overrides this one.

## Requirements

- `ansible.posix` collection

## Variables

| Variable | Default | Description |
|---|---|---|
| `sysctl_reload` | `true` | Apply the file with `sysctl -p` after a change; otherwise the values take effect at the next boot |
| `sysctl_dir` | `/etc/sysctl.d` | Directory of the file |
| `sysctl_file` | `90-sysctl.conf` | File name |
| `sysctl_params` | `{}` | Parameters to set |
| `sysctl_removed` | `[]` | Parameters to remove from the file |

## Usage

```yaml
sysctl_params:
  vm.swappiness: 10
  net.ipv4.ip_forward: 1

sysctl_removed:
  - net.ipv4.tcp_syncookies
```

As a dependency of another role, with its own file:

```yaml
dependencies:
  - role: sysctl
    sysctl_file: 80-app.conf
    sysctl_params:
      fs.file-max: 100000
```

## Tags

| Tag | Tasks |
|---|---|
| `sysctl` | All tasks |
| `set` | Setting parameters |
| `remove` | Removing parameters |

## Testing

The Molecule scenario in `molecule/default` runs the role in an unprivileged Debian container, checks that a second run changes nothing and verifies the files. The container can't change kernel parameters, so the scenario turns `sysctl_reload` off:

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v "$PWD:$PWD" -w "$PWD" -e HOME=/tmp ghcr.io/its-me/ansible:molecule test
```

The scenario uses the `containers` driver, so it runs under Podman too, with the Podman socket mounted instead:

```bash
podman run --rm -v "$XDG_RUNTIME_DIR/podman/podman.sock:/run/podman/podman.sock" --security-opt label=disable -v "$PWD:$PWD" -w "$PWD" -e HOME=/tmp ghcr.io/its-me/ansible:molecule test
```

## License

[GPL-3.0-or-later](LICENSE)
