# Reference 05: Strategic Frameworks

This file contains methodology and templates for the core strategic analysis frameworks used in market research and competitive intelligence. Each framework includes when to use it, how to conduct it rigorously, and the output format. Load this file for requests involving SWOT, Porter's Five Forces, Blue Ocean Strategy, Ansoff Matrix, Business Model Canvas, or positioning maps.

---

## Framework 1: SWOT Analysis

### When to Use
SWOT is appropriate when you need a holistic assessment of a company's strategic position — your own or a competitor's. It's most useful for executive summaries and strategic planning sessions. Avoid SWOT as a standalone deliverable; it should always connect to "so what" strategic implications.

### Common SWOT Mistakes to Avoid
- **Listing everything instead of the critical few**: A good SWOT has 3–5 items per quadrant, not 15. More items = less prioritization = less useful.
- **Vagueness**: "Strong brand" is not a strength. "95 NPS and 120% NRR with Fortune 500 enterprise accounts" is a strength.
- **Confusing internal/external**: Strengths and Weaknesses are internal (what you control). Opportunities and Threats are external (the environment you're in).
- **Missing the synthesis**: The four quadrants are not the output — the strategic implications are. Always follow SWOT with TOWS analysis.

### SWOT Methodology

**Strengths (internal, positive):**
- Proprietary technology or IP
- Customer retention metrics (NRR, NPS, churn rate)
- Brand recognition or category leadership
- Team expertise and depth
- Financial position (runway, profitability)
- Network effects or data advantages
- Cost structure advantage

**Weaknesses (internal, negative):**
- Product gaps vs. competitors
- Technical debt or architectural limitations
- Limited geographic coverage
- Small brand / low awareness
- Narrow ICP
- Operational inefficiencies
- Talent gaps in key functions

**Opportunities (external, positive):**
- Market growth trends
- Regulatory changes that create new demand
- Technology changes that enable new capabilities
- Competitors' weaknesses (their customers are unhappy)
- Adjacent market expansion
- Acquisition targets that would accelerate roadmap
- Partnership opportunities

**Threats (external, negative):**
- Well-funded competitor entering segment
- Platform player potentially commoditizing the category
- Regulatory changes that increase compliance cost
- Macroeconomic conditions reducing budget availability
- Technology disruption that makes current approach obsolete
- Key talent loss risk
- Customer concentration risk

### TOWS Analysis (SWOT → Strategy)

TOWS turns the SWOT into strategic options:

| | Opportunities (O) | Threats (T) |
|---|---|---|
| **Strengths (S)** | **SO — Leverage**: Use strengths to capture opportunities | **ST — Defend**: Use strengths to defend against threats |
| **Weaknesses (W)** | **WO — Improve**: Fix weaknesses to capture opportunities | **WT — Avoid**: Minimize weaknesses to avoid being hurt by threats |

**SO strategy example**: "Our enterprise security compliance (S) + growing demand for HIPAA-compliant tools in digital health (O) = accelerate healthcare vertical GTM"

**ST strategy example**: "Our 3-year customer relationships (S) + new well-funded competitor entering market (T) = pre-emptive renewal campaigns and relationship deepening before competitor can approach our customers"

---

## Framework 2: Porter's Five Forces

### When to Use
Porter's Five Forces analyzes the structural attractiveness of an industry. Use it to understand why some industries are highly profitable and others are not, and what structural changes could reshape competitive dynamics. Particularly useful for new market entry decisions and long-term strategic planning.

### The Five Forces

**Force 1: Competitive Rivalry (center force)**
How intense is competition among existing players?

High intensity signals: Many competitors, slow growth (fight for share), similar products (price wars), high fixed costs (companies must sell volume), low switching costs (easy to leave).

Low intensity signals: Few players, fast growth (all can win), differentiated products, high switching costs, loyal customers.

**Evidence to gather:**
- Number and size of competitors
- Price competition history
- Feature differentiation level
- Customer switching cost (ask: how painful is it to migrate?)
- Industry growth rate
- Customer satisfaction scores across competitors

**Force 2: Threat of New Entrants**
How easy is it for new players to enter?

High threat signals: Low capital requirements, no regulatory barriers, easy technology replication, no network effects or data advantages, customers willing to try new vendors.

Low threat signals: High capital requirements, regulatory licensing needed, network effects that create scale advantage, proprietary technology, brand loyalty.

**Force 3: Threat of Substitutes**
What other ways can customers solve the same problem?

High threat: Substitutes are cheaper or equally effective; low switching cost to substitute; substitute improves faster than core product.

Low threat: No good alternatives; high switching cost; core product has unique value that substitutes can't match.

Key question: What would your customer use if your category ceased to exist? That's the substitute.

**Force 4: Bargaining Power of Buyers**
How much pricing and contract power do customers have?

High buyer power signals: Customers are large relative to seller; many alternative suppliers; product is a small % of buyer's cost; buyer can integrate backward (build it themselves); standardized product.

Low buyer power signals: Many small customers; switching is costly; product is critical to buyer's operations; differentiated product.

**Force 5: Bargaining Power of Suppliers**
How much power do your suppliers (technology, talent, distribution) have?

High supplier power signals: Few suppliers; no substitutes for supplier; supplier product is critical to your delivery; supplier could forward-integrate (become a competitor).

Low supplier power signals: Many suppliers; easy to switch suppliers; you're a major customer to supplier; supplier product is commodity.

### Porter's Five Forces Output Format

```
Industry: [Name] — Analysis as of [Month Year]

COMPETITIVE RIVALRY: [High / Medium / Low]
Evidence: [3 bullet points with data]
Trend: [Getting more/less intense? Why?]

THREAT OF NEW ENTRANTS: [High / Medium / Low]
Evidence: [3 bullet points with data]
Key barriers: [What protects incumbents?]

THREAT OF SUBSTITUTES: [High / Medium / Low]
Evidence: [3 bullet points with data]
Primary substitute: [What would customers use instead?]

BARGAINING POWER OF BUYERS: [High / Medium / Low]
Evidence: [3 bullet points with data]
Key buyer leverage: [What gives buyers negotiating power?]

BARGAINING POWER OF SUPPLIERS: [High / Medium / Low]
Evidence: [3 bullet points with data]
Key supplier leverage: [What gives suppliers negotiating power?]

OVERALL INDUSTRY ATTRACTIVENESS: [High / Medium / Low]
Summary: [2-3 sentences on structural attractiveness and what it means for strategy]

Strategic Implications:
1. [Action based on forces analysis]
2. [Action based on forces analysis]
3. [Action based on forces analysis]
```

---

## Framework 3: Competitive Positioning Map (Perceptual Map)

### When to Use
Positioning maps visualize how different products are perceived across two key dimensions. The goal is to find white space (underserved positions) or to understand where you currently sit vs. competitors.

### Choosing Axes — This Is Everything

Bad axes make a useless map. Good axes must be:
- **Meaningful to the buyer**: They must be criteria buyers actually care about
- **Independent**: The two axes must not be correlated (e.g., "price" and "features" are often correlated — bad choice)
- **Differentiating**: Spread competitors apart, not cluster them

**Common axis pairs by market type:**

| Market | X-Axis | Y-Axis |
|---|---|---|
| B2B SaaS | Ease of use → Complexity | SMB focus → Enterprise focus |
| B2B SaaS | Self-serve → Sales-led | Narrow functionality → Platform |
| Analytics tools | Ease of use → Power | Business-focused → Developer-focused |
| Marketing tools | Automation → Hands-on | Campaign-focused → Strategy-focused |
| CRM | Simple → Complex | SMB → Enterprise |
| Security | On-prem → Cloud-native | Point solution → Platform |

### Building the Positioning Map

1. Choose your two axes (both with meaningful poles on each end)
2. For each competitor (and yourself), score on each axis: 1–10
3. Plot the positions
4. Look for: clusters (overcrowded = commodity zone), white space (opportunity), your position relative to your ICP's ideal
5. Annotate with company size or logo

**The output format** — describe as a 2×2 quadrant with named quadrants:

```
Positioning Map: [Category] — [Month Year]

Y-Axis: Enterprise-focused (top) vs. SMB-focused (bottom)
X-Axis: Complex/full-featured (right) vs. Simple/focused (left)

Quadrant names:
  Top-left: "Enterprise Simple" — [which players? Is this white space?]
  Top-right: "Enterprise Platform" — [which players? This is typically highest ACV]
  Bottom-left: "SMB Simple" — [which players? High volume, low ACV]
  Bottom-right: "SMB Power User" — [which players? Often developer tools]

Positions:
  [Your product]: [X,Y position] — [1-sentence positioning note]
  [Competitor A]: [X,Y position] — [1-sentence positioning note]
  [Competitor B]: [X,Y position] — [1-sentence positioning note]
  [Competitor C]: [X,Y position] — [1-sentence positioning note]

White space identified: [Which quadrant is underpopulated for your ICP?]
Strategic implication: [What does this mean for positioning or roadmap?]
```

See `06-visual-outputs.md` for how to render this as an HTML artifact with plotted points.

---

## Framework 4: Blue Ocean Strategy Canvas

### When to Use
The Strategy Canvas visualizes how much a product invests in each competitive factor vs. competitors. It's used to identify how to create a "blue ocean" — an uncontested market space — by eliminating factors competitors over-invest in and raising factors they ignore.

### Building the Strategy Canvas

**Step 1: Define competitive factors**
These are the factors the industry competes on. Common factors for software:
- Price, Feature breadth, Ease of use, Customer support, Integrations, Performance, Security, Brand prestige, Mobile experience, API/developer tools, Customization, Implementation speed

**Step 2: Rate each player (including yourself) on each factor**
Scale: 1 (low investment/priority) to 5 (high investment/priority)

**Step 3: Plot the value curves**
Each company becomes a line across the factors. Convergence = industry convention (commodity zone). Divergence = differentiation.

**Step 4: Apply the ERRC Grid (Eliminate-Reduce-Raise-Create)**

| Action | Question | Example |
|---|---|---|
| **Eliminate** | Which factors that the industry takes for granted should be eliminated? | "We eliminated direct sales — pure self-serve" |
| **Reduce** | Which factors should be reduced well below industry standard? | "We reduced feature breadth to focus on 3 core jobs" |
| **Raise** | Which factors should be raised well above industry standard? | "We raised documentation quality 10×" |
| **Create** | Which factors should be created that the industry has never offered? | "We created native AI-powered insights — no competitor has this" |

---

## Framework 5: Ansoff Matrix

### When to Use
The Ansoff Matrix helps decide growth strategy by mapping products against markets. Use it when evaluating strategic options for growth or when analyzing a competitor's likely expansion moves.

```
                | Existing Products | New Products |
|---|---|---|
| Existing Markets | MARKET PENETRATION | PRODUCT DEVELOPMENT |
|                  | (lowest risk) | (medium risk) |
|---|---|---|
| New Markets | MARKET DEVELOPMENT | DIVERSIFICATION |
|             | (medium risk) | (highest risk) |
```

**Market Penetration**: Grow share with existing product in existing market.
- Strategy signals: Sales scaling, marketing spend increase, pricing moves, retention focus
- Risk: Limited by total market size and competitive response

**Product Development**: New products for existing customers.
- Strategy signals: Feature expansion, new SKUs, adjacent capabilities, acquisitions of features
- Risk: Execution complexity; existing customers may not need or want new product

**Market Development**: Existing product into new markets (geo, vertical, segment).
- Strategy signals: International expansion, vertical go-to-market, new ICP focus
- Risk: Distribution challenges; product-market fit may not transfer

**Diversification**: New product for new market.
- Strategy signals: Acquisitions, platform pivots, major new product lines
- Risk: Highest risk; success requires both product-market fit and new distribution

**Use Ansoff for competitor analysis:**
Watch competitor moves and classify them. A competitor "product developing" (new features for existing customers) is less threatening than one "market developing" (moving into your target segment).

---

## Framework 6: Business Model Canvas Analysis

### When to Use
The Business Model Canvas (BMC) is useful for understanding *how* a competitor makes money, creates value, and delivers it. It reveals where their model is strong and vulnerable.

### The Nine Blocks

When analyzing a competitor's business model, assess each block:

1. **Customer Segments**: Who exactly are they serving? (ICP precision)
2. **Value Propositions**: What problem do they solve? What gain do they create?
3. **Channels**: How do they reach and deliver to customers? (Direct, partner, self-serve)
4. **Customer Relationships**: What type of relationship? (High-touch, self-serve, community)
5. **Revenue Streams**: How do they make money? (Subscription, usage, transaction, freemium → paid)
6. **Key Resources**: What assets enable their model? (Technology, brand, data, people)
7. **Key Activities**: What must they do well to deliver value? (Product, sales, support, data)
8. **Key Partnerships**: Who do they depend on? (Tech partners, distribution partners, data sources)
9. **Cost Structure**: What are their major costs? (Engineering, sales, infrastructure, support)

### BMC Vulnerability Analysis

Identify which blocks are fragile:
- **Revenue dependency**: If 80% of revenue comes from one segment or one pricing tier, that's fragile
- **Partnership dependency**: If their key value prop depends on a partner who could compete or cut them off
- **Cost structure**: High sales cost relative to revenue is unsustainable; high infrastructure cost may limit pricing flexibility
- **Key resource vulnerability**: If their moat is a single person (key-person risk) or a single patent

---

## Framework 7: GE-McKinsey Industry Attractiveness Matrix

### When to Use
The GE-McKinsey Matrix prioritizes market segments or business units by two dimensions: Industry Attractiveness and Business Strength. Use it when deciding where to compete or analyzing a competitor's portfolio.

**Industry Attractiveness factors** (weighted, scored 1–5):
- Market size
- Market growth rate
- Profit margins in the industry
- Competitive intensity (lower = more attractive)
- Technological requirements
- Regulatory constraints

**Business Strength factors** (weighted, scored 1–5):
- Market share
- Brand strength
- Product quality relative to competition
- Customer loyalty/retention
- Cost position
- Profit margins

**Matrix reading:**
- High attractiveness + High strength → Invest and grow
- High attractiveness + Low strength → Selective investment or build position
- Low attractiveness + High strength → Protect and rebalance
- Low attractiveness + Low strength → Divest or harvest
