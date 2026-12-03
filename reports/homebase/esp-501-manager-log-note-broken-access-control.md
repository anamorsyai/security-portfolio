# Broken Access Control on Manager Log Note Update (PUT) — Homebase (ESP-501)

| | |
|---|---|
| **Vendor / Program** | Homebase (ESP bug bounty program) |
| **Date reported** | 11 Jun 2026 |
| **Status** | Closed — **Duplicate** |
| **Severity** | Not rated |
| **CWE** | CWE-862 (Missing Authorization) — as classified by the researcher |
| **Bounty** | — |
| **Researcher** | s3ck1llr |
| **References** | Gmail `19ef5b8108a55a80` (vendor reply, 23 Jun 2026) |

> **Note on sources.** The original submission text and PoC lived only on
> the Homebase ESP portal, which was reset and its old reports deleted. This
> page is reconstructed from the report title and the vendor's reply. Details
> beyond those are marked as lost rather than reconstructed.

## Summary

A broken access control on the manager log-note update endpoint (`PUT`)
allowed an unauthorised user to update a manager's log note. The issue had
already been reported by another researcher and was closed as a duplicate.

## Technical details

*Details from the original submission — lost with the Homebase ESP portal
reset.*

## Impact

As reported: unauthorised modification of manager log notes via the `PUT`
update endpoint. The issue was a duplicate of an earlier report, so the
finding itself was valid but not first-reported by this researcher.

## Remediation / fix status

Closed as **Duplicate** on 23 Jun 2026 — previously reported by another
researcher. No reward.

## Proof of concept

**Lost.** The PoC was stored only on the Homebase ESP portal, which was
reset and its old reports deleted. See
[`../../assets/homebase/README.md`](../../assets/homebase/README.md).

## Disclosure timeline

| Date | Event |
|---|---|
| 11 Jun 2026 | Report ESP-501 submitted |
| 23 Jun 2026 | Vendor reply: closed Duplicate — previously reported by another researcher |
