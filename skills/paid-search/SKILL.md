---
name: paid-search
description: Plan and optimize Google Ads campaigns for B2B tech companies — search, display, and performance max. Covers keyword strategy, ad copy, landing page alignment, and conversion tracking. Use for Google Ads, PPC, paid search, search campaigns, or SEM strategy.
triggers:
  - Google Ads
  - PPC
  - paid search
  - SEM
  - search ads
  - Google campaigns
  - pay per click
  - campaign planning
agency: XQL Group
pipeline: 5-stage approval workflow
outputs: Campaign briefs, keyword lists, ad copy variants, negative keyword lists
---

# Paid Search (Google Ads) Strategy for B2B Tech Companies

## STAGED PIPELINE WITH APPROVAL GATES

**Stage 1: Client Intake** → **Stage 2: Keyword & Competitive Research** → **Stage 3: Campaign Architecture (PAUSE FOR REVIEW)** → **Stage 4: Ad Copy & Landing Pages** → **Stage 5: Final Review & Launch**

Each stage has explicit outputs and approval criteria. Progress only after review.

---

## STAGE 1: CLIENT INTAKE

**Deliverable**: Intake summary with strategic constraints and success criteria.

**Required inputs**:
- Monthly budget (total and preferred allocation)
- Primary business goal (lead gen, trial signup, demo bookings, revenue)
- Current campaigns, performance, and pain points
- Target audience (personas, company size, industries)
- Unique value proposition vs. top 3 competitors
- Landing pages available (URL list with page type)
- Sales cycle length and ACV
- Current conversion tracking (GTM? CRM integration?)

**Output format**: One-page intake summary with:
- Budget caps by campaign type
- Lead/conversion targets (monthly)
- Top 5 competitors to monitor
- Current CTR/CPA benchmarks (if available)
- Compliance notes (HIPAA, GDPR, data retention)

---

## STAGE 2: KEYWORD & COMPETITIVE RESEARCH

**Deliverable**: Master keyword spreadsheet with 80–120 keywords organized by intent and campaign.

**Research outputs**:
- Competitor keyword mining (SEMrush/Ahrefs): 3–5 direct competitors, capture their top 50+ non-brand keywords
- Solution keywords by intent tier: High-intent (buying signals, competitor names), Mid-intent (evaluation, comparison), Low-intent (awareness, trends)
- Long-tail keywords: 3–5 word phrases with lower volume, higher intent (B2B norm)
- Negative keyword master list: job seekers, students, freelancers, budget keywords, consumer intent

**Keyword matrix columns**:
| Keyword | Intent | Search Volume | Est. CPC | Campaign | Ad Group | Match Type |
|---------|--------|---------------|----------|----------|----------|------------|
| Example: "Salesforce alternative" | High | 2,400/mo | $3.20 | Non-Brand High-Intent | Competitor Comparison | Phrase |

---

## STAGE 3: CAMPAIGN ARCHITECTURE (APPROVAL GATE)

**Deliverable**: Campaign structure blueprint (pauses here for client sign-off).

**Recommended structure** (adjust per client budget):
1. **Campaign: Brand Keywords** — All brand+product name keywords (Budget: 20% of total)
2. **Campaign: Non-Brand High-Intent** — Competitor names, buying signals, solution keywords (60%)
3. **Campaign: Non-Brand Mid-Intent** — Evaluation, comparison, educational keywords (10%)
4. **Campaign: Display & Remarketing** — Audience-based, no keyword focus (5–10%)
5. **Campaign: Performance Max** — Conversion-optimized, AI-driven (5%)

**Each campaign contains 3–5 ad groups** (organized by keyword theme, e.g., "Competitor vs. Us", "Free Trial", "ROI Case Studies").

**Evidence standards for this stage**:
- CPC estimates within ±15% of actual market rates (verify against Keyword Planner)
- Campaign budget split justified by intent and conversion likelihood
- Negative keyword list excludes 30–40% of irrelevant clicks based on competitor analysis

**PAUSE FOR CLIENT APPROVAL** before proceeding to ad copy. Confirm:
- Campaign structure aligns with budget and goals
- Keyword organization is logical and complete
- No gaps in coverage (all top-priority keywords assigned)

---

## STAGE 4: AD COPY & LANDING PAGES

### Ad Copy Framework: Inline Style Rules

