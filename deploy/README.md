# Setting up the Pi

Written at the desk and **not yet tried on the Pi**: treat every step as a checklist to confirm,
and fix this file where reality differs. Raspberry Pi 4 only (pigpio has no Pi 5 support).
Wiring and power-up order: `docs/CONNECTIONS.md`.

## 1. OS

Raspberry Pi OS, 64-bit: Lite, or the desktop image when a screen at the site is wanted.
Check with `dpkg --print-architecture` (must say `arm64`).

In Raspberry Pi Imager's OS customisation: hostname `ugr-rig`, the user, SSH on, and the
WiFi you are at now (it is the network the Pi gets its packages and Tailscale over). The unit
files assume the user `ugr`; with another user (the first install used `admin`) §6 rewrites
them. Below, `$USER` is whoever you log in as.

```
sudo apt update && sudo apt full-upgrade -y
sudo apt install -y git python3-venv
sudo usermod -aG dialout,plugdev,gpio $USER   # UART, camera USB, GPIO; log out and in again
cd ~ && git clone https://github.com/horv-akos/ugr_rig.git ugr_rig
```

The repository is public, so the clone needs no key. A reinstalled Pi has a new SSH host key:
on the laptop, `ssh-keygen -R ugr-rig` (and `-R` its old IP) before the first `ssh`.

The camera's USB node is root's until a udev rule gives it to `plugdev` (without it
`ugrctl camera info` fails with `[-7] I/O problem` and works under `sudo`):

```
sudo cp ~/ugr_rig/deploy/ugr-camera.rules /etc/udev/rules.d/60-ugr-camera.rules
sudo udevadm control --reload && sudo udevadm trigger --subsystem-match=usb
```

Replug the camera if it was already connected.

If `~/ugr_data` was copied off before the reinstall, put it back now: it holds the position
and camera profiles, the calibrations and the studies. `config/*.toml` come with the repo.

### Desktop image only

Its GVFS volume monitors (`gvfs-gphoto2-volume-monitor`, `gvfs-mtp-volume-monitor`) claim
the camera's USB interface as soon as it is plugged in, and the rig then gets `CameraBusy`.
Mask them for every user who logs in to the desktop:

```
sudo systemctl --global mask gvfs-gphoto2-volume-monitor.service gvfs-mtp-volume-monitor.service
sudo reboot
pgrep -af 'gvfs.*(gphoto2|mtp)'    # with the camera on: must print nothing
```

If something still shows up, remove the backends instead: `sudo apt remove gvfs-backends`
(read what apt wants to take with it before saying yes). Masking stops the desktop from showing
the camera as a drive; the rig never needs that.

On site the desktop's Chromium opens the pages at `http://localhost:8000/home`. Turn the
monitor off (or away) while a study records: a lit screen in the cab is a light source and
reflects in the glazing. If the desktop is only wanted now and then,
`sudo systemctl set-default multi-user.target` boots to the console, and
`sudo systemctl start graphical.target` starts the desktop when needed.

## 2. UART for the drivers

The TMC2209s are configured over the PL011 UART on GPIO14/15 (`docs/CONNECTIONS.md` §6).

In `/boot/firmware/config.txt`, under `[all]`:

```
enable_uart=1
dtoverlay=disable-bt
```

Then `sudo raspi-config` → Interface Options → Serial Port: login shell over serial **No**,
serial port hardware **Yes**. Reboot. `/dev/serial0` should now point at `ttyAMA0`.

## 3. pigpio

`pigpiod` must run with `-t 1` (PCM clock). Raspberry Pi OS Bookworm ships it
(`apt policy pigpio`: 1.79, installed, daemon in `/usr/bin`), which the unit assumes. Built
from source instead (github.com/joan2937/pigpio; `make`, `sudo make install`), the daemon is in
`/usr/local/bin`: change `ExecStart` in the unit to match, or it fails to start.

```
cd ~/ugr_rig
sudo cp deploy/pigpiod.service /etc/systemd/system/
sudo systemctl daemon-reload && sudo systemctl enable --now pigpiod
```

## 4. The code

Cloned in §1. Then:

```
cd ~/ugr_rig
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/python -m pytest -q tests/
.venv/bin/python -m tools.mountctl --backend sim selftest
```

All wheels exist for 64-bit ARM (numpy, scipy, rawpy, gphoto2 with libgphoto2 bundled). If pip
starts compiling something, stop and check the Python version against the wheels.

