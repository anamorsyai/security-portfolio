# s3ck1llr — Security Researcher & Bug Bounty Hunter

> Independent security researcher. I find vulnerabilities the way they are
> actually exploited: by reading the code paths, testing the assumptions, and
> proving the impact — then I write it up so it can be fixed.

**Handles:** [HackerOne](https://hackerone.com/s3ck1llr) / Bugcrowd `s3ck1llr` · Intigriti `moelmorsy_official` · [Medium @anamorsyai](https://medium.com/@anamorsyai)

## My journey

From zero to paid bug bounty hunter — the full story, dated and documented:
[`JOURNEY.md`](JOURNEY.md).

![Reports](https://img.shields.io/badge/reports-20-blue)
![Vendors](https://img.shields.io/badge/vendors-11-orange)
![Paid](https://img.shields.io/badge/paid-3-success)

## At a glance

| | |
|---|---|
| **Vulnerability reports** | **20** |
| **Vendors / programs** | **11** |
| **Total bounties confirmed** | **[REDACTED]** |
| **Paid reports** | **4** (from 3 vendors) |
| **Reports fixed by vendors** | **4** — every paid report (Homebase, TalentLMS, Pyrus ×2) |
| **Focus areas** | Authentication & session management, access control (IDOR / BAC), information disclosure, token handling, XSS / HTML injection |

## Bounties

| Vendor | Report | Amount | Paid | Notes |
|---|---|---|---|---|
| Homebase | Pre-Authentication JWT Allows 2FA Bypass via Profile Mutation (ESP-406) | **[REDACTED]** | 26 May 2026 (wire transfer) | Attribution to ESP-406 is likely — see the report page; mapping to be confirmed against the payment record. |
| TalentLMS | 2FA Reconfiguration Password Bypass | **[REDACTED]** | 20 May 2026 (PayPal) | Accepted 8 Apr 2026. |
| Pyrus | Unauthenticated Prometheus Metrics Endpoint — api.pyrus.com (#370697309) | **[REDACTED]** | 2026 | Fixed; mapping is likely, to be verified. |
| Pyrus | Unauthenticated Metrics Endpoint — accounts.pyrus.com | **[REDACTED]** | 2026 | Fixed; mapping is likely, to be verified. |
| **Total confirmed** | | **[REDACTED]** | | |
| Genians | 2FA Silently Removed by Routine Account Operations | Small reward — amount being finalised by the vendor | Pending | Vendor confirmed a small reward will be paid; amount not yet notified. |

## All reports

| # | Vendor | Title | Reported | Status | Bounty |
|---|---|---|---|---|---|
| 1 | Cleeng | Session Fixation + Insufficient Session Invalidation | 18 Mar 2026 | Closed — duplicate / already known | — |
| 2 | TalentLMS | 2FA Reconfiguration Password Bypass | 3 Apr 2026 | Accepted, paid, fixed | Paid |
| 3 | Homebase | Pre-Authentication JWT Allows 2FA Bypass via Profile Mutation (ESP-406) | May 2026 | Accepted, paid, fixed | Paid |
| 4 | Homebase | IDOR on Message Edit Endpoint (ESP-417) | 15 May 2026 | Reproduced, Low, resolved | — |
| 5 | Homebase | Unauthorized Message Deletion (ESP-418) | 11 May 2026 | Closed — Cannot Reproduce | — |
| 6 | Homebase | Unauthorized Access to Restricted Managers Channel (ESP-422) | 19 May 2026 | Closed — Cannot Reproduce | — |
| 7 | Homebase | Employee with Prior Account Can Access Private Managers Channel (ESP-429) | 26 May 2026 | Closed — Cannot Reproduce | — |
| 8 | Homebase | Unauthorized Access to Private Attachments in Managers Channels (ESP-481) | 7 Jun 2026 | Not accepted (access control confirmed working) | — |
| 9 | Homebase | Broken Access Control on Manager Log Note Update, PUT (ESP-501) | 11 Jun 2026 | Closed — Duplicate | — |
| 10 | HackerOne / Flickr | Exposed Weglot API Key in Public CDN Endpoint (#3685609) | 20 Apr 2026 | Closed — Duplicate / Informative | — |
| 11 | Bugcrowd / ClassDojo | IDOR: Co-teacher Can Delete Messages of Other Users in the Same Class | 17 Apr 2026 | Closed — Duplicate / Informational | — |
| 12 | Intigriti / Personio | Missing Last Superadmin Protection Leads to Permanent Org Lockout | May 2026 | Closed — Not Applicable | — |
| 13 | Nozbe | Reflected XSS on webapp.nozbe.com via `go_from` Parameter | 17 Jul 2026 | Reported — no reply | — |
| 14 | Pyrus | Unauthenticated Prometheus Metrics Endpoint — api.pyrus.com (#370697309) | 27 Jul 2026 | Fixed, rewarded | Paid |
| 15 | Pyrus | Unauthenticated Metrics Endpoint — accounts.pyrus.com | 2 Oct 2026 | Fixed, reward promised | Paid |
| 16 | Pyrus | Paid Tariff Activated Without Payment — ChangeCustomerTariff (#390612708) | 8 Nov 2026 | Closed — intended behaviour | — |
| 17 | Wallbox | HTML Injection in Transactional Emails via Unsanitized `name` Field | 9 Oct 2026 | Reported — no reply | — |
| 18 | Maicoin | Refresh Token Reuse on POST /oauth/token | 1 Nov 2026 | Acknowledged, awaiting triage | — |
| 19 | Genians | 2FA Silently Removed by Routine Account Operations | 20 Oct 2026 | Not a vulnerability per vendor; small reward planned | Pending |
| 20 | Genians | CWP Design Editor — EL Sandbox Bypass | 14 Nov 2026 | Excluded from reward (admin-gated, known internally) | — |

Full write-ups, timelines and evidence links: [`reports/`](reports/).

## Labs

| Platform | Profile | Progress (verified live 3 Dec 2026) |
|---|---|---|
| PortSwigger Web Security Academy | anamorsyai@gmail.com | **107 of 279 labs (38%)** — Apprentice 47/64, Practitioner 58/175, Expert 2/40. Level: Newbie (17 more labs to Apprentice). Strongest: SQL injection 42/51, CSRF 41/46, Clickjacking 15/19, Server-side vulnerabilities 32/52. No certifications yet — not ready for the Burp Suite Certified Practitioner exam. |
| TryHackMe | [anamorsyai](https://tryhackme.com/p/anamorsyai) | **[PATHFINDER]**, Level 3 [0x3], Top 35% — 944 points, 12 rooms completed, 4 badges (3 Day Streak, Raffle Royalty, Webbed, First Four). Joined Mar 2025. Rooms: How Websites Work, DNS in Detail, What is Networking?, Offensive Security Intro, Defensive Security Intro, Careers in Cyber, XSS, Hydra, HTTP in Detail, Nmap Live Host Discovery. Path: Web Fundamentals (Legacy). |
| HackTheBox | [moelmorsy](https://app.hackthebox.com/users/4319053) | Fresh account (joined Dec 2026) — Level 3, 89/221 XP, Rank Beginner. **0 machines owned, 0 challenges completed yet** — no badges or activity so far. |

## Publications

- **"How I Bypassed 2FA Reconfiguration Using Response Manipulation — My First Bug Bounty"** —
  Medium, 9 Apr 2026. The TalentLMS 2FA bypass, told as a story — including
  the eight months of failures before it.
  [Read it](https://medium.com/@anamorsyai/how-i-bypassed-2fa-reconfiguration-using-response-manipulation-my-first-bug-bounty-d98316799010) ·
  [report](reports/talentlms/2fa-reconfiguration-password-bypass.md)
- **"The Session That Never Dies: Session Fixation & Hijacking on a Real Target"** —
  Medium, 15 Apr 2026. The Cleeng session-fixation finding.
  [Read it](https://medium.com/@anamorsyai/the-session-that-never-dies-session-fixation-hijacking-on-a-real-target-94202fb13a74) ·
  [report](reports/cleeng/session-fixation-insufficient-invalidation.md)
- **"How I Bypassed 2FA by Mutating My Profile Phone Number in Graphql Request"** —
  Medium, 19 May 2026. A GraphQL profile-phone mutation that completely
  bypassed 2FA — the same technique as the Homebase finding in this repo.
  [Read it](https://medium.com/@anamorsyai/how-i-bypassed-2fa-by-mutating-my-profile-phone-number-in-graphql-request-b8d23efa0a95) ·
  [report](reports/homebase/esp-406-preauth-jwt-2fa-bypass.md)
- **"Inside the Hacker Mind" / "From Zero to Hired"** — a free, 380+ page
  cybersecurity book written as one continuous Red vs Blue story: networks,
  Linux, Windows/AD, web & SQLi, reverse engineering, crypto, mobile,
  defense/forensics and incident response, with step-by-step payload anatomy,
  labs and CTFs after every idea. Published free for education.
  (The book PDFs are not stored in this repo.)

## Other security work

- **AlpDroid / AlpAI** — Android apps I build and ship; security review and
  hardening notes live in the projects' own `SECURITY.md` files.
- **Ocgram / Hermes** — self-hosted AI agent infrastructure (Telegram bot,
  gateway, supervisor); audited and hardened in production.

## Responsible disclosure

Every report in this repo was submitted to the vendor through its official
channel first (bug bounty platform, security contact, or vulnerability
disclosure form). Nothing here was published before the vendor had a chance
to respond. Sensitive values in evidence — live session tokens, internal IPs,
credentials, test-account passwords — are redacted; unredacted originals are
kept offline and are available to the affected vendor on request.

Where a vendor's portal deleted the original submission (Homebase), the
report is reconstructed from the surviving email record and marked as such —
nothing is invented to fill the gaps.

## Repository structure

```
.
├── README.md
├── JOURNEY.md                # the journey, as a CV narrative
├── LICENSE
├── reports/                  # one write-up per report (20)
│   ├── cleeng/
│   ├── talentlms/
│   ├── homebase/             # ESP-406 … ESP-501
│   ├── hackerone/            # Flickr
│   ├── bugcrowd/             # ClassDojo
│   ├── intigriti/            # Personio
│   ├── nozbe/
│   ├── pyrus/                # metrics ×2, tariff
│   ├── wallbox/
│   ├── maicoin/
│   └── genians/              # 2FA, CWP EL bypass
└── assets/                   # redacted PoC evidence
    ├── pyrus/                # metrics screenshots (×2 hosts)
    ├── nozbe/                # reflected-XSS screenshot
    ├── talentlms/            # 2FA bypass PoC video + payment screenshot
    ├── wallbox/              # email-rendering screenshots
    ├── maicoin/              # redacted evidence zip
    ├── genians/cwp/          # full CWP report, interactsh log, 16 redacted screenshots
    └── homebase/             # README only — portal PoCs were lost (see note inside)
```
