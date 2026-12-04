# Field Validation, Vendor Outreach & Team Logistics — FoundrySense

## 1. External Industry Benchmarks (Published Literature)
- **Patange & Khond (2013)** (*European Scientific Journal*, August 2013, vol. 9, no. 24): Audited induction melting furnaces, including two SG-iron furnaces:
  - **Furnace #1** (two 1,000 kg crucibles): **674 kWh/t** (Table 3)
  - **Furnace #2** (crucibles of 500 kg, 500 kg, and 1,000 kg): **777 kWh/t** (Table 3)
  - Key findings reported in the paper: Melting accounts for ~59% of total foundry plant energy, and energy represents 15–20% of manufacturing cost, with operational losses linked to pour-to-pour cycle times 25–40% over standard, power variation, and sample-analysis delays.
- **Arjunwadkar et al. (2015)** (*Foundry Management and Technology*, vol. 143, no. 3, March 2015): Reported Specific Energy Consumption (SEC) from one foundry of **683 kWh/t** (3-day average) and **660 kWh/t** (monthly average).
- **Literature Alignment:** Published studies we cite report **660–777 kWh/t** across measured furnaces, and our simulated 1-tonne furnace baseline of **697.2 kWh/t** falls within that range.

---

## 2. Live Foundry Supervisor Validation Log
- **Status:** Not yet validated on a live furnace.
- **Planned Supervisor Interview Questions (for Phase 1 Field Pilot Intake):**
  1. Typical holding/idle time between melt-ready and tap?
  2. How is tap temperature measured, and what is the typical overshoot?
  3. Is furnace-level power metered today (separate from the plant-wide utility bill)?
  4. What evidence would make you trust a reported kWh/t savings number?
  5. Would you pilot a no-risk 4-week silent baseline?
- **Field Notes:** Not yet validated on a live furnace. Baseline throughput (2,400 t/yr), industrial electricity tariff (₹7.32/kWh), and energy savings (31.6 kWh/t median across 30 simulation runs) are simulated/modeled assumptions awaiting a 4-week silent baseline pilot on a furnace (no pilot partner confirmed yet).

---

## 3. Hardware Vendor Outreach Log (5-Channel Pilot Metering)
*Note: Outreach conducted strictly for budgetary proposal sizing and technical compatibility verification; no hardware purchased.*

| Vendor | Location | Contact & Channel Used | Date Sent | Reply Date | Quoted Price (5-Ch Total) | Status & Pricing Note |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Tech OVN Private Limited** | Gurugram, Haryana | Vendor sales contact (Email) | Nov 28, 2026 | Nov 28, 2026 | **₹64,900** incl. 18% GST (₹55,000 pre-GST; 5 × Titan 3-phase Class 0.5S meters @ ₹11,000/unit with built-in Wi-Fi, Ethernet & RS485; Quote `TOVN-Q-2627-0080`, valid until Dec 13, 2026) | **quote received** (metering + built-in Wi-Fi/Ethernet/RS485 connectivity) |
| **Visiontek (Linkwell Telesystems)** | Hyderabad | Vendor sales contact (Email) | Nov 28, 2026 | — | — | **sent** — estimates pending vendor quotes |
| **Elmeasure India** | Bengaluru | Vendor sales contact (Email) | Nov 28, 2026 | — | — | **sent** — estimates pending vendor quotes |

### Verified Technical Fit (Tech OVN Titan 3-Phase DIN Rail Meter — Brochure & Vendor Reply)
- **Metrology & Ratings:** Active Class 0.5S (IEC 62053), 48–500 V AC, 100/200/400/800 A current range, harmonic measurement up to the 31st order per phase, and configurable 1–60 min load profile logging
- **Built-In Connectivity:** Wi-Fi, Ethernet, and RS485 supporting Modbus RTU/TCP and MQTT natively
- **Vendor Follow-Up Note (Nov 28, 2026):** Vendor marketing contact at Tech OVN confirmed 31st-order harmonic and CT support, requesting the target CT ratio; split-core CT pricing remains marked as estimates pending vendor quotes

### Pilot Capex & Opex Breakdown (1-Tonne Induction Furnace)
*Note: Core 5-channel metering and Wi-Fi/Ethernet/RS485 connectivity are backed by written quote `TOVN-Q-2627-0080` (₹64,900 incl. GST); remaining balance-of-system items are estimates pending vendor quotes within the modeled ₹1.60 L capex envelope.*

| Component | Amount (₹) | Basis / Status |
| :--- | :---: | :--- |
| 5 × Tech OVN Titan 3-Phase Class 0.5S Energy Meters (built-in Wi-Fi/Ethernet/RS485) | ₹64,900 | **Written quote received** (`TOVN-Q-2627-0080`, incl. 18% GST) |
| Split-Core CTs (5-channel set) & Optional 4G Cellular Backhaul | ₹15,100 | Estimates pending vendor quotes |
| Shop-Floor Operator Tablet, Rugged Mount & IP65 Surge-Protected Enclosure | ₹30,000 | Estimates pending vendor quotes |
| EMI-Shielded Armored Cabling, Conduit & Installation/Commissioning | ₹35,000 | Estimates pending vendor quotes |
| Spares & Commissioning Contingency | ₹15,000 | Estimates pending vendor quotes |
| **Total Modeled One-Time Capex** | **₹1,60,000 (₹1.60 L)** | **Partial written quote (₹64,900) + remaining estimates pending vendor quotes** |
| **Recurring Monthly Opex** | **₹2,500/month** | Cloud telemetry, bilingual alerts, IPMVP M&V ledger & Scope 2 reporting |

---

## 4. Team Roles & Schneider Electric Talent Community Status
*Registration link: `https://careers.se.com/event-5999/talentcommunity/form?lang=en-US`*

| Team Member | Slide 12 Role Title | Talent Community Status |
| :--- | :--- | :--- |
| **Shivam Saini (Member 1 — Team Lead)** | Team Lead — Prototype Architecture, System Architecture Diagram, Telemetry M&V Dashboard & Demo | Registered |
| **Simranjit (Member 2)** | Field Validation, Vendor Outreach, IPMVP & Submission Documentation | Registered |
| **Muskan Singh (Member 3)** | Slide Deck & Submission Packaging | Registered |

---

## 5. Submission Portal & Schedule
- **YouNoodle submission deadline:** Before 7 December, 2026, 23:59 IST (per email notice)
- **Team Internal Lock & Incognito Audit:** Dec 6, 2026