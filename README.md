# Building a Home SOC: Pi-hole, Wazuh, Tailscale and Proxmox

A follow-along guide to how I turned a Raspberry Pi running Pi-hole into a monitored, hardened endpoint, reporting to my own Wazuh SIEM over a private Tailscale network, and how the lab grew from there.

I started this project to learn how a SIEM works by using one, with devices I already had at home. My Pi was already blocking ads for the whole house with Pi-hole, and Wazuh turned out to be a natural fit alongside it. I'm working toward a graduate degree with a concentration in Cybersecurity and Privacy, and I wanted a project of my own to learn from outside of class. I'm sharing it in case others find it as interesting as I did.

## The lab today

![Home SOC lab topology: a Raspberry Pi running Pi-hole and the Wazuh agent, a Proxmox server hosting the Wazuh VM, and a Mac and phone connected over Tailscale](images/home-soc-topology.png)

- **Raspberry Pi 4** runs Pi-hole for the whole home network, plus a Wazuh agent that reports everything it sees.
- **Wazuh SIEM** runs in an Ubuntu VM on a Lenovo M70q running Proxmox, so it watches the Pi around the clock.
- **Tailscale** links the devices privately. The Pi reports to Wazuh over it, and my Mac and phone use it to reach the lab, and Pi-hole, from any network.

Nothing in the lab is exposed to the internet.

## How it got here

**It started on my laptop.** I built the Wazuh server in a VM on my MacBook ([Part 1](docs/01-wazuh-server.md)), patched the Pi ([Part 2](docs/02-pi-baseline.md)), and connected the two over Tailscale so the Pi's Wazuh agent could report in without opening the SIEM to the rest of the house ([Part 3](docs/03-tailscale-and-agent.md)).

**Then I made the SIEM useful.** Wazuh couldn't read Pi-hole's logs, so I wrote my own decoders and rules to turn every DNS lookup into a searchable event ([Part 4](docs/04-pihole-logs.md)). With the agent in place, Wazuh showed 46 known vulnerabilities on the Pi. I traced most of them to software the Pi never needed and cut the count in half ([Part 5](docs/05-vulnerability-remediation.md)). Next I worked through the CIS Debian 13 Benchmark ([Part 6](docs/06-cis-hardening.md)). Finally, I tried to make sure only the Pi could reach the SIEM, and found that Tailscale was quietly bypassing my firewall rule. The real fix was Tailscale's own access controls ([Part 7](docs/07-network-isolation.md)).

**Then the lab broke while I wasn't looking.** Graduate coursework and studying for CompTIA Security+ (passed in December) kept me away for a while. When I came back, the Pi had been offline for weeks, and nothing had warned me, because my SIEM only ran when my laptop was on. I rebuilt the timeline from whatever evidence was left, confirmed an unclean power-off, and moved the Pi to wired Ethernet with logs that survive reboots. Along the way I also set up Pi-hole to work over Tailscale, so ad blocking follows my phone and laptop anywhere ([Part 8](docs/08-troubleshooting-pi-outage.md)).

**So I gave the SIEM a permanent home.** I upgraded my Lenovo M70q to 48 GB of RAM and rebuilt Wazuh on it as a Proxmox VM. I carried over my custom rules and hardening, moved the Pi's agent across, and proved the whole setup comes back on its own after a restart ([Part 9](docs/09-wazuh-on-proxmox.md)).

**Then I tested everything I'd built.** I scanned each machine's open ports, patched everything, and checked the security controls on the Proxmox server one by one. That turned up a real gap: SSH accepted root's password, bypassing the two-factor login on the web interface. I closed it, fixed six more CIS checks on the Pi, and sorted its remaining vulnerabilities into what I could remove and what has to wait for Debian ([Part 10](docs/10-hardening-pass.md)).

## Results

