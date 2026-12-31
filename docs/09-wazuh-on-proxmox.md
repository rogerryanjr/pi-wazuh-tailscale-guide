# Part 9 (Update): An always-on Wazuh server on Proxmox

[← Part 8](08-troubleshooting-pi-outage.md) · [Overview](../README.md)

**Why:** in Part 8 my Pi was down for weeks before I noticed, partly because my SIEM only ran when my laptop did. This part moves Wazuh onto my Lenovo M70q running Proxmox (48 GB RAM), so it watches the Pi around the clock.

**A rebuild, not a copy:** my original Wazuh VM runs on an Apple Silicon Mac, so it's an ARM64 machine. The M70q has an Intel CPU (x86-64), and an ARM64 disk image won't boot there. Instead of moving the VM, I'm building a fresh Ubuntu server on Proxmox and bringing over everything that matters: my custom decoders and rules, the firewall and SSH hardening, and the Pi's agent connection.

```mermaid
flowchart LR
  subgraph BEFORE["Before"]
    P1["Raspberry Pi<br/>Pi-hole + agent"] -- "Tailscale 1514/1515" --> V1["Wazuh VM in UTM<br/>on the MacBook (ARM64)"]
  end
  subgraph AFTER["After"]
    P2["Raspberry Pi<br/>Pi-hole + agent"] -- "Tailscale 1514/1515" --> V2["Wazuh VM on Proxmox<br/>Lenovo M70q (x86-64), always on"]
  end
```

**Labels in this part:** **[Mac]** · **[Proxmox]** (the Proxmox web interface, or its shell at `root@pve`) · **[VM]** (the new Ubuntu server, `siem-at-home@wazuh`) · **[Tailscale]** (the admin console)

