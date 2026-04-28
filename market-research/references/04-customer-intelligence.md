# Reference 04: Customer Intelligence

This file covers how to extract customer intelligence from public sources: review mining, sentiment analysis, persona development, jobs-to-be-done analysis, customer journey mapping, churn signal detection, and NPS proxy scoring. Load this file for any request involving customer research, user understanding, or voice-of-customer analysis.

---

## Module 1: Review Mining Protocol

Public reviews are unfiltered customer voice. They reveal what marketing copy never will: actual pain points, real usage patterns, genuine disappointments, and authentic enthusiasm.

### Review Source Prioritization

| Source | Best For | Reliability | Notes |
|---|---|---|---|
| G2 | B2B SaaS, detailed feature-level feedback | High | Verified business email required; rich filtering |
| Capterra | SMB software, diverse categories | High | Gartner-owned; strong SMB representation |
| Trustpilot | Consumer-facing, customer service quality | Medium | Can be gamed; look at response patterns |
| App Store (iOS) | Mobile-first products | High | Unfiltered; search is limited |
| Google Play | Android / mobile | High | Unfiltered; more diverse demographics |
| Reddit | Authentic community voice | High | Anecdotal; look for patterns across threads |
| Glassdoor | Product indirectly via employee culture | Medium | Hiring and culture signals affect product quality |
| Twitter/X | Real-time sentiment, issues getting viral | Medium | Skews toward power users and complaints |
| ProductHunt | Launch-phase feedback, tech-savvy audience | Medium | Skewed toward early adopters |
| TrustRadius | Mid-market / enterprise B2B | High | Longer, more detailed reviews |

### Review Mining Process

**Step 1: Collect reviews at scale**

For each competitor:
1. Go to their G2 profile (search "G2 [company name]")
2. Filter by: Stars (read separately: 5-star, 3-star, 1-star), Role, Company size, Industry
3. For each rating tier, read 10–20 reviews and extract themes

**Step 2: Extract themes systematically**

For each batch of reviews, capture:
- **What they love** (repeatedly mentioned positives)
- **What frustrates them** (repeatedly mentioned negatives)
- **What they switched from** ("came from X", "replaced Y")
- **Why they switched** (decision factors)
- **What job they're doing** (use case)
- **What they wish existed** (unmet needs)

**Step 3: Classify sentiment by topic**

Build a theme frequency table:

| Theme | Positive Count | Negative Count | Net Sentiment |
|---|---|---|---|
| Ease of use / UX | 45 | 8 | Very positive |
| Customer support | 12 | 38 | Very negative |
| Pricing / value | 20 | 24 | Slightly negative |
| Integrations | 30 | 15 | Positive |
| Performance / speed | 8 | 22 | Negative |
| Onboarding | 15 | 18 | Slightly negative |

**Step 4: Extract actionable patterns**

Patterns to look for:
- **Feature gaps**: "I wish it had X" or "had to use a workaround for Y"
- **Competitive mentions**: "we came from [competitor]" or "better than [competitor] for..."
- **Switching triggers**: Why they left their previous solution
- **Ideal customer signal**: What type of company/user loves it most vs. least
- **Churn risk indicators**: "considering switching", "looking for alternatives"

### NPS Proxy Scoring

Without access to actual NPS data, build a proxy from public sources:

**G2 Rating → NPS Proxy:**
```
Score = (% 5-star + % 4-star) - (% 1-star + % 2-star)
Calibration: Score >70 = Promoter-dominant; 30-70 = Mixed; <30 = Detractor-risk
```

**App Store Rating → NPS Proxy:**
```
Adjusted rating = (weighted average of recent 12-month ratings) 
Proxy NPS = (star rating - 3) × 33 → approximates NPS range
4.5 stars ≈ NPS 50; 4.0 stars ≈ NPS 33; 3.5 stars ≈ NPS 17
```

**Always note the sample size** — 20 reviews are anecdotal; 2,000 reviews are statistically meaningful.

### Key Review Searches

```
site:g2.com/reviews [company name]
site:capterra.com/reviews [company name]
site:trustradius.com/products [company name]
[company name] reviews 2024 reddit
site:reddit.com "[company name]" problems OR issues OR disappointing
"[company name]" alternative reddit
"switched from [company name]" OR "left [company name]"
```

---