## 5. First contact with the hardware, before the service

Power-up order of `docs/CONNECTIONS.md` §7, motor rocker **on**, then:

```
.venv/bin/python -m tools.mountctl drivers      # writes both TMC2209s and reads them back
.venv/bin/python -m tools.ugrctl camera info    # the 2000D over USB
```

`drivers` must end with `verified`. It prints the microstepping (1/16) and the currents the
drivers actually hold. If it says a driver does not answer: motor rail on? serial console off?
1 kOhm on TX? Only after this passes, `mountctl limits`, then the measurements of
`docs/PIVOT_DETAIL.md` §8.

## 6. The service

The unit and the sudoers file name the user `ugr` and `/home/ugr`; these lines install them
for whoever runs them (for `ugr` they are a plain copy):

```
cd ~/ugr_rig
sed -e "s/^User=ugr$/User=$USER/" -e "s/^Group=ugr$/Group=$(id -gn)/" -e "s#/home/ugr/#$HOME/#g" \
  deploy/ugr-rig.service | sudo tee /etc/systemd/system/ugr-rig.service > /dev/null
sed "s/^ugr /$USER /" deploy/ugr-shutdown.sudoers > /tmp/ugr-shutdown
sudo install -m 0440 /tmp/ugr-shutdown /etc/sudoers.d/ugr-shutdown
sudo visudo -c                      # must say the files parse; a broken sudoers locks sudo out
grep -E "^(User|Group|WorkingDirectory|ExecStart)" /etc/systemd/system/ugr-rig.service
sudo systemctl daemon-reload && sudo systemctl enable --now ugr-rig
journalctl -u ugr-rig -f            # prints the URLs it answers on
```

The sudoers file lets the rig's user run exactly `systemctl poweroff` and nothing else: the
Home page's **Shut down** button. Use it before switching the bench supply off; cutting power
under a running Pi can corrupt the SD card. The button is refused while the head moves, a
study records or analysis runs.

## 7. The Pi's own WiFi

The Pi has one radio, so wlan0 is either a client of a known WiFi or the rig's access point,
never both. The setup: join a known WiFi when one is in range (internet, Tailscale, updates),
otherwise start its own. NetworkManager picks by `autoconnect-priority`, highest first; the
access point is always "available", so it gets the lowest.

```
sudo nmcli con add type wifi ifname wlan0 con-name ugr-ap autoconnect yes ssid UGR-RIG \
  802-11-wireless.mode ap 802-11-wireless.band bg ipv4.method shared \
  wifi-sec.key-mgmt wpa-psk wifi-sec.psk "<a passphrase of your choice>" \
  connection.autoconnect-priority 0
nmcli -f NAME,TYPE,AUTOCONNECT,AUTOCONNECT-PRIORITY con show
sudo nmcli con mod "<the known WiFi's connection>" connection.autoconnect-priority 10
```

Imager's WiFi shows up as `preconfigured`. More known networks (the site's, a phone hotspot):
`sudo nmcli dev wifi connect "<SSID>" password "<pass>"`, then give them priority 10 too.
Don't `con up ugr-ap` over an SSH session on WiFi: it drops that session. To try the access
point, reboot out of range of the known networks (or with them switched off), join `UGR-RIG`
from the laptop and `ssh <user>@10.42.0.1`.

`ipv4.method shared` hands out addresses; on its own network the Pi is `10.42.0.1`, so the
pages are at `http://10.42.0.1:8000/`. On a known WiFi they are at `http://ugr-rig.local:8000/`
(or the IP the server prints). Once the access point is up, NetworkManager does not go back to a
known WiFi on its own: `sudo nmcli con up "<connection>"`, or reboot near it.

### 7.1 Tailscale

For SSH and the pages from anywhere, while the Pi is on a known WiFi or Ethernet. On its own
access point it has no internet, so Tailscale is down there; use `10.42.0.1`.

```
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up                    # prints a login link; open it on the laptop and log in
tailscale status && tailscale ip -4
```

A reinstalled Pi is a new machine to Tailscale. In the admin console (Machines), delete the old
`ugr-rig` first, or the new one is named `ugr-rig-1`, and switch key expiry off for the new one
so it does not drop out after months. Then `ssh <user>@ugr-rig` and `http://ugr-rig:8000/home`
from any machine on the tailnet. `sudo tailscale up --ssh` lets Tailscale handle SSH
itself instead of the Pi's sshd; plain sshd over the tailnet works as well.

