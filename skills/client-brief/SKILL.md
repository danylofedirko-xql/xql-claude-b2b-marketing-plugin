---
name: client-brief
description: Create comprehensive client onboarding briefs for B2B marketing engagements. Collects ICP, positioning, budget, goals, proof points, and competitive landscape to inform all marketing work. Use when onboarding a new client, starting a new engagement, or building a marketing foundation document. Triggers on: client brief, onboarding, new client, marketing brief, engagement kickoff, client intake, discovery.
process: staged-with-gates
stages:
  - discovery-intake
  - research
  - brief-draft
  - finalize
  - review
approval_gates:
  - stage: brief-draft
    action: pause
    required_role: [account-lead, research-lead]
reference_documents:
  - ../_shared/tone-guide.md
  - ../_shared/slop-rules.md
agency: XQL Group (B2B Marketing)
---

# Client Brief: Staged Production Process

## Overview

A Client Brief is the foundational document for all marketing work. It ensures alignment across the team, provides context for all strategies, and serves as a reference point throughout the engagement.

The brief is produced through a five-stage pipeline with a built-in approval gate after draft completion. Stages: **Discovery Intake** → **Research** → **Brief Draft (PAUSE)** → **Finalize** → **Review**.

Update as new information emerges. This document is a living reference for the entire engagement.

---

## Writing Standards for This Brief

### Critical Style Rules (Embedded)

These rules apply to all content in this brief:

**Active voice. Human subjects.** Every finding should feature the people making decisions or experiencing problems. Write "Marketing leaders prioritize" not "Marketing prioritization is important."

**Evidence over adjectives.** Replace vague descriptors with specific data. Not "The market is growing rapidly" but "The market grew 24% YoY (Source: IDC Q3 2025)."

**No buzzwords. No filler.** Strip jargon: avoid "leverage," "synergies," "best-in-class," "world-class," "innovative," "cutting-edge." Use concrete language: "reduces deployment time by 40%" not "dramatically accelerates deployment."

**Short paragraphs, direct language.** Each paragraph covers one idea. Sentences are clear and concise. Remove hedging: "may improve" becomes "improves."

**Opinionated recommendations backed by research.** Recommendations state what we believe should happen, grounded in evidence. Example: "We should focus on SMB segment (60% of addressable revenue) rather than enterprise (15% penetration rate, 18-month sales cycles)."

### Evidence Standards

All claims must be backed by one of:
- **Market data:** Third-party research (IDC, Gartner, Forrester, etc.) with date and source
- **Competitive intelligence:** Audits of competitor websites, messaging, content strategies
- **Audience insights:** Client interviews, conversations with buyers, survey data, job descriptions from actual hiring

Avoid speculation. Cite sources. Use recent data (within 18 months).

---

## Stage 1: Discovery Intake

### What to Collect

Schedule discovery calls with: Primary stakeholder, marketing lead, sales lead, product/service lead, finance contact (budget).

**Required inputs from client:**
- Company website, pitch deck, latest marketing materials
- Recent customer case studies or testimonials
- Competitor list (who they lose deals to, who they see as alternatives)
- Last 12 months of sales data (deal size, cycle length, win/loss reasons)
- Current messaging documents, positioning statements
- Org chart with decision-makers

**Research you conduct independently:**
- Website audit: current messaging, positioning, clarity
- Competitor analysis: 3-5 direct competitors + 2-3 indirect competitors
- Audience research: Job titles, responsibilities, pain points from LinkedIn, interviews
- Market data: TAM, growth rates, key trends in their space
- Content audit: What content exists? What's missing?

---

## Output Specification: Brief Document Format

**Document structure:**
- Length: 10-15 pages (single-spaced)
- Format: Markdown or Google Doc with clear sections
- Tables: Use for comparative data, metrics, competitive landscape
- Tone: Professional, direct, evidence-based

