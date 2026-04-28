# Reference 03: Market Analysis

This file covers how to size markets, identify trends, analyze regulatory environments, understand geographic dynamics, and assess M&A landscapes. Load this file for any request involving market opportunity, industry analysis, or strategic landscape.

---

## Module 1: Market Sizing — TAM / SAM / SOM

Market sizing is not about finding the "right" analyst number. It's about building a defensible estimate that explains the market opportunity clearly. Use two methods and triangulate.

### The Three Lenses

**TAM — Total Addressable Market**
The total revenue opportunity if you captured 100% of your target market. This is a theoretical ceiling, not a target. It sets context for the size of the prize.

**SAM — Serviceable Addressable Market**
The portion of TAM you can realistically reach with your current product and go-to-market. Constrained by: geography, language, ICP fit, product maturity, channel reach.

**SOM — Serviceable Obtainable Market**
The portion of SAM you can realistically win in the near term (3–5 years). Constrained by: competition, sales capacity, brand awareness, funding.

### Method 1: Top-Down Sizing

Start with the total market (from analyst reports) and work down by applying filters.

```
Total [industry] software market: $X billion (source: Gartner 2024)
× Relevant segment (e.g., SMB): 35% → $X × 0.35 = TAM
× Geographic focus (e.g., English-speaking markets): 60% → SAM
× Your realistic capture rate (year 3): 3–5% → SOM
```

**Where to find top-down data:**
- Search: "[category] market size 2024 site:gartner.com OR site:forrester.com OR site:idc.com"
- Search: "[category] market size billion forecast"
- Grand View Research, MarketsandMarkets, Mordor Intelligence (free summaries available)
- Note: Analyst TAM numbers are almost always optimistic. Apply a 30–50% haircut for internal planning.

### Method 2: Bottom-Up Sizing

Build from first principles. This is more credible for investors and boards.

```
Number of potential buyers × average deal value × buying frequency = TAM

Example (project management software for construction):
- US general contractors: ~700,000 firms
- % that could use project management software: ~30% = 210,000 firms
- Average seat count: 5 seats
- Target price: $50/seat/month × 12 = $600/seat/year
- TAM = 210,000 × 5 × $600 = $630M US TAM
```

**Data sources for bottom-up:**
- US Census Bureau (census.gov) — business counts by NAICS code
- BLS Occupational Employment Statistics — workforce size by role
- LinkedIn Sales Navigator — company count by industry, size, geography
- Bureau of Labor Statistics — industry statistics
- Trade association reports — often have member counts

### Method 3: Value-Based Sizing (Proxy Method)

Use a related metric to infer market size when direct data is unavailable.

```
Number of practitioners × average tool spend per practitioner
OR
Number of companies × average software budget for this function
OR
Revenue of top 3 players ÷ their estimated market share
```

**Example:**
```
If Salesforce has ~$26B revenue at ~35% market share of CRM → CRM market ≈ $74B
```

### TAM/SAM/SOM Output Format

Present market sizing with both methods and a reconciliation:

```
Market Sizing: [Category] — As of [Month Year]

TAM (Total Addressable Market)
Top-down estimate: $X billion (source: [analyst], [year])
Bottom-up estimate: $Y billion (methodology: [describe])
Reconciled estimate: $Z billion

SAM (Serviceable Addressable Market)
Constraints applied: [geography, ICP segment, current product maturity]
SAM estimate: $W billion ([X]% of TAM)

SOM (Serviceable Obtainable Market)
Timeframe: [3/5 years]
Assumptions: [market share rate, team capacity, funding]
SOM estimate: $V million ([Y]% of SAM)

Key assumptions and risks:
- [Assumption 1 and what breaks if wrong]
- [Assumption 2 and sensitivity]
```

---

## Module 2: Market Growth Analysis

### Growth Rate Assessment

**Finding CAGR (Compound Annual Growth Rate):**
- Look for multi-year analyst projections: "market expected to grow from $X to $Y by [year]"
- Calculate: CAGR = (End Value / Start Value)^(1/years) - 1
- Compare to adjacent market CAGRs for context

