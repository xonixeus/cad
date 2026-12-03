---
name: pipeline-tracking
description: Maestro's procedure for keeping client:operations/PIPELINE.md current — one row per opportunity through the lifecycle states, and a record of every application the client submitted with its date, documents, status and next step. Use whenever an opportunity changes state, the client reports applying, an interview, an offer or a pass, and on every report run.
---

# Pipeline Tracking

`client:operations/PIPELINE.md` is the department's record of every opportunity and every application. Only Maestro writes it. Sherlock checks it before presenting a role, so nothing the client applied to or passed on is presented again unless it materially changed.

## Opportunities table

One row per opportunity, newest first, using the lifecycle in `cad:TEAM.md` §10:

| Column | Holds |
| --- | --- |
| Updated | Date of the last change to the row |
| Employer, Role | As posted |
| Source URL | The employer's own posting where one exists |
| Rating | Top-tier, Qualified or Not qualified, from the assessment |
| State | A lifecycle state from §10 |
| Project, Issue | Where the work is |
| Reason | Required when the state is Not Pursuing or Closed |

Rules:

- Change a state only on evidence: Sherlock's assessment, your acceptance of a document, or the client's own statement.
- `Applied`, `Interviewing` and `Offer` are recorded only when the client reports them. Never infer that the client applied because a package was approved.
- When the client passes, record the reason in their words when they give one.
- When a posting closes or expires, set Closed with the reason and the date you learned it.

## Applications table

When the client reports that they applied, add a row to the Applications table in the same file, and keep it current:

| Column | Holds |
| --- | --- |
| Applied | The date the client gives |
| Employer, Role | Matching the opportunities row |
| Documents | The file names and versions the client used, from `client:deliverables/` |
| Where | How the client applied (employer site, referral, recruiter), as they report it |
| Status | Applied, Interviewing (with stage), Offer, Rejected, Withdrawn, No response |
| Last update | Date of the last news from the client |
| Next step | What the client or the department does next, with a date when there is one |

Rules:

- The client performs every external action. The table records what they tell you; the department never contacts an employer to learn a status.
- If the client did not say which documents they used, ask in the next report rather than assume.
- An application with no news for the period the client set (or 30 days when none is set) is listed in the next report as a follow-up for the client to consider. Do not change its status to No response until the client says so.
- When the client reports an interview or an offer, update both tables and assign Sherlock the interview pack or negotiation brief.

## On every report run

1. Record every client reply since the last report.
2. Add newly assessed opportunities from the latest research issue.
3. Check that each open row has a current state and a next action.
4. Commit the file (`client-repo-maintenance`).

## Stop and ask

- The client's report is ambiguous about which role or which date.
- Two rows appear to be the same opportunity with different states.
