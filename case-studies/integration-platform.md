# Agency Assistant

AI-assisted sales operations

![Conceptual illustration](../assets/portfolio/upwork-cover-v2.png)

I built and run an Upwork agency’s internal sales platform. It finds opportunities, checks whether the work matches the team’s experience and prepares a proposal for review. The sales team can check sources, edit a draft and follow client conversations in one inbox.

## User problem

The agency works across several profiles. A reviewer needs to know which account will send the proposal and which past project supports each claim. Sending twice costs money, and a timeout can leave the result unclear.

## Practical benefit

A reviewer can trace a draft back to its sources and keep manual edits while new data arrives. The system checks delivery with Upwork and blocks a second attempt if the outcome is unclear. The team can follow replies in a shared inbox and track the sales pipeline in Looker Studio.

## Implementation

**My role:** Sole developer covering backend services, operator interfaces, analytics, releases and production support

**Technology:** JavaScript ES modules, Node.js 20+, Express 5, PostgreSQL/pg, React (search management), TypeScript, Vite, Upwork GraphQL API, Model Context Protocol SDK, OAuth with PKCE, OpenAI Responses API, Zod/JSON Schema, Telegram Bot API, IMAP email intake, Looker Studio, HTML/CSS and vanilla JavaScript, Docker.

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

As the dataset grew, loading the whole application state for an edit could block other requests. I narrowed frequent reads and writes to the records and fields each screen needed, kept revision checks inside transactions, and logged remaining full reads. CPU profiling also exposed a background poll that kept rechecking unchanged drafts.

### Keep analytics apart from the application

I restored a 17-month gap in the agency’s sales history and checked overlapping records for duplicates. A separate PostgreSQL warehouse imports updates hourly and powers a Looker Studio report covering more than 10,000 historical proposals from the agency’s different sources.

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

- **Team Review in 1.5 seconds.** On 12 December 2026 the view returned the same data in 1.5 seconds after targeted reads replaced full-state loading. Earlier measurements were 17.5–19.3 seconds.
- **Drafts and delivery.** By 19 December 2026 the platform had logged over 12,000 jobs. It recorded about 3,900 preparation runs since 23 October and verified 88 submissions through Upwork.
- **Regression testing.** I tested interrupted submissions, repeated clicks and concurrent edits. Storage tests run against an isolated PostgreSQL instance. The development and production branches have separate test suites.
- **Releases and recovery.** For production changes I checked the current version, prepared backups and rollback scripts, and verified the changed behavior after deployment.

Reviewers approve submissions, with one rules-based exception for email alerts. When a request is acknowledged, the application checks Upwork separately to verify delivery. The service runs on a single application instance.

Private application. Screenshots use synthetic data. Measurements refer to the specific checks described here.

[All selected work](../README.md) · [Visual portfolio](../index.html)

Updated 19 December 2026. Cover: conceptual illustration.
