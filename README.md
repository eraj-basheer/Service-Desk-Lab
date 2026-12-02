# Microsoft 365 Service Desk Lab

## What the lab models

Cove Consult is an invented firm with two offices and seven departments. Its tenant contains 25 licensed users, dynamic department groups, group-based licensing, two shared mailboxes, MFA and self-service password reset, three Conditional Access policies, and one Intune-managed Windows 11 endpoint. A Jira service desk carries ten incident and request cases.

## How the lab was carried out

The lab was built in four stages:

1. Identity and licensing - create users, departments, groups and licence assignments.
2. Mail and access - set up shared mailboxes, MFA and self-service password reset, and learn to read sign-in logs and message traces.
3. Endpoints and security - join a Windows 11 VM to Entra, enrol it in Intune, apply a compliance policy, deploy apps and add Conditional Access rules.
4. Service desk - set up Jira with request types, priorities and queues, then raise, resolve and document all ten cases.

See [`LAB-GUIDE.md`](LAB-GUIDE.md) for a brief outline of each stage. 

## Repository contents

- `README.md`: short project overview and repository map.
- `LAB-GUIDE.md`: brief outline of the build stages.
- `tickets/`: the ten written-up cases.
- `runbooks/`: joiner and leaver procedures.
- `knowledge base/`: five end-user self-service guides.
- `scripts/`: the joiner and leaver automation, retained as evidence of scripting ability.
- `evidence/`: screenshot placeholders referenced by the tickets.

The fictional staff roster and asset register were kept outside the published repository, so no personal data is included.


## Skills practised

| Area                         | What was practised                                                                                      | Evidence                                            |
| ---------------------------- | ------------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| Microsoft 365 administration | Bulk user provisioning, dynamic groups by department attribute, group-based licensing                   | T-002, T-007, `scripts/New-LabUsers.ps1`            |
| Identity and access          | MFA registration and reset, SSPR, sign-in log analysis, break-glass admin planning                      | T-001, T-004, T-005                                 |
| Exchange Online              | Shared mailboxes, Full Access versus Send As, automapping behaviour, message trace                      | T-003, T-006, `knowledge base/03-accessing-a-shared-mailbox.md` |
| Endpoint management          | Entra join, Intune enrolment, compliance policy, remote Microsoft 365 Apps deployment                   | T-009                                               |
| Security                     | Three Conditional Access policies and the device to compliance to access chain                          | T-009                                               |
| Service desk practice        | Request types, impact-based P1-P4 priorities, SLAs, queues, self-service portal                         | All ten tickets                                     |
| Incident writing             | Symptoms, impact, troubleshooting including dead ends, root cause, resolution, verification, escalation | `tickets/`                                          |
| Procedural documentation     | Repeatable joiner and leaver runbooks, five plain-language user guides                                  | `runbooks/`, `knowledge base/`                       |
| Automation                   | Joiner provisioning and leaver closeout, including licence reclaim and mailbox conversion               | `scripts/`                                          |


## What the ten cases demonstrate

| Case | Jira request type | Priority | Skill on show |
|---|---|---|---|
| T-001 Password reset and account unlock | Password reset | P3 | Identity verification, log-driven diagnosis, user communication |
| T-002 Licence shortage: 26th user | New starter | P2 | Seat capacity, identifying a stale licence holder, reclaiming it safely |
| T-003 Shared mailbox not updating on the web | Access request | P3 | Delegated access, web-client behaviour and adding a shared folder manually |
| T-004 MFA reset after a lost phone | Access request | P2 | Secure recovery after manager verification, adding a second method |
| T-005 Failed sign-in investigation | Access request | P3 | Reading sign-in logs and ruling out compromise |
| T-006 Message trace for a missing email | Software / email issue | P3 | Message trace evidence and inbox-rule diagnosis |
| T-007 New starter (joiner) | New starter | P2 | End-to-end onboarding and verification |
| T-008 Leaver with mailbox handover and licence reclaim | Leaver | P2 | Operational sequencing: convert the mailbox before reclaiming the licence |
| T-009 Intune compliance failure blocked by Conditional Access | Access request | P2 | Intune compliance feeding Conditional Access, then restoring access |
| T-010 SharePoint site access denied | Access request | P3 | SharePoint permissions, group-based access and least privilege |

All ten were recorded in Jira Service Management with the request type and priority shown above. The markdown files are the narrative; Jira is proof that each case moved through a queue with a clock.



