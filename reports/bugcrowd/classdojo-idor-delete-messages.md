# IDOR: Co-teacher Can Delete Messages of Other Users Within the Same Class — ClassDojo (Bugcrowd)

| | |
|---|---|
| **Vendor / Program** | Bugcrowd — ClassDojo |
| **Date reported** | 17 Apr 2026 |
| **Status** | Closed — **Duplicate / Informational** |
| **Severity** | P4 (triaged down from P2) |
| **CWE** | CWE-639 (Authorization Bypass Through User-Controlled Key) |
| **Bounty** | — (no bounty, no points) |
| **Researcher** | s3ck1llr (Bugcrowd) |
| **References** | Gmail `19d9c013cd526401` (submission receipt, 17 Apr 2026), `19dd9f2c11530fcd` (closed, 29 Apr 2026). Submission ID `c41635c2-cc58-402d-9b8b-09d1935f7dba`. VRT: Broken Access Control > IDOR > Modify Sensitive Information. Target: `https://teach.classdojo.com` (Web App). |

*Verified live on Bugcrowd (submissions list, 3 Dec 2026): this is the
account's only submission — "1 result matching search", Duplicate 1, all
other states 0. Profile: 1 vulnerability, 0 points, Signal 50. The
submission was reproducible but is considered informational.*

## Summary

A co-teacher in a ClassDojo class could delete messages posted by other
users within the same class — an Insecure Direct Object Reference on the
message-delete path that did not check whether the requesting teacher owned
the message. Triaged by Parker_Bugcrowd, priority lowered from P2 to P4,
and closed as Duplicate / Informational on 29 Apr 2026.

## Technical details

*Details from the original submission — the surviving record is the
submission receipt and the triage correspondence; the full report body is
not in the email record.*

Per the title and VRT classification: the delete-message request takes a
message identifier controlled by the caller, and the server did not verify
that the caller (a co-teacher of the class) was the author of the message
being deleted.

## Impact

A co-teacher could delete any other user's messages inside a shared class —
loss of classroom communications and moderation integrity. The program
closed it as duplicate/informational, so no bounty or points were awarded.

## Remediation / fix status

Closed as Duplicate / Informational. Fix status not recorded in the
surviving correspondence.

## Proof of concept

No PoC assets preserved for this report.

## Disclosure timeline

| Date | Event |
|---|---|
| 17 Apr 2026 | Report submitted to Bugcrowd (ClassDojo) |
| 29 Apr 2026 | Closed as Duplicate / Informational (priority P2 → P4) |
