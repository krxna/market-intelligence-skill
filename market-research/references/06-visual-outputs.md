# Reference 06: Visual Output Guide

This file defines standards and templates for every visual output this skill produces. Good visuals are not decoration — they compress information, reveal patterns, and make analysis scannable. Every visual must be self-explanatory without reading the surrounding text. Load this file whenever you need to produce tables, charts, positioning maps, dashboards, or any structured visual output.

---

## Visual Output Hierarchy

Match visual complexity to analysis depth:

| Output Type | When to Use | Format |
|---|---|---|
| Simple markdown table | Feature/pricing comparisons, structured lists | Markdown |
| Scored comparison matrix | Multi-dimensional product evaluation | Markdown with symbols |
| Positioning map (2×2) | Competitive landscape visualization | HTML artifact |
| SWOT visual | Strategic summary | HTML artifact |
| Market size funnel | TAM/SAM/SOM visualization | HTML artifact |
| Trend chart | Growth over time, market dynamics | HTML artifact |
| Battlecard layout | Sales enablement | HTML artifact |
| Full dashboard | Executive brief, comprehensive report | HTML artifact |

---

## Standard 1: Feature Comparison Table

Use this format for all feature comparisons. The symbol system conveys depth at a glance.

### Symbol Legend (always include this legend above the table):
```
✅ = Native, fully supported
⚡ = Partial / limited / beta
🔌 = Via integration only
🗺️ = On public roadmap
❌ = Not available
```

### Template:
```markdown
### Feature Comparison — [Your Product] vs. Competitors
*Last updated: [Month Year] | Sources: Product pages, G2, direct product testing*

**Legend:** ✅ Native | ⚡ Partial | 🔌 Integration | 🗺️ Roadmap | ❌ Not available

| Feature | Importance | [Your Product] | [Competitor A] | [Competitor B] | [Competitor C] |
|---|---|---|---|---|---|
| **Core Features** | | | | | |
| [Feature 1] | Must-have | ✅ | ✅ | ⚡ | ❌ |
| [Feature 2] | Differentiator | ✅ | 🔌 | ✅ | 🗺️ |
| [Feature 3] | Must-have | ⚡ | ✅ | ✅ | ✅ |
| **Enterprise Features** | | | | | |
| [Feature 4] | Enterprise must | ✅ | ✅ | ❌ | ❌ |
| [Feature 5] | Enterprise nice | ✅ | ⚡ | ✅ | 🗺️ |
| **Integrations** | | | | | |
| [Integration 1] | Key integration | ✅ | ✅ | 🔌 | ❌ |
| [Integration 2] | Nice-to-have | 🔌 | ✅ | ✅ | ✅ |

**Summary:**
- [Your Product] leads in: [key areas]
- [Competitor A] leads in: [key areas]
- Critical gaps to address: [gaps with highest importance score]
```

---

## Standard 2: Pricing Comparison Table

```markdown
### Pricing Comparison — [Category]
*Last updated: [Month Year] | All prices in USD unless noted*

| | [Your Product] | [Competitor A] | [Competitor B] | [Competitor C] |
|---|---|---|---|---|
| **Model** | Per seat | Usage-based | Per seat | Flat rate |
| **Entry tier** | $X/mo (up to N users) | $Y/mo | $Z/mo | $W/mo |
| **Mid tier** | $X/mo (up to N users) | $Y/mo | $Z/mo | $W/mo |
| **Enterprise** | Custom | Custom | $Z/mo+ | Custom |
| **Free tier** | ✅ N users | ❌ | ✅ limited | ❌ |
| **Trial** | 14 days, no CC | 30 days, CC required | None | Demo only |
| **Annual discount** | 20% | 17% | 25% | None |
| **Minimum commitment** | Monthly | Annual | Monthly | Annual |
| **Overage model** | Block upgrade | Per-unit | Hard limit | N/A |
| **Primary ICP** | Mid-market | SMB/startup | Enterprise | SMB |

**Pricing intelligence notes:**
- [Competitor A]: Pricing not public; estimates based on G2 user-reported data (n=X reviews)
- [Competitor B]: Recently raised prices 15% — source: G2 reviews, Month Year
- [Competitor C]: Offers volume discounts at 50+ seats — confirmed via customer reviews
```

---

## Standard 3: Competitive Score Card

When producing a quick comparative score:

```markdown
### Competitive Scorecard — [Date]
*Scale: 1 (weak) → 5 (market-leading) | Based on: [sources]*

| Dimension | [Your Product] | [Competitor A] | [Competitor B] | [Competitor C] |
|---|---|---|---|---|
| Product depth | 4 | 5 | 3 | 3 |
| Ease of use | 5 | 3 | 4 | 5 |
| Pricing value | 3 | 4 | 2 | 5 |
| Integrations | 3 | 5 | 4 | 2 |
| Customer support | 5 | 2 | 4 | 4 |
| Security / compliance | 4 | 5 | 3 | 2 |
| Mobile experience | 2 | 4 | 5 | 3 |
| **Total** | **26/35** | **28/35** | **25/35** | **24/35** |

*Note: Scores are analyst estimates based on review data and product evaluation. Not statistically validated.*
```

---

## Standard 4: SWOT Visual (HTML Artifact)

When producing a SWOT, always render it as a visual 2×2 grid. This is the format to use:

```html
<!DOCTYPE html>
<html>
<head>
<style>
  body { font-family: var(--font-sans, sans-serif); margin: 0; padding: 16px; }
  .swot-title { font-size: 14px; font-weight: 500; color: var(--color-text-primary); margin-bottom: 12px; }
  .swot-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 2px; background: var(--color-border-tertiary); }
  .swot-cell { padding: 16px; background: var(--color-background-primary); }
  .swot-label { font-size: 11px; font-weight: 500; text-transform: uppercase; letter-spacing: 0.08em; margin-bottom: 8px; }
  .swot-s .swot-label { color: #0F6E56; }
  .swot-w .swot-label { color: #993C1D; }
  .swot-o .swot-label { color: #185FA5; }
  .swot-t .swot-label { color: #854F0B; }
  .swot-items { list-style: none; margin: 0; padding: 0; }
  .swot-items li { font-size: 13px; color: var(--color-text-primary); padding: 3px 0; padding-left: 14px; position: relative; line-height: 1.4; }
  .swot-items li::before { content: '→'; position: absolute; left: 0; opacity: 0.5; }
</style>
</head>
<body>
<div class="swot-title">SWOT Analysis: [Company/Product] — [Month Year]</div>
<div class="swot-grid">
  <div class="swot-cell swot-s">
    <div class="swot-label">Strengths (internal)</div>
    <ul class="swot-items">
      <li>[Strength 1 — specific, measurable]</li>
      <li>[Strength 2 — specific, measurable]</li>
      <li>[Strength 3 — specific, measurable]</li>
    </ul>
  </div>
  <div class="swot-cell swot-w">
    <div class="swot-label">Weaknesses (internal)</div>
    <ul class="swot-items">
      <li>[Weakness 1 — honest, specific]</li>
      <li>[Weakness 2 — honest, specific]</li>
      <li>[Weakness 3 — honest, specific]</li>
    </ul>
  </div>
  <div class="swot-cell swot-o">
    <div class="swot-label">Opportunities (external)</div>
    <ul class="swot-items">
      <li>[Opportunity 1 — concrete, time-bound]</li>
      <li>[Opportunity 2 — concrete, time-bound]</li>
      <li>[Opportunity 3 — concrete, time-bound]</li>
    </ul>
  </div>
  <div class="swot-cell swot-t">
    <div class="swot-label">Threats (external)</div>
    <ul class="swot-items">
      <li>[Threat 1 — specific, prioritized]</li>
      <li>[Threat 2 — specific, prioritized]</li>
      <li>[Threat 3 — specific, prioritized]</li>
    </ul>
  </div>
</div>
</body>
</html>
```

---

## Standard 5: Competitive Positioning Map (HTML)

Render positioning maps as an interactive HTML scatter plot. Always include:
- Labeled axes with poles at each end
- Company bubbles sized by relative market presence
- Hover effects showing company name
- White space clearly visible

