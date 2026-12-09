# Data-source catalog (step 1)

Design A: VictoriaMetrics (metrics) + VictoriaLogs (logs) + Grafana + Postgres (inventory/posture state) on one Lightsail 2 GB box in the company AWS account. Python workers poll APIs on a schedule; blackbox_exporter probes URLs.

Status legend: **Confirmed** = checked in vendor docs on 2026-12-09. **Verify** = to check against the real account (needs credentials / plan details).

## Summary

| # | Source | Feeds layer | Method | Store | Poll | Status |
|---|---|---|---|---|---|---|
| 1 | Entra ID / M365 sign-ins | M365 sign-in logs, security | Microsoft Graph `auditLogs/signIns` | VictoriaLogs | 5 min | Confirmed |
| 2 | Entra ID directory audit | Security posture | Graph `auditLogs/directoryAudits` | VictoriaLogs | 15 min | Confirmed |
| 3 | Entra users, MFA, admins | Security posture | Graph `users` (signInActivity), `reports/authenticationMethods/userRegistrationDetails`, `directoryRoles` | Postgres + metrics | daily | Verify license |
| 4 | M365 service health | Uptime / vendor status | Graph `admin/serviceAnnouncement/healthOverviews` | metrics | 5 min | Verify |
| 5 | M365 unified audit (Exchange, SharePoint, Teams) | Security | Office 365 Management Activity API | VictoriaLogs | 15 min | Verify |
| 6 | Google Workspace login/admin/token audit | Sign-ins, security | Admin SDK Reports API `activities` (login, admin, token, saml) | VictoriaLogs | 10 min | Verify |
| 7 | Google Workspace users, 2SV, admins | Security posture | Admin SDK Directory API `users` (isEnrolledIn2Sv, lastLoginTime, isAdmin) | Postgres + metrics | daily | Verify |
| 8 | AWS CloudTrail | Sign-ins (console), risky changes | Trail -> S3 bucket, worker reads new objects (fallback: `LookupEvents`, 90 days) | VictoriaLogs | 5 min | Needs AWS check |
| 9 | AWS IAM credential report | Security posture | `GenerateCredentialReport` / `GetCredentialReport` (MFA, key age, last used) | Postgres + metrics | daily | Needs AWS check |
| 10 | AWS S3 storage | S3 storage layer | CloudWatch `AWS/S3` BucketSizeBytes, NumberOfObjects (daily, free) | metrics | 6 h | Needs AWS check |
| 11 | Shopify store | E-commerce health | Blackbox HTTPS probe of storefront + `/admin` login, status.shopify.com | metrics | 1 min | Confirmed |
| 12 | Shopify staff / events | Security posture | Admin API: staff list (`User` resource, may be Plus-only) and store `events` | Postgres / VictoriaLogs | daily | Verify plan |
| 13 | Walmart Marketplace | E-commerce health | Probe seller.walmart.com login; Marketplace API (OAuth client credentials) for orders/items/feed errors | metrics | 1-15 min | Verify |
| 14 | Amazon Seller Central | E-commerce health | Probe sellercentral login; SP-API (self-authorized private app, LWA) for orders, listings issues, account status notifications | metrics | 1-15 min | Verify |
| 15 | Amazon Vendor Central | E-commerce health | Probe vendorcentral login; SP-API Vendor APIs (POs, shipments) | metrics | 1-15 min | Verify |
| 16 | Vendor status pages | Uptime / vendor status | Google Workspace status JSON, Shopify status, AWS Health RSS, M365 via #4 | metrics | 5 min | Verify |
| 17 | Company URLs + SSL | Uptime/downtime | blackbox_exporter `http_2xx` + cert expiry | metrics | 1 min | Confirmed |
| 18 | Email domain DNS | Security posture | Worker queries SPF / DKIM / DMARC TXT records | metrics | daily | Confirmed |
| 19 | Laptops / desktops | Local computers | windows_exporter / node_exporter (or Grafana Alloy) pushing over Tailscale | metrics | 30 s | Confirmed |
| 20 | QNAP NAS (each site) | Local storage | On-site probe: ping + HTTPS to QTS UI (443 / 8081) + cert expiry. No SNMP | metrics | 1 min | Verify ports |

