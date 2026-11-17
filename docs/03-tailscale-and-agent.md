# Part 3: Tailscale and the Wazuh agent

[← Part 2](02-pi-baseline.md) · [Overview](../README.md) · [Next: Pi-hole logs →](04-pihole-logs.md)

**Goal:** the Pi's Wazuh agent reporting to the SIEM over a private, encrypted link, without exposing the SIEM to the home network.

**Why Tailscale instead of bridged networking?** Bridging the VM onto my Wi-Fi would make its ports reachable by every device in the house, including smart devices I don't control. With Tailscale, the VM stays behind my Mac on UTM's Shared Network, and the Pi reaches it through an encrypted tunnel. Each device also gets a `100.x.x.x` address that never changes, even if the router hands out new IPs.

## 1. Join everything to one tailnet

**[Mac]** Install the Tailscale app and sign up (the free Personal plan is plenty). The Mac joins automatically.

**[Pi]**

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --accept-dns=false
tailscale ip -4
```

`--accept-dns=false` matters on a Pi-hole: without it, Tailscale can take over the Pi's DNS settings and interfere with Pi-hole.

**[VM]**

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
tailscale ip -4
```

Each `tailscale up` prints a login link; open it on the Mac and approve the device. Then, in the admin console, open each headless device's **…** menu and choose **Disable key expiry**, so the Pi and VM don't drop off every few months.

![Tailscale machine list](../images/03-tailscale-machines.png)

Note each device's address. The rest of the guide refers to them by these names:

| Device | Tailscale IP, called |
| --- | --- |
| Wazuh VM | `WAZUH_TS_IP` |
| Pi | `PI_TS_IP` |
| Mac | `MAC_TS_IP` |

![tailscale status on the Pi](../images/03-tailscale-status.png)

*"active; direct" means the Pi and VM talk peer-to-peer, not through a relay.*

## 2. Open the agent ports on the Tailscale interface  **[VM]**

```bash
sudo ufw allow in on tailscale0 to any port 1514,1515 proto tcp
```

1514 carries agent events and 1515 is for enrollment. (In Part 7 I discovered this rule doesn't do what it looks like it does.)

**[Pi]** Test that both ports are reachable:

```bash
for p in 1514 1515; do timeout 3 bash -c "</dev/tcp/WAZUH_TS_IP/$p" && echo "$p open" || echo "$p blocked"; done
```

**If it fails:** my first attempt said `Name or service not known` because I pasted the placeholder `100.X.X.X` literally. Use the VM's real address from `tailscale status`.

## 3. Install the agent

**[Pi]** Check the architecture with `uname -m`. Mine said `aarch64` (64-bit ARM).

**[Mac]** In the Wazuh dashboard: **☰ → Agents management → Summary → Deploy new agent**.

- **Package:** LINUX → **DEB aarch64**
- **Server address:** the VM's Tailscale IP, `WAZUH_TS_IP`
- **Agent name:** `pihole`

![Deploy new agent: package and server address](../images/03-deploy-wizard-settings.png)

![Deploy new agent: agent name and generated command](../images/03-deploy-wizard-command.png)

For reference, the command the wizard generated for me was:

```bash
wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.14.10-1_arm64.deb && sudo WAZUH_MANAGER='WAZUH_TS_IP' WAZUH_AGENT_NAME='pihole' dpkg -i ./wazuh-agent_4.14.10-1_arm64.deb
```

Copy the command the wizard generates rather than typing one by hand: it matches the agent version to the manager's exact version, and the agent must never be newer than the manager.

**[Pi]** Paste the wizard's command, then:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now wazuh-agent
sudo apt-mark hold wazuh-agent
sudo systemctl status wazuh-agent --no-pager | head -n 5
```

`apt-mark hold` stops a routine upgrade from moving the agent ahead of the manager.

![Agent service running](../images/03-agent-service.png)

**Don't panic if it says "reloading":** on first contact, the manager sends the agent its settings and the agent restarts itself to apply them. Wait 30 seconds and check again.

## Checkpoint

The Pi appears as **active** under Agents in the dashboard.

![Agent list](../images/03-agent-list.png)

[Next: Pi-hole logs →](04-pihole-logs.md)
