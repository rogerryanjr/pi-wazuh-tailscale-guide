# Part 8 (Update): Troubleshooting a Pi outage

[← Part 7](07-network-isolation.md) · [Overview](../README.md)

> **Update:** the Wazuh server has since moved to Proxmox ([Part 9](09-wazuh-on-proxmox.md)). The 800 GB SSD for VM backups arrives in about a week and will be added in a later part.

It's been a while since my last update. Between my graduate coursework and studying for the CompTIA Security+ exam, which I passed in December, the lab sat mostly untouched.

When I came back to the lab, I found my Pi had been offline for weeks without my noticing. It wouldn't rejoin Wi-Fi, so I plugged it in with an Ethernet cable and investigated. This part walks through how I worked out what happened and got Pi-hole running again.

## Maintenance day: December 28, 2026

- **Lenovo M70q (Proxmox server):** added 32 GB of RAM, bringing it to **48 GB**, ready to host the Wazuh server under Proxmox.
- **Raspberry Pi:** investigated the outage and made repairs:
  - Confirmed the cause (an unclean power-off) and that the SD card wasn't damaged
  - Moved the Pi to Ethernet with a static IP, and turned off its Wi-Fi radio
  - Pointed the router's DNS at the Pi's new address, restoring ad blocking for the whole network
  - Made the Pi's logs survive reboots
  - Confirmed Wazuh is receiving the Pi's events again
- **Pi-hole everywhere:** set up Pi-hole as my DNS over Tailscale, so ad blocking follows my phone and laptop off the home network.

**Coming up:** moving the Wazuh VM from my laptop onto Proxmox so it runs around the clock, then installing an Intel 800 GB SATA SSD in the M70q when it arrives in about a week.

**Status:** DNS restored. The cause of the outage is confirmed (an unclean power-off), and Pi-hole is blocking for the whole network again. Wi-Fi on the Pi never reconnected, and I've decided to keep it on Ethernet permanently.

## Timeline

| When | Evidence | What it shows |
| --- | --- | --- |
| Nov 17, 7:33 PM | Last Pi-hole events in Wazuh (rule 100102) | Last time the SIEM was receiving data. The Wazuh VM only collects while it's running, so this is when the VM went off, not necessarily the Pi |
| Dec 3, 10:31 PM | Pi login banner: last SSH login over Tailscale | Pi was up |
| Dec 6, 4:47 AM | `gravity.db` timestamp | Pi-hole's weekly blocklist update ran, so the Pi was still up |
| Dec 13, 4:47 AM | No newer `gravity.db` | The next weekly update never ran, so the Pi was down by then |
| Dec 28, 5:17 AM | Current boot in `journalctl --list-boots` | Pi powered back on, now on Ethernet |
| Dec 28, 4:21 PM | Wazuh rule 503 "Wazuh agent started," then 533 (listened ports changed) | VM back on; the agent reconnected on its own over Tailscale |
| Dec 28, ~5:15 PM | Router DNS changed to the Pi's Ethernet address | Pi-hole receiving and blocking queries again |
| Dec 28, ~5:45 PM | Wazuh events continuing after two Pi reboots | Static IP, persistent logs and the agent all survive a restart |
| Dec 28, ~6:30 PM | Phone on cellular resolving through Pi-hole over Tailscale | Ad blocking works away from home |

**Takeaway:** the Pi went down sometime between **Dec 6 and Dec 13**.

## 1. Look for the gap in the SIEM  **[Mac]**

In the Wazuh dashboard (**Threat Hunting → Events**, filtered to the Pi agent), I sorted by time and looked for the last event before the gap and the first one after.

![Wazuh events: last Pi-hole events Nov 17, then the agent restarting Dec 28](../images/08-pi-outage/08-wazuh-event-gap.png)

- No rule 506 ("agent stopped") before the gap. A clean shutdown usually logs one, so its absence was the first hint the Pi lost power.
- **Limitation:** my Wazuh server is a VM on my laptop. When the VM is off, nothing is collected, so the SIEM alone couldn't date the outage.

## 2. Check the Pi's own logs  **[Pi]**

```bash
journalctl --list-boots
```

![Login banner showing the last SSH login on Dec 3](../images/08-pi-outage/08-last-login-banner.png)

