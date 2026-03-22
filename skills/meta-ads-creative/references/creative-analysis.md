# Creative Analysis Playbook

## Setting Up Creative Tracking

Creative performance data is only useful if you track it consistently. Here's how to structure your creative tracking for Meta campaigns.

### Tracking Dimensions

Track EVERY ad by two dimensions:
1. **Imagery Type** (the visual)
2. **Copy Angle** (the messaging framework)

### Imagery Types
- Static Image
- Carousel (3-5 cards)
- Video (30-60 sec testimonial or demo)
- Document/PDF Preview
- Before/After
- Data Visualization

### Copy Angles
- Problem-Agitation-Solution
- Social Proof Lead (stat or testimonial)
- Question Hook
- Stat-Driven
- Story/Narrative
- Call-to-Action Focused
- Founder/CEO Credibility

### Naming Convention for Ads
Use this naming structure to make tracking automatic:
```
[Campaign] - [ImageryType] - [CopyAngle] - [Version]
```

Examples:
- Demo_Trial - StaticImage - ProblemSolution - v1
- Enterprise_ABM - Video - SocialProof - v2
- TopOfFunnel - Carousel - Story - v1

This allows you to pivot tables in your reporting by Imagery Type and Copy Angle quickly.

## Creating Your Creative Tracking Sheet

### Minimum Data to Track (Weekly)
| Ad Name | Imagery Type | Copy Angle | Impressions | Clicks | CTR | CPC | Conversions | ROAS | Status |
|---------|--------------|------------|-------------|--------|-----|-----|-------------|------|--------|
| Demo_Trial - StaticImage - ProblemSolution - v1 | Static | Problem-Agitation | 12,450 | 142 | 1.14% | $2.80 | 8 | 2.1x | Active |

### Key Metrics to Calculate
- **CTR:** Clicks / Impressions
- **CPC:** Spend / Clicks
- **Conversion Rate:** Conversions / Clicks
- **ROAS:** Revenue / Spend (if tracking revenue); or use cost-per-conversion as proxy

### Data Quality Rules
- Only include 72+ hours of data before making judgments (gives algorithm time to stabilize)
- Run ads with identical budgets ($20-50/day) to compare fairly
- Remove outlier days (platform issues, targeting problems) from averages

## Identifying Winning Patterns

### Weekly Analysis
1. **Sort by CTR** (highest to lowest)
   - What imagery types appear in top 5?
   - What copy angles dominate the top performers?

2. **Sort by CPC** (lowest to highest)
   - Lower CPC often means better creative resonance
   - Watch for high-CTR ads that haven't achieved low CPC yet (algorithm still learning)

3. **Look for Themes**
   - Color patterns: Do bright colors outperform muted tones?
   - Tone patterns: Is founder voice beating brand voice?
   - Structure patterns: Do single-idea ads beat feature-dump carousel ads?
   - Industry language: Do specific terms (e.g., "ROI" vs. "revenue") resonate?

### Monthly Deep Dive
Create a pivot table:
- **Rows:** Imagery Types
- **Columns:** Copy Angles
- **Values:** Average CTR, Average ROAS

Example output:
```
                  | Problem-Agitation | Social Proof | Story | Question
Static Image      |      0.92%        |    1.18%     | 0.81% |  1.05%
Carousel          |      1.15%        |    0.88%     | 1.22% |  1.34%
Video             |      0.75%        |    1.41%     | 1.59% |  0.92%
Document Preview  |      0.98%        |    1.12%     | 0.85% |  1.08%
```

**Interpretation:** In this example, Carousel + Question and Video + Story are the strongest combos. Brief designers to create more of these.

### Pattern Identification Template
```
WINNING PATTERNS THIS MONTH:
- Imagery: Carousel and video outperforming static by 25%+
- Copy Angle: Question hooks and narrative arcs beat direct solution pitches
- Tone: Conversational, founder-voice language (+30% CTR vs. corporate)
- Specificity: Ads with numbers/data (+40% CTR vs. vague claims)
- Proof: Customer testimonials in video driving highest ROAS (3.8x)

UNDERPERFORMERS:
- Static image + vague benefit statements (0.65% CTR)
- Carousel with 5+ cards (lower engagement, algorithm de-prioritizes)
- Formal corporate tone (-25% vs. conversational)

HYPOTHESES TO TEST NEXT MONTH:
1. Vertical video format vs. 16:9 (more native to feed)
2. Founder in frame vs. product demo (credibility test)
3. Problem statement copy opening vs. stat opening
```

## Briefing Designers Based on Performance Data

### What NOT to Do
❌ "We need better creative" (vague, not actionable)
❌ "Make it more eye-catching" (subjective, wastes designer time)
❌ "Follow this trend I saw" (trends ≠ performance data)

### What TO Do
✓ Lead with data, not opinions
✓ Be specific about what's working
✓ Give creative direction, not art direction

### Designer Brief Template

