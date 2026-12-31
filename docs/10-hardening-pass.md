# Part 10 (Update): A hardening pass across the lab

[← Part 9](09-wazuh-on-proxmox.md) · [Overview](../README.md)

**Why:** after Part 9, everything in the lab runs around the clock. That makes it worth asking how exposed each machine really is. This part maps what's reachable, patches everything, **verifies** the security controls I set up on the Proxmox server earlier, and works through the next round of CIS fixes on the Pi. It ends by sorting the Pi's remaining vulnerabilities into what I can fix and what has to wait for Debian.

**Result:**
- Every machine's open ports match my Tailscale access rules.
- I found and closed a gap that let SSH skip the Proxmox server's two-factor login.
- Seven more CIS checks pass on the Pi (103 → **109** passed, score 54% → **57%**).
- I removed four packages the Pi didn't need, which cleared 12 vulnerability findings (111 → 99), 5 of them High.

**Labels in this part:** **[Mac]** · **[Pi]** · **[VM]** (the Wazuh server, `siem-at-home@wazuh`) · **[Proxmox]** (the web interface, or its shell at `root@pve`) · **[Dashboard]** (the Wazuh dashboard)

## Progress

| Step | Status |
| --- | --- |
| 1. Map the attack surface | ✅ |
| 2. Patch the Pi | ✅ |
| 3. Upgrade the Pi's agent from the server | ✅ |
| 4. Confirm the Wazuh server is current | ✅ |
| 5. Verify the Proxmox server | ✅ (one finding, fixed) |
| 6. CIS Tier 1 fixes on the Pi | ✅ |
| 7. Rescan and compare | ✅ |
| 8. Vulnerability triage | ✅ |
| 9. File integrity alerts | ✅ |

## 1. Map the attack surface  **[Mac]**

Before hardening anything, I checked what each machine actually exposes. I ran nmap from my Mac against the Tailscale address of each machine, using the ports anything in the lab listens on:

```bash
brew install nmap
nmap -Pn -p 22,53,80,443,1514,1515,8006 PI_TS_IP
nmap -Pn -p 22,53,80,443,1514,1515,8006 PVE_TS_IP
nmap -Pn -p 22,53,80,443,1514,1515,8006 WAZUH_PVE_TS_IP
```

`-Pn` skips nmap's "is it up?" ping, which Tailscale may not answer.

![nmap scans of the Pi, the Proxmox server and the Wazuh VM over Tailscale](../images/10-hardening/10-nmap-tailscale.png)

| Machine | Open | Matches the Tailscale rule |
| --- | --- | --- |
| Pi | 22, 53, 80, 443 | `pi4:22,53,80,443` (Part 8) |
| Proxmox | 22, 8006 | `host:pve` 22, 8006 |
| Wazuh VM | 22, 443 | `host:wazuh-pve` 22, 443 |

Everything else shows **filtered**: Tailscale dropped it before it reached the machine. The Wazuh agent ports (1514/1515) are filtered from my Mac on every machine, so Part 7's lockdown still holds.

**Only scan addresses you own.** I did this from a different network, so I only scanned **Tailscale** addresses. Those go through the encrypted tunnel to my own machines. A home-style address like `192.168.0.x` on someone else's network would hit **their** devices instead. Home network scans wait until I'm home.

**Where the risk actually was:**

| Area | Risk | Handled in |
| --- | --- | --- |
| Pi not patched since November | High | Step 2 |
| Proxmox server, not reviewed since setup | High | Step 5 |
| One flat home network | Medium | Later (network segmentation) |
| Tailscale devices with key expiry off | Medium | Protected by MFA on the Tailscale account |
| Internet-facing | Low: nothing is port-forwarded, and Tailscale only makes outgoing connections | n/a |

## 2. Patch the Pi  **[Pi]**

**Protect the Wazuh agent first.** An agent newer than the server stops reporting. I checked whether apt could upgrade it:

```bash
apt-cache policy wazuh-agent
```