The login banner showed my last SSH login on **Dec 3**, so the Pi was still up then. Only one boot was listed: today's. **The Pi's journal isn't persistent**, so every log from before the outage was lost when it restarted. (The older `last` command isn't installed on Debian 13, and `journalctl` replaces it.)

**Fix:** make the journal survive reboots. The usual advice is to create `/var/log/journal`:

```bash
sudo mkdir -p /var/log/journal
sudo systemctl restart systemd-journald
```

**If it fails:** that didn't work for me. After a reboot, `/var/log/journal` was still empty and only one boot was listed:

![Reboot test: static IP held, but the journal still only shows one boot](../images/08-pi-outage/08-reboot-test-static-ip-journal-not-persistent.png)

Raspberry Pi OS ships a setting that forces the journal to stay in memory (`Storage=volatile`), to reduce wear on the SD card. Find it:

```bash
grep -rs "^Storage" /etc/systemd/journald.conf /etc/systemd/journald.conf.d/ /usr/lib/systemd/journald.conf.d/
```

On my Pi it came from `/usr/lib/systemd/journald.conf.d/40-rpi-volatile-storage.conf`.

Override it with a file of your own. Settings files are read in name order and the last one wins, so starting the name with `99` puts it last. `SystemMaxUse` caps the logs at 100 MB to go easy on the SD card:

```bash
sudo mkdir -p /etc/systemd/journald.conf.d
printf '[Journal]\nStorage=persistent\nSystemMaxUse=100M\n' | sudo tee /etc/systemd/journald.conf.d/99-persistent.conf
sudo systemctl restart systemd-journald
sudo journalctl --flush
ls /var/log/journal
```

Expected: a folder with a long ID as its name.

![Finding the volatile setting and overriding it](../images/08-pi-outage/08-journal-persistent-override.png)

After the next reboot, `journalctl --list-boots` lists two boots. The logs from before the restart survived:

![Two boots in the journal after the fix](../images/08-pi-outage/08-journal-two-boots.png)

## 3. Confirm an unclean power-off  **[Pi]**

The boot log's filesystem check gave it away:

```bash
sudo journalctl -b | grep -iE "fsck|dirty"
```

```
/dev/mmcblk0p1: Dirty bit is set. Fs was not properly unmounted and some data may be corrupt.
 Automatically removing dirty bit.
```

The boot partition was never unmounted, which means the Pi **lost power or was unplugged without being shut down**. A "Differences between boot sector and backup" line also appears; it's common on Pi SD cards and harmless.

Then I checked whether the main (root) partition was damaged:

```bash
sudo tune2fs -l /dev/mmcblk0p2 | grep -iE "filesystem state|last checked"
```

`Filesystem state: clean`. **The SD card wasn't damaged.**

## 4. Use Pi-hole's own files as a clock  **[Pi]**

With no logs, I used file timestamps instead. Pi-hole rebuilds its blocklist database every Sunday morning:

```bash
ls -l /etc/pihole/*.db
```

`gravity.db` was dated **Dec 6** and `gravity_old.db` **Nov 29**, which is how I narrowed the outage to between Dec 6 and Dec 13.

## 5. Why Pi-hole had no query history  **[Pi]**

I expected Pi-hole's database to show when queries stopped. It was empty:

```bash
sudo pihole-FTL sqlite3 /etc/pihole/pihole-FTL.db "SELECT COUNT(*), MIN(timestamp), MAX(timestamp) FROM queries;"
```

![One boot in the journal, and an empty queries table](../images/08-pi-outage/08-journal-one-boot-empty-queries.png)

At first I assumed the power cut had wiped it. It hadn't:

```bash
sudo pihole-FTL --config misc.privacylevel
```

It returned `3`, **anonymous mode**: Pi-hole only keeps totals and never stores individual queries. So there was never any history to lose.

**Lesson:** check the configuration before blaming the incident. The Wazuh copy of the DNS logs is the record that actually matters here, and it comes from `pihole.log`, which is controlled separately (`dns.queryLogging`).

## 6. Wi-Fi won't reconnect  **[Pi]**

```bash
nmcli device status
```

| Device | State |
| --- | --- |
| `eth0` | connected (Wired connection 1) |
| `tailscale0` | connected |
| `wlan0` | **disconnected** |

