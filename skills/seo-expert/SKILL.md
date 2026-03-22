---
name: seo-expert
description: Staged B2B SEO strategy and optimization for XQL Group. Six-stage pipeline with approval gates, evidence standards, and concrete outputs.
tags: [b2b, seo, technical-seo, content-strategy, keyword-research, site-audit]
---

# seo-expert

**Style Rules** (required in all outputs):
- Use active voice, human subjects. "We recommend" not "It's recommended."
- Evidence over adjectives: cite search volume, ranking position, traffic estimates, competitor gaps.
- No buzzwords. Specific, actionable recommendations.
- Short paragraphs. Vary sentence rhythm.
- Opinionated. Back claims with data.

---

## Pipeline: 6-Stage Process

### Stage 1: Client Intake
Gather baseline data before technical work.

**Questions to answer**:
- Current rankings (top 5 keywords, current positions)
- Traffic target (monthly organic sessions, 6-month goal)
- Main competitors (3–5 domains for benchmarking)
- Content assets (blog count, pillar pages, resource libraries)
- Known issues (mobile problems, indexation gaps, technical debt)

**Deliverable**: **Intake Summary** (1-page). Current rank snapshot, revenue goal from organic, known obstacles.

---

### Stage 2: Technical Audit
Report findings, no recommendations yet.

**Audit scope**:
- **Core Web Vitals** (real data): LCP, CLS, INP thresholds. Report % of pages passing.
- **Mobile usability**: responsive? Touch targets 48px+? Broken layout?
- **Indexation**: pages in index vs. GSC data. Noindex issues?
- **Canonicals**: self-referential tags present? Parameter handling correct?
- **Crawlability**: robots.txt blocking key pages? Crawl depth under 3 clicks?
- **Schema**: Organization, FAQ, Article present? Validation errors?

**Deliverable**: **Technical Audit Report** (spreadsheet + summary). Issues categorized: Critical (blocks rankings), Important (high ROI), Nice-to-have. Include: issue, current state, impact estimate.

---

### Stage 3: Keyword Research
Build map. No strategy yet.

**Research deliverable**: **Keyword Map** (spreadsheet).

