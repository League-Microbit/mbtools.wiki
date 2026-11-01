# Installing mbtools

> The .deb for Ubuntu/Debian, the Docker image, or a venv from GitHub with uv or pip (not PyPI); USB access on Linux.

<!-- meta: {"order":10,"tags":["install","deb","apt","docker","uv","pip","venv","udev","plugdev"],"updated":"2026-11-01"} -->

# Installing mbtools

> **Do not `pip install mbtools` from PyPI.** That name belongs to an
> unrelated project. Always install from GitHub.

Pick one:

| Host | Install with | Service set up by |
|---|---|---|
| Ubuntu 22.04/24.04, Debian 12/13 (amd64, arm64), incl. Raspberry Pi OS 64-bit | **the `.deb`** (below) | the package itself |
| Any Linux with Docker | the image `ghcr.io/league-microbit/mbtools` | Docker (see [Running in Docker](https://github.com/League-Microbit/mbtools/wiki/docker)) |
| macOS, or Linux without the `.deb` | a venv from GitHub (below) | `mbregistry service install` |
| Windows | a venv from GitHub | `mbregistry install-service` (not hardware-verified) |

## Ubuntu / Debian: the `.deb` (recommended)

Every release publishes a self-contained `.deb` for amd64 and arm64. It
bundles its own Python under `/usr/lib/mbtools`, so it doesn't care what
the system Python is. Install or update to the latest release:

```sh
curl -fsSL https://raw.githubusercontent.com/League-Microbit/mbtools/main/packaging/deb/install-mbtools.sh | sudo sh
```

Pin a version by passing it to the script:

```sh
curl -fsSLO https://raw.githubusercontent.com/League-Microbit/mbtools/main/packaging/deb/install-mbtools.sh
sudo sh install-mbtools.sh 0.20261024.2
```

The script is idempotent: it does nothing when that version is already
installed, so it is safe to run from cron, a timer or configuration
management. The package:

- puts the four commands in `/usr/bin`;
- installs `mbregistry.service` (in `/usr/lib/systemd/system`) and the
  micro:bit udev rule (in `/usr/lib/udev/rules.d`), creates the `plugdev`
  group if needed, and enables and (re)starts the service, including
  after every upgrade;
- **takes over from an older install.** A unit in `/etc/systemd/system`
  (from `mbregistry service install --system`, or a hand-made
  `/opt/mbtools` deploy) would override the packaged one, and
  `/usr/local/bin` would shadow `/usr/bin`. So the package stops the old
  service and moves its unit, drop-ins and udev rule, plus any
  `mbregistry`/`mbdeploy`/`mbserial`/`mbrelay` in `/usr/local/bin`, aside
  to `*.pre-mbtools-deb`. It leaves the old venv in place and prints where
  it is, so you can delete it. Stop whatever deployed the old install
  (e.g. a playbook) from re-running, or it writes its unit back.

Remove it with `sudo apt remove mbtools` (stops the service, keeps the
database) or `sudo apt purge mbtools` (also deletes `/var/lib/mbregistry`).

You still need to add each user who runs local clients to `plugdev`; see
[USB access on Linux](#usb-access-on-linux-udev--plugdev) below.

On a `.deb` host, manage the daemon with **`systemctl`**, not `mbregistry
service ...`:

- The package's unit lives in `/usr/lib/systemd/system`. `mbregistry
  service status` only looks in `/etc/systemd/system`, so it reports the
  system scope as `not installed`, and `service start/stop/restart` refuse
  for the same reason. Use `systemctl status|restart mbregistry`.
- **Don't run `mbregistry service install --system`** there. It writes a
  unit into `/etc`, which overrides the packaged one (until the next
  package upgrade moves it aside again).
- Add flags with a drop-in (`sudo systemctl edit mbregistry.service`),
  never by editing the packaged unit. See
  [Service on Linux](https://github.com/League-Microbit/mbtools/wiki/service-linux).

## A venv from GitHub

### Requirements

| | |
|---|---|
| Python | 3.10 or newer |
| Dependencies | `pyserial`, `intelhex`, `pyocd`, `zeroconf`, `pyzmq`. All install as wheels; no compiler needed |
| `git` | only if you use a `git+https://` URL. The tarball URL below doesn't need it |
| Verified on | 64-bit Debian 13 (Raspberry Pi, aarch64), Ubuntu 24.04 (x86_64), macOS 15. Windows: **not** hardware-verified |

### Source URLs

```text
git+https://github.com/League-Microbit/mbtools.git                          # latest main
git+https://github.com/League-Microbit/mbtools.git@<tag>                    # pinned, e.g. @v0.20261024.2
https://github.com/League-Microbit/mbtools/archive/refs/heads/main.tar.gz   # no git needed
```

List tags with
`git ls-remote --tags https://github.com/League-Microbit/mbtools.git`.
Versions look like `0.YYYYMMDD.N`.

### A service host: system venv in `/opt/mbtools`

A fixed interpreter path, independent of anyone's home directory, and (on
macOS) on the boot disk, which a LaunchDaemon needs.

```sh
# pip
sudo python3 -m venv /opt/mbtools          # Debian/Ubuntu: sudo apt install python3-venv first
sudo /opt/mbtools/bin/pip install "git+https://github.com/League-Microbit/mbtools.git"

# or uv (sudo's PATH usually lacks ~/.local/bin, so pass the full path)
UV="$(command -v uv)"
sudo "$UV" venv --python /usr/bin/python3 /opt/mbtools
sudo "$UV" pip install --python /opt/mbtools/bin/python "git+https://github.com/League-Microbit/mbtools.git"

# put the four commands on everyone's PATH
sudo ln -sf /opt/mbtools/bin/mbregistry /opt/mbtools/bin/mbdeploy \
            /opt/mbtools/bin/mbserial   /opt/mbtools/bin/mbrelay /usr/local/bin/
```

Then install the service from that venv:

```sh
sudo /opt/mbtools/bin/mbregistry service install --system
```

Details per OS:
[Linux](https://github.com/League-Microbit/mbtools/wiki/service-linux),
[macOS](https://github.com/League-Microbit/mbtools/wiki/service-macos),
[Windows](https://github.com/League-Microbit/mbtools/wiki/service-windows).

### One user (workstation or client-only machine)

```sh
uv tool install "git+https://github.com/League-Microbit/mbtools.git"   # commands land in ~/.local/bin
# or
python3 -m venv ~/.local/share/mbtools
~/.local/share/mbtools/bin/pip install "git+https://github.com/League-Microbit/mbtools.git"
```

A client-only machine (no boards plugged in) still needs a local daemon to
reach peers' boards, because clients always ask their local daemon first.
On a Mac that peers with others, prefer `sudo mbregistry service install
--system` over `--user`; see the Local Network note on
[Service on macOS](https://github.com/League-Microbit/mbtools/wiki/service-macos).

### From a checkout (development)

```sh
git clone https://github.com/League-Microbit/mbtools.git && cd mbtools
uv sync               # .venv with mbtools (editable) + dev deps
uv run mbregistry --help
uv run pytest
```

## Check the install

```sh
mbregistry --version          # "mbregistry 0.YYYYMMDD.N"
mbregistry service status     # venv installs on Linux/macOS (a .deb host: systemctl status mbregistry)
mbregistry list
```

Only `mbregistry` has `--version`. For the others, use `pip show mbtools`
(or `dpkg -s mbtools` for the `.deb`).

## USB access on Linux (udev + `plugdev`)

The **daemon** runs as root and needs nothing extra. **Local clients** do
need USB access: `mbserial`, `mbdeploy deploy`/`debug` and `mbrelay`, run
by a normal user against a board plugged into *this* host. They open the
USB serial / CMSIS-DAP device themselves. (For a board on a peer, the peer's
root daemon does the I/O, so no local access is needed.)

The `.deb` and `sudo mbregistry service install --system` both install a
udev rule (`99-mbregistry-cmsis-dap.rules`) that grants group `plugdev`
(mode `0660`) and `uaccess` on the micro:bit's tty, raw-USB and hidraw
nodes (VID:PID `0d28:0204`). `service install --system` also adds the
invoking user (`$SUDO_USER`) to `plugdev`; with the `.deb`, do it yourself:

```sh
sudo usermod -aG plugdev "$USER"         # then log in again: new SSH session
ls -l /dev/ttyACM*                        # crw-rw---- root plugdev
id | grep plugdev
```

`uaccess` only helps a user logged in at a local seat. Over SSH, the
`plugdev` group is what works, and a new membership needs a new login
session. Until access is set up, prefix local client commands with `sudo`.

macOS and Windows need no equivalent step.