Ethernet and Tailscale work, but Wi-Fi didn't rejoin. Rather than chase it, **I'm keeping the Pi on Ethernet permanently**: a DNS server is more reliable wired, and it gets a fixed address. Turning the Wi-Fi radio off also removes an interface the Pi doesn't need, the same idea as disabling Bluetooth in Part 6:

```bash
sudo nmcli radio wifi off
nmcli radio wifi
```

![Wi-Fi radio turned off](../images/08-pi-outage/08-wifi-radio-off.png)

It stays off after a reboot.

## 7. Pi-hole is running, but answering nothing  **[Pi] [Mac]**

The admin page loads and shows **Active**, but **0 queries from 0 clients**:

![Pi-hole dashboard showing 0 queries](../images/08-pi-outage/08-pihole-zero-queries.png)

Pi-hole wasn't broken; no device was sending it DNS requests. The reason:

```bash
ip -br addr show eth0
```

```
eth0   UP   PI_LAN_IP/24
```

On Wi-Fi the Pi had one address, and that's the address my router hands out as the DNS server. On Ethernet the router gave it a **different** address, so every device was sending DNS to an address nothing answers. Wired and wireless are separate network interfaces with separate MAC addresses, so the router treats them as two different devices.

The firewall wasn't the problem: the Pi's ufw rules allow the whole `HOME_SUBNET` network, so the new address is still covered.

**Test that Pi-hole answers on the new address** **[Mac]**:

```bash
dig @PI_LAN_IP example.com +short
```

```
104.20.23.154
172.66.147.243
```

Pi-hole answered on the new address, which confirmed the problem was the router's DNS setting, not Pi-hole or the firewall.

**Fix, part 1: keep the Pi on its new address** **[Pi]**

I kept the Pi on Ethernet at its new address. So that DHCP can't move it again, give eth0 a static IP with NetworkManager. Run this over Tailscale (`ssh pi4@PI_TS_IP`), since a LAN SSH session can drop while the setting applies:

```bash
nmcli connection show
ip route | grep default
```

Note the connection name (`Wired connection 1`) and the gateway after `default via`. Then:

```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.method manual \
  ipv4.addresses PI_LAN_IP/24 \
  ipv4.gateway ROUTER_IP \
  ipv4.dns 127.0.0.1
sudo nmcli connection up "Wired connection 1"
nmcli -g ipv4.method,ipv4.addresses connection show "Wired connection 1"
```

Expected: `manual` and `PI_LAN_IP/24`. `ipv4.dns 127.0.0.1` makes the Pi use its own Pi-hole.

**If it fails:** the router doesn't know the address is taken and could hand `PI_LAN_IP` to another device. Reserve it on the router too, or make sure it sits outside the router's DHCP range.

**Fix, part 2: point the router at the Pi** **[TP-Link admin page]**

1. On a TP-Link, the setting is under **Advanced → Network → DHCP Server** (older firmware: **DHCP → DHCP Settings**). Not under Internet/WAN DNS, which only changes the router's own DNS.
2. Set **Primary DNS** to `PI_LAN_IP`. Leave **Secondary DNS** blank; a public resolver there lets devices skip Pi-hole.
3. **Reconnect devices** (toggle Wi-Fi) so they pick up the new setting. On a Mac, `scutil --dns | grep nameserver | sort -u` should show `PI_LAN_IP`.

Right after the change, only my own test queries showed up (5 queries from 2 clients). That meant Pi-hole was answering, but the rest of the network hadn't switched yet:

![Pi-hole showing its first few queries](../images/08-pi-outage/08-pihole-first-queries.png)

**Result:** within a few minutes the dashboard went from 0 to 309 queries from 6 clients, with 18.8% blocked.

![Pi-hole dashboard working again](../images/08-pi-outage/08-pihole-working.png)

About 20 minutes later it had settled into a steady rhythm: 1,089 queries at about 16 per minute, with 19.7% blocked.

![Pi-hole steady state about 20 minutes later](../images/08-pi-outage/08-pihole-steady-state.png)

**Is the SIEM seeing it too?** Pi-hole working doesn't prove Wazuh is getting the logs, because Wazuh reads Pi-hole's log file, which is controlled by a separate setting. **[Pi]**

```bash
sudo pihole-FTL --config dns.queryLogging
```

