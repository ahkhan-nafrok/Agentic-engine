# Engine 1: Current State (the ONE status file)

**Last updated:** 2026-11-12 · **Replaces:** the version dated 2026-11-08 (and 03b, 03c, the Stage Log inside file 03). Do not create further status files; edit this one in place.
**Attach in a new chat with:** `01-nafrok-blog-engine-design.md`, `02-resources-and-infrastructure.md`, `03-engine-1-research-setup-and-build.md` (the design and plan), this file (where we are), and `docs/relevance-review-design.md` if the work touches the human review. The issues file (ISS-01..ISS-10) was NOT updated in this session; its current status is summarised in section 4.
**Legend:** ✅ verified live on the owner's machine (owner pasted the output) · 🟡 built and tested only with fakes, or in Claude's rebuilt scratch copy · ⬜ not started · **[DECIDED]** · **[PENDING]**

---

## 0. Instructions to the next assistant (read first)

1. **Who and how.** Owner is "Ra9", founder of NAFROK (software agency, Bangalore). Windows PowerShell, repo `C:\dev\nafrok-blog-engine`. Works part by part, in the order of file 03. Wants the build aligned with the design, robust and scalable, no shortcuts that break later stages, and **no over-complication that could break the pipeline** (Inngest, MongoDB, SERP setup must not be disturbed). Prefers **complete updated files** (zip with notes) over fragments, and a short plain summary at the end. Current priority (stated by the owner): make the pipelines functional and in sync (Inngest jobs, token/spend limits, SERP gateway, MongoDB). Perfect competitors and niche tuning come later.
2. **You cannot see the repo.** You only see what is attached. Before changing code, ask for the exact files you will touch (or the folder dump of `src`, `config`, `scripts`, `tests`). `tsconfig.json`, the ESLint config and the Prettier config were NOT in the dumps.
3. **Everything live is verified by the owner running scripts.** You have no access to Mongo, Azure or Bright Data. Never claim a live behaviour you did not see in pasted output. Say "verified with fakes" vs "verified live".
4. **Rules that must not be broken** (enforced by ESLint boundaries):
   - Engines (`src/engines/**`) and tools (`src/tools/**`) are plain TypeScript: no `next`, no `inngest`, no `mongodb` value imports, no vendor SDK (`openai`, `ai`, `@ai-sdk/*`).
   - **Engines may only `import type` from `@/lib/ai`.** To recognise a `ModelError` use its `name`, as `labelling/label.ts` does. Only `src/lib/ai` imports `openai`.
   - The model never decides workflow state. Code first, AI only for language work. Fresh context per blog. Models never see past blogs or registry text.
   - Every metric has a source or is "not measured". Fetched text is untrusted data, never instructions.
   - Idempotent steps: the database is the source of truth; step results are plain JSON only (no Dates).
   - Call `createModelClient()` and `createSerpGateway()` at the start of **every** step that needs them. `makeResearchDeps()` does both.
