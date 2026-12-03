# My Journey — from zero to paid bug bounty hunter

> I learn by doing. I hunt manually, I try, I fail, I think through several
> approaches before I try one, and I search the old way — trying, reading,
> asking communities. The loop itself is the pleasure. AI rides along; it
> doesn't drive.

## Who I am

Independent security researcher from Cairo, Egypt. I find vulnerabilities
the way they are actually exploited: by reading the code paths, testing the
assumptions, and proving the impact — then I write it up so it can be fixed.

**Handles:** HackerOne / Bugcrowd `s3ck1llr` · Intigriti `moelmorsy_official`
· [Medium @anamorsyai](https://medium.com/@anamorsyai)

## The timeline

| When | What happened |
|---|---|
| Jul–Aug 2025 | Started bug bounty hunting. Joined HackerOne in July 2025. |
| Aug 2025 – Mar 2026 | Months of drops, failures and burnout on different platforms and techniques. Almost left the field. Kept going. |
| 18 Mar 2026 | **First report:** session fixation on a self-hosted web app (Cleeng). The session token survived logout, password and email changes — and even 2FA. Closed as duplicate on 26 Mar, but the finding became my second write-up. |
| 3 Apr 2026 | **First paid bounty:** 2FA reconfiguration bypass on TalentLMS — missing server-side password validation, bypassed by intercepting the response and changing it to `204 No Content`. Confirmed 7 Apr, reward issued 8 Apr. Wrote it up the next day: *"My First Bug Bounty"*. |
| 17–20 Apr 2026 | Two more reports, both duplicates — an IDOR on ClassDojo (Bugcrowd) and an exposed API key on Flickr (HackerOne). Duplicates still teach: the bugs were real, someone else was just faster. |
| May–Jun 2026 | **Homebase, seven reports in about a month.** The deepest work so far: a pre-authentication JWT that allowed a full 2FA bypass through a GraphQL profile-phone mutation — accepted, rewarded, fixed. The vendor's portal later deleted the original submissions; the reports in this repo are reconstructed from the surviving email record. |
| May 2026 | Personio on Intigriti — missing last-superadmin protection leading to permanent org lockout. Closed as not applicable; the reasoning is documented anyway. |
| 17 Jul 2026 | Reflected XSS on Nozbe via the `go_from` parameter. Reported; no reply yet. |
| 27 Jul – 2 Oct 2026 | **Pyrus:** two unauthenticated metrics endpoints (Prometheus on two hosts) exposing internal data. Both fixed; both rewarded. |
| 9 Oct 2026 | HTML injection in Wallbox transactional emails via an unsanitized `name` field. Reported; no reply yet. |
| 20 Oct – 14 Nov 2026 | **Genians:** first, 2FA silently removed by routine account operations (not a vuln per vendor, but they promised a small reward and will add an email notification); then an EL sandbox bypass in the CWP design editor leading to session hijack and confirmed SSRF (excluded — admin-gated, already known internally). |
| 1 Nov 2026 | Refresh-token reuse on Maicoin's OAuth endpoint. Acknowledged, awaiting triage. |
| 2 Dec 2026 | **Finished the book:** *"Inside the Hacker Mind" / "From Zero to Hired"* — a free 380+ page cybersecurity book written as one continuous Red vs Blue story, because courses shouldn't be a monopoly. |
| 3 Dec 2026 | **This repo** — the whole journey in one place, organised as a CV. |

## What the journey adds up to

- **20 vulnerability reports** across **11 vendors** — authentication &
  session management, access control (IDOR / BAC), information disclosure,
  token handling, XSS / HTML injection.
- **4 paid reports from 3 vendors**, all fixed by the vendors.
- **3 public write-ups** on Medium, each one a real finding told as a story.
- **1 free book** (380+ pages) teaching cybersecurity as a story, not a
  textbook.
- **Built, not just reported:** Android apps I ship (AlpDroid, AlpAI),
  self-hosted AI-agent infrastructure I audited and hardened in production
  (Ocgram, Hermes).

## How I work

- **Manual first.** I map the application, understand the business flow,
  and test assumptions by hand. Automation assists; it doesn't replace
  thinking.
- **Several approaches before one attempt.** I think of three ways, then try
  one. Failed attempts are part of the report, not something to hide.
- **Write it up.** Every finding gets a clear write-up: what, why, how,
  impact, and how to fix it. If it can't be explained, it isn't finished.
- **Responsible disclosure, always.** Vendors get the report through their
  official channel first. Nothing here was published before the vendor had
  a chance to respond.

## What I'm building toward

My first security role — an internship or junior application-security
position where hands-on hunting counts. This repo is the evidence: the
reports, the write-ups, the book, and the systems I built and hardened.

---

*Amounts are redacted from this repo by choice — the work speaks for itself.
Full details of any finding are available to the affected vendor on request.*
