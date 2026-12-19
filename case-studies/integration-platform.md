# Agency Assistant: AI sales platform for an Upwork agency

Upwork sales workflow

![Conceptual illustration](../assets/portfolio/upwork-cover-v2.png)

I built and run the internal platform an Upwork agency uses for its sales work. It finds matching jobs, assesses them with AI, prepares proposal drafts from approved project evidence, sends reviewed proposals through Upwork and keeps client conversations in one inbox.

## User problem

A small sales team has to watch several saved searches, decide which jobs are worth the Connects, write a letter that cites real work, send it from the right account and notice when a client answers. Job details change while a draft is being prepared, and a duplicated or misdirected proposal costs money and reputation. The team needs to see what each draft was based on, keep their corrections when a background task finishes and know whether a proposal was delivered.

## Practical benefit

New jobs arrive from scanners and email alerts already assessed, each with a written reason and a draft that points to the project records behind its claims. A reviewer edits the text and sends it in one step, and manual corrections stay separate from the original AI output. Client replies appear in a shared inbox with a Telegram notice; the same screen offers reply drafts and follow-up plans. If preparation stops or a send cannot be confirmed, the job shows that state and waits for a person instead of being retried. The owner follows the funnel from job found to contract in a report fed by the platform.

## Implementation

**My role:** Independent developer — backend, operator UI, integrations, analytics warehouse, testing, releases and production support

**Technology:** JavaScript ES modules, Node.js 20+, Express5, PostgreSQL/pg, React, TypeScript, Vite, Upwork GraphQL API, Model Context Protocol SDK, OAuth2.1/PKCE, OpenAI Responses API, Zod/JSON Schema, Telegram Bot API, IMAP email intake, Looker Studio, HTML/CSS and vanilla JavaScript, Docker.

## Architecture

![Simplified implementation architecture](../assets/portfolio/upwork-architecture.svg)

Simplified implementation diagram, not a screenshot of production infrastructure.

## Engineering decisions

### Search the way the API actually behaves

Real requests showed that boolean operators work only in capitals, that matching is looser than the query reads and that one rate filter silently drops jobs with no stated rate. Scanners therefore send a tested query and keep their own versioned rules for budget, client history and countries as the guarantee. A test search shows what a change would return without saving anything, and search sightings are stored apart from fully read job details so a partial result cannot replace authoritative fields.

### Make long-running preparation reproducible

Added a durable run ledger with pinned input and policy hashes, version checks, ownership and ordered stages. Interrupted runs remain visible. A draft can be traced back to the specific job facts, profile, rule version and portfolio evidence used to create it.

### Validate AI output against server-owned evidence

The model selects permitted evidence identifiers. The server resolves the original quotes and applies domain rules after schema validation. Unsupported experience, missing sources and unknown commitments remain blocked or explicitly unknown; human corrections are stored separately from original model output. The team's corrections feed back in two ways: they calibrate later assessments, and rule changes proposed by the AI take effect only after a person approves them.

### Separate preparation, approval and remote delivery

Built immutable application packages, account-scoped previews, duplicate-send locks and delivery states that distinguish acknowledgement, verified delivery and unknown outcomes. A saved claim pins the job before the request leaves, and delivery is confirmed by reading the proposal back from Upwork. An explicit refusal, such as an insufficient Connects balance, releases the job once a fresh read confirms nothing was delivered; an unconfirmed result keeps it locked until someone checks. The UI preserves unsaved manual text and rejects stale asynchronous responses.

### Notice a client's reply and answer from one place

After one first reply was noticed 17 hours late, new conversations get priority and the newest ones are checked every minute; the Telegram notice names the client, the job and the message. The inbox links each conversation to its job, drafts replies from the team's notes, keeps follow-up plans and creates Upwork meeting requests through a preview-and-confirm step.

### Bind authentication to the correct connection

Implemented OAuth discovery and PKCE, encrypted per-connection token storage, account-to-connection routing and single-flight refresh. Concurrent requests share the same refresh operation instead of racing a rotating refresh token.

### Treat persistence uncertainty as a state, not a retry instruction

Used transactional PostgreSQL updates, a locked metadata row and revision-aware snapshots. If a COMMIT response becomes ambiguous, the store stops and requires reconciliation instead of silently falling back to old JSON or replaying a write.

### Keep memory and the event loop bounded as data grows

