# SOC-PhishingAnalysis

A self-built, end-to-end SOC analyst lab simulating a full phishing attack chain — from initial phishing email through credential theft, account misuse, and data exfiltration — investigated using a real SIEM/SOAR stack.

Acting as a SOC Analyst, Attacker and the Victim on VMware Workstation Pro.

**Status: In Progress** (Day 1 of 4)

## Why this lab

Built as hands-on preparation for SOC Analyst / Cloud Security Analyst roles, reverse-engineered from the actual components a phishing investigation requires: headers, authentication protocols, URL/domain artifacts, attachments, body content, MIME encoding, infrastructure, campaign context, and triage/response — all backed by real IOCs generated inside the lab itself, not hypothetical examples.

## Architecture

4 VMs on an isolated VMware network (VMnet2, Host-only), with pfSense routing between it and the internet:

| VM | Role | Tools |
|---|---|---|
| pfSense | Firewall / Router / DHCP / DNS / IDS-IPS | pfSense CE/Plus, Suricata |
| SOC Stack | SIEM / SOAR | Wazuh (manager + indexer + dashboard), Shuffle |
| Victim | Target workstation | Windows, Sysmon, Wazuh agent, Thunderbird |
| Attacker | Threat actor | Kali Linux, GoPhish, Postfix/Dovecot |

## Planned attack chain

1. Attacker crafts and sends a phishing email with deliberate red flags (lookalike domain, display-name mismatch, mismatched link text, tracking pixel)
2. Victim opens the email, clicks the link, submits credentials to a fake landing page
3. Attacker reuses captured credentials to log in (identity-security stage)
4. Attacker exfiltrates a dummy sensitive file from the victim (data-security stage)
5. Full SOC investigation of the incident, backed by IOCs and mapped to MITRE ATT&CK

## MITRE ATT&CK mapping

This lab is one connected incident spanning 4 techniques across 4 tactics, rather than one isolated technique:

| Tactic | Technique | ID |
|---|---|---|
| Initial Access | Phishing: Spearphishing Link | T1566.002 |
| Credential Access | Credentials captured via fake landing page | — |
| Lateral Movement / Identity | Valid Accounts | T1078 |
| Exfiltration | Exfiltration Over C2 Channel | T1041 |

(Full evidence per technique goes in the incident report at Phase 9 — see [REPORT_TEMPLATE.md](REPORT_TEMPLATE.md).)

A second, complementary lab is planned separately: a breadth-style lab picking 2-3 MITRE tactics (Credential Access, Execution, Persistence) and detecting several individual techniques under each, rather than one chained incident. That lab will live in its own repo.

## Progress

- [x] **VM 1 — pfSense**: firewall/router built, WAN (DHCP from home network) and LAN (192.168.3.1/24, DHCP range .100-.199) configured and verified
- [x] **VM 2 — SOC Stack**: Wazuh (manager, indexer, dashboard) and Shuffle (SOAR, via Docker) installed and confirmed working
- [ ] VM 3 — Victim (Sysmon, Wazuh agent, Thunderbird)
- [ ] VM 4 — Attacker (GoPhish, mail server)
- [ ] Campaign build and launch
- [ ] Victim/attacker kill-chain execution
- [ ] Full SOC analyst investigation
- [ ] Writeup

## Documentation

- [CONFIGURATION.md](CONFIGURATION.md) — full VM specs and network configuration
- [COMMANDS.md](COMMANDS.md) — actual commands run, by VM/phase
- [REPORT_TEMPLATE.md](REPORT_TEMPLATE.md) — incident report template, to be filled in at Phase 9
- [screenshots/](screenshots) — build screenshots (VM 1 and VM 2)

## Troubleshooting log

- **DNS resolution failure after LAN reconfiguration**: VM could reach the internet by IP but not resolve domain names. Diagnosed by testing in layers (ping gateway → ping external IP → test DNS directly) — traced to pfSense's DNS resolver needing time to restart after LAN IP changes, resolved on its own once confirmed.
- **Port conflict (9200) between Wazuh and Shuffle**: both use OpenSearch internally and defaulted to the same host port. Fixed by remapping Shuffle's OpenSearch to port 9201 in its docker-compose.yml.
