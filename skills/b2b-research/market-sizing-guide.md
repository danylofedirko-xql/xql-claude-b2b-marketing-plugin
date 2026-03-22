# Market Sizing Guide for B2B Tech (TAM/SAM/SOM)

Use this guide to estimate the total and addressable market opportunity for your B2B tech company.

---

## Core Definitions

### TAM (Total Addressable Market)
**The total revenue opportunity if your product could capture 100% of the market.**

- Broadest scope
- Includes all potential customers globally
- Often sourced from analyst reports or industry data
- Usually presented as annual spending in a category

**Example TAM**:
- Global B2B software development market: $200B+ annually
- All companies globally that hire software developers or agencies

### SAM (Serviceable Addressable Market)
**The portion of TAM you can realistically reach given your business model, geography, and target segment.**

- Narrower than TAM
- Accounts for geographic limitations (e.g., US-only sales team)
- Accounts for vertical focus (e.g., only SaaS companies, not all software dev)
- Accounts for company size filter (e.g., only 20-500 person companies)

**Example SAM**:
- Software development agencies in North America with 20-500 employees: $25B+ annually
- Accessible with direct sales team + content marketing

### SOM (Serviceable Obtainable Market)
**The portion of SAM you can realistically capture in 3-5 years given your resources, competition, and execution.**

- Most conservative estimate
- Based on realistic market share goals
- Accounts for competition and churn
- Should be challenging but achievable

**Example SOM**:
- Your company captures 2% of serviceable addressable market in 5 years: $500M ARR potential

---

## Market Sizing Method 1: Top-Down (Industry Reports)

### Step 1: Find Analyst Reports

**Key Sources**:
- **Gartner**: Magic Quadrant reports, Market Guides, Industry research
- **Forrester**: Wave reports, market forecasts, analyst reports
- **IDC**: Market size and forecast reports
- **McKinsey**: Industry research and trend reports
- **CB Insights**: Startup and market trend analysis
- **LinkedIn**: LinkedIn research reports on specific industries
- **Government/Industry Associations**: Industry-specific data

**Search approach**:
1. Search: "[Your market category] market size [year]"
2. Look for reports with: "Global [Category] Market" or "[Category] Market Forecast"
3. Check publication date (data should be within 1-2 years)

### Step 2: Extract Key Numbers

From analyst reports, extract:
- **Total market size** (e.g., "$45B in 2024")
- **Growth rate** (e.g., "18% CAGR through 2030")
- **Market segmentation** (e.g., "45% cloud, 35% on-premise, 20% hybrid")
- **Geographic breakdown** (e.g., "40% North America, 35% Europe, 25% APAC")
- **Vertical segmentation** (e.g., "30% financial services, 25% healthcare, 20% tech")

### Step 3: Define Your SAM

Start with TAM and apply filters:

**Formula**:
```
SAM = TAM × [% of favorable geography] × [% of favorable vertical] × [% of favorable size]
```

**Example**:
```
TAM: Global B2B software development market = $200B
Apply filters:
  - Geography: North America = 40% of market
  - Vertical: Tech/SaaS companies only = 60% of market
  - Company size: 20-500 employees = 50% of suitable companies

SAM = $200B × 0.40 × 0.60 × 0.50 = $24B
```

### Step 4: Calculate SOM

Estimate realistic market capture in 3-5 years:

**Formula**:
```
SOM = SAM × [Target market share in 5 years]
```

**Market share benchmarks**:
- Category leader (post-10 years): 5-15% market share
- Strong player: 1-5% market share
- Emerging player: 0.1-1% market share
- Early-stage startup: 0.01-0.1% market share

**Example**:
```
SAM: $24B
Target market share in 5 years: 1.5% (ambitious but realistic for growth-stage company)
SOM = $24B × 0.015 = $360M potential ARR
```

---

## Market Sizing Method 2: Bottom-Up (Customer Counting)

### Step 1: Identify Total Addressable Customers

Count how many potential customers exist in your TAM.

**Data sources**:
- **LinkedIn Company search**: Filter by company size, industry, location
- **ZoomInfo / Apollo / Hunter**: Company databases
- **Government databases**: Business registrations, chambers of commerce
- **Industry associations**: Member lists
- **Pitchbook / Crunchbase**: Startup and company databases

**Example**:
- Search: B2B SaaS companies in North America with 20-500 employees
- LinkedIn result: ~12,000 companies match criteria
- This is your potential customer count (TAM customer universe)

### Step 2: Calculate TAM Revenue

Estimate average customer value × number of customers:

**Formula**:
```
TAM = [Average annual customer spending in this category] × [Number of customers]
```

**Example**:
```
Average annual spend for software dev services: $50,000 (blended estimate)
Number of potential customers: 12,000
TAM = $50,000 × 12,000 = $600M
```

### Step 3: Apply SAM Filters

**Filters reduce the addressable customer count**:
- Exclude early-stage startups (< $2M revenue) = removes 30% of companies
- Exclude non-tech verticals = removes 40% of companies
- Exclude companies outside North America = removes 60% of companies
- Exclude very small (<10 person) and very large (>1000 person) = removes 25%

