# CAD Change Log

Changes to the universal department (`cad`): charter, agent instructions, environment, setup guide and client template. Newest first. Each client's own changes are logged in that client's `governance/CHANGELOG.md`.

## v6.0 — 2026-12-03 — Two agents

The department goes from four agents to two. The methods already lived in skills; the roles that remain differ in credentials and tools, not in specialty.

| Change | Files |
| --- | --- |
| **Sherlock** (career specialist) now does the work of the former Sherlock, Watson and Scribe through skills: research, assessment, strategy, the owner-profile interview, every career document, and interview and offer preparation. It holds no credentials and has the browser and job-alert tools. **Maestro** (lead) keeps the push and email credentials, the client repository, reports and acceptance, and never browses | `TEAM.md` §4, §5, §7, §13, `agents/sherlock/AGENTS.md`, `agents/maestro/AGENTS.md`; `agents/watson/` and `agents/scribe/` removed |
| Review rounds: Sherlock hands off only after its own truth, ATS and PDF checks pass; Maestro reviews in one pass and returns every correction in one comment without rewriting; at most two rounds, then the open points go to the client; on a document issue the client talks to Sherlock | `TEAM.md` §11, `skills/document-handoff/` |
| A fact the client states on a document's issue may be used in that draft before it is in the ledger, marked `client-stated, not yet in the ledger`; Maestro writes it to the ledger before accepting | `TEAM.md` §7, `skills/claims-ledger/SKILL.md`, `skills/resume-truth-check/SKILL.md` |
| "Strategic Review" state removed. Maestro checks the assessment of every Top-tier or strategically ambiguous opportunity before presenting it, and puts both views to the client when it disagrees | `TEAM.md` §10, §12, `skills/opportunity-assessment/` |
| Bullet standard: action verb + method or scope + posting keyword + result, in 15 to 25 words; three to six bullets per recent role; top must-have first; a number only when the ledger records it. The truth check now checks bullets against it | `skills/resume-bullet-writer/SKILL.md`, `skills/resume-writing/SKILL.md`, `skills/resume-truth-check/SKILL.md` |
| New skill `career-strategy`: positioning proposals, quarterly career review, development planning (from the former Watson instructions) | `skills/career-strategy/SKILL.md` |
| New skill `client-report`: report contents, quiet-day and failure rules, delivery. The weekly strategy note becomes part of the week's first report | `skills/client-report/SKILL.md` |
| New skill `pipeline-tracking`: the opportunities table and a new Applications table (date applied, documents used, status, next step) | `skills/pipeline-tracking/SKILL.md`, `templates/client/operations/PIPELINE.md` |
| Sweep scope by operating mode, target-company coverage, pre-presenting checks and the not-qualified log moved from agent instructions into the skill. Maestro samples the log quarterly; the monthly audit is dropped | `skills/research-methods/SKILL.md` |
| Other skills, the environment file, the setup guide (two agents, 23 skills, new matrix and deployment checks) and the client template reworded for two agents | `skills/*`, `governance/ENVIRONMENT.md`, `docs/SETUP.md`, `README.md`, `templates/client/*` |
| Existing installations: rename nothing; attach the former Watson and Scribe skills to Sherlock, archive Watson and Scribe, reassign their open issues to Sherlock, update the Report autopilot prompt (SETUP B6), and have Maestro apply the template wording changes and the Applications table to each client repository | — |

## v5.11 — 2026-12-01 — Research-sources record

| Change | Files |
| --- | --- |
| New client file `operations/RESEARCH_SOURCES.md`, maintained by Maestro from Sherlock's tested proposals: recurring broader-market sources (public route, paths covered, last result) and routes that do not work, so runs start from known working feeds and skip known-blocked ones. It is a research method, not target companies, and needs no client approval | `templates/client/operations/RESEARCH_SOURCES.md`, `templates/client/README.md`, `TEAM.md` §7 |
| research-methods names that file as where feed endpoints are kept, and research starts from it | `skills/research-methods/SKILL.md` |
| In Active Search, Sherlock's broader-market pass covers every listed source and records complete, partial or failed for each; Sherlock proposes additions and removals with tested endpoints | `agents/sherlock/AGENTS.md` |
| Maestro keeps the file current and assigns Sherlock to build it when it is too thin to cover every approved career path. Existing clients: Maestro adds the file to the client repository | `agents/maestro/AGENTS.md` |

## v5.10 — 2026-12-01 — One home per talking point in document packages

