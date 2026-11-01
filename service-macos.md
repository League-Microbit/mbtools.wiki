# Service on macOS (launchd)

> mbregistry service install --system (LaunchDaemon) or --user (LaunchAgent), why a peering Mac needs the LaunchDaemon, and the boot-disk interpreter rule.

<!-- meta: {"order":30,"tags":["macos","launchd","launchctl","operations"],"updated":"2026-11-01"} -->

# Service on macOS (launchd)

`mbregistry service install` supports both launchd scopes. No drivers or
udev-style rules are needed: a normal user can open the micro:bit's serial
and CMSIS-DAP interfaces.

| | `--system`: LaunchDaemon (root) | `--user`: LaunchAgent (one user) |
|---|---|---|
| Starts | at boot, no login | when that user logs in |
| Plist | `/Library/LaunchDaemons/org.jointheleague.mbregistry.plist` | `~/Library/LaunchAgents/org.jointheleague.mbregistry.plist` |
| Database | `/Library/Application Support/mbregistry/devices.db` | `~/Library/Application Support/mbregistry/devices.db` |
| Local API socket | `/var/run/mbregistry/api.sock` | `~/Library/Application Support/mbregistry/api.sock` |
| Log | `/Library/Logs/mbregistry.log` | `~/Library/Logs/mbregistry.log` |
| launchctl target | `system/org.jointheleague.mbregistry` | `gui/$(id -u)/org.jointheleague.mbregistry` |
| Peers with other hosts | **yes** | **no, in practice** (Local Network privacy, below) |

**Use `--system` on any Mac that peers with other hosts.** Pick one scope
only; both use the same label, and two daemons fight over the ports.
Clients try the user's own socket first, then the root one, so either
works with no flags.

## Install: LaunchDaemon (`--system`)

The plist runs whichever Python ran `service install`, and root's launchd
loads it at boot. So that interpreter must be on the **boot disk** and not
a symlink onto another volume (see the notes below). Give the daemon its
own non-editable install:

```sh
sudo mkdir -p /opt/mbtools && sudo chown "$USER":staff /opt/mbtools
uv venv /opt/mbtools/venv --python /opt/homebrew/bin/python3
uv pip install --python /opt/mbtools/venv/bin/python "git+https://github.com/League-Microbit/mbtools.git"
sudo /opt/mbtools/venv/bin/mbregistry service install --system
```

`service install --system` writes the plist and runs `launchctl bootout`
(ignoring "not loaded"), `enable` and `bootstrap system`, so the daemon is
running when it returns. `--dry-run` prints the plist and the commands
without touching anything. The generated plist:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>EnvironmentVariables</key>
	<dict>
		<key>PYTHONDONTWRITEBYTECODE</key>
		<string>1</string>
		<key>PYTHONUNBUFFERED</key>
		<string>1</string>
	</dict>
	<key>KeepAlive</key>
	<dict>
		<key>SuccessfulExit</key>
		<false/>
	</dict>
	<key>Label</key>
	<string>org.jointheleague.mbregistry</string>
	<key>ProgramArguments</key>
	<array>
		<string>/opt/mbtools/venv/bin/python</string>
		<string>-m</string>
		<string>mbtools.registry.cli</string>
		<string>service</string>
		<string>run</string>
	</array>
	<key>RunAtLoad</key>
	<true/>
	<key>StandardErrorPath</key>
	<string>/Library/Logs/mbregistry.log</string>
	<key>StandardOutPath</key>
	<string>/Library/Logs/mbregistry.log</string>
	<key>ThrottleInterval</key>
	<integer>10</integer>
	<key>WorkingDirectory</key>
	<string>/</string>
