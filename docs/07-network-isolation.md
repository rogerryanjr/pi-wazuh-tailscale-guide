# Part 7: Lock the SIEM to the Pi

[← Part 6](06-cis-hardening.md) · [Overview](../README.md)

**Goal:** only the Pi should be able to reach the SIEM's agent ports (1514/1515). Every other device on the tailnet, including my own Mac, should be blocked.

**Result:** I found that the obvious fix, a firewall rule on the VM, was silently bypassed. The real fix was Tailscale's own access controls.

## 1. The obvious fix: narrow the VM's firewall rule  **[VM]**

In Part 3, I opened the agent ports to anything arriving over Tailscale:

![VM firewall before](../images/07-vm-firewall-before.png)

I added a rule that allows only the Pi's Tailscale address, then deleted the two "Anywhere" rules:

```bash
sudo ufw allow in on tailscale0 from PI_TS_IP to any port 1514,1515 proto tcp
sudo ufw status numbered
sudo ufw delete 5
sudo ufw delete 3
sudo ufw status numbered
```

**Watch the numbers:** ufw lists IPv4 rules before IPv6 ones, so my new rule landed at `[4]`, not at the end. Delete the **higher** number first, and re-check the list after each delete because the numbers shift.

![VM firewall with the Pi-only rule](../images/07-vm-firewall-pi-only.png)

## 2. Test it, and find that it doesn't work  **[Mac]**

My Mac is on the tailnet too (`MAC_TS_IP`), so it should now be blocked:

```bash
nc -zv -G 3 WAZUH_TS_IP 1514
```

![Mac still connects](../images/07-mac-nc-before-acl.png)

It still connected.

## 3. Why: Tailscale accepts traffic before ufw sees it  **[VM]**

```bash
sudo iptables -S | grep -i "ts-input"
```

![Tailscale's ts-input chain](../images/07-ts-input.png)

| Rule | What it does |
| --- | --- |
| `-A INPUT -j ts-input` | All incoming traffic goes through Tailscale's chain **first** |
| `-A ts-input -i tailscale0 -j ACCEPT` | **Anything arriving over Tailscale is accepted**, so ufw's rules never run for it |
| `--dport 41641 -j ACCEPT` | Tailscale's own tunnel traffic |
| `-s 100.64.0.0/10 ! -i tailscale0 -j DROP` | Blocks spoofed Tailscale addresses on other interfaces |

**Finding:** host firewall rules on `tailscale0` were bypassed, because Tailscale inserts its `ts-input` chain ahead of ufw and accepts all tailnet traffic. Tailscale expects filtering to happen in its access controls instead.

## 4. The real fix: Tailscale access controls  **[Mac]**

At **login.tailscale.com/admin/acls**, I switched to the JSON editor, **saved a copy of the existing policy first**, then replaced it with:

```json
{
  "hosts": {
    "pi4":      "PI_TS_IP",
    "wazuh-vm": "WAZUH_TS_IP"
  },
  "acls": [
    { "action": "accept", "src": ["pi4"], "dst": ["wazuh-vm:1514,1515"] },
    { "action": "accept", "src": ["autogroup:member"], "dst": ["pi4:22,80,443"] }
  ]
}
```

The default policy it replaced allowed every device on the tailnet to reach every other device, on every port:

```json
"grants": [
  {"src": ["*"], "dst": ["*"], "ip": ["*"]}
]
```

The new policy, live in Tailscale's JSON editor:

![New Tailscale policy in the JSON editor](../images/07-tailscale-policy-after.png)

- **Rule 1:** only the Pi can reach the VM's agent ports.
- **Rule 2:** my devices can still SSH to the Pi (and open Pi-hole's admin page) over Tailscale when I'm away from home.
- **Everything else is denied.** A device I add to the tailnet later can't reach anything I haven't allowed.

This only affects traffic **over Tailscale**. My Mac still reaches the VM through UTM at `WAZUH_VM_IP`, and home devices still use Pi-hole over the home network.

## 5. Prove it

**[Mac]** The Mac is now blocked from the agent port:

![Mac blocked](../images/07-mac-blocked.png)

…and from SSH to the VM over Tailscale:

![Mac SSH to the VM blocked](../images/07-mac-ssh-blocked.png)

**[Pi]** The Pi still gets through:

```bash
for p in 1514 1515; do timeout 3 bash -c "</dev/tcp/WAZUH_TS_IP/$p" && echo "$p open" || echo "$p blocked"; done
```

![Pi still allowed](../images/07-pi-allowed.png)

**[Mac]** SSH to the Pi over Tailscale still works:

![SSH to the Pi over Tailscale](../images/06-login-banner.png)

And monitoring wasn't broken: the agent is still active.

![Agent still active](../images/07-agent-still-active.png)

## Why keep the ufw rule?

It doesn't currently filter anything, but it documents the intent and takes effect if Tailscale's firewall integration is ever turned off. Two independent controls is **defense in depth**: if one is misconfigured, the other still stands.

## What I learned

- **Deploying and configuring a SIEM agent.** I installed a Wazuh agent on the Pi and wrote my own decoders and rules so Wazuh could understand Pi-hole's DNS logs.
- **Hardening an endpoint.** I removed software the Pi didn't need, locked down SSH and worked through a CIS benchmark, and I learned to verify a finding before "fixing" it.
- **Reading logs.** Most of my troubleshooting came down to reading output carefully, from `wazuh-logtest` results to `iptables` rules.
- **Writing and testing network rules.** I set up firewall rules with ufw and an access policy in Tailscale, and learned how DNS works across my network with Pi-hole. Testing those rules is how I discovered Tailscale was bypassing my firewall.
- **Using a VPN for secure remote access.** Tailscale lets me reach my lab from anywhere without opening anything to the internet, and the project made me much more comfortable with Bash and SSH.

[Next: Part 8 (Update): Troubleshooting a Pi outage →](08-troubleshooting-pi-outage.md) · [Back to overview](../README.md)
