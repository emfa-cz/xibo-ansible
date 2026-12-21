# xibo-ansible

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

An Ansible playbook that turns a **clean Debian 13 (trixie) install** into a
fully featured **Xibo digital-signage kiosk**:

- a dedicated, unprivileged user (`xibo`) that cannot log in interactively,
- the **Xibo Player** (the official Xibo Signage snap) running full screen in the
  **Cage** Wayland compositor,
- the kiosk **starts automatically on boot** — no desktop environment, no login
  prompt, no keyboard needed,
- a sensible baseline around it: SSH hardening, automatic security updates, a
  watchdog, maintenance helpers, an optional firewall, and an optional nightly reboot.

> Tested on `testkiosk` (Debian 13.5, Intel Haswell, Xibo player snap 4.0.13):
> idempotent and survives a reboot. See [Verification](#verification).

---

## How it works

There is **no desktop environment** on the box. Graphics are handled directly by
a single kiosk service:

```
systemd (graphical.target)
   └── cage@tty1.service            (systemd service, User=xibo, PAMName=cage)
         └── /usr/bin/cage -- /usr/bin/snap run xibo-player
               └── xibo-player (Electron) on Wayland, GPU accelerated
```

- **Cage** is a minimal Wayland compositor built for kiosks. It runs a single
  application full screen and offers no way to "escape" it.
- The service registers as a graphical session and, through `PAMName=cage` plus
  `/etc/pam.d/cage`, logs the user in **without a password** and registers the
  session with `systemd-logind` (which is what makes DRM/GPU, audio and input
  devices work).
- The Xibo player is an Electron app, so it is launched with the Wayland backend
  (`ELECTRON_OZONE_PLATFORM_HINT=auto`).
- The service instance is the virtual terminal it owns (`cage@tty1.service`), so
  it can easily be moved to a different tty.
- A **watchdog** (a systemd timer running every minute) checks that the service is
  up and that a player process exists under the `xibo` user. If not, it restarts
  the service.

---

## Requirements

**Control node:**
- Linux / WSL with Ansible ≥ 2.15 (developed against `ansible-core 2.20`),
- the `community.general` collection,
- an SSH client and, preferably, an SSH key for the target.

**Target host:**
- Debian 13 (trixie), minimal installation,
- a running SSH daemon and a user that can `sudo`,
- internet access (to install packages and download the player snap).

Install the dependencies:

```bash
ansible-galaxy collection install -r requirements.yml
```

---

## Connection settings

The target address lives in `inventory/hosts.yml`:

```yaml
kiosks:
  hosts:
    testkiosk:
      ansible_host: 10.0.7.241
      kiosk_hostname: testkiosk        # the machine renames itself to this
  vars:
    ansible_user: emfa                # SSH account with sudo
```

**The `sudo` password is never committed.** It is supplied at run time:

```bash
ansible-playbook site.yml -K                                  # interactive prompt
ansible-playbook site.yml -e ansible_become_password=…        # via extra-var
# or a private, git-ignored inventory/local.yml file
```

---

## Usage

```bash
# full provisioning
ansible-playbook site.yml -K

# dry run (changes nothing)
ansible-playbook site.yml -K --check --diff

# only selected parts
ansible-playbook site.yml -K --tags base
ansible-playbook site.yml -K --tags player
ansible-playbook site.yml -K --tags cage,ops

# post-deployment health check
ansible-playbook verify.yml -K
```

Available tags: `base`, `user`, `player`, `cage`, `ops`.

> **Warning:** by default the playbook disables SSH password logins
> (`ssh_password_authentication: "no"`). Before running it, make sure you can reach
> the machine **with an SSH key**. If you need passwords, set the variable to `"yes"`.

---

## What each role does

| Role | Purpose |
|------|---------|
| **base** | hostname, time zone, locale, keymap, baseline packages, NTP (`systemd-timesyncd`), journald (persistent, size-capped), automatic security updates (`unattended-upgrades`), SSH hardening, kernel command line (GRUB: quiet, `consoleblank=0`, hidden cursor), optional Ctrl+Alt+Del masking |
| **kiosk_user** | creates the dedicated user (default `xibo`), adds it to `video/audio/render/input/plugdev/…`, locks the password, prepares the home directory |
| **xibo_player** | installs `snapd`, waits for the daemon, installs the `xibo-player` snap, installs fonts, optionally pre-seeds the CMS connection (see below) |
| **cage_session** | installs `cage` plus Mesa/VA-API packages, deploys the `/etc/pam.d/cage` PAM stack and the `cage@.service` template, enables the service on the chosen tty, switches to `graphical.target` and disables the getty on that VT |
| **kiosk_ops** | watchdog (system service + timer), the `kiosk-status` helper, optional nightly reboot, optional firewall (nftables) |

---

## Configuration (variables)

Everything lives in `group_vars/all.yml` and can be overridden per host in the inventory.

| Variable | Default | Meaning |
|----------|---------|---------|
| `kiosk_hostname` | *(in inventory)* | Machine hostname |
| `kiosk_timezone` | `Europe/Prague` | Time zone |
| `kiosk_locale` | `en_US.UTF-8` | System locale |
| `kiosk_keymap` | `cz` | Console keyboard layout |
| `kiosk_user` | `xibo` | Dedicated player user |
| `kiosk_user_groups` | `video, audio, render, input, plugdev, netdev, bluetooth` | User groups |
| `xibo_snap_name` | `xibo-player` | Snap name |
| `xibo_snap_channel` | `stable` | Snap channel (`stable`/`beta`/`edge`) |
| `xibo_disable_snap_refresh` | `false` | Pin the player (disable automatic snap refresh) |
| `xibo_cms_url` / `xibo_cms_key` | *(empty)* | Optional CMS pre-provisioning |
| `cage_tty` | `tty1` | Virtual terminal used for the kiosk |
| `player_command` | `/usr/bin/snap run xibo-player` | What Cage launches |
| `player_environment` | `ELECTRON_OZONE_PLATFORM_HINT=auto`, `XDG_SESSION_TYPE=wayland` | Player environment |
| `disable_console_blanking` | `true` | Keep the console from blanking |
| `grub_cmdline_extra` | `quiet loglevel=3 vt.global_cursor_default=0` | Kernel parameters |
| `mask_ctrl_alt_del` | `false` | Disable Ctrl+Alt+Del reboot |
| `ssh_password_authentication` | `no` | SSH key-only access |
| `ssh_permit_root_login` | `no` | Disable root login |
| `enable_watchdog` | `true` | Enable the watchdog |
| `watchdog_interval` | `1min` | Watchdog period |
| `enable_nightly_reboot` | `false` | Nightly reboot |
| `nightly_reboot_time` | `03:30` | Nightly reboot time |
| `enable_firewall` | `false` | Enable nftables |
| `unattended_upgrades_enable` | `true` | Automatic security updates |
| `unattended_upgrades_auto_reboot` | `false` | Reboot automatically after updates |
| `journald_max_use` | `200M` | Journal size limit |

---

## CMS pre-provisioning (optional)

The player normally asks for the CMS details (URL, key, display name) on first
start. For bulk deployment the credentials can be pre-seeded:

```yaml
xibo_cms_url: "https://cms.example.com"
xibo_cms_key: "your-cms-key"
```

The playbook then writes a `config.json` inside the snap sandbox
(`…/snap/xibo-player/current/.config/xibo-player/config.json`) **only if it does
not exist yet** — an existing configuration (including the generated
`hardwareKey`) is never overwritten. The display then registers automatically and
only needs to be authorised in the CMS.

---

## Managing and diagnosing the kiosk

```bash
# quick status overview (IP, player version, service state, recent logs)
kiosk-status

# service state
systemctl status cage@tty1.service
systemctl restart cage@tty1.service      # manual kiosk restart

# logs
journalctl -u cage@tty1.service -f

# watchdog
journalctl -t xibo-kiosk-watchdog
systemctl list-timers 'xibo-kiosk-watchdog.timer'

# change the player version/channel
sudo snap refresh xibo-player --channel=edge
```

---

## Verification

`verify.yml` checks the key expectations and fails if any of them is not met:

```bash
ansible-playbook verify.yml -K
```

Output on the reference machine:

```
host          : testkiosk (10.0.7.241)
default target: graphical.target
cage session  : active
player procs  : 7
player        : xibo-player  4.0.13   265  latest/stable  xibosignage
```

A second `site.yml` run finishes with `changed=0` (fully idempotent), and the
kiosk comes up correctly after `systemctl reboot`.

---

## Repository layout

```
xibo-ansible/
├── ansible.cfg
├── requirements.yml            # required collections
├── site.yml                    # main playbook
├── verify.yml                  # post-deployment check
├── inventory/
│   └── hosts.yml               # list of kiosks (no credentials)
├── group_vars/
│   └── all.yml                 # all tunable variables
└── roles/
    ├── base/                   # OS baseline, updates, hardening
    ├── kiosk_user/             # dedicated user
    ├── xibo_player/            # snapd + Xibo player + CMS seed
    ├── cage_session/           # Cage, PAM, systemd service, autostart
    └── kiosk_ops/              # watchdog, kiosk-status, reboot, firewall
```

---

## Troubleshooting

| Symptom | What to check |
|---------|---------------|
| The kiosk does not come up | `systemctl status cage@tty1.service`, `journalctl -u cage@tty1.service -b` |
| Black screen | Is `cage` running? Is the user in the `video` group? Does `ConditionPathExists=/dev/tty0` hold? |
| The player does not start | `snap run xibo-player`, `snap connections xibo-player` (must include `wayland`) |
| It does not start after a change | Is `graphical.target` the default? `systemctl get-default` |
| SSH lost after deployment | Was a working SSH key in place? (`ssh_password_authentication: "no"`) |
| The snap never updates itself | `xibo_disable_snap_refresh` must be `false` |

---

## Notes

- The official Linux Xibo player ships as a **snap** (`xibo-player`). This is not
  the old 1.8 snap — the current line is 4.x (Electron, Wayland).
- We deliberately avoid a desktop environment and display manager; everything is
  driven by a single systemd service, which is the most robust option for a kiosk.
- The playbook is designed to be run repeatedly without side effects (idempotent).

---

## License

Released under the [MIT License](LICENSE).

> This licence covers only the contents of this repository (the Ansible
> playbook). The Xibo Player itself is a separate, third-party product
> distributed by Xibo Signage as the `xibo-player` snap under its own licence
> (AGPL-3.0); Cage and the other Debian packages keep their respective licences.
