# HTML Injection in Transactional Emails via Unsanitized `name` Field — Wallbox

| | |
|---|---|
| **Vendor / Program** | Wallbox |
| **Date reported** | 9 Oct 2026 |
| **Status** | Reported — no vendor reply in the email record (followed up 1 Nov 2026) |
| **Severity** | Medium (as reported) |
| **CWE** | CWE-79 (Improper Neutralization of Input During Web Page Generation — HTML injection) |
| **Bounty** | — |
| **Researcher** | s3ck1llr |
| **References** | Gmail `1a1205fa7daad88f` (report, 9 Oct 2026), `1a1990544d156677` (follow-up, 1 Nov 2026) |

## Summary

The `name` field from myWallbox registration is stored unsanitized and
interpolated verbatim into the HTML of transactional emails — the account
activation email and the password-reset email. HTML supplied as a "name"
renders byte-for-byte in the recipient's inbox: links, bold/italic, inline
CSS, off-domain images and SVG all survived. That turns every Wallbox
transactional email into a **DKIM-signed phishing primitive** from
`no-reply@wallbox.com` — the message passes SPF, DKIM and DMARC because
Wallbox itself sent it.

## Technical details

1. Register a myWallbox account with an HTML payload as the `name`
   (e.g. `Rig <b>NAME-PROBE</b> <i>italic-test</i>`, or a styled anchor, an
   off-domain `<img>`, an `<svg>`).
2. Trigger the activation email (and later the password-reset email).
3. The name renders as live HTML in the received email.

Payloads tested (all rendered byte-for-byte):

- anchor link (`ANCHOR-OK`), bold/italic (`NAME-PROBE`, `italic-test`)
- inline CSS (`STYLE-OK` — red styled text)
- off-domain `<img>` and `<svg>`

Stripped: `onclick` event handlers were removed by the mail pipeline.

**This is explicitly NOT stored XSS**: no mail client executes scripts from
an email, so there is no script execution, no session hijack and no account
takeover from this alone. The impact is phishing, not code execution.

Testing used disposable inboxes only — no real users were targeted.

## Impact

- **DKIM-signed phishing**: an attacker registers with a crafted name
  (e.g. a fake "Verify your account" link pointing at an attacker domain,
  or a fake support message) and the victim receives it as a genuine
  Wallbox email that passes all authentication checks. The link, the
  styling and the images all render.
- The attacker controls the visible content of an email the victim has
  every reason to trust — the activation and password-reset flows are the
  two moments a user is *most* likely to click a link.

## Remediation / fix status

No vendor reply in the email record after the 1 Nov 2026 follow-up. Fix
status unknown.

## Proof of concept

- Activation email rendering: [`../../assets/wallbox/html-injection/screenshot-activation.png`](../../assets/wallbox/html-injection/screenshot-activation.png)
- Escalation (styled anchor, CSS, stripped onclick): [`../../assets/wallbox/html-injection/screenshot-escalation.png`](../../assets/wallbox/html-injection/screenshot-escalation.png)
- Password-reset email rendering: [`../../assets/wallbox/html-injection/screenshot-reset.png`](../../assets/wallbox/html-injection/screenshot-reset.png)

The original `.eml` captures are not included (they contain mail-provider
tracking URLs); the screenshots show the rendered result.

## Disclosure timeline

| Date | Event |
|---|---|
| 9 Oct 2026 | Report submitted |
| 1 Nov 2026 | Follow-up sent |
| — | No vendor reply in the email record |
