# Engine 4: Audit, Approval and Monitoring — Build Guide

**Stage file 06 of 06** · Draft v0.1 · 2026-11-03
**Attach in a new chat together with:** `01-nafrok-blog-engine-design.md`, `02-resources-and-infrastructure.md`, the `03`, `04` and `05` Stage Logs, then paste the **Stage Log** at the bottom of this file.
**Legend:** **[DECIDED]** · **[RECOMMENDED]** · **[PENDING]** · **[OPT]** · *provisional* = placeholder · **verify** = confirm on the vendor's page.

---

## 1. What Engine 4 is

Engine 4 is **a tool, not an AI engine** **[DECIDED]**. It is where every generated blog waits for review, edits, audit and approval, and where publishing and monitoring are controlled.

Its parts:
1. **Review queue and editor**: read, edit, compare revisions.
2. **Audit**: rule checks (code first).
3. **Approval and scheduling**: final human approval, publishing.
4. **Publishing interface**: the public blog reads published articles only.
5. **Monitoring**: spend, usage, jobs, alerts, pause switch.

**Its job is also to protect against Engine 1 and 2 mistakes it can detect**, but it cannot judge whether a topic was right or whether a claim is true. Final approval is **always a human decision**.

---

## 2. Review queue and editor

### 2.1 Queue
A list of all articles with: title, topic, status, audit result, revision number, word count, created date, time-sensitive flag with expiry, and held reason. Filters by status. Time-sensitive items sort first.

### 2.2 Article page
- Markdown editor with preview
- SEO Record panel (title tag, meta description, slug, tags, JSON-LD view)
- Packet panel: the Topic Packet this article came from (description, `mustCover`, `mustAvoid`, sources)
- Audit findings panel with severity
- Revision history with a diff view
- Actions: save revision, re-run audit, approve, reject, schedule, cancel

### 2.3 Revision rules
- Every generated or human change creates an **immutable revision** (who, when, why, content snapshot).
- Editing after approval **invalidates approval** and requires a new audit and new approval.
- Draft and scheduled content is never exposed to the public site.

---

## 3. Audit rules (config-driven; severities)

Rules have ids, severities and versions, stored in config so they can change without code edits.

### 3.1 Deterministic rules v1

| ID | Check | Severity |
|---|---|---|
| A1 | Required fields present (title, body, slug, meta description, category, tags) | blocker |
| A2 | No `[VERIFY]` marker left in the body | blocker |
| A3 | Slug unique; topic registry re-check clean | blocker |
| A4 | JSON-LD parses; canonical correct | blocker |
| A5 | Banned phrases (ranking guarantees, unsupported superlatives, forbidden claims from Brand Facts) | blocker |
| A6 | Time-sensitive article past its `expiresAt` | blocker (unless re-approved) |
| A7 | `claimsToVerify` from Engine 2 not empty | needs-human-review |
| A8 | Title and meta description length | warning |
| A9 | Exactly one H1; no skipped heading levels | warning |
| A10 | Every `mustCover` item from the packet appears in the article | warning |
| A11 | Primary keyword in title and meta description | warning |
| A12 | Repeated paragraphs or empty sections | warning |
| A13 | Basic spelling and formatting issues | warning |
| A14 | Broken links on configured domains | warning |
| A15 | Numbers in the body not traceable to the packet's `keyFacts` | needs-human-review |

**Result values:** `pass`, `fail` (any blocker), `needs-human-review`.

### 3.2 Optional advisory AI check **[OPT]**
A gpt-6.1-terra call can list statements that look unsupported by the packet's sources. It can only add `needs-human-review` notes; it can **never** pass or fail an article. Off by default until its measured cost is known.

### 3.3 Failure behaviour
- A failed audit **holds** the article. There is no automatic regenerate loop.
- You edit, save, and press re-audit explicitly.
- Each audit run stores the rules version, article revision, findings and timestamp.

