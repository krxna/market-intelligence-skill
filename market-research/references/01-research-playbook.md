# Reference 01: Research Playbook

This file covers how to conduct market research effectively: where to look, how to search, how to evaluate sources, and how to structure the research process from scratch. Load this file when the starting point is unclear or when doing broad market research before narrowing to a specific domain.

---

## The Research Mindset

Good market research is not Googling and summarizing. It is detective work. You are looking for what companies are not saying as much as what they are. A competitor's pricing page tells you their strategy; their job postings tell you their future strategy; their customer reviews tell you their real product-market fit; their press releases tell you their narrative.

Every data point is a clue. Your job is to assemble them into a coherent picture that someone can act on.

---

## Phase 1: Competitor Discovery

Before analyzing competitors, you need to know who they are. Use this protocol:

### Step 1: Category Definition
Define the market category first. This determines who counts as a competitor.
- **Direct competitors**: Same product, same customer, same job-to-be-done
- **Indirect competitors**: Different product, same customer, different way to do the same job
- **Potential disruptors**: Different product, potentially different customer, but threatening the category
- **Adjacent players**: Not competitors today, but could be if they expand

Ask: "What job does the customer hire this product to do?" — that defines the competitive set better than any category label.

### Step 2: Competitor Discovery Searches
Run these searches systematically:

```
[category name] software tools platforms 2024
best [category name] tools [year]
[category name] market leaders
[your product] alternative
[your product] competitor
[your product] vs
site:g2.com [category name]
site:capterra.com [category name]
site:producthunt.com [category name]
"[category name]" site:getapp.com
[category name] Gartner Magic Quadrant
[category name] Forrester Wave
```

### Step 3: Secondary Discovery
- Check G2/Capterra category pages — they list all tools in a category with user counts and ratings
- Look at who appears in the same analyst reports (Gartner, Forrester, IDC)
- Search "[your company] alternative" and read what comes up — these are your direct substitutes
- Search reviews: "switched from X to [your product]" — this reveals who you win against
- Search Reddit: "r/[industry] best tools for [job]" — unfiltered real-world comparison
- Check LinkedIn: who are your customers' shared connections who work at similar companies?
- Look at your customers' tech stack on tools like BuiltWith, G2 Stack, or Clearbit Prospector

### Step 4: Map the Competitive Landscape
After discovery, categorize players into tiers:

**Tier 1 — Direct threats** (same ICP, same use case, head-to-head competition)
**Tier 2 — Indirect threats** (adjacent use case, could replace you with a feature expansion)
**Tier 3 — Ecosystem players** (partners today, potential competitors tomorrow)
**Watch list** (well-funded startups in adjacent spaces, or large companies with stated interest in category)

---

## Search Strategy Playbook

### Power Search Queries by Intelligence Type

**Pricing intelligence:**
```
[company] pricing page
[company] plans cost per user
[company] enterprise pricing
[company] pricing 2024 reddit
"[company]" AND ("$" OR "per month" OR "per seat" OR "annual") site:reddit.com
[company] pricing increase OR price hike
```

**Feature intelligence:**
```
[company] changelog
[company] release notes
[company] "what's new"
[company] product updates 2024
[company] roadmap
[company] new feature announcement
```

**Customer sentiment:**
```
site:g2.com/reviews [company]
site:capterra.com/reviews [company]
site:trustpilot.com [company]
site:reddit.com [company] review
[company] reviews site:reddit.com
"[company]" "not worth" OR "disappointed" OR "switched" OR "cancel"
[company] pros cons
```

**Funding and growth signals:**
```
[company] funding round 2024
[company] valuation Series [A/B/C]
[company] revenue ARR growth
[company] acquisition
[company] investors
[company] IPO plans
site:crunchbase.com [company]
```

**Hiring signals (reveals future product direction):**
```
[company] jobs site:linkedin.com
[company] open roles site:greenhouse.io
[company] site:lever.co careers
[company] hiring [ML engineer / product manager / enterprise sales / security engineer]
[company] job posting [AI / machine learning / compliance / international]
```

**GTM and marketing signals:**
```
[company] case study
[company] customer story
[company] "customers include"
[company] press release 2024
[company] partnership
[company] integration announcement
[company] conference OR keynote 2024
```

**Technology and architecture signals:**
```
[company] tech stack
[company] engineering blog
[company] open source
[company] API documentation
site:builtwith.com [company]
[company] infrastructure AWS OR GCP OR Azure
```

---

## Source Evaluation Framework

Not all sources are equal. Apply this framework before citing anything.

### SIFT Method (adapted for market research)
**S — Stop**: Before trusting a piece of data, pause. What type of source is this?
**I — Investigate the source**: Who published this? What's their incentive? When?
**F — Find better coverage**: Is there a primary source behind this secondary one?
**T — Trace claims**: Where did the original data point come from?

### Source Credibility Tiers

**Tier 1 — High confidence (cite directly):**
- Official company website (pricing, feature pages)
- SEC/regulatory filings (10-K, S-1, press releases with legal accountability)
- Verified press releases from company newsrooms
- Earnings calls (when publicly traded)
- Conference presentations (recorded, attributed to named executives)

**Tier 2 — Medium confidence (cite with context):**
- Tier-1 tech press (TechCrunch, The Information, WSJ, Bloomberg, Reuters) — but note: reporters can be wrong
- Verified analyst reports (Gartner, Forrester, IDC) — note publication date, methodology limitations
- Industry associations with public research
- G2/Capterra aggregated data (review counts, average scores) — note: can be gamed