## Module 2: Persona Development

A persona is a research-grounded archetype of a real buyer or user type. Good personas are built from evidence, not imagined. Bad personas are just demographics with made-up names.

### Persona Research Sources

1. **Your own customer data** (if available): CRM data, sales call notes, usage patterns
2. **Competitor review profiles**: What role did the reviewer have? What was their company size?
3. **LinkedIn job title analysis**: Who at companies in your target ICP is hiring for this function?
4. **LinkedIn demographic data**: If running ads, LinkedIn provides rich demographic feedback
5. **Community research**: Who is most active in your product's community? What do they talk about?
6. **Job posting analysis**: Job descriptions for roles that would use your product reveal skills, tools, and challenges

### Persona Template

Build one persona per distinct buyer/user archetype. Aim for 2–4 personas per product.

```
Persona: [Name] — [Title]
Profile snapshot:
  Role: [Job title range, e.g., "VP Marketing to Marketing Manager"]
  Company: [Company type, size, industry]
  Tech maturity: [Low / Medium / High]
  Budget authority: [Decision maker / Influencer / User]

A day in their life:
  Primary tools: [Tools they use daily]
  Biggest time wasters: [What eats their time]
  Most painful moment in their week: [Specific pain point]

Goals:
  Professional: [What they're measured on; their KPIs]
  Personal: [Career ambition, desire for recognition, need for efficiency]

Frustrations with current solution:
  1. [Specific frustration — sourced from reviews]
  2. [Specific frustration — sourced from reviews]
  3. [Specific frustration — sourced from reviews]

What would make their day:
  [The perfect solution scenario in their words]

Buying behavior:
  Discovery: [How they find new tools — G2, word of mouth, conference, etc.]
  Evaluation: [What they compare; trial preference; demo preference]
  Decision criteria: [Top 3 factors that drive their purchase decision]
  Blocker: [What makes them delay or not buy]
  
Quotes (real or representative):
  "[Quote sourced from review or community discussion]"
  "[Quote sourced from review or community discussion]"

Competitive comparison:
  Current tool: [What they're using now]
  Considered alternatives: [Other tools they evaluated]
  Why they switched to winner: [Key decision factor]
```

---

## Module 3: Jobs-to-be-Done (JTBD) Analysis

JTBD is a framework for understanding what progress a customer is trying to make when they "hire" a product. It moves beyond demographics ("who is our customer") to motivation ("what are they trying to accomplish and why").

### The JTBD Core Formula

"When [situation], I want to [motivation], so I can [outcome]."

Examples:
- "When I'm preparing for a board meeting, I want to quickly pull together competitive data, so I can confidently answer questions about our market position."
- "When I'm onboarding a new enterprise customer, I want to automate the setup workflow, so I can reduce implementation time without growing my team."
- "When my manager asks me to justify our tool spend, I want to show clear ROI metrics, so I can avoid having my budget cut."

### JTBD Research Protocol

**Finding the jobs:**
1. Read reviews looking for language like "I use this to...", "It helps me...", "The reason I bought this was..."
2. Search Reddit/community forums: "how do you use [product]?" threads
3. Analyze what features are most used vs. most complained about (usage gap reveals functional jobs)
4. Look at competitor case studies — they describe the customer's job in their best-case framing

**JTBD Canvas**

For each major job your product does:

```
Job: [Describe the progress the customer wants to make]
Situation: [What triggered the need? What's the context?]
Motivation: [What are they actually trying to do?]
Outcome: [What does success look like for them?]

Current solution: [How are they doing this today without your product?]
Pains with current solution: [Why is the current approach insufficient?]
Barriers to switching: [What prevents them from trying something new?]

Where our product wins this job: [What specifically makes us better?]
Where our product struggles with this job: [Honest assessment of gaps]

Key differentiator statement: 
"For [customer segment] who need to [job], [your product] is the [category] that [key differentiator], unlike [competitors] which [their weakness]."
```

---

## Module 4: Sentiment Analysis

### Sentiment Classification Framework

When analyzing reviews or community discussions, classify each piece of content on two dimensions:
1. **Sentiment**: Positive, Neutral, Negative
2. **Topic**: Which product area does it relate to?

