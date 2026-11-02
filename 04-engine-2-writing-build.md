# Engine 2: Writing — Build Guide

**Stage file 04 of 06** · Draft v0.1 · 2026-11-03
**Attach in a new chat together with:** `01-nafrok-blog-engine-design.md`, `02-resources-and-infrastructure.md`, and the finished `03` Stage Log (so we know what Engine 1 delivered), then paste the **Stage Log** at the bottom of this file.
**Do not start this stage until the Engine 1 exit criteria (file 03, Part D) are complete.**
**Legend:** **[DECIDED]** · **[RECOMMENDED]** · **[PENDING]** · **[OPT]** · *provisional* = placeholder · **verify** = confirm on the vendor's page.

---

## 1. What Engine 2 is, and what it is not

Engine 2 does **one thing: write the article** for one approved Topic Packet, in NAFROK's voice, following NAFROK's writing rules.

It does **not** decide whether the topic is good, check whether the facts are true, write SEO tags, choose the slug, audit itself, or publish. It trusts the packet. That is why Engine 1 must be strict (file 03, section 1), and why Engine 4 audits afterwards.

**Model:** gpt-6.1-terra **[DECIDED]**. Terra is used here because factual restraint and natural writing matter most in the article text.

---

## 2. Inputs and context rules

Every call receives only:

1. **The static writing pack** (identical for every blog): Writing Rules, Writing Theme, raw writing samples, Brand Facts.
2. **This blog's Topic Packet** (and, for the draft call, this blog's saved outline).
3. **Optional "your insight" field** for this blog.

It never receives: other articles, previous weeks' topics, registry contents, or chat history. Static pack = configuration, not memory.

**Keep the static pack small and stable.** Set a size ceiling (start at about 4,000 tokens *provisional*) and keep its text identical between calls, which may qualify for cheaper cached-input pricing *(verify that caching applies to these deployments)*.

---

## 3. The writing pack (you provide the raw material)

### 3.1 Raw writing samples **[PENDING from you]**
Purpose: to teach voice and structure from your real writing instead of generic AI tone.
- [ ] Collect 3 to 5 pieces you wrote yourself (a LinkedIn post, an email to a client, a proposal paragraph, a blog draft, even a voice-note transcript).
- [ ] For each, add a short note: who it was for, what it was trying to do, what you like about it.
- [ ] Also write a list of "things I would never say" and "phrases I overuse".
- [ ] Save as `config/writing/samples.md`. Remove any client names or private details first.

### 3.2 Writing Theme (voice, structure, formatting) **[PENDING from you]**
Define in `config/writing/theme.md`:
- Voice (for example: direct, practical, plain English, no hype)
- Sentence style and reading level
- Spelling style (Indian English, British or American) **[PENDING]**
- Typical article structure (intro pattern, headings pattern, conclusion pattern)
- Formatting rules: heading levels, list use, table use, bold use, paragraph length
- How to refer to NAFROK (we/our), and how often

### 3.3 Brand Facts file **[PENDING from you]**
`config/writing/brand-facts.md`, facts the writer may state about NAFROK, and nothing else:
- What NAFROK does (ERP flagship, CRM pipelines, CRM tools, system design, web development)
- Industries served and sizes of client
- Process (how a project runs, what the client gets)
- What NAFROK does differently (only true, provable statements)
- What NAFROK does **not** do
- Claims that are forbidden (guarantees, rankings, unverified client results)
- Real project learnings you are happy to share (anonymized)

### 3.4 Your insight field **[OPT]**
When you approve a packet for writing, you may add 2 to 3 sentences from real experience. They are passed to the writer as "author's insight" and are the strongest anti-generic lever available.

---

## 4. Writing Rules v1 (starter set; your rules replace and extend these)

| ID | Rule |
|---|---|
| W1 | Answer the reader's main question in the first section; do not make them hunt for it |
| W2 | Never invent statistics, citations, client stories, product capabilities, prices or quotations |
| W3 | Any number or factual claim must come from `keyFacts` or `sources` in the packet, or be marked `[VERIFY]` |
| W4 | Cover every item in `mustCover`; respect every item in `mustAvoid` |
| W5 | Use Indian SME context (for example ₹, GST, local examples) only where the packet supports it |
| W6 | Mention NAFROK naturally and sparingly; a call to action at the end; exact limits **[PENDING]** |
| W7 | Keywords appear naturally; no stuffing; no repeating the exact phrase to hit a count |
| W8 | Tax, legal or financial statements need a source in the packet |
| W9 | Do not attack competitors or name them negatively |
| W10 | Time-sensitive topics state the date context ("as of {date}") only if the packet provides it |
| W11 | If the packet is missing something needed, list it under `unresolvedQuestions`; do not fill the gap by guessing |
| W12 | Follow the Writing Theme for tone, structure and formatting |
| W13 | Length range by intent **[PENDING]**; ceilings enforced in code |

---

## 5. Process (per blog, fresh context)

1. **Load** the packet, the static pack and the optional insight. Refuse to start if the packet is not `brief_ready` or has no human approval record.
2. **Outline call:** produces headings and a one-line purpose for each section, mapped to `mustCover` items. Validate with Zod and a coverage check (every `mustCover` item appears in some section). Save as `outline` on the article.
3. **Draft call:** receives the packet, the outline and the static pack. Produces the structured output (section 6). If output is truncated, fall back to writing section by section from the saved outline.
4. **Post-checks (code, no model):** schema valid; no `[VERIFY]` count above the limit; banned phrase list clear; word count in range; every `mustCover` item present in a heading or section; keyword present naturally (count within a sane range, not a target).
5. **Save** as revision 1 with source `engine2`, plus the model, rule versions and tokens used. Status moves to `seo` (Engine 3).
6. **On failure:** one automatic retry only for technical errors (invalid JSON, timeout). Content-quality failures do **not** loop; the article stays held with the reason for you to see in Engine 4.