| | Before | After |
| --- | --- | --- |
| Known vulnerabilities on the Pi | 46 (2 Critical, 12 High) | **23** (0 Critical, 3 High) after Part 5 |
| CIS Debian 13 Benchmark score | 43% (80 passed) | **57%** (109 passed) after Part 10 |
| DNS activity in the SIEM | Not collected | Every query and every blocked domain, kept for 45 days |
| Devices that can reach the SIEM's agent ports | Everything on the tailnet | **Only the Pi** |
| When the SIEM is watching | Only while my laptop is on | **Around the clock**, restarting on its own |
| Where Pi-hole blocks ads | Home network only | **Any network**, through Tailscale |

I didn't start documenting until after I'd found several vulnerabilities on the Pi, so some early "before" data is missing. Each part notes where.

## The guide

Each part ends with something you can see working before you move on.

| Part | What happens |
| --- | --- |
| [1. Build the Wazuh server](docs/01-wazuh-server.md) | An Ubuntu VM on a Mac, patched and firewalled, running Wazuh |
| [2. Prepare the Pi](docs/02-pi-baseline.md) | Patching the Pi, plus recovering a forgotten password without a monitor |
| [3. Tailscale and the Wazuh agent](docs/03-tailscale-and-agent.md) | A private link between the Pi and the SIEM, and the Pi showing **Active** in Wazuh |
| [4. Pi-hole DNS logs in the SIEM](docs/04-pihole-logs.md) | Custom decoders and rules that make every DNS query searchable |
| [5. Fix vulnerabilities](docs/05-vulnerability-remediation.md) | From 46 findings to 23, with no Criticals |
| [6. CIS hardening](docs/06-cis-hardening.md) | Firewall, SSH, banners, services and logging: 43% to 55% |
| [7. Lock the SIEM to the Pi](docs/07-network-isolation.md) | Finding a firewall bypass and fixing it with Tailscale access controls |
| [8. Troubleshooting a Pi outage](docs/08-troubleshooting-pi-outage.md) | Rebuilding an outage timeline, restoring DNS, and Pi-hole on any network |
| [9. An always-on Wazuh server on Proxmox](docs/09-wazuh-on-proxmox.md) | Rebuilding Wazuh on Proxmox and moving the Pi's agent to it |
| [10. A hardening pass across the lab](docs/10-hardening-pass.md) | Port scans, patching, verifying the Proxmox server, CIS fixes on the Pi, and vulnerability triage |

## Following along

**What you'll need**

| Item | What I used |
| --- | --- |
| Raspberry Pi | Raspberry Pi 4 (2 GB), Raspberry Pi OS (Debian 13 "trixie"), headless, wired Ethernet |
| Pi-hole | Already installed and set as the network's DNS server through the router |
| A machine for the SIEM | Parts 1–7: an Apple Silicon MacBook running UTM. Part 9: a Lenovo M70q running Proxmox. Any machine with 4 CPU cores, 8+ GB of RAM to spare and ~80 GB of disk works |
| Accounts | A free Tailscale account |
| Skills | Comfortable copying commands into a terminal. No SIEM experience needed |

**How each step reads**

- A label shows **where** to run it: **[Mac]**, **[Pi]**, **[VM]**, **[Proxmox]** or **[Tailscale]**.
- Commands are in copyable blocks, followed by a screenshot or the output you should see.
- **If it fails** notes cover the real problems I ran into.

**Your values.** Commands use placeholders in capitals, like `PI_TS_IP`, instead of my lab's addresses. Swap in your own. My screenshots show the same labels over the real values, so they match the commands.

<details>
<summary>All placeholders and how to find yours</summary>