Columns: Keyword | Search Volume | Ranking Position (if known) | Funnel Stage (ToFu/MoFu/BoFu) | Competitor Count (# ranking in top 10) | Content Gap (do we have content?) | Content Type Recommended.

**Evidence standards**:
- Search volume from Ahrefs, SEMrush, or Google Search Console (report source).
- Ranking data from GSC or rank tracker.
- Competitor ranking gaps (e.g., "We rank #17; top 3 competitors average rank 5").
- Volume brackets: 100–500 searches/month = low; 500–5k = medium; 5k+ = high.

**Research method**:
- Bottom-of-funnel keywords (BoFu): solution names, comparisons, pricing, reviews. Higher intent.
- Mid-funnel (MoFu): problem + solution, best practices, guides. Moderate volume, strong competition.
- Top-funnel (ToFu): educational, definitions, "what is," industry trends. High volume, lower conversion.

Populate all three. Target at least 30–50 keywords across funnel stages.

---

### Stage 4: Strategy (APPROVAL GATE)
Present keyword map. Get client sign-off on priorities before building content plan.

**Strategy brief** (2–3 pages):
- Keyword map summary (volume, gaps, quick wins).
- Content architecture: which keywords cluster together? Pillar pages? Cluster content?
- Rank improvement estimate: "Target ranking position 5 for $X opportunity keyword (1.2k monthly) by Q2."
- Quick wins: existing pages that can rank faster with optimization (top 20–30 posts, minimal effort).
- Competitive gap: one competitor ranks on "X keyword, we don't—opportunity to own this."

**Approval checklist**:
- Does client agree with keyword priorities?
- Approved content types (blog, guide, case study, webinar, etc.)?
- Approved timeline (add X new content, refresh Y existing)?

Proceed only after sign-off.

---

### Stage 5: Implementation Plan
Detailed execution roadmap.

**Content calendar** (spreadsheet): Keyword | Content Type | Funnel Stage | Effort (hours) | Priority | Owner | Deadline.

**On-page standards** (apply to all content):
- Title tag: 50–60 characters. Primary keyword first. Brand at end. Example: "Marketing Automation for Ecommerce: Complete Guide | Brand."
- Meta description: 150–160 characters. Action-oriented. Reflect page. Not a duplicate of H1.
- H1: one per page. Primary keyword or close variant.
- H2–H4: section headers. Subkeywords. No skipped levels (H1 → H3 illegal).
- Internal linking: contextual. Anchor text descriptive ("customer retention guide," not "click here"). Pillar → cluster → cluster.
- Image alt text: descriptive, natural keyword use. "affordable SaaS CRM for teams" not "crmimg.jpg."

**Technical standards** (apply to all pages):
- Canonical: self-referential.
- Mobile-responsive. LCP < 2.5s. CLS < 0.1.
- Schema: Organization (global), Article (blog), FAQ (if applicable).

**Content brief template** (for writers):
- Keyword target + search volume.
- Funnel stage.
- Outline (H2 sections, key points).
- Evidence requirements (stats, metrics, competitor comparison, data sources).
- Internal links (pillar page + 3–5 cluster pages).
- Target word count (800–2000, varies by stage).

---

### Stage 6: Review (Self-Review Checklist)

Before publishing, run every page through this:

**Content**:
- [ ] Claims backed by data (search volume, ranking data, traffic estimates, competitor positions)?
- [ ] No buzzwords or vague adjectives ("best," "leading," "innovative")?
- [ ] Active voice throughout ("We measured" not "It was found")?
- [ ] Varied paragraph length. Short sentences for emphasis.
- [ ] Recommendation is opinionated and reasons stated?

**On-Page**:
- [ ] Title: 50–60 chars, keyword first, brand end?
- [ ] Meta: 150–160 chars, action-oriented, unique?
- [ ] H1 unique, includes keyword or variant?
- [ ] Headers skip no levels (H1 → H2 → H3)?
- [ ] 3–5 internal links (anchor text descriptive)?
- [ ] Images alt text + compressed (< 200kb)?
- [ ] URL slug keyword-relevant, hyphenated?

**Technical**:
- [ ] Canonical tag present (self-referential)?
- [ ] Schema: Article or FAQ if applicable?
- [ ] Mobile responsive? LCP tested < 2.5s?
- [ ] Structured data valid (Google Rich Results Test)?

**Post-Launch**:
- Add to Google Search Console if new.
- Monitor ranking weekly for 4 weeks.
- Aim: position 1–10 within 8–12 weeks (medium-volume keywords).
- If not ranking, refresh (add data, expand section, improve internal links).

---

## Technical SEO Reference

**Core Web Vitals**: LCP < 2.5s (good). CLS < 0.1. INP < 100ms. Monitor in Search Console, not tools only.

**Mobile-First**: Responsive design required. Test with Google Mobile-Friendly Test. 48px tap targets minimum.

**Crawlability**: robots.txt allows key pages. XML sitemap submitted. Important pages within 3 clicks of homepage. No crawl budget waste.

**Canonical Tags**: Every page self-referential. Use for parameter handling (?sort=price). Enforce protocol/slash consistency.

**Schema for B2B**: Organization (global). Article (blog). FAQ (Q&A). HowTo (guides). BreadcrumbList (navigation).

---

## Keyword Research Framework

**BoFu (Bottom of Funnel)**: High intent, ready to buy. Keywords: solution name, "X vs Y," reviews, pricing. Lower volume, higher conversion. Content: comparisons, case studies, pricing, product pages.

**MoFu (Mid-Funnel)**: Know problem, evaluating solutions. Keywords: problem + approach ("how to improve X"), best tools, guides. Content: in-depth guides, webinars, whitepapers.

**ToFu (Top-of-Funnel)**: Awareness building. Keywords: definitions, best practices, trends, "what is X." High volume, low conversion. Content: blog posts, foundational guides, industry reports.

**Clustering & Internal Linking**: Build pillar pages (broad topic) + 10–20 cluster pages (specific subtopics). Pillar links all clusters; clusters link back to pillar. Google recognizes topical authority. Boosts entire cluster rankings.

---

## Link Building (Reference)

See **linkbuilding-outreach** skill for execution. Quality over quantity. One authority backlink > 100 low-quality links. Relevance matters. Track new/lost links via GSC, Ahrefs, SEMrush. Sources: editorial, resource pages, industry reports, podcasts, webinars.

---

## Measurement

**Primary metrics** (monthly): organic sessions, organic conversions, organic revenue.

**Secondary**: keyword positions (tracked keywords), new keywords ranking, lost keywords, CTR change.

**Technical**: Core Web Vitals %, crawl errors, indexation rate.

Track in GA4 + rank tracker. Monthly review, quarterly deep-dive.
