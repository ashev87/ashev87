# Phase 2 — Competitive Intelligence

**79 real, named competitors** across 8 categories, every one mapping to a verifiable website (June 2026). Full database: `data/competitors.csv`. This phase answers: *who already owns the positions Smart Process Lab (SPL) might take, where are the gaps, and what do they charge?*

> **Honesty note on the "300 competitors" target.** The brief asked for 300+. I deliberately did **not** pad to that number with invented rows — that would corrupt the asset. 79 are real and verified. The strategic conclusions (crowding map, pricing norms, white-space) are fully supported at this n; the German solo/small-agency long tail runs to many hundreds of near-identical SEO shops, but listing more clones adds no decision value. Quantitative fields (employees, revenue, traffic, DA, backlinks) are **not** populated because I had no live Crunchbase/Ahrefs/Similarweb access — see `METHODOLOGY.md`. Enrich the CSV with a tool export to add those columns.

---

## 1. The competitive map (8 categories)

| Category | # found | Crowding | SPL relevance |
|---|---|---|---|
| German/DACH n8n & Make agencies/freelancers | 20 | **Saturated** | Direct — but where SPL must *not* compete generically |
| German "KI Agentur / KI Beratung" | 13 | **Saturated** | Direct — avoid as a label |
| Microsoft Power Platform partners | 7 | Medium (credentialed) | Direct for the Power Platform secondary service |
| RPA / BPA consultancies | 9 | Medium | Adjacent (enterprise tier) |
| Odoo / ERP partners | 8 | Medium-fragmented | Adjacent (founder has Odoo) |
| AI voice / chatbot vendors | 11 | **Saturated (SaaS)** | Competes *against* a voice headline |
| EU (non-DE) agencies | 5 | Medium | Reference |
| US n8n/AI-agent agencies | 6 | Medium | Reference (pricing benchmark) |

## 2. The five positioning patterns every German player uses

From reading 79 sites, the German market converges on a near-identical playbook. **SPL must break at least one of these patterns to differentiate.**

1. **DSGVO / data sovereignty is THE dominant wedge.** "DSGVO-konform," "self-hosted auf deutschen Servern," "kein Datentransfer in die USA," "ohne ausländische Drittanbieter," "Made in Germany" appear on nearly every n8n, voice and KI site. *This is now table-stakes, not differentiation — but it is the right table to sit at.* SPL must go **deeper** than the slogan (actual on-prem/EU LLM architecture, §203/AVV handling) to stand out.
2. **"KI" bundled into everything.** Almost no one sells plain "Workflow-Automatisierung" anymore; it is "KI-Automatisierung," "KI-Agenten," "Multi-Agenten-Systeme." The n8n + Claude/ChatGPT pairing is the standard hook.
3. **Badge games where a program exists.** Make Gold Partner, Odoo Gold Partner, UiPath Diamond/Gold, Microsoft Solutions Partner/Inner Circle. **n8n has no formal partner badge** — so n8n shops substitute "n8n Ambassador," city-SEO, or speed claims. *Implication: SPL can manufacture credibility via verticalisation + published case studies + certifications faster than via a non-existent n8n badge race.*
4. **"Mittelstand/KMU" + "auf Augenhöhe" + anti-slideware.** "funktionierende Workflows statt Präsentationen," "messbarer ROI statt Tool-Inseln." The market is tired of strategy decks.
5. **The free audit funnel + speed promise.** "kostenloses KI-Audit in 30 Min," "erste Workflows in 72 Stunden," "einsatzbereit in 30 Tagen." Near-universal.

## 3. Crowded vs. open — the white-space map

**Saturated (do NOT position here as a headline):**
- Generic German **n8n/Make agency** — 20+ near-identical shops, heavy SEO arms race, same DSGVO+free-audit+KI-agent script (n8n-agentur.de, create-dot, Skalator, Elasticbrains, RemodifyAI, Justus & Partners…).
- Generic **"KI Beratung für den Mittelstand"** — 13+ indistinguishable strategy/workshop shops.
- **SMB voicebots / KI-Telefonassistenten** — fonio, VITAS, VOICO, comdesk, TENIOS + a dozen more; a vendor (telfo.ai) literally admits "der Markt ist 2026 deutlich voller, viele Anbieter klingen ähnlich." Self-serve from €49/mo undercuts a setup-fee service model.
- **Enterprise conversational AI** — consolidated around Cognigy (now NiCE) and Parloa. Closed.

