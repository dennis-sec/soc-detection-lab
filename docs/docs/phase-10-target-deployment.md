# Phase 10: Deploying the Target (DC-1)

## Objective

Place a real, deliberately vulnerable machine on the range, confirm it is reachable and quarantined, and validate the entire detection chain end to end against live traffic for the first time.

## Target selection

Chose **DC-1**, a VulnHub boot2root machine running **Drupal 7 on Debian 7**. It was selected for a realistic web-application entry point tied to a **named CVE**, a clean reconnaissance-to-root path that maps neatly onto MITRE ATT&CK, and DHCP support so it drops onto the segment cleanly.

A note on telemetry: there is no endpoint agent on the target for this run, so it is monitored at the **network layer**, which requires nothing installed on it. An agent is possible, because Wazuh 4.14 still ships a 32-bit agent for Debian 7 and later. Adding one, together with auditd, is recorded as the main future enhancement.

## Concepts applied

- **OVA / OVF.** VulnHub ships DC-1 as a VirtualBox OVA: a tar archive containing an OVF (the VM's hardware description) and a VMDK disk image. `qm importovf` reads the OVF, creates the VM and converts the VMDK into the target storage's format. On `local-lvm` (LVM-thin) that is a raw volume.
- **Conservative hardware for an older guest.** The box was given widely supported virtual hardware, close to what VirtualBox presents: the default **i440fx** machine type with **SeaBIOS**, the disk on **SATA**, and an Intel **e1000** NIC. That is the safe choice for a 2019 image running Debian 7. DC-1's kernel (Debian's 3.2.102 build from June 2018) also includes VirtIO and AHCI drivers, so more modern virtual hardware might have worked too; I did not test it.

## What was built

- **Integrity check.** DC-1.zip was downloaded and its **MD5 checksum verified** against the value published by VulnHub, a basic but important habit before running any deliberately vulnerable image.
- **Import.** The disk was imported with `qm importovf` into `local-lvm`.
- **Hardware configured** from the command line: an e1000 NIC bridged to the **target segment (`vmbr2`)**, the disk attached on SATA, boot order set, 1 GB RAM, and auto-start on host boot disabled (the target is started deliberately).
- **First boot** succeeded. The console showed the expected services starting: rpcbind (111), the Apache web server hosting Drupal (80), the MySQL database behind it, and SSH (22). The box settled at a login prompt, with no login needed or attempted, as the box is meant to be entered by attacking it.

## Verification: the payoff of the whole build

- **DHCP lease.** pfSense showed DC-1 at **`10.10.20.100`** on the target interface, with a MAC matching the assigned NIC, confirming in one result that the box booted, sits on the correct isolated segment, and that the Phase 8 DHCP server works.
- **First contact and live detection.** The first scan from Kali (`nmap -sS -sV -p- 10.10.20.100`) enumerated the open ports, including 22, 80 and 111, and fired detections across the stack:
  - The custom **SID 1000001** ("LOCAL Nmap SYN Scan Detected").
  - Four **ET Open SID 2024364** alerts ("ET SCAN Possible Nmap User-Agent Observed"). nmap's service scan sends a few web requests of its own to port 80, with a user agent that names nmap, and this rule spots that user agent.
  - **Both sensors** raised the same alerts, because the scan crossed both of pfSense's interfaces: in on LAN, out on VULNHUB. That is the behaviour Phase 9 predicted.
  - The alerts reached the **Wazuh dashboard** through the Phase 7 pipeline with no further configuration: 10 alerts, the five from each sensor. That confirms the pipeline picks up new activity automatically.

## Known limitation: ATT&CK enrichment not automated

Wazuh's ATT&CK dashboard does not classify these alerts (the MITRE panel in the Wazuh screenshot below is empty). Wazuh only tags an alert with a technique when the rule that fired carries MITRE metadata. These alerts fire my custom rule 100101, which has none, and Wazuh's built-in Suricata rules carry none either, so using them instead would not have helped. Automating it would mean a MITRE-tagged rule per signature, a substantial effort for a cosmetic dashboard gain. The ATT&CK mapping is therefore done **by hand in the detection report**, which is the more useful skill to demonstrate.

## End state

The lab is complete and proven on a live target: DC-1 is imported, booted, isolated at `10.10.20.100`, reachable from Kali, and watched. A first scan enumerates it, fires both custom and ET Open signatures, and delivers them to the SIEM, validating the detection chain end to end and confirming the separate-segment design in a single test. What remains is to use the range: the full attack and its analysis in Phase 11.

## Real-world relevance

Importing a legacy VM, verifying image integrity before execution, and standing up an instrumented target against which detections can be validated are all routine in detection engineering and malware/attack-range work. Confirming the full telemetry chain fires on a real target, not just in theory, is the difference between a lab that is *built* and one that is *proven*.

## Evidence

![DC-1 console at its login prompt](../screenshots/phase10-dc1-boot-console.png)

*DC-1 booted and waiting at its login prompt.*

![LAN sensor alerts from the first scan of DC-1](../screenshots/phase10-suricata-first-scan-dc1.png)

*The LAN sensor's alerts (UTC). The top five rows are the first scan of DC-1 on 25 July: SID 1000001, then four SID 2024364. The VULNHUB sensor logged the same five. The 22 July row is the Phase 9 test scan of the gateway, which only the LAN sensor saw.*

![Wazuh showing 10 alerts and an empty MITRE panel](../screenshots/phase10-wazuh-first-scan-alerts.png)

*Wazuh during the scan: 10 alerts, five from each sensor, all at level 8. The MITRE panel is empty, as explained above. The dashboard shows BST.*