**Topic taxonomy for B2B software:**
- UX / Ease of use
- Onboarding / Time to value
- Feature depth / capabilities
- Performance / Reliability / Uptime
- Customer support / Success
- Pricing / Value for money
- Integrations / API
- Security / Compliance / Trust
- Documentation / Resources
- Mobile experience
- Reporting / Analytics

### Sentiment Pattern Analysis

After classifying 50+ reviews, look for:

**Strength indicators:**
- Topic with high positive concentration (>75% positive) → Genuine differentiator
- Consistent language patterns in positive reviews → Ownable brand benefit
- Positive reviews from Tier 1 enterprise companies → Enterprise proof

**Weakness indicators:**
- Topic with high negative concentration (>50% negative) → Known weakness
- Specific feature complaints across multiple reviews → Product gap opportunity
- Negative reviews from exact ICP companies → Critical risk
- "Switched to [competitor]" patterns → Competitive loss signal

**Market gap indicators:**
- "I wish it had..." repeated across many reviews → Unmet need
- Reviews mentioning using multiple tools → Product integration opportunity
- Complaint about needing workarounds → Feature gap that's been accepted but not loved

---

## Module 5: Churn Signal Detection

Without access to a competitor's internal churn data, use these proxies:

### Churn Proxy Signals

**Review-based churn signals:**
- Increasing proportion of 1-2 star reviews over time (check G2 review date distribution)
- Reviews mentioning cancellation, switching, or frustration with pricing increases
- Pattern of reviews mentioning "great product but we had to leave because..."

**Product-based churn signals:**
- Pricing increases without feature improvements (reduces value perception)
- Removal of features from free tier (increases friction, drives lower-end churn)
- Support quality deterioration (signals scaling challenges)
- Onboarding changes that increase time-to-value

**Hiring-based churn signals:**
- Sudden large hiring push for customer success → churn problem
- Layoffs in customer success → cost-cutting often precedes or reflects churn
- Head of Customer Success departures (LinkedIn job changes) → leadership instability

**Social-based churn signals:**
- Sudden spike in negative reviews or community complaints
- "#[company]support" trending on Twitter → support failure
- Reddit threads with "leaving [product]" getting upvoted
- Slack/Discord community sentiment shift

### Retention Signal Detection

Conversely, look for retention strength signals:
- High annual contract adoption rate (mentioned in investor materials or press)
- Net Revenue Retention (NRR) figures in press — >100% NRR = expansion revenue covering churn
- Long-tenured customer case studies
- Enterprise customer logos that have been with them for 3+ years

---

## Module 6: Customer Journey Mapping

Understanding the customer journey reveals where your product (or a competitor's) creates friction or delight.

### Journey Stages

```
1. AWARENESS
   Trigger event → Category discovery → Initial research
   
2. CONSIDERATION  
   Shortlisting → Feature evaluation → Pricing research → Trial/demo
   
3. DECISION
   Final comparison → Internal approval → Contract negotiation → Purchase
   
4. ONBOARDING
   Account setup → Initial configuration → First value moment → Team adoption
   
5. ADOPTION
   Regular usage → Workflow integration → Team expansion → Feature discovery
   
6. EXPANSION
   Upgrade trigger → Additional seats → New use case → Upsell
   
7. RENEWAL / CHURN
   Renewal evaluation → Churn triggers → Save motion → Outcome
```

### Mapping Intelligence From Public Data

For each stage, use these sources to understand the customer's experience:
- **Awareness**: What shows up on Google searches? Which review sites rank highest? SEO-visible content?
- **Consideration**: G2 comparison pages; review themes about the evaluation process; demo quality feedback
- **Decision**: Review mentions of sales experience, contract terms, pricing negotiation
- **Onboarding**: "Getting started" reviews; documentation quality; support response time in early stage
- **Adoption**: Reviews from 6–12 month customers; community activity patterns; feature usage feedback
- **Expansion**: Reviews from multi-year customers; NPS patterns from long-tenured customers
- **Renewal/Churn**: "Left after X years" reviews; cancellation experience feedback

### Journey Friction Point Analysis

For a competitor's product, identify where the journey breaks:
- What's the most common complaint in onboarding reviews? (Friction point)
- Where do trials convert poorly? (Infer from "easy to set up" vs. "takes weeks to implement" reviews)
- Where do expansions stall? (Reviews mentioning "admin overhead to add users" or "pricing gets expensive at scale")