```html
<!DOCTYPE html>
<html>
<head>
<style>
  body { font-family: var(--font-sans, sans-serif); margin: 0; padding: 16px; }
  .map-container { position: relative; width: 100%; max-width: 640px; }
  .map-title { font-size: 14px; font-weight: 500; color: var(--color-text-primary); margin-bottom: 8px; }
  .map-canvas { position: relative; width: 100%; padding-bottom: 75%; background: var(--color-background-secondary); border: 0.5px solid var(--color-border-tertiary); border-radius: 8px; overflow: hidden; }
  .axis-label { position: absolute; font-size: 11px; color: var(--color-text-secondary); font-weight: 500; }
  .axis-line-h { position: absolute; left: 8%; right: 8%; top: 50%; height: 0.5px; background: var(--color-border-secondary); }
  .axis-line-v { position: absolute; top: 8%; bottom: 8%; left: 50%; width: 0.5px; background: var(--color-border-secondary); }
  .company-dot { position: absolute; transform: translate(-50%, -50%); border-radius: 50%; display: flex; align-items: center; justify-content: center; cursor: default; transition: opacity 0.15s; }
  .company-dot:hover { opacity: 0.8; }
  .company-label { position: absolute; font-size: 11px; font-weight: 500; white-space: nowrap; }
  .legend-note { font-size: 11px; color: var(--color-text-secondary); margin-top: 8px; }
</style>
</head>
<body>
<div class="map-container">
  <div class="map-title">Positioning Map: [Category] — [Month Year]</div>
  <div class="map-canvas" id="map">
    <!-- Axis lines -->
    <div class="axis-line-h"></div>
    <div class="axis-line-v"></div>
    <!-- Axis labels — poles -->
    <div class="axis-label" style="top: 4%; left: 50%; transform: translateX(-50%);">[Y-high label]</div>
    <div class="axis-label" style="bottom: 4%; left: 50%; transform: translateX(-50%);">[Y-low label]</div>
    <div class="axis-label" style="left: 2%; top: 50%; transform: translateY(-50%);">[X-low label]</div>
    <div class="axis-label" style="right: 2%; top: 50%; transform: translateY(-50%);">[X-high label]</div>
    <!-- 
      Companies: position using left% (X-axis, 10%=far left, 90%=far right)
      and top% (Y-axis, 10%=top/high, 90%=bottom/low)
      Size: width/height in px (20=small player, 40=large player)
      Color: use category colors
    -->
    <div class="company-dot" style="left: 65%; top: 25%; width: 40px; height: 40px; background: #CECBF6; border: 1.5px solid #534AB7;" title="[Your Product]">
      <span style="font-size:10px; font-weight:600; color:#3C3489;">You</span>
    </div>
    <div class="company-label" style="left: 67%; top: 18%; color: #3C3489;">[Your Product]</div>
    
    <div class="company-dot" style="left: 80%; top: 20%; width: 48px; height: 48px; background: #B5D4F4; border: 1.5px solid #185FA5;" title="[Competitor A]"></div>
    <div class="company-label" style="left: 82%; top: 13%; color: #185FA5;">[Competitor A]</div>
    
    <div class="company-dot" style="left: 30%; top: 70%; width: 32px; height: 32px; background: #9FE1CB; border: 1.5px solid #0F6E56;" title="[Competitor B]"></div>
    <div class="company-label" style="left: 32%; top: 78%; color: #0F6E56;">[Competitor B]</div>
    
    <div class="company-dot" style="left: 20%; top: 40%; width: 28px; height: 28px; background: #FAC775; border: 1.5px solid #854F0B;" title="[Competitor C]"></div>
    <div class="company-label" style="left: 22%; top: 33%; color: #854F0B;">[Competitor C]</div>
    
    <!-- White space callout (optional) -->
    <div style="position:absolute; left:42%; top:55%; font-size:10px; color:var(--color-text-secondary); border:1px dashed var(--color-border-secondary); padding:4px 8px; border-radius:4px; background:var(--color-background-primary); opacity:0.8;">White space</div>
  </div>
  <div class="legend-note">Bubble size ≈ relative market presence. Positions are analyst estimates based on product evaluation and review data.</div>
</div>
</body>
</html>
```

---

## Standard 6: Market Size Funnel (TAM/SAM/SOM)