| Placeholder | What it is | How to find yours |
| --- | --- | --- |
| `PI_LAN_IP` | The Pi's address on your home network | `hostname -I` on the Pi |
| `PI_TS_IP` | The Pi's Tailscale address | `tailscale ip -4` on the Pi |
| `HOME_SUBNET` | Your home network's address range | Often `192.168.0.0/24` or `192.168.1.0/24`; check your router |
| `ROUTER_IP` | Your router | `ip route \| grep default` on the Pi |
| `MAC_TS_IP` | Your Mac's Tailscale address | Tailscale menu bar icon |
| `WAZUH_VM_IP` | The first Wazuh VM's address on UTM's Shared Network (Parts 1–7) | `hostname -I` on the VM |
| `UTM_HOST_IP` | The Mac, as seen from inside UTM (Parts 1–7) | UTM's Shared Network gateway, usually `192.168.64.1` |
| `WAZUH_TS_IP` | The first Wazuh VM's Tailscale address (Parts 1–7) | `tailscale ip -4` on the VM |
| `PVE_LAN_IP` | The Proxmox server's address on your home network (Part 9) | Proxmox web interface → Datacenter → Summary |
| `PVE_TS_IP` | The Proxmox server's Tailscale address (Part 9) | Tailscale admin console → Machines |
| `WAZUH_PVE_IP` | The Proxmox Wazuh VM's fixed address (Part 9) | You choose it; check it's free with `ping` |
| `WAZUH_PVE_TS_IP` | The Proxmox Wazuh VM's Tailscale address (Part 9) | `tailscale ip -4` on the VM |
| `VM_CURRENT_IP` | The address the router first gave the new VM (Part 9) | `ip -br addr` in the VM's console |
| `MAC_LAN_IP` | Your Mac's reserved address on your home network (Part 10) | System Settings → Wi-Fi → Details, then reserve it in your router |

A few labels only appear in screenshots: `DEVICE_IP` (another device on my network), `PHONE_TS_IP` (my phone's Tailscale address), `MAC_ADDRESS` (a network card address) and `fe80::(hidden)` (an IPv6 link-local address).

Placeholders are plain capitals rather than `<brackets>`, so a command pasted before you swap them in fails harmlessly instead of doing something unexpected.

</details>

**Safety.** This is a home lab. Never expose Wazuh or Pi-hole to the internet. All addresses in this guide are private, and yours will be different.

## What I learned

- **A SIEM is only as good as what it can read and when it's running.** Wazuh ignored Pi-hole's logs until I taught it the format, and it missed a weeks-long outage because it lived on a laptop.
- **Removing beats patching.** Most of the Pi's vulnerabilities came from software it never needed.
- **Test the control, not the config.** My firewall rule looked right and did nothing. I only found out because I tested it from another device.
- **Evidence is everywhere.** With no logs on the Pi, I rebuilt an outage timeline from the SIEM, a login banner, filesystem messages and file timestamps.
- **Verify before concluding.** I first blamed the power cut for missing Pi-hole history; the real cause was a privacy setting.

**Skills practiced:** SIEM deployment, custom log decoders and rules, vulnerability management, CIS benchmark hardening, network access control with Tailscale, incident investigation, Linux administration and virtualization with Proxmox.

## What's next

- Add auditd to the Pi (about 25 CIS checks) and back up its SD card
- Add my Mac as a Wazuh agent
- Add a Wazuh agent to the Proxmox server, and limit its home-network access to my Mac
- Install an 800 GB SSD in the M70q for VM backups
- Retire the old Wazuh VM on my laptop once the new server has proven itself
- Add an Active Directory domain controller on Proxmox, and agents for my attack lab (Kali, Windows 11, DVWA), to see what Wazuh detects
- Build a Pi-hole dashboard in Wazuh: top blocked domains, busiest devices, and blocked vs. allowed over time

## Repository layout

```
pi-wazuh-tailscale-guide/
├── README.md        this page
├── docs/            the guide, Parts 1–10
├── configs/         decoders, rules, SSH hardening, Tailscale policy
├── evidence/        CSV exports from Wazuh (vulnerabilities, CIS before and after)
└── images/          screenshots, numbered by part, and the topology map
```

## About me

I'm a graduate student interested in cybersecurity, data privacy and data ownership. I learn best by building things and seeing how they work first-hand, using what I learn in my studies and from online resources.

## License

MIT. See [LICENSE](LICENSE).

*Last updated: December 30, 2026*