5. **Scripts run under `tsx`, tests under Vitest, and they differ.** A script (`scripts/*.mts`) must import **specific files** (`@/engines/research/review/csv`), never a folder barrel (`.../review`, an `index.ts` with `export *`): under `tsx` the barrel's names are not found at runtime although `tsc` and Vitest accept it. This caused a live failure in Patch 07 (fixed). Test every new script under `tsx` before delivering it.
6. **How Claude verified code this session (reusable).** Rebuild the repo from the owner's code dumps (each `## path` block in the attachments), install `package.json`, and run `tsc --noEmit`, `vitest run` and `tsx scripts/<name>.mts` there. The rebuilt copy reproduced the owner's 182-test baseline exactly, so it is a faithful stand-in. A guessed tsconfig was used (strict, `noUncheckedIndexedAccess`; `exactOptionalPropertyTypes` is OFF in the owner's repo). Still say "verified in a rebuilt copy", not "verified live".
7. **Housekeeping:** update this file at the end of every session (section 3 status, section 5 next steps, section 11 log). Keep the decisions list (section 7) accurate.

---

## 1. Where Engine 1 stands (one paragraph)

**Phase A (weekly discovery) works end to end with real SERP, real Azure and real MongoDB, and it now recovers from SERP failures.** On 2026-11-10/11 the owner resumed the earlier run `weekly-2026-W46` (which had ended in a non-completed state after Bright Data failures) with Patch 06 applied: it finished `completed`, `resumed: true`, 35 topics, 8 shortlisted, all 9 integrity checks passing, 216 s. Patch 07 added a **relevance-review system** (blind CSV export, validated import, report with a minimum-sample rule); its export works live (18 rows) and its import and report ran live on the still-unfilled CSV (0 judged). **The owner has not yet judged the 18 rows, so the 70% relevance target (M6 acceptance) is still unmeasured.** M5 is still not accepted through Inngest (dev server not run; Patch 06/07 not confirmed deployed to Vercel). M7 (dashboard), M8 (Phase B and Quality Gate) and M9 (hardening) are not started. The engine is currently **un-paused** (`engine1Paused: false`, seen in the `db:init` output); the next cron is **Mon 2026-11-16 06:00 IST**.

---

## 2. Architecture in brief

```
Inngest function  engine1-weekly-research  ─┐        (src/inngest/functions/weekly-research.ts)
Local runner      npm run research:run     ─┴─►  runPhaseA(makeDeps, steps, params)   (src/engines/research/phase-a/run.ts)
                                                  │  StepApi { run(name, fn), sleep(name, ms) }
                                                  ▼
 A1 start      pause check, spend check, janitor (expire candidates untouched 10 days), startRun(runKey)  [idempotent on (siteId, runKey)]
 A2 collect    seeds via SERP gateway (batches of 3) → candidates: the seed itself + related searches + People-also-ask
               + competitor sitemaps (typed evergreen), feeds, imported Search Console CSV / keyword notes (readers optional)
 A3-A5 screen  screenAndRegister: normalise, dedupe in batch, Registry R1–R10, rule filters X1–X3 (X4 geography inactive)
 A6 label      Luna, batches of labelBatchSize (20): retry once on invalid/partial output, bisect on truncation, rest → label_failed
 A7 evidence   candidate OR shortlisted shortlistable topics ranked by provisional score; top N; only still-UNMEASURED ones are fetched
               (a resume fills gaps, never reaches past the original top N); SERP top-10 → evidence + competition PROXY
 A8-A9 score   5 factors (relevance 30, intent fit 20, evidence strength 20, competition proxy 15, business value 15), stored reasons;
               hard rule: relevance ≥ 3 and intent ≠ navigational; shortlist = MEASURED topics first, max 2 per seed cluster
 finish        status = hardStop ?? serpStatus ?? (any SERP query failed ? partial_serp_failure : errors ? completed_with_errors : completed)
```

- **Run statuses and resume:** `completed` and `completed_with_errors` → `already_done` on the same runKey. `partial_serp_failure`, `stopped_*`, `rate_limited`, `failed` → the same runKey resumes. A new runKey re-screens everything and finds duplicates (see 4.3).
- **A failed SERP query no longer hides:** it ends the run `partial_serp_failure` (resumable) even if the breaker did not trip. A failed query does not stop later batches; only a breaker or cap does.
- **Run key:** cron uses `weeklyRunKey(event.ts)` (e.g. `weekly-2026-W46`); manual uses `manual-<id>` or `data.runKey`.
- **Schedule:** cron `TZ=Asia/Kolkata 0 6 * * 1` plus event `engine1/research.requested` (data: `runKey?, maxSeeds?, evidenceTopN?, shortlistSize?`). Concurrency 1, retries 2.
- **SERP gateway order:** cache → breaker → caps → provider → log → cache write. Caps: run 240, weekly 300, monthly 2,000 (weekly/monthly live in the DB settings; unset = zero). **Breaker (changed in Patch 06):** 3 consecutive failed QUERIES (a query that fails and is retried counts once) inside the last 10 minutes (`BREAKER_WINDOW_MS`); older failures no longer count, so a resume after a cool-down can try again. One retry for a transient failure after **16 s**, counted under `p6_retry`.
- **Model client order:** size check → run budget → spend cap (worst-case reserve) → min gap → provider call with bounded retries → JSON + Zod validation → usage log row for every attempt that reached the provider (fails closed). Strict `json_schema` first, per-deployment fallback to `json_object`. No temperature sent.
- **Data (Mongo):** `researchRuns`, `topics` (the registry), `screenings`, `topicPackets` (empty until M8), **`topicReviews` (new: human relevance judgements, see section 8)**, `usageLogs`, `serpCache`, `searchLogs`, `config`. Unique indexes include `(siteId, runKey)`, `(siteId, normKey)`, `(siteId, topicId, reviewer)`.
- **Human review is separate from approval:** `topicReviews` answers "is this relevant to a NAFROK reader?". M7's approve/reject/defer (topic status) is a different decision and must not reuse it.

---

## 3. Milestone status

| Milestone | Status | Notes |
|---|---|---|
| M0 Project setup | ✅ | Open: Azure budget alert, model version pin |
| M1 Config and data models | ✅ | `limits.json` **v6**, `competitors.json` **v3** (see 7) |
| M2 Model adapter, usage, limiter, spend | ✅ | `model:smoke` passed for Luna and Terra |
| M3 Topic Registry | ✅ | R1–R10; Mongo store integration-tested (`test:db`) |
| M4 Source adapters | ✅ code / 🟡 live | SERP adapter live ✅. Sitemap reader ran live inside W46 (`collect-sources` 14.8 s, `errors: []` ✅) but **what it contributed was not inspected**. Feed reader and Search Console import not run on real inputs (`feeds.json` empty) |
| M5 Discovery pipeline | ✅ local / ⬜ Inngest | Local runs ✅ (new key and resume). **Inngest dev server not run; deployment of Patch 06/07 to Vercel not confirmed** |
| M6 Labelling and scoring | 🟡 | Works at scale in W46 (35 topics, 2 Luna calls). **Not accepted:** the owner's relevance review has not been done (18 rows exported, 0 judged) |
| M6b Relevance review (new) | ✅ export, 🟡 rest | Patch 07. Export ✅ live; import and report ran live only on an unfilled file (0 valid rows), so saving and reporting real judgements is unproven live |
| M7 Dashboard shortlist and approval | ⬜ | Only empty route folders. Reuse `MongoReviewStore` and the review engine for any review page |
| M8 Phase B brief and Quality Gate | ⬜ | Redirect design known (6.3) |
| M9 Hardening (break tests) | ⬜ | Several break paths unit-tested with fakes; the SERP breaker/resume path is now also partly proven live (W46) |

**Tests:** `npm run check` is green on the owner's machine: typecheck, **lint (ESLint)** and **200 tests in 19 files** (182 before the review system; Patch 06 had taken it from 176 to 182). ✅

---

## 4. What happened this session (2026-11-09 to 2026-11-12)

### 4.1 Patch 06: make Phase A recover from SERP failures (applied by the owner)
Files: `src/tools/serp/gateway.ts`, `src/lib/db/serp.repo.ts`, `src/engines/research/phase-a/{run,candidates}.ts`, `src/engines/research/scoring/score.ts`, `config/engine-1/{limits,competitors}.json`, `tests/helpers/memory-serp-store.ts`, `tests/unit/{serp-gateway,phase-a-recovery}.test.ts`.

| Issue | What was done | Status |
|---|---|---|
| ISS-01 Bright Data failures (`captcha`, `expect_body`, `Proxy Error`, all inner 502) | Not fixed; **cause still UNKNOWN**. The engine now tolerates them | open |
| ISS-02 Breaker too eager / never released | Per-query counting + 10-minute window | fixed; fakes ✅ (live: not tripped, so release not seen live) |
| ISS-03 Failed evidence never recovered | Partial status + resume of the same runKey fills only missing evidence. **Cross-run backfill NOT built** | fixed; fakes ✅ and **live ✅** (W46) |
| ISS-04 Unmeasured topics outranked measured ones | Measured-first selection | live ✅ (all 8 W46 shortlist rows measured) |
| ISS-05 One seed theme filling the shortlist | Max 2 per seed cluster (`MAX_PER_CLUSTER`) | applied; W46 shortlist shows no obvious violation but cluster is not printed, so not proven |
| ISS-06 Sitemap candidates typed `trending`; bad competitor | Typed `evergreen`; CloudHouse removed; competitors v3 | applied; yield not inspected |
| ISS-07 Step length | `serp.batchSize` 5 → 3 | live ✅ (longest W46 evidence steps about 59 to 60 s locally) |
| ISS-08 App credits vs Bright Data dashboard (27 vs 38 earlier) | App counts conservatively | **owner said: ignore credit counts for now** |
| ISS-09 Dev and prod share one database | Recommendation only: keep the current DB as production for Vercel, point local at a new dev DB (e.g. `nafrok_blog_dev`), run `db:init` and `settings:set` caps on each. Each DB has its own 300/week counter and its own SERP cache against the same Bright Data credits | **[PENDING]** owner decision |
| ISS-10 70% relevance count | Tooling built (4.2); **judgement still owed by the owner** | open |

### 4.2 Patch 07: relevance review system (applied by the owner, plus a scripts fix)
Design: `docs/relevance-review-design.md` (in the repo). Summary: blind CSV export (no model score or relevance shown) of every shortlisted topic plus a fixed sample of 5 topics Luna rated below 3 and 5 measured topics that missed the cut; strict import with line-numbered errors; report with precision, 95% Wilson interval, and a minimum of **8 judged shortlist rows** before any percentage is stated; `unsure` is not counted. Nothing in the pipeline changes. New files: `src/schemas/topic-review.ts`, `src/engines/research/review/{types,merge,sample,csv,metrics,index}.ts`, `src/lib/db/review.repo.ts`, `scripts/review-{export,import,report}.mts`, `tests/unit/review.test.ts`, `tests/helpers/memory-review-store.ts`; changed `schemas/index.ts`, `lib/db/{collections,indexes}.ts`; three `review:*` scripts added to `package.json`.

Live results (owner output):
- `db:init` created `topicReviews` indexes `uniq_site_topic_reviewer` and `site_run_stratum` ✅
- `review:export -- --run=weekly-2026-W46` wrote **18 rows (8 shortlist, 5 low_relevance_sample, 5 missed_cut_sample)** to `reviews\weekly-2026-W46.csv`; the owner opened it in Excel (columns display correctly) ✅. The first invocation printed nothing and a second printed normally: **unexplained**, watch for a repeat.
- `review:import` (dry and real) on the unfilled file: "18 data rows, 0 valid, 18 not judged yet, 0 with problems" ✅. This proves the CSV is read; it does **not** prove that judgements are written to MongoDB.
- `review:report` with no reviews: prints the "No reviews stored yet" message ✅.
- An import error (`does not provide an export named ...`) was caused by the barrel-import rule in section 0, point 5; fixed by importing specific files.

### 4.3 Live run results
**Run `manual-202611102116` (new key, defaults: 3 seeds):** `completed` in 19 s, **0 topics, 0 credits, 0 model calls**: all 19 candidates were rejected by the registry (17 `R2` exact duplicate, 1 `R4` near duplicate, 1 `X1` exclusion). Expected: a new run key finds the same keywords already registered by earlier runs. The integrity line `topics stored` printed FAIL for this run; that is a false alarm of the check, not a pipeline fault. **A new key cannot reach an old run's unmeasured topics (topics belong to the run that registered them); resume that run's own key instead.**

**Run `weekly-2026-W46` resumed** with `--runKey=weekly-2026-W46 --seeds=10 --evidence=25 --shortlist=15`: `completed`, `resumed: true`, 216 s, 9/9 integrity checks, errors `[]`. Counts: screened 128 (R2 85, R4 7, X1 1), **35 topics (27 candidate, 8 shortlisted), 35 labelled**. Run totals: **36 SERP credits (24 `p2_evidence`, 12 `p6_retry`)**, 2 model calls, 1,334 input and 3,102 output tokens, about **$0.0017**. Steps: 4 seed batches, `collect-sources` 14.8 s, 5 evidence batches (37.9, 58.9, 14.2, 59.9, 19.9 s). The 12 retries are about a third of the credits, so retries are significant. The per-batch token split of the two label calls was not printed (35 topics suggests a 20 + 15 split but this is inference).

**Shortlist (8, scores 65 to 79):** "custom software vs off the shelf software", "Erp implementation cost calculator", "How much does an ERP system cost?" (all 79), "Custom software vs off the shelf software pros and cons" (71), "ERP accounting software list" (69.63), "crm pipeline stages for sales team" (69.33), "Sales pipeline template" (67.5), "ERP and Tally are same" (65.38, 3 heavy domains). Observations, **not conclusions**: every row shows exactly **1 independent source type** and **Seed priority 3 of 5**, so ranking is driven by relevance, intent fit and the competition proxy; evidence-strength and business-value factors barely differentiate rows. Do not tune before the human review.

My impression from the CSV screenshot (NOT a review, and not evidence): several `missed_cut_sample` rows look on-topic ("What are the most common ERP software used in India?", "tally vs erp for growing business", "4 stages of sales cycle"), and the `low_relevance_sample` rows look rightly low ("Genius ERP pricing", "platform engineering vs devops", "ai integration in healthcare", "Tally ERP 9 install"). If the owner's judgement agrees, the 2-per-seed cap or the ranking may be dropping good topics. That is exactly what the sample measures.

### 4.4 SERP state after the session (`serp:reconcile`)
App counted today 20, week 36, month 58; cache hit rate 51% (60 of 118 lookups). Last failures (5, 2026-11-10 21:18 to 21:20 UTC): `transient`, outer 200 / inner 502, codes `captcha`, `expect_body` and one `Proxy Error`; run still ended `completed`, which is consistent with retries rescuing every query (not checked per query). The Bright Data dashboard was not compared this time (owner: ignore).

### 4.5 Vercel limit
The owner posted a screenshot stating Hobby (Free) has a **300 s default and maximum** function duration (as of 2026-11-11). Claude could not verify the page itself. It matches W46's earlier 2m55s evidence steps that completed on Vercel. The Hobby plan is non-commercial (see 8).

---

## 5. What to build next, in order

1. **Owner: judge the 18 rows (small, blocks M6 acceptance).** Fill `verdict` (yes / no / unsure) and, for a no, `reason` in `reviews\weekly-2026-W46.csv`; mark **all 8 shortlist rows yes or no** (8 is exactly the minimum, one `unsure` gives "NOT ENOUGH DATA"); then `npm run review:import -- --file=reviews\weekly-2026-W46.csv --dry`, again without `--dry`, then `npm run review:report`. **First real write to `topicReviews` and first report with data happen here: paste the output** so these can move from 🟡 to ✅. Target ≥ 70% relevant; 6 of 8 is 75% but its 95% interval reaches below 70%. Recommended gate (not enforced): at least 20 judged shortlist rows across at least 2 runs before tuning weights, deny terms or heavy domains.
2. **Accept M5 (Inngest).** (a) `npm run inngest:dev`; send `engine1/research.requested` with `{ "maxSeeds": 3 }`; confirm steps run and the run row matches the local runner. (b) Same `runKey` again: `already_done`, 0 credits. (c) **Deploy Patch 06 and 07 to Vercel** (not confirmed) and re-sync Inngest Cloud; run one cloud event. Note: a **new key finds only duplicates** (4.3), which proves the infrastructure but exercises no evidence; to exercise evidence in the cloud add 1 or 2 new seeds or resume an unfinished key. Step time limit: batchSize 3 is in place; 300 s on Hobby per the owner's screenshot. **Decide the pause state before Monday's cron** (it is un-paused now; the cron runs on whatever is deployed).
3. **Decide ISS-09** (separate dev and prod databases) before more experiments pollute the production registry.
4. **Real inputs (owner):** 10 to 25 real prospect questions as seeds, 3 to 5 competitors with real sitemap URLs (current 4 are guesses; W46 read them without error, yield unknown), a few trusted feeds, a Search Console `Queries.csv`. Then run once with `--gsc=...` and inspect what the sitemap and feed readers contributed.
5. **M7 dashboard.** Shortlist page (keyword, type, intent, angle, score and reasons, evidence, proxy, sources), approve / reject / defer with note and timestamp (`statusHistory`), simple admin protection, "Run research now" button, and a review page built on `MongoReviewStore`. Rejections feed registry rule R6 cooldowns.
6. **M8 Phase B (per approved topic, fresh context).**
   - Gateway lookup with `runId = "brief-<topicId>"` and `ttlKind: "phaseB"`.
   - Heading reader: top 5 results; direct links via `PoliteHttp`; Google `/goto` links resolved with `resolveGoogleRedirect`, then H1–H3 with cheerio only; all text untrusted, capped.
   - Fewer than 2 independent sources → `riskFlags: ["thin_evidence"]` (Q8). Must degrade, not crash.
   - Brief prompt on Luna first (Terra only if quality fails review); Topic Packet v1 Zod schema (file 03 B10); Quality Gate Q1–Q12 with tests; packet preview; status → `brief_ready`. `topicPackets` is versioned; a rejected packet returns to `approved` with a reason and is never auto-regenerated in a loop.
7. **M9 hardening (break tests).** Empty source, invalid JSON, 429, huge page, injected text in a SERP title/feed, paused flag, cap reached, breaker tripped, duplicate event, `/goto` consent page, Mongo outage mid-run. Each must leave a clean record and no duplicate topics.
8. **Exit criteria (file 03 Part D)**, then Engine 2. Three consecutive weekly runs without manual DB fixes needs the deployed schedule.

**Things to verify while building (not yet proven):**
- `timeSensitive`/`expiresAt` for `trending` and `needsPrimarySource` for `regulatory` when feeds are configured (sitemap candidates are now `evergreen`; feeds not exercised).
- Rule X4 (geography) inactive; X3 (language) is a script check for English only.
- Janitor expires `candidate` and `label_failed` after 10 days; confirm it never hides shortlisted topics awaiting approval.
- The cluster cap: print the cluster in `research:show` so it can be checked live.
- Whether failed Bright Data requests are billed (relevant to counting failed attempts against caps).

---

## 6. Reference: SERP, models and limits

### 6.1 SERP (Bright Data, zone `nafrok_serp`)
- Tier budgets (planned/cap per run): `p1_seed` 25/40, `p2_evidence` 60/80, `p3_paa` 40/50, `p4_variants` 25/30, `p5_trending` 20/25, `p6_retry` 15/15, `phase_b` 2/4 per brief. Week and month are UTC; weekly cap 300, monthly 2,000 (runtime settings; unset = blocked).
- Cache: discovery slot `p1` TTL 30 d seed/PAA, 7 d evidence, 2 d trending; Phase B own slot, reused only when `runId` matches within 1 h; empty responses cached 1 day; failed responses never cached. A seed's evidence lookup uses the same cache key as its seed lookup (0 credits).
- Failure codes seen: `expect_body` (502), `captcha` (502), `Proxy Error` (502), `failed_query_rejected` (429, wait ≥ 15 s). Cause unknown (ISS-01); failures are interleaved with successes, so not an outage.
- **Breaker and resume (changed):** after a trip, the same runKey can be resumed once the failures are older than 10 minutes. The old advice "use a new runKey" is obsolete and wrong for unfinished runs, because a new key cannot reach the old run's topics.

### 6.2 Models (Azure v1 endpoint, `openai` SDK)
- Luna `gpt-6-luna` (labelling, brief first attempt), Terra `gpt-6.1-terra` (writer; brief fallback). Deployments: Luna 75,000 TPM / 75 RPM; Terra 65,000 TPM / 65 RPM. Monthly spend cap **$2** (runtime setting). Min gap between calls from `limits.json`.
- Spend is a few cents (W46 resume about $0.0017). **Prices in `limits.json` are provisional** (`pricing.verified: false`).
- Ceilings (limits v6): `e1_label` 4,000 in / 4,000 out; `e1_brief` 12,000 in / 3,000 out. Hidden reasoning tokens count against the output ceiling; a 20-item batch has still not been measured per batch.

### 6.3 Redirects (decides Phase B step 2)
14 of 18 sampled organic links are Google `/goto` redirects; followed from the owner's machine they answer 302 then 200 with real pages. **Unknown whether Google answers the same from a server (Vercel):** check on the first deployed run.

---

## 7. Decisions made

- D1: `openai` SDK on Azure v1 endpoint (strict `json_schema` on both models; `json_object` fallback).
- SERP provider: Bright Data. Caps as in 6.1. Retry delay 16 s, counted under `p6_retry`.
- **Breaker semantics (Patch 06):** per failed query, 10-minute window. **A SERP gap makes the run `partial_serp_failure` (resumable), never `completed`.**
- **Recovery is by resuming the same runKey; cross-run backfill is deliberately not built.**
- **Shortlist (Patch 06):** measured topics rank before unmeasured; at most 2 per seed cluster in code now (`MAX_PER_CLUSTER = 2`); the human decision on the cap comes in M7. Scoring weights unchanged.
- **Sitemap candidates are typed `evergreen`**; the source stays `competitor_sitemap` and still counts as an independent source.
- `limits.json` v6: `serp.batchSize` 3. `competitors.json` v3: CloudHouse removed.
- **Human review is a separate collection and a separate decision from approve/reject/defer; blind; minimum 8 judged rows before a percentage; the report never changes a setting (Patch 07).**
- Model client policies as in section 2 (spend cap fail-closed, usage row for every attempt, invalid output retried by the labeller once).
- Registry: `RESURFACE` revives the existing document; `label_failed` is re-labelled; same `runId` idempotent; rule-filter rejections recorded in `screenings`; janitor expires stale candidates after 10 days.
- Phase A design: one pipeline for Inngest and the local runner; run counts derived from stored rows; plain updates only in the Mongo stores (no aggregation pipelines for untrusted strings).
- Scoring: 5 weighted factors with stored reasons; hard rule relevance ≥ 3 and not navigational; relevance multiplied down when no allow term matches. **Do not change weights before a human has reviewed a shortlist.**
- Phase B must use `runId = "brief-<topicId>"` and `ttlKind: "phaseB"`.
- The owner's instruction: ignore Bright Data credit counts for now; keep Azure pricing on the worry list.

---

## 8. Worth doing, not blocking

- **Verify Azure prices**, then set `pricing.verified` to `true`; set an Azure budget alert; pin model versions (terra retires 2027-10-26, luna 2028-03-11).
- Bright Data dashboard comparison (owner asked to ignore for now): when revisited, also note whether the 5,000 free credits reset monthly, and whether failed requests are billed.
- Make the integrity check `topics stored` not FAIL on a run whose candidates were all duplicates; print cluster and run status in `research:show`; note that `research:show` shows the LATEST run by default (an empty duplicate run) and takes `--run=<runKey>`, while `research:run` takes `--runKey=<key>` and `review:export` takes `--run=<runKey>`.
- Rename the failed-response SERP fixture (0 organic links) to `...502.raw.json` and add it to the retry/breaker tests.
- Optional: add `reviews/` to `.gitignore` (the CSVs hold keyword data).
- Docs owed: add `docs/decisions.md` from section 7; in file 03 tick Part A, fix B13 to 1 RPM per 1,000 TPM, fold the SERP budget into B6; in file 01 set description length to 3–5 sentences and add `RESURFACE` to R6; update the issues file from section 4.1.
- Before production: commercial Azure plan and a non-Hobby Vercel plan (student and Hobby terms are non-commercial); do not enable the Foundry Web-search tool or "Save as agent"; decide a longer-term Atlas allow-list approach (the IP allow-list caused the earlier `SSL alert number 80` failures).

---

## 9. Commands and files

### Commands (PowerShell, repo root)
```
npm run check                       # typecheck + lint + unit tests (200 tests, 19 files)
npm run test:db                     # Mongo integration tests (MONGODB_DB must contain "test")
npm run config:check | db:ping | db:init
npm run settings:set -- engine1Paused=false monthlySpendCapUsd=2 weeklySerpCallCap=300 monthlySerpCallCap=2000
npm run model:smoke | serp:mini-run | serp:reconcile | serp:redirect-probe
npm run research:run -- --seeds=3 --evidence=6 --shortlist=4 [--runKey=...] [--gsc=queries.csv] [--notes=ideas.txt]
npm run research:show [-- --run=<runKey>] [-- --all]
npm run review:export -- --run=<runKey> [--out=...] [--low=5] [--missed=5] [--reviewer=owner]
npm run review:import -- --file=reviews\<runKey>.csv [--dry] [--reviewer=owner]
npm run review:report [-- --run=<runKey>] [-- --reviewer=owner]
npm run inngest:dev                 # then open the Inngest dev UI
```
Run order for a live test: `settings:set engine1Paused=false` → `research:run` → `settings:set engine1Paused=true`. Live SERP calls are refused under Vitest unless `ALLOW_LIVE_SERP=1`.

### Important files
- **Pipeline:** `src/engines/research/phase-a/{run,ports,candidates,evidence,rule-filters,run-key,index}.ts`, `src/engines/research/scoring/score.ts` (also `selectShortlist`, `clusterOf`), `src/engines/research/labelling/{label,schema}.ts`, `src/engines/research/prompts/label.ts`
- **Review (new):** `src/engines/research/review/{types,merge,sample,csv,metrics,index}.ts`, `src/lib/db/review.repo.ts`, `src/schemas/topic-review.ts`, `scripts/review-{export,import,report}.mts`, `docs/relevance-review-design.md`
- **Wiring:** `src/lib/research-deps.ts`, `src/inngest/functions/{weekly-research,index}.ts`, `src/inngest/client.ts`, `scripts/research-run.mts`
- **Registry:** `src/tools/registry/{normalize,similarity,check,screen,types}.ts`, `src/lib/db/{topics.repo,research.repo}.ts`
- **SERP:** `src/tools/serp/{gateway,brightdata,redirect,types,index}.ts`, `src/lib/db/{serp,serp.repo}.ts`
- **Sources:** `src/tools/http/polite.ts`, `src/tools/sitemap/reader.ts`, `src/tools/feeds/reader.ts`, `src/tools/import/search-console.ts`
- **Models and spend:** `src/lib/ai/*`, `src/lib/spend/*`, `src/lib/ratelimit/*`, `src/lib/db/usage.repo.ts`
- **Data and config:** `src/schemas/*`, `src/lib/config/engine-1.ts`, `src/lib/db/{collections,indexes,settings}.ts`, `config/engine-1/*.json` (seeds, exclusions, services-map, thresholds, limits v6, feeds, competitors v3, heavy-domains)
- **Tests:** `tests/unit/*` (incl. `phase-a-pipeline`, `phase-a-recovery`, `review`, `m4-sources`, `registry-screen`, `model-client`, `serp-gateway*`), `tests/helpers/memory-*-store.ts` (in-memory twins of every Mongo store, incl. `memory-serp-store` with `lastQueryOutcomes` and `memory-review-store`), `tests/integration/{db,stores}.test.ts`

### How to extend safely
- New stage logic goes in `src/engines/research/<stage>/` against a port interface; the Mongo implementation goes in `src/lib/db/*.repo.ts` with a matching `tests/helpers/memory-*` twin.
- Pipeline tests build `PhaseADeps` from fakes (see `phase-a-pipeline.test.ts` and `phase-a-recovery.test.ts`).
- New scripts: import specific files, not barrels, and run them under `tsx` (section 0, point 5).

---

## 10. Open questions (with my default if unanswered)

1. Real seeds, competitors, feeds, heavy-domain list: default is to keep the 10 starter seeds for acceptance runs.
2. Shortlist size per week (default 15) and approvals per week while tuning (default 3 to 4).
3. Hosting for the schedule: Inngest Cloud + Vercel is where W46 ran; whether Patch 06/07 are deployed there is **unconfirmed**.
4. Atlas allow-list approach for deployment ([PENDING]).
5. Does `/goto` resolve from a server? (first deployed run)
6. Are failed Bright Data requests billed? (owner asked to ignore the dashboard for now)
7. Separate dev and prod databases (ISS-09): default is to create `nafrok_blog_dev` and keep the current DB as production.
8. Should the engine stay un-paused before Monday's cron? Default: only if Patch 06/07 are deployed; otherwise re-pause.
9. Cause of the Bright Data failure pattern (ISS-01): unknown; default is to keep tolerating it (retry + resume).
10. Is the 2-per-seed cluster cap right? Decide after the owner's review of the `missed_cut_sample`.

---

## 11. Session log (append one line per session)

- 2026-11-03: file 03 written; Part A setup.
- 2026-11-04/05: M1–M3, SERP gateway and cache fixes, model layer (M2), registry repo; live checks (mini-run, model smoke, redirect probe). 03b/03c written.
- 2026-11-06 to 08: M4 finished; Phase A pipeline, scoring, labelling, Mongo and memory research stores, Inngest function, local runner (patch 05 plus lint fix). First live run passed 9/9 integrity checks. Status file written.
- 2026-11-09 to 12: Triaged ISS-01..10; **Patch 06** (per-query breaker with window, partial-failure status and resume, measured-first shortlist with cluster cap, evergreen sitemap type, batchSize 3, competitors v3) applied; live resume of `weekly-2026-W46` completed (35 topics, 8 shortlisted, 9/9). **Patch 07** (relevance review: blind CSV export, validated import, report) applied; export live (18 rows), import/report live on an unfilled file; tsx barrel-import bug found and fixed. `npm run check` green with 200 tests. Owner judgement of the 18 rows, Inngest dev/cloud acceptance and the deployment of Patch 06/07 are still outstanding. This file rewritten.
