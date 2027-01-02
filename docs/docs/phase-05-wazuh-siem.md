# Phase 5: Wazuh SIEM (Centralised Detection Platform)

## Objective

Deploy the **SIEM**: the central platform that will aggregate, correlate and surface security events from across the lab on a single dashboard.

## Build

Provisioned a dedicated **Ubuntu Server** VM on the lab network at `10.10.10.101` and installed **Wazuh** in its all-in-one configuration, which bundles the three components of the platform:

1. **Manager**: the analysis engine that decodes incoming events, matches them against rules, and raises alerts.
2. **Indexer**: the event datastore (the searchable backend that holds the telemetry).
3. **Dashboard**: the web interface for triage, searching and visualisation.

## Verification: the meaningful "before" state

On completion, the dashboard was live with **no agents registered** and no data from any other machine. The only alerts it showed came from the Wazuh server monitoring itself. That is the correct, meaningful baseline: the SIEM has no visibility of the lab until data sources are wired into it (Phase 7). Capturing this clean "before" state matters, because it is what makes the "after" (firewall events and IDS alerts arriving during a live attack) demonstrably the result of the pipeline, not pre-existing noise.

## Real-world relevance

A SIEM is the nerve centre of any Security Operations Centre. Standing one up from scratch (manager, indexer and dashboard) and understanding that it is only as useful as the telemetry feeding it is foundational SOC-analyst knowledge. This phase builds the platform; the following phases give it something to watch.

## Evidence

![Wazuh overview with no agents registered](../screenshots/phase05-wazuh-dashboard-no-agents.png)

*No agents registered. The alert counts on the right are the Wazuh server's alerts about itself over the previous 24 hours.*
