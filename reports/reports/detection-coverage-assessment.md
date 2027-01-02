# Detection Coverage Assessment: DC-1 Attack Chain

> Controlled detection exercise. I attacked my own deliberately vulnerable target on an isolated lab network to measure what the monitoring stack detects and misses. The timeline below uses only what the defensive sensors recorded. The coverage tables compare that with what the attack actually did, taken from my attack notes and, afterwards, from DC-1's own web server log, which the defence did not have.

## Attack Path Summary

| Stage | Technique | ATT&CK ID | Detected? |
|---|---|---|---|
| Reconnaissance: port and service scan (nmap) | Active Scanning / Network Service Discovery | T1595 / T1046 | Yes (Suricata, both sensors) |
| Web enumeration: CMS fingerprint (WhatWeb) | Gather Victim Host Information: Software | T1592.002 | No |
| Web enumeration: directory brute force (gobuster) | Active Scanning: Wordlist Scanning | T1595.003 | No |
| Initial access: Drupalgeddon2 RCE | Exploit Public-Facing Application | T1190 | Yes (CVE named, both sensors) |
| Command and control: Meterpreter reverse shell to Kali (TCP 4444) | Non-Application Layer Protocol | T1095 | No (crossed the network, no alert) |
| Execution: shell commands on the target | Command and Scripting Interpreter: Unix Shell | T1059.004 | No (host-resident) |
| Credential access: database password in `settings.php` | Unsecured Credentials: Credentials In Files | T1552.001 | No (host-resident) |
| Privilege escalation: SUID `find` to root | Abuse Elevation Control Mechanism: Setuid and Setgid | T1548.001 | No (host-resident) |
| Attempted egress: my internet connectivity test from the root shell | System Network Configuration Discovery: Internet Connection Discovery | T1016.001 | Blocked + logged by pfSense, no SIEM alert |

## Executive Summary