The saved state grew to hundreds of megabytes, and code that read or rewrote all of it stalled requests and could exhaust the heap. I replaced those paths with scoped reads and writes that touch one record and an allow-list of fields inside a single transaction. A log line names any caller that still loads everything, and a stall watcher with CPU profiles found a background poll that blocked the server every 35 seconds.

### Keep analytics apart from the application

Reporting runs on a separate PostgreSQL service with raw, core and report layers, so analytical queries never compete with the application. Hourly and nightly jobs load proposals and jobs through a read-only export route and contracts and payments from Upwork; history back to 2024 was loaded and verified. A read-only role over TLS serves a Looker Studio report: the funnel by month, scanner, freelancer and source, AI versus manual qualification, contracts and revenue.

### Release in small steps with a way back

Before each production step I compare hashes of the live files with the expected baseline, take a backup and prepare a rollback; afterwards I exercise the changed function on production and restore what the check touched. Heavy checks run in capped disposable containers. When one release reintroduced a whole-state read and the service ran out of memory, the prepared rollback restored it about four minutes later. Since then a new store write is first proven in a throwaway PostgreSQL loaded with a copy of the needed rows, on a network with no outside access.

## Interface and workflow

![Actual full application interface with synthetic data: a work profile and its pinned preparation policies.](../assets/portfolio/upwork-work-profile-full-app-synthetic.png)

Actual full application interface with synthetic data: a work profile and its pinned preparation policies.

![Actual current Jobs interface with synthetic data: saved job records, preparation state and explicit review steps.](../assets/portfolio/upwork-jobs-list-demo.png)

Actual current Jobs interface with synthetic data: saved job records, preparation state and explicit review steps.

![Actual current operator workspace with synthetic portfolio data: job discovery and preparation state. No live accounts or external actions.](../assets/portfolio/upwork-jobs-workspace-demo.png)

Actual current operator workspace with synthetic portfolio data: job discovery and preparation state. No live accounts or external actions.

![Actual current portfolio library with synthetic cases and evidence boundaries. No live client records.](../assets/portfolio/upwork-portfolio-library-demo.png)

Actual current portfolio library with synthetic cases and evidence boundaries. No live client records.

![Actual current dashboard with synthetic workflow data. Displayed counts are demonstration values.](../assets/portfolio/upwork-dashboard-demo.png)

Actual current dashboard with synthetic workflow data. Displayed counts are demonstration values.

![Actual job-list renderer with synthetic workflow states; draft, review and delivery states remain distinct.](../assets/portfolio/upwork-job-workflow-states-synthetic.png)

Actual job-list renderer with synthetic workflow states; draft, review and delivery states remain distinct.

![Actual chat component with synthetic participants and an explicit recipient-review step.](../assets/portfolio/upwork-chat-exact-recipient-review-synthetic.png)

Actual chat component with synthetic participants and an explicit recipient-review step.

![Actual original-result component with synthetic portfolio data, separate from human corrections.](../assets/portfolio/upwork-renderer-demo.png)

Actual original-result component with synthetic portfolio data, separate from human corrections.

## Validation and scope

- **6,054 passing tests.** Local run of the main suite dated 19 December 2026, 6,055 tests in total. The earlier saved run of 6 November 2026 recorded 5,388 passing tests.
- **200+ logged production deploys in 15 days.** Between 5 and 19 December 2026 the deploy log records more than 200 numbered steps with what changed and how it was checked. In the later steps a restart reported healthy in about eight seconds.
- **In daily use by the agency.** As of 19 December 2026 the platform had recorded 12,000+ job postings and about 3,900 AI preparation runs since 23 October, and 88 proposals had been delivered with the result verified by reading it back from Upwork. These are internal records, not outcome claims.
- **A bounded performance experiment.** For one saved record, payload size changed from 545,987 to 71,343 bytes. Median read time changed from 2,300.4 to 1,325.7 ms across three GET requests before and after. This is a single-record comparison, not a production-wide benchmark.

Proposals leave only through Upwork's own interfaces. A person reviews each one, except on one email-alert route where the team approved automatic sending under fixed rules; automatic sending per scanner is built but switched off. A prepared package, an acknowledged request and an independently verified remote result remain separate states. Shared operator authentication and a single application instance with process-local coordination are current architectural constraints. Win rates and revenue are not claimed.

Application source is private. This public case describes a sanitized architecture; screenshots use synthetic data.

Test, deploy and usage figures are dated records.

[All selected work](../README.md) · [Visual portfolio](../index.html)

Updated 19 December 2026. Cover: conceptual illustration.
