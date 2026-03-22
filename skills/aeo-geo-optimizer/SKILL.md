---
name: aeo-geo-optimizer
description: >
  Optimize B2B SaaS & tech content for AI answer engines (ChatGPT, Gemini, Perplexity, Claude) and generative search visibility. AI Engine Optimization (AEO) captures citations in LLM responses through chunked, evidence-backed content strategy.
triggers: AEO, GEO, AI visibility, AI answer engines, generative search, AI citations, content visibility, ChatGPT optimization
agency: XQL Group
category: B2B Marketing
---

# AI Engine Optimization (AEO) Strategy

Target audience: B2B SaaS, software, and tech companies seeking visibility in AI answer engines.

---

## Staged Pipeline & Approval Gates

This skill follows a **5-stage engagement model** with checkpoint gates:

1. **Client Intake** — Establish baseline, audit content inventory, define target queries
2. **AI Visibility Audit** — Analyze current extractability, identify gaps, benchmark competitors
3. **Optimization Strategy** ⏸ **[APPROVAL GATE]** — Present playbook, get buy-in on priorities
4. **Implementation** — Rewrite content, deploy schema, test extraction across engines
5. **Review & Scale** — Track citations, iterate, expand to additional pages

---

## Stage 1: Client Intake (Your First Session)

Answer these three questions upfront:

### What is your current AI visibility?
Run your brand name + key product terms in ChatGPT, Gemini, and Perplexity. Document whether your content appears, how it's cited, and where competitors rank. This is your **baseline**. You're measuring citations, not search rankings.

### What content exists?
Create a **simple inventory**: List 10–15 pages/blog posts your team considers "strategic." For each, note:
- Target query (what would someone ask an AI?)
- Current word count
- Whether it uses question-based headings
- Whether it names sources

### What queries should win?
Define **top 20 target queries** your ICP would ask an AI. Examples for a developer tools company:
- "How do you set up API rate limiting?"
- "What's the difference between webhooks and polling?"
- "How do you handle authentication in microservices?"

These become your **optimization roadmap**. Focus beats breadth.

---

## Stage 2: AI Visibility Audit

### Understand "Chunks": How AI Systems Extract Content

AI systems don't read pages. They extract **semantic chunks** (100–300 tokens, roughly 75–225 words) and cite them in responses.

