# RISA Labs Growth APM Assignment — Mumbai Attendee Growth Command Center

**Candidate:** Khyati Singh  
**Challenge:** Challenge A — Attendee Growth (Tier 1 City: Mumbai)  
**Live Product Demo:** https://khyatisavage.github.io/RISA_Assignment/  
**Repository:** https://github.com/KhyatiSavage/RISA_Assignment  

To open the chatbot webpage, download the 'index.html' file. Then open the file in chrome or safari.

---

## 1. Research

- **City Selection (Mumbai):** Dense suburban and island college clusters connected by local rail and metro corridors minimize student commute friction and enable group travel, driving stronger peer-referral conversion and higher gate show-up rates than dispersed cities.
- **Audience Segmentation & Sizing:**
  - **Tier 1 — Local College Clubs & Societies (~1.9L pool):** Highest show-up probability due to low travel friction and group attendance momentum.
  - **Tier 2 — Ambassador & Peer-Referred Network (~30K reach):** Warm peer trust converts significantly better from registration to confirmed check-in than cold ads.
  - **Tier 3 — Outstation & General Youth (~50K+ broad reach):** Explicitly capped due to travel drop-off and higher marginal CAC per verified visitor.
- **Operational Constraint:** Day 1 peak-hour gate scanner throughput (11 AM–2 PM) and hall capacity require staggered check-in slots and fast-track crew lanes.

---

## 2. Assumptions

- **Sourced Baseline vs. Forward Projections:** All baseline figures (`2,090` verified attendees, `₹2.74L` spend, `₹131` blended CAC, `C02` taking `₹93K` / `34%` of spend) are observed facts from the provided dataset. Forward lift estimates are explicit strategy assumptions.
- **Club-to-Crew Lift:** 5+ member club bundles with fast-track entry reduce confirmed-to-verified no-shows compared to solo cold registrations.
- **Show-Up & Waitlist Engine:** T-48h WhatsApp pass-lock reminders + instant waitlist backfill lift show-up rates by `+7 pts` over a 15% holdout control at `₹55–₹85` marginal CAC.
- **Stretch Budget:** The Stretch Case (`2,950` verified attendees) assumes `₹3.00L` core budget plus `₹45K` sponsor co-funded activation, with slight show-up dilution (`78.9%`) at higher top-of-funnel scale.
- **What-If Reallocation Math:** Budget-shift simulations in the Copilot assume constant marginal CAC and zero audience overlap; these caveats are explicitly surfaced when users ask follow-up questions.

---

## 3. Detailed Calculations

### Funnel Model Comparison

| Scenario | Eff. Reach | LP Sessions | Reg Starts (`% of LP`) | Registrations (`% of Starts`) | Confirmed (`% of Regs`) | Verified Attendees (`Show-Up %`) | Spend / Blended CAC |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Dataset Baseline (Observed)** | 8,64,097\* | 24,645 | 5,548 (`22.5%`) | 2,840 (`51.2%`) | 2,540 (`89.4%`) | **2,090** (`82.3%`) | `₹2.74L` / `₹131` |
| **Base Target (Modelled)** | 6,20,000 | 28,000 | 6,400 (`22.9%`) | 3,250 (`50.8%`) | 2,925 (`90.0%`) | **2,450** (`83.8%`) | `₹2.95L` / `₹120` |
| **Stretch Target (+Sponsor Push)** | 8,50,000 | 36,000 | 8,100 (`22.5%`) | 4,100 (`50.6%`) | 3,740 (`91.2%`) | **2,950** (`78.9%`) | `₹3.45L`\*\* / `₹117` |

*\*Dataset reach is summed across 7 campaigns (platform counts, not deduplicated individuals).*  
*\*\*Stretch assumes `₹3.00L` core budget + `₹45K` sponsor co-funded activation.*

### Core Formulas Implemented Live in the Dashboard
- **Blended / Channel CAC:** `Total Spend / Verified Attendees`
- **Show-Up Rate:** `(Verified Attendees / Confirmed Passes) × 100`
- **Start-to-Registration Rate:** `(Registrations / Registration Starts) × 100`
- **What-If Net Attendee Impact:** `(Shift Amount / Target Channel CAC) − (Shift Amount / Source Channel CAC)`
  - *Example (`₹30,000` from `C02` @ `₹248` CAC → `C01` @ `₹74` CAC):* `+404` gross gain − `121` lost = **`+283` net verified attendees** at zero extra budget.

---

## 4. Data Sources

