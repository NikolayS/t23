# wait.events — SPEC v0.1

## Goal & Why It's Needed

When a Postgres database slows down, engineers chase symptoms through `pg_stat_activity.wait_event`. The canonical reference today is AWS RDS's wait-event documentation — a single vendor's static page list. It is incomplete (lags recent Postgres versions), terse (often one sentence per event), and lacks the practical "what now?" guidance that turns observability into resolution. Engineers end up stitching blog posts, mailing-list threads, and source-code comments together every time.

**wait.events is a modern, extended, vendor-neutral catalog of every Postgres wait event with practical diagnosis, RCA, and mitigation guidance.** It exists because:

1. Postgres' wait-event vocabulary has grown roughly threefold over the last six major versions; no single reference tracks them all with practical context.
2. The RCA loop (notice a wait → understand what it means → find what causes it → know what to do) is where engineers waste hours. A catalog shaped around that loop saves real time.
3. Existing references are vendor-coupled (RDS, Aurora, Crunchy) and tilt toward their own platforms. A neutral catalog covering self-hosted and managed Postgres equally does not exist.

**What this is NOT** (per the interview answers, do not silently reintroduce):
- NOT an automated remediation tool. Content is read-only / advisory.
- NOT a multi-tenant SaaS. Self-serve (read the public site) or single-tenant (clone and host) only.
- NOT a non-Postgres reference. Postgres only.
- NOT an enterprise product. No SSO, RBAC, audit logs, or compliance certifications in v0.1.
- NOT an LLM chatbot. Content is human-authored and human-reviewed.
- NOT a monitoring service. v0.1 never connects to a user's database from any wait.events-hosted runtime.

## Target Users

The v0.1 must serve all four segments below, with the **backend engineer at a small/mid startup** as the design centre of gravity (this is the user whose RCA loop the catalog must compress the most):

- **Solo developers / hobbyists** running personal Postgres on a VPS who hit a slow query.
- **Backend engineers at small-to-mid startups** (no dedicated DBA) who must read `pg_stat_activity` and act. **Primary persona.**
- **DBAs / platform engineers at larger orgs** — already deeply familiar with Postgres; want the *complete* catalog (including obscure events) and citation-quality references for internal runbooks.
- **Data analysts / non-engineers** with read access to observability tooling, who need plain-language explanations.

## User Stories

1. **Solo dev — "why is my DB slow?"**
   *Persona:* Indie SaaS developer, two months of Postgres experience.
   *Action:* Notices `wait_event = ClientRead` dominating `pg_stat_activity`, googles it, lands on wait.events/event/ClientRead.
   *Outcome:* Reads a plain-language explanation, sees it is usually app-side (slow consumer, network, idle-in-transaction), gets a three-item checklist to verify, and stops blaming the database.

2. **Backend engineer — RCA during an incident**
   *Persona:* Senior backend engineer at a 30-person startup, on-call.
   *Action:* Hits `LWLock:WALWrite` waits during a write storm. Opens wait.events, scans "Common causes" and "Mitigations".
   *Outcome:* Identifies `synchronous_commit=on` + slow disk + many tiny transactions as the likely cause; chooses transaction batching as the right mitigation for this incident; cites the catalog entry in the post-mortem.

3. **DBA — building an internal runbook**
   *Persona:* DBA at a mid-size fintech, supports 40 Postgres clusters across PG 13–17.
   *Action:* Browses wait.events by category (`Lock`, `LWLock`, `IO`, `IPC`, `Timeout`, `Extension`, `BufferPin`, `Activity`, `Client`), copies markdown snippets into the company runbook, uses the JSON API to embed event summaries in an internal dashboard.
   *Outcome:* Replaces a hand-curated internal doc that was ~60% stale with a maintained external reference, with version-specific notes for PG 13–17.