**Why chunks?** Even with 128K-token context windows, AI systems prefer discrete, bounded chunks because they:
- Rank relevance (matching specific chunks to queries)
- Stay token-efficient (cite only what's needed)
- Enable citability (clear source boundaries)
- Improve quality control (easier to validate)

**Your implication**: Poor structure = poor extractability = zero visibility. Well-structured chunks = effortless citation.

### Analyze Your Current Content

For each target page, ask:

**Are headings questions your audience asks?**

- ❌ "Overview" → ✅ "What is API rate limiting?"
- ❌ "Key Points" → ✅ "When should you implement exponential backoff?"

AI systems match questions to answer chunks naturally. Question-based headings = immediate semantic alignment.

**Does each section open with 1–2 sentence direct answer?**

Pattern: Heading (question) → Lead answer (direct, 1–2 sentences) → Evidence/body (data, examples)

Example:
```
## How do you implement role-based access control (RBAC)?

Define roles (admin, editor, viewer), assign permissions to each role, then map users to roles.
Implement checks at the API layer before executing requests.

[Supporting details: code example, security considerations, common mistakes]
```

**Is each section self-contained?**

A reader should understand a chunk without reading surrounding sections. No "see the table below" (table is pages away). No "as mentioned earlier." Standalone readability = AI extractability.

### Named Sources & E-E-A-T

AI systems weight content from authoritative, trustworthy sources (Google's E-E-A-T framework).

Instead of: "Research shows APIs improve developer experience."
Write: "A 2024 Postman survey of 3,000+ developers found 72% cite API documentation quality as critical to adoption."

**Name the source, cite the data, make it verifiable.** Unsourced claims get deprioritized.

---

## Stage 3: Optimization Strategy (Approval Gate Checkpoint)

### Deliverable: AEO Optimization Playbook

Present a **concrete playbook** covering:

**Content Rewrite Priorities** — Rank target pages by:
- Current AI citation rate (low = high opportunity)
- Traffic potential (high = higher ROI)
- Ease of rewrite (quick wins first)

**Inline Style Rules for Your Content**

Embed these **critical rules** in every piece:

1. **Semantic chunks (100–300 tokens)** — Each H2/H3 section answers one question completely
2. **Lead answers** — 1–2 sentences directly answering the heading; comes before evidence
3. **Question-based H2/H3 headings** — Mirror how users query AI (e.g., "How do you..." not "Getting Started")
4. **Named sources for E-E-A-T** — "Forrester 2024 report" not "research shows"
5. **Active voice, evidence over adjectives** — "We reduced latency by 40%" not "dramatically improved performance"
6. **No buzzwords** — Cut "innovative," "cutting-edge," "leverage," "synergy," "paradigm shift"

See `../_shared/tone-guide.md` and `../_shared/slop-rules.md` for voice & anti-AI writing standards.

**Schema Markup Deployment**

- **FAQ Schema** — For Q&A pages; AI systems extract FAQ pairs directly
- **HowTo Schema** — For step-by-step guides; excellent for procedural queries
- **Article Schema** — For blog/editorial; signals author, date, publisher (E-E-A-T)
- **Organization Schema** — For homepage; establishes company authority

See `references/ai-visibility-guide.md` for complete schema templates.

**Structured Formats AI Loves**

- **Tables** — Comparison tables, metric tables (clear headers, consistent data types)
- **Numbered lists** — Step-by-step guides, processes
- **Bulleted lists** — Pros/cons, key points (2 items beat 3; 3 feels formulaic)
- **Definition pairs** — Bold term + plain-language definition + example

---

## Stage 4: Implementation

### Content Rewrite Template

For each target page:

1. **Add/rewrite H2/H3 headings as questions** — One question per section
2. **Open each section with 1–2 sentence lead answer** — Direct response to heading
3. **Restructure to atomic chunks** — Self-contained sections, no forward/backward references
4. **Add named sources** — Replace vague claims with specific, verifiable sources
5. **Implement schema markup** — FAQ or HowTo JSON-LD in `<head>` or top of `<body>`
6. **Add E-E-A-T signals** — Author name, publication date, update date visible

### Output Specifications

**Audit Report** (before optimization):
```
Page: "Getting Started with APIs"
- Current AI citation rate: 0% (not appearing in ChatGPT/Gemini)
- Citation gaps: No H2 questions, lead sentences bury answers, no schema
- Top target queries not answered: "How do you design a REST API?", "What's the difference between REST and GraphQL?"
- Competitor benchmark: Stripe docs cited in 8/10 target queries
```

**Optimization Playbook** (your roadmap):
```
Priority 1: Rewrite "Getting Started with APIs" (HIGH impact, low effort)
- Add FAQ schema, rewrite headings as questions
- Expected lift: 4–6 AI citations in ChatGPT/Gemini within 4 weeks

Priority 2: Create "REST vs. GraphQL: A Developer's Guide" (NEW content)
- FAQ + HowTo schema, 3–5 comparison tables
- Expected lift: 2–3 citations in target queries
```

**Content Templates**:
- Question-based heading + lead answer format (start here)
- Table template (comparison, metric, feature)
- Bulleted list template (pros/cons, key points)
- Step-by-step numbered template (with code examples)

### Self-Review Checklist: Before Publishing

**Structure**
- [ ] One H1 per page
- [ ] H2/H3 are phrased as questions
- [ ] No skipped heading levels (H1 → H2 → H3)
- [ ] Each section is 75–225 words (ideal chunk size)

**Content Quality**
- [ ] Each section opens with 1–2 sentence direct answer
- [ ] No forward/backward references ("as discussed above," "see below")
- [ ] No vague claims; all assertions sourced and named
- [ ] Tables have clear headers, consistent data types

**Evidence & Authority**
- [ ] Author name and date visible (byline or schema)
- [ ] Sources named, not vague ("Forrester 2024," not "research shows")
- [ ] External links point to authoritative domains
- [ ] No buzzwords (innovative, cutting-edge, synergy, leverage)

**Technical**
- [ ] Schema markup implemented (FAQ, HowTo, Article)
- [ ] Images have descriptive alt text
- [ ] Mobile responsive, page speed green (Core Web Vitals)
- [ ] Validated schema at https://search.google.com/test/rich-results

---

## Stage 5: Review & Scale

### Evidence Standards: AI Citation Tracking

Track **three metrics**:

1. **Citation rate** — How often does your content appear in ChatGPT, Gemini, Perplexity responses to target queries? (Weekly/monthly check)
2. **Source attribution** — When cited, does AI name your brand/domain? (Named vs. implied)
3. **Traffic attribution** — Using UTM parameters, how much organic traffic flows from AI → your site?

### Monitoring Cadence

- **Weekly** — Check top 10 target queries in ChatGPT/Gemini; screenshot results
- **Monthly** — Run full 20-query audit; compare to baseline; note trends
- **Quarterly** — Review which pages drive citations; iterate on structure/evidence

### Iteration Feedback Loop

When a page **isn't cited**, ask:
- Is the heading clear enough? (Rewrite as sharper question)
- Is the lead answer direct? (Move evidence later; answer first)
- Are sources named? (Replace "studies show" with specific source)
- Is the chunk too long? (Split into two sections)

When a page **is cited**, ask:
- What structure worked? (Replicate on similar pages)
- Can we expand this? (Add related subtopics in H3s)
- Are there follow-up queries? (Create companion pages)

---

## Key Differences: AEO vs. SEO

| Aspect | SEO (Google Search) | AEO (AI Answer Engines) |
|--------|------------------|--------------------------|
| **Goal** | Clicks to your site | Direct citations in LLM responses |
| **Success Metric** | Rankings, CTR | AI mentions, citation rate |
| **Content Format** | Long-form keyword-optimized | Atomic chunks with direct answers |
| **Heading Strategy** | Keywords + intent | Questions matching user queries |
| **Citation Value** | Backlinks matter | Source attribution in AI responses |
| **Time to Result** | Weeks to months | Weeks (less competitive at scale) |

Both require authoritative, well-structured content. Good AEO content often ranks well in SEO too.

---

## Tools & Resources

**Chunk Validation**: Test extraction in ChatGPT Plus, Gemini, Perplexity (ask your target query; screenshot results)

**Schema Validation**: https://search.google.com/test/rich-results

**Speed Testing**: https://pagespeed.web.dev

**Citation Tracking**: Google Search Console (impressions) + UTM parameters for AI → click attribution

**Reference Guide**: See `references/ai-visibility-guide.md` for full HTML/schema templates, common mistakes, detailed examples