- **Provided Historical Dataset:** `Attendee Dataset.xlsx` (included in this repository and Google Drive folder for direct testing via the dashboard's **Import Dataset** feature).
- **Pre-Loaded Baseline:** 7-campaign Mumbai baseline matching Slide 1 (`C01`–`C07`: `24,645` LP sessions → `2,090` verified attendees on `₹2.74L` spend).
- **Live User Edits:** Any inline edits to campaign spend/metrics, newly added campaigns, or uploaded `.xlsx`/`.csv` files immediately recalculate all KPIs, guardrails, and Copilot responses.

---

## 5. Prioritization Framework (`ICE-C`)

Initiatives were ranked using **ICE-C** (*Impact × Confidence × Ease*, constraint-adjusted for the `₹2.95L` core spend target and 8-week execution window):

| Rank | Bet / Initiative | Decision | Budget | Est. Lift (Base / Stretch) | ICE-C Score | Scale / Stop Threshold |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| **#1** | **Club-to-Crew Group Passes** | Double Down | `₹45,000` | `+520` / `+680` | **9.0 / 10** | Scale: `≥65%` fill & `≥75%` show-up \| Stop: `<40%` at Day 14 |
| **#2** | **Show-Up & Waitlist Engine** | Double Down | `₹20,000` | `+360` / `+450` | **8.6 / 10** | Scale: `≥82%` show-up \| Stop: `<72%` or `>3%` opt-out |
| **#3** | **Ambassador & Creator Sprint** | Selective Bet | `₹85,000` | `+410` / `+510` | **7.8 / 10** | Scale: `≥25` ver/rep & `CAC ≤₹110` \| Stop: `<5` at Day 10 |
| **#4** | **High-Intent Search & Form Fix** | Keep Lean | `₹50,000` | `+210` / `+260` | **7.1 / 10** | Scale: `≥55%` Start→Reg & `CAC ≤₹125` \| Stop: `<35%` or `CAC >₹180` |
| **#5** | **Cold Paid Social Expansion** | Cap / Deprioritize | `₹95,000` cap | `+110` / `+140` | **5.2 / 10** | Scale: `CAC ≤₹130` \| Stop: `CAC >₹190` after `₹25K` spend |

- **Explicitly Rejected:** Outstation transit/billboard ads and untargeted mega-giveaways (high upfront cash burn, weak attribution, poor verified check-in yield).
- **Overlap Guardrail:** Exclusive college ownership between Club Crew (#1) and Ambassadors (#3) prevents double-counting.

---

## 6. Setup Instructions

### Option A: Open Live Web App (Recommended — 1 Click)
1. Visit **https://khyatisavage.github.io/RISA_Assignment/** in any modern browser.
2. No login, installation, or API key is required.

### Option B: Run Locally from Google Drive / GitHub
1. Download `index.html` to your computer.
2. Double-click `index.html` to open it in Chrome, Safari, or Edge.
3. *(Optional)* Click **Import Dataset (.xlsx/.csv)** in the top bar and upload `Attendee Dataset.xlsx` (the multi-tab scanner automatically detects the campaign metrics sheet).

### Quick Reviewer Tests
1. **What-If & Follow-Up:** Ask *"If we cut C02 spend by ₹30,000 and move it to C01, how many extra attendees could we get?"*, then ask *"What assumption are you making?"*.
2. **Confirm-to-Execute & Persistence:** Click **Approve & Execute** on the proposed reallocation card and refresh the browser—changes persist via `localStorage`.
3. **Changed Data:** Edit any spend or verified count in **Campaigns & Data** and re-query the Copilot to verify live recalculation.
4. **Honest Uncertainty:** Ask *"What is our total sponsorship cash collected so far?"* to verify it flags missing Challenge B data instead of guessing.

---

## 7. Tools Used

- **HTML5 / Vanilla JavaScript:** Single-file application architecture, live funnel/CAC math, Slide 3 guardrail evaluator, state persistence, and custom Growth Analyst Copilot engine.
- **Tailwind CSS (CDN, Free):** Responsive dashboard and chat UI styling.
- **Font Awesome (CDN, Free):** Interface icons.
- **SheetJS (`xlsx`, CDN, Open Source):** Client-side multi-tab Excel and CSV dataset import.
- **GitHub & GitHub Pages (Free Tier):** Version control and static web hosting.

---

## 8. Known Limitations

- **Browser-Local Persistence (`localStorage`):** Edits and tasks persist across refreshes in the same browser, but do not sync across multiple users on different devices (production upgrade path: Supabase Postgres backend).
- **Deterministic Query Grammar:** Because the embedded copilot runs 100% client-side with zero external dependencies for instant reliability, queries phrased far outside campaign metrics, comparisons, guardrails, or what-if reallocations fall back to a live snapshot with suggested query formats.
- **Campaign-Level Granularity:** Funnel conversions are aggregated at the campaign level rather than individual attendee row-level deduplication.
