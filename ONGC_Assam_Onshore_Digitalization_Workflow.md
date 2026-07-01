# Digitalization Workflow for ONGC Assam Onshore Field
## A Digital Backbone for Well Production Operations & Production Optimization

> Framework adapted from the AVEVA "digital backbone" concept (J. McMullen, *Gas Processing & LNG*, Q2 2026),
> re-engineered specifically for **ONGC's Assam Asset (onshore, Upper Assam)**.
> Core flow: **Capture → Structure → Context → Insight → Visualize → Simulate → Act/Optimize**

---

## 1. The Assam Onshore Context (why this field is different)

ONGC's **Assam Asset** (HQ Nazira) operates mature onshore fields in the Upper Assam basin —
**Lakwa, Lakhmani, Geleki, Rudrasagar, Sivasagar, Gelekey, Borholla, Jorajan, Demulgaon and Nazira** —
producing from Tipam, Barail and Sylhet formations. The digitalization design must respect these
field-specific realities:

| Assam-specific challenge | Implication for the digital workflow |
|---|---|
| **Highly waxy / paraffinic crude** (high pour point ~30–50°C) | Wax deposition & pour-point management is a *first-class* optimization use case (heating, PPD chemical dosing, flowline pigging). |
| **Difficult terrain** — tea gardens, forests, scattered wells, Brahmaputra floodplain | Remote surveillance to cut site visits; flood/monsoon-resilient edge & power. |
| **Monsoon flooding & waterlogging** | Ruggedized, elevated instrumentation; store-and-forward edge buffering when links drop. |
| **Patchy connectivity in remote wells** | VSAT / private LTE / LoRaWAN backhaul with edge autonomy. |
| **Mixed artificial lift** — gas lift, SRP (beam pumps), some flowing & jet-pump wells | Lift-specific analytics for gas lift + SRP dominate the roadmap. |
| **Aging surface network** — GGS, EPS, GCS, CTF (Geleki/Lakwa) | Network digital twin for debottlenecking and allocation. |
| **Gas routed to GCPP / Lakwa & to BCPL (Lepetkata)** | Gas measurement, flaring reduction and supply reliability matter for revenue + ESG. |

**Target outcomes:** recover deferred oil, optimize gas-lift & SRP wells, prevent wax-related flowline
chokes, reduce unplanned downtime, cut flaring, and lower OPEX/bbl — with faster, data-driven decisions
from the well to the Asset control room at Nazira.

---

## 2. The Seven-Layer Workflow (End to End)

```
 ASSAM WELL / GGS               EDGE                 PLATFORM (Cloud/On-prem)            USERS
┌───────────────┐   ┌──────────┐   ┌───────────────────────────────┐   ┌──────────────┐
│ Wellhead+lift │──▶│ 1.CAPTURE│──▶│ 2.STRUCTURE  3.CONTEXT         │──▶│ 5.VISUALIZE  │
│ RTU/PLC/VSD   │   │ Edge/IoT │   │ 4.INSIGHT (analytics/ML)       │   │ Nazira CR +  │
│ Wax/flowline  │   │ (buffer) │   │ 6.SIMULATE (well/network twin) │   │ field mobile │
└───────────────┘   └──────────┘   └───────────────────────────────┘   └──────────────┘
        ▲                                    │
        │                                    ▼
        └────── 7. ACT / OPTIMIZE (closed-loop set-points, chemical dosing, work orders) ◀──────
```

### Layer 1 — CAPTURE (live, trusted well & flowline data)
- **Wellhead:** THP, THT, casing/annulus pressure, choke position, downhole gauges (PDG where available).
- **Artificial lift telemetry:**
  - *Gas lift:* injection rate, injection pressure, valve/orifice status, casing head pressure.
  - *SRP / beam pump:* **dynamometer cards**, SPM, motor load/current, pump fillage, POC status.
  - *Flowing / jet-pump wells:* rate, pressures.
- **Wax / high-pour-point management sensors:** flowline inlet/outlet temperature, pressure drop across
  flowlines (wax build-up proxy), heater/hot-water-circulation status, PPD chemical dosing pump rate/tank level.
- **Flow & test:** MPFM / test separators at GGS; well-test skids.
- **Surface network:** GGS/EPS separators, GCS, CTF tank levels, custody & gas metering to GCPP/BCPL.
- **Field data capture:** mobile operator app for remote/non-networked wells (electronic well cards replace paper).
- **Connectivity:** SCADA/RTU + IIoT gateway; **VSAT / private LTE / LoRaWAN** for scattered wells,
  with **edge store-and-forward** so no data is lost during monsoon link/power outages.

