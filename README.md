# market-intelligence-skill

> The complete operating system for competitive product analysis, market research, and strategic intelligence. For product managers, growth engineers, and marketing specialists.

## What This Skill Does

This skill turns any AI agent (Claude Code, Claude.ai, Gemini, Codex) into a world-class strategic analyst. It covers the full spectrum of market and competitive intelligence that product teams need:

| Capability | What You Get |
|---|---|
| **Competitive Intelligence** | Feature matrices, pricing analysis, battlecards, win/loss frameworks, hiring signal analysis |
| **Market Analysis** | TAM/SAM/SOM (2 methodologies), trend analysis, M&A landscape, regulatory environment, geographic expansion |
| **Customer Intelligence** | Review mining (G2, Capterra, Reddit), NPS proxy scoring, persona development, JTBD analysis, churn signal detection |
| **Strategic Frameworks** | SWOT + TOWS, Porter's Five Forces, Blue Ocean Strategy Canvas, Ansoff Matrix, Business Model Canvas, Positioning Maps |
| **Visual Outputs** | Feature comparison tables, pricing tables, HTML positioning maps, radar charts, SWOT visuals, market sizing funnels |
| **Deliverables** | Executive brief, sales battlecard, market sizing report, competitor deep dive, customer persona, win/loss analysis |

## Capabilities Beyond the Obvious

This skill includes intelligence methods most tools miss:

- **Hiring signal analysis** — job postings reveal what competitors are building 6–18 months before they ship
- **NPS proxy scoring** — derives satisfaction scores from public review data without access to private NPS
- **Community health metrics** — GitHub stars, Discord, Reddit engagement as competitive moat indicators
- **SEO/content gap analysis** — what topics competitors own vs. your whitespace
- **PLG vs. sales-led classification** — automatically identifies each competitor's go-to-market motion
- **Pricing psychology decoding** — anchoring, decoy pricing, freemium conversion analysis
- **API/integration ecosystem mapping** — quantifies partner network depth and quality
- **M&A intelligence** — acquisition history, likely acquirers, consolidation risk
- **Regulatory risk assessment** — GDPR, CCPA, HIPAA, AI Act implications
- **Churn signal detection** — hiring, pricing change, and review pattern signals

---

## Repo structure

```
market-intelligence-skill/
├── README.md
├── LICENSE
└── market-intelligence-skill/
    ├── SKILL.md                         ← main orchestrator, load this first
    ├── evals/
    │   └── evals.json                   ← test cases
    └── references/
        ├── 01-research-playbook.md      ← search strategies, source evaluation
        ├── 02-competitive-intel.md      ← features, pricing, hiring signals, battlecards
        ├── 03-market-analysis.md        ← TAM/SAM/SOM, trends, M&A, regulatory
        ├── 04-customer-intelligence.md  ← reviews, personas, JTBD, churn signals
        ├── 05-strategic-frameworks.md   ← SWOT, Porter's, Blue Ocean, Ansoff, BMC
        ├── 06-visual-outputs.md         ← tables, charts, HTML dashboards
        └── 07-deliverables.md           ← full templates for every output type
```

---

## Usage

### Claude Code

Claude Code has native skill support. This is the recommended integration.

**Clone the repo:**
```bash
git clone https://github.com/krxna/market-intelligence-skill.git
```

**Point Claude Code at the skill folder** by adding to your `CLAUDE.md`:
```
Skills path: ./market-intelligence-skill/market-intelligence-skill
```

Or copy the inner `market-intelligence-skill/` folder into your project's existing skills directory.

**Then just talk to it:**
```
Build me a battlecard for Notion — we're competing in the enterprise wiki space
What's the TAM for AI coding assistants? We're doing our Series B deck
Mine G2 reviews for HubSpot and find their top 3 weaknesses
Do a Porter's Five Forces on the HR software market
What are Stripe's hiring signals telling us about their roadmap?
Create a competitive positioning map for the no-code automation space
```

Claude Code reads `SKILL.md` first, routes to the right reference file for the task, and produces the output. You never need to specify which file to use.

---

### Claude.ai (web)

**Option A — Upload as a skill (recommended):**
1. Go to **Claude.ai → Customize (in the sidebar) → Skills → Click '+' → Create skill → Upload a skill → Upload the zip file given in the repo**
2. Upload the `market-intelligence-skill.zip/` file from the repo.
3. The skill appears in your skill list and triggers automatically on relevant requests

**Option B — Paste as a system prompt:**
1. Start a new conversation
2. Paste the full contents of `market-intelligence-skill/SKILL.md` as the system prompt
3. For complex tasks, also paste the relevant reference file (e.g., `02-competitive-intel.md` for battlecards)

---

### Gemini (AI Studio / API)

