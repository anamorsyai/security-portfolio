# Reflected XSS on webapp.nozbe.com via `go_from` Parameter — Nozbe

| | |
|---|---|
| **Vendor / Program** | Nozbe |
| **Date reported** | 17 Jul 2026 |
| **Status** | Reported — no vendor reply in the email record |
| **Severity** | High (as reported) |
| **CWE** | CWE-79 (Improper Neutralization of Input During Web Page Generation — Reflected XSS) |
| **Bounty** | — |
| **Researcher** | s3ck1llr |
| **References** | Gmail `19f70933e53b935d` (report, 17 Jul 2026) |

## Summary

A reflected cross-site scripting vulnerability on `webapp.nozbe.com`: the
`go_from` parameter of the login page is reflected unescaped in both the URL
query and the POST body, so a crafted link executes arbitrary JavaScript in
the victim's browser in the context of the Nozbe web app.

## Technical details

Endpoint:

```
POST /page/login/lang-gtd?go_from=<payload>
```

The `go_from` value is reflected without encoding. An auto-submitted form
demonstrates the issue:

```html
<form action="https://webapp.nozbe.com/page/login/lang-gtd?go_from="><script>alert(document.domain)</script>" method="POST">
  <!-- auto-submitted -->
</form>
```

Payload used in testing:

```
"><script>alert(document.domain)</script>
```

The alert fired with the `webapp.nozbe.com` origin (see the screenshot) —
the injected script runs in the application's own context.

**Scope note.** The Nozbe program covers `nozbe.app`; `webapp.nozbe.com`
is the old app. The researcher asked about scope on 26 and 29 Jun 2026
before reporting this against the old app.

## Impact

- **Account takeover** — the script runs in the victim's session, so it can
  exfiltrate the session and act as the victim.
- **Credential phishing** — a fake login form injected into the real Nozbe
  page.
- **Session hijacking and defacement** — arbitrary actions and content in
  the victim's browser.

## Remediation / fix status

No vendor reply in the email record. Fix status unknown.

## Proof of concept

- Screenshot (alert firing): [`../../assets/nozbe/xss/nozbe-reflected-xss-alert-hacked.png`](../../assets/nozbe/xss/nozbe-reflected-xss-alert-hacked.png)

## Disclosure timeline

| Date | Event |
|---|---|
| 26–29 Jun 2026 | Scope questions sent (does the program cover webapp.nozbe.com?) |
| 17 Jul 2026 | Report submitted |
| — | No vendor reply in the email record |