### Layer 2 — STRUCTURE (reusable asset templates — don't rebuild per well)
- **Time-series historian** (e.g., AVEVA PI System) as the single source of truth for the Asset.
- **Asset Framework (AF) templates** built once, reused across all Assam wells:
  - `Well` → `Gas Lift Well`, `SRP Well`, `Flowing Well`, `Jet-Pump Well`.
  - `Flowline` (with wax/thermal attributes), `GGS`, `EPS`, `GCS`, `CTF`, `Gas Metering Skid`.
- Standardized **tag naming & units**; hierarchy:
  **Assam Asset → Field (Lakwa/Geleki/Rudrasagar…) → GGS/Cluster → Well → Equipment.**

### Layer 3 — CONTEXT (make the data meaningful)
- Operating **limits & envelopes** (min/max THP, gas-lift injection window, SRP load limits,
  **minimum flowline temperature above pour point**).
- **Calculated attributes:** water cut, GOR, productivity index, drawdown, uptime %, allocated oil/gas/water,
  **flowline ΔP trend (wax-fouling indicator)**, chemical dosing ppm vs. target.
- **Well/flowline states:** flowing, shut-in, testing, workover, **wax-chokeup**, deferment.
- **Event framing:** auto-tag gas-lift instability, SRP fluid pound / gas interference,
  **flowline temperature approaching pour point**, heater trips.
- Link master data: PVT (incl. pour point/wax appearance temperature), completion, deviation, last well test.

### Layer 4 — INSIGHT (find the barrels & prevent the losses)
- **Production surveillance & deferment analytics:** actual vs. potential per well, ranked by lost-barrel impact.
- **Virtual flow metering** between physical well tests; **decline curve analysis** per well.
- **Gas-lift optimization:** inject at the optimum of the lift-performance curve per well/cluster; detect valve problems.
- **SRP diagnostics:** automated **dynamometer card interpretation** (fillage, fluid pound, gas interference,
  worn/leaking valves), **pump-off control** tuning.
- **Wax / pour-point predictive analytics (Assam signature use case):**
  forecast flowline choke-up from ΔP + temperature trends; **optimize PPD chemical dosing** (avoid over/under-dosing);
  schedule pigging/hot-oiling **before** production is deferred.
- **Predictive maintenance (PdM):** ML on SRP motor current, gas-lift compressor & pump signatures to
  forecast failures before trips.
- **Anomaly detection** on multivariate streams; **choke/network optimization** across the GGS network.

### Layer 5 — VISUALIZE (role-based dashboards, mobile-first for remote fields)
- **Field operator:** well status, alarms, rounds, wax/heater status, quick actions (works offline/low-bandwidth).
- **Production engineer:** deferment ranking, gas-lift & SRP optimization queue, well-test schedule, dosing status.
- **Reservoir engineer:** DCA, water-cut/GOR trends, reservoir surveillance.
- **Asset control room (Nazira):** field KPIs, production vs. target, uptime, flaring, wax-risk wells.
- **Leadership / Basin (Jorhat/Nazira → HQ):** portfolio production, OPEX/bbl, emissions — one version of truth.
- Standardized dashboards & alarms across **all** Assam fields (not rebuilt per site).

### Layer 6 — SIMULATE (well & network digital twin)
- **Well digital twin:** nodal analysis (IPR/VLP) auto-tuned to live data; thermal model incorporating **pour point / WAT**.
- **Surface-network twin:** GGS/flowline network for scenario testing (choke changes, gas-lift reallocation,
  **flowline heating/insulation what-ifs**, new-well tie-in).
- **What-if runs before acting:** e.g., "reallocate lift gas across Lakwa cluster," "raise SRP SPM,"
  "increase flowline temperature/dosing" — see predicted rate & wax-risk impact first.
- Recalibrate models on each new well-test result.

### Layer 7 — ACT / OPTIMIZE (close the loop)
- **Advisory → supervisory → automatic** set-point control: gas-lift injection, SRP pump-off,
  choke, **heater / chemical dosing pump rate**.
- **Auto-generated work orders** to SAP PM from PdM & wax-risk alerts (pigging, hot-oiling, valve change).
- **Optimization recommendations** with expected uplift & risk pushed to engineers.
- Results feed back into Capture → the loop keeps learning and improving.

---

## 3. Assam Production-Optimization Use-Case Catalog