```
CREATIVE BRIEF — [Campaign Name]
Date: [DATE]
Source: [Weeks of performance data analyzed]

PERFORMANCE BASELINE:
- Carousel ads are outperforming static by 23% in CTR
- Video testimonials drive 3.8x ROAS vs. 2.1x for other formats
- Question-hook copy angles achieve 1.32% CTR vs. 0.89% for other angles

WHAT'S WORKING:
- Real customer faces (not stock photos) → +40% engagement
- Vertical format (1:1 or 9:16) → +18% CTR vs. 16:9
- Problem statement upfront → +25% click-through

WHAT TO CREATE:
Design 3 video testimonials (45 sec each) with:
- Real customer talking directly to camera
- Problem they faced (first 10 sec)
- Brief solution explanation (10 sec)
- Results/outcome (final 15 sec)
- Subtitle text overlay (for sound-off viewing)

Style guidance: Authentic, natural lighting. Avoid over-production.
Avoid: Stock footage, heavy brand overlays, corporate music

SUPPORTING ASSETS:
- 5 carousel concepts (4-card max each) showing problem → solution progression
- Follow the "Carousel + Question Hook" pattern that tested at 1.34% CTR

DEADLINE: [DATE]
```

### One-Page Debrief for Designers
Keep this posted for your design team:

```
CURRENT WINNING CREATIVE PATTERNS
Updated: [DATE]

IMAGERY:
🏆 Video testimonial (real customers)
🏆 Carousel (4 cards max, problem → solution flow)
🥈 Static image (only if strong supporting copy)
❌ Stock photos, over-designed graphics

COPY ANGLES:
🏆 Question hook ("Spending $10K+ monthly on X?")
🏆 Story arc (before → turning point → after)
🏆 Problem-solution with proof
🥈 Stat-driven opening
❌ Feature dumps, buzzwords, vague claims

TONE:
🏆 Conversational, human voice
🏆 Specific numbers/proof
🏆 Problem-focused (not solution-focused)
❌ Corporate jargon, hyperbole, "leverage" or "synergy"

```

## Creative Analysis Reporting Template

### Weekly Snapshot (for internal team)
```
CREATIVE PERFORMANCE — [Week of DATE]

🔥 TOP PERFORMER:
- [Ad Name]: 1.47% CTR, 1.2M impressions, [X] conversions
- Why it works: [Imagery type + Copy angle + Key insight]

📊 TRENDING UP:
- [Ad Name]: CTR increased from 0.92% → 1.18% (week-over-week)
- Action: Increasing budget 40%

⚠️ NEEDS REFRESH:
- [Ad Name]: CTR dropped to 0.65%, fatigue likely
- Action: Pausing and replacing with new creative test

🧪 ACTIVE TESTS:
- [Comparison]: [Ad A] (CTR: X%) vs. [Ad B] (CTR: Y%) — Winner TBD, 5 more days of data

📋 NEXT WEEK'S TESTS:
- Testing vertical video format vs. 16:9
- Testing founder voiceover vs. customer testimonial
```

### Monthly Deep Dive (for stakeholder review)
```
MONTHLY CREATIVE ANALYSIS — [Month]

OVERALL PERFORMANCE:
- Average CTR: X%
- Average ROAS: X.Xx
- Total spend: $XX,XXX
- Total conversions: XXX

CREATIVE MIX PERFORMANCE:
[Pivot table of Imagery Type × Copy Angle]

KEY FINDINGS:
1. [Finding]: [Specific data supporting it]
2. [Finding]: [Specific data supporting it]
3. [Finding]: [Specific data supporting it]

WINNING PATTERNS (brief):
- [Pattern 1]
- [Pattern 2]
- [Pattern 3]

UNDERPERFORMERS TO PAUSE:
- [Ad with reason]
- [Ad with reason]

OPTIMIZATION ROADMAP:
- Double down on: [Winning pattern + budget increase]
- Test next month: [New hypothesis based on data]
- Pause: [Underperforming ads]

DESIGN TEAM PRIORITIES:
1. Create [X] new concepts following [Winning Pattern]
2. Test [specific variable] next month
3. Avoid repeating [Underperforming pattern]
```

## How to Use This Data for Decision-Making

### If CTR is low but ROAS is good
- Don't kill the ad; the audience is smaller but more qualified
- Test expanding the audience to reach more people with the same creative

### If CTR is high but ROAS is low
- Creative is attracting the wrong people
- Refine targeting or adjust landing page messaging to better qualify leads

### If one imagery type dominates
- Don't abandon other types; test new copy angles with that imagery type
- Variety prevents ad fatigue; use winning imagery with new angles

### If one copy angle wins across all imagery types
- That messaging resonates broadly; double down on this angle
- Test variations of it (e.g., if "Question Hook" wins, test different questions)

## Tracking Cadence

- **Daily:** Monitor for algorithm issues, ad account issues
- **Weekly:** Review top/bottom performers, kill underperformers (72+ hours data)
- **Monthly:** Deep analysis, identify patterns, brief design team for next month
- **Quarterly:** Strategic review of which imagery + copy angle combos to focus on
