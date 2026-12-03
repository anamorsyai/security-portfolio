# Employee with Prior Homebase Account Can Access Private Managers Channel — Homebase (ESP-429)

| | |
|---|---|
| **Vendor / Program** | Homebase (ESP bug bounty program) |
| **Date reported** | 26 May 2026 |
| **Status** | Closed — **Cannot Reproduce** |
| **Severity** | Not rated |
| **CWE** | CWE-863 (Incorrect Authorization) — as classified by the researcher |
| **Bounty** | — |
| **Researcher** | s3ck1llr |
| **References** | Gmail `19e8485ff1a7d9ab` (vendor reply, 1 Jun 2026) |

> **Note on sources.** The original submission text and PoC lived only on
> the Homebase ESP portal, which was reset and its old reports deleted. This
> page is reconstructed from the report title and the vendor's reply. Details
> beyond those are marked as lost rather than reconstructed.

## Summary

The report alleged that an employee who previously held a Homebase account
could access a private managers channel they should not have been able to
see. The vendor could not reproduce the access.

## Technical details

*Details from the original submission — lost with the Homebase ESP portal
reset.* The scenario, per the title: a prior Homebase account (an account
that predates the employee's current employment / role) retained access to a
private managers channel.

## Impact

As reported: unauthorised access to a private managers channel via a stale
prior account. The vendor did not reproduce this, so the impact as reported
was not confirmed.

## Remediation / fix status

Closed as **Cannot Reproduce** on 1 Jun 2026. The vendor invited a
resubmission with one vulnerability per ticket and a PoC video.

## Proof of concept

**Lost.** The PoC was stored only on the Homebase ESP portal, which was
reset and its old reports deleted. See
[`../../assets/homebase/README.md`](../../assets/homebase/README.md).

## Disclosure timeline

| Date | Event |
|---|---|
| 26 May 2026 | Report ESP-429 submitted |
| 1 Jun 2026 | Vendor reply: closed Cannot Reproduce; invited resubmission with one vuln per ticket + PoC video |
