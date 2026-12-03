# Unauthorized Access to Restricted Managers Channel — Homebase (ESP-422)

| | |
|---|---|
| **Vendor / Program** | Homebase (ESP bug bounty program) |
| **Date reported** | ~19 May 2026 |
| **Status** | Closed — **Cannot Reproduce**, no reward |
| **Severity** | Not rated |
| **CWE** | CWE-863 (Incorrect Authorization) — as classified by the researcher |
| **Bounty** | — |
| **Researcher** | s3ck1llr |
| **References** | Gmail `19e46a0c28503d75` (vendor correspondence) |

> **Note on sources.** The original submission text and PoC lived only on
> the Homebase ESP portal, which was reset and its old reports deleted. This
> page is reconstructed from the report title and the vendor's replies.
> Details beyond those are marked as lost rather than reconstructed.

## Summary

The report alleged that a non-manager employee could access a restricted
managers-only channel. The vendor could not reproduce the access and closed
the ticket without a reward; the ticket was later reopened and re-tested at
the researcher's request, with no change in outcome.

## Technical details

*Details from the original submission — lost with the Homebase ESP portal
reset.*

## Impact

As reported: unauthorised access to a restricted managers channel, exposing
manager-only internal communications. The vendor did not reproduce this, so
the impact as reported was not confirmed.

## Remediation / fix status

Closed as **Cannot Reproduce**; no reward issued. Reopened 25 May 2026 and
re-tested; outcome unchanged.

## Proof of concept

**Lost.** The PoC was stored only on the Homebase ESP portal, which was
reset and its old reports deleted. See
[`../../assets/homebase/README.md`](../../assets/homebase/README.md).

## Disclosure timeline

| Date | Event |
|---|---|
| ~19 May 2026 | Report ESP-422 submitted |
| 20 May 2026 | Vendor reply: closed Cannot Reproduce |
| 22 May 2026 | Vendor: "unable to issue a reward" |
| 25 May 2026 | Ticket reopened and re-tested at the researcher's request; no reward |
