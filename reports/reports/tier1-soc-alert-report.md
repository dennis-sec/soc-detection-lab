# SOC Tier 1 Alert Triage Report: Drupalgeddon2 Exploitation Attempt

**Analyst tier:** Tier 1 (alert triage and escalation)
**Report type:** Alert triage / escalation
**Date of analysis:** 29 July 2026
**Status:** Escalated to Tier 2

> Note: this is a simulated-incident report from a controlled home lab. I generated the attack against my own isolated, deliberately vulnerable target to produce realistic telemetry. The report is written strictly from a Tier 1 analyst's viewpoint: triaging the alert using only what the monitoring stack surfaced, then escalating. No response actions (containment, eradication, recovery) were performed; those are Tier 2/3 responsibilities and are flagged for escalation below. All times are UTC.

## 1. Alert Summary

A high-priority Suricata IDS alert fired in the Wazuh SIEM indicating an attempted remote code execution against an internal web server.

- **Alert source:** Suricata IDS on pfSense, forwarded to Wazuh. It fired on both sensors (LAN and VULNHUB), because the traffic crossed both interfaces.
- **Signature:** `ET WEB_SPECIFIC_APPS Drupalgeddon2 <8.3.9 <8.4.6 <8.5.1 RCE Through Registration Form (CVE-2018-7600)`
- **Signature ID (SID):** `2025534`
- **Alert classification:** Attempted Administrator Privilege Gain
- **Alert time:** 29 July 2026, 15:27:06 and 15:27:12 UTC (two alerts)
- **Source IP:** `10.10.10.100`
- **Destination IP:** `10.10.20.100` (Apache / Drupal 7 web server)
- **Destination port:** 80 (HTTP)
- **Protocol:** TCP

## 2. Triage: True Positive or False Positive?

**Assessment: TRUE POSITIVE (high confidence).**

Reasoning from the available telemetry:

- The signature is **exploit-specific**, not a generic anomaly. It matches the request pattern of a known, named vulnerability (Drupalgeddon2, CVE-2018-7600), not benign traffic that merely looks unusual.
- The **destination is a Drupal 7 web server**, and CVE-2018-7600 affects Drupal 7 before 7.58 as well as Drupal 8. The signature's title lists only the Drupal 8 versions and the registration form, but the rule itself looks for a POST to the password reset form (`user/password`) carrying injected code such as `#post_render`, which is how the attack is delivered against Drupal 7. The alert is contextually consistent, not a mismatched signature.
- The exploitation alert was **preceded by reconnaissance** from the same source IP (see Investigation), which fits a real attack sequence (scan, identify, exploit) rather than isolated noise.
- The alert classification ("Attempted Administrator Privilege Gain") and the HTTP-to-port-80 delivery align with how this exploit is actually delivered.

There is no indication this is a scanner false positive or benign application behaviour.

## 3. Investigation Summary

Reviewing surrounding events in the SIEM from source `10.10.10.100`:

- **Prior reconnaissance (same source):** At 14:49:01, a TCP SYN port scan from `10.10.10.100` fired the custom rule `SID 1000001` ("LOCAL Nmap SYN Scan Detected"). Fourteen seconds later, four `SID 2024364` alerts ("ET SCAN Possible Nmap User-Agent Observed") hit port 80. That is nmap's scripts probing the web service during a service scan: the attacker was identifying services before exploiting one.
- **The exploitation alert itself (15:27):** the Drupalgeddon2 signature (`SID 2025534`) fired against the Drupal server on port 80.
- **Post-exploitation activity on the host:** **not visible from available telemetry.** There is no endpoint agent on the target, so any commands executed, files accessed, or privilege changes on the host would not appear in the SIEM. The network gives no answer either. A successful Metasploit exploit usually opens a connection back to the attacker, and this segment's firewall policy lets the target connect to `10.10.10.100` without logging it, so a callback would leave no trace in the SIEM. This is a known visibility limitation and is the basis for the escalation below.
- **Blocked outbound traffic from the target:** nothing in the SIEM, because Wazuh does not alert on single firewall drops. pfSense's own firewall log does show the target's DNS lookups to `1.1.1.1:53` and `9.9.9.9:53` being blocked, but the entries on record are from 08:29, more than six hours before the first alert. These are the resolvers pfSense's DHCP server gives this segment, so the lookups are the box's normal background traffic and say nothing about whether the exploit succeeded.

## 4. Indicators of Compromise (IOCs)

- **Source IP:** `10.10.10.100` (origin of scan and exploit)
- **Targeted host:** `10.10.20.100` (Drupal 7 web server)
- **Vulnerability exploited:** CVE-2018-7600 (Drupalgeddon2)
- **Firing signatures:** SID `2025534` (exploit), SID `1000001` (recon scan), SID `2024364` (nmap web probes)

## 5. Severity and Priority Assessment

**Severity: HIGH.**

Justification:
- The alert is an **attempted remote code execution** against a server, a critical exploit class, not low-level noise.
- It is a **confirmed-vulnerable target** (Drupal 7, in the affected version range for CVE-2018-7600), so successful exploitation is plausible, not theoretical.
- **Nothing in the telemetry rules out success.** A callback to the attacker would be neither logged nor alerted (see Investigation), so the absence of later alerts does not mean the exploit failed.
- Successful exploitation of this CVE yields code execution as the web-server user, a realistic foothold for further compromise.

The combination of a high-confidence exploit alert against a vulnerable host, with no telemetry able to rule out success, warrants prompt escalation rather than closure at Tier 1.

## 6. Recommendation and Escalation

This alert exceeds Tier 1 scope and is **escalated to Tier 2** for deeper investigation and response. Recommended next steps for the receiving tier:

1. **Investigate the target host (`10.10.20.100`) directly.** Tier 1 cannot confirm what happened on the host because no endpoint telemetry exists. Host-level examination (processes, open network connections, especially any session to `10.10.10.100`, new accounts, file changes, web-server and auth logs) is required to confirm whether exploitation succeeded and determine the extent of compromise.
2. **Treat the host as potentially compromised** pending that investigation, given the exploit-specific alert and the lack of host telemetry.
3. **Contain if confirmed.** Network isolation or takedown of the affected host is a Tier 2/3 response action.
4. **Preserve evidence.** The firing SIEM alerts and the relevant Suricata events have been noted above for the responding analyst. pfSense's firewall log should be exported now, before it rotates, because single drops are not kept in the SIEM.

### Tier 1 observations for detection improvement (informational)

- **No host visibility on the target.** The most significant gap surfaced during triage: everything after the network-level exploit attempt is invisible to the SIEM. A host agent with auditd logging would let a future analyst confirm compromise without escalating blind, and Wazuh 4.14 still ships a 32-bit agent package for Debian 7 and later. Plain syslog forwarding would not be enough, because Debian's default logs do not record programs being run or files being read.
- **Blocked egress does not alert.** Wazuh's rule for a single firewall drop is set not to alert, so blocked outbound traffic from the target can only be found in pfSense's own log. A dedicated rule would surface it, but it needs to ignore the target's routine DNS lookups, which get blocked attack or no attack.
- **The attacker and the target both count as Home Net.** Both sensors use pfSense's default Home Net, which covers every lab subnet, so ET rules that expect an external attacker or an external callback cannot fire on this traffic. The Drupalgeddon2 rule fired only because it accepts any source. Worth raising with detection engineering.

---

**Outcome:** True positive, High severity, escalated to Tier 2 for host investigation and potential containment.