4. **Data analyst — understanding a `pg_stat_activity` snapshot**
   *Persona:* Analyst with read-only access to a reporting replica.
   *Action:* Pastes a `pg_stat_activity` snapshot into the optional Snapshot Helper page (client-side parser).
   *Outcome:* Each `wait_event` row is annotated with a one-line explanation linking to the full catalog entry. No data leaves the browser. Analyst writes a credible note to engineering.

5. **Platform engineer — version diff before an upgrade**
   *Persona:* Postgres upgrade lead on a platform team.
   *Action:* Visits wait.events/changelog/pg17 to see which wait events were added, renamed, or removed between PG 16 and PG 17.
   *Outcome:* Updates internal alerting rules and runbooks before the upgrade rolls out.

## Scope (v0.1)

**In scope:**
- Full catalog of wait events for currently supported Postgres major versions: **13, 14, 15, 16, 17**.
- Per-event entry with: name, type, category, version availability, description, common causes, diagnosis steps, RCA hints, mitigation options, references with pinned source links.
- Browse by category, filter by Postgres version, full-text client-side search.
- Static site authored in Markdown with structured YAML frontmatter.
- A client-side **Snapshot Helper** that parses a pasted `pg_stat_activity` snapshot and annotates each row with catalog links. No network calls. No telemetry beyond aggregate page views.
- Public catalog JSON API at `/api/events.json` and `/api/events/<name>.json`, generated at build time, so downstream tools (CLIs, dashboards) can consume the catalog without scraping.
- Public GitHub repo with a content contribution workflow (PRs welcome).
- Both **self-hosted and managed Postgres** treated as first-class. Where managed-only quirks matter (e.g., RDS / Cloud SQL / Aurora-specific extensions or restrictions), they get a clearly labelled subsection — never the default voice.

**Out of scope (explicit, do not silently reintroduce):**
- Non-Postgres databases (MySQL, MongoDB, etc.).
- Automated changes to production — read-only / advisory only.
- Enterprise features: SSO, RBAC, audit logs, compliance certifications.
- Multi-tenant SaaS hosting. Self-serve only or single-tenant only.
- Connecting to a user's database from any wait.events-hosted runtime (no agent, no cloud connector).
- AI chat / LLM-generated answers — content is human-authored and human-reviewed in v0.1.

## Architecture

<!-- architecture:begin -->

```text
(architecture not yet specified)
```

<!-- architecture:end -->

### Components

1. **Content store** — `content/events/<event_name>.md` files, one per wait event. YAML frontmatter holds structured fields; markdown body holds prose sections.
2. **Schema validator** — JSON Schema for frontmatter; CI rejects malformed entries.
3. **Static site generator** — Astro (chosen for content-collection ergonomics, zero-JS-by-default output, and trivial deployability). Builds a static site to `dist/`.
4. **Search index** — Pagefind. Static, client-side, no server. Indexed at build time.
5. **Catalog JSON API** — Generated alongside the site: `dist/api/events.json` (full catalog) and `dist/api/events/<name>.json` (one per event). Stable schema versioned in the response.
6. **Snapshot Helper** — A single page with a client-side parser for `pg_stat_activity` text output (multiple psql formats). Pure JS, runs in browser, no backend.
7. **Source-truth importer** — Build-time script that ingests pinned Postgres source (`src/backend/utils/activity/wait_event_*.c` and `wait_event_names.txt` where present) for PG 13–17 to enumerate every event per version. Produces version manifests and a "missing entries" report so completeness is provable.

### Boundaries

- Site is fully static. No server runtime, no database, no auth, no per-user state.
- All dynamic UX (search, snapshot helper, version filter) is client-side.
- Content lives in git. Every change is a PR with reviewer plus CI checks.
- The importer is a build-time tool, never a runtime dependency.
- No external network calls from any user-facing page except the CDN serving the page itself and an opt-out-able aggregate analytics beacon.

### Key Abstractions