### 3.4 Overrides
- Record: administrator, time, reason, rule ids overridden, audit result, article revision.
- The original findings stay visible forever.
- **Not overrideable** by the generic button: A2 (leftover `[VERIFY]`), A5 forbidden claims, and any rule you mark critical (for example regulatory claims) **[PENDING list]**.

---

## 4. Approval and scheduling

1. **Final read**: you read the article and the SEO Record.
2. **Approve**: records who and when; locks the revision.
3. **Choose publish date and time**: stored in UTC, displayed in your local time (India Standard Time).
4. **Publishing runs from a sweeper job** that wakes every few minutes, finds `scheduled` articles whose time has arrived, re-checks they are still approved, not cancelled and not published, then publishes with a **conditional update** so one article can never publish twice **[OPT]**. This replaces one sleeping job per article.
5. **Cancel or reschedule** is allowed until the moment of publishing.
6. A late-waking job re-checks eligibility before publishing.
7. Failed publishing records the error and retries a bounded number of times, then waits for you.

Suggested statuses: `human_review`, `audit_failed`, `approved_for_scheduling`, `scheduled`, `publishing`, `published`, `cancelled`.

---

## 5. Publishing interface and the public blog

- **[RECOMMENDED]** Public blog lives inside the existing nafrok.com site at `/blog`, adding routes only; no login added to the main site. Final decision **[PENDING]**.
- The blog gets articles from a **read-only published endpoint** (or a read-only database user). The filter `status = published AND publishAt <= now` is applied **on the server**, never only in the frontend.
- On publish, the engine calls a **revalidation** hook on the blog so the page appears immediately and the sitemap updates.
- Drafts, scheduled items, audit findings and packets are never reachable by the public.
- Public page data: article, SEO Record fields, JSON-LD, canonical.
- Include `sitemap` entry on publish; RSS feed optional **[PENDING]**.

---

## 6. Monitoring

### 6.1 Screens
- **Spend:** month to date vs cap, by stage, model and article; projection to month end
- **Usage:** tokens in and out, calls, 429 counts, average latency
- **Search API:** calls against weekly and monthly caps and the provider's own limits
- **Jobs:** running, waiting, failed, retried; queue depth; time per stage
- **Quality:** Engine 1 gate failures by rule; audit failures by rule; approval vs rejection rate; edit amount per article
- **Health:** last research run, last publish, sweeper heartbeat

### 6.2 Alerts (dashboard banner first; email later)
80% of monthly cap; cap reached; research run failed; article held over N days; time-sensitive topic nearing expiry; publish failed; sweeper has not run for an hour.

### 6.3 Controls
- **Pause all** new jobs (flag already created in file 03, A12)
- **Cancel pending publication** per article
- **Cap controls:** view and raise the monthly cap with a recorded reason

### 6.4 Logs and activity records
- Append-only activity log for approvals, rejections, edits, overrides, schedule changes, cancellations and publish attempts.
- No secrets in logs. Keep log volume bounded.

---

## 7. Security and access

- **Server-enforced authentication and authorization** for every admin page and API. Hidden URLs and client-only checks are not protection.
- Single named administrator in V1; a maintained auth library **[PENDING choice]**; secure session cookies.
- Admin app on a private subdomain, `noindex`.
- Internal workflow endpoint protected by the platform's signing key.
- Public read endpoint returns published records only; its token is separate from admin credentials.
- Secrets only in environment variables.
- Back up the database; **test a restore** before launch.

---

## 8. Build checklist

### M0. Preconditions
- [ ] Exit criteria for Engines 1 to 3 complete
- [ ] Decisions: blog location, auth library, critical (non-overrideable) rules, alert channel

### M1. Auth and shell
- [ ] Admin login with server-side checks on every route
- [ ] Layout, navigation, empty pages for queue, article, monitoring
- *Done when:* a logged-out request to any admin API is rejected.

### M2. Review queue and editor
- [ ] Queue list and filters
- [ ] Article page with editor, packet panel, SEO panel
- [ ] Revisions saved and diff view
- *Done when:* an edit creates a new revision and the diff shows it.

