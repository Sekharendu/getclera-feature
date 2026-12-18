# Clera Match Explorer

A recruiting prototype that explains **mutual** candidate–role fit and lets a recruiter explore how changing a requirement reshapes the shortlist.

> **Independent portfolio project.** Not an official Clera product or integration, and not affiliated with Clera. Every candidate and role is fictional; no real candidate data is used.

![Clera Match Explorer demo poster](media/clera-match-explorer-demo-poster.png)

A short screen recording is in [`media/clera-match-explorer-demo.mp4`](media/clera-match-explorer-demo.mp4). For a guided walkthrough, follow the [75-second demo script](docs/demo-script.md).

## Why it exists

A shortlist hides *why* it is small. A candidate can meet every technical requirement and still turn down the salary or work policy, while another candidate just hasn't stated a key fact yet. Clera Match Explorer separates those cases:

- **Two-way checks.** Employer requirements are checked against the candidate, and the candidate's preferences are checked against the role.
- **Three states, never guesses.** Every check is `pass`, `fail` or `unknown`. Missing information stays unknown and gets a clarification question. It is never turned into a made-up rejection.
- **Evidence you can see.** Each result points to exact quotes in the source text, highlighted in the candidate detail view.
- **What-if scenarios.** Change a requirement, see who becomes eligible or stays blocked, then reset to the confirmed baseline.

## What the demo shows

The fictional sample has 25 candidate profiles and one role.

| Evaluation | Eligible | Blocked | Needs clarification |
| --- | ---: | ---: | ---: |
| Confirmed baseline | 8 | 9 | 8 |
| Add **remote** alongside **office** | 9 | 8 | 8 |
| Reset scenario | 8 | 9 | 8 |

Allowing remote work makes **candidate-02** eligible. **Candidate-15** stays blocked because its salary ranges still conflict in both directions. All 25 computed outcomes agree with separately hand-authored expectations (25/25). See the [observed evaluation](docs/evaluation/report.md).

## Features

- **Recruiter dashboard.** Shows eligibility counts, a ranked candidate pool, search and status filters, and suggested "Try this change" trade-offs.
- **Candidate detail dialog.** Lists every employer- and candidate-direction check with its status, reason, highlighted source quotes and clarification questions. It supports keyboard navigation, Escape to close, and returns focus to where you were.
- **Role and scenario editor.** Edit a requirement's value, importance (mandatory or preferred) or enabled state. Scenarios are immutable overrides on top of the baseline, so the baseline is never changed.
- **Local persistence.** The confirmed role and current scenario are saved in `localStorage` under a versioned envelope. If saved data is corrupt, stale or storage is unavailable, the app falls back to the sample safely.
- **Optional AI extraction.** Paste a job description and Google Gemini proposes a structured draft role. Every value must point to an exact span in your text, and you must review and confirm the draft before it affects matching.
- **Works without an API key.** The whole matching and scenario demo needs no API key and no `.env` file.

## How it works

```text
Job description ──► POST /api/extract-role ──► Gemini (structured JSON)
   (optional)            │
                         ▼
               grounding: resolve every quote to an exact UTF-16 span,
               reject unsupported / negated / ambiguous values
                         │
                         ▼
               Draft role ──► human review & "Confirm role" ──► baseline role
                                                                   │
Fictional candidates (src/data/*.json, Zod-validated) ─────────────┤
                                                                   ▼
                                     scenario overrides ──► effective role
                                                                   │
                                                                   ▼
                     evaluateConstraints ──► aggregate ──► rank ──► explain
                         (in the browser, pure, deterministic)
```

### Matching rules (`src/lib/matching/`)

| Constraint | Pass | Fail | Unknown |
| --- | --- | --- | --- |
| Skills | Explicit evidence of the canonical skill (small alias dictionary) | Only an explicit incompatible statement | Absent from the profile |
| Salary | Annual base ranges in the same currency overlap (inclusive) | Ranges explicitly don't overlap | Missing basis, currency or bounds; currencies are never converted |
| Work mode | At least one mode in common (remote / hybrid / office) | Explicitly disjoint | Missing, or hybrid-only cases that are ambiguous |
| Location | Canonical city or country IDs match | Explicitly disjoint | Missing. Remote work never implies worldwide eligibility |
| Availability | Earliest start is on or before the role's latest start | Later start | Missing date |

- **Eligibility.** Any failed *mandatory* check makes the candidate **blocked**. Otherwise, any unknown mandatory check means **needs clarification**. Otherwise the candidate is **eligible**. A missed *preferred* check never blocks anyone.
- **Ranking.** Candidates are sorted by eligibility, then weighted **preferred fit**, then **known-outcome coverage**, then candidate ID as a tie-breaker.
- **Scores are not hiring probabilities.** They are rule-based comparisons on the loaded data.
- **Pure functions.** Evaluators never touch the network, storage, a model or the current time, and they don't change their inputs.