```html
<!DOCTYPE html>
<html>
<head>
<style>
  body { font-family: var(--font-sans, sans-serif); margin: 0; padding: 16px; }
  .funnel-title { font-size: 14px; font-weight: 500; color: var(--color-text-primary); margin-bottom: 16px; }
  .funnel-segment { display: flex; align-items: center; margin-bottom: 8px; gap: 12px; }
  .funnel-bar { height: 52px; border-radius: 6px; display: flex; align-items: center; padding: 0 16px; transition: width 0.3s; }
  .funnel-label { font-size: 12px; color: var(--color-text-secondary); min-width: 200px; }
  .funnel-value { font-size: 15px; font-weight: 500; }
  .funnel-sub { font-size: 11px; font-weight: 400; opacity: 0.8; }
  .source-note { font-size: 11px; color: var(--color-text-secondary); margin-top: 12px; }
</style>
</head>
<body>
<div class="funnel-title">Market Sizing: [Category] — [Month Year]</div>

<div class="funnel-segment">
  <div class="funnel-bar" style="width: 90%; background: #EEEDFE; border: 0.5px solid #534AB7;">
    <span class="funnel-value" style="color:#3C3489;">$[X]B TAM <span class="funnel-sub">Total Addressable Market</span></span>
  </div>
  <div class="funnel-label">[Short description of scope, e.g., "All global HR software spend"]</div>
</div>

<div class="funnel-segment">
  <div class="funnel-bar" style="width: 65%; background: #E1F5EE; border: 0.5px solid #0F6E56;">
    <span class="funnel-value" style="color:#085041;">$[Y]B SAM <span class="funnel-sub">Serviceable Addressable Market</span></span>
  </div>
  <div class="funnel-label">[Constraints applied, e.g., "English-speaking SMB segment, 20–500 employees"]</div>
</div>

<div class="funnel-segment">
  <div class="funnel-bar" style="width: 30%; background: #E6F1FB; border: 0.5px solid #185FA5;">
    <span class="funnel-value" style="color:#0C447C;">$[Z]M SOM <span class="funnel-sub">Serviceable Obtainable Market</span></span>
  </div>
  <div class="funnel-label">[Your realistic 3-year capture at X% market share]</div>
</div>

<div class="source-note">Sources: [Source 1, Date] | [Source 2, Date] | Bottom-up validation: [describe methodology]</div>
</body>
</html>
```

---

## Standard 7: Competitor Radar Chart

When comparing 5–8 dimensions across 3–4 competitors, a radar chart makes the strengths/weaknesses instantly visible:

```html
<!DOCTYPE html>
<html>
<head>
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.min.js"></script>
<style>
  body { font-family: var(--font-sans, sans-serif); margin: 0; padding: 16px; }
  .chart-title { font-size: 14px; font-weight: 500; color: var(--color-text-primary); margin-bottom: 8px; }
  .chart-note { font-size: 11px; color: var(--color-text-secondary); margin-top: 8px; }
</style>
</head>
<body>
<div class="chart-title">Competitive Radar: [Category] — [Month Year]</div>
<canvas id="radar" style="max-width:500px; max-height:400px;"></canvas>
<div class="chart-note">Scale: 1 (weak) → 5 (market-leading). Based on review data and product evaluation.</div>
<script>
const ctx = document.getElementById('radar').getContext('2d');
new Chart(ctx, {
  type: 'radar',
  data: {
    labels: ['Product depth', 'Ease of use', 'Pricing value', 'Integrations', 'Support', 'Security', 'Mobile'],
    datasets: [
      {
        label: '[Your Product]',
        data: [4, 5, 3, 3, 5, 4, 2],
        borderColor: '#534AB7',
        backgroundColor: 'rgba(83, 74, 183, 0.1)',
        borderWidth: 2,
        pointRadius: 3
      },
      {
        label: '[Competitor A]',
        data: [5, 3, 4, 5, 2, 5, 4],
        borderColor: '#0F6E56',
        backgroundColor: 'rgba(15, 110, 86, 0.1)',
        borderWidth: 2,
        pointRadius: 3
      },
      {
        label: '[Competitor B]',
        data: [3, 4, 2, 4, 4, 3, 5],
        borderColor: '#993C1D',
        backgroundColor: 'rgba(153, 60, 29, 0.1)',
        borderWidth: 2,
        pointRadius: 3
      }
    ]
  },
  options: {
    responsive: true,
    scales: {
      r: {
        min: 0,
        max: 5,
        ticks: { stepSize: 1, font: { size: 10 } },
        pointLabels: { font: { size: 11, weight: '500' } }
      }
    },
    plugins: {
      legend: { position: 'bottom', labels: { font: { size: 11 } } }
    }
  }
});
</script>
</body>
</html>
```

---

## Visual Quality Rules

1. **Every visual has a title** — always include what is being shown and the date
2. **Every visual has source attribution** — "Sources: [list]" below every visual
3. **Every visual is self-explanatory** — a person who didn't read the surrounding text should understand the visual
4. **Avoid color-only encoding** — use both color AND shape/symbol to encode meaning (accessibility)
5. **Use consistent competitor colors** — assign each competitor a color at the start and use it consistently across all visuals
6. **Show your work** — always document assumptions in scoring or estimation
7. **Prefer tables over paragraphs** for structured comparisons — tables are faster to scan
8. **Date-stamp every visual** — market data changes; undated visuals become misleading
