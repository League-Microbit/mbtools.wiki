# MB Tools

> Find, flash and talk to BBC micro:bits across a fleet of hosts: one registry daemon per host, plus clients that reach any board by name.

<!-- subsystem: {"org":"League-Microbit","title":"MB Tools","blurb":"Find, flash and talk to BBC micro:bits across a fleet of hosts: one registry daemon per host, plus clients that reach any board by name.","order":100} -->

- [Command reference](https://github.com/League-Microbit/mbtools/wiki/commands): all four programs, their flags (list, unlock, rescan, service, deploy, serial, relay), common flows, and the exit-code contract.
- [Installing mbtools](https://github.com/League-Microbit/mbtools/wiki/install): the .deb for Ubuntu/Debian, the Docker image, or a venv from GitHub with uv or pip (not PyPI); USB access on Linux.
- [Networking and peering](https://github.com/League-Microbit/mbtools/wiki/networking): ports, mDNS services, multi-address advertising, how peers drop and recover, --peer, the auth token and its gap, and firewall rules.
- [Programmatic clients](https://github.com/League-Microbit/mbtools/wiki/integration): the JSON-lines API, watch and stream, spawning a private instance, several instances per host, and simulated boards (register_board).
- [Robot-console compatibility](https://github.com/League-Microbit/mbtools/wiki/robot-console): robot-console's native mbregistry client, and the relay pool (7444) and /names API (7445) it still uses for relays.
- [Running in Docker](https://github.com/League-Microbit/mbtools/wiki/docker): the multi-arch ghcr.io image (Linux only): host networking, /dev bind mount with device-cgroup rules, volumes, updating.
- [Service on Linux (systemd)](https://github.com/League-Microbit/mbtools/wiki/service-linux): the .deb's unit, mbregistry service install --system/--user, the unit and udev rule, drop-ins, logs, upgrade and uninstall. Covers Raspberry Pi OS, Debian and Ubuntu.
- [Service on macOS (launchd)](https://github.com/League-Microbit/mbtools/wiki/service-macos): mbregistry service install --system (LaunchDaemon) or --user (LaunchAgent), why a peering Mac needs the LaunchDaemon, and the boot-disk interpreter rule.
- [Service on Windows (not hardware-verified)](https://github.com/League-Microbit/mbtools/wiki/service-windows): the sc.exe commands install-service prints, the named pipe, and what is untested.
- [Start here](https://github.com/League-Microbit/mbtools/wiki/start-here): what mbtools is, its four programs, which page answers what, and the known gaps.
- [Troubleshooting](https://github.com/League-Microbit/mbtools/wiki/troubleshooting): diagnosis steps for agents: daemon unreachable, port in use, failed flashes, stuck locks, stale or missing peers, USB permission denied, macOS service traps.


---

> 🔒 **Internal:** Machine names, IPs, SSH access and per-host status are on the internal wiki → [Robot Garage wiki](http://robot-garage.home/) (garage LAN only)