Design rationale is recorded in [`docs/decisions/`](docs/decisions/):

- [001 constraint evaluation](docs/decisions/001-constraint-evaluation.md)
- [002 aggregation](docs/decisions/002-match-aggregation.md)
- [003 scenarios](docs/decisions/003-scenarios.md)
- [004 dashboard and local state](docs/decisions/004-dashboard-and-local-state.md)
- [005 grounded extraction](docs/decisions/005-grounded-extraction.md)
- [006 extraction review](docs/decisions/006-extraction-review.md)
- [007 Gemini extraction](docs/decisions/007-gemini-extraction.md)

## Tech stack

Next.js 16 (App Router), React 19, TypeScript 5.9, Tailwind CSS 4 (through PostCSS), Zod 4, ESLint 9, Vitest 5 and Playwright. Optional extraction calls Google's native Gemini `generateContent` API directly with `fetch`; there is no SDK. Exact versions are pinned in `package.json` and `package-lock.json`.

## Quick start

Requires Node.js 24 LTS (supported: `^22.12 || ^24 || >=26`) and npm.

```sh
npm ci
npm run dev
```

Open <http://localhost:3000> and click **Load fictional sample**.

To serve a production build, stop the dev server and run:

```sh
npm run build
npm start
```

Both servers use port 3000 by default. To pick another port, add `-- --port 3001` to the command.

## Optional: job-description extraction with Gemini

1. Copy `.env.example` to `.env.local` and set both server-only variables:

   ```dotenv
   GEMINI_API_KEY=your-server-gemini-api-key
   GEMINI_MODEL=your-available-gemini-model-id
   ```

   There is no default model. Use a plain model ID that starts with `gemini-` and supports structured JSON output. Don't use a URL or a `models/` prefix.
2. Restart the server, paste a description under **Bring your own role**, and click **Extract role**.
3. Review the warnings and the highlighted source quotes. Correct the title or any requirement, then click **Confirm role**. **Discard draft** leaves the current baseline untouched.

Keep these variables safe:

- Never prefix them with `NEXT_PUBLIC_`.
- Never commit `.env.local`.

Legacy `OPENAI_*` variables are ignored, because Gemini replaced the earlier provider. If the Gemini configuration is missing or invalid, the endpoint returns `503` and the sample demo keeps working.

**Review and confirmation behavior**

- A draft stays separate from matching and from browser storage until you confirm it.
- If you correct a value, it becomes a manual fact with no source evidence. Changing importance or enabled state is recorded as an editorial change.
- Confirming creates the next revision of the role and clears scenario overrides in one step. The confirmed role and its source description are then saved locally.
- **Reset scenario** returns to the new baseline. **Load fictional sample** restores the original fixtures.
- Pasted text, drafts and review state live only in the current session. Cancelling, editing the input, loading the sample or clearing local data invalidates any in-flight request, so a late response can't bring back an old draft.

### API: `POST /api/extract-role`

- **Request:** `application/json` containing exactly `{ "text": "…" }`.
- **Success:** `{ draftRole, warnings }`.
- **Failure:** a safe `{ error: { code, message } }`. Responses are `no-store`, and other HTTP methods return `405`.

| Limit | Value |
| --- | --- |
| Description length | 20,000 UTF-16 characters |
| Request body | 128 KiB |
| Provider response body | 512 KiB |
| Proposed claims | 30 |
| Deadline | 20 s total, 10 s per attempt |
| Retries | At most 1, only for network, 429 or 5xx errors. Retry-After is capped at 250 ms |

| Status | Meaning |
| --- | --- |
| 400 | Malformed, blank or extra fields |
| 413 | Request too large |
| 415 | Unsupported content type |
| 499 | Caller cancelled |
| 502 | Provider error, refusal or invalid output |
| 503 | Extraction not configured |
| 504 | Timeout |

The wire schema sent to Gemini leaves out `maxItems` and string-length keywords, because a live probe rejected them. Strict local Zod validation still enforces every limit.

### Privacy and limits

- Matching and scenarios run entirely in your browser.
- Extraction sends the pasted text to this app's server and then to Google Gemini. Google's account and service terms govern how that data is used and kept.
- This app doesn't log raw descriptions or provider errors, and makes no promise about how long Google retains data.
- Exact-span grounding proves that each quote really appears in your text. It does not prove that the extracted meaning is correct, so human review is required.
- Live extraction has been confirmed to work manually. Its quality and latency have **not** been benchmarked.
- Before enabling paid extraction on a public deployment, add authentication, rate limiting and spend controls at the deployment edge. The endpoint has none of these.

## Scripts and verification

