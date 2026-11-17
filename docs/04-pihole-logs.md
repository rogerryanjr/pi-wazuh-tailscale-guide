# Part 4: Pi-hole DNS logs in the SIEM

[← Part 3](03-tailscale-and-agent.md) · [Overview](../README.md) · [Next: Fix vulnerabilities →](05-vulnerability-remediation.md)

**Goal:** every DNS lookup on the network becomes a searchable Wazuh event that records which device asked for which domain, and every blocked domain is flagged.

Wazuh doesn't understand Pi-hole's log format out of the box, so this part writes a custom **decoder** (pulls fields out of each line) and custom **rules** (decide what's shown and how important it is).

## 1. Send the log to Wazuh  **[Pi]**

```bash
sudo nano /var/ossec/etc/ossec.conf
```

Just above the final `</ossec_config>` line, add:

```xml
<localfile>
  <log_format>syslog</log_format>
  <location>/var/log/pihole/pihole.log</location>
</localfile>
```

Save (**Ctrl+O**, **Enter**, **Ctrl+X**) and restart the agent:

```bash
sudo systemctl restart wazuh-agent
sudo grep -i "pihole.log" /var/ossec/logs/ossec.log | tail -n 1
```

![Agent reading the Pi-hole log](../images/04-logcollector.png)

## 2. Look at the raw log  **[Pi]**

```bash
sudo tail -n 15 /var/log/pihole/pihole.log
```

![Raw Pi-hole log](../images/04-pihole-raw-log.png)

| Line type | Example | Worth keeping? |
| --- | --- | --- |
| Query | `query[A] static.doubleclick.net from DEVICE_IP` | **Yes**: which device asked for what |
| Blocked | `gravity blocked static.doubleclick.net is 0.0.0.0` | **Yes**: an ad or tracker was stopped |
| Blocked, duplicate | `gravity blocked static.doubleclick.net is NODATA` | No: same block, another record type |
| Reply / cached / forwarded | `reply ssl.gstatic.com is NODATA` | No: mostly noise |

## 3. See why Wazuh ignores it  **[VM]**

`wazuh-logtest` shows exactly how Wazuh processes a line:

```bash
sudo /var/ossec/bin/wazuh-logtest
```

Paste a log line and press Enter.

![No decoder matched](../images/04-logtest-no-decoder.png)

Two problems:

- **Phase 1:** Pi-hole's lines have no hostname, so Wazuh reads `dnsmasq[1275]:` as the hostname.
- **Phase 2:** no built-in decoder recognizes the rest, so the event is dropped before any rule sees it.

## 4. Write the decoders  **[VM]**

```bash
sudo nano /var/ossec/etc/decoders/local_decoder.xml
```

Add at the bottom, below the example decoder:

```xml
<!-- Pi-hole (dnsmasq) DNS logs -->
<decoder name="pihole-query">
  <prematch type="pcre2">query\[[A-Z0-9]+\] \S+ from </prematch>
  <regex type="pcre2">query\[(\w+)\] (\S+) from (\S+)</regex>
  <order>query_type,domain,srcip</order>
</decoder>

<decoder name="pihole-blocked">
  <prematch type="pcre2">(?:gravity|regex|exactly) blocked </prematch>
  <regex type="pcre2">(\w+) blocked (?:\(CNAME\) )?(\S+) is (\S+)</regex>
  <order>blocklist,domain,answer</order>
</decoder>
```

**What went wrong first:** I started with one parent decoder and two child decoders. Query lines worked, but blocked lines matched the parent and extracted nothing, because Wazuh tried the first child, it didn't fit, and the second child never ran. Two independent decoders fixed it.

## 5. Write the rules  **[VM]**

```bash
sudo nano /var/ossec/etc/rules/local_rules.xml
```

Add at the bottom, after the last `</group>`:

```xml
<group name="pihole,dns,">
  <rule id="100101" level="3">
    <decoded_as>pihole-query</decoded_as>
    <description>Pi-hole: $(srcip) queried $(domain) ($(query_type))</description>
  </rule>

  <rule id="100102" level="5">
    <decoded_as>pihole-blocked</decoded_as>
    <description>Pi-hole blocked $(domain) ($(blocklist))</description>
  </rule>

  <rule id="100103" level="0">
    <if_sid>100102</if_sid>
    <field name="answer" type="pcre2">^NODATA$</field>
    <description>Pi-hole duplicate block (NODATA) - ignored</description>
  </rule>
</group>
```

| Rule | Level | Purpose |
| --- | --- | --- |
| 100101 | 3 | Log every lookup with the device and domain |
| 100102 | 5 | Flag blocked domains |
| 100103 | 0 | Hide the duplicate `NODATA` block line |

Both files are also in [`configs/`](../configs/).

## 6. Test  **[VM]**

```bash
sudo systemctl restart wazuh-manager
sudo /var/ossec/bin/wazuh-logtest
```

A query line now decodes into `domain`, `query_type` and `srcip`, and fires rule 100101:

![Query line decoded](../images/04-logtest-query.png)

A blocked line (including the optional `(CNAME)` marker) fires rule 100102:

![Blocked line decoded](../images/04-logtest-blocked.png)

If the manager won't restart, there's a typo in one of the XML files.

## 7. Find the events in the dashboard  **[Mac]**

**Threat Hunting → Events**, search:

```
rule.groups:pihole
```

![DNS events in Threat Hunting](../images/04-threat-hunting.png)

Over 38,000 DNS events arrived in the first few hours. To see only blocked domains, search `rule.id:100102`:

![A blocked event](../images/04-blocked-event.png)

This one is a Samsung smart TV trying to reach `log-ingestion.samsungacr.com`, its viewing-tracking service.

**If it fails:** my first search showed nothing. Leftover filters from another dashboard view were still applied, and one required a MITRE technique, which DNS events don't have. Remove every filter chip under the search bar.

**Tuning:** logging every lookup at level 3 adds up. If it gets noisy, set rule 100101 to `level="0"` to keep only the blocked domains visible. I did this later; [`configs/local_rules.xml`](../configs/local_rules.xml) now has it at level 0 (found when moving servers in Part 9).

[Next: Fix vulnerabilities →](05-vulnerability-remediation.md)