---

## 6. Output (Article v1)

```
articleId, topicId, siteId, revision: 1, source: "engine2"
title
summary                 // 2 to 3 sentences
bodyMarkdown            // headed sections
sourcesUsed[]           // urls from the packet actually relied on
claimsToVerify[]        // statements the writer was unsure about
unresolvedQuestions[]
wordCount, ctaUsed
ruleVersions, model, tokens, createdAt
```

Engine 2 does **not** output slug, meta tags, categories or tags.

---

## 7. Limits (Terra deployment)

Use the same method as file 03, section B13.

- Provisional ceilings: outline about 6k input + 1.5k output; draft about 10k input + 6k output.
- Largest call about 16k tokens; with a gap of 20 seconds (3 calls per minute) peak is about 48k TPM *(provisional)*. Set the Terra deployment slightly above the measured peak, not at maximum.
- Concurrency 1 across all engines; the article pipeline runs one blog at a time.
- Retries: at most 3 for temporary errors with backoff and `Retry-After`.
- Per-article cost ceiling and the monthly cap checked before each call.
- [ ] Record measured tokens and cost per article in the spend worksheet (file 01, section 3.4).

---

## 8. Quality evaluation (before trusting Engine 2)

Use **three fixed test packets** from Engine 1, run each through Engine 2 twice, and score each article 1 to 5 yourself:

| Dimension | What to look for |
|---|---|
| Fit to packet | Covers `mustCover`, respects `mustAvoid` |
| Truthfulness | Nothing invented; claims trace to the packet |
| Voice | Sounds like you, not generic |
| Usefulness | Would an Indian SME owner learn something actionable |
| Structure | Logical, scannable, right length |
| Restraint | Flags gaps instead of guessing |

Also compare **Terra vs Luna** on one test packet to confirm the split in file 01 is right **[PENDING]**.

---

## 9. Build checklist

### M0. Preconditions
- [ ] Engine 1 exit criteria complete (file 03, Part D)
- [ ] Writing samples, Theme and Brand Facts files drafted (sections 3.1 to 3.3)
- [ ] Decisions: spelling style, length ranges, NAFROK mention limits, named author

### M1. Schemas and storage
- [ ] Zod schemas: Outline, Article v1; collections `articles` and `articleRevisions`
- [ ] Config loader for the writing pack with a size check

### M2. Prompts and calls
- [ ] Static pack assembler (stable text, version stamp)
- [ ] Outline prompt and call; coverage check
- [ ] Draft prompt and call; truncation fallback
- *Done when:* a fake-provider test and one real call each succeed.

### M3. Post-checks
- [ ] Banned phrase list, `[VERIFY]` limit, word range, coverage check, keyword sanity check
- *Done when:* test fixtures with deliberate faults are caught.

### M4. Pipeline wiring
- [ ] Inngest function triggered by `brief_ready`, concurrency 1, idempotency key per topic
- [ ] Status transitions guarded (cannot write an unapproved packet)
- *Done when:* sending the same event twice produces one article.

### M5. Limits and spend
- [ ] TPM and RPM set for Terra; bounded retries tested; cap blocks calls
- [ ] Tokens and cost recorded per article

### M6. Evaluation
- [ ] Section 8 test set run and scored; rules and theme adjusted; re-scored

### M7. Hardening
- [ ] Break tests: truncated output, invalid JSON, packet with thin evidence, model returns invented stat, 429, paused flag
- *Done when:* each leaves a clean held record and no duplicates.

---

## 10. Exit criteria

- [ ] Three test articles score 4 or higher average on every dimension in section 8 *(provisional)*
- [ ] No invented facts in any test article; every claim traces to the packet or is flagged
- [ ] Duplicate events never create duplicate articles
- [ ] Measured cost per article recorded
- [ ] Writing pack files stable and versioned
- [ ] Files 01 and 02 updated

---

## 11. Risks and controls

| Risk | Control |
|---|---|
| Generic tone | Your samples, theme, insight field |
| Invented facts | W2, W3, W11, `[VERIFY]` marker, Engine 4 blocker on leftover markers |
| Weak topic written well | Engine 1 gate and your packet preview |
| Cost creep | Ceilings, one retry, monthly cap |
| Static pack growing quietly | Size ceiling and version stamp |
| Wrong spelling style or tone drift | Theme file plus evaluation scoring |

---

## 12. Stage Log (paste into every new chat)

```
STAGE LOG — Engine 2
Current milestone: not started (waiting for Engine 1 exit)
Last updated: 2026-11-03

Decisions made:
- Spelling style: pending
- Length ranges: pending
- NAFROK mention limits: pending
- Named author: pending

Measured numbers:
- Terra tokens per article (outline / draft): not measured
- Cost per article: not measured

Files ready:
- samples.md: no   theme.md: no   brand-facts.md: no

Open problems:
- (none)

Next 3 actions:
1. Finish Engine 1 exit criteria
2. Write samples, theme, brand facts
3. Decide spelling and length
```