**Growth driver analysis — identify the underlying forces:**

| Driver Type | Examples | How to Assess |
|---|---|---|
| Macro tailwinds | Remote work, AI adoption, regulatory change | Industry trend reports, news analysis |
| Technological enablers | Cloud availability, API proliferation, mobile | Tech adoption rate data |
| Demographic shifts | Millennial buyers now in leadership | Generational workforce data |
| Regulatory catalysts | GDPR → data privacy tools; SOX → compliance software | Regulatory tracking |
| Economic conditions | Budget tightening → efficiency tools; growth → investment tools | Macro economic indicators |
| Competitive dynamics | Market leader complacency → challenger window | Competitive landscape analysis |

**Market lifecycle positioning:**
```
[Innovator stage] → [Early adopter stage] → [Early majority] → [Late majority] → [Laggard stage]
```

Identify where your market is in the technology adoption lifecycle. This determines:
- How much of the sales cycle is about education vs. evaluation
- Whether reference customers exist to point to
- How quickly you need to move before the window closes
- Pricing expectations (innovators pay premium; late majority expects commodity pricing)

### Trend Identification

**Primary trend sources:**
- Google Trends: Track search volume for category terms over 5 years
- LinkedIn's "Jobs on the Rise" annual report: shows which roles are growing (reveals category growth)
- VC investment patterns: If 50 startups raised Series A in your space in the last 2 years, the market is hot
- Conference growth: Is the primary industry conference getting bigger or smaller each year?
- Job posting volume: search "[category] job" on LinkedIn and track volume as a market demand proxy

**Separating signal from hype:**
- Is growth driven by real customer budgets or VC-funded pilots?
- Are there examples of customers who tried and abandoned this category?
- What's the NPS of companies in this category? (Low NPS = market is immature or disappointing)
- What's the churn rate in this category? (High churn = PMF hasn't been achieved broadly)

---

## Module 3: Regulatory Landscape Analysis

Regulation is both a threat and a moat. Understanding the regulatory environment reveals risks for your product and opportunities to build compliance as a differentiator.

### Key Regulatory Frameworks by Domain

**Data privacy:**
- GDPR (EU) — applies to any company handling EU citizen data
- CCPA/CPRA (California) — applies to companies with California customers
- PIPEDA (Canada), LGPD (Brazil), PDPA (Thailand), PDPB (India — proposed)
- UK GDPR — post-Brexit variant
- Industry-specific: HIPAA (healthcare), FERPA (education), GLBA (financial)

**Financial services:**
- SOX — public company financial controls
- PCI-DSS — payment card data
- AML/KYC — anti-money laundering; know your customer
- MiFID II (EU) — financial instruments data
- Open Banking regulations (PSD2 in EU, CDR in Australia)

**Healthcare:**
- HIPAA (US) — health information privacy
- FDA regulations — medical devices, SaMD (software as medical device)
- 21 CFR Part 11 — electronic records in pharmaceutical
- MDR (EU) — medical device regulation

**AI-specific (emerging):**
- EU AI Act — high-risk AI system requirements
- US Executive Order on AI — federal agency requirements
- FTC guidance on AI — deceptive practices, bias
- Sector-specific AI guidance (FDA, financial regulators)

### Regulatory Intelligence Protocol

1. **Identify applicable regulations** for the target market and geography
2. **Assess compliance burden**: What does compliance cost the customer? (High cost = pain point, opportunity)
3. **Assess competitive advantage**: Can compliance be a differentiator? (Yes for enterprise sales)
4. **Track regulatory changes**: New regulations create new markets (GDPR created a consent management industry)
5. **Assess regulatory risk**: Could new regulation harm the business model? (e.g., privacy regulations limiting ad targeting)

**Search queries for regulatory intelligence:**
```
[category] regulatory requirements 2024
[country/region] [category] compliance requirements
[regulation name] impact [category] software
[regulation name] compliance tools
```

---

## Module 4: Geographic Market Analysis

Different markets have different dynamics: varying price sensitivity, competitive landscapes, regulatory requirements, and growth rates.

### Geographic Market Prioritization Framework

