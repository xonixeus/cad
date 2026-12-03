# CAD Setup Guide

**For the operator.** How to run the Career Advancement Department on [Multica](https://github.com/multica-ai/multica) and add a client. Each step says how to check it worked.

## Part A — One-time setup

### A1. Runtime

Run the agents on a Multica runtime that supports per-agent environment variables and the `multica` CLI inside tasks (Claude Code works). Sherlock also needs Liberation Sans fonts, the poppler PDF tools, and ReportLab and python-docx to produce documents. On Ubuntu or Debian:

```
sudo apt install fonts-liberation poppler-utils python3-reportlab python3-docx
```

**Check:** the `resume-pdf` skill's `scripts/check_pdf.sh`, run with no arguments, prints "tools and fonts OK"; `python3 -c "import reportlab, docx"` succeeds.

**Browser for Sherlock (recommended).** Many careers sites load their listings with JavaScript, which plain web fetch cannot read. As the user the daemon runs as, install the Playwright MCP server at a pinned version and its Chromium; install Chromium's system libraries with sudo:

```
sudo apt install nodejs npm
mkdir -p ~/.local/share/playwright-mcp && cd ~/.local/share/playwright-mcp
npm init -y && npm install --save-exact @playwright/mcp@<version>
sudo node_modules/.bin/playwright install-deps chromium
node_modules/.bin/playwright install chromium
```

Then attach it to Sherlock from a JSON file (mode 0600). Do not attach it to Maestro, which holds the push and email credentials:

```json
{"mcpServers":{"playwright":{"command":"<home>/.local/share/playwright-mcp/node_modules/.bin/playwright-mcp","args":["--headless","--isolated","--browser","chromium","--output-dir","<home>/.cache/playwright-mcp-output"]}}}
```

```
multica agent update <sherlock-id> --mcp-config-file browser-mcp.json
```

**Check:** an issue asking Sherlock to list its `mcp__playwright` tools and open a JavaScript-rendered careers board returns the board's real role titles.

### A2. The `cad` repository

Fork or copy this repository. Register it in Multica (**Settings → Code**). If it is public, agents can read it without credentials.

### A3. Agents

Create the two agents and paste the **entire** contents of each file into its Instructions field:

| Agent | Instructions file | Model | Credentials | Browser and mailbox tools |
| --- | --- | --- | --- | --- |
| Maestro | `agents/maestro/AGENTS.md` | The strongest model you have | Push (client repositories only) and email sending | None |
| Sherlock | `agents/sherlock/AGENTS.md` | A capable, cheaper model | None | Yes (A1, A6) |

Keep this split: never give one agent both the credentials and the browser.

Each file tells its agent to read `TEAM.md` from `cad` first, so the charter does not need to be pasted. When you change `TEAM.md` or an `AGENTS.md`, paste the new version into that agent's Instructions field.

### A4. Skills

Import each folder in `skills/` as a workspace skill, from its GitHub URL, then attach it to the agents marked below:

```
multica skill import --url https://github.com/<owner>/cad/tree/main/skills/<name>
multica agent skills add <agent-id> --skill-ids <skill-id>,<skill-id>,…
```

| Skill | Sherlock | Maestro |
| --- | :-: | :-: |
| `claims-ledger` | ✓ | ✓ |
| `research-methods` | ✓ | |
| `job-posting-analysis` | ✓ | |
| `company-research` | ✓ | |
| `opportunity-assessment` | ✓ | ✓ |
| `profile-alignment` | ✓ | |
| `market-signals` | ✓ | |
| `resume-evidence-bank` | ✓ | ✓ |
| `resume-writing` | ✓ | ✓ |
| `resume-bullet-writer` | ✓ | |
| `resume-truth-check` | ✓ | ✓ |
| `ats-compatibility-check` | ✓ | ✓ |
| `resume-pdf` | ✓ | ✓ |
| `cover-letter-and-answers` | ✓ | ✓ |
| `linkedin-content` | ✓ | |
| `interview-and-offer-prep` | ✓ | |
| `document-handoff` | ✓ | ✓ |
| `owner-profile-interview` | ✓ | |
| `career-strategy` | ✓ | |
| `career-history-interview` | | ✓ |
| `client-repo-maintenance` | | ✓ |
| `client-report` | | ✓ |
| `pipeline-tracking` | | ✓ |

Sherlock has 19 skills and Maestro 13.

When you change a skill in `cad`, run `multica skill refresh <skill-id>` (or **Update** on the skill page). Agent assignments are kept. Give temporary specialists only the skills their task needs.

**Check:** each agent's **Skills** tab lists its skills.

### A5. Git credentials

- **Read access (all agents):** the runtime's git credentials must be able to read every client repository. For example, one read-only deploy key per client repository, or a read-only token.
- **Push access (Maestro only):** give only Maestro a credential that can push to client repositories, for example a fine-grained GitHub token with **Contents: Read and write** on the client repositories, stored in Maestro's agent environment variables (for example `GH_TOKEN`) and supplied to git by a credential helper. Never give Maestro push access to `cad`.

**Check:** a task run by Sherlock can read a client repository but a push fails; a task run by Maestro can push.

### A6. Job-alert mailbox (optional)

Job boards that need a login or block automated browsers (LinkedIn, Indeed, ZipRecruiter, FlexJobs and others) reach Sherlock as the client's own saved-search alert emails. Set up once (`governance/ENVIRONMENT.md`, "Job-alert mailbox"):

1. Enable receiving on a mail subdomain at an inbound-capable provider and publish its MX record there. Use a subdomain without other MX records.
2. Create an API key that can read received mail. Store it only in the local service's root-only configuration, never in an agent's environment.
3. Run the local service and attach the `job-alerts` MCP server to **Sherlock only**.

**Check:** Sherlock's `list_job_alerts` returns `OK` for an allowlisted address and `ADDRESS_NOT_ALLOWED` for any other.

## Part B — Add a client

### B1. Consent

Get the client's agreement before storing their career history, contact details or profile. Tell them where the data lives (the client repository, Multica, and the model provider your runtime uses).

### B2. Create the client repository

1. Create a **private** repository, for example `cad-alex`.
2. Copy everything in `templates/client/` into its root and push.
3. Fill in `CLIENT.md` with the client.

**Check:** the repository shows `CLIENT.md`, `governance/`, `knowledge/`, `personality_profile/`, `operations/`, `deliverables/` and `scripts/`.

### B3. Create the client's project

Create a project (for example **CAD: Alex**) and add two resources: `cad` and the client repository, both on `main`. If the client will use base resumes, add one project per base, linked to the same two repositories. Give the project a description that names only this client.

Do not add client repositories to the workspace's repository list (`multica repo add`): tasks on issues without a project see that list. Only `cad` belongs there.

Every issue for this client must belong to one of their projects so the agent gets the right repositories.

### B4. Onboard the client

The client is onboarded by two interviews, in this order. Both run on Multica issues in the client's project, one question per comment. If the client uses Multica, subscribe them to both issues and they answer there; otherwise you relay their answers. Don't collect the client's materials yourself: Maestro asks for any document it needs during the interview.

**1. Career history (Maestro, `career-history-interview`).** Create an issue in the client's project, assigned to Maestro:

> Onboard this client. Read `client:CLIENT.md` and the README of every folder in the client repository. Interview the client on this issue with the `career-history-interview` skill to build `knowledge/CLAIMS_LEDGER.md` (and `SOURCE_REGISTER.md` for any document they share), and fill the "Contact details for documents" table in `CLIENT.md` from the confirmed "Profile and contact" rows. Then ask, one question at a time, what you need for `knowledge/CAREER_OBJECTIVES.md` (including the operating mode), `JOB_SEARCH_PREFERENCES.md` and `TARGET_COMPANIES.md`. Record a fact as Verified only when the client confirmed it; everything else stays Pending. Commit after each confirmed block. When the interview is finished, open the owner-profile issue for Sherlock (step 2) in this project and subscribe the client to it.

**2. Owner profile (Sherlock, `owner-profile-interview`). Required.** Sherlock interviews the client, drafts `personality_profile/` and gets the client's approval; Maestro then commits the approved files. The client may skip any topic, which leaves that file empty, but the interview itself is not optional. Maestro opens this issue at the end of step 1; if you open it yourself, assign it to Sherlock:

> Build this client's owner profile with the `owner-profile-interview` skill: interview the client on this issue, draft each `client:personality_profile/` file, and get the client's approval. Then ask Maestro to commit the approved files.

Onboarding is complete when both issues are done: the ledger has the client's confirmed history, the objectives, preferences and target companies are recorded, and the approved profile is committed. Then ask Sherlock for a first `POSITIONING.md` proposal (`career-strategy`), and turn on the client's autopilots (B6).

### B5. Report delivery

Choose how Maestro's reports reach the client and record it in `CLIENT.md`:

- **Multica notifications (simplest):** a standing issue in the client's project named "CAD Report", subscribed to by the client (or by you, if you relay). Maestro posts each report as a comment.
- **Email:** give Maestro an email-sending credential in its agent environment variables and record the recipient in `CLIENT.md`.

### B6. Autopilots

Create two autopilots for the client. You set the schedules; agents never define run times.

**Research** — agent Sherlock, the client's project. Prompt:

> Run your scheduled opportunity research for this project's client, in this one run, as defined in your instructions and TEAM.md. Check the current operating mode first: it decides the scope (Active Search: every target company and the broader market; Selective: every target company plus exceptional broader-market roles). Read listings as `research-methods` describes: public feed first, browser for pages without one. The broader-market pass includes this client's job-alert mailbox. Post your results on a new issue in this project titled with today's date: target-company coverage (complete, partial or failed for each company, with the reason), broader-market coverage (searches run, mailbox read and leads verified, or why it was not required), each Top-tier or Qualified opportunity with its handoff details, and any blockers. Earlier failed or split runs recorded in the pipeline are history, not instructions: attempt every company. If any part of the run could not be completed, say so plainly.

**Report** — agent Maestro, the client's project. Prompt:

> Prepare and deliver the department report for the client of this project as defined in your instructions. Use Sherlock's research issue from the latest run. If that research is missing, incomplete or failed, say so at the top of the report and do not present older research as current. Check every Top-tier or strategically ambiguous assessment before presenting it. Update `client:operations/PIPELINE.md` and commit it.

### B7. Deployment checks

Create one issue per agent in the client's project:

**Maestro:**

> Deployment check (read-only except as noted). Confirm you can read `cad:TEAM.md`, `cad:governance/ENVIRONMENT.md`, `client:CLIENT.md` and `client:knowledge/CLAIMS_LEDGER.md`. Quote one line from each. State whether a resume-approval delegation exists for this client. Then confirm write access by adding today's date and "Multica deployment check" as the first row of `client:operations/IMPROVEMENT_LOG.md`, committing, and linking the commit. Make no other changes.

**Sherlock:**

> Deployment check (read-only). Confirm you can read `cad:TEAM.md`, your own instructions in `cad:agents/`, `client:CLIENT.md` and `client:knowledge/CLAIMS_LEDGER.md`. Quote one line from each. List the skills available to you. State in two sentences what your role does and what you must never do. List your browser and `job-alerts` tools, and confirm that a push to the client repository fails. Also confirm whether Liberation Sans and the poppler tools are available in your runtime (run the `resume-pdf` skill's `check_pdf.sh` with no arguments; it reports missing tools). Make no changes.

**Check:** both quote real lines from the right client's files, Sherlock lists 19 skills and cannot push, and Maestro's commit appears in the client repository.

### B8. Job alerts (if A6 is set up)

1. Give the client a job-alert address of their own on the receiving subdomain (for example `jobs-alex@…`), add it to the service's allowlist, and record it as "Job-alert address" in `CLIENT.md`.
2. The client creates saved-search alerts with **their own** accounts on the boards they use (for example LinkedIn, Indeed, ZipRecruiter, FlexJobs), using their career paths and location preferences, sent daily or as often as the board allows, to that address. Most boards send alerts only to the account's email, so the client either changes the account's email or forwards alerts from their own mailbox with a filter. Some boards ask to confirm the address: the confirmation email arrives in the job-alert mailbox, and the operator opens its link once.
3. No agent ever signs in to a board for the client.

**Check:** after the first alerts arrive, Sherlock's next research run lists the mailbox as a source with its email count.