**Tier 3 — Signal value only (use for patterns, not hard facts):**
- Individual reviews on G2/Capterra/Trustpilot — note: sample bias, self-selection
- Reddit threads — authentic but anecdotal; use for theme identification, not statistics
- LinkedIn posts from employees — useful for culture and direction signals
- Twitter/X mentions — useful for sentiment patterns
- Blog posts and thought leadership — note who is writing and their incentive

**Tier 4 — Avoid or flag heavily:**
- Self-published industry reports from vendors with obvious bias
- Forecasting blog posts without visible methodology
- Wikipedia (for market intelligence — it's an encyclopedia, not a market research database)
- Press releases from PR agencies without verified facts

### Data Freshness Guidelines
| Data Type | Maximum Age Before Flagging as Stale |
|---|---|
| Pricing | 3 months |
| Feature set | 6 months |
| Funding/valuation | 12 months |
| Headcount | 12 months |
| Market size estimates | 18 months |
| Analyst reports | 24 months |
| Strategic positioning | 18 months |

Always note the date of every data point. A pricing comparison from 18 months ago is potentially misleading.

---

## Research Templates by Use Case

### Template A: "I need to understand a new market fast" (2-hour research sprint)

1. **Category definition** (15 min)
   - Define the job-to-be-done
   - Identify direct, indirect, and potential disruptors
   
2. **Top 5 players** (30 min)
   - G2/Capterra category page
   - "Best [category] tools 2024" top 3 Google results
   - Gartner/Forrester mention check

3. **Quick profile on each** (45 min — 9 min each)
   - Homepage: positioning and ICP
   - Pricing page: model and tiers
   - G2 profile: rating, review count, key themes
   - Recent news: last 6 months
   
4. **Market size sanity check** (15 min)
   - One analyst report estimate
   - One bottom-up proxy
   
5. **Output**: Quick scan brief (see `07-deliverables.md` → Market Quick Scan template)

---

### Template B: "Give me a full competitive landscape" (4-8 hour research project)

1. **Define universe** (30 min)
   - Tiers 1–3 as described above
   - Prioritize top 5 for deep analysis

2. **For each Tier 1 competitor** (60–90 min each):
   - Full pricing analysis (see `02-competitive-intel.md`)
   - Feature matrix (see `02-competitive-intel.md`)
   - Hiring signals (see `02-competitive-intel.md`)
   - Customer sentiment mining (see `04-customer-intelligence.md`)
   - Funding/growth signals

3. **Market analysis** (60 min)
   - TAM/SAM/SOM (see `03-market-analysis.md`)
   - Key trends and growth drivers
   
4. **Strategic frameworks** (60 min)
   - SWOT for your product
   - Positioning map vs. top 3 competitors
   
5. **Output**: Full competitive landscape report (see `07-deliverables.md`)

---

### Template C: "What should we know about one specific competitor?" (1-2 hours)

1. Product intelligence (30 min): features, UX positioning, tech stack
2. Commercial intelligence (20 min): pricing, ICP, GTM motion
3. Growth signals (20 min): headcount, funding, hiring, news
4. Customer intelligence (20 min): reviews, sentiment, common pain points
5. Strategic assessment (10 min): moat, weaknesses, likely next moves

**Output**: Competitor Deep Dive (see `07-deliverables.md`)

---

## Handling Data Gaps

Every research project will have gaps. Handle them professionally:

**When pricing is hidden:**
- Check G2 reviews — users often mention what they pay
- Search "[company] pricing reddit" — users discuss costs openly
- Check job postings for "competitive salary" that mentions customer tiers (e.g., "enterprise accounts >$100K ACV")
- Use the pricing of the next-closest competitor as a reference point
- Note: "Pricing is not public; estimates based on user-reported data from G2 (n=X reviews)"

**When market size data is unavailable:**
- Build bottom-up: number of buyers × average contract value × estimated penetration
- Use adjacent market data: if selling to SMBs in HR software, use "HR software market" data and apply a segment multiplier
- Use proxy metrics: number of LinkedIn job postings for a job title as a proxy for market demand

**When feature information is unclear:**
- Spin up a free trial or request a demo — this is legitimate product research
- Look at their documentation (often publicly accessible)
- Read their technical blog posts for capability signals
- Look at integration partner descriptions — "X supports Y and Z features" often appears in partner documentation

**When a source is paywalled:**
- Note it: "[Data from Gartner MQ 2024 — paywalled; summary based on public excerpt]"
- Search for the PR version: companies often publish highlights from analyst reports they feature in
- Check if the report summary is available on analyst blogs or conference slides

---

## Research Anti-Patterns to Avoid

**Recency bias**: The most recent data is not always the most important. A 3-year trend tells you more than a 3-week news cycle.

**Press release credulity**: Companies craft press releases to tell the best possible story. Triangulate every press claim against customer reviews and third-party reporting.

**Confirmation bias**: If you're trying to prove your product is better, you will find evidence that confirms it. Explicitly look for evidence against your thesis — "where is our competitor actually stronger?"

**Feature fixation**: The best product doesn't always win. Distribution, pricing model, network effects, and brand often matter more than features.

**Market size inflation**: Analyst market size numbers are often top-down estimates from addressable spend, not from realistic market capture. Always build a bottom-up sanity check.

**Single-source dependency**: If your entire pricing analysis rests on one screenshot from a vendor comparison site, it's fragile. Cross-reference.

**Confusing noise for signal**: One bad review on G2 is noise. 50 reviews all mentioning the same issue is a signal. Weight patterns, not individual data points.
