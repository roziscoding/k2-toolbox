# k2-toolbox

---

## upgrade-moonraker.sh

### Prerequisites
- Host machine must have `sshpass`, `scp`, and one of `curl`, `wget`, or `git` installed.
- SSH access to the printer as `root` with password `creality_2024`.

### Usage
Run the script from your host terminal, providing the IP address of the Creality K2:

```bash
./upgrade_moonraker.sh <Printer_IP>
```

If no IP is provided (and you're running interactively), the script will prompt you for one.

### Run directly from GitHub
You can pipe the script straight into your shell without cloning the repo. Because
the piped stream occupies stdin, the interactive prompt is unavailable, so pass the
IP via the `IP` environment variable:

```bash
IP=<Printer_IP> curl -fsSL https://raw.githubusercontent.com/ranisalt/k2-toolbox/main/upgrade_moonraker.sh | bash
```

Or with `wget`:

```bash
IP=<Printer_IP> wget -qO- https://raw.githubusercontent.com/ranisalt/k2-toolbox/main/upgrade_moonraker.sh | bash
```

### Configuration (environment variables)
All settings can be overridden via environment variables; each falls back to a sensible default:

| Variable      | Default                                  | Description                                         |
| ------------- | ---------------------------------------- | --------------------------------------------------- |
| `IP`          | _(none)_                                 | Printer IP address (also accepted as the 1st arg).  |
| `REMOTE_USER` | `root`                                   | SSH user on the printer.                             |
| `REMOTE_PASS` | `creality_2024`                          | SSH password on the printer.                         |
| `REPO_URL`    | `https://github.com/Arksine/moonraker`   | Moonraker source repository.                         |
| `ARCHIVE_URL` | `$REPO_URL/archive/refs/heads/master.tar.gz` | Source tarball URL.                             |
| `TARGET_DIR`  | `/usr/share/moonraker`                   | Install directory on the printer.                   |

Example combining overrides:

```bash
IP=192.168.1.50 REMOTE_PASS=my_password ./upgrade_moonraker.sh
```

### What this script does:
1. **Host-side preparation**: Clones the latest Moonraker source code from GitHub onto your host and creates a compressed tarball.
2. **Remote backup**: Connects to the printer via SSH, stops the Moonraker service, and creates a backup of the existing files in `/usr/share/moonraker`. It also saves a copy of `moonraker.conf` to `/root/`.
3. **File transfer**: Uses `scp` to move the compressed source tarball from your host to the printer's `/tmp` directory.
4. **Remote update**: Extracts the new source code into `/usr/share/moonraker`, restores the original configuration file, and restarts the Moonraker service.
5. **Cleanup**: Removes the temporary tarball from the printer's `/tmp` directory to save space.