Assess each potential market across these dimensions:

| Dimension | Questions to Answer |
|---|---|
| Market size | How large is the addressable market in this geography? |
| Growth rate | Is this market growing faster or slower than your home market? |
| Competition | Are there strong local competitors? Are global players already dominant? |
| Regulatory complexity | What compliance requirements apply? (GDPR, local data residency, etc.) |
| Language requirements | Does the product need localization? What's the translation cost? |
| Price sensitivity | What's the expected price vs. home market? (EMEA/APAC often 20-40% lower) |
| Support complexity | What timezone coverage is needed? Local language support? |
| Partnership opportunity | Are there strong local partners / distribution channels? |
| Political/economic risk | Currency risk, political stability, sanctions exposure |

### Geographic Expansion Signal Detection

Watch for these signals that a competitor is expanding into a new geography:
- New job postings for "Country Manager — [Country]" or "Sales Director — [Region]"
- New language versions of their website
- Regional pricing listed on pricing page (EUR, GBP, AUD pricing)
- Press releases announcing [City/Country] expansion
- Local events presence (sponsoring regional conferences)
- Regional data center announcements (needed for data residency compliance)
- Local acquisition or partnership announcement

---

## Module 5: M&A Landscape Analysis

M&A in a category reveals strategic intent, consolidation trends, and potential risks for you (being acquired or facing a newly powerful competitor).

### Reading M&A Patterns

**Consolidation signals** — when large players acquire smaller ones:
- Category is maturing and large players need to buy growth
- Venture returns are declining; acquihires happen
- Platform plays: large horizontal platform (Salesforce, Microsoft, Adobe) buying vertical specialists
- Private equity rollups: PE firms aggregating market share in fragmented categories

**What acquisitions reveal about the acquirer's strategy:**
- Acquiring a competitor → market share consolidation
- Acquiring a technology → capability gap (they couldn't build it fast enough)
- Acquiring a customer base → distribution advantage
- Acquihire (technology kept, product shut down) → engineering talent acquisition

**M&A search queries:**
```
[company] acquisition 2024
[category] acquired 2024
[company] acquires [competitor]
[category] merger 2024
[large platform] acquires [category] startup
```

### Acquisition Risk Assessment

**Could you be acquired?**
Factors that make a company an acquisition target:
- Strategic technology that a larger player lacks
- A customer base that provides access to a new segment
- A geographic beachhead in a market the acquirer wants to enter
- Revenue that provides near-term ROI for an acquirer

**Could a key competitor be acquired?**
If a top competitor gets acquired by a platform player (Microsoft, Salesforce, Google), the competitive landscape changes dramatically. Their distribution, sales resources, and bundling capability increase significantly overnight.

**Who are the likely acquirers in your space?**
Identify companies that have:
- A strategic need for your category's capabilities
- History of acquisitions in adjacent spaces
- Capital to acquire (large cash balance or active M&A track record)

---

## Module 6: Patent & IP Landscape

IP is a moat. Understanding the patent landscape reveals:
- What competitors are protecting
- Where there are barriers to building certain features
- Whether a competitor could sue you for patent infringement
- What defensive patents you might need

### IP Intelligence Sources

- **Google Patents** (patents.google.com) — free search of patent databases
- **US Patent and Trademark Office** (patents.uspto.gov) — US patents
- **Espacenet** (worldwide.espacenet.com) — global patent search (EPO)
- **Patent Buddy** — patent analytics (some free features)

### IP Search Strategies

```
[company name] patent
assignee:[company name] site:patents.google.com
[technology description] patent 2023 OR 2024
[company name] trademark
```

### What to Look For

1. **Core technology patents**: Does the competitor have fundamental patents in your category?
2. **Feature patents**: Are specific features (UI interactions, algorithms) patented?
3. **Recent filings**: New patent activity signals product innovation direction
4. **Patent portfolio size**: Large portfolio = potential litigation risk; small portfolio = openness

**Practical note**: Most software patents are difficult to enforce in practice, but large companies use them as leverage. If you're building in a space with heavy patent activity, flag this for legal review.