**Example calculation**:
```
Starting customers: 12,000
After filtering: 12,000 × 0.70 × 0.60 × 0.40 × 0.75 = 1,512 serviceable customers

Average spend (for this filtered segment): $75,000
SAM = $75,000 × 1,512 = $113.4M
```

### Step 4: Estimate SOM

SOM is based on realistic capture:

**Formula**:
```
SOM = [SAM] × [Realistic market share %] × [Customer lifetime value multiple]
```

**Example**:
```
SAM: $113.4M
Realistic market share in Year 5: 2%
SOM (Year 5 revenue): $113.4M × 0.02 = $2.3M ARR
```

---

## Market Sizing Method 3: Comparable Company Analysis

### Step 1: Identify Comparable Companies

Find companies in similar markets or serving similar customers:
- Direct competitors
- Adjacent market players
- Previous generations of companies (older competitors)

**For each company, research**:
- Estimated revenue or ARR (if public, use SEC filings; if private, use investor documents, press releases, research)
- Customer count
- Market share percentage
- Time to reach $10M ARR or $100M ARR

### Step 2: Extract Market Insights

From comparables, answer:
- "How big was the market when [Competitor] was growing fastest?"
- "What market share did [Competitor] capture?"
- "How long did it take [Competitor] to reach $10M ARR?"

**Example**:
```
Competitor A (founded 2015):
  - Reached $10M ARR in Year 5
  - Currently (Year 9): $180M ARR
  - Market share estimated: 3-5%
  - Implies SAM was ~$3-4B when they were at $10M
  - Implies SAM is ~$5-6B now
```

### Step 3: Cross-Validate TAM/SAM

**Use comparables to validate your top-down estimates**:
- If comparable companies have grown to $X revenue, your SAM is at least $X ÷ [their market share]
- If multiple comparables exist in the market, you can estimate market growth from their combined growth

**Example**:
```
3 comparable companies in market:
  - Company A: $200M ARR (estimated 4% share) → SAM ~$5B
  - Company B: $150M ARR (estimated 3% share) → SAM ~$5B
  - Company C: $80M ARR (estimated 1.5% share) → SAM ~$5.3B

Consensus: SAM is approximately $5-5.3B
```

### Step 4: Estimate SOM from Comparables

**Growth trajectory analogy**:
```
Comparable achieved 2% market share in 5 years.
If we achieve 1% market share in 5 years (more conservative), and SAM is $5B:
SOM = $5B × 0.01 = $50M ARR in Year 5
```

---

## Market Sizing Method 4: Survey-Based (Primary Research)

### Step 1: Design Brief Survey

Ask your target market directly:
1. "Are you currently spending on [solution category]?" (Yes / No)
2. If yes: "How much annually?" (Open text or range)
3. "Do you plan to increase, decrease, or maintain spending?" (Trend signal)

### Step 2: Survey Sample Size

For reasonable confidence:
- Target 30-50 responses minimum (small sample)
- 100+ responses for stronger signal
- Stratified by company size, vertical for richer data

### Step 3: Calculate Market Size from Survey

**Formula**:
```
Market Size = [Percentage spending on category] × [Average annual spend] × [Total customer universe]
```

**Example**:
```
Survey of 50 mid-market SaaS companies:
  - 72% currently spend on development services
  - Average annual spend (among those spending): $65,000
  - Total universe of target companies: 2,000

Market Size = 0.72 × $65,000 × 2,000 = $93.6M (SAM estimate)
```

### Step 4: Determine Growth Rate

**From survey, also ask**:
- "Will you increase or decrease spending next year?"
- "By how much?" (10%, 25%, 50%+?)

**Use responses to estimate growth**:
- 60% plan to increase spending by avg 20% = 12% market growth signal
- 20% plan to maintain = neutral
- 20% plan to decrease = slight contraction headwind

---

## Build Your Market Sizing Model

### Create a Spreadsheet Model

**Columns to include**:
1. **TAM Calculation**: Industry total × filters = TAM
2. **SAM Calculation**: TAM × geographic filter × vertical filter × company size filter = SAM
3. **SOM Calculation**: SAM × realistic market share = SOM
4. **Validation**: Cross-check with bottom-up, comparable companies
5. **Sensitivity Analysis**: What if market grows 2x faster? What if we capture half the share?

### Sensitivity Analysis Example

| Scenario | SAM | Market Share (Year 5) | SOM |
|----------|-----|----------------------|-----|
| **Base Case** | $50B | 0.5% | $250M |
| **Market Grows 2x** | $100B | 0.5% | $500M |
| **We're more successful** | $50B | 1.0% | $500M |
| **Conservative case** | $30B | 0.3% | $90M |
| **Aggressive case** | $80B | 1.5% | $1.2B |

---

## Market Sizing by Company Type

### Series A / Early-Stage Companies

**Typical SOM calculation**:
```
TAM: $50-100B (get from analyst report)
SAM: $5-20B (apply reasonable geographic and vertical filters)
SOM: $50-500M (target 0.1-1% market share in Year 5)
```

**Investor validation**: "Can you realistically reach $50-100M ARR and build a $1-5B company?"

### Series B / Growth-Stage Companies

