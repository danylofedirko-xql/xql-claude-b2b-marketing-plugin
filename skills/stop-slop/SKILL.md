---
name: stop-slop
description: >
  De-slop B2B prose. Remove AI writing patterns, restore human voice. Utility skill: analyzes text on 5 dimensions, shows before/after rewrites with tracked changes.
aliases:
  - review copy
  - edit writing
  - check for AI
  - improve writing
  - de-slop
  - AI check
  - writing critique
triggers:
  - review copy
  - edit writing
  - check for AI
  - improve writing
  - make it sound human
  - remove AI patterns
  - stop slop
  - de-slop
  - AI check
  - writing critique
use_cases:
  - Articles, landing pages, case studies
  - Sales emails, LinkedIn posts, ad copy
  - Website copy, proposals, pitch decks
  - Any prose before publishing or shipping
author: XQL Group
type: utility
---

# stop-slop

De-slop B2B prose. Remove AI writing patterns from any text — articles, emails, landing pages, case studies, sales copy, website content — to restore human voice and boost credibility.

**This is a utility skill.** It analyzes text on 5 dimensions (Directness, Rhythm, Trust, Authenticity, Density), shows side-by-side before/after rewrites with tracked changes, and delivers actionable edits.

---

## Staged Pipeline

### Stage 1: Text Input
Paste the prose to review. Can be a sentence, paragraph, or full document.

### Stage 2: Analysis — Score on 5 Dimensions
Rate each dimension 1–10 (total /50):

1. **Directness** — Does it say what it means immediately? No filler, no waffling, no setup?
2. **Rhythm** — Do sentences vary in length? Does it flow when read aloud? No tedium?
3. **Trust** — Does it feel honest? No false authority, no overselling, no hand-holding?
4. **Authenticity** — Does it sound like a real person? Conversational? Specific? Human?
5. **Density** — Is every word earning its place? No redundancy, no rambling, no padding?

**Scoring:** 9–10 = Excellent | 7–8 = Good | 5–6 = Okay | 3–4 = Weak | 1–2 = Needs full revision

**Total below 35/50:** Triggers rewrite.

### Stage 3: Rewrite — PAUSE & Show Before/After
Show original text with slop patterns highlighted. Show rewritten version with tracked changes marked. Ask: "Should I polish further?"

### Stage 4: Final Polish
Apply refinements. Tighten rhythm. Cut redundancy. Verify all 8+ rules are met.

### Stage 5: Review & Ship
Run final checklist. Confidence score. Ready to deliver.

---

## The 8+ Core Anti-Slop Rules

All rules are patterns + before/after examples. Reference the inline slop patterns.

### Rule 1: Cut Filler Phrases

Kill throat-clearing openers, emphasis crutches, and every adverb.

**Patterns:**
- Openers: "Here's the thing" "In today's world" "It's important to note that" "The reality is" "When all is said and done" "At the end of the day"
- Adverbs (emphasis crutches): basically, really, quite, very, actually, literally, simply, clearly, obviously, certainly, definitely, incredibly, remarkably

**Before:** "Honestly, we've basically revolutionized how teams collaborate."
**After:** "We reduced meeting time by 40% on average."

**Before:** "Interestingly, customer retention improved significantly."
**After:** "Customer retention jumped to 89%."

**Before:** "It's important to note that speed really matters."
**After:** "Speed matters. Slow deployments cost revenue."

---

### Rule 2: Break Formulaic Structures

No binary contrasts. No negative listings. No dramatic fragmentation. No rhetorical setups. No inanimate subjects doing human actions.

#### Binary Contrast ("not X, it's Y")
Sets up a false choice. Weak. State Y directly.

**Before:** "We don't just build software. We build outcomes."
**After:** "We ship software that grows revenue."

**Before:** "It's not a tool. It's a movement."
**After:** "The tool automates 60% of your workflow."

#### Negative Listing (what you DON'T do)
Defines yourself by absence. Reader remembers what you avoid, not what you do.

**Before:** "We don't use templates. We don't rush. We don't ignore edge cases."
**After:** "We build custom infrastructure for every client."

**Before:** "We're not offshore. We're not a body-shop. We're not inexperienced."
**After:** "We're local, senior, and we stay involved post-launch."

#### Dramatic Fragmentation
Short. Punchy. Sentences. Like this. Exhausting. Listicle-energy.

**Before:** "The result? Chaos. Missed deadlines. Frustrated teams."
**After:** "Clients missed deadlines and teams got frustrated."

**Before:** "Three things matter. Speed. Clarity. Execution."
**After:** "Speed, clarity, and execution all matter. Speed wins contracts. Clarity wins sprints."