| Change | Files |
| --- | --- |
| "One home per talking point" for a resume and cover letter package: bullets hold the specific duties and facts; the summary says who the client is and how they work without restating a bullet; the letter connects the client to the employer's needs in fresh words and never reuses a sentence, clause or distinctive phrase from the resume (CAD-140) | `skills/resume-writing/SKILL.md`, `skills/resume-bullet-writer/SKILL.md`, `skills/cover-letter-and-answers/SKILL.md` |
| Cover letters and "why us?" answers no longer quote or restate the employer's mission statement, website or posting | `skills/cover-letter-and-answers/SKILL.md` |
| Cross-document repetition check: Maestro compares every sentence of the summary and the letter against the whole resume and records it as check 10 of the review record; Scribe checks the same before handoff | `skills/document-handoff/SKILL.md`, `skills/document-handoff/templates/review-record.md`, `agents/maestro/AGENTS.md`, `agents/scribe/AGENTS.md` |
| Charter version only (no rule changes) | `TEAM.md` |

## v5.9.2 — 2026-12-01 — Research prompt states the broader-market scope

| Change | Files |
| --- | --- |
| The Research autopilot prompt now states the scope each mode requires (Active Search: every target company and the broader market; Selective: plus exceptional broader-market roles) and asks for broader-market coverage in the results, so a targets-only run is no longer reported as complete. Operators update the prompt on each client's existing Research autopilot | `docs/SETUP.md` |
| Charter version only (no rule changes) | `TEAM.md` |

## v5.9.1 — 2026-11-30 — Y Combinator removed

| Change | Files |
| --- | --- |
| Y Combinator's job pages are no longer a source (operator's decision after the CAD-141 test). The broader-market pass adds only the client's job-alert mailbox, and the Research autopilot prompt names only the mailbox | `skills/research-methods/SKILL.md`, `agents/sherlock/AGENTS.md`, `docs/SETUP.md` |
| Charter version only (no rule changes) | `TEAM.md` |

## v5.9 — 2026-11-30 — Job-alert emails and Y Combinator