**Required sections (in order):**
1. Executive Summary (1 page)
2. Business Background (1.5 pages)
3. Ideal Customer Profile (2 pages)
4. Positioning & Proof Points (2 pages)
5. Competitive Landscape (1.5 pages)
6. Marketing Foundation (1 page)
7. Goals, Budget & Metrics (1.5 pages)
8. Sales Process & Handoff (1 page)
9. Engagement Scope (1 page)

**Each section:**
- Leads with evidence, data points, findings
- Avoids adjectives and filler
- Provides actionable insights, not just templates filled in
- Includes sources/citations where applicable

---

## Stage 2: Research

Conduct independent research to fill knowledge gaps before the discovery call and to validate client inputs.

**Deliverables:**
- Competitive analysis document (3-5 direct competitors)
- Market data summary (growth rates, TAM, key trends with citations)
- Audience research brief (buyer personas based on LinkedIn, public interviews)
- Website/messaging audit
- Content audit findings

---

## Stage 3: Brief Draft (PAUSE - APPROVAL GATE)

Synthesize discovery intake and research into a complete brief draft.

**Before submission, check against the Self-Review Checklist (below).**

**Approval gate:** Brief draft is reviewed and approved by account lead and research lead before proceeding to finalization.

**Decision points:**
- Are evidence standards met? (All claims have sources)
- Does tone follow embedded rules? (Active voice, evidence, no buzzwords)
- Are ICP and positioning clear? (Can the team act on this?)
- Are recommendations actionable? (Are next steps obvious?)

If gates are not met, return to research or brief sections for revision.

---

## Stage 4: Finalize

Incorporate feedback from approval gate. Polish language, verify all citations, ensure consistency across sections.

**Final check:**
- All tables are complete
- All sources are cited
- Formatting is clean
- No filler or placeholder text remains
- Key recommendations are highlighted

---

## Stage 5: Review

Present to client for sign-off. Incorporate final feedback. Obtain stakeholder approvals.

---

## Self-Review Checklist: Before Submission to Approval Gate

Use this checklist before submitting the brief draft for approval:

### Completeness
- [ ] Executive summary captures findings and recommendations
- [ ] All discovery intake questions answered
- [ ] No placeholder text or "TODO" remains
- [ ] Stakeholder information complete
- [ ] Goals and metrics are specific and measurable

### Evidence Quality
- [ ] Every claim backed by sources (IDC, Gartner, Forrester, etc. with dates)
- [ ] ICP based on client data, not assumptions
- [ ] Competitive analysis includes real competitor websites, messaging
- [ ] Proof points are verifiable examples from client
- [ ] Sales cycle length, deal size, conversion rates documented

### Actionability
- [ ] Recommendations state what should happen ("Focus on X" vs "Consider X")
- [ ] Next steps for marketing are obvious
- [ ] Channel strategy grounded in client data
- [ ] Positioning distinguishes from competitors with specific capabilities
- [ ] Goals are measurable and tied to business metrics

### Style & Clarity
- [ ] No buzzwords: avoid "innovative," "world-class," "rapidly," "best-in-class"
- [ ] Active voice ("We should focus on X" not "Focus should be placed on X")
- [ ] No filler ("It is important to note," "at the end of the day")
- [ ] Short paragraphs, one idea per paragraph
- [ ] No hedging ("may" → "will," "might" → "does")
- [ ] Evidence supports every claim

### Consistency
- [ ] Same terminology throughout
- [ ] ICP consistent across sections
- [ ] Positioning aligned with differentiators
- [ ] Goals aligned with revenue model and sales cycle

---

## Business Background

### Company Description
Brief overview of what the company does, market positioning, and key products/services.

### Target Industry/Vertical
Primary industry focus or vertical served (if applicable). Example: SaaS, FinTech, Healthcare Tech, etc.

### Key Service Offerings
Primary services or products sold and their core value propositions.

---

## Ideal Customer Profile (ICP)

### Customer Types & Segments