- **WaitEvent** — `name`, `type` ∈ {`LWLock`, `Lock`, `BufferPin`, `Activity`, `Client`, `Extension`, `IPC`, `Timeout`, `IO`}, `category`, `versions` (array of PG majors where this event exists), `description`, `causes`, `diagnosis`, `mitigation`, `references`.
- **Version manifest** — `content/versions/pg{13..17}.json`, generated by the importer; hand-edited only for overrides with a tracked reason.
- **Catalog completeness check** — set difference between version manifests and authored entries. CI fails when an event exists in a supported version but has no `published` entry, unless on an explicit known-stub allowlist.

## Implementation Details

### Data flow

1. Author opens `content/events/clientread.md`, fills frontmatter and sections.
2. CI runs: frontmatter schema validation → completeness check → internal-link check → spell/style lint.
3. Build step: importer regenerates version manifests, Astro builds HTML, Pagefind indexes pages, JSON API files emitted, `dist/` artifact ready.
4. Deploy: static output pushed to CDN (Cloudflare Pages or Netlify; choice deferred but both supported).

### Frontmatter schema (excerpt)

```yaml
name: ClientRead
type: Client
category: Network
versions: [13, 14, 15, 16, 17]
severity_hint: low
introduced_in: 9.6
deprecated_in: null
synonyms: []
related: [ClientWrite, ClientCheck]
status: published   # stub | draft | reviewed | published
last_reviewed: 2026-05-12
```

### Entry body sections (required, in this order)

1. **What it means** — one paragraph, plain English.
2. **When you'll see it** — typical scenarios that produce it.
3. **Common causes** — bulleted, ordered by frequency in practice.
4. **How to diagnose** — concrete queries (`pg_stat_activity`, `pg_locks`, `pg_stat_io`, `pg_wait_sampling` where available, OS-level tools) the reader can copy and run.
5. **Mitigations** — ordered by reversibility (config first, then schema, then app).
6. **RCA hints** — what evidence rules each cause in or out.
7. **References** — Postgres docs, source links pinned to commit SHA, notable blog posts / mailing-list threads.

Sections may be marked "n/a" for events where they don't apply, but the heading must remain so the structure is uniform.

### Content lifecycle (state transitions)

`stub` (auto-generated from importer) → `draft` (author wrote body, awaiting review) → `reviewed` (DBA-level reviewer signed off) → `published` (visible on site).

Status lives in frontmatter. The site renders only `published` entries. The completeness gate allows `stub` for explicitly listed obscure-extension events with a public "PRs welcome" stub page, but never for core events.

### Snapshot Helper algorithm

1. User pastes the text output of `SELECT pid, wait_event_type, wait_event, state, query FROM pg_stat_activity` (or `\x` expanded output).
2. Parser auto-detects format (default tabular, `\x` expanded, `\pset format unaligned`, CSV) and splits into rows.
3. Each row's `wait_event_type:wait_event` pair is looked up in the embedded JSON catalog; the row is annotated with a one-line summary and a link.
4. All processing in-browser. No `fetch` calls. A visible banner states "no data leaves your browser" and a CSP enforces it.

### Source-truth importer algorithm

1. For each supported PG major, fetch the source tarball at a pinned tag (e.g., `REL_17_STABLE` head SHA recorded in `importer/pins.json`).
2. Parse `wait_event_names.txt` (PG 17+) or `wait_event_*.c` enums (PG 13–16) to enumerate events and types.
3. Emit `content/versions/pg<N>.json`.
4. Diff against the previous run; output `importer/report.md` listing additions, removals, renames. CI surfaces this as a PR comment.

## Tests Plan

### Built test-first (red/green TDD)

These three components are built test-first because they are pure, deterministic, and the failure modes are subtle:

1. **Frontmatter schema validator.** Given fixture markdown files (one valid, several invalid per field), the validator must accept/reject correctly. Write the failing test for every required field, every enum, and every cross-field rule first.
2. **`pg_stat_activity` snapshot parser.** Given pasted-text fixtures (default tabular, `\x` expanded, `\pset format unaligned`, CSV, mixed whitespace, truncated queries), output the expected normalized rows. Write parsing tests before parser code.
3. **Source-truth importer.** Given pinned Postgres source tarballs (PG 13–17) as fixtures in the test corpus, the importer must produce exact expected version manifests. Snapshot tests; any change in importer output requires explicit re-blessing in the PR.

### CI tests (not necessarily TDD)

- **Completeness gate** — every event present in any supported version's manifest has a `published` entry (or is on the explicit known-stub allowlist).
- **Internal link check** — all internal links resolve at build time.
- **External link check** — runs weekly on a schedule, not per-commit, to avoid flake from external outages.
- **Build determinism** — two consecutive builds produce byte-identical `dist/api/*.json`.
- **Accessibility smoke** — axe-core on home, a category index, and an event detail page; zero serious violations.
- **Performance budget** — Lighthouse performance ≥ 95 on event detail pages; no more than 30 KB compressed JS on event detail pages.
- **Snapshot Helper privacy test** — automated browser test asserts zero outbound network calls during use of the Helper, and CSP headers prohibit them.
- **Search index sanity** — for ~10 representative queries (`ClientRead`, `lock wait`, `WALWrite`, `vacuum delay`, etc.), the expected top-result event is in the top 3 hits.
- **JSON API schema test** — generated `events.json` matches a published JSON Schema; downstream consumers can rely on it.

### Manual test pass (each release)

The five user stories above are walked end-to-end manually on a staging URL before each tagged release. A short checklist lives in `MANUAL_TESTS.md` and is updated whenever a story is added or changed.

## Team

Hire veteran experts, not generalists. Counts below are concurrent, not cumulative; a half-FTE is part-time in v0.1.

- **Veteran PostgreSQL DBA / performance engineer (2)** — lead content authors. One owns the lock/LWLock/IPC area, the other owns IO/Client/Extension/Activity. Each reviews the other.
- **Veteran technical writer with database background (1)** — voice consistency, plain-language pass, edits every entry before `published` state.
- **Veteran frontend engineer with static-site / content-site experience (1)** — Astro + Pagefind + the Snapshot Helper + accessibility.
- **Veteran build/release engineer (1)** — source-truth importer, CI, deployment, completeness gates, JSON API.
- **Veteran developer-advocate / community lead (0.5)** — design-partner outreach, public communication, PR triage. Part-time in v0.1.

No PM in v0.1; the DBA leads own the catalog backlog jointly. No designer in v0.1; the site uses a deliberately spartan typographic layout.

## Implementation Plan

Four two-week sprints. Sprint goals are gates. Work parallelizes within a sprint across the team.

### Sprint 1 — Foundations (weeks 1–2)

Parallel tracks:
- **Build/release engineer** — repo scaffold; Astro + Pagefind plumbing; CI skeleton; importer that ingests PG 17 source and produces `versions/pg17.json`; JSON API emission stub.
- **Frontend engineer** — event detail page template, category index page, search UI wired to Pagefind, dark-mode default.
- **DBA leads** — frontmatter schema design; section template; write 10 reference entries (the most-encountered events: `ClientRead`, `LWLock:WALWrite`, `Lock:tuple`, `Lock:transactionid`, `IO:DataFileRead`, `IO:WALSync`, `IPC:SyncRep`, `Activity:LogicalLauncherMain`, `BufferPin`, `Timeout:VacuumDelay`) as the voice / structure benchmark.
- **Tech writer** — voice guide, glossary, plain-language rubric.

*Gate:* 10 reference entries published on a staging deploy; CI green; importer produces a valid PG 17 manifest.

### Sprint 2 — Coverage (weeks 3–4)