**SOM focus shifts**:
```
TAM: Validated from analyst reports
SAM: Narrowing focus (doubling down on vertical or geography)
SOM: $200M-2B+ (target 1-5% market share, faster growth)
```

**Investor validation**: "Clear path to $100M+ ARR? What's your competitive advantage in this market?"

### Series C+ / Mature Growth Companies

**SOM is driving strategy**:
```
TAM: Fully understood
SAM: Expanding (new verticals, geographies)
SOM: $2B+ (target 5-15% market share, or expand SAM into new markets)
```

**Strategy**: Defend core SAM, expand into adjacent SAMs (new verticals, new geographies).

---

## Market Sizing Document Template

### MARKET OPPORTUNITY ANALYSIS

**Date**: [Date]
**Product/Service**: [Name]
**Target Customer**: [ICP description]

---

### 1. TOTAL ADDRESSABLE MARKET (TAM)

**Definition**: Global [category] market

**Calculation**:
```
Source: [Analyst report: e.g., Gartner Market Guide 2024]
Market size (2024): $[X]B
Growth rate: [X]% CAGR
TAM (2029 projection): $[X]B
```

**Data sources and confidence**:
- [Source 1]: $X market size, published [date]
- [Source 2]: $X market size, published [date]
- Consensus range: $[X]B - $[X]B

---

### 2. SERVICEABLE ADDRESSABLE MARKET (SAM)

**Definition**: [Market] segment we can reach with our go-to-market

**Calculation**:
```
TAM: $[X]B
Geographic filter (North America): 40% = $[X]B
Vertical filter (SaaS/DevTools): 60% = $[X]B
Company size filter (20-500 employees): 50% = $[X]B

SAM = $[X]B
```

**Customer universe**:
- Total addressable companies: ~[X],000
- After filters: ~[X],000 companies
- Average revenue per customer: $[X]K
- Validates SAM calculation: [X]K × [X] companies = $[X]B

---

### 3. SERVICEABLE OBTAINABLE MARKET (SOM)

**Definition**: Realistic market capture in 5 years

**Calculation**:
```
SAM: $[X]B
Target market share (Year 5): [X]%
SOM = $[X]B × [X]% = $[X]M potential ARR
```

**Justification**:
- Comparable [Company A] achieved [X]% share in [timeframe]
- [Company B] has [X]% share after [X] years
- Market share [X]% is [conservative/realistic/aggressive] given [competitive landscape]

---

### 4. VALIDATION & CROSS-CHECKS

**Top-down validation**:
- Analyst reports: Consensus ~$[X]B TAM
- Industry research: Confirms [X]% growth rate

**Bottom-up validation**:
- [X],000 companies in addressable universe
- Average spend: $[X]K annually
- Total: $[X]B SAM ✓ (aligns with top-down)

**Comparable company validation**:
- [Company A]: $[X]M revenue = [X]% market share (implies $[X]B market)
- [Company B]: $[X]M revenue = [X]% market share (implies $[X]B market)
- Consensus: SAM is $[X]B ✓

---

### 5. GROWTH & TRENDS

**Market growth rate**: [X]% CAGR
- Driven by: [Key driver 1], [Key driver 2], [Key driver 3]
- Risk factors: [Risk 1], [Risk 2]

**Market evolution**:
- [Trend 1]: How it impacts market size/composition
- [Trend 2]: How it impacts market size/composition

---

### 6. COMPETITIVE LANDSCAPE & SHARE ASSUMPTIONS

**Market concentration**:
- Leader: [Company], ~[X]% share
- Second: [Company], ~[X]% share
- Remaining: [X]% distributed among [X]+ companies

**Our positioning**:
- Differentiation: [Key difference vs. competitors]
- Target segment: [Specific ICP within SAM]
- Realistic share capture**: [X]% of SAM by Year 5 = $[X]M

---

### 7. FINANCIAL IMPLICATIONS

| Year | Target ARR | % of SOM | Customers | Avg Customer Value |
|------|-----------|---------|-----------|-------------------|
| Y1 | $[X]M | [X]% | [X] | $[X]K |
| Y2 | $[X]M | [X]% | [X] | $[X]K |
| Y3 | $[X]M | [X]% | [X] | $[X]K |
| Y4 | $[X]M | [X]% | [X] | $[X]K |
| Y5 | $[X]M | [X]% | [X] | $[X]K |

---

### 8. SENSITIVITY ANALYSIS

| Scenario | SAM | Market Share | SOM |
|----------|-----|--------------|-----|
| Base case | $[X]B | [X]% | $[X]M |
| Market grows 2x | $[X]B | [X]% | $[X]M |
| Market shrinks 50% | $[X]B | [X]% | $[X]M |
| We gain 2x share | $[X]B | [X]% | $[X]M |

---

### 9. CONCLUSION

- **TAM**: $[X]B (global [category] market)
- **SAM**: $[X]B (reachable via our go-to-market)
- **SOM**: $[X]M ARR (realistic 5-year goal)
- **Opportunity assessment**: [Market is large enough / too small / just right for [strategy]]
- **Next steps**: [Validation needed / Customer research required / Ready to execute]