Mine showed only `/var/lib/dpkg/status`: the agent was installed from a downloaded package in Part 3, so apt won't touch it. If yours lists `packages.wazuh.com`, run `sudo apt-mark hold wazuh-agent` before upgrading.

**Upgrade and reboot:**

```bash
sudo apt update
apt list --upgradable
sudo apt full-upgrade -y
sudo reboot
```

**Away from home?** My router hands out the Pi as the DNS server, so if the Pi doesn't come back, DNS breaks for the whole house. Only reboot remotely if someone at home could power-cycle it.

**Check it came back:**

```bash
uname -r
systemctl is-active pihole-FTL wazuh-agent tailscaled
dig @127.0.0.1 example.com +short
```

![The patched Pi: new kernel, all three services active, Pi-hole answering DNS](../images/10-hardening/10-pi-patched.png)

The kernel moved to **6.18.65**, all three services came back on their own, and Pi-hole answers DNS.

## 3. Upgrade the Pi's agent from the server  **[VM]**

In Part 9, the agent list showed a red dot: the Pi's agent was 4.14.10 and the server 4.14.12. Wazuh can push agent upgrades from the server:

```bash
sudo /var/ossec/bin/agent_upgrade -l
sudo /var/ossec/bin/agent_upgrade -a 001 -v v4.14.12
```

The first command lists outdated agents, and the second upgrades agent 001 to exactly the server's version.

**Always include `-v`.** The tool's help says that without it, it upgrades to the **latest** Wazuh version, which would be newer than my frozen server (Part 9) and would break reporting.

![agent_upgrade reporting that all agents are up to date](../images/10-hardening/10-agent-upgraded.png)

## 4. Confirm the Wazuh server is current  **[VM]**

I'd already patched the Wazuh VM, so this was just a check:

```bash
sudo apt update && apt list --upgradable
apt-cache policy wazuh-manager
```

![Nothing waiting to upgrade on the Wazuh VM, and wazuh-manager still frozen at 4.14.12](../images/10-hardening/10-wazuh-vm-up-to-date.png)

Nothing is waiting, and `wazuh-manager` still only lists `/var/lib/dpkg/status`, so the version freeze from Part 9 is holding.

## 5. Verify the Proxmox server  **[Proxmox]**

I hardened the Proxmox server when I first set it up, before this guide covered it. Instead of rebuilding it, I **verified** each control as it stands today. That's a better test anyway: settings drift, and some never took effect in the first place.

### Updates

Without a paid subscription, the default "enterprise" repository can't download updates. Mine uses the free no-subscription repository, with the enterprise one disabled:

![Proxmox repositories: no-subscription enabled, enterprise disabled](../images/10-hardening/10-pve-repositories.png)

The yellow "not recommended for production" warning is normal for a home lab.

```bash
pveversion
```

![Proxmox VE 9.3.1](../images/10-hardening/10-pve-version.png)

### Two-factor login

**Datacenter → Permissions → Two Factor** shows a TOTP authenticator and recovery keys for `root@pam`, both set up on Nov 26:

![Two-factor entries for root: TOTP and recovery keys](../images/10-hardening/10-pve-two-factor.png)

Never screenshot the QR code or the recovery keys themselves.

### Firewall

```bash
pve-firewall status
pve-firewall localnet
```

![The Proxmox firewall enabled and running](../images/10-hardening/10-pve-firewall-status.png)

**Datacenter → Firewall** allows SSH (22) and the web interface (8006) from my tailnet and my home network, plus ping from home. Everything else is dropped:

![Proxmox firewall rules](../images/10-hardening/10-pve-firewall-rules.png)

![Firewall options: enabled, input policy DROP](../images/10-hardening/10-pve-firewall-options.png)

**Still to do:** the home network rules let **every** home device reach the login pages. Deleting them wouldn't change that either: with no `management` IP set defined, Proxmox's built-in rules let its whole local network (`pve-firewall localnet` above) reach 22 and 8006. Narrowing it to my Mac means a `management` IP set holding the Mac's reserved address (`MAC_LAN_IP`), tested from a device that should be blocked. That needs me at home, so it's an open item.

