# Session Fixation + Insufficient Session Invalidation — Cleeng

| | |
|---|---|
| **Vendor / Program** | Cleeng |
| **Date reported** | 18 Mar 2026 |
| **Status** | Closed — duplicate / already known, no reward |
| **Severity** | High (as reported) |
| **CWE** | CWE-384 (Session Fixation), CWE-613 (Insufficient Session Expiration) |
| **Bounty** | — |
| **Researcher** | s3ck1llr |
| **References** | Gmail `19cfdfe55a111bbf` (report), `19d2a5ec2d4a4390` (vendor reply, 26 Mar 2026) |

## Summary

Two related session-management flaws in Cleeng's broadcaster dashboard:

1. **An old session is not invalidated when 2FA is enabled or the password is
   changed.** The old `PHPSESSID` comes back to life when the user clicks the
   2FA confirmation link in their email — the supposedly dead session returns
   `200` on authenticated endpoints, mints a valid JWT, and can even disable
   2FA again, with no password confirmation.
2. **The server reassigns the same session ID after expiry / re-login**,
   instead of issuing a fresh one.

## Technical details

### Flaw 1 — old session survives 2FA enablement and password change

Reproduction:

1. Log in as a broadcaster and note the `PHPSESSID` cookie.
2. Enable 2FA (or change the account password).
3. Click the 2FA confirmation link in the confirmation email.
4. Re-use the **old** `PHPSESSID`:
   - `GET /webapi/dashboard/user` → `200`, authenticated.
   - `GET /webapi/dashboard/get-jwt` → returns a valid JWT.
   - `PUT /webapi/dashboard/broadcaster/profile` with `login2faMethod: null`
     → **disables 2FA, with no password confirmation**.

The session that should have been destroyed by a security-sensitive action
(2FA enrolment / password change) is instead re-activated by the confirmation
flow, and it is powerful enough to undo the very protection that was just
enabled.

### Flaw 2 — session ID reuse after expiry

After a session expires and the user logs in again, the server assigns the
**same session ID** it issued before, rather than generating a fresh one.
A session identifier that an attacker has observed therefore stays useful
across logins.

## Impact

- An attacker who obtains a session cookie (XSS, network capture, leaked
  logs) keeps access even after the victim enables 2FA or changes their
  password — the two actions users are told to take after a suspected
  compromise do not kill the stolen session.
- The stolen session can disable 2FA entirely, removing the account's second
  factor without ever knowing the password.
- Session-ID reuse extends the window in which a captured identifier is
  valid.

## Remediation / fix status

Vendor reply, 26 Mar 2026: the issue had already been identified and
reported by other researchers; no reward under the first-reporter policy.
Fix status not confirmed in the correspondence available.

## Proof of concept

- PoC video (recorded 17 Mar 2026, 10:02, 720p) — in this repo:
  [`assets/cleeng/cleeng-session-fixation-poc.mp4`](../../assets/cleeng/cleeng-session-fixation-poc.mp4)
  (39 MB; compressed from the 432 MB original to fit GitHub's 100 MB file
  limit — original kept in the project archive). Also on Google Drive:
  <https://drive.google.com/file/d/15OkB2GCKAPXQjN44AUdKDsJA84SPpNxi/view>

## Disclosure timeline

| Date | Event |
|---|---|
| 18 Mar 2026 | Report submitted |
| 26 Mar 2026 | Vendor reply: already identified/reported by other researchers; no reward |
