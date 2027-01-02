# Phase 9: Suricata on the Target Range (Second Sensor)

## Objective

A sealed, routed network still is not a *watched* one. This phase places a second Suricata sensor on the target segment so that traffic crossing it is inspected to the same standard as the operator network.

## The core concept: Suricata is per-interface

The single most important idea here: in pfSense, Suricata does **not** watch "the network" as a whole. Each instance is bound to exactly one interface and sees only the traffic crossing that specific interface. The existing LAN instance inspects LAN traffic and nothing else; it does not, and cannot, automatically extend to the new target interface. A monitored interface must have its **own** instance, created deliberately.

Three consequences follow, and each shaped the build:
- **Home Net is *not* per-instance, and this is the easy thing to get wrong.** pfSense fills `$HOME_NET` from its default list: every locally attached network (all the lab subnets and the VPN subnet), plus pfSense's WAN address, its gateway and its DNS servers. So each instance's Home Net covers the whole lab, not just its own interface's subnet. That works for the custom rules: they fire on traffic heading *into* Home Net, so they match scans aimed at any lab host. It does not work for more than half of the enabled ET Open rules, which expect one side of the traffic to be outside Home Net. External Net defaults to everything that is *not* Home Net, so traffic between two lab hosts can never match them. I left Home Net at default here, and Phase 11 shows what that cost.
- **Rules are per-instance.** A new instance starts with an empty custom-rules box; rules do not propagate. The six custom rules had to be copied across by hand, the step that is easy to forget and would silently leave this sensor without them.
- **Each instance writes its own `eve.json`.** The Phase 7 `syslog-ng` file source uses a wildcard pattern, so it picks up the new instance's log automatically with no pipeline change.

## What was built

- **Resource adjustment first.** Each instance loads the full ruleset into memory independently, roughly doubling Suricata's footprint, so the pfSense VM was raised from 2 GB to **4 GB** before enabling the second instance, avoiding an out-of-memory failure mid-startup.
- **New instance** bound to the target interface, in **alert-only** mode (detect and record, do not drop) to match the LAN sensor and preserve a clean observation of the attack in Phase 11.
- **Logging configured around `eve.json`**, the primary feed `syslog-ng` reads. EVE JSON logging was enabled to file and trimmed to **alerts only** (the high-volume traffic logs left off), mirroring the LAN sensor. This does not weaken detection, as every packet is still inspected.
- **Rules loaded in two places:** the **ET Open** attack categories (scan, exploit, shellcode, web-server, web-specific-apps, malware and related) enabled on the Categories tab, then the **six custom rules** pasted into the Custom rules box.

## Verification: why it looked like a failure but was not

Scanning the target's gateway (`10.10.20.1`) from Kali fired the **LAN** sensor, and the new target sensor stayed silent. On the surface this looked broken. The reason is where the packets went: `10.10.20.1` is pfSense's own address, so Kali's scan arrived on the LAN interface and ended at pfSense itself. Nothing went out through the target interface, so the target sensor had nothing to see. The segment was also still empty, so there was no other traffic on it either. (That LAN alert is the 22 July row in the first Suricata screenshot in [Phase 10](phase-10-target-deployment.md).)

That sets the right expectation for Phase 11. Traffic between Kali and a live target does cross the target interface: in through LAN, out through VULNHUB, and the replies back the same way. So both sensors should see the whole exchange, in both directions, and fire on the same traffic. The real firing test had to wait until a live target existed.

## Real-world relevance

Understanding exactly where a sensor sees traffic, and where it is blind, is fundamental to sensor placement in real network monitoring. The per-interface model, and knowing which interfaces a given flow crosses, are the same considerations behind TAP/SPAN placement and traffic-mirroring design in production detection.
