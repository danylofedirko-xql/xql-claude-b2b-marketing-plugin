# Tone & Voice Guide for B2B Tech Content

## The Voice in One Sentence

A sharp, experienced technologist who explains complex things clearly and isn't afraid to
have an opinion — but always backs it up with evidence.

## Voice Positioning

We sit at the intersection of three reference points:

| Reference | What we take from it | What we avoid |
|-----------|---------------------|---------------|
| **Animalz** | Opinionated, narrative-driven, "teach to fish" editorial approach | Overly informal, too much personality for personality's sake |
| **McKinsey/Deloitte** | Authoritative, data-rich, structured analysis | Jargon-heavy, dry, inaccessible |
| **Ahrefs Blog** | Scannable formatting, practical how-to depth, visual breaks | Overly tutorial-ish tone for senior audiences |

The result: **editorial authority with practical depth** — content that a CTO would share
with their team and a CEO would skim over coffee.

## Core Principles

### 1. Opinionated, Not Neutral

Bad: "There are many approaches to microservices architecture."
Good: "Most teams adopt microservices too early. Here's how to know when you're actually ready."

Bad: "AI can be used in various ways for supply chain management."
Good: "The supply chain teams getting real ROI from AI aren't using it for demand forecasting — they're using it to automate exception handling."

Take a position. Back it up. Acknowledge counterarguments briefly. The reader came here
because they want guidance, not a Wikipedia summary.

### 2. Evidence Over Adjectives

**Kill these words on sight:**
- innovative, cutting-edge, world-class, best-in-class
- transformative, revolutionary, game-changing
- seamless, robust, scalable (unless you explain what you mean)
- leverage (use "use"), utilize (use "use"), synergy

**Replace with specifics:**
- "innovative AI solution" → "a computer vision model that reduced defect detection time from 4 hours to 12 minutes"
- "scalable architecture" → "an architecture that handled 10x traffic growth during Black Friday without adding servers"
- "significant cost savings" → "a 34% reduction in cloud spending over 6 months"

### 3. Teach the Reader to Fish

Don't just tell them what to do. Explain:
- **Why** it works (the underlying principle)
- **When** it doesn't work (the exceptions and edge cases)
- **What** to watch out for (the mistakes others make)
- **How** to evaluate success (the metrics that matter)

Bad: "Use containerization for your microservices."
Good: "Containerization makes sense when your services have different scaling profiles and
deployment cadences. If all your services scale together and deploy on the same schedule,
containers add complexity without proportional benefit. The signal to watch: are your teams
blocked by shared deployment windows?"

### 4. Conversational Authority

Write like a senior engineer explaining something to a respected peer:

- Use "you" and "we" naturally
- Use contractions (it's, don't, we've)
- Ask rhetorical questions to guide the reader's thinking
- Use analogies and concrete scenarios to explain abstract concepts
- Vary sentence length — mix short punchy sentences with longer explanatory ones

**Calibration examples:**

Too casual: "So here's the thing — most companies totally botch their cloud migration and it's kind of hilarious."

Too formal: "Organizations frequently encounter significant challenges during cloud migration initiatives, necessitating a comprehensive strategic framework."

Just right: "Most cloud migrations fail not because the technology is wrong, but because the migration plan doesn't account for the organizational change required. The technical lift is maybe 30% of the work. The other 70% is getting teams to actually change how they build and deploy."

### 5. Short Paragraphs, Atomic Sections

**Paragraph rules:**
- Max 3-4 sentences
- One idea per paragraph
- Lead with the key point (inverted pyramid)
- If you need a transition, make it the first sentence of the next paragraph — not the last sentence of the current one

**Section rules:**
- Each H2 should be self-contained (valuable even if someone lands on it from search)
- Each H3 should answer one specific question or cover one specific point
- Open sections with the "so what" — why should the reader care about this section?
- Close sections with the practical takeaway or transition to the next topic

**Visual breaks:**
- Add a subheading, list, table, or image placeholder every 300-500 words
- Use bullet points for 3+ items, but write them as full thoughts (not fragments)
- Use tables for comparisons, feature lists, or decision matrices
- Mark image opportunities: [IMAGE: description of what would help here]

## Sentence-Level Style

### Do:
- Start sentences with the subject or a strong verb
- Use active voice by default
- Vary sentence length (mix 8-word punches with 20-word explanations)
- Use specific numbers and named sources
- Use em-dashes for asides — they work well in web content
- Use colons to introduce examples and lists

### Don't:
- Start sentences with "It is" or "There are" (weak openings)
- Stack multiple subordinate clauses
- Use passive voice unless the actor is genuinely unknown or irrelevant
- Use semicolons (split into two sentences instead)
- Use exclamation marks
- Use "In today's fast-paced world" or any variant of that opening

## Audience-Specific Calibration

Adapt depth and framing based on the target reader:

| Audience | What they care about | How to write for them |
|----------|---------------------|----------------------|
| **CTO / VP Engineering** | Architecture, scalability, security, tech debt, team productivity | Deep technical detail, system design tradeoffs, real code or architecture examples |
| **CEO / CFO** | ROI, risk, time-to-market, competitive advantage | Business outcomes first, technology second. Quantify everything. |
| **Product Manager** | User impact, feature velocity, data-driven decisions | User stories, product metrics, A/B test results, competitive analysis |
| **Operations / IT Director** | Reliability, automation, compliance, cost optimization | Process improvements, before/after workflows, compliance frameworks |

When writing for mixed audiences (common in B2B), lead with business impact and layer in
technical detail progressively. Use H3 subsections to let technical readers go deeper without
losing business readers.

## Industry Context

Primary domains: custom software development, IoT, data engineering, AI/ML solutions.

When writing about these topics:
- Assume the reader has baseline technical literacy (they know what an API is, what cloud means)
- Don't over-explain fundamentals — link to a glossary or primer instead
- Do explain domain-specific concepts that even technical people outside the niche might not know
- Reference real tools, frameworks, and platforms by name — vague references reduce credibility
- Stay current — mention specific versions, recent releases, and industry developments