**CRITICAL RULES** (embed in all headlines/descriptions):
- **Active voice only**: "Reduce setup time by 40%", NOT "Setup time reduction achieved"
- **Evidence-driven messaging**: Always include data, proof, or specifics ("5000+ customers" not "leading platform")
- **NO buzzwords**: Ban these words: synergy, innovative, industry-leading, cutting-edge, paradigm, leverage (check against `../_shared/slop-rules.md`)
- **Specific CTAs only**: "Start 30-day free trial" (not "Learn more"), "Request pricing demo" (not "Get started")
- **Character limits enforced**: Headlines max 30 chars, Descriptions max 90 chars (test in Google Ads UI)
- **Tone**: Professional, benefit-focused, B2B formal (reference `../_shared/tone-guide.md` for brand voice)

**Headline template (3 required)**:
1. **Keyword/benefit**: "Reduce Cloud Costs 40%" or "Alternative to [Competitor]"
2. **Proof/differentiation**: "Trusted by 5000+ Companies" or "99.9% Uptime SLA"
3. **Specific CTA + urgency**: "Start Free Trial – No Card Required" or "See Your ROI in 30 Days"

**Description template (2 required)**:
1. **Specific benefit with metric**: "Consolidate data sources. Cut analytics overhead by 60%. Real-time insights."
2. **Social proof + trust signal**: "Used by [Company], [Company], [Company]. HIPAA/SOC2 certified. 24/7 support."
3. **Risk reversal or concrete offer**: "30-day free trial. Full features. Cancel anytime. No setup fees."

**Ad copy by intent tier**:
- **High-Intent**: Direct comparison, cost savings, fast implementation. CTA: "Start Free Trial", "Request Demo"
- **Mid-Intent**: Use cases, features, education. CTA: "Download Comparison", "Watch Demo"
- **Low-Intent**: Problem-centric, thought leadership, trends. CTA: "Read Guide", "Explore Trends"

**Output**: Minimum 3 ad copy variants per ad group (8–12 ads total per campaign).

### Landing Page Alignment

**Alignment checklist**:
- [ ] **Message match**: Landing page H1 mirrors ad headline (or very close)
- [ ] **Mobile optimized**: Load time <3 sec, single-column layout, prominent CTA
- [ ] **Social proof above fold**: Customer logos or testimonials visible immediately
- [ ] **Single primary CTA**: One main action; avoid competing buttons
- [ ] **Form friction minimized**: <5 fields for awareness, <8 for mid-intent, <10 for high-intent conversions
- [ ] **Risk reversal visible**: "No credit card required", "30-day money-back", "Cancel anytime"
- [ ] **UTM tagging complete**: All landing page URLs include UTM_campaign, UTM_content, UTM_medium

**Output**: Landing page recommendations map (ad group → recommended page type + URL).

---

## STAGE 5: FINAL REVIEW & SELF-REVIEW CHECKLIST

Complete this checklist before launch:

**Account Structure**:
- [ ] All 5 campaigns created with correct naming convention
- [ ] 15–20 ad groups created, grouped logically by keyword theme
- [ ] Negative keyword lists assigned (account + campaign level)
- [ ] Daily budget caps set per campaign based on intake targets

**Keyword Quality**:
- [ ] All keywords assigned correct intent tier (high/mid/low)
- [ ] Match types assigned (mostly phrase/exact for B2B; avoid broad)
- [ ] Long-tail keywords (3–5 words) comprise 40%+ of list
- [ ] No keyword appears in 2+ ad groups (avoids internal competition)

**Ad Copy Quality**:
- [ ] All headlines in active voice, evidence-driven, no slop (verify against tone & slop guides)
- [ ] CTAs specific and concrete ("Request demo", not "Get started")
- [ ] Keyword appears in ≥1 headline per ad group (relevance signal)
- [ ] 0 ad copy exceeds character limits
- [ ] 3+ ad variants per ad group ready to deploy

**Tracking & Measurement**:
- [ ] GTM container ID assigned and verified on all landing pages
- [ ] Conversion events defined: Lead submission, Demo booking, Free trial, Phone call
- [ ] Conversion values assigned (estimated revenue per action)
- [ ] Enhanced conversions enabled (customer match data prepared)
- [ ] Attribution model chosen (first-click, last-click, or data-driven)

**Budget Allocation**:
- [ ] Daily budgets = monthly budget ÷ 30.4 (auto-adjust for intent tier)
- [ ] Non-brand high-intent receives 60% of budget (highest ROI tier)
- [ ] Brand receives 20%, display 10%, testing 5–10%
- [ ] Bid strategy assigned per campaign (CPA target, ROAS, or manual)

---

## CAMPAIGN ARCHITECTURE FOR B2B TECH

Google Ads campaigns serve distinct strategic purposes across the funnel. Organize your account by campaign type, not just keywords, to ensure proper budget allocation and measurement.

### Campaign Types with Evidence Standards