### SSH: the finding

I checked the SSH settings folder:

```bash
ls -l --time-style=long-iso /etc/ssh/sshd_config.d/
```

![An empty SSH settings folder on the Proxmox server](../images/10-hardening/10-pve-ssh-config-empty.png)

It was empty. So I tested whether SSH would accept a **password** instead of a key:  **[Mac]**

```bash
ssh -o PubkeyAuthentication=no root@PVE_TS_IP
```

![SSH accepting root's password with key login turned off](../images/10-hardening/10-pve-ssh-password-accepted.png)

**It let me in.** Two-factor protects the **web interface**, but over SSH, root's password alone gave full control of the server, a complete bypass of the MFA. This is the most important finding in this part, and I only caught it because I tested the control instead of trusting my memory of setting it up.

**The fix: keys only.** First make sure key login works, so turning passwords off can't lock me out:  **[Mac]**

```bash
ssh -o PreferredAuthentications=publickey -i ~/.ssh/id_ed25519 root@PVE_TS_IP
ssh-copy-id -i ~/.ssh/id_ed25519.pub root@PVE_TS_IP
ssh -i ~/.ssh/id_ed25519 root@PVE_TS_IP
```

The first test was refused (my key wasn't on the server yet). `ssh-copy-id` installed it, and the next login asked only for my key's passphrase.

Then, in that root session, add the settings, check them, and apply them:  **[Proxmox]**

```bash
cat > /etc/ssh/sshd_config.d/10-hardening.conf <<'EOF'
PermitRootLogin prohibit-password
PasswordAuthentication no
KbdInteractiveAuthentication no
MaxAuthTries 4
EOF
sshd -t && systemctl reload ssh
sshd -T | grep -Ei 'permitrootlogin|passwordauthentication|kbdinteractiveauthentication|maxauthtries'
```

| Setting | Why |
| --- | --- |
| `PermitRootLogin prohibit-password` | Root can log in with a key, which Proxmox's own tools rely on, but never with a password |
| `PasswordAuthentication no`, `KbdInteractiveAuthentication no` | No password logins of any kind |
| `MaxAuthTries 4` | Limits guesses per connection |
| `sshd -t &&` | Only reloads if the settings are valid |
| `sshd -T` | Shows the settings SSH is **actually** using |

![Installing the key, adding the hardening settings, and the settings SSH is now using](../images/10-hardening/10-pve-ssh-keys-only.png)

`permitrootlogin without-password` is the older name for `prohibit-password`, so it's the same setting.

**Prove it,** in a new window, with the same command that got in before:  **[Mac]**

```bash
ssh -o PubkeyAuthentication=no root@PVE_TS_IP
```

![The same password login now refused](../images/10-hardening/10-pve-ssh-password-denied.png)

`Permission denied (publickey)`. Key login still works, and the web interface still has its two-factor login and its own **Shell** as a way back in.

## 6. CIS Tier 1 fixes on the Pi  **[Pi]**

Part 6 left 82 CIS checks failing, each with a reason. In Part 9's rescan, the Pi scored **54%** (103 passed / 85 failed / 19 N/A). After patching (step 2) it was **55%**:

![CIS score before this round of fixes: 104 passed, 84 failed, 55%](../images/10-hardening/10-cis-before.png)

From the failed list, I picked the checks that close real gaps, are low-risk on a headless device, and can be undone. Three of them (42065, 42117, 42118) were on Part 6's "accepted" list, and I'm revisiting them here.

### Before you start

**A safety net.** Open two SSH sessions to the Pi. In the second one, run `sudo -i` and leave it alone. A root shell that's already open keeps working even if a PAM or sudo mistake blocks new logins. Close it only after the final login test.

**Back up everything this step touches:**

```bash
sudo mkdir -p /root/cis-backup
sudo cp -a /etc/pam.d /etc/sudoers /etc/sudoers.d /etc/systemd/journald.conf.d /usr/share/pam-configs /root/cis-backup/
```

**Record the "before" state:**

```bash
sudo passwd -S root
sudo awk -F: '($2==""){print $1}' /etc/shadow
grep -n nullok /etc/pam.d/common-* || echo "none found"
sudo sudo -V | grep -i "timestamp timeout"
grep -n pam_wheel /etc/pam.d/su
ls /etc/systemd/journald.conf.d/
dpkg -l chrony systemd-timesyncd 2>/dev/null | grep ^ii
timedatectl | grep -E "synchronized|NTP service"
```

![The before state of each setting this step changes](../images/10-hardening/10-pi-before-state.png)

| Check | Before | Plan |
| --- | --- | --- |
| Root's password (`passwd -S`) | `L`: already locked | Nothing to do (6.1) |
| Accounts with an empty password | None | Makes 6.2 safe |
| `nullok` in login settings | Yes (`common-auth`) | Remove (6.2) |
| sudo timeout | 15 minutes by default, not written in config | Write it down (6.3) |
| `su` | Unrestricted (all `pam_wheel` lines commented out) | Restrict (6.4) |
| journald | Only Part 8's `99-persistent.conf` | Add settings (6.5) |
| Time sync | `systemd-timesyncd`, synced | Switch to chrony (6.6) |

`sudo sudo -V` isn't a typo: `sudo -V` only lists its settings when run as root.

### 6.1 Root's password is locked (42152)

`root L` means locked, so root can't log in with a password; I use `sudo`. As Part 6 found, this check can't pass as written: it requires the status to be locked **and** password-set at the same time. It stays on the accepted list, with this output as proof.

### 6.2 Remove `nullok` (42140)

`nullok` lets an account with an **empty** password log in. No account had one, so removing it is safe.

Debian builds the `/etc/pam.d/common-*` login files from templates in `/usr/share/pam-configs/`, so a direct edit gets undone the next time they're rebuilt. Fix the template, then rebuild:

```bash
grep -n nullok /usr/share/pam-configs/*
sudo sed -i 's/ nullok//g' /usr/share/pam-configs/unix
sudo pam-auth-update --enable unix
grep -n nullok /etc/pam.d/common-* || echo "none found - fixed"
```

![nullok found in the unix template, removed, and gone from every login file](../images/10-hardening/10-pi-nullok-removed.png)

Then prove logins still work, from a **new** session:

```bash
ssh pi4@PI_TS_IP
sudo -k; sudo whoami
```

![A fresh login and sudo still working after the change](../images/10-hardening/10-pi-login-test.png)

A future PAM update can put `nullok` back in the template. If it does, Wazuh will flag 42140 again, which is drift detection doing its job.

### 6.3 Write down the sudo timeout (42117)

sudo already stopped trusting a typed password after 15 minutes (the default), but this check wants the setting **written** in both `/etc/sudoers` and a file in `/etc/sudoers.d/`. Always edit these with `visudo`, which checks the syntax before saving:

```bash
sudo visudo -f /etc/sudoers.d/60-timeout
```

That file holds one line:

```
Defaults timestamp_timeout=15
```

Then I added the same line under `Defaults env_reset` in the main file:

```bash
sudo visudo
```

```bash
sudo grep -rn timestamp_timeout /etc/sudoers /etc/sudoers.d/
sudo visudo -c
sudo sudo -V | grep -i "timestamp timeout"
sudo -k; sudo whoami
```

![The timeout written in both places, and visudo -c flagging the new file's permissions](../images/10-hardening/10-pi-sudo-timeout.png)

**If it fails:** `visudo -c` reported `bad permissions, should be mode 0440` for the new file. sudo expects its settings files to be read-only, and may skip files that aren't. Fix it, then check again:

```bash
sudo chmod 0440 /etc/sudoers.d/60-timeout
ls -l /etc/sudoers.d/60-timeout
sudo visudo -c
```

![The file now read-only, and every sudo file parsing OK](../images/10-hardening/10-pi-sudoers-permissions.png)

### 6.4 Restrict `su` (42118)

`su` switches accounts if you know the password. I always use `sudo`, which is logged (Part 6), so I blocked `su` for everyone by limiting it to an empty group:

```bash
sudo groupadd sugroup
sudo nano /etc/pam.d/su
```

Below the commented-out `# auth       required   pam_wheel.so` line, add:

```
auth       required   pam_wheel.so use_uid group=sugroup
```

Test it, typing pi4's **correct** password at the `su` prompt:

```bash
grep -n "^auth.*pam_wheel" /etc/pam.d/su
getent group sugroup
su - pi4
sudo -k; sudo whoami
```

![The new rule active, an empty sugroup, su refused even with the right password, and sudo unaffected](../images/10-hardening/10-pi-su-restricted.png)

### 6.5 journald settings (42159, 42158)

These settings **compress** stored logs (saving SD card space) and stop journald **forwarding** copies to rsyslog. Before turning forwarding off, I checked that nothing depends on it:

```bash
systemctl is-active rsyslog
ls -l /var/log/auth.log /var/log/syslog
sudo grep -E "<log_format>|<location>" /var/ossec/etc/ossec.conf
```

![No classic log files, and Wazuh reading the journal directly](../images/10-hardening/10-pi-log-sources.png)

The Pi has no rsyslog log files, and Wazuh reads the journal directly (`<location>journald</location>`), plus `pihole.log` and `dpkg.log`. Forwarding off is safe.

42163 wants the **opposite** (forwarding on, for systems that use rsyslog), so 42158 and 42163 can never both pass. I chose journald and accept 42163.

```bash
sudo tee /etc/systemd/journald.conf.d/60-journald.conf >/dev/null <<'EOF'
[Journal]
Compress=yes
ForwardToSyslog=no
EOF
sudo systemctl restart systemd-journald
systemd-analyze cat-config systemd/journald.conf | grep -E "^(Storage|Compress|ForwardToSyslog)"
```

![The new settings file, but ForwardToSyslog=yes is still the last value listed](../images/10-hardening/10-pi-journald-overridden.png)

**The setting didn't take.** `cat-config` lists journald's settings files in the order they're read, and **the last value wins**. The last `ForwardToSyslog` line still said `yes`. Adding the file names shows which file overrides mine:

```bash
systemd-analyze cat-config systemd/journald.conf | grep -E "^# /|^(Storage|Compress|ForwardToSyslog)="
```

![A built-in syslog.conf, read after my file, switching forwarding back on](../images/10-hardening/10-pi-journald-which-file.png)

A built-in file, `/usr/lib/systemd/journald.conf.d/syslog.conf`, is read after mine (alphabetically, `syslog.conf` comes after `60-…` and `99-…`). A file in `/etc/systemd/journald.conf.d/` with the **same name** replaces it completely:

```bash
sudo tee /etc/systemd/journald.conf.d/syslog.conf >/dev/null <<'EOF'
# Replaces /usr/lib/systemd/journald.conf.d/syslog.conf (CIS 42158): this Pi has no rsyslog
[Journal]
ForwardToSyslog=no
EOF
sudo systemctl restart systemd-journald
systemd-analyze cat-config systemd/journald.conf | grep -E "^# /|^(Storage|Compress|ForwardToSyslog)="
```

![My own syslog.conf in place of the built-in one, and every final value correct](../images/10-hardening/10-pi-journald-fixed.png)

The final values are now `Storage=persistent` (Part 8), `Compress=yes` and `ForwardToSyslog=no`. Wazuh's check only looks for the `no` line in my folder, so it would have passed even with the override in place. That's Part 7's lesson again: **test the control, not just the config.**

**Make sure Wazuh still sees the Pi.** Run `sudo whoami`, then search **[Dashboard]** for `agent.name:pihole and rule.id:5402`:

![Fresh sudo events from the Pi after the journald change](../images/10-hardening/10-wazuh-sudo-events.png)

### 6.6 Switch to chrony (42065)

Accurate time is what makes logs trustworthy; Part 8's whole timeline depended on it. The check wants **chrony**. The Pi used `systemd-timesyncd`, which worked fine, but CIS also wants exactly one program setting the clock, so this is a clean swap.

First, check that Pi-hole isn't also setting the clock:

```bash
sudo pihole-FTL --config ntp.sync.active
```

Mine said `false`. Then install chrony:

```bash
sudo apt install chrony
```

![apt installing chrony and removing systemd-timesyncd](../images/10-hardening/10-pi-chrony-install.png)

apt removes `systemd-timesyncd` automatically, since the two conflict. Check it before typing `Y`.

```bash
sudo systemctl enable --now chrony
systemctl is-active chrony systemd-timesyncd
chronyc tracking
chronyc sources
timedatectl | grep -E "synchronized|NTP service"
```

![chrony active, following a time server, and the clock synchronized](../images/10-hardening/10-pi-chrony-running.png)

chrony is following a time server (`^*`), `Leap status` is `Normal`, and the clock is synchronized.

### 6.7 chrony's user setting (42064)

Switching to chrony made two new checks apply:

- **42063** wants `systemd-timesyncd` running, the opposite of 42065. It fails by design and goes on the accepted list.
- **42064** wants chrony's user (`_chrony`) **written** in its settings. chrony already runs as `_chrony` by default, so writing it down is easy. Like 42117, the check reads **two** places, `/etc/chrony/chrony.conf` and a file in `/etc/chrony/conf.d/`, and needs the line in both:

```bash
echo "user _chrony" | sudo tee /etc/chrony/conf.d/60-cis.conf
echo "user _chrony" | sudo tee -a /etc/chrony/chrony.conf
sudo systemctl restart chrony
grep -rn "^user" /etc/chrony/
ps -o user= -C chronyd
chronyc tracking | grep -E "Reference|Leap"
```

`tee -a` **adds** the line to the end of `chrony.conf`. Without `-a`, `tee` would replace the whole file.

**If it fails:** with the line only in `conf.d`, the rescan still showed 42064 as failed. The check requires both locations.

![The user line in both places, chrony running as _chrony, and still keeping time](../images/10-hardening/10-pi-chrony-user.png)

The `Permission denied` on `chrony.keys` is expected: only root can read chrony's key file. `ps` lists two `_chrony` processes because chrony runs a main process and a helper.

## 7. Rescan and compare  **[Dashboard]**

The agent runs a CIS scan when it starts:

```bash
sudo systemctl restart wazuh-agent
```

All six targeted checks now pass:

![42140, 42117, 42118, 42158, 42159 and 42065 all passed](../images/10-hardening/10-cis-fixed-checks.png)

![Final CIS score: 109 passed, 80 failed, 57%](../images/10-hardening/10-cis-after.png)

| | Passed | Failed | N/A | Score |
| --- | --- | --- | --- | --- |
| Part 9 rescan | 103 | 85 | 19 | 54% |
| After patching (step 2) | 104 | 84 | 19 | 55% |
| After fixes 6.2–6.6 | 108 | 81 | 18 | 57% |
| After 6.7 (chrony user) | **109** | **80** | **18** | **57%** |

**Why the score barely moved at the end:** comparing the before and after exports check by check, six checks went from failed to passed, but installing chrony made **42063** and **42064** start failing. 6.7 fixed 42064; 42063 can't pass while chrony is in use. 109 of 189 applicable checks is 57.7%, which the dashboard rounds down to 57%.

**A 2–3% gain looks small, but the score counts checks, not risk.** Removing `nullok` and restricting `su` closed real paths to root. Most of the remaining failures are by design or need bigger work:

| Remaining failures | About | Plan |
| --- | --- | --- |
| auditd recording | 25 | **Next part.** The biggest single jump |
| Password and login policy | 14 | Later |
| Separate disk partitions | 17 | Not realistic on a single SD card |
| nftables/iptables versions of firewall checks | 12 | By design: ufw chosen (Part 6) |
| journal upload, rsyslog, timesyncd | 6 | By design: the opposites of my choices |
| AIDE, bootloader, root-check logic, outbound deny | about 6 | Compensating controls or not applicable (Part 6) |

With auditd and the password policy done, the realistic ceiling for this Pi is about 75–78%.

**Nothing broke.** Pi-hole's blocked-domain events are still arriving:

![Pi-hole blocked-domain events still arriving](../images/10-hardening/10-pihole-events.png)

And a fresh login with sudo still works. Only then did I close the safety session:

![The final login test](../images/10-hardening/10-pi-final-login.png)

## 8. Vulnerability triage  **[Pi] [Dashboard]**

Patching didn't lower the Pi's vulnerability count: Vulnerability Detection still showed **8 Critical, 25 High, 73 Medium and 5 Low**. So I checked why.

**Is every available fix installed?**

```bash
sudo apt update
apt list --upgradable
dpkg -l libexpat1 libxml2 libkrb5-3 | grep ^ii
```

![All packages up to date, and the installed versions](../images/10-hardening/10-pi-packages-current.png)

Yes. The versions Wazuh reports match what's installed:

![Wazuh's inventory listing the same libexpat1 version](../images/10-hardening/10-vuln-inventory-libexpat.png)

So every remaining finding is waiting on a fix Debian hasn't released yet. A raw count doesn't say much, so I sorted the Critical and High findings by what it would actually take to exploit them on this Pi:

| Package(s) | Counted as | What an attacker would need | On my Pi | Action |
| --- | --- | --- | --- | --- |
| Perl (Module::Load) across 4 packages | 8 Critical (2 bugs × 4) | To choose which module a Perl program loads | Nothing running Perl takes outside input. `perl-base` is a core part of Debian | Wait for Debian |
| Kerberos libraries (4 packages) | 12 High (3 bugs × 4) | A Kerberos **server** to attack | Not a Kerberos server; the libraries come along with SSH and curl | Low risk, wait |
| `ntfs-3g` | 4 High | A local user mounting a crafted Windows-format disk | Never used | **Remove** |
| `bluez` (Bluetooth) | 2 High | To be within Bluetooth range | Bluetooth was switched off in Part 6 | **Remove** |
| Perl YAML, `liberror-perl`, `libexpat1` | 7 High | To feed crafted files to a program | Nothing accepts them from outside | Low risk, wait |

### Remove what the Pi doesn't need

The same approach as Part 5. **Preview first**, because removing a package also removes anything that depends on it:

```bash
apt-cache rdepends --installed ntfs-3g libntfs-3g89t64 bluez libbluetooth3
```

![What depends on each package: libbluetooth3 is needed by network-manager](../images/10-hardening/10-pi-rdepends.png)

**`libbluetooth3` is needed by `network-manager`**, which gives the Pi its static address (Part 8). Removing it would have taken NetworkManager with it and dropped the Pi off the network. It stays. It's only a library: with the `bluez` service gone, nothing listens for Bluetooth. `ntfs-3g` was only needed by `udisks2`, a desktop auto-mounting service a headless Pi doesn't use, so that goes too.

```bash
apt-cache rdepends --installed udisks2
sudo apt purge --simulate ntfs-3g libntfs-3g89t64 udisks2 bluez
```

![The simulation: only the four chosen packages would be removed](../images/10-hardening/10-pi-purge-simulate.png)

Only the four packages show up as `Purg` lines, and `network-manager` isn't among them. Now for real:

```bash
sudo apt purge ntfs-3g libntfs-3g89t64 udisks2 bluez
sudo apt autoremove --purge
```

![autoremove cleaning up 25 leftover packages, including the old kernel's files, and freeing 66.1 MB](../images/10-hardening/10-pi-autoremove.png)

```bash
systemctl is-active pihole-FTL wazuh-agent tailscaled chrony NetworkManager
ip -br addr show eth0
dig @127.0.0.1 example.com +short
```

![All five services active, the Pi still on the network, and DNS working](../images/10-hardening/10-pi-after-removal-checks.png)

| | Critical | High | Medium | Low |
| --- | --- | --- | --- | --- |
| After patching | 8 | 25 | 73 | 5 |
| After removing packages | 8 | **20** | **66** | 5 |

Removing four packages cleared **12 findings** (5 High, 7 Medium): from 111 to 99 in total. All 8 Critical findings are in Perl and are waiting on Debian.

Critical findings that wait on a vendor fix and have no exposed path to exploit them are a normal, defensible state. I re-check weekly with `sudo apt update && apt list --upgradable`.

## 9. File integrity alerts (rule 550)  **[Dashboard]**

While working on this part, the MITRE ATT&CK view showed three **rule 550** alerts on the Pi:

![Three "Integrity checksum changed" alerts tagged T1565.001](../images/10-hardening/10-fim-alert-550.png)

Wazuh's **File Integrity Monitoring** checks the Pi's system folders on a schedule, every 12 hours. Rule 550 means a watched file's contents changed since the last check. Wazuh tags it with the ATT&CK technique an attacker **might** be using (**T1565.001, Stored Data Manipulation**). The tag doesn't mean an attack happened.

These fired at 06:44, exactly 12 hours after the Pi enrolled with the new server in Part 9: the first scheduled check against that baseline. To investigate one, expand it and read `syscheck.path` (which file), `syscheck.mtime_after` (when it changed) and the before/after fingerprints. Then decide whether the change is expected.

After this part, the next check should raise rule 550 alerts for the files I changed on purpose, such as `/etc/pam.d/su` and `/etc/sudoers`. That's the SIEM catching my own hardening.

## Accepted risks (changes since Part 6)

| Check | Change |
| --- | --- |
| 42065 chrony, 42117 sudo timeout, 42118 su | **Removed from the list: now fixed** |
| 42063 systemd-timesyncd running | **Added:** the opposite of 42065; chrony is the single time service |
| 42163 journald → rsyslog | **Added:** the opposite of 42158; journald is the logging system |
| 42152 root account | Unchanged: can't pass as written; root **is** locked |
| `libbluetooth3` vulnerability | **Added:** needed by NetworkManager; not reachable without the Bluetooth service |
| Perl, Kerberos, expat, YAML vulnerabilities | **Added:** no fix available from Debian yet; no exposed path; re-check weekly |

## What I learned

- **Verify controls instead of trusting memory.** The Proxmox server had two-factor login, but SSH quietly accepted root's password the whole time. Testing it took one command.
- **The last setting wins.** My journald setting looked right in my file, but a built-in file read afterwards switched it back. `systemd-analyze cat-config` shows what's actually in effect.
- **Preview before removing.** One dry run showed that removing a Bluetooth library would have taken the Pi's network manager with it, while I was away from home.
- **A score counts checks, not risk.** Some checks contradict each other, and the most valuable fixes moved the score least.
- **Patched isn't the same as zero vulnerabilities.** When the vendor hasn't shipped a fix yet, the job is knowing which findings matter and why.

## What's next

- **auditd on the Pi:** about 25 CIS checks, plus a record of who did what. It's big enough for its own part.
- **Limit Proxmox's home network access to my Mac** (the `management` IP set), at home.
- **Back up the Pi's SD card** (open since Part 8).
- **Add Wazuh agents** to my Mac and to the Proxmox server itself, so the SIEM can see logins and file changes on the machine it runs on.

## Open items

- [ ] Proxmox `management` IP set, plus a test from a blocked device (at home)
- [ ] Home network port scans of all three machines (at home)
- [ ] Review the rule 550 alerts from this part's changes
- [ ] Delete the Part 9 snapshots once I'm confident in the new server

[← Back to overview](../README.md)
