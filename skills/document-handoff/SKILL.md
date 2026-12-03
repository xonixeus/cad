---
name: document-handoff
description: Name, version, status, attach and hand off career documents, and record their review — file naming convention, version rules, document statuses, what goes on the Multica issue, and the acceptance record. Use whenever a document is delivered, revised, accepted, returned or committed.
---

# Document Handoff

## When to use

- Sherlock: every deliverable and revision.
- Maestro: accepting or returning a document and committing accepted documents.

## Naming

Each employer has its own folder, so documents for several positions at one employer stay together:

```
deliverables/<Employer>/<Position>_<CODE>_v<N>.<extension>
deliverables/base/<Track>_RES_v<N>.<extension>
```

For example, `deliverables/Acme/Learning-Program-Manager_RES_v1.pdf` and its source `Learning-Program-Manager_RES_v1.docx`.

| Code | Document |
| --- | --- |
| `RES` | Resume |
| `CL` | Cover letter |
| `ANS` | Application answers |
| `LI` | LinkedIn content |

- **Employer:** the employer's common name, for example `Acme` or `Blue-Origin`.
- **Position:** the title as posted, without requisition numbers. If two postings at one employer share a title, add a short distinguisher (location or requisition ID), for example `Program-Manager-Denver`.
- No spaces or special characters; hyphens inside a name part, underscores between parts.
- For a document type with no code, use a short descriptive word (for example `Thank-You`) and propose a new code to the operator.
- The status is never part of the filename, so a file is not renamed when its status changes. It is recorded on the issue and in the employer folder's `INDEX.md` (see Acceptance record).
- Never put the client's name in a filename unless the client asks for it.

## Versions

- Start at `v1`. Increment for every revision (`v2`, `v3`, …).
- Keep prior versions unless the client authorizes removal. Never overwrite an approved document with an unapproved revision.
- Keep an editable source for every document.

## Statuses

| Status | Meaning |
| --- | --- |
| `DRAFT` | Internal working document |
| `PENDING_VERIFICATION` | Relies on a claim that needs the client's confirmation |
| `READY_FOR_REVIEW` | Internal quality checks complete; awaiting approval |
| `APPROVED_FOR_USE` | Approved for the client's external use |

Only Maestro (under a granted resume delegation, resumes only) or the client sets `APPROVED_FOR_USE`. Sherlock never does.

## Handoff (Sherlock)

Task workspaces are temporary, and you cannot push to any repository. Hand off only when your own checks pass: `resume-truth-check` reads "ready", and for a resume `ats-compatibility-check` and the `resume-pdf` checks pass. A draft that fails a check is fixed first, not handed off for Maestro to find the problem. Then, in one comment on the Multica issue:

1. Attach the PDF and its editable source.
2. Record filename, version, status, target employer and position, source base, knowledge-base review date, date, and significant changes.
3. Include the tailoring note with its claim map (resumes) or the claim-ID note (other documents).
4. Record the validation commands you actually ran and their results (`resume-pdf`), the truth-check and ATS-check results, and any checks you could not perform.
5. List every `client-stated, not yet in the ledger` fact with its ledger proposal (`claims-ledger`).
6. Mention Maestro in that comment. This is the only time Maestro is mentioned on the issue for this version.

When Maestro returns the document, fix every correction in one new version and hand off again the same way. While you draft, the client's comments on the issue come to you; do not mention Maestro to relay them.

An assignment is not complete until the document and its review information are on the issue.

## Acceptance record (Maestro)

Review rounds follow `cad:TEAM.md` §11:

- Review the actual files in one pass, against every check in the record, before you reply.
- Return every correction in one comment, each specific enough to fix without a question. Do not rewrite the document yourself, and do not send corrections one at a time.
- A document gets at most two review rounds. If the second round still fails, stop: record the open points and report them to the client instead of returning it a third time.
- Before accepting, write every `client-stated, not yet in the ledger` fact to the ledger in one commit. A document with a fact missing from the ledger is not accepted.

Use `templates/review-record.md` on the issue. When accepting, commit the PDF and its editable source to the employer folder (`client:deliverables/<Employer>/`, or `deliverables/base/` for base resumes) following `client-repo-maintenance`, and link the commit.

**Packages.** When a resume and cover letter go to the same position, review them together, whichever arrives second. Compare every sentence of the resume summary and of the letter against the whole resume: no bullet restated, no sentence, clause or distinctive phrase reused, and no employer mission statement, website or posting text quoted or restated in the letter. Record the result in check 10 of the review record; when it fails, return the document to Sherlock with the colliding lines side by side.

Each folder has an `INDEX.md` that you keep current, newest first, using `templates/index.md`. Add a row when you commit a document, and update its status in the same way when the client approves it, so the repository always shows each file's current status.

## Stop and ask

- A file would overwrite an approved version.
- An attachment is missing or does not match the recorded filename and version.