![Query logging is on](../images/08-pi-outage/08-pihole-query-logging-true.png)

**[Mac]** In Wazuh **Threat Hunting**, blocked-domain events (rule 100102) were arriving again within minutes of the router change:

![Wazuh receiving Pi-hole blocked-domain events again](../images/08-pi-outage/08-wazuh-dns-events-resumed.png)

The Pi rebooted twice after that, so I checked that the agent came back on its own. It did: events kept arriving after the reboots. Wazuh also logged my own `sudo` command from the query-logging check above (rule 5402, "Successful sudo to ROOT executed") at 5:41 PM.

![Wazuh events continuing after the reboots, including the sudo check](../images/08-pi-outage/08-wazuh-events-after-reboots.png)

**One leftover warning.** Pi-hole's **Tools → Pi-hole diagnosis** page showed a single `CONNECTION_ERROR` at 5:18 PM: it couldn't reach its upstream DNS server (`208.67.222.222`, OpenDNS) because the network was unreachable. That lines up with the router restarting after the DNS change. Queries resolved normally afterward, so it was a one-time blip and I cleared it.

![Pi-hole diagnosis: one upstream connection error during the router restart](../images/08-pi-outage/08-pihole-diagnosis-upstream-error.png)

**If `dig` times out instead:** Pi-hole may only be listening on `wlan0`. Check and fix:

```bash
sudo pihole-FTL --config dns.listeningMode
sudo pihole-FTL --config dns.interface
sudo pihole-FTL --config dns.listeningMode LOCAL
```

## 8. Bonus: use Pi-hole anywhere through Tailscale

With the Pi stable again, I wanted ad blocking to follow me off the home network. Tailscale can hand every device on the tailnet a DNS server, so I pointed it at Pi-hole.

**Step 1: allow DNS in the Tailscale access rules**  **[Tailscale admin]**

At **login.tailscale.com/admin/acls**, I added port 53 for my devices. Tailscale rules cover both TCP and UDP unless a protocol is named, so DNS works over either. I open the admin page over HTTPS, but kept port 80 open in case I ever need the plain-HTTP version.

```
{ "action": "accept", "src": ["autogroup:member"], "dst": ["pi4:22,53,80,443"] }
```

In the visual editor, each port shows as its own row:

![Tailscale access rules with port 53 added for the Pi](../images/08-pi-outage/08-tailscale-access-rules.png)

The updated policy is in [`configs/tailscale-policy.hujson`](../configs/tailscale-policy.hujson).

**Step 2: stop the Pi from taking Tailscale's DNS setting**  **[Pi]**

Otherwise the Pi would send its own lookups back to itself through Tailscale.

```bash
sudo tailscale set --accept-dns=false
```

![accept-dns turned off on the Pi](../images/08-pi-outage/08-tailscale-accept-dns-false.png)

**Step 3: make Pi-hole the tailnet's DNS server**  **[Tailscale admin]**

Under **DNS → Nameservers → Add nameserver → Custom**, I entered the Pi's Tailscale address and left both toggles off. Then I turned on **Override DNS servers**, so devices use Pi-hole even when the local network offers its own DNS.

![Adding Pi-hole as a Tailscale nameserver](../images/08-pi-outage/08-tailscale-nameserver-pihole.png)

![Pi-hole set as the global nameserver, with Override DNS servers on](../images/08-pi-outage/08-tailscale-dns-override-on.png)

**If it fails:** as soon as Override was on, nothing on my phone worked, apps or websites. Pi-hole's default interface setting, **Allow only local requests**, only answers devices on a directly connected subnet. Tailscale gives the Pi a single address (`PI_TS_IP/32`) rather than a subnet, so Pi-hole silently ignored every query from the phone. To get the phone working while I fixed it, I turned Override off. Then I switched Pi-hole to answer all origins (the same as **Permit all origins** in **Settings → DNS → Interface settings**):  **[Pi]**

```bash
sudo pihole-FTL --config dns.listeningMode ALL
```

![Pi-hole listening mode set to ALL](../images/08-pi-outage/08-pihole-listening-mode-all.png)

Pi-hole labels this "potentially dangerous" because on a server exposed to the internet it would answer anyone. Here it's still controlled by three other layers:

