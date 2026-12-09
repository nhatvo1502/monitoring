# Planning & hosting research — 2026-12-09

Status: **Decided 2026-12-09: design A (lean self-host) in the company AWS account.** Next: Research/data-source-catalog.md.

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

## Option D: Microsoft Sentinel / Log Analytics as the single log sink (added 2026-12-09)
Idea: dump all logs into one Microsoft-native place, in the company's own Azure tenant.

**Cost (East US list, read Oct 2026):**
- Analytics tier (real-time rules, KQL, workbooks): ~$4.30/GB ingested, includes 90 days retention.
- Data lake tier (cheap archive/hunting, no real-time detections): ~$0.05/GB ingest + $0.10/GB processing + $0.026/GB-month storage.
- Free for everyone: Azure Activity, Office 365 audit (SharePoint, Exchange admin, Teams), Defender/Entra ID Protection alerts.
- **Entra sign-in and audit logs are paid**, unless licensed on M365 E5/A5/F5/G5 (E5 grant = 5 MB/user/day free). Business Premium does not qualify.
- Trial: first 10 GB/day free for 31 days.
- Rough estimate for this company: 5-20 GB/month total -> ~$20-90/month on analytics tier, all-in. Volume is a guess until we measure (non-interactive sign-ins and CloudTrail are the big ones).

**Coverage:**
| Source | How it gets into Sentinel |
|---|---|
| M365 / Entra | Built-in connectors |
| AWS CloudTrail | Built-in "Amazon Web Services S3" connector |
| Google Workspace | Built-in connector (Google Workspace Activities via CCF, or the older Azure Functions one) |
| Shopify, Walmart, Amazon Seller/Vendor | No connector. Custom Python worker -> Logs Ingestion API (same work as design A/B) |
| Laptops | Azure Monitor Agent (Windows events) |
| Uptime, SSL expiry, QNAP, site health | Not a log source. Still needs probes (Application Insights availability tests or blackbox on-site), so a metrics/uptime piece is needed anyway |
| Posture (MFA, stale accounts, admin count) | Custom worker or Entra workbooks |

**Data ownership:** stays in the company's own Azure tenant (like AWS for A/B). No extra vendor holds it.

**Pros:** one place for security logs, KQL + built-in detection rules (password spray, impossible travel) out of the box, very marketable for IT Manager roles in Microsoft shops, no server to patch.
**Cons:** per-GB pricing grows with log volume, still need custom workers for e-commerce platforms and a separate uptime/metrics layer, Sentinel moves to the Defender portal only after Mar 31, 2027.

**Possible hybrid:** Sentinel (security logs) + design A box for uptime/metrics/e-commerce health, ~$14 + Sentinel ingestion.

Sources: https://learn.microsoft.com/azure/sentinel/billing, https://azure.microsoft.com/pricing/offers/sentinel-microsoft-365-offer, https://underdefense.com/industry-pricings/microsoft-sentinel-pricing/, https://learn.microsoft.com/azure/sentinel/data-connectors/google-workspace-g-suite, https://learn.microsoft.com/azure/sentinel/data-connectors-reference

## Open decisions
- [x] Hosting design: **A** (chosen 2026-12-09).
- [ ] Which M365 license tier? (E5 makes Entra sign-ins free in Sentinel.)
- [ ] Confirm Dec 18 covers both milestones.

## Sources
- Lightsail pricing: https://aws.amazon.com/lightsail/pricing (2 GB $12, 4 GB $24 /mo, as of 2026-12-09)
- Grafana Cloud pricing: https://grafana.com/products/cloud/pricing/ (Free: 10k series, 50 GB logs, 14-day retention; Pro $19/mo + usage)
- WhatsUp Gold 2026 review: https://www.itpro.com/security/unified-threat-management/progress-whatsup-gold-2026-review-progress-delivers-a-big-toolbox-of-network-monitoring-services
