# 2FA Silently Removed by Routine Account Operations — Genians

| | |
|---|---|
| **Vendor / Program** | Genians (bug bounty program, contact Yechan Jin) |
| **Date reported** | 20 Oct 2026 |
| **Status** | Ruled **not a vulnerability / excluded from reward** — but Genians will add an email notification when OTP is enabled/disabled, and "will plan to provide a small amount of reward" (amount being finalised) |
| **Severity** | Medium (as reported) |
| **CWE** | CWE-287 (Improper Authentication), CWE-620 (Unverified Password Change) |
| **CVSS 3.1** | `AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:N/A:N` |
| **CVSS 4.0** | `AV:N/AC:L/AT:N/PR:L/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N` |
| **Bounty** | Small reward — amount being finalised by the vendor (status reply 26 Nov 2026: "Small reward (amount to be notified)") |
| **Researcher** | s3ck1llr |
| **Target** | `my.genians.com` |
| **References** | Gmail `1a15809fa7fd30d5` (form receipt, 20 Oct 2026), `1a2155af9ccf8138` (status reply from Yechan Jin, 26 Nov 2026) |

## Summary

On `my.genians.com`, two routine account operations **silently cleared the
user's TOTP enrolment** — no one-time password was required, and no
notification was sent:

1. **Changing the password** — `POST /wp-admin/admin-ajax.php` with
   `action=gn_user_profile_process` and *no* `ga_otp_code` field.
2. **Any profile update that sends the `email` field** — the same
   silent clearing.

Reproduced three times. Cross-account exploitation was tested and is **not**
possible — the issue is confined to the account performing the action.

## Technical details

- Password change without any OTP field clears TOTP enrolment.
- A profile update that includes the `email` field does the same.
- No OTP is required for either operation, and the user is not notified
  that their second factor was removed.
- Reproduced 3×. Test accounts: user IDs 7714 and 7727.
- Cross-account exploitation tested — not possible.

## Impact

A user's second factor can disappear as a side effect of changing their
password or updating their profile — exactly the moments when a user
believes they are *improving* their security. The account is left protected
by password alone, silently, with no notification to prompt the user to
re-enrol. The damage is confined to the acting account (no cross-account
exploitation), which is why the vendor ruled it not a vulnerability — but
the user-facing consequence is real: 2FA off, nobody told.

## Remediation / fix status

Genians ruled the report not a vulnerability / excluded from reward, but
accepted the underlying point: they will **add an email notification when
OTP is enabled or disabled**, and plan to provide a small reward (amount
being finalised internally, to be notified by email).

## Proof of concept

No PoC assets preserved for this report.

## Disclosure timeline

| Date | Event |
|---|---|
| 20 Oct 2026 | Report submitted via the Genians form |
| 9–10 Nov 2026 | Yechan Jin: not a vulnerability, but notification will be added; small reward planned |
| 26 Nov 2026 | Status reply: "Small reward (amount to be notified)", amount being finalised |
