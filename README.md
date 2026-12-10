# MERIDIAN Grid — Real-Data EU Power Grid Simulator

[![Tests](https://github.com/raschott5-prog/meridian-eu-grid/actions/workflows/tests.yml/badge.svg)](https://github.com/raschott5-prog/meridian-eu-grid/actions)
[![Live Snapshot](https://github.com/raschott5-prog/meridian-eu-grid/actions/workflows/snapshot.yml/badge.svg)](https://github.com/raschott5-prog/meridian-eu-grid/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> **[→ Open the live simulator](https://raschott5-prog.github.io/meridian-eu-grid/)**
> — runs entirely in the browser, no installation required.

---

## Abstract

MERIDIAN Grid is an open, interactive DC load-flow simulator of the European
interconnected power system. It covers **40 bidding zones** across all four
synchronous areas (Continental Europe including the Baltic states, Nordic,
Great Britain, Ireland), **62 AC interconnectors** and **21 HVDC cables**,
fed by real-time generation and load data from the **ENTSO-E Transparency
Platform** (document types A75/A65) and calibrated against **physically
measured cross-border flows** (A11). The calibration pipeline fits zonal
susceptances iteratively, pins HVDC setpoints directly from measurement, and
raises NTC limits empirically wherever measured flows exceed assumed values —
achieving a mean residual error of approximately 6 MW at the base state.

The simulator is designed as both a **research tool** and an **educational
platform**. An integrated AI learning mode (supporting Anthropic Claude,
OpenAI GPT, and Google Gemini) explains the physical consequences of any
user intervention at beginner or advanced engineering level, using the actual
computed delta-flow data rather than generic descriptions. A built-in N-1
contingency analysis replicates the real-time security assessment that
Transmission System Operators (TSOs) run continuously.

The model is intentionally transparent about its own limitations: absolute
MW values are indicative rather than operational, and every zone running on
model defaults is visually flagged. The codebase is structured to serve as
a foundation for further research modules (market coupling, optimal power
flow, ML-based forecasting).

---

## Key Features

- **Real physics, not a toy**: zonal DC load flow solved via B-matrix / Gaussian elimination; distributed slack per synchronous island; Kirchhoff-correct AC redistribution; HVDC as fixed injections
- **Live ENTSO-E data**: automatic 30-minute snapshots via GitHub Actions; time-alignment across zones with up to 240-minute carry-forward for slow-reporting TSOs; MW-weighted completeness check guards against phantom deficits
- **Phase-shifting transformers (PST)**: the DE–PL border (Mikułowa, Vierraden) is PST-controlled — the PST holds a target flow within its range, and the blocked loop flow visibly reroutes via CZ/SK; live mode pins it to the A11-measured flow, the UI offers target / neutral / hold-current-flow
- **A11 calibration**: susceptance fitting, HVDC pinning, empirical NTC correction — full fit report at `/api/grid/calibration`
- **Dynamic Line Rating (DLR)**: weather-based NTC scaling grounded in a **CIGRE 601 / IEEE 738 steady-state thermal balance** (convection, radiation, solar gain), per **standardised conductor type** (380/220/110 kV overhead, underground cable). Two modes: global "what-if" sliders, or **per-line live weather** fetched from Open-Meteo at each line's geographic midpoint. DLR and A11 calibration are mutually exclusive per line, so real weather is never double-counted
- **Model Boundaries panel**: a one-click, trilingual summary of every module's assumptions and limits, with per-section trust tags (measured / modelled / didactic) — transparency about what is real data vs. model vs. teaching illustration
- **Cascade simulation**: iterative protection relay model — overloaded lines trip, load redistributes, new overloads appear; shows how a single contingency becomes a blackout sequence
- **Battery storage**: per-zone virtual battery with manual P setpoint or automatic frequency-support droop (5% droop, full power at ±200 mHz); SoC hard limits; time-to-empty/full display
- **Browser-native solver**: the JavaScript solver in `meridian_grid_viz.html` is numerically identical to the Python engine, enabling offline use via GitHub Pages
- **AI learning mode**: post-intervention explanation at beginner / advanced level; multi-provider (Anthropic / OpenAI / Google); key stored locally in the browser
- **N-1 stress test**: all 83 connections tested individually on the live-calibrated state; islanding and overload detected
- **Frequency simulation**: quasi-stationary Δf = −ΔP/λ per synchronous island, with real protection thresholds (FCR, UFLS, generator protection)
- **Trilingual UI**: English default, full German and European Portuguese translations (209 keys each, at parity), preference saved in `localStorage`; Freeze button pauses live data during teaching; fullscreen map mode for presentations
- **Test coverage**: six Python suites (XML parsing, end-to-end with mocked API, real-data regression, calibration reconstruction, battery storage — 37 assertions, PST — 24 assertions) plus four JavaScript suites (DLR thermal physics, weather loader, calibration interaction — 46 assertions; PST — 7 assertions)

---

## Quick Start

### Browser (no installation)

Open [the live page](https://raschott5-prog.github.io/meridian-eu-grid/) or
open `meridian_grid_viz.html` directly. The simulator runs on model defaults
without any API key.

### Local server with live ENTSO-E data

```bash
git clone https://github.com/raschott5-prog/meridian-eu-grid
cd meridian-eu-grid
pip install -r requirements.txt
cp .env.example .env        # add your free ENTSO-E key (see below)

python3 meridian_grid_live.py --check   # verify connectivity + A11 calibration
python3 meridian_grid_live.py           # → http://localhost:5002
```

**ENTSO-E API key** (free): create an account at
[transparency.entsoe.eu](https://transparency.entsoe.eu), then email
`transparency@entsoe.eu` with subject "Restful API access".

### GitHub Pages — automatic live updates

1. **Add secret**: Settings → Secrets → Actions → `ENTSOE_KEY` = your key
2. **Enable Pages**: Settings → Pages → Source: **GitHub Actions**
3. **Trigger first run**: Actions → "Grid-Snapshot → GitHub Pages" → *Run workflow*

The snapshot workflow runs every 30 minutes. If ENTSO-E returns insufficient
data the job intentionally fails — the last good snapshot stays live rather
than silently falling back to defaults.

---

## Model Description

### Topology

| Element | Count |
|---|---|
| Bidding zones | 40 |
| AC interconnectors | 62 |
| HVDC cables | 21 |
| PST-controlled AC borders | 1 (DE–PL) |
| Synchronous areas | 4 (CE, Nordic, GB, Ireland) |

Zones not included: UA/MD (data gaps), LU (aggregated into DE-LU), MT/CY
(island systems), TR (outside EU data space). GB, MK, and AL run on model
defaults with explicit visual flagging due to systematic reporting gaps.

Intra-zonal HVDC corridors are not modelled, because each bidding zone is one
node. This applies to Ultranet (Osterath–Philippsburg, 2 GW, first energised
4 Dec 2026) and later SuedLink/A-Nord. Making them visible would need a DE
north/south split.

### DC Load Flow

The solver implements a standard zonal DC load flow:

1. HVDC cables are treated as fixed power injections (setpoint or A11-pinned value)
2. AC interconnector susceptances form the nodal B-matrix
3. Voltage angles θ are solved per synchronous island via Gaussian elimination
4. Power flows: `P_ij = B_ij · (θ_i − θ_j)`; on PST borders
   `P_ij = B_ij · (θ_i − θ_j) + x`, where the shift `x = B_ij · φ` enters the
   B-matrix system as an injection pair (−x at i, +x at j). `x` is solved from
   the linear sensitivity `F = F0 + S·x` so the border holds its target flow,
   clamped to the PST range (saturated PSTs are pinned, the rest re-solved)
5. Slack is distributed proportionally to installed generation capacity per island

Cutting an AC line to zero removes it from the B-matrix and may cause
island formation — each island re-balances independently, which drives the
frequency simulation.

### Frequency Simulation

Quasi-stationary frequency deviation after primary regulation:

```
Δf = −ΔP_reg / λ    [Hz]
```

Frequency response characteristic λ per synchronous area:

| Area | λ |
|---|---|
| Continental Europe | 15 GW/Hz (ENTSO-E: 3 GW FCR for 200 mHz) |
| Nordic | 6 GW/Hz |
| Great Britain | 2.5 GW/Hz |
| Ireland | 0.45 GW/Hz |

Islands inherit λ proportionally to their generation share. Protection
thresholds match real system values: 49.8 Hz (FCR limit), 49.0 Hz (UFLS),
47.5 Hz (collapse), 50.2 Hz (PV disconnection), 51.5 Hz (generator
protection).

### A11 Calibration

Every data refresh applies a three-step calibration against A11 measured
physical flows:

1. **HVDC pinning** — cable setpoints replaced directly by A11 measurement;
   PST borders get the measured flow as their target. The susceptance fit
   runs with PSTs neutral, so the angle the real PSTs hold at that moment is
   folded into the fit and the calibrated PST starts at x ≈ 0 with its full
   range free for shocks
2. **Susceptance fitting** — AC scaling factors fitted iteratively (damped,
   bounded 0.25–4.0) until modelled flows match A11; fit state is
   persistent across refreshes
3. **Zone balance correction** — residual between A11-implied net position
   and A75/A65 balance; captures sub-threshold generation, neighbours
   outside the model, and control reserves (mathematically inseparable
   from A11 alone — reported honestly as a single figure)

**Empirical NTC correction**: where a measured A11 flow exceeds the assumed
NTC, the limit is raised to `max(|A11|) × 1.10`. Limits are never lowered
by a single measurement.

Full fit report: `GET /api/grid/calibration`

### Dynamic Line Rating (DLR)

AC line capacity depends on weather: a conductor sheds heat by convection and
radiation and gains it from ohmic losses and sunlight, so a cold, windy line
carries more than a hot, still, sunlit one. MERIDIAN Grid models this with a
**steady-state thermal balance** after CIGRE Technical Brochure 601 (2014) and
IEEE Std 738-2012:

```
q_j(I) + q_s = q_c(v, T_amb) + q_r(T_amb)
```

where `q_j = I²·R(T)` is Joule heating, `q_s = α·S·D` solar gain, `q_c` forced
+ natural convection (Reynolds/Nusselt correlations), and
`q_r = π·D·ε·σ·(T_cond⁴ − T_amb⁴)` radiation. Solving for the current that
brings the conductor to its rated temperature gives the ampacity, and the DLR
factor is the ratio to ampacity at reference weather:

```
DLR = I_max(weather) / I_max(reference)
```

**Conductor types.** Each AC line carries one of four standardised types,
defaulted from its NTC and overridable per line in the UI:

| Type | Conductor | T_max | Solar absorptivity | Default assignment |
|---|---|---|---|---|
| A | 380 kV overhead (Al/St 450/50) | 80 °C | 0.85 | NTC ≥ 3000 MW |
| B | 220 kV overhead (Al/St 240/40) | 75 °C | 0.85 | 1000–3000 MW |
| C | 110 kV overhead (Al/St 120/20) | 70 °C | 0.85 | < 1000 MW |
| D | HV underground cable | 65 °C | 0.00 (no solar) | manual only |

Types are **standardised, not asset-specific** — real conductor data is not
public at this resolution. The model reproduces the correct *direction and
rough magnitude* of weather sensitivity, which is the teaching point.

**Two modes.** *Manual* applies one weather set (global sliders / presets) to
every AC line — the classic what-if knob. *Live* fetches current temperature,
10 m wind and shortwave irradiance from the keyless
[Open-Meteo](https://open-meteo.com) API at each line's geographic midpoint,
in a single batched request cached for 20 minutes. Wind is lifted from 10 m to
an assumed 30 m conductor height via the power-law profile
`v(h) = v₁₀·(h/10)^0.14`.

**Two documented simplifications.** (1) The raw thermal-balance ratio swings
wider than the *usable* DLR headroom reported in TSO field trials (≈ 0.7–1.5×),
because real ratings keep conservative seasonal and n-1 margins; a mild
power-law damping (exponent 0.55) brings the model into that empirical band
while preserving the ranking of weather effects. (2) There is no thermal
inertia — the balance is steady-state only.

**Interaction with A11 calibration (no double-counting).** An A11-calibrated
NTC is an empirical value that *already embeds the weather that was blowing
when it was measured*. Multiplying a modelled DLR factor on top would count
weather twice. So DLR and calibration are **mutually exclusive per line**: in
live mode, calibrated lines are held at DLR = 1.0 (the measurement wins);
only uncalibrated lines receive a modelled factor. A deliberate manual what-if
(sliders moved off reference) does apply to all lines, since the user is then
explicitly extrapolating beyond current reality.

### Model Boundaries

Every module carries assumptions and limits. Rather than bury these, the UI
exposes a one-click **Model Boundaries** panel (trilingual) that summarises
each part with a trust tag: **measured** (A11 calibration — the only part
anchored directly in real measurements), **modelled** (DC load flow, HVDC,
DLR, N-1), or **didactic** (frequency, cascade, storage, AI — illustrative,
not dynamic simulations). The same honesty is reflected throughout: model
defaults are visually flagged, and the header always reads *not operational
data*.

---

## Repository Structure

| File | Purpose |
|---|---|
| `meridian_grid.py` | Physics core: topology, DC load flow, battery storage, scenario engine |
| `meridian_grid_live.py` | ENTSO-E pipeline + Flask endpoints + A11 calibration |
| `snapshot.py` | Static GitHub Pages bundle (called by Actions cron) |
| `meridian_grid_viz.html` | Interactive map + AI learning mode + DLR + cascade + Model Boundaries (runs standalone) |
| `dlr_thermal.js` | Standalone CIGRE 601 / IEEE 738 thermal model (used by the DLR physics tests) |
| `test_grid_live.py` | Unit tests: XML parsing, pumped storage, time alignment |
| `test_e2e.py` | End-to-end with mocked ENTSO-E API |
| `test_realdata_regression.py` | Reproduces observed ENTSO-E data edge cases |
| `test_calibration.py` | A11 calibration reconstructs a known ground truth |
| `test_battery.py` | Battery storage: SoC limits, droop response, island-local effect (37 assertions) |
| `test_pst.py` | Phase-shifting transformers: target hold, saturation, rerouting, calibration (24 assertions) |
| `test_dlr_thermal.js` | DLR thermal physics: reference point, monotonicity, magnitude, clamping (20 assertions) |
| `test_weather_loader.js` | Open-Meteo loader: parsing, wind correction, midpoints, caching, URL (16 assertions) |
| `test_dlr_calibration.js` | DLR × A11 interaction: no weather double-counting across all modes (10 assertions) |
| `test_pst.js` | Browser PST controller, mirrors `test_pst.py` (7 assertions) |

---

## API Reference

```
GET  /api/grid              Load flow on live-calibrated state
GET  /api/grid/n1           N-1 contingency analysis
GET  /api/grid/calibration  Full A11 fit report
POST /api/grid/refresh      Force immediate data refresh
```

Optional shock parameters (JSON-encoded query string):

```
/api/grid?shocks={"gen":{"FR":{"nuclear":-20000}}}
/api/grid?shocks={"load":{"PL":5000}}
/api/grid?shocks={"line":{"DE-AT":0.5}}
/api/grid?shocks={"pst":{"DE-PL":-500}}     # PST target MW (null = neutral 0°)
```

---

## Tests

```bash
python3 test_grid_live.py            # parsing, state, endpoints
python3 test_e2e.py                  # full pipeline, mocked API
python3 test_realdata_regression.py  # real-data edge cases
python3 test_calibration.py          # calibration ground truth
python3 test_battery.py              # battery storage: 37 assertions
python3 test_pst.py                  # phase-shifting transformers: 24 assertions

node test_dlr_thermal.js             # DLR thermal physics: 20 assertions
node test_weather_loader.js          # Open-Meteo loader: 16 assertions
node test_dlr_calibration.js         # DLR × A11 interaction: 10 assertions
node test_pst.js                     # browser PST controller: 7 assertions
```

All suites run without network access (the JS suites use a minimal DOM stub
and a mocked `fetch`). CI runs the Python suites on every push; the JS suites
require Node and can be added to the workflow.

---

## Educational Scenarios

| Scenario | Teaching point |
|---|---|
| FR −20 GW Nuclear | Load flow redistribution across CE; frequency response |
| DE +30 GW Wind | Surplus injection; loop flows toward NL/BE/FR |
| NordLink + NSL Off | HVDC does not couple frequency; Nordic/CE decouple |
| Iberian Split | Peninsula islanding; frequency divergence |
| Dark Doldrums | Wind/solar drought + demand surge across NW Europe |
| Baltic Islanding | Synchronous area separation; island frequency |
| **⚡ Transit: FR↓ + DE Wind↑** | **Unscheduled loop flow**: power transits *through* France toward Spain even as France becomes a net importer. Voltage angle gradient θ_DE >> θ_FR > θ_ES drives the FR→ES flow against trading intent. |
| **🌡 Weather / DLR** | Heatwave vs. Storm — same grid, same generation, radically different line capacities. CIGRE 601 / IEEE 738 steady-state thermal balance (convection, radiation, solar gain) per conductor type; damped to the empirical TSO band (≈ 0.7–1.5×). Switch on live weather to see each line rated from real conditions at its own location. |
| **⚡ Cascade Simulation** | Set Heatwave, press Cascade — watch lines trip in sequence as reduced thermal capacity turns marginal overloads into a blackout chain. Replicates the protection relay cascade mechanism behind the April 2025 Iberian event. |

---

## Known Limitations

| Limitation | Detail |
|---|---|
| **Absolute MW values are indicative** | Susceptances are calibrated estimates, not measured reactances. Flow directions and redistribution patterns are qualitatively correct; exact MW values are not. |
| **Zonal aggregation** | Each bidding zone is a single bus. Within-zone congestion, transformer taps, and reactive power are not modelled. PSTs are modelled only on DE–PL; their range is a plausibility assumption, not the asset rating. |
| **A75 reporting threshold** | Only plants above ~100 MW are reported. Distributed PV and small-scale generation are systematically underrepresented. |
| **Open balance** | Flows to/from GB (post-Brexit), Ukraine, Morocco, and non-modelled Balkan neighbours are not closed. The residual is reported as `external_balance_mw` and absorbed by the distributed slack — never silently discarded. |
| **Static snapshot** | Single operating point, not a dynamic simulation. Transient stability, voltage control, and relay behaviour are outside scope. |
| **DLR uses standardised conductors** | Lines carry one of four standardised conductor types, not asset-specific data (real conductor specs are not public at this resolution). Live weather is per-line, but the thermal response is type-generic. A power-law damping (0.55) and a documented clamp keep factors in the empirical TSO band; there is no thermal inertia (steady-state only). On A11-calibrated lines DLR is suppressed to avoid double-counting weather. |
| **Cascade is deterministic** | All overloaded lines trip simultaneously at each step. Real protection relays have time-distance characteristics; trip sequence depends on relay settings, not just overload magnitude. |
| **API throttling** | ~250 requests per refresh approaches the ENTSO-E rate limit. Retry with backoff, shuffled fetch order, and persistent calibration state mitigate this; degraded data quality is flagged in the UI. |

---

## Potential Research Extensions

MERIDIAN Grid is designed as a platform for further modules:

| Module | Description |
|---|---|
| **MERIDIAN Market** | Day-ahead price coupling, zonal congestion rent |
| **MERIDIAN Dispatch** | Optimal power flow, redispatch cost optimisation |
| **MERIDIAN Forecast** | ML-based generation and load forecasting on ENTSO-E time series |
| **MERIDIAN Transient** | Dynamic frequency simulation (swing equations per zone) |

Each module can interface with the existing calibrated base state via `/api/grid`.

---

## Citing This Work

```bibtex
@software{meridian_grid,
  author  = {Schott, Robert},
  title   = {{MERIDIAN Grid}: Real-Data EU Power Grid Simulator},
  year    = {2026},
  url     = {https://github.com/raschott5-prog/meridian-eu-grid},
  version = {2.1}
}
```

See also [`CITATION.cff`](CITATION.cff) for full citation metadata.

---

## Requirements

```bash
pip install -r requirements.txt   # numpy, flask, requests
```

Python 3.9+

---

## License

MIT — see [LICENSE](LICENSE). Data from the ENTSO-E Transparency Platform is
used under their terms of service with attribution. This model is an
analytical and educational tool — not operational grid management software.
