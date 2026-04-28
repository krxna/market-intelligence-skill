# Reference 02: Competitive Intelligence

This file covers deep competitive analysis: product intelligence, pricing models, hiring signals, funding signals, GTM analysis, ecosystem mapping, win/loss frameworks, and battlecard creation. Load this file for any task involving head-to-head competitor analysis.

---

## Module 1: Product Intelligence

### Feature Matrix Methodology

A feature matrix is only as useful as the criteria you choose. Bad feature matrices list every possible feature and check boxes. Good feature matrices focus on features that matter to the customer's buying decision.

**Step 1: Identify the decision criteria**
Ask: "What are the top 5–8 features a buyer evaluates when choosing between these products?" These come from:
- Customer reviews mentioning what they evaluated ("we chose X because of Y")
- Sales call notes if available
- Category review sites — G2 and Capterra show "top features compared" in their comparison views
- Reddit and community discussions: "switching from X to Y" threads reveal decision factors

**Step 2: Build the matrix**
For each feature, score against a standard. Never use a simple ✓/✗ — use a granular scale:
- ✅ = Native, fully supported, production-grade
- ⚡ = Partial / limited / in beta
- 🔌 = Via third-party integration only
- 🗺️ = On roadmap (public claim)
- ❌ = Not available

**Step 3: Weight the criteria**
Not all features are equal. After building the matrix, weight each criterion by buyer priority:
- Must-have (0 = disqualifier): If missing, buyer won't consider the product
- Nice-to-have: Influences decision but doesn't disqualify
- Differentiator: Provides meaningful advantage when present
- Table stakes: Industry baseline; absence is notable, presence is not

**Example Feature Matrix Format:**
```
| Feature | Your Product | Competitor A | Competitor B | Competitor C |
|---|---|---|---|---|
| Single sign-on (must-have) | ✅ | ✅ | ⚡ | ❌ |
| API access (differentiator) | ✅ | 🔌 | ✅ | 🗺️ |
| Mobile app (nice-to-have) | ⚡ | ✅ | ✅ | ✅ |
| Custom reporting (nice-to-have) | ✅ | ✅ | ❌ | ⚡ |
| Enterprise SSO/SAML (must-have for enterprise) | ✅ | ✅ | ❌ | ❌ |
```

### Technology Stack Analysis

Understanding what a competitor is built on reveals constraints, capabilities, and likely roadmap direction.

**Where to find this:**
- BuiltWith (builtwith.com) — frontend stack, CDN, analytics tools
- Wappalyzer — browser extension that detects tech stack
- Their job postings — always list specific technologies they use
- Engineering blog — companies love talking about their tech stack
- GitHub profile — many companies have public repositories revealing their approach
- API documentation — reveals backend language and architecture choices
- Status pages (status.io, Statuspage) — sometimes reveal infrastructure providers (AWS, GCP, Azure)

**What to look for and what it means:**
| Signal | Implication |
|---|---|
| Legacy framework (Ruby on Rails, Django, PHP) with old architecture | Technical debt; slow to add features; migration risk |
| Modern stack (Next.js, Go, Kubernetes) | Fast iteration; likely strong engineering team |
| All-in on AWS/Azure/GCP | Vendor dependency; possible partnership signal |
| Own infrastructure / on-prem options | Serving security-conscious enterprise; higher operational cost |
| React Native / Flutter mobile | Mobile-first or mobile-parity strategy |
| Snowflake / dbt / BigQuery stack | Data product; analytics as a core capability |
| GraphQL API | Developer-focused; modern integration architecture |
| Heavy Segment / MixPanel / Amplitude usage | Data-driven product team; high analytics maturity |

---

## Module 2: Pricing Intelligence

Pricing is the most direct window into a competitor's strategy. How they price reveals who they're selling to, how they think about value, and what they're optimizing for.

### Pricing Model Classification

| Model | Description | Signal |
|---|---|---|
| Per-seat / per-user | Charge per named user | Sales-led; grows with customer headcount |
| Per-active-user | Charge only for users who logged in | PLG-friendly; lower friction for adoption |
| Usage-based | Charge per API call, GB, message, event | Engineering buyer; scales with value delivered |
| Flat-rate tiers | Good / Better / Best packages | Simplicity-first; SMB to mid-market |
| Consumption + platform | Base fee + usage | Hybrid; predictable floor + usage upside |
| Outcome-based | Charge % of value created | High confidence in ROI; enterprise-only |
| Open core / freemium | Free core + paid enterprise features | PLG + top-down enterprise sales combination |