Parallel tracks:
- **Build/release engineer** — extend importer to PG 13–16; completeness gate enforced in CI; pinned-source fixtures in test corpus.
- **Frontend engineer** — Snapshot Helper page (parser + lookup UI + privacy banner + CSP); version filter on event pages; accessibility pass with axe-core.
- **DBA leads** — fan-out content authoring against the now-complete event list. Target: ≥60% of events at `draft` or better by end of sprint.
- **Tech writer** — operate the `draft → reviewed` review pipeline; weekly synthesis of recurring edit notes back into the voice guide.

*Gate:* completeness gate green for PG 13–17; ≥40% of events `published`; Snapshot Helper passes its privacy test.

### Sprint 3 — Polish and version diffs (weeks 5–6)

Parallel tracks:
- **DBA leads** — push to ≥80% of events `published`. The long tail (rare extension events) is explicitly stubbed with a "we don't have practical guidance yet — PRs welcome" page rather than left blank.
- **Frontend engineer** — Lighthouse / perf pass to budget; per-version diff page (`/changelog/pg17`); social cards / OG images; sitemap.
- **Build/release engineer** — JSON API documentation page; CDN setup; weekly external-link check job; importer drift detector against Postgres `master`.
- **Devrel** — line up 5 design partners (mix of solo devs, startup engineers, DBAs) for structured feedback; design-partner preview link.

*Gate:* design-partner preview link shared; structured feedback collection live; performance budget met.

### Sprint 4 — Launch (weeks 7–8)

Parallel tracks:
- **DBA leads + tech writer** — incorporate design-partner feedback; fill remaining gaps; review-status audit (no surprise `draft` or `reviewed` entries leak as `published`).
- **Frontend + build engineer** — production deploy; aggregate-only analytics (no per-user tracking); `robots.txt`, sitemap, RSS feed for newly published / changed entries.
- **Devrel** — launch post; submissions to Hacker News, Lobsters, r/PostgreSQL; outreach to Postgres-adjacent newsletters and the planet.postgresql.org feed.
- **Whole team** — manual walkthrough of every user story on the production site before announcing.

*Gate:* public launch; success criteria tracking dashboard live (see below).

## Success Metrics (operational restatement)

Per the interview, the v0.1 success bar is **strong qualitative feedback and design-partner endorsements**. Concrete restatement, measured at T+3 months after launch:

- **≥5 unsolicited public endorsements** from credible Postgres practitioners (blog posts, conference mentions, social).
- **≥3 of the original design partners** report using wait.events in their RCA workflow.
- **≥20 community-contributed content PRs** merged.
- **≥1 external tool / dashboard** consuming the JSON API.

Non-goals (do NOT optimize for): raw pageviews, signups (there is no signup), enterprise inquiries, follower counts.

## Risks and Mitigations

- **Content rot as Postgres evolves.** Mitigation: importer runs against `master` weekly; new events automatically file an issue.
- **Reviewer bottleneck (only two DBA leads).** Mitigation: third reviewer slot reserved for a paid external reviewer if backlog > 20 entries for more than a sprint.
- **"Why not just ask an LLM?" perception.** Mitigation: every entry cites Postgres source by file + commit SHA and includes references; this is the *vetted reference layer* an LLM can ground on, not a competitor.
- **Scope creep toward a monitoring product.** Mitigation: this spec explicitly forbids connecting to a user's database from any wait.events-hosted runtime in v0.1. Re-read this section before accepting any "could we just…" feature.
- **Managed-only edge cases (RDS / Aurora / Cloud SQL).** Mitigation: dedicated, clearly labelled subsections; never let managed quirks colonize the default voice.

## Embedded Changelog

- **v0.1** (2026-05-19) — Initial spec. Defined product as a static, vendor-neutral catalog of Postgres wait events with diagnosis / RCA / mitigation guidance plus a client-side Snapshot Helper and a build-time JSON API. Scope locked to PG 13–17, self-hosted and managed treated as first-class, no SaaS, no automation, no LLM chat, no enterprise features. Established four-sprint plan and team of ~5.5 concurrent FTE.
