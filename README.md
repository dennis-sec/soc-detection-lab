# SOC Detection Lab: Building and Testing a Detection Pipeline (pfSense, Suricata, Wazuh)

A home security-operations lab: network segmentation, custom IDS rules, and a Wazuh SIEM, then a full attack against a live target to measure what the monitoring actually catches and misses.

**Skills demonstrated:** network segmentation · firewall and egress filtering · IDS/IPS (Suricata) · SIEM engineering (Wazuh) · detection engineering and custom rules · log pipeline design (syslog-ng) · network penetration testing, recon to root · web exploitation and privilege escalation · MITRE ATT&CK mapping · defensive analysis and reporting.

**Jump to:** [Architecture](#how-its-laid-out) · [Build phases](#what-i-built-and-verified) · [The attack](#phase-11-the-detection-exercise) · [Reports](#reports) · [Limitations](#honest-limitations)

This started as a way to get hands-on with the things a course can't really teach: segmenting a network, writing IDS rules, wiring detections into a SIEM, breaking and fixing a VPN, and watching an attack light up (or slip past) my own monitoring in real time. It ended up as a working detection stack that I then attacked end to end, from first scan to root, and analysed from the defender's side.

Everything runs on a single Lenovo ThinkCentre M920s (i5-8500, 24 GB RAM) under Proxmox. The lab is walled off from my home network behind pfSense, watched by Suricata on two segments, filtered by Pi-hole, aggregated into a Wazuh SIEM, and reachable remotely over WireGuard. A deliberately vulnerable target sits on its own isolated segment, and I attack it from a separate Kali box.

> Private, isolated lab built for learning. No keys, tokens, or live configs are committed, just documentation, sanitised configs, screenshots and the reports. Internal `10.x` / `192.168.x` addresses are shown because they are private and help explain the topology.

## Why I built it

I wanted a realistic environment to practise both sides, defending a network and attacking it, and to actually *prove* things work instead of assuming they do. Every phase ends with a verification step: a scan that fires an alert, a ping that gets blocked, a DNS lookup that gets sinkholed, an exploit that trips a signature. The final phase is the point of the whole thing: a real intrusion, reconstructed from the sensors, to find out exactly where the monitoring succeeds and where it goes blind.

## How it's laid out

```mermaid
flowchart TD
  INT([Internet]) --> BT["BT Smart Hub 6<br/>192.168.1.254, home router"]
  BT -->|Powerline Ethernet| PVE["Proxmox host, Lenovo M920s<br/>192.168.1.50"]
  PVE --> PF["pfSense firewall VM<br/>WAN 192.168.1.181<br/>+ Suricata IDS (x2) · WireGuard VPN"]
  PF --> LAN["vmbr1, operator network<br/>10.10.10.0/24"]
  PF --> VULN["vmbr2, isolated target range<br/>10.10.20.0/24, no internet"]
  LAN --> KALI["Kali Linux<br/>attacker · 10.10.10.100"]
  LAN --> WAZUH["Wazuh SIEM<br/>manager + dashboard · 10.10.10.101"]
  LAN --> PIH["Pi-hole<br/>DNS filtering · 10.10.10.10"]
  VULN --> DC1["DC-1 (VulnHub)<br/>Drupal target · 10.10.20.100"]
  PHONE["Phone via cellular"] -.->|"WireGuard VPN 10.6.210.0/24"| PF
  PF -.->|"Suricata alerts + firewall logs<br/>via syslog-ng"| WAZUH
```

The home router hands off to pfSense's WAN, and pfSense firewalls and NATs the two internal segments (so the lab is effectively double-NAT). A block rule stops the operator network reaching my home network, confirmed by pinging an address on my home subnet from Kali and watching it fail 100% while internet access still worked. The target range (`vmbr2`) is sealed tighter still: it can reach only the attacker and the SIEM, with everything else (internet, home network, other lab hosts) blocked and logged.

## What's running

| Layer | Tech | Address |
|---|---|---|
| Hypervisor | Proxmox VE 9.1 (Debian 13) | 192.168.1.50 |
| Firewall / router / IDS / VPN | pfSense CE 2.8.1 + Suricata (x2) + WireGuard | 10.10.10.1 |
| SIEM | Wazuh (manager, indexer, dashboard) | 10.10.10.101 |
| DNS filtering | Pi-hole (Quad9 upstream) | 10.10.10.10 |
| Attacker | Kali Linux 2026.1 | 10.10.10.100 |
| Target (isolated) | DC-1 (VulnHub), Debian 7 / Drupal 7 | 10.10.20.100 |

## What I built (and verified)

Each phase below is a short summary with its key result. Full step-by-step writeups, including the troubleshooting, are in [`docs/`](docs/).

### Phase 1: Proxmox host
Installed Proxmox VE 9.1 as the hypervisor for the whole lab, with an XFCE desktop for local access. Hit the new deb822 repo format (disabling a repo needs `Enabled: false`, not commenting out components). Documented root auto-login as a deliberate convenience/security trade-off.
→ [Full writeup](docs/phase-01-proxmox.md)

### Phase 2: Network segmentation
Created `vmbr1` as the lab switch with a single authority for routing: pfSense owns all routing, NAT, DHCP and DNS, not Proxmox. The host gets one management address on the segment (gateway left blank, so it stays a host and not a router) to reach the SIEM.
→ [Full writeup](docs/phase-02-network-bridges.md)

### Phase 3: pfSense, Suricata & WireGuard (the core)
Stood up the perimeter: pfSense firewall with a lab-to-home block rule (verified: home unreachable, internet reachable); Suricata IDS with the ET Open ruleset plus my own custom rules (SID `1000001` fired on an nmap SYN scan); and WireGuard remote access, where I traced a live-vs-saved config sync bug with `wg show` / `ifconfig` / the filter log.
→ [Full writeup](docs/phase-03-pfsense-suricata-wireguard.md)

### Phase 4: Pi-hole DNS filtering
DNS filtering with a Quad9 upstream, and, more usefully, a central log of every domain the operator network resolves, for spotting C2-style callbacks. Verified: `doubleclick.net` → `0.0.0.0`, `google.com` resolves normally.
→ [Full writeup](docs/phase-04-pihole.md)

### Phase 5: Wazuh SIEM
Deployed Wazuh all-in-one (manager, indexer, dashboard) on its own VM. Captured the clean baseline of no agents and no data from any other machine, the "before" state that makes later detections demonstrably real.
→ [Full writeup](docs/phase-05-wazuh-siem.md)

### Phase 6: Kali attacker
The offensive workstation, confined to the lab: it reaches the internet through pfSense but never the home network. All attacks are launched from here against targets over the network.
→ [Full writeup](docs/phase-06-kali.md)

### Phase 7: The detection pipeline (Suricata + pfSense → Wazuh)
The core engineering phase: an agentless `syslog-ng` pipeline forwarding pfSense logs and Suricata's `eve.json` into Wazuh, plus a custom decoder and rule to parse the JSON pfSense nests in a syslog header. Mostly methodical debugging: six distinct faults isolated with `ss`, `tcpdump`, and `wazuh-logtest`. Notable outcome: Wazuh alerts when pfSense's log daemon shuts down or restarts (a dead log source looks identical to a quiet network), though a sender that fails silently still raises nothing.
→ [Full writeup](docs/phase-07-suricata-wazuh-pipeline.md)

### Phase 8: Isolated target range
Built a second, routed segment (`vmbr2`) for the vulnerable target, driven by a Phase 7 finding (same-segment traffic never crosses pfSense, so the IDS can't see it). Three firewall rules seal the target to exactly two destinations, the SIEM and the attacker, with everything else blocked and logged.
→ [Full writeup](docs/phase-08-target-range.md)

### Phase 9: Suricata on the target range
Added a second Suricata sensor for the new segment, since Suricata is per-interface and won't cover a network it isn't bound to. A test scan of the new gateway fired only the *LAN* sensor, because traffic addressed to pfSense itself never leaves through the target interface. Traffic to a real target crosses both interfaces, so both sensors see it.
→ [Full writeup](docs/phase-09-suricata-target-range.md)

### Phase 10: Deploying the target (DC-1)
Imported DC-1 (VulnHub, Drupal 7 / Debian 7) into Proxmox on conservative, widely supported hardware (i440fx, SATA, e1000), checksum-verified first. The first scan validated the whole chain end to end: it fired the custom and ET Open signatures on both sensors, which flowed into Wazuh with no extra configuration.
→ [Full writeup](docs/phase-10-target-deployment.md)

### Phase 11: The detection exercise
The capstone: a full attack on DC-1 (recon → Drupalgeddon2 / CVE-2018-7600 → `www-data` shell → credential access in `settings.php` → SUID `find` to root), with Suricata in alert-only mode, then reconstructed **purely from the sensors** to measure coverage.

- **Caught:** the reconnaissance fired my scan rule, and the exploitation tripped a signature that **named the exact CVE**.
- **Contained:** even with the attacker at root, the target's outbound attempts were **blocked and logged**, so containment held under the worst case.
- **The gaps:** the web enumeration and the Meterpreter reverse shell crossed the network without an alert, because pfSense's default Home Net counts every lab host as internal, so most ET rules cannot fire between them. Everything after the exploit (reading credentials, escalating to root) happened *on the host*, where a network IDS cannot see. Strong at the perimeter, weak once the attacker was in.

→ [Full writeup](docs/phase-11-detection-exercise.md)

The headline conclusion is the kind of thing the whole lab was built to produce: the sensors caught the exploit *crossing* the network, missed the traffic around it, and saw nothing of the attacker's actions *inside* the host. The single highest-value improvement would be host-based telemetry, and the quickest would be fixing Home Net.

## Reports

Three write-ups come out of the Phase 11 attack. The first is the attack from the attacker's side; the other two analyse it from the defender's side.

- **➡️ [DC-1 Penetration Test Report](reports/dc-1-pentest-report.md)**: the offensive write-up, covering recon, exploitation (Drupalgeddon2), credential access and privilege escalation to root, with each finding rated and a fix.
- **➡️ [Detection Coverage Assessment](reports/detection-coverage-assessment.md)**: the full attack chain mapped to MITRE ATT&CK, measuring what the monitoring stack detected and missed, with gap-driven recommendations.
- **➡️ [SOC Tier 1 Alert Triage Report](reports/tier1-soc-alert-report.md)**: a frontline-analyst triage and escalation write-up for the Drupalgeddon2 alert, covering the true/false-positive call, severity, IOCs and escalation to Tier 2.

## Honest limitations

- **Network-only visibility on the target.** There is no host agent on DC-1, which is the direct cause of the host-level blind spot documented in Phase 11. Wazuh 4.14 still ships a 32-bit agent for Debian 7 and later, so an agent with auditd is the planned fix. Plain syslog forwarding would not be enough, because Debian's default logs don't record programs being run or files being read.
- **The Proxmox host sits on my home network**, not behind pfSense. That is normal for a single-box lab, but I would move pfSense to its own hardware to gate the whole house.
- **Single-operator setup with root auto-login.** Proper auth hardening (2FA, `fail2ban`, a non-root admin, backups) is the next area of work.
- **Suricata runs on the firewall.** That puts it on the traffic path with no extra hardware, but it shares the firewall's CPU and memory (pfSense needed 4 GB once the second sensor was added), and its alerts arrive wrapped in syslog, which needed the custom decoder from Phase 7.

## Repo contents

- **[`docs/`](docs/)**: the full per-phase build writeups.
- **[`reports/`](reports/)**: the penetration test report and the two defensive write-ups (detection coverage and Tier 1 triage).
- **[`configs/`](configs/)**: the sanitised custom Suricata rules, firewall rules, and Wazuh custom decoder and rule.
- **[`screenshots/`](screenshots/)**: the evidence screenshots used in the phase writeups.