### Pricing Analysis Protocol

1. **Document the public pricing page**: Screenshot every tier. Note: seats/users, features per tier, billing cadence (monthly vs. annual discount), add-ons, overage model.

2. **Infer the enterprise price**: Public pricing usually tops out at mid-market. Enterprise prices are typically 3–10× the highest public tier. Signals:
   - "Contact sales for enterprise" — they're separating enterprise from self-serve
   - G2 reviews mentioning specific price ranges: filter by "enterprise" reviews
   - LinkedIn posts from their AEs mentioning deal sizes (ACV benchmarks)
   - Job postings for enterprise AEs mentioning "quota of $X" which implies deal size

3. **Identify pricing psychology**:
   - **Anchoring**: The most expensive tier exists to make the middle one look reasonable
   - **Decoy pricing**: Three tiers where the middle is the obvious "right" choice
   - **Freemium conversion**: What features are gated in the free tier? (Reveals upgrade triggers)
   - **Annual lock-in**: What's the discount for annual? (High discount = high churn risk they're hedging)

4. **Track pricing changes**: Changes in pricing are major strategic signals.
   - Price increase: Confidence in retention and pricing power, OR cash pressure
   - Freemium expansion: Investing in PLG / developer acquisition
   - Feature downgrades from free to paid: Monetization pressure; potential churn risk
   - New enterprise tier: Moving upmarket
   - Removing annual lock-in discount: Better product confidence, OR growth slowdown

### Pricing Comparison Table Format

```
| | [Your Product] | [Competitor A] | [Competitor B] | [Competitor C] |
|---|---|---|---|---|
| Entry tier | $X/mo | $Y/mo | $Z/mo | $W/mo |
| Mid tier | $X/mo | $Y/mo | $Z/mo | $W/mo |
| Enterprise | Custom | Custom | $Z/mo | Custom |
| Pricing model | Per seat | Usage-based | Per seat | Flat rate |
| Free tier | ✅ (X users) | ❌ | ✅ (limited) | ❌ |
| Annual discount | 20% | 17% | 25% | None |
| Min commitment | Monthly | Annual only | Monthly | Annual only |
| Positioning | Mid-market | SMB/startup | Enterprise-first | SMB |
```

---

## Module 3: Hiring Signal Analysis

Job postings are a competitor's unintentional roadmap. They hire for what they're building next, usually 6–18 months before it ships. This is one of the most underused intelligence sources.

### How to Mine Job Postings

**Search strategies:**
```
site:linkedin.com/jobs [company name]
site:greenhouse.io [company name]
site:lever.co [company name]
site:jobs.ashbyhq.com [company name]
[company name] careers jobs 2024
```

Or go directly to their careers page (usually at [company].com/careers or jobs.[company].com).

### What Hiring Tells You

**Product direction signals:**
| Hiring For | Implies |
|---|---|
| ML / AI engineers (large volume) | Building AI-native features or AI-powered product |
| Security engineers / compliance roles | Pursuing enterprise customers; SOC2 / HIPAA / GDPR compliance |
| Data engineers / analytics | Building internal data infrastructure or data product features |
| Mobile engineers (iOS/Android) | Mobile product investment or parity |
| Internationalization engineers | Geographic expansion |
| Developer relations / DevRel | Building developer ecosystem / API strategy |
| Solution architects / technical AEs | Moving upmarket to enterprise (complex implementations) |
| Growth PMs / growth engineers | Transitioning to PLG; investing in self-serve |
| Customer success managers (large volume) | High churn challenge OR enterprise expansion motion |
| Revenue operations | Scaling commercial sophistication; Series B+ |

**Market motion signals:**
| Hiring For | Implies |
|---|---|
| SDRs / BDRs (large volume) | Scaling outbound sales; product is working |
| Field sales / enterprise AEs | Moving upmarket |
| Channel sales / partner managers | Building reseller or referral network |
| Marketing demand gen | Investing in inbound / content marketing |
| Product marketing (specific verticals) | Vertical go-to-market strategy |
| Community managers | PLG / community-led growth strategy |

**Financial / strategic signals:**
| Hiring For | Implies |
|---|---|
| CFO / VP Finance | Preparing for funding round or IPO |
| Legal / GC / compliance officers | Regulatory pressure or pre-IPO |
| M&A / corporate development | Actively looking to acquire |
| Head of International | Global expansion |

### Headcount as a Growth Proxy

