# Exposed Weglot API Key in Public CDN Endpoint — Flickr (HackerOne #3685609)

| | |
|---|---|
| **Vendor / Program** | HackerOne — Flickr |
| **Date reported** | 20 Apr 2026, 17:23 UTC |
| **Status** | Closed — **Duplicate / Informative** (22 Apr 2026, 00:48 UTC) |
| **Severity** | Informative (vendor classification) |
| **CWE** | CWE-200 (Exposure of Sensitive Information to an Unauthorized Actor) — as classified by the researcher |
| **Bounty** | — |
| **Researcher** | s3ck1llr (HackerOne) |
| **References** | Gmail `19dabeae5bb7399c` (submission receipt, 20 Apr 2026), `19db2a93ad5b4b51` (closed as duplicate, 22 Apr 2026, by pdokas) |

## Summary

A Weglot API key was exposed in a public CDN endpoint used by Flickr's
pages. The report was closed as a duplicate of #3019969, which itself had
been closed as informative: Weglot API keys are intentionally public-facing
— they are designed to be embedded in client-side JavaScript.

## Technical details

*Details from the original submission — the surviving record is the
submission receipt and the triage correspondence; the full report body is
not in the email record.*

The finding: a Weglot translation API key appeared in a publicly reachable
CDN endpoint, visible to anyone who fetched it.

## Impact

As reported: exposure of an API key. The vendor's position: Weglot keys are
public by design (they ship in client-side JS), so the exposure is
informative rather than a vulnerability — the key cannot be used to do
anything beyond what the public site already allows.

## Remediation / fix status

Closed as a duplicate of #3019969 (informative). No bounty, no fix required
per the vendor's classification.

## Proof of concept

No PoC assets preserved for this report.

## Disclosure timeline

| Date | Event |
|---|---|
| 20 Apr 2026, 17:23 UTC | Report #3685609 submitted to HackerOne (Flickr) |
| 22 Apr 2026, 00:48 UTC | Closed as Duplicate by pdokas (duplicate of #3019969, informative) |

*Verified live on HackerOne (signed-in inbox, 3 Dec 2026): this is the
account's only submission — "All" view count 1, no others in any state.*