### 7.2 Updating the code

```
cd ~/ugr_rig && git pull
.venv/bin/pip install -r requirements.txt    # when requirements.txt changed
sudo systemctl restart ugr-rig                # loses the head's position: re-zero after
```

When a file in `deploy/` changed, install it again as in its section (§6 for the unit).

## 8. Keeping the Pi alive

Added after the rig froze following hours of running (2026-11-26). Three pieces, untried on the Pi:

```
# the memory cap is in the unit §6 installed
sudo mkdir -p /etc/systemd/system.conf.d /etc/systemd/journald.conf.d /var/log/journal
sudo cp deploy/ugr-watchdog.conf /etc/systemd/system.conf.d/
sudo cp deploy/ugr-journald.conf /etc/systemd/journald.conf.d/90-ugr-persistent.conf
sudo systemd-tmpfiles --create --prefix /var/log/journal
sudo systemctl daemon-reexec && sudo systemctl restart systemd-journald ugr-rig
```

Check them:

```
systemctl show ugr-rig -p MemoryMax -p MemorySwapMax   # 3221225472, 0
systemctl show -p RuntimeWatchdogUSec                  # 14s
journalctl --list-boots                                 # more than one line after a reboot
journalctl -u ugr-rig | grep health:                    # one line every 10 min
vcgencmd get_throttled                                  # 0x0: no undervoltage since boot
```

- **Memory cap** (`MemoryMax=3G`, `MemorySwapMax=0` in `ugr-rig.service`): a runaway server is
  killed and restarted inside its service instead of starving SSH. The restart loses the
  head's position; re-zero. `journalctl -u ugr-rig` then says `oom-kill`.
- **Hardware watchdog** (`ugr-watchdog.conf`): a Pi hung for 14 s reboots itself.
- **Persistent journal** (`ugr-journald.conf`): the log survives a reboot, capped at 200 MB.
  The server writes a `health:` line every 10 min (its memory, the analysis worker's, memory
  left on the Pi, swap, load, CPU temperature, undervoltage flags) and warns when the Pi is low
  on memory. `/api/system` returns the same figures.

### If the Pi stops answering

Pulling the power under a struggling Pi is what risks the SD card, and a damaged card makes
every later boot worse. Try the page's **Shut down** first, or wait a couple of minutes for the
watchdog. If it has to be cut and then misbehaves (commands that write hang, `sudo` hangs, no
SSH), before reflashing:

1. Copy `~/ugr_data` off first, if it still boots far enough for `scp`. Otherwise read the card
   on a Linux machine (ext4; WSL2 can with `wsl --mount` and a USB card reader).
2. With the card in any PC, the FAT boot partition shows as a drive (`bootfs`). Append to the
   one line of `cmdline.txt`, after a space, no new line:
   `systemd.mask=ugr-rig.service fsck.mode=force fsck.repair=yes`
   (skip `fsck.repair=yes` if the line has it already). The rig service stays off and the
   root filesystem is checked and repaired at boot.
3. Boot with a screen on micro-HDMI 0 (next to USB-C) and a keyboard, and watch the check. In
   an emergency shell: `fsck -y /dev/mmcblk0p2`.
4. Once it boots: `dmesg | grep -iE "mmc|ext4|i/o error|voltage|oom"`, `vcgencmd get_throttled`,
   `journalctl -b -1 -u ugr-rig` (previous boot, needs the persistent journal).
5. Take the three words back out of `cmdline.txt`, or every boot checks and the rig never starts.
6. If an edit to `cmdline.txt` is gone the next time the card is in the PC, or fsck keeps
   finding errors, the card is failing: data off, a new card (high endurance), reflash.

## Known gaps

- **No clock.** The Pi has no RTC, and on its own WiFi there is no internet time. Study ids and
  timestamps come from the system clock, so after a cold start they can be wrong until the clock
  is set (e.g. `sudo date -s ...` over SSH). Fixing this properly needs a decision: an RTC module
  (hardware), or the page sending the browser's time to the server.
- **Joining another WiFi** (from the desktop's network menu, say, for internet time or updates)
  takes wlan0 off the access point: one radio, one role. `sudo nmcli con up ugr-ap` brings the
  rig's network back.