## Notes per source

### Microsoft 365 / Entra ID (1-5)
- One Entra **app registration**, client-credentials with a certificate. Application permissions (read only): `AuditLog.Read.All`, `Directory.Read.All`, `Reports.Read.All`, `ServiceHealth.Read.All`, `Policy.Read.All` (to see Conditional Access results). Admin consent needed once.
- Retention: sign-in and audit logs **7 days on Entra Free, 30 days on P1/P2**. Not retroactive. So the worker must run continuously from day one; VictoriaLogs becomes the long-term store.
- `signInActivity` on users and Graph sign-in reports generally need **Entra ID P1** (Business Premium includes P1). Verify the tenant's license.
- Detections we build from these: failed-login spikes, password spraying (many users, few attempts each, same IP), new country / impossible travel, admin sign-ins, legacy auth.

### Google Workspace (6-7)
- Service account with **domain-wide delegation**, impersonating a read-only admin. Scopes: `admin.reports.audit.readonly`, `admin.directory.user.readonly`.
- Reports API keeps most activity for about 6 months (verify). Poll continuously anyway.

### AWS (8-10)
- First check (with the read-only user): is there a **multi-region CloudTrail trail** writing to S3? If not, creating one is the first change in step 2 (management events, free for the first copy).
- Worker reads CloudTrail objects from S3 via a dedicated IAM role on the Lightsail box (`s3:GetObject` on the trail bucket only).
- S3 storage metrics in CloudWatch are free daily metrics.

### Shopify (11-12)
- **No API for staff login history or the admin activity log** (Shopify confirmed on their dev forum; nothing announced). So Shopify sign-in monitoring is out of scope; we cover availability, staff inventory and store events.
- Custom app in the Shopify admin with read-only scopes. The staff `User` resource may require Shopify Plus: verify the plan.

### Walmart, Amazon Seller, Amazon Vendor (13-15)
- Health = can staff reach the portal (HTTPS probe of the login page) + API-side signals (orders flowing, feed/listing errors, account status notifications).
- Walmart: Marketplace API, OAuth 2.0 client credentials from the Developer Portal.
- Amazon: SP-API private app (self-authorized), Login with Amazon credentials. Seller and Vendor need separate authorizations.
- No public status pages for these portals, so the login-page probe is the uptime signal.

### Endpoints and QNAP (19-20)
- Laptops push metrics over **Tailscale** to the box; no inbound ports open to the internet.
- Each site needs one always-on machine running blackbox_exporter (or Alloy) to reach the QNAPs on the LAN.

## What Nhat needs to set up (credentials checklist)
Store every secret in the box's secret store / environment, never in the repo.
- [ ] AWS read-only IAM user (`ViewOnlyAccess` + `SecurityAudit`) for verification sessions
- [ ] Entra app registration with the read-only permissions above + admin consent
- [ ] Google Workspace service account + domain-wide delegation (2 read-only scopes)
- [ ] Shopify custom app, read-only scopes
- [ ] Walmart Marketplace API client ID/secret
- [ ] Amazon SP-API private app (Seller and Vendor)
- [ ] Tailscale account (free personal plan or Starter)
- [ ] List of URLs to probe, email domains, QNAP addresses per site, one always-on machine per site

## Open questions
- Which Entra license: Free, P1 (Business Premium) or P2? Decides retention and whether some endpoints work.
- Shopify plan (Basic / Shopify / Advanced / Plus)?
- How many staff, laptops and sites? (sizing; 2 GB box should be enough for < 100 devices)

## Sources
- Entra log retention: https://learn.microsoft.com/en-us/entra/identity/monitoring-health/reference-reports-data-retention
- Graph list signIns: https://learn.microsoft.com/graph/api/signin-list
- Shopify audit/login events thread: https://community.shopify.dev/t/collect-audit-login-events/6822
- Shopify activity log (admin UI only): https://help.shopify.com/en/manual/your-account/users/security/user-management-activity-log
- Walmart Marketplace auth: https://developer.walmart.com/us-marketplace/docs/authentication-authorization
