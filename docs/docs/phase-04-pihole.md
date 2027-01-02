# Phase 4: Pi-hole (DNS Filtering & Query Visibility)

## Objective

Add DNS filtering for the operator network and, more valuable for a detection lab, a single, central record of every domain its hosts resolve.

## Build

Deployed **Pi-hole** on the lab network at `10.10.10.10`, with **Quad9** as the upstream resolver. pfSense advertises `10.10.10.10` as the DNS server via DHCP on the operator network, so lookups from the hosts there funnel through Pi-hole. The isolated target range added in Phase 8 is not pointed at Pi-hole, and its firewall blocks all DNS anyway, so this layer does not cover the target.

## Why it matters beyond ad-blocking

Ad and tracker blocking is the obvious benefit. The security value is **DNS-layer visibility and detection**: Pi-hole logs every domain each host looks up, giving a natural vantage point for spotting **command-and-control (C2) callbacks**. A compromised host beaconing to a suspicious or newly registered domain surfaces as a DNS query long before anything else. This complements Suricata's packet-level view with an always-on, low-overhead "what is talking to what" record. The Quad9 upstream adds a second layer, blocking known-malicious domains at the resolver before they ever resolve, a form of protective DNS.

**Verification:**
- `doubleclick.net` → `0.0.0.0`: a known tracker domain, correctly sinkholed.
- `google.com` → resolves normally: legitimate traffic passes untouched.

## Real-world relevance

DNS is one of the richest and most under-used telemetry sources in real detection work, because malware routinely reveals itself through DNS before any payload moves. A central, filtered, logged resolver is a lightweight but genuinely useful detection and threat-hunting layer, and pairing it with an upstream that enforces protective DNS reflects a defence-in-depth approach.

## Evidence

![Pi-hole dashboard](../screenshots/phase04-pihole-dashboard.png)

*The Pi-hole dashboard at `10.10.10.10`.*

![nslookup from Kali: doubleclick.net sinkholed, google.com resolved](../screenshots/phase04-pihole-dns-sinkhole.png)

*From Kali, both lookups answered by Pi-hole at `10.10.10.10`: `doubleclick.net` sinkholed to `0.0.0.0`, `google.com` resolved normally.*
