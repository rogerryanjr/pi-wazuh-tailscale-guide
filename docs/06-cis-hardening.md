# Part 6: CIS hardening

[← Part 5](05-vulnerability-remediation.md) · [Overview](../README.md) · [Next: Lock the SIEM to the Pi →](07-network-isolation.md)

**Goal:** raise the Pi's score on the CIS Debian Linux 13 Benchmark by fixing insecure **settings**, and document every check I chose not to fix.

Part 5 dealt with **vulnerabilities**: known bugs in specific software versions, fixed by patching or removing software. This part deals with **configuration**: settings like "is there a firewall" or "are password logins allowed", fixed by changing the configuration. Wazuh checks these under **Configuration Assessment**.

**Result:** 23 of 23 targeted checks now pass, and the score went from **43% to 55%**.

## 1. Baseline

**[Mac]** Wazuh → **☰ → Configuration Assessment** → agent `pihole` → CIS Debian Linux 13 Benchmark. Click **Export formatted** to save every check as a CSV before changing anything.

![CIS score before](../images/06-cis-before.png)

80 passed, 102 failed, 25 not applicable: **43%**.

## 2. Triage the 102 failures

Not every failed check is worth fixing on a single-purpose, headless DNS server. I sorted them first:

| Group | Checks | Plan |
| --- | --- | --- |
| **Fix now** | 23 | Firewall, SSH, banners, unused services, cron permissions, sudo logging |
| **Investigate** | 1 | 42205, an `/etc/passwd` warning that looked suspicious |
| **Accept or defer** | 78 | Documented with a reason (table at the end) |

Keep one SSH session open the whole time you work through the fixes below, and test from a **new** Mac Terminal window before closing it.

## 3. Fix A: firewall (42074, 42076)  **[Pi]**

```bash
sudo apt install -y ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from HOME_SUBNET to any port 22 proto tcp
sudo ufw allow in on tailscale0 to any port 22 proto tcp
sudo ufw allow from HOME_SUBNET to any port 53
sudo ufw allow from HOME_SUBNET to any port 80,443 proto tcp
sudo ufw enable
sudo systemctl enable ufw
sudo systemctl start ufw
```

| Port | What | From |
| --- | --- | --- |
| 22 | SSH | Home network, or Tailscale |
| 53 | DNS, so devices can use Pi-hole | Home network |
| 80, 443 | Pi-hole's web admin | Home network |

![Pi firewall](../images/06-pi-firewall.png)

**If it fails:** `systemctl is-active ufw` said `inactive` even though `ufw status` said `active`. `ufw enable` loads the rules but doesn't mark the systemd service as started, and the CIS check looks at both. `sudo systemctl start ufw` fixed it without dropping my session.

Test from the Mac: SSH still connects, `dig @PI_LAN_IP example.com +short` returns an address, and websites still load on my phone.

## 4. Fix B: SSH (9 checks)

**[Mac]** Switch to key-based login first:

```bash
ssh-keygen -t ed25519
ssh-copy-id pi4@PI_LAN_IP
ssh pi4@PI_LAN_IP
```

The last command must log in **without** asking for the Pi's password before you go further.

**[Pi]** Then apply the settings in a drop-in file (also in [`configs/`](../configs/10-hardening.conf)):

```bash
printf '%s\n' \
"PasswordAuthentication no" \
"KbdInteractiveAuthentication no" \
"PermitRootLogin no" \
"AllowUsers pi4" \
"MaxAuthTries 4" \
"LoginGraceTime 60" \
"ClientAliveInterval 15" \
"ClientAliveCountMax 3" \
"MaxStartups 10:30:60" \
"DisableForwarding yes" \
"Banner /etc/issue.net" \
"MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com,hmac-sha2-512,hmac-sha2-256" \
| sudo tee /etc/ssh/sshd_config.d/10-hardening.conf
echo "Authorized users only. All activity may be monitored and reported." | sudo tee /etc/issue.net
sudo sshd -t && sudo systemctl reload ssh
sudo sshd -T | grep -Ei "^(passwordauthentication|permitrootlogin|allowusers|maxauthtries|logingracetime|clientalive|maxstartups|disableforwarding|banner|macs)"
```

![Effective SSH settings](../images/06-sshd-settings.png)

**[Mac]** Prove it from the outside. Password logins are refused:

```bash
ssh -o PubkeyAuthentication=no pi4@PI_LAN_IP
```

![Password login refused](../images/06-ssh-password-refused.png)

Any username other than `pi4` is refused too, before a key is even checked:

![Wrong username refused](../images/06-ssh-wrong-user.png)

If key login ever fails after this, undo it from the session you kept open: `sudo rm /etc/ssh/sshd_config.d/10-hardening.conf && sudo systemctl reload ssh`.

## 5. Fix C: login banners (42030, 42031, 42032)  **[Pi]**

Banners that name the OS give attackers free information. A plain warning also states that access is monitored, which Wazuh makes true.

```bash
echo "Authorized users only. All activity may be monitored and reported." | sudo tee /etc/issue
sudo mv /etc/motd /etc/motd.bak
```