Use LinkedIn to track headcount over time:
1. Go to company LinkedIn page
2. Note the "X employees on LinkedIn" number
3. Check 6-month and 12-month comparisons (LinkedIn sometimes shows this)
4. Search for "[company] headcount" to find press-reported estimates

Growth benchmarks:
- <10% YoY headcount growth: Stable, possibly plateauing
- 20–50% YoY: Healthy growth, typically post-Series A/B
- 50–100% YoY: Hyper-growth, likely post-Series B/C
- >100% YoY: Hyper-scale; often pre-IPO or post-large funding

---

## Module 4: Funding & Financial Signals

### Funding Stage Implications

| Stage | Typical ARR | Focus | Strategic Signal |
|---|---|---|---|
| Pre-seed / Seed | $0–$1M | PMF search | Ignore or early watch |
| Series A | $1M–$5M ARR | Scale what works | Emerging threat; watch closely |
| Series B | $5M–$20M ARR | Go-to-market scale | Real competitive threat |
| Series C+ | $20M+ ARR | Market leadership | Established player |
| Late-stage / Pre-IPO | $100M+ ARR | Profitability / IPO | Institutional competitive threat |
| Public | Reported revenue | Long-term durability | Benchmark standard |

**Where to find funding data:**
- Crunchbase (crunchbase.com) — comprehensive for US companies
- PitchBook — more comprehensive globally (often paywalled)
- TechCrunch / WSJ / Bloomberg — covers significant rounds (>$10M)
- LinkedIn "About" section sometimes shows investors
- SEC EDGAR — for US companies that have raised via Reg D or are public

### Reading Between the Financial Lines

| Signal | What It Might Mean |
|---|---|
| Large round + no revenue mention | Investing in growth ahead of monetization |
| "Profitable" claim without revenue | Could be cash-flow positive at small scale, not unit-economics proof |
| Multiple down rounds | Struggling to find PMF or scale |
| Bridge round | Buying time; didn't hit milestones |
| Strategic investor (e.g., Salesforce Ventures) | Partnership likely; ecosystem play |
| PE acquisition | Moving to profitability mode; may slow feature investment |
| Debt financing | Non-dilutive growth; more mature, predictable revenue |
| No announced funding in 3+ years | Either bootstrapped (healthy) or fundraising struggles |

---

## Module 5: Community & Ecosystem Intelligence

### Developer Ecosystem Health

If competitors have a developer ecosystem or API product, these signals matter:

**GitHub signals (search github.com/[company]):**
- Repository star count and star growth rate
- Number of contributors (external = community health)
- Issue resolution time (engineering responsiveness)
- Last commit date (project freshness)
- Fork count (indicates integrations being built on top of them)

**API/developer program signals:**
- Quality of documentation (docs.company.com or developer.company.com)
- Number of official SDKs (languages supported = ecosystem investment)
- Marketplace/integration directory size
- Developer-focused content: blog posts, tutorials, YouTube, conference talks

**Community signals:**
- Discord/Slack community member count
- Reddit community size and engagement (r/[product])
- Stack Overflow presence (questions tagged with their product)
- Developer conference presence (sponsorships, speakers)

### Partner & Integration Ecosystem

An integration network is a moat. Map it:

1. Find their integrations page ([company].com/integrations)
2. Count and categorize integrations (productivity, CRM, analytics, etc.)
3. Identify integration quality (native vs. Zapier-only)
4. Look for strategic partnerships (an AWS Advanced Partner badge means real revenue from AWS)
5. Check if they're an "Approved Integration" on major platforms (Salesforce AppExchange, Shopify App Store, etc.)

**Ecosystem depth signals:**
| Signal | Implication |
|---|---|
| Native Salesforce / HubSpot integration | Selling to enterprise / mid-market |
| Zapier-only integrations | SMB focus; low engineering investment in integrations |
| Public API with rate limits | Treating API as product |
| Webhook support only | Basic developer support |
| GraphQL + REST + webhooks | Mature developer platform |
| Listed on Salesforce AppExchange | Selling through Salesforce channel |

---

## Module 6: GTM & Marketing Intelligence

### Identifying GTM Motion

**PLG (Product-Led Growth) signals:**
- Free tier or trial without sales contact
- Self-serve pricing on website
- In-product upgrade prompts ("Upgrade to unlock")
- Usage-based pricing (pay as you grow)
- Developer-first positioning
- Low CAC, high volume of small accounts

