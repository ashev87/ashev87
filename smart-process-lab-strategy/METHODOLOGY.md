# Methodology, Data Confidence & How to Use This Knowledge Base

**Client:** Smart Process Lab (smartprocesslab.de) — solo technical AI & automation consultancy, Germany
**Engagement question:** *What should Smart Process Lab become known for over the next 3 years?*
**Prepared:** 2026-06-30
**Analyst frame:** Strategy (McKinsey/Bain/BCG lens) + SEO (Ahrefs lens) + AI market analysis

---

## 1. What this is

This is **not** a static 150-page PDF. It is a **living knowledge base** — Markdown analysis plus CSV databases you can sort, filter, update, and feed into AI tools. The strategic conclusion is in `report/00_executive_summary.md` and `report/01_final_recommendation.md`; everything else is the evidence and the operating plan behind it.

## 2. Honest statement of data sources and limits

Read this before trusting any number.

| Data type | How it was obtained | Confidence | How to treat it |
|---|---|---|---|
| **Market sizes & CAGRs** (Phase 1) | Real web research, June 2026. Figures from Grand View Research, MarketsandMarkets, Fortune Business Insights, Precedence, Mordor, IDC, Statista, Bitkom, BCC Research. **Each figure carries a source URL.** | Medium–High | Real, citeable. Where firms disagree, ranges are shown. Note: most research-firm pages block automated fetch (HTTP 403), so figures come from those firms' search-indexed summaries/press releases, not line-by-line page reads. Re-verify load-bearing decimals against paid reports. |
| **Competitor identities** (Phase 2) | Real web research — real, named companies with real URLs. | Medium | Names/URLs are real. Employee counts, revenue, traffic, DA are **labeled estimates** unless a source is cited — I do **not** have live Ahrefs/Similarweb/Crunchbase access in this environment. |
| **Keyword volumes / KD / CPC** (Phase 3) | **Expert-modeled estimates**, not tool data. No live Ahrefs/SEMrush API was available. | Estimate only | Use the *relative* rankings and clusters, not absolute numbers. Re-run through a real tool before budgeting. Every row is flagged `EST`. |
| **Revenue model** (Phase 4) | Modeled from cited day-rate/project-value research + standard funnel assumptions. | Modeled | Scenario math. Inputs are explicit so you can change them. |
| **Website audit** (Phase 7) | ⚠️ **The live site smartprocesslab.de was BLOCKED by this environment's egress proxy (HTTP 403 policy denial).** The audit is reconstructed from the service list you provided and SEO best practice, not a live crawl. | Limited | Re-run the audit yourself or paste the page HTML/copy and I will redo it against the real site. |
| **Strategy, scoring, positioning, roadmap** (Phases 5–6, 8–10) | Analyst judgement applied to the above. | Judgement | This is the actual consulting product. Argued from the evidence; disagree where your ground truth differs. |

**Integrity rule applied throughout:** where a real figure could not be found, the text says *"no reliable figure found"* rather than inventing one. Modeled/estimated numbers are explicitly labeled `EST` or "modeled." Nothing fabricated is presented as sourced fact.

## 3. Scoring framework

Markets (Phase 1) and niches (Phase 5) are scored 1–10 per dimension. Because the mandate is **profitable high-ticket consulting — not traffic** — the *Overall Attractiveness* score is a **weighted** composite, not a simple average:

| Dimension | Weight | Why |
|---|---|---|
| Avg project value / pricing power | 20% | One €40k project > 100k visitors. This is the objective. |
| Founder fit / credibility | 18% | A solo expert wins on depth, not breadth. |
| Long-term defensibility | 15% | Avoid races to the bottom and AI-commoditised work. |
| Buyer quality (enterprise/Mittelstand budget) | 12% | Who pays decides everything. |
| AI-disruption resilience | 10% | Don't specialise in what AI will commoditise. |
| Competition (low = good) | 10% | Blue ocean beats red ocean for a solo. |
| Market growth | 8% | Tailwind matters but isn't decisive. |
| Search demand (commercial) | 4% | Lead flow, but lowest weight by mandate. |
| Ease of entry | 3% | Tactical, not strategic. |

Scores and the weighted composite are in `data/market_scores.csv`.

## 4. File map

```
smart-process-lab-strategy/
├── README.md                      ← start here; index + how to use
├── METHODOLOGY.md                 ← this file
├── report/
│   ├── 00_executive_summary.md    ← one page: the answer
│   ├── 01_final_recommendation.md ← the decision, defended
│   ├── 02_market_landscape.md     ← Phase 1: 22 markets scored
│   ├── 03_competitive_intelligence.md ← Phase 2
│   ├── 04_keyword_universe.md     ← Phase 3 narrative (data in CSV)
│   ├── 05_revenue_analysis.md     ← Phase 4
│   ├── 06_blue_ocean.md           ← Phase 5
│   ├── 07_founder_fit.md          ← Phase 6
│   ├── 08_website_audit.md        ← Phase 7
│   ├── 09_positioning.md          ← Phase 8
│   ├── 10_content_strategy.md     ← Phase 9
│   └── 11_execution_roadmap.md    ← Phase 10 (90/180/365)
├── data/
│   ├── market_scores.csv          ← all markets, all dimensions, weighted
│   ├── keywords.csv               ← keyword universe (EST metrics)
│   ├── competitors.csv            ← named competitors
│   ├── backlink_opportunities.csv ← link/authority targets
│   └── content_calendar.csv       ← 12-month publishing plan
└── research/
    └── market_data_sourced.md     ← raw cited market research (evidence)
```

## 5. How to keep it alive

1. Replace `EST` keyword metrics with a real Ahrefs/SEMrush export (same columns) → re-rank clusters.
2. Enrich `competitors.csv` with Similarweb/Ahrefs traffic + DA → re-sort by threat.
3. After the website becomes reachable, re-run Phase 7 against live copy.
4. Treat `content_calendar.csv` as a backlog; move rows to "done" and add new ones.