#### Rhetorical Question → Answer
Wastes a sentence. Feels like setup. Condescending.

**Before:** "What's the biggest challenge in SaaS scaling? It's finding product-market fit."
**After:** "Most SaaS companies struggle to find product-market fit. We help them there."

**Before:** "Why does this matter? Because customers demand it."
**After:** "Customers demand it. If you don't ship it, a competitor will."

---

### Rule 3: Active Voice Always

Every sentence needs a human subject doing something. No passive. No inanimate objects performing human actions.

**Passive voice patterns:**
- "The platform was built to handle…"
- "Results were achieved through…"
- "It was found that…"
- "Improvements were made…"

**Before:** "The website was redesigned to improve conversion."
**After:** "We redesigned the website and conversion rate jumped 23%."

**Before:** "It was decided that speed matters."
**After:** "We prioritize speed. Fast deployments win in market."

#### Inanimate Doing Human Action
Removes agency. Empty authority.

**Before:** "The data shows that…"
**After:** "Our analysis found that…" (or "Clients reported that…")

**Before:** "The dashboard empowers teams to make faster decisions."
**After:** "Teams using the dashboard make decisions 40% faster."

**Before:** "This strategy accelerates growth."
**After:** "Clients who implement this strategy hit $1M ARR in 18 months (vs. 28)."

**Before:** "These tools unlock potential."
**After:** "With these tools, your team ships 2x more features per quarter."

---

### Rule 4: Be Specific

No vague declaratives. Name the specific thing. No lazy extremes.

**Vague declaratives:**
- "The reasons are structural."
- "There are many benefits."
- "This changes the game."
- "It's a transformative approach."
- "Success requires alignment."

**Before:** "Our approach delivers results."
**After:** "Clients ship product 30% faster using our development process."

**Before:** "We help teams be more efficient."
**After:** "We reduce code review cycles from 3 days to 4 hours."

**Before:** "The impact is far-reaching."
**After:** "This change affects 40% of your API calls and saves 2 hours of manual work per week."

#### No Lazy Superlatives
"We never miss deadlines." (No one never misses.) "The best in the industry." (Best by what metric?) "Revolutionary." (How?)

**Before:** "We have the best customer support."
**After:** "Median support response time is 2 hours. 95% of issues resolved same day."

**Before:** "We're industry-leading."
**After:** "We handle 50% more concurrent users than our closest competitor."

---

### Rule 5: Put the Reader in the Room

"You" beats "People." Specifics beat abstractions.

**Before:** "Developers appreciate clean code."
**After:** "When you open the codebase, it's clean. No deciphering needed."

**Before:** "Companies need to scale sustainably."
**After:** "As your user base grows to 100k, you need infrastructure that handles 10x without hiring DevOps."

**Before:** "Teams benefit from faster shipping."
**After:** "Your team can now deploy 10x per day instead of once per week."

**Before:** "Our platform drives innovation in data management."
**After:** "Your data pipeline runs in 40 minutes instead of 8 hours."

---

### Rule 6: Vary Rhythm

Mix sentence lengths. Two items beat three. End paragraphs differently. No em-dashes.

**Rhythm violations:**
- 3+ sentences of the same length in a row (boring)
- Every paragraph ending with a punchy one-liner (predictable)
- Em-dashes everywhere (punctuation tell)

**Before:** "We work with early-stage founders. We work with growth-stage teams. We work with late-stage enterprises."
**After:** "We work with early-stage founders. We help growth-stage teams ship 2x faster. Enterprise clients use us to handle 10M+ events daily without scaling headcount."

**Before:** "The team is distributed across five countries. The technology stack is modern. The process is proven."
**After:** "The team spans five countries. We use modern tech. But what matters is the process — we ship on time, every time."

**Em-dashes are a tell:**
**Before:** "The timeline is tight — we know that — but we ship anyway."
**After:** "The timeline is tight. We know it. We ship anyway."

---

### Rule 7: Trust Readers

State facts directly. Skip softening, justification, hand-holding.

**Softening language:**
- "Some might say…" "It could be argued that…" "One might think…" "Perhaps…" "In some cases…" "It seems that…"

**Before:** "Some might argue that skipping code review saves time."
**After:** "Skipping code review saves 2 days per sprint. It costs you 3 weeks in bug fixes."

**Hand-holding** (treating reader as dumb):
- "As you may know…" "You probably understand…" "It's common knowledge that…"

**Before:** "As you probably know, hiring engineers is expensive."
**After:** "Hiring a senior engineer costs $200k+/year in salary and benefits."

**Justification chains** (over-explaining):
- "That said…" "However…" "Of course…" "It's worth noting that…" "To be fair…"

