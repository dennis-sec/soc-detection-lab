# Phase 8: Isolated Target Range (Attack-Range Segmentation)

## Objective

Build the dedicated network the vulnerable target will live on: walled off from the internet and the home network, reachable by the attacker so it can be tested, able to report to the SIEM, and routed through pfSense so the firewall and IDS can act on its traffic.

## Why a separate segment: driven by a Phase 7 finding

This design comes directly from a Phase 7 result: two hosts on the same virtual bridge are switched directly to each other, so their traffic never crosses pfSense and the IDS cannot inspect it. Placing the attacker and the target on the *same* segment would therefore leave Suricata blind to the entire exercise. The fix is to give the target its own separate, **routed** segment so every attack crosses pfSense and becomes inspectable.

## Addressing

- Operator network: `vmbr1`, `10.10.10.0/24`, gateway `10.10.10.1` (Kali, Pi-hole, Wazuh).
- **Target range (new): `vmbr2`, `10.10.20.0/24`, gateway `10.10.20.1`**, DHCP pool `10.10.20.100–200`.

## What was built

A new bridge, **`vmbr2`**, created with **no host IP at all**. Unlike the operator segment, the hypervisor is given zero presence on this "risky" network. pfSense was given a third virtual NIC on it and configured as the segment's gateway: a **static** IPv4 address (`10.10.20.1`), no upstream gateway (only WAN has one), with its own DHCP server serving the pool.

## The firewall rules: the isolation design

Three rules on the target interface govern what the target may **initiate** (rules are evaluated on the interface traffic enters, and the target's outbound traffic enters here):

1. **Allow → Wazuh manager** (`10.10.10.101`, ports 1514–1515), so host telemetry could report to the SIEM.
2. **Allow → Kali** (`10.10.10.100`, any protocol), so an exploit's **reverse shell can call back**. Without this, an exploit lands but the shell silently never connects, one of the hardest failures to diagnose.
3. **Block → everything else, logged**. Placed last, this is the isolation wall: no internet, no home network, no other lab hosts, not even pfSense's own web UI.

A note on NAT that is easy to worry about: outbound NAT is set to Automatic, so pfSense does create a NAT entry for the segment, but this grants **no** internet access. Outbound NAT is applied as a packet leaves through WAN, and rule 3 drops the packet as it arrives on the target interface, so it never gets that far. The firewall block is what enforces "no internet".

Every escape attempt is logged by pfSense and forwarded to Wazuh by the Phase 7 pipeline. Wazuh does not alert on a single dropped packet, though: its built-in rule for one (87701) is set not to alert, and only a burst of drops from one source (18 within 45 seconds) raises an alert (87702).

Nothing needed changing on the operator (LAN) side, because its existing allow rule already permits Kali to reach the target, so only the target's outbound side had to be constrained.

## Design principle: isolated, but not from monitoring

The target is isolated from the internet and the home network, but deliberately **not** from the attacker or the SIEM. A fully sealed, dead-end network would defeat the exercise, because attacks against an unwatched, unreachable box teach nothing. The correct posture is: no route out, a path in from the attacker, a path to the SIEM, and all of it routed through pfSense where the firewall and IDS can act.

## Real-world relevance

This is micro-segmentation and egress filtering applied to a deliberately high-risk asset: the same containment thinking used to isolate DMZ hosts, malware-analysis sandboxes, or any system that must be reachable for a purpose but prevented from reaching anything else. Reasoning about rule order, which interface a rule is evaluated on, and where NAT happens in a packet's path is core firewall-administration knowledge.

## Evidence

![VULNHUB interface status in pfSense](../screenshots/phase08-vulnhub-interface-status.png)

*The VULNHUB interface (`vtnet2`) up at `10.10.20.1`, below the WireGuard interface.*

![DHCP server settings for VULNHUB](../screenshots/phase08-vulnhub-dhcp-pool.png)

*DHCP on VULNHUB, handing out `10.10.20.100` to `10.10.20.200`.*

![VULNHUB firewall rules](../screenshots/phase08-vulnhub-firewall-rules.png)

*The three VULNHUB rules, with the logged block rule last.*
