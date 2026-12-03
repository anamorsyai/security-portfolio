# Paid Tariff Activated Without Payment — Pyrus, ChangeCustomerTariff (#390612708)

| | |
|---|---|
| **Vendor / Program** | Pyrus |
| **Date reported** | 8 Nov 2026 |
| **Status** | Closed — **intended behaviour**, no bounty |
| **Severity** | Medium (as reported) |
| **CWE** | CWE-862 (Missing Authorization) — as classified by the researcher |
| **Bounty** | — |
| **Researcher** | s3ck1llr |
| **References** | Gmail `1a1ba8c346626d92` (report, 8 Nov 2026), `1a1c4624f733338f` (billing follow-up, 10 Nov 2026), `1a1c63957b6d2d31` (vendor reply, 10 Nov 2026) |

## Summary

A single unauthenticated-by-design API call upgraded a Pyrus organisation
from the free 1 GB tariff to the paid 100 GB tariff — no payment, no
checkout:

```
POST https://s.pyrus.com/Services/ClientServiceV2.svc/ChangeCustomerTariff
{"req": {"TariffId": 1}}
```

Called as an organisation supervisor, it switched the org to 100 GB
immediately. The UI flow for the same upgrade ("Renew license") charges
$438/year. A control organisation that never received the call stayed on
1 GB. The vendor closed the report as intended behaviour: the balance is
allowed to go negative and the org is blocked after a grace period.

## Technical details

1. Create / use a test organisation as supervisor.
2. `POST /Services/ClientServiceV2.svc/ChangeCustomerTariff` with
   `{"req": {"TariffId": 1}}`.
3. The organisation's storage jumps from 1 GB to 100 GB with no payment
   step and no checkout.

Follow-up observation (10 Nov 2026): the nightly billing run invoiced the
test org "Hunters Lab" **-$1.50**, then **-$3.50**, and sent 10+ "Payment
failed" emails to the supervisor — while the negative balance blocked
nothing and the 100 GB stayed active.

## Impact

As reported: any organisation supervisor could self-upgrade to the paid
tariff without paying, and the negative balance did not interrupt the
service. The vendor's position is that this is the designed billing model
(balance may go negative; the org is blocked after the grace period), so
the business impact was ruled intended behaviour.

## Remediation / fix status

Closed as intended behaviour — no fix, no bounty (vendor reply 10 Nov
2026).

## Proof of concept

No PoC assets preserved for this report (the evidence was the API call and
the billing emails described above).

## Disclosure timeline

| Date | Event |
|---|---|
| 8 Nov 2026 | Report #390612708 submitted |
| 10 Nov 2026 | Follow-up: nightly billing invoiced -$1.50 then -$3.50; 10+ "Payment failed" emails; 100 GB still active |
| 10 Nov 2026 | Vendor reply: intended behaviour — balance may go negative, org blocked after the grace period |
