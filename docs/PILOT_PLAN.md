# FoundrySense — Stage 2 Pilot & Validation Plan (Draft)

Team Code Warriors | Yuva Yodha Energy Tech Hackathon 2026, Challenge 04: Smart Manufacturing

**Status: simulated prototype, not validated on live furnace data.** All figures below marked "modeled" or "simulated" come from synthetic telemetry.

## Scope

Single 1-tonne induction furnace (modeled at 2,400 t/yr, Rs 7.32/kWh, 0.710 kgCO2/kWh) in one Haryana cluster foundry (Faridabad or Yamunanagar-Jagadhri) as Phase 1, before scaling to 3 to 5 units.

## Milestones (all planned)

- **Week 0, installation and commissioning:** designed to minimise downtime; panel access, approvals and safety handled by the plant's licensed electrician. Five Class 0.5S meters and an edge gateway (7-day offline buffer) are commissioned with a 30-minute operator walkthrough.
- **Weeks 1 to 4, silent baseline:** log 1-minute telemetry with no alerts shown. Fit a plant-specific OLS baseline (charge weight, tap temperature spec, lining age, grade) and cross-check segmented heats against manual melt sheets and utility meter readings.
- **Month 2 onward, act and prove:** enable single-action rupee alerts for operators (EN / Hindi); track weekly rupees saved and a monthly Scope 2 ledger.

## Measurement methodology (IPMVP-style, implemented in prototype on synthetic data)

`Verified Saving = E_base(charge, grade, T_spec, lining) - E_actual`

Savings are counted only above the 90% confidence interval, and only when tap temperature stays at or above the metallurgist's spec floor (spec + 10 C) with the reject rate inside the baseline band.

## Proposed success criteria (to confirm with mentor)

- Minimum sample: 120 to 160 heats in the silent baseline and 120 to 160 heats in the act-and-prove window (minimum heat count for a 2.5% saving claim to be confirmed)
- Data uptime: at least 95%, including offline buffer recovery
- Segmentation: at least 95% heat-count match against the manual melt log
- Specific energy reduction: at least 2.5% verified, above model uncertainty (simulated 30-run median: 31.6 kWh/t, about 4.5% on a 697.2 kWh/t synthetic baseline)
- Quality guard: no increase in reject rate; throughput unchanged

## Commercial viability (modeled; savings are simulated)

| Cost category | Range (est.) | Basis |
|---|---|---|
| Five Class 0.5S meters | Rs 64,900 | Written quote TOVN-Q-2627-0080 |
| Split-core CTs, gateway, tablet, enclosure | Rs 40,000 to 55,000 | Estimate pending vendor quotes |
| Cabling, panel work, installation, integration | Rs 40,000 to 60,000 | Estimate; varies by panel layout |
| Contingency and year-1 maintenance | Rs 15,000 to 25,000 | Estimate |
| **Total one-time** | **about Rs 1.60 L to 2.05 L** | Plus Rs 2,500/month subscription |

Payback (2,400 t/yr, Rs 7.32/kWh, simulated central saving of Rs 5.55 L/yr):

- 60% year-1 realisation (about Rs 3.03 L/yr net of subscription): about 6.3 to 8.1 months
- 100% realisation: about 3.7 to 4.7 months
- Plants under 1,200 t/yr (modeled): about 14 to 18 months at 60%, about 7.7 to 9.9 months at 100%

## Draft five-meter allocation (not verified on site)

1. Main incomer
2. Induction furnace feeder
3. Capacitor bank / power-factor feeder (or a second furnace feeder in Phase 2)
4. Cooling water pumps and circulation circuit
5. Fume extraction fan and compressor auxiliaries

## Risk management

| Risk | Failure mode | Mitigation |
|---|---|---|
| Data reliability | Wi-Fi/4G drops lose heat records | Gateway buffers 7 days offline and syncs on reconnect; dropout handling stress-tested on synthetic data at 15% loss |
| Meter accuracy | EMI and harmonic noise near the furnace distort readings | True-RMS Class 0.5S meters, split-core CTs, shielded RS-485 cabling, median filtering, sanity checks |
| Gateway integration | Legacy panels or mismatched register maps | Licensed electrician for panel access; standard Modbus RTU/TCP to MQTT; no ERP replacement |
| Furnace variability | Scrap grade, lining wear and ambient swings skew savings | 4-week silent baseline adjusts for charge, T_spec, lining age and grade; 90% confidence interval per heat |
| Quality and adoption | Operators over-cool metal or ignore complex alerts | Editable tap-temperature floor plus reject-rate guard; bilingual UI with one rupee-framed action per alert |