**Before:** "We're not the cheapest agency. However, we deliver results faster than our competitors. Of course, quality is important too."
**After:** "We cost more than template shops. You get code that scales and ships on time — paying less up front costs you later."

---

### Rule 8: Cut Quotables

If it sounds like a pull-quote or motivational poster, rewrite it as a specific claim or observable fact.

**Quotable patterns:**
- "The future of X is here."
- "Everything changed when we…"
- "This is the way."
- "The X we needed."
- Anything ending with "…and that's everything."

**Before:** "The future of development is collaborative."
**After:** "Developers shipping solo get 30% more done, but break 2x more things. Teams moving code through review catch regressions before production."

**Before:** "Everything changed when we introduced pair programming."
**After:** "After switching to pair programming, bug count dropped 40% and junior developers leveled up twice as fast."

**Before:** "We're the partner you need."
**After:** "Last 12 clients grew revenue by 65% in year two. We stay involved post-launch."

---

### Rule 8+: Cut Buzzwords

Lazy, overused, empty. Replace with specific claims.

**Patterns:**
- "unlock," "leverage," "transform," "empower," "innovative," "cutting-edge," "disrupt," "synergy," "paradigm shift," "game-changing," "best-in-class," "industry-leading," "revolutionary," "next-generation," "seamless," "intuitive," "robust," "scalable" (without numbers), "world-class," "state-of-the-art"

**Before:** "We unlock enterprise-scale innovation."
**After:** "We handle 500M events per day without scaling ops."

**Before:** "Our platform is next-generation and cutting-edge."
**After:** "Built on microservices. Deploys in 15 minutes. 99.98% uptime."

---

## Self-Review Checklist

Run this before delivering ANY prose.

- [ ] **Any adverbs?** (really, very, quite, basically, literally, clearly, obviously, certainly, definitely) Kill them.
- [ ] **Any passive voice?** (was, were, is being) Find the actor. Make them the subject.
- [ ] **Inanimate thing doing human verb?** ("The data shows," "The platform empowers") Name the person. Show what they do.
- [ ] **Wh- question starter?** ("What is X?" "Why does Y?") Restructure to a statement.
- [ ] **Throat-clearing opener?** ("Here's the thing," "Here's what") Cut to the point.
- [ ] **"Not X, it's Y" contrast?** State Y directly.
- [ ] **Three consecutive sentences of the same length?** Break one. Vary length.
- [ ] **Paragraph ends with a punchy one-liner?** Vary how paragraphs end.
- [ ] **Em-dash anywhere?** Remove it. Use a period or restructure.
- [ ] **Vague declarative with no metric?** Name the specific thing or number.
- [ ] **Rhetorical question setup?** State it as fact.
- [ ] **Multiple calls-to-action in one section?** Keep it single.
- [ ] **Any buzzwords?** Replace with a specific claim or number.

**Scoring template:**

| Dimension | Score (1–10) | Notes |
|-----------|----------|-------|
| Directness | — | No filler, no setup, says it immediately |
| Rhythm | — | Sentences vary. Flows aloud. No tedium. |
| Trust | — | Honest. No false authority. No hand-holding. |
| Authenticity | — | Sounds human. Conversational. Specific. |
| Density | — | Every word earns its place. Tight. |
| **TOTAL** | **/50** | Below 35 = Rewrite. 35+ = Ship. |

---

## Output Specifications

**Stage 2 output (Analysis):**
- Dimension scores with brief reasoning
- Total score
- Flag (Green = Ship | Yellow = Polish | Red = Rewrite)

**Stage 3 output (Rewrite):**
- **BEFORE:** Original text with slop patterns highlighted and labeled
- **AFTER:** Rewritten version with tracked changes (added/removed) marked
- **Changes summary:** "Removed 2 adverbs, 1 em-dash. Cut filler phrase. Made subject explicit. Added metric."

**Stage 5 output (Final):**
- Final score
- Word count before/after
- Confidence: Ready to ship

---

## Why This Matters for B2B Tech

AI-written content sounds the same: earnest, vague, buttoned-up, forgettable. In B2B tech, you compete on specificity and credibility. Readers know their own pain and can smell bullshit. Human writing is recognizable.

The difference:
- **Slop:** "We deliver transformative results and unlock innovation."
- **Human:** "Last client went from 3 deployments/month to 30 because we rebuilt their CI/CD in 8 weeks."

The reader remembers the second one. So does the decision-maker.

---

## Slop Pattern Reference

See `/references/phrases.md` for the full banned phrases list and `/references/structures.md` for structural patterns with diagnostic counts.