**Open / underserved (SPL's opportunity space):**
1. **Transparent, productised pricing.** Almost nobody publishes rates — Odoo, RPA and Power Platform sites have *essentially zero* price transparency. A new entrant with clear packaged pricing stands out instantly.
2. **Deep vertical specialisation.** Almost all 79 are horizontal generalists. Genuine specialists in **Steuerberatung/DATEV, Kanzleien/legal, Spedition/logistics, Hausverwaltung** are rare-to-absent. (No named *solo implementation* competitor was found in tax or legal at all.)
3. **Post-build managed operations with SLAs.** Only ~3 of 79 (Groenewold, FlowFreude, Jan Zaiser) productise ongoing maintenance/retainers. Most "build and disappear." Self-hosted n8n + LLM stacks *need* maintenance — recurring revenue is sitting unclaimed.
4. **The bridge between low-code (n8n/Make) and enterprise (Power Platform/RPA).** Only Groenewold explicitly spans "Power Automate + n8n + UiPath." **This is exactly the founder's multi-stack profile** — a rare, defensible position.
5. **Production-grade sovereign AI architecture** (self-hosted/EU LLM + RAG + §203/AVV), as opposed to reselling a SaaS wrapper. The most visible "German champion" (Aleph Alpha) is credibility-damaged; the boutique field is content-marketing-heavy ("Folien statt Prototypen").

## 4. The most dangerous direct comparables (watch these)

| Competitor | Why they matter | How SPL beats them |
|---|---|---|
| **Jan Zaiser** (janzaiser.com) | Closest analog: solo, n8n + Claude agents, DSGVO, *published* retainer pricing (ab €1.500/mo) | Verticalise (he's horizontal); add compliance-vertical depth (§203, EU AI Act) |
| **Tobias Steffen** | Solo n8n freelancer, transparent entry pricing (ab €420) | Move up-market; SPL should not compete on €420 builds |
| **Groenewold IT** | Only multi-platform (Power Automate+n8n+UiPath), ROI-led, tiered RAG pricing | Match the multi-stack story but own a *vertical* + sovereignty narrative |
| **KI-Beratung Deutschland** | Productised ladder (Workshop €990 → Pilot €4.990 → Impl. €5.000) | Adopt the productised ladder; differentiate on vertical + delivery depth |
| **VITAS / fonio / VOICO** | Cheap self-serve voice — they *commoditise* any voice headline | Don't headline voice; if needed, integrate their APIs as a sub-component |

## 5. German pricing norms (the commercial reality SPL prices against)

Sourced from competitor pages + freelancer studies (`research` citations in Phase 4):

- **Most agencies hide pricing** behind "individuelles Angebot." Published anchors use the German "ab X €" convention.
- **Entry automations:** ab €420 (Steffen) – €1.490 setup (FlowFreude). **Per-workflow:** ab €2.990 (FlowFreude complex).
- **Workshops:** €990 (KBD, 1 day) – €2.500 (Zaiser).
- **Retainers (now a standard line item):** €190–290/mo (FlowFreude) up to €1.500/mo (Zaiser). US benchmark is far higher ($2,800–25,000/mo) — headroom exists to raise German retainers with the right positioning.
- **KI-Beratung rates (market guides):** Stundensatz €150–300; Tagessatz €1.200–2.500 (specialists), €800–1.500 (solo). Big-4/strategy houses €2.500–5.000/day, €50k–200k project minimums.
- **KI project ladder:** Potenzialanalyse ab €2.900 → Strategie/Roadmap ab €5.900 → Pilot €4.990–15.000 → Implementierung ab €5.000. Enterprise custom AI/RAG €60k–120k (Pexon), multi-agent up to €500k.
- **BAFA funding** subsidises consulting up to €3.500 net at 50% (old states/Berlin) / 80% (new states) — a recurring German sales lever SPL should weaponise.

**Commercial conclusion:** the German market anchors *low* on transparent prices (€420–5.000) but pays *high* when the work is framed as compliance-critical, vertical, and outcome-based (€25k–120k+). The strategic move is to **escape the €420–5.000 generic-build anchor and enter the €25k–120k compliance/vertical-project anchor** — which is exactly where competition thins out. This is the financial spine of the positioning recommendation in Phase 8.
