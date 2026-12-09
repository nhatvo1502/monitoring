# Planning & hosting research — 2026-12-09

Status: **paused, waiting on a hosting decision.** Resume from "Open decisions" below.

## Goal
Monitoring system for a small e-commerce company (also an IT Manager portfolio project).

## Constraints
- No admin on switches, firewall, APs, servers or the QNAP NAS units: outside-only checks (ping, HTTP/HTTPS). No SNMP, no scanning.
- Admin on company computers and on cloud/SaaS platforms.
- No local always-on machine: core stack runs in the cloud.
- Requirement: **own the data**. No third-party SaaS storing logs/metrics.
- Wants it cheap and effective.

## Data sources (admin/audit access)
| Platform | Likely source (to confirm in step 1) |
|---|---|
| Google Workspace | Admin SDK Reports API (login, admin, token audit) |
| Microsoft 365 / Entra ID | Microsoft Graph sign-in + directory audit logs (Entra is SSO for some apps) |
| AWS | CloudTrail, CloudWatch (S3 metrics), IAM credential report |
| Shopify | Admin API, staff accounts, store events |
| Walmart Marketplace | Marketplace API + seller-center health checks |
| Amazon Seller Central | SP-API + login page health checks |
| Amazon Vendor Central | SP-API (Vendor) + login page health checks |
| QNAP NAS (multiple sites) | HTTPS probe of QTS web UI (443, or 8081 on older firmware) + ping + SSL expiry, from an on-site probe. SNMP exists but is off-limits. Disk/RAID health only if the NAS owner forwards alerts. |

Note: cloud host cannot reach site LANs. Each site needs a probe (existing PC/laptop running Alloy or blackbox_exporter) reporting back over Tailscale.

## Milestones (deadline Dec 18, 2026, assumed for both)
1. **M1 (~Dec 14):** discover all ingest sources + working workers + database + simple dashboard.
2. **M2 (Dec 18):** dashboard per layer: local computers, local storage (QNAP), S3 storage, uptime/downtime, e-commerce site health, M365 sign-in logs; plus custom log query.

## Draft plan
1. Data-source catalog (Dec 9–10): per platform, what we can pull, auth, retention.
2. Core stack (Dec 10–12): host + Docker Compose + S3 bucket + Tailscale, all in this repo.
3. Workers + overview dashboard (Dec 12–14) = M1.
4. Per-layer dashboards + custom log search + site probes (Dec 15–18) = M2.

## Hosting cost comparison
| Design | ~Monthly | Data owner | Retention |
|---|---|---|---|
| **A. Lean self-host**: VictoriaMetrics + VictoriaLogs + Grafana on Lightsail 2 GB (recommended) | ~$14 ($12 box + ~$2 S3/snapshots) | You | Unlimited (your S3) |
| B. Classic self-host: Prometheus + Loki + Grafana on Lightsail 4 GB | ~$29 ($24 box + ~$5 S3/snapshots) | You | Unlimited |
| C. Grafana Cloud Free + Lightsail 2 GB for workers | ~$12 | Grafana Labs | 14 days |
| D. Grafana Cloud Pro + Lightsail 2 GB | $31+ ($19 + usage + $12) | Grafana Labs | 30 days logs |
| E. WhatsUp Gold Business + Windows host | ~$100+ (~£920/yr + host) | You | n/a, no sign-in logs |

Why self-host looked pricier: Grafana Cloud Free is subsidized, and Prometheus + Loki need ~4 GB RAM. VictoriaMetrics/VictoriaLogs use far less RAM, speak PromQL/LogsQL-compatible queries, and work with Grafana, so A matches C on price while keeping data in-house.
Trade-offs: A is less known on a resume than B; A and B need ~1 hr/month patching.
S3 and snapshot figures are estimates, not quotes.

### Rejected
- **Grafana Cloud (C, D):** data sits with a third party.
- **WhatsUp Gold:** built around SNMP/WMI discovery (off-limits here), Windows Server only, no SaaS sign-in logs, free edition capped at 10 devices, paid from ~£920/yr for 50 devices. Revisit only if admin/SNMP on network gear is granted.

## Open decisions
- [ ] Hosting design: A (recommended), B or C.
- [ ] Confirm Dec 18 covers both milestones.

## Sources
- Lightsail pricing: https://aws.amazon.com/lightsail/pricing (2 GB $12, 4 GB $24 /mo, as of 2026-12-09)
- Grafana Cloud pricing: https://grafana.com/products/cloud/pricing/ (Free: 10k series, 50 GB logs, 14-day retention; Pro $19/mo + usage)
- WhatsUp Gold 2026 review: https://www.itpro.com/security/unified-threat-management/progress-whatsup-gold-2026-review-progress-delivers-a-big-toolbox-of-network-monitoring-services
