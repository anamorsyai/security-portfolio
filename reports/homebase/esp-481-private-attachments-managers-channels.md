# Unauthorized Access to Private Attachments in Managers Channels — Homebase (ESP-481)

| | |
|---|---|
| **Vendor / Program** | Homebase (ESP bug bounty program) |
| **Date reported** | 7 Jun 2026 |
| **Status** | Not accepted — vendor re-test confirmed access control works as intended; no reward |
| **Severity** | Not rated |
| **CWE** | CWE-863 (Incorrect Authorization) — as classified by the researcher |
| **Bounty** | — |
| **Researcher** | s3ck1llr |
| **References** | Gmail `19f15c81d32b21d3` (vendor re-test, 29 Jun 2026) |

> **Note on sources.** The original submission text, PoC video and annotated
> screenshots lived only on the Homebase ESP portal, which was reset and its
> old reports deleted. This page is reconstructed from the report title and
> the vendor's replies. Details beyond those are marked as lost rather than
> reconstructed.

## Summary

The report alleged that a non-manager employee could access private
attachments posted in managers channels. The researcher resubmitted with a
PoC video and annotated screenshots, disputed a duplicate closure, and the
ticket was reopened. In the vendor's final re-test, the chat API returned
the expected `403` — access control was working as intended — and the report
was effectively not accepted.

## Technical details

*Details from the original submission — lost with the Homebase ESP portal
reset.* The vendor's final re-test (29 Jun 2026) records the decisive
observation: a `POST /channels` request to the chat API host
(`chat.stream-io-api.com`) returned the expected `403` with code 70,
i.e. the request was denied as it should be.

## Impact

As reported: unauthorised access to private attachments in managers
channels. The vendor's re-test showed the access control working as
intended, so the impact as reported was not confirmed.

## Remediation / fix status

Effectively not accepted; no reward. The vendor's re-test concluded the
access control works as intended. (Note: this was a resubmission of the
managers-channel access theme — see also ESP-422 and ESP-429.)

## Proof of concept

**Lost.** The PoC video and annotated screenshots were stored only on the
Homebase ESP portal, which was reset and its old reports deleted. See
[`../../assets/homebase/README.md`](../../assets/homebase/README.md).

## Disclosure timeline

| Date | Event |
|---|---|
| 7 Jun 2026 | Report ESP-481 submitted (resubmission, with PoC video + annotated screenshots) |
| 19 Jun 2026 | Reopened after the researcher disputed a duplicate closure |
| 29 Jun 2026 | Vendor re-test: expected `403` from the chat API (`POST /channels`, code 70); access control works as intended |
