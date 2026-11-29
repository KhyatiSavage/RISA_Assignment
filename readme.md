# RISA Labs Growth APM Assignment — Mumbai Attendee Growth Command Center

**Candidate:** `Khyati Singh`  
**Challenge:** Challenge A — Attendee Growth (Tier 1 City: **Mumbai**)  
**Live Product Demo:** [https://khyatisavage.github.io/RISA_Assignment/](https://khyatisavage.github.io/RISA_Assignment/)  
**Repository:** [https://github.com/KhyatiSavage/RISA_Assignment](https://github.com/KhyatiSavage/RISA_Assignment)

---

## 1. Executive Summary

This repository contains the working analytics dashboard, campaign execution manager, and embedded Growth Analyst Copilot built to execute a **Mumbai college festival attendee growth strategy**.

- **Baseline (Provided Dataset):** `2,090` verified attendees on `₹2.74L` spend (`₹131` blended CAC).
- **Base Case Target:** **`2,450` verified attendees** within a `₹2.95L` spend (`₹120` blended CAC, inside the `₹3.00L` core budget cap).
- **Stretch Target:** **`2,950` verified attendees** on `₹3.45L` spend (`₹3.00L` core + `₹45K` sponsor co-funded activation, `₹117` blended CAC).

The command center turns the 3-slide growth strategy into a live operational tool where every edit to campaign metrics recalculates funnel conversions, evaluates Slide 3 **Scale / Change / Stop** guardrails, and updates the live data powering the embedded Growth Analyst Copilot.

---

## 2. Why Mumbai & Audience Prioritization

- **Why Mumbai:** Dense suburban and island college clusters connected by local rail and metro corridors minimize student travel friction and enable high-leverage group attendance.
- **Target Tiers:**
  1. **Tier 1 — Local College Clubs & Societies (~1.9L pool):** Highest gate show-up probability due to low commute friction and peer group commitment.
  2. **Tier 2 — Ambassador & Peer-Referred Network (~30K reach):** Warm social proof converts significantly better from registration to confirmed check-in than cold paid media.
  3. **Tier 3 — Outstation & General Youth (~50K+ broad reach):** Explicitly capped due to travel drop-off and high marginal CAC per verified visitor.
- **Operational Constraint:** Day 1 peak-hour gate scanner throughput (11 AM–2 PM) and venue hall capacity require staggered check-in slots and fast-track crew lanes.

---

## 3. Quantitative Funnel Model & Assumptions

### Funnel Math Comparison

| Scenario | Eff. Reach | LP Sessions | Reg Starts (`% of LP`) | Registrations (`% of Starts`) | Confirmed (`% of Regs`) | Verified Attendees (`Show-Up %`) | Spend / Blended CAC |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Dataset Baseline (Observed)** | 8,64,097\* | 24,645 | 5,548 (`22.5%`) | 2,840 (`51.2%`) | 2,540 (`89.4%`) | **2,090** (`82.3%`) | `₹2.74L` / `₹131` |
| **Base Target (Modelled)** | 6,20,000 | 28,000 | 6,400 (`22.9%`) | 3,250 (`50.8%`) | 2,925 (`90.0%`) | **2,450** (`83.8%`) | `₹2.95L` / `₹120` |
| **Stretch Target (+Sponsor Push)** | 8,50,000 | 36,000 | 8,100 (`22.5%`) | 4,100 (`50.6%`) | 3,740 (`91.2%`) | **2,950** (`78.9%`) | `₹3.45L`\*\* / `₹117` |

*\*Dataset reach is summed across 7 campaigns (platform impression/reach counts, not deduplicated individuals).*  
*\*\*Stretch budget assumes `₹3.00L` core budget plus `₹45K` sponsor co-funded activation.*

### Core Formulas Used in the Command Center
- **Blended / Channel CAC:** $$\text{CAC} = \frac{\text{Total Spend}}{\text{Verified Attendees}}$$
- **Show-Up Rate:** $$\text{Show-Up \%} = \frac{\text{Verified Attendees}}{\text{Confirmed Passes}} \times 100$$
- **Start-to-Registration Completion:** $$\text{Start-to-Reg \%} = \frac{\text{Registrations}}{\text{Registration Starts}} \times 100$$

### Sourced Facts vs. Assumptions
- **Observed Facts (from `Attendee Dataset.xlsx`):** 7-campaign baseline (`2,090` verified attendees, `₹2.74L` total spend, `C02` Cold Paid Social consuming `₹93K` / `34%` of spend at high CAC, `C06` High-Intent Search showing strong intent).
- **Explicit Assumptions:**
  - Peer-grouped bundles (5+ club crews) reduce confirmed-to-verified no-show rates vs. solo cold registrations.
  - T-48h WhatsApp pass-lock reminders + instant waitlist backfill can lift show-up rates by `+7 pts` over a 15% holdout control at `₹55–₹85` marginal CAC.
  - Stretch scenario assumes `₹45K` in sponsor co-funded activation and slight show-up dilution (`78.9%`) at higher top-of-funnel scale.

---

## 4. Prioritization Framework (`ICE-C`) & Strategic Bets

Initiatives were scored using **ICE-C** (*Impact $\times$ Confidence $\times$ Ease*, constraint-adjusted for the `₹2.95L` core spend target and 8-week execution window):

| Rank | Bet / Initiative | Decision | Budget | Est. Lift (Base / Stretch) | ICE-C Score | Primary Guardrail (Scale / Stop) |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| **#1** | **Club-to-Crew Group Passes** | Double Down | `₹45,000` | `+520` / `+680` | **9.0 / 10** | Scale: `≥65%` crew fill & `≥75%` show-up \| Stop: `<40%` fill at Day 14 |
| **#2** | **Show-Up & Waitlist Engine** | Double Down | `₹20,000` | `+360` / `+450` | **8.6 / 10** | Scale: `≥82%` show-up \| Stop: `<72%` show-up or `>3%` opt-out |
| **#3** | **Ambassador & Creator Sprint** | Selective Bet | `₹85,000` | `+410` / `+510` | **7.8 / 10** | Scale: `≥25` verified/rep & `CAC ≤₹110` \| Stop: `<5` verified at Day 10 |
| **#4** | **High-Intent Search & Form Fix** | Keep Lean | `₹50,000` | `+210` / `+260` | **7.1 / 10** | Scale: `≥55%` Start→Reg & `CAC ≤₹125` \| Stop: `<35%` or `CAC >₹180` |
| **#5** | **Cold Paid Social Expansion** | Cap / Deprioritize | `₹95,000` cap | `+110` / `+140` | **5.2 / 10** | Scale: `CAC ≤₹130` \| Stop: `CAC >₹190` after `₹25K` spend |

- **Explicitly Rejected Alternatives:** Outstation transit/billboard ads and untargeted mega-giveaways were rejected due to high upfront cash burn, poor attribution, and weak verified check-in conversion within a short student decision cycle.

---

## 5. Product Architecture & Key Features

1. **Live Funnel & Diagnostics (`Overview & Funnel`):** Tracks funnel drop-offs, channel CAC vs. `₹120` Base target, goal trajectory, and automated diagnostic alerts.
2. **Editable Campaign Ledger (`Campaigns & Data`):** Inline editing of LP sessions, reg starts, registrations, confirmed passes, verified attendees, spend, and status. Also supports direct **`.xlsx` / `.csv` dataset upload** (multi-tab auto-scanner via SheetJS) to test with modified or original datasets.
3. **Live Guardrail Monitor (`5 Bets & Guardrails`):** Automatically evaluates each of the 5 strategy bets against Slide 3 **SCALE / CHANGE / STOP** thresholds using live campaign metrics.
4. **Execution Tracker (`Execution Tasks`):** Create, assign, prioritize, and track action items with owners and deadlines.
5. **Embedded Growth Analyst & Copilot:**
   - **Self-Contained Analytical Engine:** Runs 100% client-side with zero external dependencies or API keys required. Reads live application state to perform exact funnel math, single-campaign deep dives, side-by-side comparisons, and dynamic what-if budget reallocations.
   - **Contextual Follow-Up Memory:** Retains the last scenario and campaigns discussed so follow-up questions (e.g., *"What assumption are you making?"*) answer directly in context and separate observed data from assumptions.
   - **Confirm-to-Execute Workflow:** Proposes structured actions (`CREATE_TASK`, `REALLOCATE_BUDGET`, `UPDATE_STATUS`) with an **Approve & Execute** button—never mutating data silently without user confirmation.
   - **Honest Uncertainty:** Explicitly refuses to fabricate answers when asked about fields absent from the dataset (e.g., sponsorship cash, weather, food sales).

---

## 6. Setup, Usage & Testing Guide

### Running the Live App (No Installation Required)
1. Open **[https://khyatisavage.github.io/RISA_Assignment/](https://khyatisavage.github.io/RISA_Assignment/)**.
2. Start querying the **Growth Analyst Copilot** immediately—no login, setup, or keys required.
3. *(Optional)* Click **Import Dataset (.xlsx/.csv)** to upload `Attendee Dataset.xlsx` or any modified test sheet.

### Recommended Reviewer Test Scenarios
1. **Live Data Mutation & Persistence:** Go to **Campaigns & Data**, change `C02` spend or verified attendees, and refresh the browser—verify all KPIs, funnel bars, guardrails, and Copilot answers update and persist.
2. **Dynamic What-If Math & Follow-Up Memory:** Ask *"If we cut C02 spend by ₹30,000 and move it to C01, how many extra attendees could we get?"* → Review the gross/net impact → Follow up with *"What assumption are you making?"* to verify contextual reasoning and separation of observed data vs. assumptions.
3. **End-to-End Insight-to-Action Workflow:** Click **Approve & Execute** on a proposed budget reallocation or task card → Confirm the dashboard KPIs, campaign table, and **Execution Tasks** tab update immediately.
4. **Uncertainty Handling:** Ask *"What is our total sponsorship cash collected so far?"* → Verify the Copilot honestly states that Challenge B sponsorship data is not present in the loaded attendee dataset.

---

## 7. Tools Used, Attribution & Known Limitations

### Tech Stack & Plans
- **Frontend:** Single-file HTML5 / Vanilla JavaScript + **Tailwind CSS** (CDN, Free) + **Font Awesome** (CDN, Free).
- **Spreadsheet Parsing:** **SheetJS (`xlsx`)** (CDN, Open Source).
- **Copilot Layer:** Custom-built JavaScript analytical engine, natural-language intent parser, what-if budget simulator, and contextual conversation memory.
- **Hosting & Version Control:** **GitHub** & **GitHub Pages** (Free Tier).
- **What Was Built & Verified:** All funnel calculations, guardrail evaluation logic, state persistence, multi-tab Excel column mapping, and Copilot query/action-execution workflows were custom-built and verified against the 7-campaign Mumbai baseline.

### Known Limitations
- **Client-Side Persistence (`localStorage`):** Edits persist across page reloads within the same browser, but are not synced across multiple concurrent team members (production upgrade path: Supabase Postgres backend).
- **Deterministic Query Grammar:** Because the embedded copilot runs 100% client-side with zero external service dependencies for instant reliability, queries phrased far outside campaign metrics, comparisons, guardrails, or what-if reallocations fall back to a live snapshot with suggested query formats.
- **Campaign-Level Aggregation:** Funnel math operates at the campaign summary level rather than individual attendee row-level deduplication.