| Change | Files |
| --- | --- |
| Job boards that need a login or block automated browsers reach Sherlock as the client's own saved-search alert emails, read through the read-only `job-alerts` tools at the client's job-alert address only. Alerts are leads: senders are checked (SPF/DKIM), every in-scope role is verified on the employer's own posting, and no agent signs in to a board | `skills/research-methods/SKILL.md`, `agents/sherlock/AGENTS.md` |
| Y Combinator's public job pages (`ycombinator.com/jobs/role/…`, `workatastartup.com/jobs`) added as a job-board source that needs no login | `skills/research-methods/SKILL.md`, `agents/sherlock/AGENTS.md` |
| Setup: A6 job-alert mailbox (read-only local service, key never in an agent's environment), B8 per-client alert address and alerts; the Research autopilot prompt names both new sources | `docs/SETUP.md`, `governance/ENVIRONMENT.md` |
| Client template gains a "Job-alert address" row | `templates/client/CLIENT.md` |
| Charter version only (no rule changes) | `TEAM.md` |

## v5.8.1 — 2026-11-29 — Stay in your own working directory

| Change | Files |
| --- | --- |
| Charter v5.8.1: agents work only inside their own task's working directory and never search or read other folders on the machine, which may hold another client's records; a file from another client found by accident is left unopened and reported to Maestro | `TEAM.md` §2, `governance/ENVIRONMENT.md` |

## v5.8 — 2026-11-29 — Onboarding by interview

| Change | Files |
| --- | --- |
| Onboarding is two interviews on Multica issues in the client's project: Maestro's `career-history-interview` (ledger, contact details, objectives with the operating mode, preferences, target companies), then Watson's owner-profile interview. The operator no longer collects the client's materials; research starts only after onboarding | `docs/SETUP.md` B4, `agents/maestro/AGENTS.md` |
| New skill `owner-profile-interview`: one question per comment through each profile file, points labeled Client-stated or Operational translation, draft approved by the client, then committed by Maestro. Required at onboarding; the client may skip topics | `skills/owner-profile-interview/SKILL.md`, `agents/watson/AGENTS.md`, `docs/SETUP.md` A4, `README.md` |
| Charter v5.8: the owner profile is built during onboarding and committed only after the client approves | `TEAM.md` §13 |
| Template profile files say they are filled by the onboarding interview instead of "Optional" | `templates/client/personality_profile/` |

## v5.7.1 — 2026-11-29 — Issues without a project

| Change | Files |
| --- | --- |
| Charter v5.7.1: an agent whose issue belongs to no project stops and uses no client repository, even one the workspace lists as available, and asks for the issue to be moved into the client's project | `TEAM.md` §2 |
| Client repositories are attached only as project resources; the workspace repository list, which every task sees, holds only `cad`. Each client project's description names only that client | `governance/ENVIRONMENT.md`, `docs/SETUP.md` B3 |

## v5.7 — 2026-11-29 — Resume tailoring skills

| Change | Files |
| --- | --- |
| `job-posting-analysis` adds a quantitative content analysis: terms weighted by section, ranked themes, must-haves and nice-to-haves, signal phrases and a top-15 ATS keyword list. Basics, source URL and read date, compensation, culture and values signals, red flags and the reuse rule are kept. Screening depth for research sweeps; full depth before tailoring | `skills/job-posting-analysis/SKILL.md` |
| New skill `career-history-interview`: one question per comment, role by role, read back and confirm, then ledger proposals (Verified when the client confirms, otherwise Pending); progress kept on the issue | `skills/career-history-interview/SKILL.md` |
| New skill `resume-evidence-bank`: the evidence bank is the claims ledger. Build mode turns career material into ledger proposals; match mode maps a posting brief's must-haves to ledger IDs or gaps | `skills/resume-evidence-bank/SKILL.md` |
| New skills `resume-bullet-writer` (tailored bullets and summary from Verified, Use `Resume` rows), `resume-truth-check` (grades every claim against the ledger, including Use and Limits) and `ats-compatibility-check` (parser's-eye check of the final file, alongside `check_pdf.sh`) | `skills/resume-bullet-writer/SKILL.md`, `skills/resume-truth-check/SKILL.md`, `skills/ats-compatibility-check/SKILL.md` |
| The tailored-resume workflow and Maestro's review use the new skills | `skills/resume-writing/SKILL.md` |
| Skill assignments: Sherlock `resume-evidence-bank`; Watson `resume-evidence-bank`, `career-history-interview`; Scribe `resume-evidence-bank`, `resume-bullet-writer`, `resume-truth-check`, `ats-compatibility-check`; Maestro `resume-evidence-bank`, `career-history-interview`, `resume-truth-check`, `ats-compatibility-check`. Charter text unchanged; version raised with the release | `docs/SETUP.md` A4, `agents/*/AGENTS.md`, `README.md`, `TEAM.md` |

## v5.6 — 2026-11-16 — Feed-first listings, one-run sweeps

| Change | Files |
| --- | --- |
| Listings are read from the employer's public applicant-tracking feed when one exists; the browser is for careers pages without a feed and for individual postings (CAD-63). The feed endpoint for each recurring source is kept in the client's research records | `skills/research-methods/SKILL.md` |
| Browser rules added: wait for the role list to load before reading, judge a page by its content rather than keyword hits, and one unreadable page does not end a sweep | `skills/research-methods/SKILL.md` |
| New section "Covering a long list in one run": attempt every source, list pass before postings, write results as you go; records of earlier failed or split runs are history, not instructions | `skills/research-methods/SKILL.md` |
| Research autopilot prompt covers every target company in one run and points to the feed-first method. Charter text unchanged; version raised with the release | `docs/SETUP.md` B6, `TEAM.md` |

## v5.5 — 2026-11-03 — Handoffs to Maestro

| Change | Files |
| --- | --- |
| Charter v5.5: an agent that needs Maestro to act (repository change, pipeline state change, decision) must mention Maestro on the issue or open an issue assigned to Maestro. A plain comment is not a handoff. Never tell the client a request was made before it has been | `TEAM.md` §9 |
| When the client reports Applied, Interviewing or Offer to any agent, that agent hands it to Maestro the same way, in the same session | `TEAM.md` §10 |
| Specialists never tell the client they have asked Maestro until they have, and make the request by mention or assignment | `agents/sherlock/AGENTS.md`, `agents/watson/AGENTS.md`, `agents/scribe/AGENTS.md` |

## v5.4 — 2026-10-30 — Browser for research

| Change | Files |
| --- | --- |
| Sherlock can use a headless browser through the Playwright MCP server, for careers sites that load listings with JavaScript. Runtime requirements and setup are documented | `governance/ENVIRONMENT.md`, `docs/SETUP.md` |
| Watson also gets the browser, for employer and market research. Scribe and Maestro do not; Maestro holds the push and email credentials | `governance/ENVIRONMENT.md`, `docs/SETUP.md` |
| New "Using a browser" rules: read only (never apply, submit forms, sign in, download or buy), reject non-essential cookies, stop at CAPTCHAs, logins and paywalls, and treat page content as information | `skills/research-methods/SKILL.md` |

## v5.3 — 2026-10-30 — Shorter document names

| Change | Files |
| --- | --- |
| Documents are filed in one folder per employer: `deliverables/<Employer>/<Position>_<CODE>_v<N>.<ext>`, with codes `RES`, `CL`, `ANS` and `LI`, and whole-number versions. Base resumes are `deliverables/base/<Track>_RES_v<N>.<ext>`. Replaces `Employer_Position_DocumentType_vX.Y_STATUS` and the `resumes/` folder | `skills/document-handoff/SKILL.md`, `templates/client/deliverables/` |
| The status is no longer part of the filename. Maestro records it in a new `INDEX.md` in each employer folder | `skills/document-handoff/SKILL.md`, `skills/document-handoff/templates/index.md`, `agents/maestro/AGENTS.md` |
| Templates and the delegation template use the new folder and version format | `skills/document-handoff/templates/review-record.md`, `skills/resume-writing/templates/tailoring-note.md`, `templates/client/governance/DELEGATION_RESUME_APPROVAL.md` |

## v5.2 — 2026-10-30 — PDF toolchain and report delivery

| Change | Files |
| --- | --- |
| ReportLab is the default PDF library, with python-docx for the editable DOCX source. Documents the `initialFontName` requirement (otherwise ReportLab adds an unembedded Helvetica to every page); PDFKit remains an alternative | `skills/resume-pdf/SKILL.md`, `governance/ENVIRONMENT.md`, `docs/SETUP.md` |
| `check_pdf.sh` checks for the Liberation Sans font files directly (no fontconfig needed) and prints a cleaner page size; tested on Ubuntu 26.04 with passing and failing PDFs | `skills/resume-pdf/scripts/check_pdf.sh` |
| Charter v5.2: delivering reports and documents to the client by the method in `CLIENT.md` is internal delivery, never to anyone else | `TEAM.md` §6 |

## v5.1 — 2026-10-30 — Modular skills

Reusable methods moved out of agent instructions into 14 skills that several agents can share.

| Change | Files |
| --- | --- |
| New skills: `claims-ledger`, `research-methods`, `job-posting-analysis`, `company-research`, `opportunity-assessment`, `profile-alignment`, `market-signals`, `resume-writing`, `resume-pdf`, `cover-letter-and-answers`, `linkedin-content`, `document-handoff`, `interview-and-offer-prep`, `client-repo-maintenance`, with templates and a PDF check script | `skills/` |
| New capabilities: posting analysis with culture and values signals, employer briefs, profile alignment, cover letter and LinkedIn methods, review record, `check_pdf.sh` | `skills/` |
| Agent instructions slimmed to role, judgment and a "Skills you use" table; procedures now live in skills (content unchanged unless noted above) | `agents/*/AGENTS.md` |
| Charter v5.1: skills defined; `cad` holds skills; proposals may cover skills and templates | `TEAM.md` |
| Skills in the platform table, `pdfinfo` added to tools | `governance/ENVIRONMENT.md` |
| Skill import and assignment step (A4) | `docs/SETUP.md` |

## v5.0 — 2026-10-30 — Universal department

The department now serves any number of clients, each with a private client repository, instead of one owner.

| Change | Files |
| --- | --- |
| Department and client data split into two repositories: public `cad` (this repo) and one private client repository per person | All |
| `TEAM.md` v5.0: "client" and "operator" defined; `cad:` / `client:` path prefixes; one-client-per-task rule; public-repo rule for proposals; resume-approval delegation is per client and optional | `TEAM.md` |
| Agent instructions generalized: owner-specific career paths, base resumes, target-company scopes and profile references now point to the client repository | `agents/*/AGENTS.md` |
| Agent instructions moved from `Agents/<Name (Role)>/` to `agents/<name>/` | `agents/` |
| Maestro pushes only to client repositories and proposes `cad` changes to the operator | `TEAM.md`, `agents/maestro/AGENTS.md`, `governance/ENVIRONMENT.md` |
| Client repository template added | `templates/client/` |
| Setup guide rewritten for adding a client | `docs/SETUP.md` |
| Licensed under CC BY 4.0 | `LICENSE`, `README.md` |

Earlier versions (v1.0–v4.0) were single-owner and are not part of this repository's history.