| Customer Type | % of Revenue | Description | Key Job |
|---|---|---|---|
| Startup | % | Early-stage companies, Series A-C | |
| SMB | % | Mid-market companies, $10M-$100M revenue | |
| Enterprise | % | Large companies, $100M+ revenue | |
| Other | % | | |

### ICP Characteristics by Type
Company size range, annual revenue, industry focus, geography, key decision-makers, buying committee size, budget capacity

### Defining Problem/Job
What core problem does the ICP solve? What job are they hiring for?

### Persona Framework
Create 2-3 personas for key buying committee members (background, goals, pain points, evaluation criteria, buying influence)

---

## Service/Product Positioning

### Unique Differentiators
What makes this company different from competitors?

- **Approach-based:** Unique methodology, framework, or way of working
- **Expertise-based:** Depth in specific verticals, technologies, or problem spaces
- **Asset-based:** Proprietary tools, frameworks, templates, accelerators
- **Experience-based:** Track record with specific customer types or outcomes

### Positioning Statement
How does the company want to be perceived vs. alternatives?

### Key Proof Points
- **Industry Expertise:** What verticals/industries have they worked in?
- **Company Types:** Startups? Enterprise? Mix?
- **Outcomes:** What specific results do they deliver?
- **Notable Wins:** Major customers, recognizable brands worked with?
- **Awards/Certifications:** Industry recognition?

### Case Studies
List all available case studies:

| Case Study | Customer Type | Industry | Problem Solved | Outcome |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |

**Best Case Studies:** Which 2-3 case studies best represent the ICP and differentiators?

---

## Marketing Foundation

### Current Positioning & Messaging
How does the company currently describe itself?

What language/metaphors resonate with ICP?

### Content Assets Inventory
**Sales Enablement:** Pitch deck, one-pager, solutions overview, capabilities brochure, pricing document
**Proof Points:** Case studies (count: ___), testimonials, logo deck, ROI calculator
**Thought Leadership:** Blog posts (count: ___), whitepapers, webinars, speaking engagements
**Web:** Homepage, service pages, about page, CTAs
**Content Gaps:** What's missing for positioning/sales?

---

## Business Metrics & Budget

### Revenue Model
How does the company make money?

- **Service Type:** Project-based, retainer, managed services, hybrid
- **Pricing Model:** Fixed, hourly, value-based, tiered
- **Sales Cycle Length:** Weeks/months from first conversation to close

### Project/Contract Metrics

| Metric | Value |
|---|---|
| Average Project Duration | |
| Average Project Budget | |
| Minimum Budget | |
| Maximum Budget | |
| Total Projects Completed | |

### Customer Acquisition

| Metric | Value |
|---|---|
| Average Sales Qualified Lead (SQL) Cost | |
| Average Customer Acquisition Cost (CAC) | |
| Typical Sales Cycle (discovery to close) | |
| SQL to Customer Conversion Rate | |

### Marketing & Sales Investment
**Current:** Annual budget $___, % of revenue __%, Sales team ___ people, Marketing team ___ people
**Methodology:** Percentage of revenue / Fixed amount / Variable based on growth / Cost per lead
**Planned:** Current year budget $___; change +/- $__ (+/- __%); investment areas (content, paid ads, events, tools)

---

## Marketing Goals & Timeline

### Primary Goal
What is the primary marketing objective for this year?

- [ ] Brand awareness
- [ ] Lead generation
- [ ] Customer acquisition
- [ ] Retention/expansion
- [ ] Market expansion
- [ ] Other: ___________

### Specific, Measurable Targets

| Goal | Target | Timeline |
|---|---|---|
| MQLs/leads generated | ___ per month | |
| Conversion rate (lead to SQL) | __% | |
| SQL to customer conversion | __% | |
| New customers acquired | ___ | |
| Revenue target | $___ | |
| Brand awareness lift | ___% | |
| Other: | | |

### Success Metrics
How will we measure success of marketing efforts?

---

## Competitive Landscape

### Direct Competitors
Companies solving the same problem for the same ICP:

| Competitor | Service Type | Key Positioning | Differentiation | Strengths | Weaknesses |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |
| | | | | | |

