# Part 2: Prepare the Pi

[← Part 1](01-wazuh-server.md) · [Overview](../README.md) · [Next: Tailscale and the agent →](03-tailscale-and-agent.md)

**Goal:** a fully patched Pi, kept current on my own schedule.

My Pi is a Raspberry Pi 4 (2 GB) in an aluminum case for cooling. It runs headless (no monitor or keyboard) on Wi-Fi, with Pi-hole serving DNS for the whole home network through my TP-Link router.

I installed Pi-hole by following Raspberry Pi's [Pi-hole tutorial](https://www.raspberrypi.com/tutorials/running-pi-hole-on-a-raspberry-pi/), and set the Pi up for headless use with the official [remote access documentation](https://www.raspberrypi.com/documentation/computers/remote-access.html).

![Pi-hole dashboard](../images/02-pihole-dashboard.png)

*Pi-hole was already blocking about 71% of all DNS queries on my network.*

```bash
# [Pi] confirm what you're running
uname -r && head -n 4 /etc/os-release
```

![Pi OS and kernel](../images/02-pi-os-release.png)

## 1. Patch everything  **[Pi]**

```bash
sudo apt update && sudo apt full-upgrade -y
sudo reboot
```

This mattered right away: a critical Linux kernel bug, [CVE-2026-98432](https://thehackernews.com/2026/11/red-hat-patches-98-rated-linux-tcp-rce.html), had just been disclosed. It lets an unauthenticated attacker trigger a use-after-free with a single crafted TCP connection to any open port. The upgrade moved the kernel from 6.18.50 to the fixed **6.18.60**.

![Kernel upgrade in the apt history](../images/02-pi-kernel-patch.png)

**If it fails:** I first typed `sudo apt update && upgrade sudo apt full-upgrade -y`. `apt update` ran, then the shell said `upgrade: command not found` and the upgrade never happened. Check the command if the output looks short.

## 2. Updates: manual on purpose  **[Pi]**

I deliberately left automatic updates off. The Pi is the DNS server for my whole home network, so I'd rather apply updates myself and confirm Pi-hole and the Wazuh agent still work afterward. I update regularly with:

```bash
sudo apt update && sudo apt full-upgrade -y
sudo reboot
```

Kernel updates only take effect after the reboot.

If you'd rather have security updates install automatically, Debian's `unattended-upgrades` does that:

```bash
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
```

## Bonus: recovering a forgotten password without a monitor

I had forgotten the Pi's login password, and the usual fix (`init=/bin/sh` in `cmdline.txt`) needs a screen and keyboard. Instead, I used systemd's ability to run a script once at boot.

**[Mac]** Power off the Pi, put its SD card in the Mac (a drive called **bootfs** appears) and run:

```bash
cd /Volumes/bootfs
cp cmdline.txt cmdline.txt.bak
cat > reset.sh <<'EOF'
#!/bin/bash
U=$(getent passwd 1000 | cut -d: -f1)
echo "$U:TempPass123" | chpasswd
sed -i 's| systemd.run.*||' /boot/firmware/cmdline.txt
rm -f /boot/firmware/reset.sh
exit 0
EOF
sed -i '' 's|$| systemd.run=/boot/firmware/reset.sh systemd.run_success_action=reboot systemd.unit=kernel-command-line.target|' cmdline.txt
cat cmdline.txt
```

The script sets a temporary password on the first user account, removes its own boot entry and deletes itself. Eject the card, boot the Pi, wait about 3 minutes, SSH in with the temporary password and run `passwd` right away.

**If it fails:** when I went to log in, I typed `sudo` instead of `ssh`, so my Mac kept asking for **its own** password. Check the command before assuming the reset didn't work.

**Why this matters:** anyone with a few minutes of physical access to the SD card can do the same thing. Treat the card as sensitive.

## Checkpoint

- [ ] `uname -r` shows 6.18.60 or newer
- [ ] `sudo apt update` followed by `apt list --upgradable` shows nothing waiting

[Next: Tailscale and the agent →](03-tailscale-and-agent.md)