**Sales-Led Growth signals:**
- "Request a demo" or "Contact sales" as primary CTA
- No public pricing
- High ACV enterprise focus
- SDR/AE-heavy hiring
- Case studies featuring Fortune 500 logos

**Community-Led Growth signals:**
- Active user community (Discord, Slack, Circle)
- User-generated content and templates
- Ambassador/champion programs
- "Power user" or "expert" certifications

**Channel-Led Growth signals:**
- Partner directory on website
- Reseller/referral programs
- Listed on major marketplaces (AWS Marketplace, Salesforce AppExchange)
- Partner-specific content and resources

### Content & SEO Signals

A competitor's content strategy reveals their positioning and ICP targeting:

**Where to look:**
- Their blog: Topic coverage, publishing frequency, target persona (technical vs. business)
- YouTube: Tutorial-heavy = developer/user education focus
- LinkedIn: Executive thought leadership = enterprise GTM
- Podcast/newsletter: Brand-building; often signals late-stage growth focus

**SEO competitive analysis:**
- Search "[competitor]" to see their knowledge panel and quick description — how Google categorizes them
- Search "[category] best tool" — which competitors rank and on which terms
- Use Semrush or Ahrefs (if available) for keyword overlap
- Search "site:[competitor.com]" — how large is their content library?
- Search "[competitor] tutorial" or "[competitor] how to" — high volume here = strong developer/user education moat

---

## Module 7: Win/Loss Framework

### Win/Loss Data Sources

Without access to internal CRM, use these proxies:

**G2/Capterra comparison pages:**
- Search "G2 [your product] vs [competitor]" — shows head-to-head comparison with user-generated commentary
- Review language like "we chose X over Y because..." reveals actual decision criteria

**Review mining for competitive mentions:**
- G2 reviews often mention alternatives considered: search competitor reviews for "[your product]" mentions
- Look at 3-star reviews — these are from customers who liked it but had reservations; often mentions alternatives

**Community discussions:**
- Reddit: "considering switching from [competitor] to [your product]" threads
- Hacker News: "Ask HN: Has anyone used [product]?" discussions
- LinkedIn: Posts asking for recommendations in your category

### Win/Loss Analysis Template

For each competitive situation, document:

**Deal context:**
- Customer profile (size, industry, ICP fit)
- Competitors in the deal
- Deal value and contract length
- Sales cycle length

**Outcome and reason:**
- Win/loss/no decision
- Primary stated reason for decision
- Secondary factors
- What would have changed the outcome?

**Pattern tracking (across multiple deals):**
| Competitor | Times in Deal | Win Rate | Most Common Loss Reason | Most Common Win Reason |
|---|---|---|---|---|
| Competitor A | 45 | 62% | "Cheaper" | "Better enterprise features" |
| Competitor B | 23 | 78% | "Existing relationship" | "Faster implementation" |
| Competitor C | 12 | 33% | "More integrations" | "Better support" |

---

## Module 8: Battlecard Creation

A battlecard is a one-page competitive cheat sheet for sales. It must be scannable in 30 seconds, actionable in a live sales call, and updated at least quarterly.

### Battlecard Structure

**Header**: Competitor name, last updated date, one-sentence positioning statement

**Section 1: Their Strengths (be honest)**
Top 3 things they do genuinely well. If you can't honestly list competitor strengths, your battlecard won't be trusted by sales.

**Section 2: Their Weaknesses**
Top 3 genuine weaknesses backed by customer evidence (G2 reviews, win/loss data). Avoid generic claims like "poor customer service" without evidence.

**Section 3: Our Differentiators**
Top 3 reasons customers choose us over them. Must be specific and provable.

**Section 4: Common Objections & Responses**

| Objection | Response |
|---|---|
| "They're cheaper" | "[Competitor] is $X cheaper per seat but doesn't include [feature]. When you add [integration] cost, total is..." |
| "They have more integrations" | "They have more integrations but we have deeper integrations with [your top 3]. Most customers only use 3-5 integrations regularly." |
| "We're already using them" | "That's great — many of our best customers were previously on [Competitor]. Here's what made them switch: [specific evidence]" |

**Section 5: Landmine Questions**
Questions to ask the prospect that reveal competitor weaknesses without naming them directly:
- "How important is [feature they lack] to your workflow?"
- "What's your experience been with support response times?"
- "Do you need to integrate with [tool they don't support well]?"

**Section 6: Proof Points**
- Customer quote comparing us favorably
- G2 comparison link
- Case study from a customer who switched from this competitor

See `07-deliverables.md` for the complete formatted battlecard template.
