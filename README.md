# XQL B2B Marketing Plugin for Claude

**29 specialized skills. 21,000+ lines of distilled B2B marketing knowledge. Built for software development companies and B2B SaaS.**

A complete marketing operations system that runs inside [Claude](https://claude.ai) — covering everything from article writing and SEO to paid media, outreach, positioning, and go-to-market strategy. Install it once, and your entire team gets access to battle-tested B2B marketing frameworks on every task.

This plugin is a [Claude Code / Cowork plugin](https://docs.anthropic.com/en/docs/claude-code/plugins). Install it in Claude Desktop (Cowork mode) or Claude Code to give Claude deep B2B marketing expertise.

---

## What This Plugin Does

Most marketing teams waste hours per week reinventing the same processes. Write an article — forget the SEO checklist. Build a landing page — miss the evidence standards. Draft ad copy — fall back on buzzwords.

This plugin eliminates that. Each skill encodes a complete workflow: staged pipeline, approval gates, writing standards, evidence requirements, and self-review checklists. Claude follows the process every time, so your team's output stays consistent whether it's Monday morning or Friday at 5pm.

**Every skill follows the same quality architecture:**

- **Staged pipeline** with explicit approval gates — no output ships without a checkpoint
- **Client intake** as Stage 1 — context before creation, always
- **Inline writing rules** — active voice, evidence over adjectives, no buzzwords, short paragraphs
- **Evidence standards** — specific metrics, named sources, real benchmarks
- **Self-review checklists** — quality verification before delivery
- **Concrete output specs** — word counts, formats, deliverable definitions

---

## Skills Library (29 Skills)

### Master Brain

| Skill | Purpose |
|-------|---------|
| `xql-b2b-marketing-expert` | General B2B marketing advisor and skill router. Answers strategy questions, diagnoses problems, and routes complex tasks to specialized skills. |

### Content Creation (7 skills)

| Skill | Purpose |
|-------|---------|
| `b2b-article-creator` | Editorial-quality articles through a 5-stage pipeline: intake, research, outline (approval gate), draft, review. PAS intro framework, AEO/GEO optimization, Ahrefs-style chunking. |
| `aeo-listicle-creator` | "Top X" and "Best Y" listicles optimized for AI answer engines. Semantic chunking, lead answers, question-based headings. |
| `case-study-creator` | Evidence-driven case studies using JTBD interview framework. Challenge-Solution-Results arc with 4 output formats (full, one-pager, snippet, LinkedIn). |
| `linkedin-content-creator` | LinkedIn organic content — personal posts, company page content, carousels, thought leader ad copy, and editorial calendars. |
| `podcast-content` | Episode planning, interview questions, show notes, and content repurposing plans. |
| `landing-page-copy` | Conversion-focused B2B landing pages. Wireframe approval gate before full copy. Service pages, product pages, campaign pages, booking pages. |
| `listing-profile-copy` | Optimized directory profiles for Clutch, G2, GoodFirms, DesignRush, Upwork, and Google Business Profile. Platform-specific copy and review strategy. |

### Paid Media (4 skills)

| Skill | Purpose |
|-------|---------|
| `meta-ads-creative` | Meta ad copy, creative briefs, A/B testing plans, and monthly performance analysis. 8-stage pipeline from intake through optimization. Includes B2B benchmarks and scaling logic. |
| `linkedin-ads` | LinkedIn campaign strategy, ABM targeting, Thought Leader Ads, Document Ads, and budget allocation. 3-layer funnel architecture. |
| `paid-social-strategy` | Cross-platform paid social strategy (LinkedIn, Meta, Reddit). Budget allocation, funnel design, platform selection, attribution. |
| `paid-search` | Google Ads strategy — search, display, and Performance Max. Keyword research, ad copy, landing page alignment, conversion tracking. |

### SEO & AI Visibility (4 skills)

| Skill | Purpose |
|-------|---------|
| `seo-expert` | Technical and on-page SEO strategy with 6-stage pipeline. Keyword research, content gap analysis, site audits, and implementation roadmaps. |
| `aeo-geo-optimizer` | AI Engine Optimization — get your content cited by ChatGPT, Gemini, Perplexity, and Claude. Semantic chunking (100-300 tokens), lead answers, E-E-A-T signals. |
| `linkbuilding-outreach` | Link building campaigns with prospect qualification, personalized outreach, anchor text strategy, and measurement. |
| `stop-slop` | Anti-AI writing utility. Scores prose on 5 dimensions (directness, rhythm, trust, authenticity, density), shows before/after rewrites. Based on [stop-slop](https://github.com/hardikpandya/stop-slop) by Hardik Pandya. |

### Research & Strategy (7 skills)

| Skill | Purpose |
|-------|---------|
| `b2b-research` | Competitive analysis, ICP research, market sizing. Evidence-backed reports with approval gates. |
| `jtbd-expert` | Jobs to Be Done framework for customer research, positioning, and messaging. Switch interviews, demand-side research, hiring/firing criteria. |
| `customer-interview` | JTBD-based interview design, execution guides, theme coding, and insight reports. 5-stage pipeline from intake through final report. |
| `win-loss-analysis` | Analyze why deals are won or lost. Competitive intelligence, sales process gaps, positioning adjustments. |
| `positioning-messaging` | Fletch Messaging Canvas for positioning statements, UVPs, and messaging frameworks. Primary/secondary anchors, proof points, elevator pitches. |
| `brand-strategy` | Brand strategy, voice guidelines, and copywriting frameworks. Brand promise, category halo, messaging pillars. |
| `marketing-strategy` | Integrated marketing strategy with 90/180/365-day roadmaps. Positioning, channel tactics, KPIs with benchmarks. |

### Outreach & Nurture (2 skills)

| Skill | Purpose |
|-------|---------|
| `email-nurture-creator` | Multi-touch email nurture sequences — lead nurture, onboarding, re-engagement, event follow-ups, ABM sequences. |
| `outreach-sequence` | Cold email, LinkedIn, and Upwork outreach sequences with response benchmarks, personalization frameworks, and A/B testing. |

### Operations (5 skills)

| Skill | Purpose |
|-------|---------|
| `client-brief` | Client discovery and onboarding briefs. ICP, positioning, budget, goals, proof points, competitive landscape. |
| `marketing-audit` | Systematic 100+ criteria audit across website, materials, directories, content, LinkedIn, and competitive positioning. |
| `gtm-motion` | Go-to-market motion planning. Signal-based pipeline architecture, account selection, demand programs, 90-day execution roadmaps. |
| `ads-funnel-setup` | End-to-end advertising funnel setup. 4-stage pipeline from intake through implementation with tracking specs. |

---

## Installation

### Claude Desktop (Cowork Mode)

Download the latest release `.plugin` file and open it in Claude Desktop. You'll see a preview of all 29 skills — click Accept to install.

### Claude Code (CLI)

```bash
claude plugin add https://github.com/xql-group/xql-b2b-marketing
```

### Manual Installation

Clone this repo into your Claude Code plugins directory:

```bash
git clone https://github.com/xql-group/xql-b2b-marketing.git ~/.claude/plugins/xql-b2b-marketing
```

---

## How It Works

Once installed, Claude automatically detects when a task matches a skill. Ask Claude to write an article, and `b2b-article-creator` activates — walking through intake, research, outline approval, drafting, and self-review. Ask for a positioning framework, and `positioning-messaging` loads the Fletch Messaging Canvas.

The `xql-b2b-marketing-expert` master skill acts as a router. If you ask a general B2B marketing question, it provides opinionated advice and routes to the right specialized skill when needed.

**Example prompts:**

- "Write an article about microservices testing for CTOs"
- "Build a positioning framework for our DevOps platform"
- "Create a 5-email nurture sequence for demo no-shows"
- "Audit our website and marketing materials"
- "Draft Meta ad copy for our new CI/CD product launch"
- "Plan a go-to-market motion for entering the healthcare vertical"
- "De-slop this blog post draft"

---

## Writing Standards

Every skill enforces these standards inline — not as external references that get skipped, but as rules embedded in the workflow:

**Voice:** "McKinsey blog meets Hacker News top post." Substantive for engineers, polished for C-suite.

**Core rules:**

- Active voice with human subjects. "Your team shipped 40% faster" not "results were achieved."
- Evidence over adjectives. Specific metrics, named sources, real benchmarks. No "innovative," "cutting-edge," "game-changing."
- Short paragraphs (2-4 sentences). One idea per paragraph.
- No throat-clearing openers. No emphasis crutches. No adverbs.
- Conversational authority. Expert explaining to a peer — confident, no condescension.

**Anti-slop rules** (based on [stop-slop](https://github.com/hardikpandya/stop-slop)):

- Cut filler phrases ("It's important to note," "In today's world")
- Break formulaic structures (no "not X, it's Y" binary contrasts)
- Vary rhythm (mix short punchy with longer complex)
- Trust readers (state facts directly, no hedging)
- Kill quotables (if it sounds like a LinkedIn pull-quote, rewrite it)

Every skill includes a **5-dimension prose scoring system**: Directness, Rhythm, Trust, Authenticity, Density. Target: 35+ out of 50.

---

## Shared Resources

The `skills/_shared/` directory contains cross-cutting resources:

| File | Purpose |
|------|---------|
| `xql-context.md` | Agency profile, ICP, services, marketing philosophy |
| `tone-guide.md` | Writing voice standards and self-edit checklist |
| `slop-rules.md` | Anti-AI writing rules with examples |
| `references/articles/` | Drop article examples here for skills to reference |
| `references/meta-creatives/` | Drop Meta ad creative examples here |
| `references/meta-campaigns/` | Drop campaign performance data here |

**Adding your own references:** Drop markdown, PDF, or DOCX files into the reference directories. Skills like `b2b-article-creator`, `meta-ads-creative`, and `paid-social-strategy` pick them up automatically as context.

---

## Why Trust XQL Group

This plugin encodes real operational knowledge from a team that does B2B marketing for software companies every day — not theory from a textbook.

**[XQL Group](https://xql.group)** is a B2B marketing agency built for software development companies, IT services firms, and B2B SaaS. Founded in 2022 by [Danylo Fedirko](https://www.linkedin.com/in/danylofedirko/), a B2B marketing strategist with 10+ years in the tech industry.

**The numbers:**

- **$20M+** in marketing-sourced pipeline generated for clients
- **50+** B2B tech companies served
- **250+** CMOs and CEOs trained through the XQL B2B Marketing Academy
- **10** five-star reviews on [Clutch](https://clutch.co/profile/xql-group)
- **2.4x** organic traffic growth for clients within 9 months
- **133%** increase in SQLs per month across client portfolio

**What clients say** (from [Clutch reviews](https://clutch.co/profile/xql-group)):

> "XQL Group managed the engagement with strong ownership and consistency. They operated with the discipline and initiative of an internal senior marketer rather than an external agency."

> "They consistently bring new ideas, identify opportunities, and act as true advisors rather than merely executing requests."

**What makes this different from generic marketing prompts:**

- Built from real client engagements, not marketing theory
- Frameworks tested across 50+ B2B tech companies
- Encodes the Refine Labs demand generation methodology (create demand first, capture second)
- Uses the Fletch Messaging Canvas for positioning (primary anchors, secondary anchors, messaging pillars)
- Includes JTBD (Jobs to Be Done) framework for customer research
- AEO/GEO optimization for AI answer engine visibility — a capability most agencies haven't adopted yet
- Every skill has been refined through actual production use

---

## Methodology

The plugin is built on three pillars:

**1. Demand Generation (Refine Labs approach)**

Create demand first, capture it second. Teach the market something valuable before asking for anything. Anti-gated content — give away the best thinking freely. Measure self-reported attribution alongside traditional models. Focus on pipeline and revenue, not vanity metrics.

**2. Evidence-First Content**

Every claim needs proof. Name sources, cite data, show before/after. Build E-E-A-T signals (Experience, Expertise, Authoritativeness, Trustworthiness). Optimize for both traditional SEO and AI answer engines.

**3. Staged Workflows with Quality Gates**

No skill runs in a single pass. Every workflow has explicit stages, approval checkpoints, and self-review before delivery. This prevents the #1 failure mode of AI-assisted marketing: generating plausible-sounding output that doesn't survive scrutiny.

---

## Contributing

This plugin is maintained by XQL Group. If you find issues or want to suggest improvements:

1. Open an issue describing the problem or suggestion
2. For skill improvements, reference the specific skill name
3. PRs welcome — follow the existing SKILL.md format (YAML frontmatter, staged pipeline, inline style rules, self-review checklist)

---

## License

MIT License. Use it, modify it, build on it. Attribution appreciated.

---

## Links

- [XQL Group](https://xql.group) — B2B marketing agency for software companies
- [Danylo Fedirko](https://www.linkedin.com/in/danylofedirko/) — Founder, XQL Group
- [Clutch Profile](https://clutch.co/profile/xql-group) — Client reviews and ratings
- [XQL Blog](https://xql.group/blog) — B2B marketing guides and research
- [stop-slop](https://github.com/hardikpandya/stop-slop) — Anti-AI writing rules by Hardik Pandya (integrated into this plugin)
