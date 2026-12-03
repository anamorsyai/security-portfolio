# Pre-Authentication JWT Allows 2FA Bypass via Profile Mutation — Homebase (ESP-406)

| | |
|---|---|
| **Vendor / Program** | Homebase (ESP bug bounty program) |
| **Date reported** | May 2026 (exact date in the deleted ticket; before 15 May 2026) |
| **Status** | Accepted — **paid** (amount redacted), fixed |
| **Severity** | Not recorded in the surviving correspondence |
| **CWE** | CWE-287 (Improper Authentication) — as classified by the researcher |
| **Bounty** | **Paid — wire transfer sent 26 May 2026** (amount and MT103 reference redacted). Attribution of this payment to ESP-406 is likely but **to be confirmed** against the payment record. |
| **Researcher** | s3ck1llr |
| **References** | Gmail `19e3c5a6a295f9a5` (SWIFT-code request from Minh Nghiem, 18 May 2026); payment discussion, May 2026 |

> **Note on sources.** The original submission text, PoC video and
> screenshots for this report lived only on the Homebase ESP portal. The
> portal was reset and all old reports were deleted; no local backups were
> kept. This page is reconstructed from the report title and the surviving
> payment correspondence. Anything not stated here is marked as lost rather
> than reconstructed.

## Summary

A pre-authentication JWT could be used to bypass two-factor authentication
by mutating the profile — the profile-mutation path did not require the
caller to have completed 2FA, so the second factor could be circumvented
before authentication was complete.

## Technical details

*Details from the original submission — lost with the Homebase ESP portal
reset. What the surviving record establishes is the title, the acceptance,
and the payment.*

## Impact

2FA bypass: an attacker who could obtain or craft the pre-authentication
JWT could defeat the account's second factor through the profile-mutation
endpoint.

## Remediation / fix status

Accepted and rewarded by the vendor. **Fixed** — confirmed by the reporter;
the fix itself is not visible in the surviving correspondence because the
portal was later reset and its old reports deleted.

## Proof of concept

**Lost.** The PoC video and screenshots were stored only on the Homebase ESP
portal, which was reset and its old reports deleted. See
[`../../assets/homebase/README.md`](../../assets/homebase/README.md).

## Disclosure timeline

| Date | Event |
|---|---|
| May 2026 | Report ESP-406 submitted |
| 18 May 2026 | Minh Nghiem (Homebase) asks for a SWIFT code to arrange payment |
| 26 May 2026 | Wire transfer sent (reference redacted) |