(`/etc/motd` didn't exist on my Pi, which already satisfies 42030.) `/etc/issue` is shown at a local login, and `/etc/issue.net` at SSH logins.

![Clean login banner](../images/06-login-banner.png)

## 6. Fix D: unused services (42038, 42073)  **[Pi]**

Avahi (`Pi4.local` name lookup) and Bluetooth aren't used here, and every listening service is something to keep patched.

```bash
sudo systemctl disable --now avahi-daemon.socket avahi-daemon.service bluetooth.service
sudo systemctl mask avahi-daemon.socket avahi-daemon.service bluetooth.service
systemctl is-active avahi-daemon bluetooth
systemctl is-enabled avahi-daemon bluetooth
```

![Services disabled and masked](../images/06-services-disabled.png)

The bold warning about `avahi-daemon.socket` is just systemd reporting mid-command; the socket was stopped right after. From now on, connect by IP, not `Pi4.local`.

## 7. Fix E: cron permissions (42067–42072)  **[Pi]**

Cron runs scheduled jobs as root, so only root should be able to read or change them.

```bash
sudo chown root:root /etc/crontab /etc/cron.hourly /etc/cron.daily /etc/cron.weekly /etc/cron.monthly /etc/cron.d
sudo chmod 600 /etc/crontab
sudo chmod 700 /etc/cron.hourly /etc/cron.daily /etc/cron.weekly /etc/cron.monthly /etc/cron.d
```

Before:

![Cron permissions before](../images/06-cron-before.png)

After:

![Cron permissions after](../images/06-cron-after.png)

## 8. Fix F: sudo log file (42114)  **[Pi]**

A broken sudo config can lock you out of `sudo` on a headless device, so the file is validated before it's installed:

```bash
echo 'Defaults logfile="/var/log/sudo.log"' | sudo tee /tmp/60-cis-sudo
sudo visudo -cf /tmp/60-cis-sudo && sudo install -m 0440 -o root -g root /tmp/60-cis-sudo /etc/sudoers.d/60-cis-sudo
sudo rm /tmp/60-cis-sudo
sudo -k && sudo true && echo "sudo OK"
sudo tail -n 3 /var/log/sudo.log
```

![sudo log working](../images/06-sudo-log.png)

## 9. Investigate: 42205 was a false positive  **[Pi]**

The check claimed some accounts in `/etc/passwd` weren't using shadowed passwords. The suggested fix is `pwconv`, but I verified first:

```bash
grep -vE '^[A-Za-z0-9_@-]+:x:' /etc/passwd
awk -F: '$2 != "x" {print "NOT SHADOWED:", $1}' /etc/passwd || true; echo "awk check done"
grep -c '^$' /etc/passwd
```

![42205 verification](../images/06-cis-42205.png)

Every account is shadowed and the file has no blank lines. The check's pattern appears incompatible with Wazuh's default regex engine. **No change made.** Don't run commands just to satisfy a scanner; confirm the finding first.

## 10. Rescan and compare

**[Pi]** `sudo systemctl restart wazuh-agent` triggers a new scan. About 5 minutes later:

![CIS score after](../images/06-cis-after.png)

| | Before | After |
| --- | --- | --- |
| Passed | 80 | **102** |
| Failed | 102 | **82** |
| Not applicable | 25 | 23 |
| **Score** | **43%** | **55%** |

Comparing the two CSV exports check by check (both in [`evidence/`](../evidence/)):

- **All 23 targeted checks** moved from failed to passed.
- **42077** (ufw loopback) went from not applicable to passed on its own.
- **42078** (ufw default deny) went from not applicable to **failed**: CIS also wants outgoing traffic denied by default. See accepted risks below.
- **42080** and **42088** went from passed to **failed**. They belong to the nftables and iptables firewall options and require ufw to be **off**. CIS expects you to pick one of the three; I picked ufw.

## Accepted risks and deferred work

| Checks | Count | Reason |
| --- | --- | --- |
| Separate partitions and mount options (42000–42025) | 21 | Would require re-imaging the SD card; out of scope for a single-purpose device |
| auditd logging (42165–42191) | 21 | **Next phase:** install auditd and forward to Wazuh |
| Password and PAM policy | 13 | Key-only SSH and a single admin account; editing PAM risks lockout on a headless device |
| nftables / iptables (incl. 42080, 42088) | 12 | Not applicable by design: ufw chosen |
| rsyslog / journal-remote | 4 | Compensating control: the Wazuh agent already ships logs off the device |
| AIDE (42193, 42194) | 2 | Compensating control: Wazuh file integrity monitoring |
| 42078 outbound default deny | 1 | Pi-hole needs broad outbound access (upstream DNS, blocklist and apt updates, time sync, Tailscale, Wazuh). Inbound is default-deny |
| 42147, 42152 | 2 | Each requires two mutually exclusive values at once, so it can't pass as written |
| 42029 GRUB permissions | 1 | The Pi doesn't use GRUB |
| 42065 chrony | 1 | The Pi uses systemd-timesyncd |
| 42117 sudo timeout | 1 | Already 15 minutes by default |
| 42026 AppArmor | 1 | Needs kernel support on the Pi; revisit later |
| 42118 su restriction | 1 | Low-risk fix, deferred |
| 42205 shadowed passwords | 1 | False positive (verified above) |

These add up to the 82 checks still failing in the after export.

[Next: Lock the SIEM to the Pi →](07-network-isolation.md)
