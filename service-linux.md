# Service on Linux (systemd)

> The .deb's unit, mbregistry service install --system/--user, the unit and udev rule, drop-ins, logs, upgrade and uninstall. Covers Raspberry Pi OS, Debian and Ubuntu.

<!-- meta: {"order":20,"tags":["systemd","udev","deb","raspberry-pi","ubuntu","debian","operations"],"updated":"2026-11-01"} -->

# Service on Linux (systemd)

There are two ways the service gets onto a Linux host. Use one.

| | `.deb` package | venv + `mbregistry service install` |
|---|---|---|
| Install | `install-mbtools.sh` (see [Installing mbtools](https://github.com/League-Microbit/mbtools/wiki/install)) | `sudo /opt/mbtools/bin/mbregistry service install --system` |
| Unit file | `/usr/lib/systemd/system/mbregistry.service` | `/etc/systemd/system/mbregistry.service` |
| udev rule | `/usr/lib/udev/rules.d/99-mbregistry-cmsis-dap.rules` | `/etc/udev/rules.d/99-mbregistry-cmsis-dap.rules` |
| Interpreter | `/usr/lib/mbtools/venv/bin/python` (bundled) | whichever ran `service install` |
| Start/stop/status | `systemctl` | `mbregistry service ...` or `systemctl` |
| Upgrade | rerun `install-mbtools.sh` | `pip install --upgrade`, then `service install --system` again |

Both run the same daemon as root with the same paths, ports and logs.
The rest of this page applies to both unless it says otherwise.

## `mbregistry service install --system`

```sh
sudo /opt/mbtools/bin/mbregistry service install --system
```

This **writes the unit and udev rule and starts the service.** It runs:

```sh
systemctl daemon-reload
systemctl enable --now mbregistry.service
udevadm control --reload-rules
udevadm trigger
usermod -aG plugdev <you>      # $SUDO_USER; log in again (new SSH session) for it to apply
```

- `--dry-run` prints those steps without writing or running anything.
- It is idempotent. Rerunning rewrites both files with identical content
  and re-enables the service.
- Without root it fails and exits 1.
- The unit's `ExecStart=` is the Python interpreter that ran `service
  install`, so run it from the venv you want the service to use.
- (`mbregistry install-service` is a hidden, deprecated alias for this. It
  prints a deprecation notice; migrate scripts to `service install
  --system`.)

### Per user, no root: `service install --user`

```sh
mbregistry service install --user
```

Writes `~/.config/systemd/user/mbregistry.service`, runs `systemctl --user
enable --now mbregistry.service` and `loginctl enable-linger <you>` (so it
runs without a login session, from boot). It uses the per-user database
and socket (see [Command reference](https://github.com/League-Microbit/mbtools/wiki/commands)).

A lingering user service has no logind seat, so `uaccess` gives it
nothing: it needs the **`plugdev` group and the system udev rule**, which
are one-time root steps. If either is missing, `install --user` refuses,
prints the exact `sudo` commands to run first, and exits **7**.

Install one scope or the other, never both: they fight over the TCP ports.

## The unit

```ini
[Unit]
Description=mbregistry -- micro:bit device registry daemon
After=network.target

[Service]
Type=simple
ExecStart=/opt/mbtools/bin/python3 -m mbtools.registry.cli service run
# Running as root, the daemon would otherwise write root-owned __pycache__
# into the (user-owned) venv, which breaks the next non-root reinstall.
Environment=PYTHONDONTWRITEBYTECODE=1
Restart=on-failure
RestartSec=2
RuntimeDirectory=mbregistry
StateDirectory=mbregistry

[Install]
WantedBy=multi-user.target
```

The `.deb`'s unit is identical except for its `ExecStart=`
(`/usr/lib/mbtools/venv/bin/python -m mbtools.registry.cli service run`).
The `--user` unit drops `Environment=`, `RuntimeDirectory=` and
`StateDirectory=` and uses `WantedBy=default.target`.

Older units run `... mbtools.registry.cli run`. That still works:
top-level `mbregistry run` is a hidden, deprecated alias for `mbregistry
service run`.

The system service runs as **root**, so it uses the system paths, which
`StateDirectory=` and `RuntimeDirectory=` create:

| | Path |
|---|---|
| Database | `/var/lib/mbregistry/devices.db` |
| Local API socket | `/run/mbregistry/api.sock` (mode `0666`: any local user can use it) |

A normal user's clients try their own per-user socket first and then this
one, so they need no flags.

## The udev rule

```udev
# CDC-ACM tty device node (mbserial, and pyOCD's DAPLink serial transport)
SUBSYSTEM=="tty", SUBSYSTEMS=="usb", ATTRS{idVendor}=="0d28", ATTRS{idProduct}=="0204", GROUP="plugdev", MODE="0660", TAG+="uaccess"

# Raw USB device node (CMSIS-DAP v2 / WinUSB transport, opened directly by pyOCD)
SUBSYSTEM=="usb", ATTRS{idVendor}=="0d28", ATTRS{idProduct}=="0204", GROUP="plugdev", MODE="0660", TAG+="uaccess"

# hidraw device node (CMSIS-DAP v1 / HID transport)
KERNEL=="hidraw*", ATTRS{idVendor}=="0d28", ATTRS{idProduct}=="0204", GROUP="plugdev", MODE="0660", TAG+="uaccess"
```

(The real file also starts with a comment header.) The rule is for **local
clients** run by a normal user, and for a `--user` daemon. The root daemon
doesn't need it. On an SSH-only host the `plugdev` group does the work, and
a new membership needs a new login session.

## Adding flags or environment variables

Don't edit the unit: `service install` and package upgrades overwrite it.
Use a drop-in:

```sh
sudo systemctl edit mbregistry.service
```

```ini
[Service]
# env-var settings (see Command reference for the full list)
Environment=MBREGISTRY_LOG_LEVEL=DEBUG
# flags with no env var (--peer, --no-relay-pool, --interval) need ExecStart replaced.
# Copy the interpreter from your unit's own ExecStart (systemctl cat mbregistry):
ExecStart=
ExecStart=/opt/mbtools/bin/python3 -m mbtools.registry.cli service run --no-relay-pool --peer host-a
```

```sh
sudo systemctl restart mbregistry
```

Set `--no-relay-pool` on hosts with no relay boards. See
[Robot-console compatibility](https://github.com/League-Microbit/mbtools/wiki/robot-console).

## Everyday operation

```sh
mbregistry service status                # venv installs: both scopes, installed/running, unit path
sudo mbregistry service restart          # venv installs; scope auto-detected
systemctl status mbregistry              # any install, incl. the .deb
sudo systemctl restart mbregistry
journalctl -u mbregistry -f              # follow
journalctl -u mbregistry -b              # since boot
```

`service start`/`stop`/`restart` act on an installed unit and never write
or remove files. Without `--user`/`--system` they pick whichever scope is
installed (an error if neither or both). On a `.deb` host they refuse,
because they don't look in `/usr/lib`; use `systemctl` there.

### The log

The daemon logs to stderr (the journal) at **INFO**. `zeroconf` and
`pyocd` stay at WARNING. `MBREGISTRY_LOG_LEVEL` (`DEBUG`, `INFO`,
`WARNING`, ...) changes the level. Worth knowing:

- The start-up line names everything bound and the addresses it
  advertises:

  ```text
  mbregistry: listening on /run/mbregistry/api.sock (local api), 7440 (remote api), store at /var/lib/mbregistry/devices.db, peering active (pub 7442, snapshot 7443), relay pool on 7444, names API on 7445, advertising 192.0.2.10
  ```

- **Every lock** is logged: acquire, refusal (naming the current holder)
  and release (normal, forced, or holder gone), with the uid, lock kind,
  holder pid or remote session, and label. For example
  `lock: <uid> relay lock acquired by pid 30516 (laptop / robot-console)`.
  This is how to find out who has a board.
- A WARNING `this host's addresses changed (old -> new)` means the host
  moved (e.g. Wi-Fi roamed) and the daemon re-advertised itself.

`Restart=on-failure` / `RestartSec=2` means a crash (e.g. a port already in
use) shows up as a restart loop. `journalctl` shows the traceback.

## Upgrade

```sh
# .deb host
curl -fsSL https://raw.githubusercontent.com/League-Microbit/mbtools/main/packaging/deb/install-mbtools.sh | sudo sh

# venv host
sudo /opt/mbtools/bin/pip install --upgrade "git+https://github.com/League-Microbit/mbtools.git"   # or @<tag>
sudo /opt/mbtools/bin/mbregistry service install --system     # idempotent; rewrites the unit and restarts
mbregistry list
```

The database is kept and its schema migrates itself on start. If you
**recreate** a venv instead (e.g. `uv venv --clear`), stop the service
first. Upgrade one host at a time and check `mbregistry list` on it and on
one peer.

To move a venv host onto the `.deb`, just install the package: it takes
over (see [Installing mbtools](https://github.com/League-Microbit/mbtools/wiki/install)).

## Uninstall

```sh
sudo apt remove mbtools                         # .deb; `purge` also deletes /var/lib/mbregistry
sudo mbregistry service uninstall --system      # venv: stop, disable, remove the unit and udev rule
mbregistry service uninstall --user             # per-user scope
```

`service uninstall` stops and disables the service, removes the unit (and,
for `--system`, the udev rule, then reloads systemd and udev) and the
socket. It **keeps `devices.db`** unless you pass `--purge`. It never
removes anyone from `plugdev`. With nothing installed at that scope it says
so and exits 0, so it is safe to call repeatedly. `--dry-run` previews.
Then remove the code: `sudo rm -rf /opt/mbtools`.

## Migrating a host off the old daemons

A host that ran `mbdeploy serve` (`mbdeploy.service`) or the legacy
`mbrelay.service` needs those **stopped and disabled** before
`mbregistry` starts, because they hold the same USB ports:

```sh
sudo systemctl disable --now mbdeploy.service     # if present
sudo systemctl disable --now mbrelay.service      # if present (relay hosts)
```

Keep their unit files until the new service has proven itself. Rollback
is `disable --now mbregistry` followed by `enable --now` of the old unit.
The full runbook is `docs/migration.md` in the repo. Which hosts have been
migrated is recorded on the internal Robot Garage wiki.
