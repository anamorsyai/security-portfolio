# Refresh Token Reuse on POST /oauth/token — Maicoin

| | |
|---|---|
| **Vendor / Program** | Maicoin (MAX Exchange) |
| **Date reported** | 1 Nov 2026 |
| **Status** | Acknowledged — awaiting triage (followed up 10 Nov 2026; no later reply) |
| **Severity** | Medium (as reported) |
| **CWE** | CWE-613 (Insufficient Session Expiration) |
| **Bounty** | — |
| **Researcher** | s3ck1llr |
| **References** | Gmail `1a198ff9374acb1b` (report, 1 Nov 2026), `1a198ffc7af45061` (vendor acknowledgement, 1 Nov 2026), `1a1c4679d71ba1d7` (follow-up, 10 Nov 2026) |

## Summary

On `max-api.maicoin.com`, a refresh token was **never invalidated after
use**. The same refresh token could be exchanged again and again — each
exchange returned a fresh valid 24-hour access token *and* a new refresh
token. Across two test accounts the researcher ran 7 reuse chains with 29
successful (`200`) replays. Notably, Maicoin's own GraphQL endpoint
`renewTokenV2` already rejects reuse (`400 invalid_grant`) — only the REST
`/oauth/token` endpoint accepts it.

## Technical details

Endpoint: `POST https://max-api.maicoin.com/oauth/token`

Findings:

- **Refresh tokens are single-use in name only.** Replaying the same
  refresh token returns a fresh 24 h access token and a new refresh token,
  every time. 7 reuse chains, 29 successful `200` responses across two
  test accounts.
- **The `access_token` field in the request body is decorative.**
  Garbage, empty, or omitted `access_token` values all work — the server
  does not validate it.
- **No rate limiting** across 20+ replays of the same token.
- **The GraphQL path is already correct**: `renewTokenV2` rejects a reused
  refresh token with `400 invalid_grant`. The REST endpoint simply does not
  apply the same single-use check.

### What limits the impact

- **Device binding.** Token pairs minted by a replay are bound to the
  original device: they return `403` (code 163) on `max-api` and `401`
  (code 2001) on the BFF (`max.maicoin.com`) when used from another device.
- **Password change kills the whole family.** After a password change, old
  pairs return `401` (code 2008) and the refresh token returns
  `400` (code 12008).

### Recommended fix

Rotate the refresh token **and revoke the whole token family** on reuse;
apply `renewTokenV2`'s single-use check to the REST `/oauth/token`
endpoint; add session revocation.

## Impact

A leaked refresh token never dies on its own: it can be replayed
indefinitely to mint fresh access tokens, with no rate limiting to slow an
attacker down. The blast radius is bounded by device binding (a replayed
pair does not work from a different device) and by password change (which
kills the family) — but within those bounds the token is effectively
immortal.

## Remediation / fix status

Acknowledged by the vendor on 1 Nov 2026; awaiting triage. Followed up
10 Nov 2026; no later reply in the email record.

Side note from the report: Maicoin's published PGP key (fingerprint
`9F46 0DBB D063 D53D 76FC 1C0C 303D 4E2A 023E 7588`) expired on 20 Nov 2023.

## Proof of concept

- Redacted evidence bundle (7 files: token-lifecycle log with 75 records,
  `renewTokenV2` control, `access_token`-ignored variants, password-change
  kill test, evicted-token test, BFF-vs-MAX-API differential, index):
  [`../../assets/maicoin/refresh-token-reuse/maicoin-refresh-token-reuse-evidence-REDACTED.zip`](../../assets/maicoin/refresh-token-reuse/maicoin-refresh-token-reuse-evidence-REDACTED.zip)

  The raw evidence contained real test-account passwords, live refresh /
  access tokens, Client-ID / Device-ID values and test inboxes. All of
  those are replaced with `[REDACTED]` in this copy; status codes, response
  shapes and the request/response structure are preserved, and every JSONL
  file still parses. The unredacted original is kept offline.

## Disclosure timeline

| Date | Event |
|---|---|
| 1 Nov 2026 | Report submitted |
| 1 Nov 2026 | Vendor acknowledgement |
| 10 Nov 2026 | Follow-up sent; no later reply in the email record |
