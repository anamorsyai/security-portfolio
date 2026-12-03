# Unauthenticated Prometheus Metrics Endpoint — Pyrus, api.pyrus.com (#370697309)

| | |
|---|---|
| **Vendor / Program** | Pyrus |
| **Date reported** | 27 Jul 2026 |
| **Status** | **Fixed and rewarded** |
| **Severity** | High (as reported) |
| **CWE** | CWE-200 (Exposure of Sensitive Information to an Unauthorized Actor) |
| **Bounty** | **[REDACTED]** — mapping to #370697309 is likely, to be verified |
| **Researcher** | s3ck1llr |
| **References** | Gmail `19fa47f9b0c14ace` (report, 27 Jul 2026), `1a0b5368d38b4136` (fix confirmed, 18 Sep 2026) |

## Summary

`GET https://api.pyrus.com/Metrics` returned `HTTP 200` with **~10.7 MB**
of OpenTelemetry / Prometheus metrics — with no authentication at all. The
dump exposed the production database server, database name and stored
procedures, internal Kubernetes service names, internal IP addresses, the
full internal API route map, and the exact runtime/build versions.

The block that was supposed to stop this was case-sensitive: the lowercase
path `/metrics` returned `403`, while the uppercase `/Metrics` sailed
straight through.

## Technical details

```
GET https://api.pyrus.com/Metrics   -> 200, ~10.7 MB of metrics
GET https://api.pyrus.com/metrics   -> 403 Forbidden
```

What the unauthenticated dump exposed:

- **Production SQL Server** address and the database name `webpm`
  (server IP redacted in this publication).
- **Stored procedures**, including `SetPersonFlag` / `UnsetPersonFlag`.
- **Internal Kubernetes service names** in the `pyrus-prod` namespace.
- **7+ RFC1918 internal IP addresses**.
- The **full internal API route map**.
- Runtime fingerprint: **.NET 8.0.24 on Ubuntu 22.04.5**, plus the build
  version.

## Impact

A complete unauthenticated map of Pyrus's production backend: where the
database lives, what it is called, which stored procedures exist, how the
internal services are named and addressed, and every internal route. That
is the reconnaissance phase of an attack handed over for free — it turns
every later vulnerability (an SSRF, a misconfigured proxy, a leaked
credential) into a direct path to the production database.

## Remediation / fix status

**Fixed.** The researcher confirmed the fix on 18 Sep 2026
(`1a0b5368d38b4136`). The endpoint no longer serves metrics without
authentication.

## Proof of concept

- Uppercase path returning the full dump: [`../../assets/pyrus/370697309/pyrus-metrics-uppercase-200-exposure.png`](../../assets/pyrus/370697309/pyrus-metrics-uppercase-200-exposure.png)
- Lowercase path blocked: [`../../assets/pyrus/370697309/pyrus-metrics-lowercase-403.png`](../../assets/pyrus/370697309/pyrus-metrics-lowercase-403.png)

## Disclosure timeline

| Date | Event |
|---|---|
| 27 Jul 2026 | Report #370697309 submitted |
| 18 Sep 2026 | Fix confirmed by the researcher |
| 2026 | Bounty paid (amount redacted; likely mapping — to be verified) |
