# 2FA Reconfiguration Password Bypass — TalentLMS

| | |
|---|---|
| **Vendor / Program** | TalentLMS |
| **Date reported** | 3 Apr 2026 |
| **Status** | Accepted — **paid** (amount redacted), fixed |
| **Severity** | High (as reported) |
| **CWE** | CWE-287 (Improper Authentication) |
| **Bounty** | **Paid 20 May 2026 via PayPal** (amount and transaction reference redacted) |
| **Researcher** | s3ck1llr |
| **References** | Gmail `19d6c4c3a3c48fad` (acceptance, 8 Apr 2026) |

## Summary

TalentLMS asked for the account password before letting a user reconfigure
two-factor authentication — but the check was enforced **client-side only**.
Intercepting the password-verification response and replacing it with a valid
`204 No Content` let an attacker proceed to 2FA setup and link a new
authenticator **without knowing the password**.

A second variant in the *initial* 2FA setup flow was even simpler: dropping
the password-verification request entirely also let the flow proceed. In both
flows the server never enforced password verification server-side.

## Technical details

### Variant 1 — 2FA reconfiguration

1. As an authenticated user, start reconfiguring 2FA. The UI asks for the
   account password first.
2. Intercept the password-verification request/response.
3. Replace the response with a valid `204 No Content`.
4. The UI proceeds to 2FA setup. Link a new authenticator — no password was
   ever verified.

### Variant 2 — initial 2FA setup

In the initial setup flow, the password-verification request can simply be
**dropped**. The flow proceeds to 2FA setup without it.

### Root cause

Password verification for 2FA (re)configuration is enforced only in the
client. The server accepts the transition to the 2FA setup step without
checking that a password verification actually happened and passed.

## Impact

Anyone with an active session — a stolen session cookie, a logged-in shared
computer, a session left open — can replace the victim's second factor with
one they control, without knowing the password. The victim's 2FA then
protects the attacker's access instead of the victim's: the attacker can
lock the legitimate user out of their own account.

## Remediation / fix status

Accepted by the vendor on 8 Apr 2026. The original reconfiguration bypass
was remediated before a video of that variant could be recorded; the video
below shows the initial-setup variant.

## Proof of concept

- Video (initial-setup variant): [`../../assets/talentlms/2fa-bypass/poc2.mp4`](../../assets/talentlms/2fa-bypass/poc2.mp4)
- Payment confirmation screenshot: [`../../assets/talentlms/2fa-bypass/paypal-payment-error-screenshot.png`](../../assets/talentlms/2fa-bypass/paypal-payment-error-screenshot.png)

## Disclosure timeline

| Date | Event |
|---|---|
| 3 Apr 2026 | Report submitted |
| 8 Apr 2026 | Accepted by TalentLMS |
| 20 May 2026 | Bounty paid via PayPal (amount redacted) |