**New placeholders** (see the full table in the [overview](../README.md#following-along)):

| Placeholder | What it is |
| --- | --- |
| `WAZUH_PVE_IP` | The new VM's fixed address on the home network |
| `WAZUH_PVE_TS_IP` | The new VM's Tailscale address |
| `PVE_TS_IP` | The Proxmox server's Tailscale address |
| `PVE_LAN_IP` | The Proxmox server's address on the home network |
| `VM_CURRENT_IP` | The address the router first gave the new VM, before it got a fixed one |

## Progress

| Step | Status |
| --- | --- |
| 1. The VM in Proxmox | ✅ |
| 2. Use the whole disk | ✅ |
| 3. A fixed address | ✅ |
| 4. Updates, guest agent, snapshot | ✅ |
| 5. Tailscale | ✅ |
| 6. SSH keys and hardening | ✅ |
| 7. Firewall | ✅ |
| 8. Install Wazuh | ✅ |
| 9. Bring over the Pi-hole decoders and rules | ✅ |
| 10. Move the Pi's agent | ✅ |
| 11. 45-day retention | ✅ |
| 12. Verify | ✅ |

## 1. The VM in Proxmox  **[Proxmox]**

The Proxmox server is my Lenovo M70q: 12 CPU threads, about 47 GB of usable RAM and 209 GB of storage, with plenty left over for more VMs.

![The Proxmox server's resources](../images/09-wazuh-proxmox/09-proxmox-datacenter-summary.png)

I'd already created an Ubuntu Server 24.04 VM on Proxmox. Before building on it, I checked its hardware against what Wazuh needs (an all-in-one install needs at least 4 CPU cores, 8 GB RAM and 50 GB of disk):

![VM hardware in Proxmox](../images/09-wazuh-proxmox/09-vm-hardware.png)

| Setting | Mine | Notes |
| --- | --- | --- |
| CPU | 4 cores, type `host` | `host` passes the real CPU's features through to the VM |
| Memory | 12 GB, **ballooning off** | The Wazuh indexer runs on Java and misbehaves if Proxmox takes memory back |
| Disk | 80 GB on `local-lvm`, discard and IO thread on | Same size as the old VM |
| SCSI controller | VirtIO SCSI single | The fastest virtual disk option |
| Network | VirtIO on `vmbr0` | Puts the VM directly on the home network |
| Machine / BIOS | i440fx / SeaBIOS | Defaults. I left them, because changing the machine type after install can rename the network card |
| Options | **QEMU Guest Agent** on, **Start at boot** on | Start at boot is the "always on" part |

Then I confirmed what was installed:  **[VM]**

```bash
lsb_release -d
uname -m
systemctl get-default
```

![OS check](../images/09-wazuh-proxmox/09-vm-os-check.png)

Ubuntu 24.04.5 LTS on `x86_64`. `graphical.target` looked like a desktop install at first, but Ubuntu Server reports that by default; the real test is whether a desktop is installed:

```bash
dpkg -l ubuntu-desktop gdm3 2>/dev/null | grep ^ii
```

No output, so no desktop: a clean server to build on.

**Reaching the VM while away from home.** I did most of this remotely. The VM wasn't on Tailscale yet, but the Proxmox server was, so I hopped through it:  **[Mac]**

```bash
ssh root@PVE_TS_IP
```

**[Proxmox]**

```bash
ssh siem-at-home@VM_CURRENT_IP
```

`VM_CURRENT_IP` is whatever address the router had given the VM; `ip -br addr` in the VM's Console shows it.

**If it fails:** the one-command version, `ssh -J root@PVE_TS_IP siem-at-home@...`, connected to Proxmox and then dropped. A jump host needs SSH forwarding, which my Proxmox server doesn't allow. Two separate logins work without it.

**Check fingerprints the first time.** Both logins showed SSH's "authenticity of host can't be established" prompt. Before typing `yes`, I compared the fingerprint with the one each server reports about itself (run in the Proxmox **Shell**, then in the VM's **Console**):

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Both matched, so I knew I was talking to my own servers.

## 2. Use the whole disk  **[VM]**

Ubuntu's installer uses **LVM** (the disk is pooled into a *volume group*, and `/` is a *logical volume* carved from it), and by default it only gives `/` about half of the pool. On an 80 GB disk, `/` was 39 GB with 39 GB unused. Wazuh's indexer stores every alert, so I gave it all of it:

```bash
df -h /
sudo vgs
sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
df -h /
sudo vgs
```

`-l +100%FREE` uses all the free space, and `-r` grows the filesystem in the same step, safely, while it's running.

![Disk extended from 39G to 77G](../images/09-wazuh-proxmox/09-disk-extended.png)

`/` went from 39G to 77G, with no space left unassigned.

## 3. A fixed address  **[VM]**

The VM got its address from the router (DHCP):

![Netplan before: DHCP](../images/09-wazuh-proxmox/09-netplan-dhcp-before.png)

A server needs an address that never changes, so firewall rules, bookmarks and SSH always point at the right place. That's the same lesson as the Pi in Part 8.

**Check the address is free, and back up the current settings:**

```bash
ping -c 2 WAZUH_PVE_IP
sudo cp /etc/netplan/50-cloud-init.yaml ~/50-cloud-init.yaml.bak
echo 'network: {config: disabled}' | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
```

![Address free, backup made, cloud-init told to leave the network alone](../images/09-wazuh-proxmox/09-ip-free-and-backup.png)

The ping should **fail** (nothing is using the address). The network file was written by **cloud-init**, a first-boot setup tool that can rewrite it on later boots; the last line tells it to leave the network alone.

**Write the new settings:**

```bash
sudo tee /etc/netplan/50-cloud-init.yaml > /dev/null <<'NETPLAN'
network:
  version: 2
  ethernets:
    ens18:
      dhcp4: false
      addresses: [WAZUH_PVE_IP/24]
      routes:
        - to: default
          via: ROUTER_IP
      nameservers:
        addresses: [PI_LAN_IP, 1.1.1.1]
NETPLAN
sudo chmod 600 /etc/netplan/50-cloud-init.yaml
sudo cat /etc/netplan/50-cloud-init.yaml
sudo netplan generate
```

![New netplan settings](../images/09-wazuh-proxmox/09-netplan-static-ip.png)

Two DNS servers on purpose: Pi-hole first, and `1.1.1.1` as a fallback, so **the SIEM keeps working if the Pi, the thing it watches, goes down**. `netplan generate` checks the file for mistakes without applying it.

**Apply it safely.** Changing a machine's address cuts off any SSH session using the old one. So I applied it from the VM's **Console** in Proxmox, which doesn't depend on the network, using `netplan try`. It applies the change and reverts it automatically after 120 seconds unless you confirm:

```bash
sudo netplan try
```

While it counted down, I checked from the Proxmox server that the new address answered:  **[Proxmox]**

```bash
ping -c 2 WAZUH_PVE_IP
```

![Proxmox reaching the new address](../images/09-wazuh-proxmox/09-pve-ping-new-ip.png)

Then I pressed **Enter** in the Console to keep it, and reconnected to the new address.

**Check:**  **[VM]**

```bash
ip -br addr show ens18
ip route | grep default
resolvectl dns ens18
ping -c 2 1.1.1.1
ping -c 2 ubuntu.com
```

![Address, route, DNS and internet all working](../images/09-wazuh-proxmox/09-static-ip-checks.png)

The second ping proves DNS works, not just the internet connection.

**If it fails:** open the VM's **Console** in Proxmox. It works whatever the network settings are, so you can fix the file there and run `sudo netplan try` again.

## 4. Updates, guest agent and a snapshot  **[VM]**

```bash
tmux new -s build
sudo apt update && sudo apt full-upgrade -y
sudo apt install -y qemu-guest-agent curl
sudo systemctl start qemu-guest-agent
sudo timedatectl set-timezone America/Los_Angeles
sudo reboot
```

- **tmux** keeps a long command running if the SSH connection drops; reconnect and run `tmux attach -t build`.
- **`full-upgrade`** also installs new kernels. This one moved the kernel from `6.8.0-151` to `6.8.0-163`.
- **The QEMU guest agent** lets Proxmox talk to the VM: it can show its address, shut it down cleanly and take consistent snapshots.
- **The timezone** makes Wazuh's timestamps match my local time.

After the reboot, Proxmox showed the VM's address through the guest agent:

![Proxmox showing the VM's address through the guest agent](../images/09-wazuh-proxmox/09-guest-agent-ip.png)

I skipped the "New release 26.04.1 LTS available" upgrade. Wazuh 4.14 supports 24.04, which gets security updates until 2029, and upgrading the whole OS under a brand-new SIEM isn't worth the risk.

**Snapshot.**  **[Proxmox]** VM → **Snapshots → Take Snapshot**, named `baseline`, RAM unchecked. It's a restore point in case a later step goes wrong.

![Snapshot task output](../images/09-wazuh-proxmox/09-snapshot-baseline-task.png)

`freeze guest filesystem` and `thaw guest filesystem` are the guest agent pausing disk writes for a moment, so the snapshot is clean even though the VM was running.

**About the warnings.** `local-lvm` is **thin-provisioned**: disks and snapshots only use real space as data is written. The 80 GB disk plus its 80 GB snapshot add up to more than the storage pool could hold if both filled completely, so Proxmox warns about overprovisioning. Actual use was a few GB, so it's safe, but if a thin pool ever truly fills, the VMs on it can freeze. That's why I treat snapshots as temporary: take one before a risky step, and delete it once the step checks out. To keep an eye on it:  **[Proxmox shell]**

```bash
lvs -o lv_name,lv_size,data_percent,metadata_percent pve
```

## 5. Tailscale  **[VM]**

Tailscale lets me reach the VM from anywhere, and lets the Pi send it events, without opening anything to the internet.

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --accept-dns=false
tailscale ip -4
```

`--accept-dns=false` keeps the VM on its own DNS settings from step 3, instead of Tailscale's (which point at Pi-hole since Part 8). The SIEM shouldn't depend on the device it monitors.

**[Tailscale]** **Machines → ⋯ → Disable key expiry** for the new machine. It's a server that stays home, and I don't want it dropping off the network in 180 days.

![The new machine in Tailscale, key expiry disabled](../images/09-wazuh-proxmox/09-tailscale-machine-wazuh.png)

**Access rules.** My Tailscale policy blocks everything that isn't explicitly allowed, so the new machine was unreachable until I added rules.

**If it fails:** the rule editor wouldn't accept the machine's name (`wazuh`) as a destination. Tailscale rules take **host aliases** defined in the policy's `hosts` section, tags, or plain IP addresses. So I added an alias in the JSON editor:

```
"hosts": {
  "pi4":       "PI_TS_IP",
  "wazuh-vm":  "WAZUH_TS_IP",
  "pve":       "PVE_TS_IP",
  "wazuh-pve": "WAZUH_PVE_TS_IP"
},
```

![The new host alias](../images/09-wazuh-proxmox/09-tailscale-hosts-wazuh-pve.png)

Watch the old alias in the dropdown: `wazuh-vm` is the **old** server. Then the two rules:

| Source | Destination | Ports | Why |
| --- | --- | --- | --- |
| `autogroup:member` | `host:wazuh-pve` | 22, 443 | SSH and the dashboard from my devices |
| `pi4` | `host:wazuh-pve` | 1514, 1515 | The Pi's agent: events and enrollment |

![Access rules for the new server](../images/09-wazuh-proxmox/09-tailscale-rules-wazuh-pve.png)

The old `pi4 → wazuh-vm` rule stays until the Pi's agent moves over.

`pi4` and `host:pi4` mean the same thing: older rules written as bare names still work, and the `host:` prefix just makes it explicit that it's a host alias rather than a user, group or tag.

## 6. SSH keys and hardening

Passwords can be guessed; keys can't. The plan: copy my Mac's key to the VM, prove key login works, then turn passwords off. These are the same settings as the Pi in Part 6.

**Copy the key.**  **[Mac]**

```bash
ls ~/.ssh/*.pub
ssh-copy-id -i ~/.ssh/id_ed25519.pub siem-at-home@WAZUH_PVE_TS_IP
ssh -o PreferredAuthentications=publickey siem-at-home@WAZUH_PVE_TS_IP
```

**If it fails:** my first try was plain `ssh-copy-id` without `-i`. It said a key was added, but the next login still asked for the VM **password**. With no `-i`, `ssh-copy-id` copies your **newest** key, and I have two. SSH only offers its default key (`id_ed25519`) when connecting, so the copied key was never used. Turning passwords off at that point would have locked me out.

Two habits came out of it:

- **Use `-i`** to copy the key SSH actually uses.
- **Test with `PreferredAuthentications=publickey`.** It only tries keys and never falls back to a password, so it proves key login works before you depend on it.

**Pin the key for this server.**  **[Mac]** With more than one key, each one SSH offers counts as a login attempt, which matters with `MaxAuthTries 4` below. An entry in `~/.ssh/config` makes the Mac offer only the right key:

```bash
cat >> ~/.ssh/config <<'CFG'

Host wazuh
    HostName WAZUH_PVE_TS_IP
    User siem-at-home
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
CFG
ssh wazuh
```

`IdentitiesOnly yes` is what stops the other keys being offered. And `ssh wazuh` is a lot shorter.

**Harden SSH.**  **[VM]** Keep this session open until the test below passes.

```bash
sudo tee /etc/ssh/sshd_config.d/10-hardening.conf > /dev/null <<'CONF'
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
AllowUsers siem-at-home
MaxAuthTries 4
LoginGraceTime 60
ClientAliveInterval 15
ClientAliveCountMax 3
MaxStartups 10:30:60
DisableForwarding yes
Banner /etc/issue.net
MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com,hmac-sha2-512,hmac-sha2-256
CONF
echo "Authorized users only. All activity may be monitored and reported." | sudo tee /etc/issue.net
sudo sshd -t && sudo systemctl restart ssh
sudo sshd -T | grep -iE "passwordauthentication|permitrootlogin|allowusers|maxauthtries"
```

| Setting | What it does |
| --- | --- |
| `PasswordAuthentication no`, `KbdInteractiveAuthentication no` | Keys only |
| `PermitRootLogin no`, `AllowUsers siem-at-home` | Only my account can log in |
| `MaxAuthTries 4` | The CIS benchmark's limit. I considered SSH's default of 6, but pinning the key (above) made 4 workable |
| `LoginGraceTime 60`, `MaxStartups 10:30:60` | Limits slow or flooding login attempts |
| `ClientAliveInterval 15`, `ClientAliveCountMax 3` | Drops dead sessions after about 45 seconds |
| `DisableForwarding yes` | No tunnels through this server (`scp` still works) |
| `Banner`, `MACs` | Legal warning before login; only strong integrity checks |

`sshd -t` checks the settings and prints nothing if they're valid; the `&&` means SSH only restarts if they are.

**Test before closing anything.** From a **new** Mac Terminal tab, the login shows the banner, asks for my **key passphrase** (not the VM password) and logs in:

![Banner, then key login](../images/09-wazuh-proxmox/09-ssh-key-login-banner.png)

Then a login that refuses to use keys:

```bash
ssh -o PubkeyAuthentication=no siem-at-home@WAZUH_PVE_TS_IP
```

![Password login refused](../images/09-wazuh-proxmox/09-ssh-password-denied.png)

`Permission denied (publickey)`: password login is off. (I ran this one from the VM to its own Tailscale address. It tests the same server setting.)

The Proxmox hop from step 1 stops working now, since it used a password. That's fine: Tailscale is the way in, and the Proxmox **Console** is there for emergencies.

## 7. Firewall  **[VM]**

**ufw** blocks everything coming in except what's allowed. I only open what's needed, and only to my home network. The Wazuh agent ports go in now, before Wazuh is installed, so they're ready.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from HOME_SUBNET to any port 22 proto tcp
sudo ufw allow from HOME_SUBNET to any port 443 proto tcp
sudo ufw allow in on tailscale0 from PI_TS_IP to any port 1514,1515 proto tcp
sudo ufw enable
sudo ufw status verbose
```

| Rule | Why |
| --- | --- |
| Deny incoming, allow outgoing | Nothing gets in unless it's listed |
| 22 from `HOME_SUBNET` | SSH from home, and the Proxmox console hop |
| 443 from `HOME_SUBNET` | The dashboard from home |
| 1514/1515 on `tailscale0` from the Pi | Documents that only the Pi should send agent traffic |

Wazuh's internal services (the indexer on 9200 and the API on 55000) stay closed to the outside; the dashboard reaches them from inside the VM.

As Part 7 found, Tailscale traffic skips ufw, so the SSH session I'm working in stays connected when ufw turns on, and Tailscale's access rules do the real filtering there. The `tailscale0` rule is defense in depth: it takes effect if that ever changes.

![ufw status](../images/09-wazuh-proxmox/09-ufw-status.png)

**Check:** from a second Mac tab, `ssh wazuh` still works.

**If it fails:** if SSH from home stops working, check `sudo ufw status numbered` for the port 22 rule. If you're locked out entirely, use the VM's **Console** in Proxmox: `sudo ufw disable`, fix the rule, then enable it again.

## 8. Install Wazuh  **[VM]**

The **all-in-one** install puts Wazuh's three parts on one machine:

| Part | Job |
| --- | --- |
| **Wazuh indexer** (OpenSearch) | Stores and searches alerts |
| **Wazuh server** (manager) | Receives agent events and runs decoders and rules |
| **Wazuh dashboard** | The web interface |

```bash
tmux new -s wazuh
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```

Mine took about 15 minutes. At the end it prints the `admin` password; save it straight into a password manager. To see it again later:

![Installer finished (password covered)](../images/09-wazuh-proxmox/09-wazuh-install-finished.png)

**Keep that password out of screenshots.** Cover or crop it before sharing, and delete any uncovered originals.

```bash
sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt | grep -A1 "'admin'"
```

**Check everything is running:**

```bash
sudo /var/ossec/bin/wazuh-control info
systemctl is-active wazuh-indexer wazuh-manager wazuh-dashboard filebeat
sudo ss -tlnp | grep -E ':(443|1514|1515|9200|55000) '
```

![Version, services and listening ports](../images/09-wazuh-proxmox/09-wazuh-version-services-ports.png)

- **Version 4.14.12.** It must be 4.14.10 or newer: an agent must never be newer than its server, and the Pi's agent is 4.14.10.
- **All four services `active`.**
- **Listening ports:**

| Port | Service | Listening on | Who can reach it |
| --- | --- | --- | --- |
| 443 | Dashboard | All interfaces | Home network (ufw) and my devices over Tailscale |
| 1514 | Agent events (`wazuh-remoted`) | All interfaces | Only the Pi, over Tailscale |
| 1515 | Agent enrollment (`wazuh-authd`) | All interfaces | Only the Pi, over Tailscale |
| 9200 | Indexer | **Localhost only** | Nothing outside the VM |
| 55000 | Wazuh API | All interfaces | Nobody: ufw doesn't allow it from home, and no Tailscale rule allows it |

The API on 55000 is a good example of layered controls: it listens on every interface, but the firewall blocks it on the home network, and Tailscale's rules don't open it either. Since Tailscale traffic skips ufw (Part 7), it's the Tailscale rules that protect it there.

**Freeze the version,** so a routine `apt upgrade` can't update Wazuh by surprise. I'll upgrade deliberately, server first and then agents:

```bash
sudo sed -i "s/^deb /#deb /" /etc/apt/sources.list.d/wazuh.list
sudo apt update
```

**Check it's frozen:**

```bash
cat /etc/apt/sources.list.d/wazuh.list
apt-cache policy wazuh-manager
```

![Wazuh's package source switched off](../images/09-wazuh-proxmox/09-wazuh-version-frozen.png)

The source line now starts with `#`, so it's switched off. `apt-cache policy` lists only the installed copy (`/var/lib/dpkg/status`) with no download source, so `apt` has nothing to upgrade Wazuh to.

**[Mac]** Open `https://WAZUH_PVE_TS_IP`, accept the self-signed certificate warning, and log in as `admin`.

![The new dashboard, before any agents](../images/09-wazuh-proxmox/09-wazuh-dashboard-first-login.png)

"No agents registered", yet there are already alerts. That's the server watching **itself**: the Wazuh manager runs as agent `000` on its own machine, and the medium and low alerts are its own activity, such as the packages just installed and my `sudo` commands. The Pi will be the first real agent.

**[Proxmox]** Take a snapshot named `wazuh-installed`:

![Both snapshots in Proxmox](../images/09-wazuh-proxmox/09-proxmox-snapshots.png)

Each snapshot builds on the one before it, and **NOW** is the running VM. I'm keeping both until the build checks out, then deleting them (see step 4 on why snapshots should be temporary).

**If it fails:** read `sudo tail -50 /var/log/wazuh-install.log`. Most failures on a VM are memory, so confirm 12 GB with ballooning off. To re-run over a failed attempt, add `-o`: `sudo bash ./wazuh-install.sh -a -o`. If the dashboard won't load over Tailscale, check the `autogroup:member → host:wazuh-pve` rule includes port 443.

## 9. Bring over the Pi-hole decoders and rules


Out of the box, Wazuh can't read Pi-hole's logs. In Part 4 I wrote **decoders** (which pull the domain, client and blocklist out of each log line) and **rules** (which turn them into alerts like 100102). The new server needs the same files.

I'm copying them from the **old server**, not from the repo's `configs/`. The live files include any tuning since Part 4: my dashboard only shows blocked-domain events, so the query rule there is probably set differently from the repo.

**Copy them off the old VM.**  **[Mac]**

```bash
ssh comp1@WAZUH_VM_IP
```

**[Old VM]**

```bash
sudo cp /var/ossec/etc/rules/local_rules.xml /var/ossec/etc/decoders/local_decoder.xml ~/
sudo chown comp1 ~/local_rules.xml ~/local_decoder.xml
exit
```

**Move them to the new VM, and compare with the repo.**  **[Mac]**

```bash
scp comp1@WAZUH_VM_IP:~/local_rules.xml comp1@WAZUH_VM_IP:~/local_decoder.xml ~/Downloads/
scp ~/Downloads/local_rules.xml ~/Downloads/local_decoder.xml wazuh:/tmp/
diff ~/Downloads/local_rules.xml configs/local_rules.xml
diff ~/Downloads/local_decoder.xml configs/local_decoder.xml
```

Run the `diff` lines from inside the repo folder. Any differences mean the repo's `configs/` needs updating.

![Live rules compared with the repo](../images/09-wazuh-proxmox/09-rules-diff-live-vs-repo.png)

What the comparison showed:

- **Both live files start with Wazuh's stock header and an example** (rule 100001, decoder `local_decoder_example`). They come with every install and are harmless.
- **The Pi-hole decoders matched** the repo exactly.
- **Rule 100101 was level 0 on the live server, but level 3 in the repo.** I'd turned off per-query alerts after Part 4 because every DNS lookup was becoming an alert; only blocked domains (100102) are worth one. I updated `configs/local_rules.xml` to match.

That's the case for copying the live files: the repo was out of date, and copying it would have quietly brought back thousands of query alerts a day.

**Install and check them.**  **[VM]**

```bash
sudo install -o wazuh -g wazuh -m 660 /tmp/local_rules.xml /var/ossec/etc/rules/local_rules.xml
sudo install -o wazuh -g wazuh -m 660 /tmp/local_decoder.xml /var/ossec/etc/decoders/local_decoder.xml
sudo /var/ossec/bin/wazuh-analysisd -t && echo "rules OK"
```

`install` copies each file and sets the owner and permissions Wazuh expects. `wazuh-analysisd -t` checks every rule and decoder for mistakes before the manager loads them.

**Test with a real log line:**

```bash
sudo /var/ossec/bin/wazuh-logtest
```

Paste:

```
Dec 28 17:20:05 dnsmasq[1275]: gravity blocked static.doubleclick.net is 0.0.0.0
```

Phase 2 should show the `pihole-blocked` decoder, and Phase 3 **rule 100102**:

![wazuh-logtest decoding a Pi-hole block](../images/09-wazuh-proxmox/09-logtest-pihole-blocked.png)

- **Phase 1:** Pi-hole's lines have no hostname, so Wazuh reads `dnsmasq[1275]:` as one. That's the same quirk Part 4 found, and harmless.
- **Phase 2:** the decoder pulled out the blocked domain, the blocklist (`gravity`) and the answer (`0.0.0.0`).
- **Phase 3:** rule 100102 fired at level 5, so "Alert to be generated."

Press **Ctrl+C**, then:

```bash
sudo systemctl restart wazuh-manager
systemctl is-active wazuh-manager
```

**If it fails:** an XML mistake makes `wazuh-analysisd -t` print an error with a line number. Fix it before restarting, or the manager won't start. If it already won't start, `sudo tail -30 /var/ossec/logs/ossec.log` shows why.

## 10. Move the Pi's agent

The agent on the Pi has two things tied to the old server:

1. **The server's address**, in `/var/ossec/etc/ossec.conf`
2. **Its key**, in `/var/ossec/etc/client.keys`: a shared secret the old server issued, which the new server has never seen

So I point the agent at the new address and **enroll** it again. The agent asks the new server for a fresh key on port **1515**, then sends events on **1514**. Monitoring pauses for a few minutes; Pi-hole keeps blocking the whole time.

**Check the Pi can reach the new server's ports.**  **[Pi]**

```bash
for p in 1514 1515; do timeout 3 bash -c "</dev/tcp/WAZUH_PVE_TS_IP/$p" && echo "$p open" || echo "$p blocked"; done
```

![Both agent ports reachable](../images/09-wazuh-proxmox/09-agent-ports-open.png)

Both must say `open`.

**Back up, then point the agent at the new server.**  **[Pi]**

```bash
sudo cp /var/ossec/etc/ossec.conf /var/ossec/etc/ossec.conf.bak-old-manager
sudo cp /var/ossec/etc/client.keys /var/ossec/etc/client.keys.bak-old-manager
sudo sed -i 's#<address>WAZUH_TS_IP</address>#<address>WAZUH_PVE_TS_IP</address>#' /var/ossec/etc/ossec.conf
sudo grep -A3 "<server>" /var/ossec/etc/ossec.conf
```

![Agent pointed at the new server](../images/09-wazuh-proxmox/09-agent-address-switched.png)

The `grep` must show the **new** address before going on. `<address>` here isn't a placeholder: it's the actual setting in `ossec.conf`, and `sed 's#OLD#NEW#'` swaps the whole line.

**Enroll with the new server:**

```bash
sudo systemctl stop wazuh-agent
sudo /var/ossec/bin/agent-auth -m WAZUH_PVE_TS_IP -A pihole
sudo systemctl start wazuh-agent
sleep 20
sudo grep -iE "connected|error" /var/ossec/logs/ossec.log | tail -5
```

![Enrolled and connected to the new server](../images/09-wazuh-proxmox/09-agent-enrolled-connected.png)

- **`No authentication password provided`** is normal: enrollment on the new server is open to anything that can reach port 1515, and only the Pi can, thanks to the Tailscale rule.
- **`Valid key received`:** the new server issued the Pi a fresh key.
- **The log tells the story:** connections to the old server (`WAZUH_TS_IP`) up to 18:37, then the new one (`WAZUH_PVE_TS_IP`) at 18:44.

**[Dashboard]** **Agents** shows `pihole` **Active** on the new server:

![The Pi registered and active on the new server](../images/09-wazuh-proxmox/09-agent-pihole-active.png)

Agent ID `001`, Wazuh 4.14.10, Debian 13, registered at 18:44:05, the same second `agent-auth` ran. Connected again at 18:44:14, so the monitoring gap was only as long as the agent was stopped.

**If it fails:** if the ports show `blocked`, check the `pi4 → host:wazuh-pve` Tailscale rule. If the agent stays disconnected, `sudo tail -30 /var/ossec/logs/ossec.log` on the Pi usually points to the address or port 1514. To go back to the old server:

```bash
sudo systemctl stop wazuh-agent
sudo cp /var/ossec/etc/ossec.conf.bak-old-manager /var/ossec/etc/ossec.conf
sudo cp /var/ossec/etc/client.keys.bak-old-manager /var/ossec/etc/client.keys
sudo systemctl start wazuh-agent
```

## 11. 45-day retention  **[Dashboard]**

Wazuh writes alerts into a new index every day. Without a policy they pile up until the disk fills. An **Index State Management (ISM)** policy deletes each daily index once it's 45 days old.

The **Index Management** menu has a few similar-sounding pages. **State management policies** is where you create one; **Policy managed indexes** is where you check which indexes it's looking after. A fresh install has none:

![No policies yet](../images/09-wazuh-proxmox/09-ism-policies-empty.png)

1. ☰ → **Indexer management → Index Management → State management policies → Create policy → JSON editor**
2. Policy ID: `wazuh-alerts-45d`
3. Replace the contents with:

```json
{
  "policy": {
    "description": "Delete Wazuh alerts after 45 days",
    "default_state": "hot",
    "states": [
      { "name": "hot", "actions": [],
        "transitions": [ { "state_name": "delete", "conditions": { "min_index_age": "45d" } } ] },
      { "name": "delete", "actions": [ { "delete": {} } ], "transitions": [] }
    ],
    "ism_template": { "index_patterns": ["wazuh-alerts-*"], "priority": 1 }
  }
}
```

4. **Create**

![The 45-day policy and its ISM template](../images/09-wazuh-proxmox/09-ism-policy-45d.png)

The **ISM template** (`wazuh-alerts-*`) is what makes each new daily index pick up the policy by itself.
5. The template only covers **new** indexes. For the ones that already exist: **Indexes** → search `wazuh-alerts` → select **only** the `wazuh-alerts-4.x-...` indexes → **Actions → Apply policy** → `wazuh-alerts-45d`

![The policy managing only the alerts index](../images/09-wazuh-proxmox/09-ism-policy-managed-alerts.png)

Only one alerts index so far: Wazuh names them by **UTC** date, and everything since the install landed on Dec 30 UTC. From now on, each new daily index picks up the policy by itself.

**If it fails:** don't apply it to the other `wazuh-` indexes. `wazuh-states-vulnerabilities` and `wazuh-states-inventory-...` hold the **current** vulnerability list and software inventory, not daily history. A delete-after-45-days policy would wipe them, and those dashboards would go empty. If you applied it to them by mistake, go to **Policy managed indexes**, tick them and click **Remove policy**.

**If it fails:** a JSON typo makes **Create** fail with a parse error; re-paste the block.

## 12. Verify  **[Dashboard]**

Before relying on the new server, I prove it does everything the old one did:

| Check | How |
| --- | --- |
| Agent active | **Agents**: `pihole` **Active** |
| Pi-hole events arriving | **Threat Hunting**, `rule.id: 100102`, last 15 minutes |
| Privileged commands detected | **[Pi]** `sudo -v`; rule **5402** "Successful sudo to ROOT executed" appears within a minute |
| Vulnerability Detection | The Pi's inventory appears (can take up to an hour) |
| CIS benchmark | **Configuration Assessment** shows a score for the Pi; compare with Part 6's 55% |
| Dashboard from anywhere | `https://WAZUH_PVE_TS_IP` with Tailscale on |
| Restarts on its own | **[Proxmox]** VM → **Reboot**; it comes back by itself and the agent returns to **Active** |

**Results so far:**

![The Pi listed as an active agent](../images/09-wazuh-proxmox/09-verify-agents-list.png)

The agent is **Active**. The red dot next to `v4.14.10` means the agent is older than the server (4.14.12). That's allowed (the reverse isn't), and upgrading the agent is a job for the next part.

![The dashboard reached over Tailscale](../images/09-wazuh-proxmox/09-verify-dashboard-over-tailscale.png)

The dashboard loads over Tailscale, so it's reachable from my devices anywhere.

![CIS benchmark on the new server](../images/09-wazuh-proxmox/09-verify-cis-pi.png)

The new server ran its first CIS scan of the Pi seconds after the agent enrolled (18:44:22).

| | Part 6 (old server) | Now (new server) |
| --- | --- | --- |
| Passed | 102 | **103** |
| Failed | 82 | 85 |
| Not applicable | 23 | 19 |
| Score | 55% | 54% |

Four checks moved out of "not applicable" since Part 6, mostly into "failed," which nudged the score down a point. The Pi has changed since then (Ethernet, Wi-Fi off, persistent logs), which likely made a few more checks apply to it; comparing the CSV exports check by check will show exactly which.

**Vulnerability Detection** also found the Pi's software inventory, and new CVEs have been published since Part 5, so the count is well above Part 5's 23. Patching the Pi comes first in the next part.

![Blocked-domain events arriving on the new server](../images/09-wazuh-proxmox/09-verify-100102-events.png)

Blocked-domain events from the Pi (rule 100102) arriving on the new server.

![sudo commands on the Pi detected by the new server](../images/09-wazuh-proxmox/09-verify-5402-sudo.png)

Privileged commands on the Pi are detected too (rule 5402): one from `sudo grep` during the restart test, and one from `sudo whoami`.

**If it fails:** my first test used `sudo -v` and nothing appeared. `sudo -v` only refreshes your cached sudo password; it doesn't run a command, so there's nothing to log. Run a real command like `sudo whoami` instead. Searching `agent.name:pihole and rule.groups:sudo` catches every sudo-related rule at once.

**Restart test.** The real test of "always on" is whether everything comes back after a restart with nobody touching it. I rebooted the VM from Proxmox (**VM → Reboot**, which asks Ubuntu to restart cleanly through the guest agent).

Before, the VM had been up 20½ hours. I checked memory at the same time, because Proxmox's summary showed the VM at 100% memory:

![Memory and uptime before the restart](../images/09-wazuh-proxmox/09-restart-before-memory-uptime.png)

**8.7 GB available, and almost no swap used.** Proxmox counts Linux's file cache (`buff/cache`, 8 GB here) as used memory, but Linux hands that back the moment a program needs it. **Available** is the number that matters, and 12 GB is plenty.

Two minutes after the restart:

![Services back on their own after the restart](../images/09-wazuh-proxmox/09-restart-after-services.png)

- `uptime` shows 2 minutes, so it really did restart.
- `is-active`: all four Wazuh services are running.
- `is-enabled`: all four are set to start at boot. That's the proof they start themselves.

And the Pi's agent reconnected by itself, without me touching the Pi:

![The Pi reconnecting after the restart](../images/09-wazuh-proxmox/09-restart-pi-reconnected.png)

This doesn't test Proxmox's **Start at boot** setting, which only applies when the whole Proxmox server restarts.

**The old server stays as a fallback.** I'm keeping the old Wazuh VM for at least two weeks, along with everything needed to switch back: its Tailscale rule (`pi4 → wazuh-vm`), and the Pi's backed-up agent settings (the `.bak-old-manager` files from step 10). If something breaks on the new server, the Pi can report to the old one again in a minute. The old VM also still holds my alert history from before the move.

## What's next

- **Add my Mac as a Wazuh agent.** Right now Wazuh only monitors machines with an agent: the Pi and the server itself. My Mac's DNS lookups reach Wazuh through Pi-hole, but its own security events (logins, software, settings) don't. Wazuh has a macOS agent.
- **Harden Proxmox and the Pi further.**

## Open items

- [ ] Delete the snapshots once I'm confident in the new server

[Next: Part 10 (Update): A hardening pass across the lab →](10-hardening-pass.md) · [Back to overview](../README.md)