**Google AI Studio (web):**
1. Open [aistudio.google.com](https://aistudio.google.com)
2. Create a new prompt → click **System instructions**
3. Paste the contents of `market-intelligence-skill/SKILL.md`
4. Optionally paste one or more reference files below it
5. Save the session

**Gemini API (Python):**
```python
import google.generativeai as genai
from pathlib import Path

genai.configure(api_key="YOUR_API_KEY")

skill_dir = Path("market-intelligence-skill/market-intelligence-skill")

# Load the main skill
system = (skill_dir / "SKILL.md").read_text()

# Gemini has a 1M token context window — load all reference files at once
for ref in sorted((skill_dir / "references").glob("*.md")):
    system += f"\n\n---\n\n{ref.read_text()}"

model = genai.GenerativeModel(
    model_name="gemini-1.5-pro",
    system_instruction=system
)

response = model.generate_content(
    "Build me a battlecard for our top competitor HubSpot"
)
print(response.text)
```

---

### OpenAI Codex / GPT-4o

**ChatGPT — Custom GPT (recommended for teams):**
1. Go to [chatgpt.com](https://chatgpt.com) → **Explore GPTs → Create a GPT**
2. In **Instructions**, paste the full contents of `market-intelligence-skill/SKILL.md`
3. Under **Knowledge**, upload all 7 files from `market-intelligence-skill/references/`
4. Name it `Market Intelligence Analyst`
5. Set visibility to **Anyone with the link** and share with your team

**OpenAI API (Python):**
```python
from openai import OpenAI
from pathlib import Path

client = OpenAI(api_key="YOUR_API_KEY")

skill_dir = Path("market-intelligence-skill/market-intelligence-skill")

# Load SKILL.md as the system prompt
system = (skill_dir / "SKILL.md").read_text()

# Add reference files relevant to the task
# For a battlecard: load competitive intel + deliverables
system += "\n\n---\n\n"
system += (skill_dir / "references" / "02-competitive-intel.md").read_text()
system += "\n\n---\n\n"
system += (skill_dir / "references" / "07-deliverables.md").read_text()

response = client.chat.completions.create(
    model="gpt-4o",
    messages=[
        {"role": "system", "content": system},
        {"role": "user", "content": "Build me a battlecard for Notion"}
    ]
)

print(response.choices[0].message.content)
```

**GitHub Copilot Chat (VS Code):**
```bash
mkdir -p .github
cat market-intelligence-skill/market-intelligence-skill/SKILL.md > .github/copilot-instructions.md
```

Copilot Chat reads `.github/copilot-instructions.md` automatically for every conversation in that workspace.

---

## Which reference files to load

For API integrations where you control which files are injected:

| Task | Files to load |
|---|---|
| Battlecard | `SKILL.md` + `02-competitive-intel.md` + `07-deliverables.md` |
| Market sizing (TAM/SAM/SOM) | `SKILL.md` + `03-market-analysis.md` |
| Customer / review analysis | `SKILL.md` + `04-customer-intelligence.md` |
| SWOT / Porter's / frameworks | `SKILL.md` + `05-strategic-frameworks.md` |
| Positioning map | `SKILL.md` + `05-strategic-frameworks.md` + `06-visual-outputs.md` |
| Competitor deep dive | `SKILL.md` + `02-competitive-intel.md` + `04-customer-intelligence.md` + `07-deliverables.md` |
| Full market research report | All files |

For tools with large context windows (Gemini, Claude Opus), load everything.

---

## Example prompts

```
Build me a battlecard for [competitor] — we keep losing deals to them
What's the TAM for [category]? We're preparing our Series A/B deck
Mine G2 and Capterra reviews for [competitor] and identify their top weaknesses
Do a Porter's Five Forces analysis on the [industry] market
What are [competitor]'s recent job postings telling us about their roadmap?
Create a competitive positioning map for the [category] space
Do a full SWOT analysis of [company]
Build customer personas for [product] based on public review data
What's the regulatory landscape risk for a [category] product in the EU?
Identify M&A signals in the [industry] space — who's likely to consolidate?
```

---
## Primary Audience

- **Product Managers** — feature gap analysis, roadmap intelligence, JTBD research
- **Growth Engineers** — pricing analysis, PLG classification, channel intelligence
- **Marketing Specialists** — positioning maps, battlecards, persona development
- **Sales Teams** — battlecards, win/loss analysis, competitive FAQs
- **Executives** — market briefs, SWOT, Porter's Five Forces
- **Investors/Analysts** — TAM/SAM/SOM, M&A landscape, regulatory risk
---
## Output Quality Standards

Every analysis this skill produces:
- **Cites sources with dates** — market data expires; all data is timestamped
- **Distinguishes facts from inferences** — clear language signals confidence level
- **Closes with actions** — every analysis ends with "So what / Now what / Watch for"
- **Matches depth to audience** — executive brief = 1 page; PM deep dive = unlimited
- **Never fabricates data** — if data isn't available, it says so and provides a proxy
---

## Contributing

1. Fork the repo
2. Improve a reference file, add a deliverable template, or add eval cases to `evals/evals.json`
3. Submit a PR with what changed and why

---

## License

MIT