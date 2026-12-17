# SIEM and Threat Intelligence Prototype

Bachelor thesis in computer engineering, Østfold University College, spring 2026. Written for Dunamis Technology AS.

A security monitoring platform built only on open-source tools. Wazuh collects logs and detects events, open threat intelligence feeds are added as lookup lists with custom detection rules mapped to MITRE ATT&CK, and Grafana shows the result: a SOC dashboard for analysts and a management dashboard for non-technical decision makers.

![SOC dashboard](images/soc-dashboard.png)

## What we built

- Integrated 8 open threat intelligence feeds (AlienVault OTX, MISP/URLhaus, OpenPhish, AbuseIPDB, Feodo Tracker, ThreatFox, Blocklist.de, SSL Blacklist): over 200,000 indicators of compromise covering phishing, brute force, botnet C2, malware and encrypted C2 traffic.
- Parsing scripts that normalise the feeds into Wazuh CDB lists.
- Data pipeline: Wazuh → Filebeat → Graylog → OpenSearch → Grafana.
- The whole stack runs as nine Docker containers and deploys on a new machine in about 30 minutes.

## Results

Four attack scenarios were simulated: brute force (MITRE ATT&CK T1110), a known phishing URL, traffic to a known botnet C2 server, and a critical CVE on an endpoint. All four were detected and shown in Grafana.

| Measure | Result |
|---|---|
| Detection rate | 96 % on average (92–100 %) |
| Time from event to alert in Grafana | 6.8–12.5 s on average |
| False positives with mixed traffic | about 24 % |

Tested with synthetic data in a lab. Telling admin tools apart from real attacks requires whitelisting, which a production setup would need.

![Management dashboard](images/management-dashboard.png)

![Architecture](images/architecture.png)

## Report

Full report in Norwegian (99 pages): [bachelor-thesis-report.pdf](bachelor-thesis-report.pdf). The configuration and scripts are not published.

## Team

Jørgen A. Fjellstad, Stefan Stefanovic, Arild Eggen Hoff and Stian Lindseth. Client: Dunamis Technology AS. Supervisor: Tom Heine Nätt.
