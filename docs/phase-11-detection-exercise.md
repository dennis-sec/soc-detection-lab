# Phase 11: The Detection Exercise (Full Attack, Analysed From the Defender's Side)

## Objective

The capstone of the lab: carry out a complete attack against DC-1, start to finish, while the defensive stack watches, then reconstruct that attack **using only the sensors' output** to measure exactly what the monitoring catches and what it misses. The attack is a means to an end; the deliverable is the detection analysis.

Suricata was kept in **IDS (alert-only) mode** on purpose. The goal is to observe what the defences *see*; a sensor that silently dropped traffic mid-attack would prevent that observation. Both instances were confirmed in alert-only mode before starting.

## Two points of view, kept separate

The attack produces evidence for two different perspectives, and keeping them apart is what makes the analysis honest:

- The **attacker's** record is what was done: the commands, the exploit, the path to root.
- The **defender's** record is the reconstruction built only from Suricata, the firewall and the SIEM. A real defender has no access to the attacker's notes; they see only what their sensors captured and must infer the rest.

This phase is the **defender's** analysis. The reconstruction was built strictly from defensive telemetry, and the attacker's command log was deliberately not used as a source for it, because the value of a detection report depends on it being limited to what a defender would genuinely have. Only the coverage check at the end compares it with what the attack actually did, to find what the sensors missed.

## How the attack was carried out

The target was attacked over the network from Kali (`10.10.10.100`) with **no console access and no credentials**; access to the machine came entirely from exploitation. The kill chain:

1. **Reconnaissance**: a full port and service scan with nmap found the open ports, including SSH (22), Apache/Drupal 7 (80) and rpcbind (111).
2. **Web enumeration**: fingerprinted the site as Drupal 7 with WhatWeb, read its `robots.txt`, and brute-forced its directories with gobuster (4,615 requests, almost all 404 Not Found).
3. **Initial access**: exploited **Drupalgeddon2 (CVE-2018-7600)** with Metasploit. The exploit opened a Meterpreter session from DC-1 back to Kali on TCP port 4444, which gave a shell as the web-server user, `www-data`.
4. **Post-exploitation**: recovered database credentials stored in Drupal's `settings.php` and located flag files.
5. **Privilege escalation**: abused a **SUID root `find` binary** (which runs with its owner's privileges and can execute commands) to spawn a shell that retained root, confirmed by an effective UID of 0: full control of the host.
6. **Pivot test**: from the root shell, tested whether the box could reach the internet, to confirm the isolation held under worst-case conditions.

## What the defence detected

Reconstructed from the sensors, in order (all times UTC):

**Reconnaissance: detected.** At 14:49:01 the SYN scan fired the custom rule **SID 1000001**. Fourteen seconds later, nmap's own web requests during the service scan fired four scanner-signature alerts (**SID 2024364**, "ET SCAN Possible Nmap User-Agent Observed"). A defender would correctly conclude the target was being scanned with nmap. *(ATT&CK: T1595 Active Scanning; T1046 Network Service Discovery.)*

**Exploitation: detected, and precisely identified.** The highest-value alert of the run: at 15:27:06 and 15:27:12 the Drupalgeddon2 attempt fired **SID 2025534** ("ET WEB_SPECIFIC_APPS Drupalgeddon2 … CVE-2018-7600"), classified as *Attempted Administrator Privilege Gain*. The signature's title lists Drupal 8 versions and the registration form, but the rule itself looks for injected code in a request to the password reset form (`user/password`), which is the route this attack used against Drupal 7. The alert named the **exact CVE against the exact application**, so a defender would know not merely that an attack occurred, but precisely which exploit was in use. *(ATT&CK: T1190 Exploit Public-Facing Application.)*

**On both sensors.** Every one of these alerts fired twice, once on the LAN sensor and once on the VULNHUB sensor, because traffic from Kali to DC-1 crosses both interfaces. In Wazuh each appears twice, with `in_iface` `vtnet1` and `vtnet2`.

**Containment: held, but gave the defender little to see.** The target segment's last firewall rule blocks and logs everything except traffic to Kali and Wazuh, so nothing from DC-1 could reach the internet: no exfiltration and no command and control over the internet, **even with the attacker holding root**. My connectivity test from the root shell (step 6) was stopped by this rule, so the isolation designed in Phase 8 held under the worst case. As a detection signal, though, it gave the defender very little:

- Wazuh does not alert on single firewall drops (its built-in rule for one, 87701, is set not to), so the blocks never appeared as alerts in the SIEM.
- pfSense's own firewall log from that day has since rotated, so the entries for my test no longer exist.
- The blocked entries that do survive, in the screenshot below, are DC-1's DNS lookups to `1.1.1.1` and `9.9.9.9` at 08:29 UTC, six hours before the attack began. Those are the resolvers pfSense's DHCP server gives this segment, so DC-1 makes these lookups on its own, attack or no attack. A blocked lookup from this host is not by itself a sign of compromise.

*(ATT&CK: T1016.001 Internet Connection Discovery, denied by policy.)*

## The critical gap: what the defence could not see

After the exploitation alert the sensors raised nothing more, and that is precisely when the most damaging activity happened. The misses fall into two groups.

**Traffic that crossed the network but raised no alert: a tuning gap.** The Meterpreter reverse shell from DC-1 to Kali on port 4444 carried every later command, and both sensors could see it. Before the exploit, WhatWeb's fingerprinting and gobuster's 4,615 requests crossed the network too. None of it alerted. The main reason is Home Net (Phase 9): pfSense's default counts both Kali and DC-1 as "home", so ET rules that need one side to be external cannot fire between them. On the LAN sensor that covers about 20,700 of the 35,000 enabled rules, including every Meterpreter rule and the rule for WhatWeb's default user agent (SID 2010960). The Drupalgeddon2 rule fired only because it accepts any source. Nothing in the ruleset looks for gobuster or for a burst of 404 errors, and with EVE set to alerts only, traffic that matched no rule left no record in the SIEM.

**Actions inside the host: a true blind spot.** Reading files, running local binaries and abusing a SUID program to gain root are **entirely host-resident** actions. The commands travelled over the reverse shell, but the actions themselves leave no network evidence, so a network IDS cannot see them however it is tuned.

The consequence, stated plainly: the defence saw the attacker **arrive**, but was blind to the attacker **taking full control** afterwards. In a real incident, the defender would know a break-in was attempted, but would hold no record of the reverse shell, the credential theft or the privilege escalation. *(ATT&CK techniques that occurred but were NOT detected: T1592.002 Gather Victim Host Information: Software; T1595.003 Wordlist Scanning; T1095 Non-Application Layer Protocol; T1059.004 Unix Shell; T1552.001 Credentials In Files; T1548.001 Setuid and Setgid.)*

## Detection coverage, stage by stage

- **Reconnaissance** (T1595 / T1046): detected, both sensors.
- **CMS fingerprint, WhatWeb** (T1592.002): not detected. A matching ET rule is enabled but cannot fire between lab hosts.
- **Directory brute force, gobuster** (T1595.003): not detected. No rule looks for it.
- **Exploitation / RCE** (T1190): detected, with the CVE identified, both sensors.
- **Reverse shell to Kali** (T1095): not detected, although it crossed the network.
- **Command execution** (T1059.004): not detected (host-resident).
- **Credential access** (T1552.001): not detected (host-resident).
- **Privilege escalation** (T1548.001): not detected (host-resident).
- **Attempted egress** (T1016.001): blocked and logged by pfSense; no alert in Wazuh.

The pattern is consistent: **strong on the exploit and at the perimeter, weak on everything after the foothold.**

## Sensor placement, confirmed live

This run corrected what I first expected in Phase 9. Every attack alert fired on **both** sensors, because traffic from Kali to DC-1 is routed through pfSense: it enters on LAN and leaves on VULNHUB, and the replies come back the same way, so each sensor sees the whole exchange. What the target sensor adds is traffic that never touches LAN: DC-1's traffic to pfSense itself, the escape attempts the firewall drops as they arrive on VULNHUB, and anything reaching the target over the WireGuard VPN.

## Key recommendations

- **Deploy host-based telemetry on protected assets**: the single highest-value improvement. A Wazuh agent with auditd rules that log every program run and every read of `settings.php` would have surfaced the command execution, credential access and privilege escalation the network missed entirely. Debian 7 is not a blocker: Wazuh 4.14 still ships a 32-bit agent for Debian 7 and later. Plain syslog forwarding would not be enough, because nothing in Debian's default logs records a file being read or `find` being run.
- **Fix Home Net on both sensors**, so the attacker's machine counts as external (or add it to External Net) and the ET rules can fire between lab hosts, then re-run the attack to measure the difference.
- **Improve web reconnaissance detection**: directory brute-forcing was silent. A rule that counts 404 responses to one client, and sending Suricata's HTTP events to Wazuh, would raise the cost of quiet enumeration.
- **Alert on blocked egress from the target segment**: single drops never alert today. A rule for them should look past DC-1's routine DNS lookups and flag anything else, especially right after an exploit alert.
- **Evaluate inline prevention (IPS)** for high-confidence signatures like the Drupalgeddon2 rule, which was detected but not blocked in this alert-only run. pfSense's simpler Legacy blocking mode would not help here: it never blocks addresses on its pass list, and the default pass list contains every lab subnet.

## End state and conclusion

A full attack was carried out and analysed purely from the defender's point of view. The stack detected the reconnaissance on both sensors, identified the exploitation by CVE, and kept the compromised host off the internet. It missed the web enumeration and the reverse shell, which crossed the network without an alert, and it was blind to all on-host activity after the break-in. The headline conclusion is the kind of finding the entire lab was built to produce: **the sensors caught the exploit crossing the network, missed the traffic around it, and saw nothing inside the host.** Host-based monitoring is the primary improvement, and fixing Home Net is the quickest.

## Full reports

This attack is analysed in two write-ups from the defender's side:

- **➡️ [Detection Coverage Assessment](../reports/detection-coverage-assessment.md)**: the complete analysis, with the attack-path summary, full timeline, stage-by-stage MITRE ATT&CK mapping and detailed recommendations.
- **➡️ [SOC Tier 1 Alert Triage Report](../reports/tier1-soc-alert-report.md)**: a frontline-analyst triage and escalation write-up for the Drupalgeddon2 alert, covering the true/false-positive call, severity, IOCs and escalation to Tier 2.

## Real-world relevance

This is the core work of a SOC analyst: reconstructing an intrusion from telemetry alone, mapping it to MITRE ATT&CK, and articulating the coverage gaps and the improvements that would close them. The central finding, that network monitoring is blind to host-resident post-exploitation, is one of the most important and commonly cited limitations in real-world detection, and demonstrating it with evidence from a live attack is exactly what the lab set out to prove. The run also showed how a single default setting, Home Net, can quietly switch off most of a ruleset.

## Evidence

![VULNHUB sensor alerts from the attack on DC-1](../screenshots/phase11-suricata-attack-detection.png)

*The VULNHUB sensor's alerts from the attack on 29 July (UTC): SID 1000001 at 14:49:01, four SID 2024364 at 14:49:15 to 14:49:16, and SID 2025534 naming CVE-2018-7600 at 15:27:06 and 15:27:12. The LAN sensor logged the same alerts.*

![pfSense firewall log showing DC-1's blocked DNS lookups](../screenshots/phase11-firewall-blocked-egress.png)

*The VULNHUB block rule dropping DC-1's DNS lookups to `1.1.1.1` and `9.9.9.9`. These entries are from 08:29 UTC on the day of the attack, six hours before it began. The other rows are routine multicast from the home router, dropped on WAN.*
