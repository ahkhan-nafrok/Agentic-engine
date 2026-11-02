# Engine 3: On-Page SEO — Build Guide

**Stage file 05 of 06** · Draft v0.1 · 2026-11-03
**Attach in a new chat together with:** `01-nafrok-blog-engine-design.md`, `02-resources-and-infrastructure.md`, the `03` and `04` Stage Logs, then paste the **Stage Log** at the bottom of this file.
**Start only after Engine 2's exit criteria (file 04, section 10) are complete.**
**Legend:** **[DECIDED]** · **[RECOMMENDED]** · **[PENDING]** · **[OPT]** · *provisional* = placeholder.

---

## 1. What Engine 3 is

Engine 3 prepares the page-level SEO fields for **one finished article**. It is **mostly template filling by code**. The model (gpt-6-luna) writes only a few short fields.

It does **not** rewrite the article, stuff keywords, invent claims, promise rankings, or publish. Its output is saved **separately** from the article body so Engine 4 and you can inspect it.

**Principle:** presets are fixed, placeholders are replaced per blog from the Topic Packet (description, primary and secondary keywords) and the article (title, summary, headings).

---

## 2. Inputs

- Topic Packet: `description`, `primaryKeyword`, `secondaryKeywords`, `relatedQuestions`, `topicType`
- Article: `title`, `summary`, **headings list**. Not the full body **[OPT]**, which saves tokens and reduces the chance of the model drifting into rewriting.
- SEO config: taxonomy, template pack, site constants, length guidelines

Fresh context per blog. No other articles.

---

## 3. Template pack (what is fixed, what is filled)

| Item | Filled by | Notes |
|---|---|---|
| `<title>` tag | Luna proposes 2 options, code picks the first that passes checks | Length guideline about 60 characters |
| Meta description | Luna | About 155 characters guideline; must reflect the actual article |
| Slug | Luna proposes, code validates | kebab-case, ASCII, no stop-word padding, unique; **never auto-suffixed** |
| Canonical URL | code | `{{BASE_URL}}/{{slug}}`, where `BASE_URL` depends on the blog location decision **[PENDING]** |
| Robots meta | code | Default index, follow; override only by rule |
| Language | code | for example `en-IN` **[PENDING spelling style]** |
| Open Graph tags | code | title, description, type `article`, url, site name, image |
| Twitter card tags | code | |
| JSON-LD `BlogPosting` | code skeleton | headline, description, author, publisher, datePublished, dateModified, mainEntityOfPage, image |
| JSON-LD `BreadcrumbList` | code | Home, Blog, Article |
| JSON-LD publisher/Organization | preset | NAFROK constants **[PENDING values]** |
| FAQ JSON-LD | code | **Only** if the article visibly contains matching questions and answers |
| Author entity | preset | **[PENDING]** |
| Category and tags | Luna **chooses from the approved taxonomy only** | Taxonomy is **[PENDING]** |
| Image alt text suggestions | Luna | For the featured image if one exists |
| **NAFROK script block** | preset | **[PENDING: define what it contains]** |
| Published and modified dates | code, at publish time | Never set by a model |

**Skeleton of the BlogPosting block (placeholders only):**

```
{
  "@context": "https://schema.org",
  "@type": "BlogPosting",
  "headline": "{{title}}",
  "description": "{{metaDescription}}",
  "mainEntityOfPage": "{{canonicalUrl}}",
  "datePublished": "{{publishedAt}}",
  "dateModified": "{{modifiedAt}}",
  "author": { "@type": "{{authorType}}", "name": "{{authorName}}" },
  "publisher": { "@type": "Organization", "name": "NAFROK", "url": "{{SITE_URL}}" },
  "image": "{{imageUrl}}"
}
```

The exact fields and any extra NAFROK data stay **[PENDING]** until you confirm them.

---

## 4. The model's part (Luna) and its limits

**Asks the model for:** two title options, one meta description, a slug proposal, category and tag choices from a given list, alt text suggestions.

**Rules in the prompt:**
- Reflect only what the headings and summary actually contain; do not promise content that is not there.
- Include the primary keyword naturally in the title and description; do not repeat it.
- Choose categories and tags **only** from the provided list; return ids.
- Return JSON only; no rewritten article text.
- No ranking claims and no superlatives.

**Settings:** low randomness; output ceiling from config.

---

## 5. Validation (code, after the model)