### M3. Audit engine
- [ ] Rule registry in config with ids, severities and versions
- [ ] Rules A1 to A15 with unit tests, each with a passing and a failing fixture
- [ ] Audit runs stored (`auditRuns`) with findings and revision
- [ ] Re-audit button; failed articles stay held
- *Done when:* every rule is proven by a failing fixture, and failures never trigger regeneration.

### M4. Overrides
- [ ] Override form with a mandatory reason; non-overrideable rules enforced in code
- *Done when:* an override is recorded and the original findings remain visible.

### M5. Approval and scheduling
- [ ] Approve action locks the revision; edit-after-approval invalidates approval
- [ ] Date and time picker with UTC storage and IST display
- [ ] Cancel and reschedule

### M6. Sweeper and publishing
- [ ] Sweeper function (Inngest schedule) with conditional publish
- [ ] Published endpoint with server-side filter; revalidation call; sitemap entry
- [ ] Public blog routes in nafrok.com (additive)
- *Done when:* tests prove duplicate events publish once, a cancelled article never publishes, a late job re-checks, and a draft is never reachable.

### M7. Monitoring
- [ ] Spend, usage, jobs, search API, quality and health screens
- [ ] Alerts and pause switch
- [ ] Activity log

### M8. Production readiness
- [ ] Commercial-eligible hosting plan for the admin app *(verify)*
- [ ] Commercial-eligible Azure subscription or credits *(verify offer terms)*
- [ ] Production MongoDB with backups and a tested restore
- [ ] Production Inngest environment, signing keys, endpoint verification
- [ ] Environment variables set for production; keys rotated from any used in testing
- [ ] Budget alert in Azure; spend cap set in config
- [ ] Domain and DNS for the admin subdomain
- [ ] Search Console and Bing: sitemap confirmed, canonical checked on a sample article

### M9. Launch rehearsal
- [ ] Run the full pipeline once on a real topic, stopping at human approval
- [ ] Publish one article to a private or low-traffic path first, then check the rendered page, canonical, structured data and sitemap
- [ ] Break tests: failed publish, time zone edge (publish near midnight IST), edit after approval, duplicate sweeper, pause during a run

---

## 9. Exit criteria (V1 launch)

- [ ] A full week runs unattended through Engines 1 to 3 and lands in the queue
- [ ] Every audit rule proven by test; no automatic regeneration anywhere
- [ ] No article can publish twice or without final approval
- [ ] Drafts and audit data are not reachable from the public site
- [ ] Monitoring shows accurate spend against measured numbers
- [ ] Pause and cancel controls tested
- [ ] Backup restore tested
- [ ] Files 01 to 06 updated to match what was actually built

---

## 10. Risks and controls

| Risk | Control |
|---|---|
| Wrong article approved because audit "passed" | Audit is checks only; human final read; packet panel beside the article |
| Draft leaks to the public | Server-side filter, separate read token, tests |
| Double publish | Conditional update and idempotency |
| Missed schedule | Sweeper heartbeat alert and late-job re-check |
| Cost surprise | Spend screen, cap, pause |
| Overrides abused | Required reason, record, non-overrideable rules |
| Student-offer terms at launch | M8 commercial subscription item |
| Admin account compromise | Strong auth, single admin, private subdomain, key rotation |

---

## 11. Stage Log (paste into every new chat)

```
STAGE LOG — Engine 4
Current milestone: not started (waiting for Engines 1 to 3)
Last updated: 2026-11-03

Decisions made:
- Blog location: pending
- Auth library: pending
- Non-overrideable rules list: pending (A2 and A5 proposed)
- Alert channel: dashboard only for now

Measured numbers:
- Total monthly spend (measured): not available
- Advisory AI check cost: not measured

Open problems:
- (none)

Next 3 actions:
1. Finish Engines 1 to 3
2. Decide blog location and auth library
3. Confirm critical-rule list
```