#### 1. Search Campaigns: Brand Keywords
- **Budget**: 20% of total search budget
- **Expected CTR**: 15–25% | **Expected CPC**: $2–$8 | **Expected Conv. Rate**: 20–35%
- **Quality Score target**: 8–10 (brand keywords should be prime performer)
- **Ad copy focus**: Brand positioning, unique value prop, strong CTA
- **Negative keywords**: All non-brand competitors, job seeker keywords

#### 2. Search Campaigns: Non-Brand High-Intent Keywords
- **Budget**: 60% of total search budget (largest allocation)
- **Expected CTR**: 2–5% | **Expected CPC**: $1–$5 | **Expected Conv. Rate**: 8–15%
- **Quality Score target**: 6–8 (proof, keyword relevance, landing page quality)
- **Ad copy focus**: Benefit-driven headlines, keyword in copy, differentiation vs. competitors
- **Negative keywords**: Job seekers, students, freelancers, budget-oriented terms

#### 3. Search Campaigns: Non-Brand Mid-Intent Keywords
- **Budget**: 10% of total search budget
- **Expected CTR**: 1–3% | **Expected CPC**: $0.80–$3 | **Expected Conv. Rate**: 3–8%
- **Quality Score target**: 6–7 (balance between intent and education)
- **Ad copy focus**: Use cases, features, educational tone
- **Negative keywords**: Job keywords, free/cheap keywords

#### 4. Display & Remarketing Campaigns
- **Budget**: 5–10% of total search budget
- **Expected CTR**: 0.3–0.8% | **Expected CPC**: $0.50–$2 | **Expected Conv. Rate**: 3–8%
- **Quality Score target**: N/A (display uses relevance score instead)
- **Ad copy focus**: Social proof, risk reversal, specific offer
- **Frequency cap**: 3–5 impressions/user/day (avoid ad fatigue)

#### 5. Performance Max Campaigns
- **Budget**: 5% of total search budget
- **Expected CTR**: 3–6% (blended) | **Expected CPC**: $1–$4 | **Expected Conv. Rate**: 10–18%
- **Minimum requirement**: 50–100 conversions/month to optimize (enforce before launch)
- **Ad copy focus**: Multiple headline/description combinations for AI testing

---

## Keyword Strategy: Building a B2B Tech Keyword Universe

### Keyword Categories by Intent

**High-Intent Keywords** (Campaign: Non-Brand High-Intent):
- Competitor names: "alternative to [competitor]", "[competitor] vs [your company]"
- Solution keywords: "[product category] for [industry]", "best [solution type]"
- Buying signals: "free trial [solution]", "[solution] pricing", "how to implement [solution]"
- Expected performance: 2–5% CTR, $1–$5 CPC, 8–15% conversion rate

**Mid-Intent Keywords** (Campaign: Non-Brand Mid-Intent):
- Solution exploration: "how to [solve problem]", "best practices for [use case]"
- Evaluation keywords: "[solution category] comparison", "[solution category] features"
- Expected performance: 1–3% CTR, $0.80–$3 CPC, 3–8% conversion rate

**Low-Intent Keywords** (Campaign: Non-Brand Low-Intent or YouTube):
- Broad problem keywords: "[industry] challenges", "[problem type] solutions"
- Research keywords: "[industry] trends 2025", "[topic] best practices"
- Expected performance: 0.5–1.5% CTR, $0.50–$1.50 CPC, <3% conversion rate

### Keyword Research Outputs (Stage 2 Deliverable)

Master keyword spreadsheet minimum 80–120 keywords with columns:
- Keyword | Intent Tier | Search Volume | Est. CPC | Campaign Assignment | Ad Group | Match Type | Competitor bid (if tracked)

Organize by:
1. Campaign structure (Brand, High-Intent, Mid-Intent)
2. Keyword theme within each ad group (e.g., "Competitor Comparison", "Free Trial", "ROI Case Studies")
3. Match type priority: Exact > Phrase > Broad match (B2B standard)

**Negative keyword master list** (apply to all campaigns):
- Job seeker: jobs, careers, hiring, apply, employment, resume
- Student/education: course, learn, tutorial, training, certification
- Consumer intent: personal, home, free [service], crack, download free
- Budget-conscious: cheap, discount, coupon, save, deal
- Non-decision makers: freelance, side project, hobby, consultant
- Review monthly against search term report and add emerging negatives

---

## Conversion Tracking & Attribution Standards

