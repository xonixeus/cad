# CAD — Career Advancement Department

An AI career team that runs on [Multica](https://github.com/multica-ai/multica). Two agents work for a person — the **client** — across their whole career, not just the next job:

| Agent | Role |
| --- | --- |
| **Maestro** | Lead: priorities, assignments, checking and accepting work, reports, and the client's records. Holds the push and email credentials and never browses the web. |
| **Sherlock** | Career specialist: finds and assesses opportunities, tracks market signals, proposes positioning, writes resumes, cover letters, application answers and LinkedIn content, and prepares interview and offer material. Holds no credentials. |

Two agents are enough because the methods live in skills, not in roles. The split that remains is a safety boundary: the agent that reads the open web cannot push or send, and the agent that can push and send does not read the open web.

The department prepares materials and advice. It never applies, contacts employers, or posts anything; the client decides and acts.

## How it works

The department and the people it serves are kept in separate repositories:

- **`cad` (this repository, public):** the charter every agent follows (`TEAM.md`), each agent's role (`agents/`), reusable skills shared between agents (`skills/`), the environment and setup guides, and a template for client repositories. It contains no personal data.
- **One private client repository per person** (for example `cad-alex`), created from `templates/client/`: their verified career facts (a claims ledger), objectives, preferences, target companies, owner profile, opportunity pipeline and accepted documents.

Each client gets a Multica project linked to both repositories, so the same agents tailor their work to whoever the project is for, and never mix clients.

The work is modular. The charter holds the rules that always apply, each `AGENTS.md` holds one role's responsibilities and judgment, and each skill holds one reusable method, with templates and scripts where useful:

| Skill | Purpose |
| --- | --- |
| `claims-ledger` | Read, cite and propose changes to the client's verified career facts |
| `research-methods` | Reliable sourcing, verification, coverage and honest reporting |
| `job-posting-analysis` | One structured reading of a posting: weighted keywords and themes, must-haves, pay, culture and values signals |
| `company-research` | A sourced brief on an employer |
| `opportunity-assessment` | Constraints, fit, alignment, pay, and a consistent rating |
| `profile-alignment` | Connect the client's values and work style to a role, truthfully |
| `market-signals` | Track what the market asks for and turn it into development advice |
| `resume-writing` | Bases, tailoring, content standards, the claim map |
| `resume-pdf` | ATS-safe layout, PDF production, and a validation script |
| `cover-letter-and-answers` | Employer-specific letters and application answers |
| `linkedin-content` | Profile sections and posts that follow the positioning |
| `document-handoff` | Naming, versions, statuses, handoff and review records |
| `interview-and-offer-prep` | Interview packs and negotiation briefs |
| `client-repo-maintenance` | Safe commits to client repositories and general-terms proposals for `cad` |
| `career-history-interview` | Interview the client to capture their history as ledger proposals |
| `resume-evidence-bank` | Turn career material into ledger proposals, and match a posting against the ledger |
| `resume-bullet-writer` | Tailored bullets and summary from verified facts, in the posting's language |
| `resume-truth-check` | Check every claim in a document against the ledger before it goes out |
| `ats-compatibility-check` | Check a resume file the way an applicant tracking system parses it |
| `owner-profile-interview` | Interview the client to build their owner profile for their approval |
| `career-strategy` | Positioning proposals, the quarterly career review and development planning |
| `client-report` | What each report to the client contains and how it is delivered |
| `pipeline-tracking` | The opportunity pipeline and the record of applications submitted |

Skills follow the standard `SKILL.md` format, so they can also be used outside CAD.

Principles that run through everything:

- **Evidence first.** Every claim about the client comes from the claims ledger, and only client-verified facts reach a resume.
- **The client decides.** Objectives, constraints, what to pursue, and every external action belong to the client.
- **No wasted activity.** An agent is involved only when its judgment is needed.

## Get started

Read [`docs/SETUP.md`](docs/SETUP.md). In short: set up a Multica runtime, create the two agents from `agents/`, import the skills from `skills/` and attach them, create a private client repository from `templates/client/`, link both repositories to a project, and run the deployment checks.

## Repository layout

```
TEAM.md                     Shared operating charter
agents/<name>/AGENTS.md     Role instructions (paste into each Multica agent)
skills/<name>/SKILL.md      Reusable skills (import into Multica, attach to agents)
governance/ENVIRONMENT.md   Platform, repository layout, tools and fonts
governance/CHANGELOG.md     Changes to the department
docs/SETUP.md               Setup and onboarding guide for the operator
templates/client/           Skeleton for a new client repository
```

## License

[CC BY 4.0](LICENSE). You may share and adapt this material for any purpose, including commercially, if you give appropriate credit.
