# Unauthorized Message Deletion — Homebase (ESP-418)

| | |
|---|---|
| **Vendor / Program** | Homebase (ESP bug bounty program) |
| **Date reported** | 11 May 2026 (reopened / followed up 15 May 2026) |
| **Status** | Closed — **Cannot Reproduce** |
| **Severity** | Not rated |
| **CWE** | CWE-863 (Incorrect Authorization) — as classified by the researcher |
| **Bounty** | — |
| **Researcher** | s3ck1llr |
| **References** | Gmail `19e2d4eff334cdd4` (vendor reply) |

> **Note on sources.** The original submission text and PoC video lived only
> on the Homebase ESP portal, which was reset and its old reports deleted.
> This page is reconstructed from the report title and the vendor's reply.
> Details beyond those are marked as lost rather than reconstructed.

## Summary

The report alleged that a user could delete messages belonging to other
users. The vendor's team attempted to replicate the behaviour from the
submitted video and concluded that deletion of other users' messages is
restricted to owner/manager accounts.

## Technical details

*Details from the original submission — lost with the Homebase ESP portal
reset.* The vendor's reply records that they attempted replication from the
PoC video and that, in their testing, only the message owner or a manager
account could delete a message.

## Impact

As reported: unauthorised deletion of other users' messages. The vendor did
not reproduce this, so the impact as reported was not confirmed.

## Remediation / fix status

Closed as **Cannot Reproduce**. Final outcome otherwise unknown — no further
correspondence in the surviving record.

## Proof of concept

**Lost.** The PoC video was stored only on the Homebase ESP portal, which
was reset and its old reports deleted. See
[`../../assets/homebase/README.md`](../../assets/homebase/README.md).

## Disclosure timeline

| Date | Event |
|---|---|
| 11 May 2026 | Report ESP-418 submitted |
| 15 May 2026 | Vendor reply: attempted to replicate from the video; deletion restricted to owner/manager accounts; closed Cannot Reproduce |
