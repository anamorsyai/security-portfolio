# Missing Last Superadmin Protection Leads to Permanent Org Lockout — Personio (Intigriti)

| | |
|---|---|
| **Vendor / Program** | Intigriti — Personio (`PERSONIO-H6GV0IS5`) |
| **Date reported** | 7 May 2026, 17:01 EET |
| **Status** | Closed — **Not Applicable** (26 May 2026), then **Archived** (10 Jun 2026) |
| **Severity** | **High** (platform-rated) |
| **Type** | Improper Access Control — `*.app.personio.com/role-settings` |
| **CWE** | CWE-862 (Missing Authorization) — as classified by the researcher |
| **Bounty** | — |
| **Researcher** | moelmorsy_official (Intigriti) |
| **References** | Gmail `19e651bdcf39263a` (status change to Closed / Not Applicable, 26 May 2026), `19e651bbcb64497b` (mentioned by "neho") |

## Summary

Personio allowed the last superadmin of an organisation to be removed (or
to remove themselves / be demoted) with no protection, leaving the
organisation with no superadmin at all — a permanent lockout from
administrative functions, with no way back in through the UI.

The program closed the report as **Not Applicable** on 26 May 2026.

## Technical details

*Details from the original submission — the surviving record is the status
notification and a mention by "neho"; the full report body is not in the
email record.*

Per the title: the organisation's superadmin role had no "last admin"
guard, so the final superadmin could be removed, permanently locking the
organisation out of administration.

## Impact

As reported: permanent loss of administrative access for an entire
organisation — no superadmin remains to manage users, roles or settings.
The program ruled the report Not Applicable, so the impact as reported was
not accepted as a vulnerability.

## Remediation / fix status

Closed as Not Applicable. Fix status not recorded in the surviving
correspondence.

## Proof of concept

No PoC assets preserved for this report.

## Disclosure timeline

| Date | Event |
|---|---|
| 7 May 2026 | Report `PERSONIO-H6GV0IS5` submitted to Intigriti (Personio) |
| 26 May 2026 | Status changed to Closed / Not Applicable |
| 10 Jun 2026 | Status changed to Archived |

*Verified live on Intigriti (researcher inbox, 3 Dec 2026): this is the
account's only submission — "1 of 1 item shown", no others exist.*