### Indirect Competitors
Alternative approaches customers might consider instead:

Examples: In-house hiring, freelancers, different service categories, DIY tools

### Competitive Advantages
What can we own that competitors can't match?

- Technical expertise?
- Speed to execution?
- Specific vertical expertise?
- Price point?
- Relationship/partnership model?

### Competitive Positioning
What's our key differentiator vs. alternatives?

---

## Marketing Channels & Performance

### Current Channel Mix

| Channel | Monthly Volume | Cost Per Lead | Conversion to Customer | Status |
|---|---|---|---|---|
| Direct Sales | | | | Active/Inactive |
| Organic Search (SEO) | | | | Active/Inactive |
| Paid Search (SEM) | | | | Active/Inactive |
| Social Media Organic | | | | Active/Inactive |
| Social Media Paid | | | | Active/Inactive |
| Content/Blog | | | | Active/Inactive |
| Email Marketing | | | | Active/Inactive |
| Partnerships | | | | Active/Inactive |
| Events/Webinars | | | | Active/Inactive |
| Referrals | | | | Active/Inactive |
| PR/Thought Leadership | | | | Active/Inactive |
| Other: | | | | Active/Inactive |

### Best Performing Channels
Which channels deliver the highest quality leads? Lowest CAC? Best conversion?

### Underperforming Channels
Which channels should be paused, optimized, or eliminated?

### Channel Opportunities
What new channels should be explored?

---

## Sales Process & Handoff

### Sales Cycle Stages
How does a lead move from MQL to customer?

1. **Lead Stage:** Definition and entry criteria
2. **Qualification Stage:** How leads are qualified
3. **Proposal Stage:** Timeline and process
4. **Negotiation Stage:** Key decision factors
5. **Close Stage:** Final steps to contract

### Lead Scoring
How are leads scored? What makes a sales-qualified lead (SQL)?

### Sales Team Structure
Sales leaders (names, territories, quotas), account executives (specialties, coverage), SDRs, support/implementation

### Marketing-to-Sales Handoff
How does marketing hand off leads to sales?

- Lead quality expectations?
- Timing?
- Documentation?
- Follow-up process?

---

## Engagement Details

### Engagement Scope
What is marketing responsible for?

- Strategy & positioning
- Content creation
- Paid advertising
- SEO/organic
- Sales enablement
- Analytics/reporting
- Other: ___

### Key Stakeholders & Contacts

| Role | Name | Email | Phone |
|---|---|---|---|
| Primary Contact | | | |
| Budget Owner | | | |
| Marketing Lead | | | |
| Sales Lead | | | |
| Product/Service Lead | | | |

### Approval Process & Reporting
Who approves messaging/content/campaigns? Reporting cadence: weekly / monthly / quarterly / other

### Timeline & Milestones

| Milestone | Deliverable | Due Date | Owner |
|---|---|---|---|
| | | | |
| | | | |

---

## Additional Notes

### Brand Guidelines
Brand voice/tone, key messaging themes, visual standards, approved terminology, things to avoid

### Constraints & Considerations
Budget limitations, team capacity, technical requirements, compliance/regulatory needs, geographic/industry restrictions

### Previous Marketing Efforts
What's been tried? What worked? What didn't?

---

## Approval Sign-Offs

### Internal Approvals (Stage 3: Brief Draft Gate)

| Approver | Role | Date | Status |
|---|---|---|---|
| | Account Lead | | Approved/Revisions |
| | Research Lead | | Approved/Revisions |

### Client Approvals (Stage 5: Review)

| Stakeholder | Role | Date | Sign-Off |
|---|---|---|---|
| | Primary Contact | | Approved |
| | Budget Owner | | Approved |
| | Marketing Lead | | Approved |

**Document Status:** [Draft | In Review | Approved | Live]
**Last Updated:** [Date]
**Next Review Date:** [Quarterly or as engagement evolves]
**Version:** [1.0 | 1.1 | etc.]
