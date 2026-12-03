# IDOR on Message Edit Endpoint — Homebase (ESP-417)

| | |
|---|---|
| **Vendor / Program** | Homebase (ESP bug bounty program) |
| **Date reported** | 15 May 2026 |
| **Status** | Reproduced by the vendor — **Low severity, resolved (Done)** |
| **Severity** | Low (vendor rating) |
| **CWE** | CWE-639 (Authorization Bypass Through User-Controlled Key) |
| **Bounty** | — |
| **Researcher** | s3ck1llr |
| **References** | Gmail `19e2d626c8756a2b` (vendor reply) |

> **Note on sources.** The original submission text and PoC lived only on
> the Homebase ESP portal, which was reset and its old reports deleted. This
> page is reconstructed from the report title and the vendor's reply. Details
> beyond those are marked as lost rather than reconstructed.

## Summary

An Insecure Direct Object Reference on the message-edit endpoint allowed an
authenticated employee to edit messages belonging to other users.

## Technical details

*Details from the original submission — lost with the Homebase ESP portal
reset.* The vendor's reply records the constraints they applied when rating
the issue:

- exploitation requires an authenticated employee account;
- the victim's message ID must be obtained from API responses in a shared
  channel;
- the request must be intercepted and modified;
- message IDs are UUIDs and are not predictable.

## Impact

An authenticated employee could modify another employee's messages in a
shared channel — integrity of internal communications. The vendor rated this
**Low** because of the preconditions above (authenticated account, shared
channel, non-predictable UUIDs, request interception).

## Remediation / fix status

Reproduced by the vendor and resolved (status Done).

## Proof of concept

**Lost.** The PoC was stored only on the Homebase ESP portal, which was
reset and its old reports deleted. See
[`../../assets/homebase/README.md`](../../assets/homebase/README.md).

## Disclosure timeline

| Date | Event |
|---|---|
| 15 May 2026 | Report ESP-417 submitted |
| 15 May 2026 | Vendor reply: reproduced, rated Low, resolved (Done) |