| Command | Purpose |
| --- | --- |
| `npm run dev` | Development server |
| `npm run build` / `npm start` | Production build and server |
| `npm run lint` | ESLint with zero warnings allowed |
| `npm run typecheck` | `next typegen`, then `tsc --noEmit` |
| `npm test` / `npm run test:watch` | Vitest unit, integration and evaluation suites |
| `npm run evaluate` | Reproducible evaluation; writes ignored JSON to `artifacts/evaluation/` |
| `npm run test:e2e -- --project=desktop` | Playwright desktop browser tests (run `npm run build` first) |

Notes:

- Playwright starts its own production server on `127.0.0.1:3107` with Gemini switched off. It exercises the real no-key `503` path and mocks the extraction responses for everything else.
- Playwright uses installed Windows Chrome if it finds it. Otherwise run `npx playwright install chromium`, or point `PLAYWRIGHT_EXECUTABLE_PATH` at a compatible browser.
- Delivery targets desktop. The responsive code and the `mobile` Playwright project still exist but are not a required gate.
- `npm run evaluate` re-checks the 25 expected outcomes and audits the explanations. It also runs the 99 mock extraction cases and times a full 25-profile recomputation. It never rewrites the tracked report in `docs/evaluation/report.md`.
- When you update dependencies, re-run `npm audit`. ESLint is pinned to 9 for plugin compatibility.

## Project structure

```text
src/
  app/
    layout.tsx                 Root document, metadata, skip link
    page.tsx                   Loads validated fixtures → <Dashboard>
    globals.css                Tailwind entry + global styles (system fonts)
    api/extract-role/route.ts  Node runtime POST endpoint
  components/dashboard/
    dashboard.tsx              Summary, pool, filters, suggestions, persistence
    role-editor.tsx            Per-requirement scenario editor
    candidate-detail.tsx       Check list + highlighted evidence dialog
    extraction-workspace.tsx   Paste → extract → review → confirm
  data/
    demo-role.json             Fictional role
    demo-candidates.json       25 fictional candidates
    demo-expectations.json     Hand-authored expected outcomes (never a matching input)
  lib/
    domain/      Zod schemas, inferred types, fixture loader/validator
    matching/    Per-constraint evaluators, aggregation, ranking, explanations
    scenarios/   Immutable overrides, comparison, bounded trade-off suggestions
    storage/     Versioned localStorage envelope with safe recovery
    extraction/  Contracts, grounding, review helpers, Gemini provider, HTTP handler
tests/
  unit/ integration/ evaluation/ e2e/ helpers/
scripts/evaluate.mjs           Evaluation CLI
docs/
  decisions/   Architecture decision records (001–007)
  evaluation/  Report, fixture cases, desktop accessibility notes
  progress/    Per-task plans and verification evidence (T05–T13)
  demo-script.md, agent-workflow.md
description.md                 Product brief and low-level design
task.md                        Ordered backlog (T01–T13) with acceptance criteria
```

### Useful entry points

- `loadDemoFixtures()` and `parseFixtureDataset(unknown)` in `src/lib/domain/fixtures.ts` load and validate the fixture data. Invalid data throws a Zod error that includes the field paths.
- `evaluateMatches(role, candidates)` in `src/lib/matching/match.ts` returns ranked `MatchResult`s.
- `evaluateScenario(baseline, candidates, scenario)` and `compareScenarios(...)` live in `src/lib/scenarios/scenarios.ts`.
- `explainMatch(result)` in `src/lib/matching/explanations.ts` turns a match result into deterministic, human-readable explanations.

### Domain invariants

- Each evidence record stores an exact quote and a UTF-16 span, and `source.text.slice(start, end) === quote` always holds.
- An unknown fact is `value: null` with no evidence. A known empty list is a different thing from an unknown one.
- A manual fact can't claim source evidence.
- IDs are stable and globally unique.
- Enabled constraints have positive weights.
- Salary amounts are annual base pay with explicit open or unspecified bounds.

## Documentation

- [`description.md`](description.md): product brief, architecture and low-level design
- [`task.md`](task.md): backlog, dependencies and completion status
- [`docs/evaluation/report.md`](docs/evaluation/report.md): measured results and their limits
- [`docs/evaluation/fixture-cases.md`](docs/evaluation/fixture-cases.md): expected outcome for each fixture
- [`docs/evaluation/desktop-accessibility.md`](docs/evaluation/desktop-accessibility.md): keyboard and contrast checks
- [`docs/agent-workflow.md`](docs/agent-workflow.md) and [`AGENTS.md`](AGENTS.md): the planner → developer → tester-reviewer → committer workflow used for development

## Out of scope

The prototype deliberately leaves out these features:

- Real candidate data, or a real Clera or MCP integration
- Authentication, a database, or production hosting
- Résumé ingestion
- Automated outreach or hiring decisions
- Currency conversion or commute and distance calculations
- Probabilistic predictions of hiring success

The prototype never sends messages or introductions.