| ID | Check | Result if failed |
|---|---|---|
| S1 | Output passes Zod schema | one retry for technical error, then hold |
| S2 | Title length within guideline and contains the primary keyword | try the second option; else hold with reason |
| S3 | Meta description length and contains the primary keyword or a close form | hold |
| S4 | Slug format valid; **unique** in the database; not equal to a rejected topic slug | hold; never auto-suffix |
| S5 | Categories and tags are all in the taxonomy; at most the allowed count | hold |
| S6 | JSON-LD parses; required fields present; URLs well formed | hold |
| S7 | FAQ JSON-LD present only if visible Q and A exist in the article | remove the FAQ block |
| S8 | Canonical equals base URL plus slug | hold |
| S9 | No forbidden words (ranking guarantees, superlatives) | hold |
| S10 | Open Graph values match title and description | auto-fix by code |

Held items appear in Engine 4 for you to fix; nothing is regenerated in a loop.

---

## 6. Optional: internal links **[PENDING decision]**
If you want them in V1: a small **code tool** looks up at most 5 relevant NAFROK service or blog URLs by keyword match against a hand-maintained list, and returns only titles and URLs. They are offered to you in Engine 4 as suggestions. No past article text is used. If you decide against it for V1, leave it for V2.

---

## 7. Output (SEO Record v1)

```
seoRecordId, articleId, topicId, siteId, revision
titleTag, metaDescription, slug, canonicalUrl, robots, language
openGraph{...}, twitter{...}
jsonLd[]                       // BlogPosting, BreadcrumbList, optional FAQ
category, tags[]
imageAlt[]
nafrokScriptBlock              // from the preset, once defined
checks[]                       // S1 to S10 results
ruleVersions, model, tokens, createdAt
```

---

## 8. Limits (Luna deployment)

Same method as file 03, section B13. Provisional ceiling: about 8k input + 1k output per call; low call frequency (one per article). Concurrency 1 across engines, bounded retries, cap check before each call. Record measured tokens in the spend worksheet.

---

## 9. Build checklist

### M0. Decisions needed first
- [ ] Define the **NAFROK script** block
- [ ] Blog location and `BASE_URL`
- [ ] Taxonomy (categories and tags) and the allowed tag count
- [ ] Author entity and publisher constants
- [ ] Featured image plan (none, a template, or generated later)
- [ ] Spelling and language code
- [ ] Internal links in V1: yes or no

### M1. Config and schemas
- [ ] `config/seo/templates`, `taxonomy.json`, `constants.json`
- [ ] Zod schemas for SEO Record and the Luna output
- [ ] Collection `seoRecords`, with a slug unique index in `articles`

### M2. Template engine (code)
- [ ] Placeholder replacement with a strict rule: a missing placeholder is an error, never an empty string
- [ ] Unit tests for each template block

### M3. Luna call
- [ ] Prompt and call with taxonomy ids; fake provider tests; one real call

### M4. Validation
- [ ] Checks S1 to S10 with tests, including a bad slug, a duplicate slug, a tag outside the taxonomy and invalid JSON-LD

### M5. Pipeline wiring
- [ ] Runs after Engine 2 for the same article; idempotency key per article revision
- [ ] If the article body changes later, the SEO Record is marked stale and re-checked

### M6. Limits and hardening
- [ ] TPM and RPM verified; bounded retries
- [ ] Break tests: model returns a tag not in the taxonomy, huge title, malformed JSON, duplicate slug, missing placeholder

---

## 10. Exit criteria

- [ ] Five test articles produce SEO Records passing S1 to S10
- [ ] Generated JSON-LD passes an external structured-data check you run by hand
- [ ] Slug uniqueness enforced by the database, not just code
- [ ] No article text altered by Engine 3
- [ ] Measured cost per article recorded
- [ ] Files 01 and 02 updated

---

## 11. Risks and controls

| Risk | Control |
|---|---|
| Metadata promises content the article lacks | Prompt rule plus S2 and S3 and Engine 4 review |
| Tags drift from the taxonomy | Choose-from-list design and S5 |
| Bad or broken structured data | Template skeleton plus S6 and manual external check |
| Duplicate slugs | Unique index and S4 |
| Dates set wrongly | Dates only by code at publish time |
| Wrong canonical after a blog location change | `BASE_URL` in one config value with a test |

---

## 12. Stage Log (paste into every new chat)

```
STAGE LOG — Engine 3
Current milestone: not started (waiting for Engine 2 exit)
Last updated: 2026-11-03

Decisions made:
- NAFROK script block: not defined
- Blog location / BASE_URL: pending
- Taxonomy: not defined
- Author and publisher constants: pending
- Internal links in V1: pending

Measured numbers:
- Luna tokens per SEO call: not measured

Open problems:
- (none)

Next 3 actions:
1. Finish Engine 2 exit criteria
2. Define the NAFROK script block and taxonomy
3. Decide blog location
```