On 29 July 2026, network monitoring detected a multi-stage attack against a lab web server at `10.10.20.100` (DC-1), originating from `10.10.10.100`. Using only network telemetry (Suricata IDS alerts in Wazuh, and pfSense's own firewall log), the defence detected the attacker's port scan and the exploitation of the web application, and contained the compromised host's attempts to reach the internet.

It missed everything else. The web enumeration raised no alerts. The Meterpreter reverse shell that carried the rest of the attack crossed the network without an alert. The command execution, credential access and privilege escalation happened on the host, where a network sensor cannot see. The attack ended in full root compromise of the target: detected at the point of entry, unseen once inside.

The central finding is a **visibility gap with two parts**: a tuning gap, where attack traffic crossed the network but matched no rule that could fire, and a host gap, where actions inside the host leave no network evidence at all.

## Environment and Detection Sources

The target was DC-1, an Apache and Drupal 7.24 web server at `10.10.20.100` on an isolated segment. The attacker operated from `10.10.10.100` on the operator network.

Detection sources available to the defender were Suricata IDS in alert-only mode on two interfaces (LAN and VULNHUB), pfSense firewall logs, and the Wazuh SIEM aggregating both via syslog. Five settings shaped what could be seen:

- **No host-based telemetry.** There was no endpoint agent on the target. This limitation shapes the entire report.
- **Home Net covered the whole lab.** Both sensors used pfSense's default Home Net, which includes every lab subnet, so the attacker and the target both counted as "home". The gap section explains why that matters.
- **Suricata's EVE log was set to alerts only.** EVE is the feed Wazuh reads, so traffic that matched no rule left no record in the SIEM. The LAN sensor's separate HTTP log on pfSense did record web requests, but that log is not forwarded to Wazuh.
- **Allowed traffic from the target was not logged.** On the target segment only the final block rule logs. The rule that lets the target reach Kali does not, so allowed connections such as the reverse shell left no firewall record.
- **A single firewall drop did not alert.** pfSense forwards its firewall log to Wazuh, but Wazuh's built-in rule for one dropped packet (87701) is set not to alert. Only a burst of drops from one source (18 within 45 seconds) raises an alert (87702).

## Timeline of Detected Activity

Reconstructed solely from defensive telemetry, in the order a defender would have seen it. All times are UTC, the time zone pfSense and Wazuh log in. Every Suricata alert below fired on both sensors, LAN and VULNHUB, because the traffic crossed both interfaces.

- **08:29 to 08:30, before the attack: blocked DNS.** pfSense's firewall blocked and logged DNS lookups from `10.10.20.100` to `1.1.1.1:53` and `9.9.9.9:53` on the VULNHUB interface. This was more than six hours before the first attack alert, so it is the box's own background traffic, not the attacker's. It shows what blocked egress from this host normally looks like.
- **14:49:01, reconnaissance (port scan).** A TCP SYN scan from `10.10.10.100` fired the custom rule SID `1000001` ("LOCAL Nmap SYN Scan Detected").
- **14:49:15 to 14:49:16, reconnaissance (web probing).** Four SID `2024364` alerts ("ET SCAN Possible Nmap User-Agent Observed") against port 80. The requests carried nmap's own user agent, so this was nmap probing the web server as part of its service scan.
- **14:49 to 15:27, no alerts** for 38 minutes.
- **15:27:06 and 15:27:12, exploitation.** Two SID `2025534` alerts ("ET WEB_SPECIFIC_APPS Drupalgeddon2 … RCE, CVE-2018-7600"), classified as *Attempted Administrator Privilege Gain*, indicated an attempted remote code execution against Drupal.
- **After 15:27, no further alerts.** The blind spot (see below). No firewall record from after the exploit survives: pfSense's firewall log from that day has since rotated, and Wazuh kept no single drops.

## What the Defence Detected

**Reconnaissance** was caught cleanly. The port scan tripped a custom rule immediately, and nmap's web probes during the service scan set off scanner-signature alerts. A defender would correctly conclude the target was being scanned with nmap. *(MITRE ATT&CK: T1595 Active Scanning; T1046 Network Service Discovery.)*

**Exploitation** was the highest-value detection. The Drupalgeddon2 attempt fired a signature that named the exact CVE (2018-7600) and classed it as an attempted administrator-privilege gain. The signature's title lists Drupal 8 versions and the registration form, but the rule itself looks for a request to the password reset form (`user/password`) carrying injected code, which is the route this attack used against Drupal 7. The defender would know not merely that an attack occurred, but which exploit was used against which application: a high-confidence alert. *(MITRE ATT&CK: T1190 Exploit Public-Facing Application.)*

**Containment** held. The segment's last firewall rule blocks and logs everything except traffic to Kali and Wazuh, so nothing from DC-1 reached the internet: no exfiltration and no command and control over the internet, even with the attacker holding root. My connectivity test from the root shell was stopped by this rule. As a detection signal, though, it gave the defender little. `1.1.1.1` and `9.9.9.9` are the resolvers pfSense's DHCP server gives this segment, and the firewall log shows DC-1's own lookups to them being blocked at 08:29, hours before the attack, so a blocked lookup from this host is not by itself a sign of compromise. Single drops never became alerts in Wazuh, and the firewall log from after the exploit has since rotated, so the test left no record that a defender working from the SIEM could have used. *(MITRE ATT&CK: T1016.001 Internet Connection Discovery, denied by policy.)*

## The Critical Gap: What the Defence Missed

After the exploitation alert at 15:27 the sensors raised nothing more, yet this was the window of the most severe activity. From the alerts alone, the defender can infer, but did not observe, that the attacker ran commands on the host, accessed stored credentials and escalated to root. The misses fall into two groups.

**Traffic that crossed the network but raised no alert: a tuning gap.**

- The exploit opened a Meterpreter reverse shell from DC-1 back to Kali on TCP port 4444, and every later command travelled over it. Both sensors could see this traffic.
- Before the exploit, WhatWeb fingerprinted the site, and between about 14:51 and 14:56 gobuster sent 4,615 directory-guessing requests, 4,559 of which came back as 404 Not Found. The LAN sensor's HTTP log recorded them, but nothing alerted.

Three settings explain the silence:

1. **Home Net and External Net.** pfSense's default External Net is everything outside Home Net, and Home Net covers every lab subnet. Kali and DC-1 are therefore both "home", and ET rules that need one side to be external cannot fire between them. When I checked the configuration afterwards, that applied to about 20,700 of the 35,000 enabled rules on the LAN sensor. They include every Metasploit Meterpreter rule, and the rule for WhatWeb's default user agent (SID `2010960`), which is the user agent this scan used. The Drupalgeddon2 rule fired only because it accepts any source.
2. **No rule for gobuster or for a burst of 404 errors.** Nothing in the ruleset looks for gobuster's user agent or for one client collecting hundreds of 404 responses.
3. **No record without an alert.** With EVE set to alerts only and the allow rule to Kali not logging, a connection that matches no rule leaves nothing in the SIEM.

**Actions inside the host: a true blind spot.** Reading `settings.php`, running local binaries and abusing a SUID program to gain root happen entirely on the host. The commands travelled over the reverse shell, but the actions themselves leave no network evidence, so a network IDS cannot detect them however it is tuned.

The consequence is stark: the defence saw the attacker arrive, but was blind to the attacker taking full control afterwards. In a real incident the defender would know a break-in was attempted, but would have no record of the reverse shell, the credential theft or the privilege escalation. *(MITRE techniques that occurred but were NOT detected: T1592.002; T1595.003; T1095; T1059.004; T1552.001; T1548.001.)*

## Detection Coverage Summary

- **Reconnaissance** (T1595 / T1046): detected, both sensors.
- **CMS fingerprint, WhatWeb** (T1592.002): not detected. A matching ET rule is enabled but cannot fire between lab hosts.
- **Directory brute force, gobuster** (T1595.003): not detected. The requests were recorded in the LAN sensor's HTTP log, which is not sent to Wazuh.
- **Exploitation / RCE** (T1190): detected, with the CVE identified, both sensors.
- **Command and control, Meterpreter reverse shell** (T1095): not detected, although it crossed the network.
- **Command execution** (T1059.004): not detected (host-resident).
- **Credential access** (T1552.001): not detected (host-resident).
- **Privilege escalation** (T1548.001): not detected (host-resident).
- **Attempted egress** (T1016.001): blocked and logged by pfSense on VULNHUB; no alert in Wazuh.

The pattern is consistent: strong on the exploit and at the perimeter, weak on everything the attacker did once they had a foothold.

## Recommendations

**Deploy host-based telemetry on protected assets.** This is the highest-value improvement. A host agent, with auditd rules that log every program run and every read of `settings.php`, would have surfaced the command execution, credential access and privilege escalation that the network missed entirely. Debian 7 is not a blocker: Wazuh 4.14 still ships a 32-bit agent package for Debian 7 and later. Plain syslog forwarding would not be enough, because nothing in Debian's default logs records a file being read or `find` being run.

**Fix Home Net on both sensors.** Give the sensors a Home Net that leaves out the attacker's machine, or an External Net that includes it, so ET rules can fire on traffic between lab hosts. Then re-run the attack to measure the difference.

**Improve web reconnaissance detection.** gobuster's 4,615 requests, almost all 404s, raised nothing. A rule that counts 404 responses to a single client, and sending Suricata's HTTP events to Wazuh, would catch this kind of quiet enumeration.

**Alert on blocked egress from the target segment.** Blocked traffic from the target reaches Wazuh but never alerts, because single drops are set not to. An explicit rule would fix that. DC-1's own DNS lookups are blocked too, so the rule should look past those and flag anything else, especially right after an exploit alert.

**Evaluate inline prevention (IPS).** The exploit was detected but not blocked, because Suricata ran in alert-only mode. Inline blocking for high-confidence signatures such as the Drupalgeddon2 rule would move the stack from detection towards prevention. pfSense's simpler Legacy blocking mode would not help here: it never blocks addresses on its pass list, and the default pass list contains every lab subnet.

**Enrich alerts with ATT&CK mapping** in the SIEM so techniques classify automatically and speed up triage.

## Conclusion

The defensive stack performed well at the point of attack: it detected the port scan, identified the exploitation by CVE on both sensors, and contained the host's outbound communication. It has two weaknesses. Tuning: the web enumeration and the reverse shell crossed the network without an alert. Host visibility: the escalation to root left no network evidence. The perimeter caught the attacker coming in and kept the compromised host off the internet, but saw nothing of what the attacker did inside. Fixing Home Net would give the network sensors a chance at the reverse shell. Adding host-based monitoring is the primary recommendation and would turn this from a partially observed intrusion into a fully observed one.
