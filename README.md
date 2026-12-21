# Darius Frank

Career changer: 15 years in hospitality, then IT and security since 2023. I build open-source Entra ID security tooling.

Currently open to IAM, security, and IT roles.

**Portfolio:** [dfrank-iam.com](https://dfrank-iam.com)

## Open Source

Contributor to [Maester](https://github.com/maester365/maester), the open-source Entra/M365 security testing framework: 15 pull requests merged, 4 more landed through the maintainer's batch PR, 3 in review.

| PR | What it does | Status |
|---|---|---|
| [#2948](https://github.com/maester365/maester/pull/2948) | Map Maester tests to Microsoft Secure Score improvement actions | Merged |
| [#2637](https://github.com/maester365/maester/pull/2637) | Monthly snapshot of the permissions blocked for agents | Merged |
| [#2609](https://github.com/maester365/maester/pull/2609) | MT.1260: high-risk users left unremediated in Entra ID Protection | Merged |
| [#2506](https://github.com/maester365/maester/pull/2506) | MT.1252: Exchange RBAC for Applications overlap with tenant-wide Graph grants | Merged |

<details>
<summary>Show the other 18 pull requests</summary>

| PR | What it does | Status |
|---|---|---|
| [#3073](https://github.com/maester365/maester/pull/3073) | MT.1260 to MT.1263, MT.1284, MT.1285: tighter 403 match and safe risk-date parse | In review |
| [#3071](https://github.com/maester365/maester/pull/3071) | MT.1264: mark Secure Score results covered by a mapped Maester test in the report | In review |
| [#3056](https://github.com/maester365/maester/pull/3056) | MT.1301: apps limited only by an Exchange application access policy | In review |
| [#2951](https://github.com/maester365/maester/pull/2951) | Skip a Defender for Office 365 ORCA check when ORCA did not detect it | Merged |
| [#2903](https://github.com/maester365/maester/pull/2903) | MT.1005: skip Conditional Access policies that target agent users | Merged |
| [#2836](https://github.com/maester365/maester/pull/2836) | MT.1036: check agent identity and agent user exclusions | Merged |
| [#2833](https://github.com/maester365/maester/pull/2833) | MT.1285: medium-risk agents left unremediated in Entra ID Protection | Merged |
| [#2832](https://github.com/maester365/maester/pull/2832) | MT.1284: high-risk agents left unremediated in Entra ID Protection | Merged |
| [#2704](https://github.com/maester365/maester/pull/2704) | MT.1263: medium-risk service principals left unremediated | Landed in [#2929](https://github.com/maester365/maester/pull/2929) |
| [#2689](https://github.com/maester365/maester/pull/2689) | MT.1262: high-risk service principals left unremediated | Landed in [#2929](https://github.com/maester365/maester/pull/2929) |
| [#2688](https://github.com/maester365/maester/pull/2688) | MT.1261: medium-risk users left unremediated | Landed in [#2929](https://github.com/maester365/maester/pull/2929) |
| [#2672](https://github.com/maester365/maester/pull/2672) | MT.1264: one result per Microsoft Secure Score improvement action | Landed in [#2929](https://github.com/maester365/maester/pull/2929) |
| [#2710](https://github.com/maester365/maester/pull/2710) | MT.1260: stop claiming a severity raise that never applies | Merged |
| [#2496](https://github.com/maester365/maester/pull/2496) | MT.1022/MT.1023: license gap and risk-based CA coverage | Merged |
| [#2436](https://github.com/maester365/maester/pull/2436) | MT.1206: server-side filter for agent sign-in activity | Merged |
| [#2434](https://github.com/maester365/maester/pull/2434) | MT.1223: Application.ReadUpdate.All as high-risk agent permission | Merged |
| [#2403](https://github.com/maester365/maester/pull/2403) | MT.1210: PIM-eligible roles on agent users | Merged |
| [#2395](https://github.com/maester365/maester/pull/2395) | MT.1224: Microsoft-managed CA policies left in report-only | Merged |

</details>

## Entra ID Security Suite

| Tool | What it does |
|------|-------------|
| [entra-blast-radius](https://github.com/Dfrank77/entra-blast-radius) | Compute an identity's full reachable privilege set, ranked worst-first |
| [entra-attack-path-visualizer](https://github.com/Dfrank77/entra-attack-path-visualizer) | Detect privilege escalation paths through roles, groups, and PIM |
| [entra-zt-policy-engine](https://github.com/Dfrank77/entra-zt-policy-engine) | Audit Conditional Access against CIS benchmarks, deploy fixes via Terraform |
| [entra-workload-identity-scanner](https://github.com/Dfrank77/entra-workload-identity-scanner) | Audit app registrations and service principals for overprivilege and stale credentials |
| [entra-orchestrator](https://github.com/Dfrank77/entra-orchestrator) | Correlate findings across all scanners into one report |
| [entra-security-report](https://github.com/Dfrank77/entra-security-report) | Shared findings model and HTML renderer used by the suite |

All tools run against any Entra ID tenant via Microsoft Graph with delegated permissions. Each tool runs against a test tenant I seeded with Terraform to simulate realistic scale.

## Stack

Python, PowerShell, Pester, Microsoft Graph API, Terraform (azuread provider), aiohttp, NetworkX

## Links

- [dfrank-iam.com](https://dfrank-iam.com)
- [LinkedIn](https://www.linkedin.com/in/darius-frank-24a895192/)

Written by Claude under Darius's supervision.

---

_Generated by [Claude Code](https://claude.ai/code)_
