# Unauthenticated Metrics Endpoint — Pyrus, accounts.pyrus.com

| | |
|---|---|
| **Vendor / Program** | Pyrus |
| **Date reported** | 2 Oct 2026 |
| **Status** | **Fixed — reward promised by the vendor** |
| **Severity** | High (as reported) |
| **CWE** | CWE-200 (Exposure of Sensitive Information to an Unauthorized Actor) |
| **Bounty** | **[REDACTED]** — mapping to accounts host is likely, to be verified; vendor reply 28 Oct 2026 says "a smaller reward will be paid" (ambiguous whether for this host or a restatement for #370697309) |
| **Researcher** | s3ck1llr |
| **References** | Gmail `1a0fba759dcaae8e` (report, 2 Oct 2026), `1a182cde031103df` (vendor reply, 28 Oct 2026) |

## Summary

The same unauthenticated-metrics issue as #370697309, on a second host:
`GET https://accounts.pyrus.com/Metrics` returned `HTTP 200` with ~376 KB
of OpenTelemetry / Prometheus metrics and no authentication. The lowercase
`/metrics` returned `403` — the same case-sensitive block bypass.

## Technical details

```
GET https://accounts.pyrus.com/Metrics   -> 200, ~376 KB of metrics
GET https://accounts.pyrus.com/metrics   -> 403 Forbidden
```

What the unauthenticated dump exposed:

- Internal server address (`server_address::ffff:10.0.x.x` — RFC1918 address,
  redacted here) and port `8031`.
- Peer IPs (partially redacted by the reporter in the original submission).
- Internal hostnames: `accounts-nats.pyrus.com`, `logs.pyrus.com`,
  `pyrus-login-pooler`.
- Database: `microsoft.sql_server`, database `PapirusLogs`.
- Runtime fingerprint: **.NET 10.0**, OpenTelemetry 1.15.1.

## Impact

Same class as the api.pyrus.com finding: an unauthenticated map of the
accounts backend — internal addressing, service hostnames, database engine
and name, runtime versions. It shows the first fix was host-specific rather
than a platform-wide control, which is why the same issue reappeared on a
second host.

## Remediation / fix status

**Fixed.** The researcher verified the endpoint returns `404` on 4 Oct 2026
and again on 15 Oct 2026. Vendor reply 28 Oct 2026: "a smaller reward will
be paid".

## Proof of concept

- Uppercase path returning the dump: [`../../assets/pyrus/accounts/pyrus-accounts-metrics-200.png`](../../assets/pyrus/accounts/pyrus-accounts-metrics-200.png)
- Lowercase path blocked: [`../../assets/pyrus/accounts/pyrus-accounts-metrics-403.png`](../../assets/pyrus/accounts/pyrus-accounts-metrics-403.png)

## Disclosure timeline

| Date | Event |
|---|---|
| 2 Oct 2026 | Report submitted |
| 4 Oct 2026 | Researcher verifies the endpoint now returns 404 |
| 15 Oct 2026 | Fix re-verified (404) |
| 28 Oct 2026 | Vendor reply: "a smaller reward will be paid" |