| # | Use case | Lever | Expected impact |
|---|----------|-------|-----------------|
| 1 | Real-time deferment detection | Faster loss detection | Recover ~2–5% deferred barrels |
| 2 | **Wax / pour-point predictive management** | Optimize heating + PPD dosing + pigging | Prevent flowline choke-ups, protect flow assurance |
| 3 | Gas-lift injection optimization | Inject at optimum per well/cluster | +oil rate, less wasted lift gas |
| 4 | SRP pump-off + dynamometer analytics | Match pump to inflow | Energy savings, fewer rod/pump failures |
| 5 | Virtual flow metering | Continuous rates between tests | Better allocation & faster decisions |
| 6 | Predictive maintenance (SRP/compressor/pumps) | Prevent unplanned trips | Reduced downtime & deferment |
| 7 | GGS network / choke optimization | Debottleneck gathering system | Higher throughput |
| 8 | Water-cut & GOR surveillance | Manage watered-out/high-GOR wells | Protect oil rate, plan IOR/EOR |
| 9 | Flaring & gas-supply reliability (GCPP/BCPL) | Reduce flaring, steady supply | ESG + recovered gas revenue |
| 10 | Remote surveillance (reduce site visits) | Monitor scattered/flood-prone wells | Lower HSE exposure & logistics cost |

---

## 4. Reference Data & Technology Architecture (OT/IT)

```
Level 0/1  Sensors, RTU, PLC, VSD, MPFM, dynamometer, PDG, flowline T/ΔP, dosing pumps
Level 2    SCADA / DCS  ──────────────► Field control
Level 3    Edge / IIoT gateway (store-and-forward, edge analytics, protocol translation:
           OPC-UA, Modbus, MQTT) — monsoon/power resilient
Level 3.5  Time-series HISTORIAN + ASSET FRAMEWORK (single source of truth)
Level 4    Analytics & ML | Well & network digital twin | Production accounting/allocation |
           Visualization (web + offline-capable mobile) | Integration to SAP PM, well files, reservoir models
Backhaul   VSAT / private LTE / LoRaWAN for remote scattered wells
Security   OT/IT segregation (Purdue model), IEC 62443, DMZ, unidirectional gateways
```

**Principle:** one governed data layer feeds engineering, operations, maintenance and leadership —
engineering governance and operations insight come from the *same* backbone.

---

## 5. Phased Implementation Roadmap (Assam Asset)

**Phase 0 — Foundation & governance (0–3 months)**
- Define KPIs, data/tag standards, AF template library, OT cybersecurity baseline.
- Pick a **pilot cluster** — a Lakwa or Geleki GGS with a mix of gas-lift + SRP wells and known wax issues.

**Phase 1 — Capture & structure pilot (3–9 months)**
- Instrument/retrofit pilot wells & flowlines (incl. wax/thermal sensors); deploy edge + historian + AF templates.
- Digitize field rounds (offline-capable mobile). Establish single source of truth.

**Phase 2 — Context & insight (9–15 months)**
- Deploy surveillance, deferment analytics, virtual metering, gas-lift & SRP diagnostics,
  and the **wax/pour-point predictive model**. Role-based dashboards go live.

**Phase 3 — Simulate & optimize (15–24 months)**
- Stand up well/network digital twin (with thermal/wax model); advisory optimization + PdM.
- Begin supervisory closed-loop on selected wells (gas-lift, dosing, POC).

**Phase 4 — Scale across Assam Asset (24 months+)**
- Roll out reusable templates & dashboards to Lakwa, Geleki, Rudrasagar, Sivasagar, Borholla, etc.
- Mature toward automatic closed-loop optimization and AI-readiness.

*Evidence from the AVEVA article: the earlier a digital backbone is built, the greater the gains —
lower rework, faster deployment, safer operations, more resilient performance.*

---

## 6. KPIs to Track Value

- **Production uplift %** and **deferment reduction %** (actual vs. baseline).
- **Wax-related flowline choke-up events** (target: down sharply) and **PPD chemical consumption efficiency**.
- **Well-test data latency** (days → near real-time) and **virtual-meter coverage %**.
- **SRP/gas-lift-compressor MTBF**, **unplanned downtime hours**.
- **Lift-gas efficiency** (bbl oil per MMscf injection gas).
- **OPEX per barrel**, **energy per barrel**, **site visits avoided**.
- **Flaring/venting volume** and emissions intensity.
- **% wells on continuous surveillance / closed-loop control**.

---

## 7. Success Factors (what fast operators do differently)

1. Structure data & asset templates **before** scaling.
2. Standardize dashboards, alarms and asset models across **every** Assam field.
3. One shared digital backbone for engineering + operations + maintenance.
4. Build for genuine **AI-readiness** from day one.
5. Treat the **digital backbone as core infrastructure**, not an afterthought.
6. Design for **Assam realities:** wax/pour-point flow assurance, monsoon/flood resilience,
   remote connectivity, and strong OT/IT cybersecurity (IEC 62443) with field-staff change management.

---

### Source
Framework adapted from J. McMullen, "How digital backbones are solving LNG's energy trilemma," AVEVA,
*Gas Processing & LNG*, Q2 2026.
https://gasprocessingnews.com/articles/2026/q2/how-digital-backbones-are-solving-lng-s-energy-trilemma/
*Content was rephrased and re-applied to ONGC Assam onshore well production for compliance with licensing restrictions.*
