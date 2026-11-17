# Part 1: Build the Wazuh server

[← Back to overview](../README.md) · [Next: Prepare the Pi →](02-pi-baseline.md)

**Goal:** a dedicated Ubuntu VM running Wazuh all-in-one (manager, indexer and dashboard), patched, firewalled to my Mac only, and reachable at a fixed address.

| Setting | Value | Why |
| --- | --- | --- |
| Hypervisor | UTM on an Apple Silicon Mac | Free, runs ARM64 Linux natively |
| OS | Ubuntu 24.04.5 LTS (ARM64) | Supported by Wazuh 4.14 |
| vCPU / RAM / disk | 4 / 12 GB / ~80 GB (65.8 GB used on the Mac) | Wazuh all-in-one minimum is 4 vCPU, 8 GiB, 50 GB |
| Network | UTM **Shared Network** | Only the Mac can reach the VM |

![UTM VM settings](../images/01-utm-settings.png)

## 1. Install Ubuntu

1. Create a new VM in UTM with the settings above and attach the Ubuntu 24.04 ARM64 ISO.
2. At the boot menu, choose **Try or Install Ubuntu**, then pick **Install Ubuntu** on the next screen.
3. On the installer screens:
   - **Installer update available:** yes, update it. This updates the installer itself, not Ubuntu.
   - **Default selection** (not Extended). A SIEM doesn't need office apps.
   - Leave third-party drivers and media codecs **unchecked**.
   - **Erase disk and install Ubuntu.** This only erases the VM's virtual disk.
   - **Active Directory:** leave unchecked.
4. When it asks you to restart, eject the ISO first (the disc icon in UTM's toolbar → **Eject**), then press Enter.

**If it fails:** my first attempt booted into the "Try Ubuntu" live session by mistake. `apt` then failed with "No space left on device" and "Stale file handle", and the prompt read `ubuntu@ubuntu`. That session runs from RAM, not the disk. Run `df -h /`: if the filesystem is `/cow` or `overlay`, shut down and choose **Install Ubuntu**.

## 2. Patch before anything else  **[VM]**

```bash
sudo apt update && sudo apt full-upgrade -y
sudo reboot
```

![Ubuntu version and kernel](../images/01-ubuntu-version.png)

At the time, a critical Linux kernel bug, [CVE-2026-98432](https://thehackernews.com/2026/11/red-hat-patches-98-rated-linux-tcp-rce.html), had just been disclosed, and the fix wasn't out yet for Ubuntu 24.04's 7.0 kernel. I kept the VM on UTM's Shared Network, reachable only from my Mac, until a later update brought it to the patched 7.0.0-43.

**If it fails:** after rebooting, UTM showed "Display output is not active." Ubuntu was running fine; only the virtual display had stopped. Pressing **Control + Option + F3** opened a text login.

## 3. Add SSH so I can manage it from the Mac  **[VM]**

```bash
sudo apt install -y openssh-server
whoami
hostname -I
```

**[Mac]**

```bash
ssh comp1@WAZUH_VM_IP
```

The first time, SSH shows the server's fingerprint and asks whether to trust it. Before typing `yes`, I checked it against the real key on the VM:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

If the two fingerprints match, it's the right machine.

## 4. Firewall: allow only my Mac  **[VM]**

Add the allow rules **before** enabling the firewall, or you'll cut off your own SSH session.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from UTM_HOST_IP to any port 22 proto tcp
sudo ufw allow from UTM_HOST_IP to any port 443 proto tcp
sudo ufw enable
sudo ufw status verbose
```

`UTM_HOST_IP` is the Mac as seen from inside UTM's Shared Network (`192.168.64.1` by default). Port 22 is SSH and port 443 is the Wazuh dashboard.

## 5. Install Wazuh  **[VM]**

Confirm the VM has at least 4 cores with `nproc`, then:

```bash
sudo apt install -y curl
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```

It takes 10–20 minutes. At the end it prints the `admin` password; save it straight into a password manager. To see it again later:

```bash
sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt | grep -A1 "'admin'"
```

Check the version, then stop routine `apt upgrade` runs from upgrading Wazuh unexpectedly:

```bash
sudo /var/ossec/bin/wazuh-control info
sudo sed -i "s/^deb /#deb /" /etc/apt/sources.list.d/wazuh.list
sudo apt update
```

![Wazuh version](../images/01-wazuh-version.png)

Version 4.14.10 is past 4.14.3, which fixed two critical Wazuh bugs from 2026 ([CVE-2026-25769](https://www.cvelogic.com/cve/CVE-2026-25769), [CVE-2026-25770](https://www.tenable.com/cve/CVE-2026-25770)). Both only affect multi-server cluster setups, but staying current costs nothing.

## 6. Log into the dashboard  **[Mac]**

Open `https://WAZUH_VM_IP`, accept the self-signed certificate warning (**Advanced → Proceed**) and log in as `admin`.

**If it fails:** Chrome showed `ERR_ADDRESS_UNREACHABLE` even though SSH worked. Recent macOS versions ask each app for local network access. Turning on **Google Chrome** in **System Settings → Privacy & Security → Local Network** fixed it.

## 7. Give the VM a fixed address  **[VM]**

UTM hands out addresses automatically, so the VM's IP could change after a restart. Find the connection name, then pin it:

```bash
nmcli con show
sudo nmcli con mod "netplan-enp0s1" ipv4.method manual ipv4.addresses WAZUH_VM_IP/24 ipv4.gateway UTM_HOST_IP ipv4.dns UTM_HOST_IP
sudo nmcli con up "netplan-enp0s1"
```

Use the **NAME** from the row whose **DEVICE** is your network interface; mine was `netplan-enp0s1`.


## 8. Turn off the desktop  **[VM]**

Once the dashboard works, boot to text mode to free RAM for Wazuh's indexer. Nothing is uninstalled.

```bash
sudo systemctl set-default multi-user.target
sudo reboot
```

To bring the desktop back: `sudo systemctl set-default graphical.target && sudo reboot`.

Make a backup now: shut the VM down, right-click it in UTM and choose **Clone**.

## Checkpoint

- [ ] `https://WAZUH_VM_IP` loads the Wazuh dashboard
- [ ] `sudo ufw status` shows only 22 and 443, both from `UTM_HOST_IP`
- [ ] The VM keeps `WAZUH_VM_IP` after a reboot

[Next: Prepare the Pi →](02-pi-baseline.md)