</dict>
</plist>
```

`KeepAlive` → `SuccessfulExit=false` restarts the daemon after a crash but
not after a clean stop, like systemd's `Restart=on-failure`.
`ThrottleInterval` spaces restarts 10 s apart.

## Install: LaunchAgent (`--user`)

```sh
mbregistry service install --user      # as yourself, no sudo
```

Same plist shape, with `ProgramArguments[0]` the interpreter that ran it
(for a `uv tool install`, `head -1 "$(command -v mbregistry)"` shows it),
`WorkingDirectory` `$HOME`, the log in `~/Library/Logs/`, and `launchctl
bootstrap gui/$(id -u)`. Fine for a workstation that only uses its own
boards; see the Local Network note before relying on it for peering.

## Operate

```sh
mbregistry service status                       # both scopes: installed? running? plist path
sudo mbregistry service restart                 # bootstrap + kickstart -k; scope auto-detected
sudo mbregistry service stop                    # launchctl bootout; the plist stays, so it loads again at boot
sudo mbregistry service start
tail -f /Library/Logs/mbregistry.log
```

**Use `sudo` for the system scope.** Without it, `service stop` and
`service start` have been seen to print "stopped/started the system
service" while doing nothing (`restart` does fail visibly).

The raw launchctl equivalents:

```sh
sudo launchctl print system/org.jointheleague.mbregistry | head -30   # state, pid, last exit code
sudo launchctl kickstart -k system/org.jointheleague.mbregistry      # restart
sudo launchctl bootout system/org.jointheleague.mbregistry           # stop and unload
sudo launchctl disable system/org.jointheleague.mbregistry           # keep it from loading at boot
```

For a LaunchAgent, use `gui/$(id -u)/org.jointheleague.mbregistry` and no
`sudo`.

## Flags and environment variables

launchd has no drop-ins, and `service install` regenerates the plist every
time it runs. To add flags or env vars:

1. Edit the installed plist: extra `<string>` elements after `run` for
   flags (`<string>--no-relay-pool</string>`, or
   `<string>--peer</string><string>host-a</string>`), and keys under
   `EnvironmentVariables` for variables (`MBREGISTRY_LOG_LEVEL`, ...).
2. Reload: `sudo launchctl bootout system/org.jointheleague.mbregistry &&
   sudo launchctl bootstrap system /Library/LaunchDaemons/org.jointheleague.mbregistry.plist`.
3. Don't rerun `service install` afterwards; it overwrites your edits.

See [Command reference](https://github.com/League-Microbit/mbtools/wiki/commands)
for every flag and variable.

## Upgrade

```sh
uv pip install --python /opt/mbtools/venv/bin/python --upgrade "git+https://github.com/League-Microbit/mbtools.git"
sudo mbregistry service restart
# LaunchAgent: upgrade that install, then: mbregistry service restart --user
```

## Uninstall

```sh
sudo mbregistry service uninstall --system     # stop, unload, remove the plist and log
mbregistry service uninstall --user
```

Keeps `devices.db` unless you pass `--purge`. A no-op (exit 0) when nothing
is installed at that scope. `--dry-run` previews. Then `sudo rm -rf
/opt/mbtools` if you want the code gone too.

## macOS notes

- **Local Network privacy (macOS 15+): a LaunchAgent can't peer.** A
  LaunchAgent's Python has no Local Network permission and never gets a
  prompt for one, so macOS silently blocks its outbound LAN traffic and its
  mDNS. Connects fail with `No route to host` (errno 65) and it never
  discovers a peer. Peers connecting *in* still work, so it looks
  half-alive: every peer shows `peer unreachable` and stays that way across
  restarts, while the same command in Terminal peers fine. A bare venv
  `python3` usually doesn't even appear under *System Settings → Privacy &
  Security → Local Network*. A root LaunchDaemon isn't subject to this. Use
  `--system`.
- **The LaunchDaemon's interpreter must be on the boot disk.** If the
  Python that ran `service install` is a dev venv on an external volume,
  or a symlink onto one (uv's managed Pythons under `~/.local/share/uv`
  when `~/.local` is on another volume), launchd fails at load with
  `dyld: Library not loaded: @executable_path/../lib/libpython3.13.dylib`
  in `/Library/Logs/mbregistry.log`. The volume may not even be mounted at
  boot. Use the `/opt/mbtools/venv` recipe above. Clients from any other
  install still find the root daemon's socket.
- **A browser tab can hold a board.** A WebUSB editor (MakeCode,
  python.microbit.org) claims the probe exclusively; flashing then fails
  with "close that browser tab". See
  [Troubleshooting](https://github.com/League-Microbit/mbtools/wiki/troubleshooting).
- **Application Firewall.** If it is enabled, allow the interpreter. See
  [Networking and peering](https://github.com/League-Microbit/mbtools/wiki/networking).
- **The logs grow without limit.** Truncate them occasionally
  (`sudo truncate -s 0 /Library/Logs/mbregistry.log`) or add a
  `newsyslog.d` entry.
- **Foreground debugging.** Stop the service first (one daemon per host).
  Then run `mbregistry service run` for the per-user paths, or
  `sudo mbregistry service run` for the root paths.