- The router doesn't forward port 53, so nothing on the internet can reach Pi-hole.
- The Pi's ufw only allows DNS from `HOME_SUBNET` on the home network.
- Tailscale's access rules decide which tailnet devices can reach port 53.

Avoid the **Respond only on interface eth0** and **Bind only to interface eth0** options: they would shut out Tailscale entirely, since that traffic arrives on `tailscale0`.

**Step 4: test**  **[Mac]**, then **[Phone]**

```bash
dig @PI_TS_IP example.com
```

Expected: `status: NOERROR` with IP addresses in the answer section. It came back in 21 ms.

Then I turned Override back on and tested my phone on cellular, with Wi-Fi off and Tailscale on (no exit node). Apps and websites loaded, and the phone showed up in Pi-hole's Query Log with its own `100.x` Tailscale address, even though it was on cellular, not my home Wi-Fi:

![Pi-hole Query Log showing the phone's queries over Tailscale while on cellular](../images/08-pi-outage/08-pihole-query-log-phone-cellular.png)

**Trade-offs to know:**

- **If the Pi goes down, Tailscale devices lose DNS wherever they are.** Turning Tailscale off restores it.
- **Some apps (banking especially) may break.** Either Pi-hole blocks a domain they need (check the Query Log for that device and allow it), or the app refuses VPNs. On Android, Tailscale's split tunneling can exclude one app; on iPhone, turn Tailscale off while using it.
- **Safari warns about the admin page's certificate.** Pi-hole uses a self-signed certificate, so tap **Show Details → visit this website**. Tailscale's HTTPS certificates could remove the warning later.

## What I'm changing so this doesn't happen again

| Problem | Change |
| --- | --- |
| Logs lost on reboot | Persistent journal (step 2) |
| Unclean power-off | Always run `sudo shutdown now` before unplugging, and make sure others in the house know |
| Pi's address changed with the interface | Static IP on eth0, and router DNS pointed at it |
| Outage went unnoticed for weeks | The SIEM only watches while the VM is on; moving Wazuh to an always-on machine (done in Part 9) helps catch this, and a Wazuh alert on rule 504 (agent disconnected) would flag it |
| Single SD card, no backup | Make an image backup of the SD card |
| Updates | Confirm whether `unattended-upgrades` is still enabled from Part 2, and decide between automatic and manual patching |

## Next: move the Wazuh server to Proxmox

This outage went unnoticed partly because my SIEM only runs when my laptop does. The next step is moving the Wazuh VM off UTM and onto Proxmox on the M70q, so it runs around the clock and an agent going silent gets noticed.

Continued in [Part 9: An always-on Wazuh server on Proxmox](09-wazuh-on-proxmox.md).

## Open items

- [x] Point router DNS at the Pi's Ethernet address
- [x] Confirm the static IP survives a reboot
- [x] Replace my lab's IP addresses with placeholders (`PI_LAN_IP` and so on), so earlier parts stay correct after the address change
- [x] Confirm Pi-hole query logging is on and DNS events reach Wazuh again
- [x] Keep the Pi on Ethernet permanently
- [x] Turn off the Wi-Fi radio
- [x] Enable the persistent journal (override `Storage=volatile`)
- [x] Confirm logs survive a reboot (`journalctl --list-boots` shows 2 boots)
- [x] Use Pi-hole away from home through Tailscale
- [x] Turn off Tailscale key expiry for the Pi, so remote access can't silently lapse
- [ ] Back up the SD card
- [x] Move the Wazuh VM to Proxmox on the M70q (Part 9)
- [ ] Install the 800 GB SSD

## What I learned

- **Incident timelines come from many sources.** With no logs on the Pi, I rebuilt the timeline from the SIEM, the SSH login banner, filesystem check messages and database file timestamps.
- **A SIEM only sees what it's running for.** Monitoring that lives on a laptop has blind spots.
- **Verify before concluding.** I first blamed the power cut for the missing Pi-hole history; the real cause was a privacy setting.
- **A setting that's safe at home can break over a VPN.** Pi-hole's "local requests only" default silently dropped every query from Tailscale until I understood how it defines local.
- **Interfaces matter.** Moving from Wi-Fi to Ethernet changed the Pi's IP address, which quietly broke DNS for the whole network.

[← Back to overview](../README.md)