**Evidence requirements for Stage 5 approval**:
- **Conversion events**: Minimum 3 defined (Lead submission, Demo booking, Free trial signup)
- **Quality Score targets by campaign type**: Brand 8–10, Non-Brand High-Intent 6–8, Mid-Intent 6–7, Display 5–7
- **CPC benchmarks**: Brand $2–$8, Non-Brand High $1–$5, Mid $0.80–$3, Display $0.50–$2
- **Conversion rate expectations**: Brand 20–35%, Non-Brand High 8–15%, Mid 3–8%, Display 3–8%
- **CPA target calculation**: (Monthly budget ÷ Lead target) = CPA threshold

**GTM + Enhanced Conversions setup**:
- GTM container installed on all pages and conversion events verified (form submission, page view, scroll depth)
- Conversion values assigned: Free trial = $50, Demo = $200, SQL = $500 (adjust per client ACV)
- Customer match data uploaded (email, phone from CRM) for offline conversion attribution
- Monthly offline conversion import from sales team (closed deals mapped to source campaign via GCLID or UTM)

---

## Ad Copy: Final Requirements

**Inline style rules** (non-negotiable):
- Active voice always ("Reduce costs by 40%" not "Achieve cost reduction")
- Evidence-driven: include metrics, customer count, certifications, or third-party proof
- No slop words (innovative, industry-leading, synergy, paradigm, cutting-edge, leverage) — reference `../_shared/slop-rules.md`
- Specific CTAs only: "Start 30-day free trial", "Request demo", "View pricing" (not "Learn more", "Get started")
- Character limits: Headlines max 30 chars (30 character limit in Google Ads UI), Descriptions max 90 chars

**Tone & brand voice** (reference `../_shared/tone-guide.md` for client-specific overrides):
- Professional, benefit-focused, B2B formal
- Avoid first-person (we, us) unless specifically warranted by client brand
- Use numbers, percentages, specifics over general claims
- Match the buying process stage (high-intent = direct CTA, mid-intent = educational, low-intent = problem-centric)

**Ad copy performance expectations**:
- High-Intent campaigns: 2–5% CTR, $1–$5 CPC, 8–15% conversion rate
- Mid-Intent campaigns: 1–3% CTR, $0.80–$3 CPC, 3–8% conversion rate
- Low-Intent campaigns: 0.5–1.5% CTR, $0.50–$1.50 CPC, <3% conversion rate

**Minimum output per campaign**: 3 ad variants (9 total = 3 headlines × 3 descriptions per ad group, minimum 3 ad groups per campaign)

---

## Landing Page Alignment & Conversion Optimization

**Core principle**: Every ad must land on a page matching its promise and audience.

**Message match requirements**:
- Landing page H1 mirrors or closely echoes ad headline
- Ad CTA ("Start 30-day free trial") reflected in prominent landing page CTA button
- Audience specificity maintained (e.g., ad targets "data engineers" → landing page copy addresses engineering workflows, not data analysts)

**Technical requirements**:
- Load time <3 seconds (test on mobile; PageSpeed Insights score 85+)
- Mobile-responsive, single-column layout, tappable CTAs (min 44x44px)
- Social proof visible above fold (logos, testimonials, customer count)
- Single primary CTA button (secondary CTA optional only)
- Form friction minimized: <5 fields for awareness, <8 for mid-intent, <10 for high-intent

**Conversion tracking on landing pages**:
- UTM tagging complete (utm_campaign, utm_content, utm_medium)
- GTM conversion pixel verified firing on form submission or CTA click
- Goal tracking: Form submission, button click, page scroll depth (25%, 50%, 75%)

**Landing page outputs**: Map each ad group → recommended page type + URL, with audit checklist completed

---

## Optimization Cadence

**Weekly**: Monitor CTR, CPC, conversion trends; pause underperforming keywords (>20% above CPA target, >20 clicks); adjust bids (+5–10% on top performers, -10–20% on low performers).

**Monthly**: Full campaign audit; launch 2–3 new ad variants per ad group; add 10–20 new keywords; reallocate 10–20% budget from bottom 20% to top performers; review Quality Scores.

**Quarterly**: Funnel analysis (click → form → sales conversation → close); CAC comparison across campaigns; messaging audit (top themes documented); keyword universe refresh; account structure consolidation.

---

## XQL Group Paid Search Skill — Reference & Support

For more on tone, brand voice, and avoiding slop language, reference:
- `../_shared/tone-guide.md` — Client-specific brand voice standards
- `../_shared/slop-rules.md` — Words/phrases to avoid (innovative, synergy, paradigm, etc.)

For questions on campaign optimization, attribution, or bid strategy, refer to the **Evidence Standards** section in this skill (CPC benchmarks, Quality Score targets, conversion rate expectations by campaign type).

---

## END OF SKILL FILE

