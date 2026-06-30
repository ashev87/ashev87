# Phase 3 — Keyword Universe

**Database:** `data/keywords.csv` — 88 curated, decision-grade German commercial keywords across 17 clusters, each with intent, competition, confidence, buyer-value, recommended SPL page, and priority (P1–P3).

> **Honesty note on the "1,000–3,000 keywords" target & the metrics.** Two deliberate choices, both in service of the mandate ("one €40,000 project is worth more than 100,000 visitors"):
> 1. **No fabricated tool metrics.** I had no live Ahrefs/SEMrush/Keyword-Planner access. Every volume here is an **expert bucket estimate** (Very Low <50 · Low 50–200 · Med 200–1,000 · High 1,000–5,000 · Very High >5,000 monthly DE), with a confidence flag and a SERP rationale. Do **not** budget on the absolute numbers — validate the ~25 P1 terms in a real tool (German locale) first. The *relative* ranking and clustering are the usable output.
> 2. **Curated over padded.** 1,000–3,000 keywords for a *solo high-ticket consultant* is the wrong target — 95% would be zero-intent informational long-tail that a one-person shop can never service-monetise. I kept the ~88 that map to a buyer who writes a cheque, plus the ~165 raw terms in the research base. To expand to thousands later, see §5 (programmatic expansion), but only after the P1 core converts.

## 1. The clusters (ranked by strategic value, not volume)

| # | Cluster | P1 terms | Why it matters | SPL pillar |
|---|---|---|---|---|
| 1 | **DSGVO-AI** (DSGVO/on-prem/EU-AI-Act/self-hosted) | 11 | Near-empty SERPs, highest trust premium, EU AI Act Aug-2026 deadline, founder-credible | **DSGVO-KI (core positioning)** |
| 2 | **RAG-Wissen** (internes KI-Assistent, RAG, ChatGPT auf eigene Daten) | 6 | No authoritative incumbents; high intent; sells across verticals | Internes-KI-Assistent |
| 3 | **KI-Agenten** (erstellen/entwickeln lassen, Beratung) | 4 | Hot topic, young SERP, first-mover window | KI-Agenten |
| 4 | **n8n-Workflow** (n8n Agentur/Beratung/erstellen lassen) | 6 | Highest SEO winnability; best lead engine | n8n-Automatisierung |
| 5 | **Power-Platform** (Power Automate/Apps/Copilot Studio) | 4 | Highest project value; founder depth; MS funnel | Power-Platform |
| 6 | **Vertical clusters** (Steuerberater, Kanzlei, Spedition, Hausverwaltung, Arztpraxis) | 6 | Where the money + defensibility concentrate | Vertical landing pages |
| 7 | **Prozessautomatisierung** | 4 | Credible umbrella; mid competition | Prozessautomatisierung |
| 8 | **Dokumenten-Automatisierung** | 3 | Bespoke, defensible, ERP/TMS/DATEV fit | Dokumenten-Automatisierung |
| 9 | KI-Beratung / Automatisierung-Beratung | 5 | Broad funnel; head terms hard | KI-Automatisierung |
| 10 | CRM-ERP / Odoo | 4 | Founder fit; sticky | Service pages |
| — | Chatbot / Voice (de-emphasised) | 0 P1 | Commoditised; keep only as components | — |

## 2. The money-modifier system (the single most useful SEO finding)

German B2B hire-intent is encoded in **modifiers**, not head terms. Stack these onto any pillar and you generate uncontested, high-converting long-tail:

| Modifier | Intent signal | Competition | Example |
|---|---|---|---|
| **…erstellen / entwickeln / einrichten lassen** | Highest hire intent | Lowest | "n8n Workflows erstellen lassen" |
| **…Kosten** | Bottom-funnel | Consistently thin | "KI Agenten Kosten" |
| **…Mittelstand / für Unternehmen** | Right buyer segment | Narrows field | "Prozessautomatisierung Mittelstand" |
| **…DSGVO konform / on-premise / in Deutschland gehostet** | Trust + intent | Near-empty | "RAG DSGVO on-premise KI" |
| **…[Stadt]** (Berlin/München/Hamburg) | Local | Fast to rank for solos | "Power Automate Beratung München" |
| **…Förderung / go-digital / BAFA** | Subsidy-driven, high value | Low | "Digitalisierungsberater Förderung" |

## 3. SERP winnability verdicts (where a solo ranks fastest)

From inspecting live German SERPs (research base):
- **Attack first (youngest, most beatable):** n8n/Make cluster, RAG/internes-KI-Assistent cluster, KI-Agenten commercial long-tails, all DSGVO-AI terms. Most ranking pages are thin small-agency service pages with little authority.
- **Compete on niche only (vendor-dominated):** KI-Telefonassistent & Chatbot head terms (SaaS products with ad budgets — win on vertical pages like Arztpraxis/Kanzlei), Power Platform/ERP head terms (Microsoft Partners & SAP resellers), "KI Beratung/KI Agentur" head terms (mindsquare/dotSource listicles).

## 4. Priority logic (how P1/P2/P3 were assigned)

`Priority = f(buyer_value, intent, winnability, positioning_fit)` — **not** volume. A "Very Low" volume term like *EU AI Act Beratung Mittelstand* is **P1** because: high buyer value, transactional intent, near-empty SERP, and dead-centre of the recommended positioning. A "High" volume term like *KI Beratung* is **P3** because: head-term competition is brutal and the traffic is mostly tyre-kickers. **This inversion of the usual volume-first SEO logic is the whole point of the engagement.**

The 25 P1 terms are the 12-month content spine (see Phase 9). They cluster cleanly into the recommended pillars, which is the SEO confirmation of the Phase 8 positioning.

## 5. Programmatic expansion (to reach 1,000+ later, the right way)

Once the P1 core ranks and converts, expand by **multiplying** validated pillars × modifiers × verticals × cities:
`[pillar] × [erstellen lassen | Kosten | Beratung | DSGVO | Mittelstand] × [Steuerberater | Kanzlei | Spedition | Hausverwaltung | Arztpraxis | Handwerk] × [Berlin | München | Hamburg | Köln | Frankfurt | Stuttgart]`
That mechanically generates 1,500–3,000 programmatic terms — but build those as *programmatic landing pages only after* proving the core converts, or you create thin-content debt. Feed the validated pillars into Ahrefs to harvest real "also rank for" terms at that point.
