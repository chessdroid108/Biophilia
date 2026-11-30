# Duct physics and pixels, not chips, decide Biophilia

Biophilia's instruments can be pushed to roughly **0.02–0.08 K for aspirated air temperature on mains-powered Full Wildlife Probes (FWPs) and about 0.06–0.11 K for corrected passive temperature wherever on-site labels exist**, but only if the aspirated channel runs **continuously at low fan speed in a foil-lined, double-walled, low-mass duct**. The earlier plan of 30-second fan bursts fails: a sensor on a breakout board inside a plastic duct takes one to six minutes to settle, so a 30 s burst leaves a median error of 0.15–0.83 K [SIM, assumed parameters]. True site differences can be separated from instrument bias only by an artefact-free instrument measuring at the site. Head swaps lose all identifiability once site differences vary with weather. FWP ducts are therefore **comparators that must earn validated status against a travelling reference, not references**. The SHT4x heater pulse is first a wetting and flow-path check. It becomes a quantitative ventilation index only on a thermally isolated mount with per-unit calibration. A pan–tilt camera with a host-switched IR-cut filter and registered preset poses can deliver phenology, shade and snow data alongside wildlife tracking. On cost, an IMX500 AI Camera on a small host with encoder bus servos roughly halves the wildlife subsystem ($176–307 against $271–463 for a Pi 5 with Hailo accelerator) and cuts daylight energy about threefold. A complete installed FWP still costs about **$330–630 on host power at 50 units**, so the historical $150–250 is reachable only for the wildlife subsystem, not the probe. Solar sizing here adopts NASA POWER, which matches the Brookhaven ground record, and treats PVGIS as about 25–30 % optimistic on tilted panels. Cold-charge lockout and snow, not darkness, cause winter outages. A 1 W probe therefore needs about 20 W of panel at a lightly shaded yard and about 40 W to cover 88 % of yards. Integrated, the four contributions form one stronger methods contribution, a self-validating home-hosted network, provided each component passes its own pre-registered acceptance test first.

**Evidence labels used throughout.**
- **[MEAS]** a measured result in a cited study.
- **[SPEC]** a manufacturer specification.
- **[STD]** a standard or guidance document.
- **[CALC]** our own calculation.
- **[SIM]** a simulation. Simulations rest on assumed parameters, documented in the accompanying code package; their rankings and ratios are more trustworthy than their absolute values.
- **[HYP]** an untested design or hypothesis.
- **[PRICE 28 Nov 2026]** a price seen on the vendor page on that date. **[EST]** marks estimated prices.

## Executive synthesis: what changed since "Shielding and calibration decide Biophilia's science"

The earlier report argued that shields, comparability and study design are the real instrument. That conclusion survives. Its four proposed contributions survive in modified form, and several of its specific engineering prescriptions do not. The table lists the discoveries that change decisions.

| Discovery | Decision it forces | Evidence |
|---|---|---|
| A 30 s fan burst cannot settle. The breakout PCB has τ ≈ 18–41 s and the duct walls τ ≈ 55–360 s. Exponential extrapolation from the last 20 s is ill-conditioned, with 23–36 % of bursts off by more than 0.5 K | Retract the burst-and-extrapolate scheme. Mains FWPs aspirate continuously. Battery nodes use ≥120–300 s bursts in a thin-wall duct, or low-speed continuous flow | [SIM] |
| A quiet 0.22 W, 40 mm fan delivers only 1.3–1.8 m/s through a 25–40 mm duct, not the 2.5–3 m/s target | Design the duct to work at 1–2 m/s. Wall construction (foil-lined annulus, thin inner wall, flex-tip sensor) matters more than fan speed | [SPEC]+[CALC] |
| Label bias passes straight into every correction. A 0.30 K label bias yields a 0.19 K site bias; 0.80 K makes the correction worse than none in sunny calm | Every duct must pass a bench and field gate before its labels train anything | [SIM] |
| The "0.052 °C" neural-network correction is real but CFD-trained and tested for 3 days at one site | Quote it with its conditions. Plan to 0.1–0.3 K for transferred corrections | [MEAS] |
| The real SHT4x heater response is about a 50 K die spike plus a 25–75 mK board tail, not a 0.65 K lumped rise | Use the heater for wetting, condensation and nightly flow-path checks. Ventilation claims need an isolated mount | [MEAS]+[SIM] |
| Rank tests show head swaps identify nothing when site differences change between periods | Use simultaneous same-air co-location (hub, rover) plus at-site artefact-free measurement (validated duct or travelling reference) | [CALC] |
| Exposure-dependent radiation error stays with the site: 0.14 K sunny-hour error survives any chip-only calibration | Daytime ESN contrasts need a summer reference visit, aspiration, or low-radiation windows | [SIM] |
| A switched IR-cut filter resolves the colour vs night-IR conflict. Encoder bus servos plus image registration make presets repeatable | Choose a host-controlled IR-cut camera or a standard IR-cut camera. Avoid NoIR as the main camera | [MEAS]+[CALC] |
| IMX500 runs YOLO11n at 640 px in 58.8 ms on-sensor. Detection is limited by pixels on target, not TOPS | B-class compute (small host + AI Camera, narrow 66° lens + pan–tilt) is the leading cheaper candidate, pending a bake-off | [MEAS]+[CALC] |
| Duty-cycling cuts captured visits in proportion to on-time; wake-on-trigger misses first visits | Run low-watt compute continuously in daylight. Do not duty-cycle wildlife detection | [SIM] |
| NASA POWER and Brookhaven agree (December 1.62 vs 1.61 kWh/m²/day horizontal); PVGIS-ERA5 is 9 % higher horizontally and about 30 % higher at 60° tilt | Size solar on NASA POWER with an hourly loss-of-load model. Battery temperature is the cheapest reliability lever | [CALC] |
| A complete installed FWP costs at least about $270–330 on current prices | The $150–250 target applies to the wildlife subsystem only | [PRICE 28 Nov 2026]+[EST] |

## 1. Thirty-second bursts cannot label; continuous low-speed aspiration can

Contribution A pairs a passive shield with an aspirated channel. Each aspirated reading gives a labelled pair of the form (passive minus aspirated, irradiance, ventilation), and those pairs train the node's own radiation-error correction. The idea survives. Its earlier engineering does not.

### The 0.052 °C benchmark is real, narrow and CFD-trained

The study exists: Jin, Liu, Dai and colleagues at NUIST, *Sensors* 26(12):3853, published 17 June 2026. It puts a Pt100 inside an 8 mm copper sphere, under guide plates and silver-outside, black-inside aluminium plates. A 7–16–12–1 MLP was **trained on 784 CFD samples** and then field-tested at **one site (Nanjing) over a "three-day field experiment"** against a Met One 076B aspirated reference. The result was a field RMSE of 0.052 °C, with diffuse radiation, albedo and air density estimated rather than measured ([Jin et al. 2026](https://www.mdpi.com/1424-8220/26/12/3853)) [MEAS]. A companion paper reports 0.051 °C over 14–16 December 2025 at the same site ([Jin et al., Atmosphere 2026](https://www.mdpi.com/2073-4433/17/3/272)) [MEAS].

Tested more rigorously, cheaper shields do far worse. Nakamura & Mahrt's Davis 7714 correction gave 0.11 °C RMSE at its home site and 0.14 °C the next year ([Nakamura & Mahrt](https://studio.m-anage.com/ams/pdfpapers/78111.pdf)) [MEAS]. Lefevre, Malet-Damour & Rivière ran five low-cost shields on a chronological train/test split. Their test-week RMSE after correction was **0.30–0.55 °C**, and Random Forest beat a two-parameter semi-empirical model by only 0–0.18 °C. Their reference was itself naturally ventilated ([Lefevre et al. 2026](https://www.mdpi.com/2673-8244/6/3/50)) [MEAS].

Accuracy therefore tracks test rigour and shield quality, not model sophistication. No study found uses fan cycles or a co-housed aspirated channel to generate a node's own labels. Swiss networks apply one radiation-only correction per sensor model across whole cities ([Bosch & Burger 2026](https://arxiv.org/abs/2606.09364); [meteora docs](https://meteora.readthedocs.io/en/latest/user-guide/radiation-bias-correction.html)).

### A multi-mode thermal model shows where bursts fail

A four-node lumped model covers the sensor package, breakout PCB, inner duct wall and outer wall, with wall preheating of the inflow. Its parameter ranges are assumed; N = 1500 per design. It exposes three time scales [SIM]:
- the package, at 0.1–0.4 s;
- a 1.6 mm breakout PCB, at about 27 s (0.4–1 s for a flex tip);
- duct-wall modes, at about 1–6 minutes.

Sensirion's 2 s τ63 "depends on heat conductivity of sensor substrate and design-in" ([SHT4x datasheet](https://sensirion.com/media/documents/33FD6951/6A7C10A0/HT_DS_Datasheet_SHT4x_V7.3.pdf)) [SPEC]. It describes the bare sensor, not a sensor on a breakout in a plastic duct. The model's single-wall band agrees with Waugh's lamp tests, which found 0.3–0.6 °C peak deviation for a 5 m/s tube and 0.7–1.1 °C for a 2.5 m/s tube under 950 W/m² ([Waugh 2021](https://repository.library.noaa.gov/view/noaa/32056/noaa_32056_DS1.pdf)) [MEAS]. That agreement supports the model's structure, though not its absolute floor.

| Quantity (median, 5–95 %) | B: single-wall DIY duct, breakout | F: foil-lined ventilated annulus, baffled inlet, breakout | O: F + flex-tip sensor, thermalised leads | S1: O + 0.3–0.5 mm thin inner wall |
|---|---|---|---|---|
| Fan-on steady residual | 0.24 K (0.11–0.55) | 0.016 K (0.006–0.035) | 0.011 K (0.004–0.024) | similar to O |
| Time to within 0.05 K | never | 241 s (109–596) | 162 s (53–399) | 38 s (14–95) |
| 30 s burst end error | 0.83 K | 0.51 K | 0.15 K | 0.066 K |
| 60 s / 120 s burst end error | 0.56 / 0.37 K | 0.31 / 0.15 K | 0.12 / 0.07 K | 0.026 / 0.012 K |
| 300 s burst, P(error < 0.05 K) | 0.00 | 0.67 | 0.86 | ≈1 |

Exponential extrapolation does not rescue short bursts. When the fitted τ (36–53 s) exceeds a 20 s window, the asymptote is unidentifiable at the SHT45's σ ≈ 0.013 K noise. One quarter to one third of bursts are then off by more than 0.5 K, and the slow wall mode biases the asymptote warm [SIM]. Design levers, in order of effect:
1. A low-emissivity foil-lined annulus. It cuts the fan-on residual about 15× in the model.
2. A thin inner wall (τ from about 115 s to 27 s).
3. A flex or slotted sensor tip, which removes the 27 s PCB mode.
4. A baffled, downward-facing inlet that keeps ground-reflected light off the board.
5. Leads run 3–5 cm through the airstream. Our fin estimate gives an 18 mm thermal length, so 5 cm leaves about 7 % of the wall excess [CALC].

### Fan, duct and energy: why continuous low-speed flow wins

The Noctua NF-A4x10 5V draws **0.22 W typical** at 17.9 dB(A) ([Noctua](https://noctua.at/en/nf-a4x10-5v/specification)) [SPEC]. An operating-point calculation with a linear fan curve and minor-loss K of 3–8 gives only **1.80 / 1.55 / 1.26 m/s through 25 / 32 / 40 mm bores** [CALC]. That rules out the earlier "≥2.5 m/s" target with a quiet fan. Because duct design dominates fan speed, continuous low-speed flow is still adequate. At 0.5–1 m/s in-duct, the F and O designs hold median residuals of 0.033 and 0.023 K, with 95th percentiles of 0.075 and 0.050 K [SIM].

Energy is trivial on mains. Continuous full-speed Noctua operation uses **5.28 Wh/day, or 1.9 kWh/yr, about $0.47/yr at NJ's 24.64 ¢/kWh** ([EIA Table 5.6.A](https://www.eia.gov/electricity/monthly/xls/table_5_06_a.xlsx)) [CALC]. At 30–50 % rpm it uses 1.2–1.6 Wh/day. Settled bursts of 120 s every 15 min use 0.42 Wh/day [CALC]. For any node that can afford about 1.5 Wh/day, low-speed continuous flow beats bursts on both accuracy and simplicity. It avoids every transient and label-quality-control problem, and it keeps the rotor turning against ice.

The earlier report's 0.5 W fan figure came from a Sunon part rated 470 mW ([Digi-Key listing](https://www.digikey.com/en/products/result?keywords=MF40100V2-1000U-A99)) [SPEC]. It is superseded.

### Single versus dual channel, and which inputs a correction needs

The input inconsistency in the earlier report resolves by role.
- **An aspirated channel needs no correction inputs.** It is the measurement.
- **Dense settled labels (every ≤5 min) can simply be interpolated.** This reaches 0.058 K RMSE30 in the synthetic network, matching a perfect-input physical model.
- **Inputs matter only for passive channels between sparse labels, or at nodes with no aspiration.**

A 40-node, 60-day synthetic experiment ranks the input sets [SIM, Nakamura–Mahrt generative model with assumed sheltering, shade, albedo and lag]:

| Correction (trained days 1–40, tested 41–60) | Daytime RMSE30 | 90th-pct \|site bias\| | Sunny-calm RMSE30 |
|---|---|---|---|
| Raw passive | 0.446 K | 0.564 | 0.812 |
| Published Nakamura–Mahrt coefficients + mesonet wind | 0.181 | 0.273 | 0.366 |
| Self-trained, node light sensor (uncalibrated gain) + mesonet wind | 0.110 | 0.017 | 0.182 |
| Self-trained, node light sensor, **no wind** | 0.183 | 0.098 | 0.379 |
| Self-trained, node light + cheap anemometer | 0.077 | 0.019 | 0.101 |
| Self-trained, node light + heater-τ proxy (20 % noise, ASSUMED) | 0.062 | 0.017 | 0.076 |
| Labels every 5 min, interpolation only | 0.058 | 0.016 | 0.065 |
| Labels every 15 / 30 / 60 min, interpolation only | 0.134 / 0.175 / 0.204 | 0.021–0.037 | 0.146–0.246 |
| Pooled from 10 FWPs, applied to 30 ESNs (node light + mesonet wind) | 0.151 | 0.210 | 0.277 |
| Same + 14-day roving aspirated co-location at each ESN | 0.112 | 0.045 | 0.181 |

An uncalibrated node light sensor is fine for self-training, because its gain folds into the fitted coefficient. The wind dependence, however, cannot be identified without some ventilation variable. Dropping it leaves sunny-calm errors near 0.38 K.

**Label bias passes straight through.** A 0.08 K label bias at 900 W/m² raises the 90th-percentile site bias to 0.048 K. A 0.30 K bias (a DIY duct with 120–300 s bursts) yields 0.19 K. A 0.80 K bias (30 s bursts) yields 0.52 K, and a sunny-calm RMSE of 0.90 K, which is worse than no correction [SIM].

A single-channel intermittent design measures the passive reading in a stagnant, sun-heated duct between bursts. That is the weakest option: a fan-off excess of 0.9–1.6 K median, plus 0.18–0.29 K sub-sampling error at 15–30 min spacing. It also sits closest to an active patent (below).

The FWP should therefore carry **two channels**:
- a continuous aspirated channel, which is the FWP's own temperature record;
- the standard passive shield, which exists to train the ESN prior and to detect duct or shield soiling.

### Transferability: per-node training absorbs the site; pooling does not

Gubler and colleagues found that low-cost-shield "biases varied between reference sites" in Bern ([Gubler et al. 2021](https://core.ac.uk/download/395399276.pdf)) [MEAS]. Their 82.8 % figure for bias variance explained by sun and wind is the maximum at one site; other sites ranged 0.385–0.647. White surfaces raise shield solar loading 1.2–2.3× relative to grass ([Hubbard et al. 2001](https://core.ac.uk/download/322974631.pdf)) [MEAS].

In the synthetic network, the pooled model leaves a 90th-percentile site bias of 0.15–0.27 K. Per-node self-training leaves 0.02 K [SIM]. The pooled figure depends on the assumed spread of sheltering (0.25–1.0) and albedo (0.85–1.3). Site bias is exactly the quantity that corrupts treatment–control contrasts.

The structure that follows is hierarchical:
- per-node self-training wherever labels exist;
- for ESNs, a network prior with short roving-head co-location;
- a ventilation variable at each node;
- an albedo or snow term for winter, because a summer-trained model cannot see the reflected-radiation regime.

### Prior art read at claim level

Selective aspiration is not new. Richardson and colleagues proposed a "part-time aspirated" multiplate shield in 1999. It cut low-wind night error from 1.6 to 0.3 °C ([Richardson et al. 1999](https://pure.psu.edu/en/publications/minimizing-errors-associated-with-multiplate-radiation-shields/)) [MEAS]. Three patents bear on the design:
- **Davis US6247360** claims a draw-through aspirated shield and a solar-cell-plus-battery fan whose speed follows the sun. It is expired ([Google Patents](https://patents.google.com/patent/US6247360)).
- **CN102200590B** claims irradiance-modelled fan-speed adjustment with fixed error-compensation grades. It is active to 2030, China only ([Google Patents](https://patents.google.com/patent/CN102200590B/en)).
- **Iotopon US11525745B2** claims computing a radiation-corrected temperature from **one sensor read at two air speeds**, using predetermined speed and radiant-power ratios. It is active in the US to 2039 ([Google Patents](https://patents.google.com/patent/US11525745B2/en)).

An intermittent single-channel architecture that computes corrected temperature from fan-on and fan-off readings reads closely on Iotopon and needs professional review before any product claim. This is not legal advice.

What remains plausibly original is a **method and validation** contribution [HYP]:
- continuous self-labelling of a node's passive shield from a co-housed aspirated channel, with the residual trend serving as a soiling or blockage detector;
- mains FWPs as distributed label sources for a hierarchical ESN prior, validated out-of-site, which no corrected-shield study found has done;
- transient-aware label acceptance, using fitted τ, tach and wall temperature.

The defensible framing is "first quantified validation of", not "invention of".

### Validation: three stages with pre-registered gates

**Stage 1 (bench, 1–2 days, about $100–250 [EST]).** Run step tests at 30/50/100 % PWM and a lamp test at 300/600/950 W/m², measured with an SP-510 thermopile.
- Accept a duct only if its mean fan-on residual is ≤0.05 K and its maximum ≤0.10 K at 950 W/m².
- Reject the 1.6 mm breakout for burst use if τ63 > 10 s at 1.5 m/s.
- Treat lamp results as a ranking only, because lamp spectra differ from sunlight.

**Stage 2 (field, ≥6 weeks from early March 2027).** Co-locate 3–5 prototypes with an Apogee TS-110-SS ([Apogee](https://www.apogeeinstruments.com/ts-110-ss-12-v-aspirated-radiation-shield-thermistor-included/), $530 [PRICE 28 Nov 2026]), an SP-510 ($385) and a low-wind anemometer.
- Stratify by irradiance and wind bins.
- Continue until the sunny-calm bin (S > 600 W/m², U < 1.5 m/s) holds ≥48 independent 30-minute blocks. That is the count that pins RMSE to ±20 %, since SE ≈ RMSE/√(2n) [CALC].
- Accept a duct at |bias| ≤ 0.05 K, RMSE30 ≤ 0.08 K, and sunny-calm P95 ≤ 0.15 K.
- Abandon bursts if settled-burst labels show a sunny-calm bias > 0.1 K.

**Stage 3 (May–June).** Train at open turf and test at a shaded yard, in both directions. Pooled ESN corrections are acceptable only if |site bias| ≤ 0.1 K both ways.

**Caveats.** The heater-τ input's 20 % noise is assumed, not measured. No study gives measured low-speed (0.5–2 m/s) performance for a small double-walled duct. The model omits sunlit outlet hardware, fan-wake recirculation and soiling. Plan to 0.03–0.08 K for good ducts, the band of the TS-100 inter-model agreement and of Thomas & Smoot ([TS-100 manual](https://s.campbellsci.com/documents/au/manuals/TS-100.pdf); [Thomas & Smoot 2013](https://api.crossref.org/works/10.1175/JTECH-D-12-00044.1)) [MEAS].

## 2. The heater pulse is a wetting probe first and a ventilation index only on an isolated mount

### The real thermal system is a 50 K die spike riding on a millikelvin board tail

**Heater limits.** The SHT4x heater runs at 200, 110 or 20 mW, for 0.1 or 1 s. The maximum on-time is 1 s, the duty cycle must stay below 10 %, and the measurement is taken *while the heater is still on*. Supply current reaches 100 mA maximum at 200 mW ([SHT4x datasheet](https://sensirion.com/media/documents/33FD6951/6A7C10A0/HT_DS_Datasheet_SHT4x_V7.3.pdf)) [SPEC].

**The anchor measurement.** Sensirion's creep note tabulates end-of-pulse rises on 1.5 mm FR-4 with the die pad unsoldered. They reach **29 K at 200 mW for 0.1 s and 50 K at 200 mW for 1 s** ([Sensirion creep note](https://sensirion.com/en/media/documents/A88858C9/629626D4/Application_Note_Creep_Mitigation_SHT4x.pdf)) [MEAS]. Sensirion recommends a PCB cutout, a thin low-capacity board and an unsoldered die pad ([decontamination note](https://sensirion.com/en/media/documents/FEE9F039/65D6156F/HT_AN_Heater_Decontamination_SHT4x.pdf)) [SPEC].

**The calibrated model.** An approximate Bayesian calibration of a die + package + two-layer radial-board model accepted 1,148 of 40,000 prior draws against those two points [SIM]. Its parameter estimates:
- die capacity C_D ≈ 3×10⁻⁴ J/K;
- package capacity ≈ 1.1×10⁻³ J/K;
- die-to-board resistance ≈ 213 K/W.

The resistance is consistent with the datasheet's simulated 225–258 K/W. An Adafruit 5665 breakout, by contrast, holds about **1.6–1.9 J/K** of board heat capacity [CALC from its 1.7 g mass and size ([Adafruit 5665](https://www.adafruit.com/product/5665))].

**The earlier model was wrong.** The single "C = 0.3 J/K" lumped capacity of the earlier report is wrong in both directions. It predicted a 0.65 K rise, about 70× too small at the die. Its decay constants (75/44/33/19 s) roughly match the breakout's slow tail (76/44/20 s) only by coincidence.

### Separated objectives get different verdicts

The flow-sensitive signal on a breakout board is a slow tail of only **≈25–75 mK at 30 s**. The end-of-pulse rise is almost flow-blind: −0.1 to −0.5 K per ln U, against a 27 K unit-to-unit spread [SIM]. Outdoors, ambient fluctuation buries that tail. Under assumed fluctuation levels of 0.01/0.05/0.20 K (calm night, overcast, sunny), the SD of ΔT(30 s) is about 11/54/215 mK, against a signal of 23–75 mK [SIM]. This is why the in-shield ambient fluctuation spectrum is the single most important quantity to measure.

Two changes make the signal usable:
- **A thermally isolated mount** (slotted tab or flex) raises the flow-sensitive die reading 3 s after the pulse from about 0.4 K to about 8–10 K.
- **A pulse train** (1 s every 20 s, 5 % duty) turns the board into a constant-average-power anemometer. On the breakout, the trough rise is 388 mK at 0.2 m/s and 63 mK at 6 m/s.

| Objective | Verdict | Key numbers |
|---|---|---|
| Fan stall or unpowered fan | Feasible, but the **tach line does it better** (2 pulses/rev; a locked rotor gives a static output ([Noctua PWM white paper](https://cdn.noctua.at/preview/media/Noctua_PWM_specifications_white_paper.pdf))) | Pulse-train AUC 0.92–1.00 [SIM] |
| Blocked duct with a spinning fan | Heater's unique value; nightly pulse train | Tach blind to it |
| Passive-shield obstruction | Marginal; confounded by natural in-shield flow changes with external wind | AUC 0.70–0.76 sunny on breakout; 0.89–0.996 on flex [SIM] |
| Wetting, condensation, icing | **Most robust**. Use the 0.1 s pulse: 1 µL of water cuts ΔT_end from 29.2 to 10.4 K, and RH_end reads 4–15 % when dry (near 100 % when wet is assumed, untested) | Strong prior art |
| Quantitative in-shield ventilation | Only with per-unit calibration and an isolated mount: σ_lnU ≈ 0.15–0.3 above 0.5 m/s, about a factor of 2 below | [SIM] |
| External wind speed | Reject; it needs a per-site shield transfer function | — |
| Radiation-correction covariate | An ablation in Concept A, not a claim | — |

The data cost is small:
- **One 1 s pulse** invalidates about 1–3 minutes of T/RH on a breakout, consistent with Sensirion's "about 1 min" recovery.
- **A nightly 10-minute train** loses about 0.9 % of temperature data.
- **Lifetime heater-on fractions** stay at 0.03–0.04 %, far below the 10 % limit.

### Prior art makes this an application, not an invention

- **US 7,201,049** ("pulsed thermistor sensor", lapsed 2019) claims heating a thermistor briefly and computing mass airflow from the decay time constant ([Google Patents](https://patents.google.com/patent/US7201049)).
- **The ADI TMP12** pairs an on-chip heater with a sensor to warn of "cooling system failure" ([TMP12 datasheet](https://docs.ampnuts.ru/analog.com.datasheet/tmp12/TMP12.pdf)).
- **Sensirion's own 2004 SHT1x datasheet** verifies "proper functionality of both sensors" by comparing readings before and after heating ([SHT1x/7x v2.02](https://archive.eol.ucar.edu/docs/isf/facilities/isff/tram/doc/sht75.pdf)).
- **Denso US 7,176,700**, now expired, and **Hitachi/Astemo US 10,401,314**, active to about 2036, claim heater-based humidity self-diagnosis ([US7176700](https://patents.google.com/patent/US7176700); [US10401314](https://patents.google.com/patent/US10401314)). The claims of US 10,401,314 were not read.

What remains is a modest contribution:
- an open, validated dataset of SHT4x heater transients versus mount and air speed (none was found);
- a field-validated shield-health index with measured ROC curves.

### An experimental programme that can kill the idea cheaply

The programme runs about 10–12 weeks and costs about $350–900 [EST]:
- at least 36 sensors in three mount classes (breakout, isolated tab or flex, AD1F membrane);
- a 0.5–1 Ω shunt to measure the energy of each pulse.

| Phase | Setup | Acceptance | Rejection |
|---|---|---|---|
| Phase 0, still-air box | 6 commands × 20 replicates | Pulse-to-pulse tail CV ≤ 5 % | CV > 15 % abandons tail-based metrics |
| Phase 1, PC-fan tunnel, 0–6 m/s | 3 orientations, 3 temperatures | Per-unit calibrated σ_lnU ≤ 0.3 over 0.3–3 m/s | σ_lnU > 0.5 demotes ventilation to a categorical index |
| Phase 2, in-shield fault and wetting injections | — | Wetting sensitivity ≥ 95 % at ≤ 1 % false alarms | Obstruction AUC < 0.8 drops shield-obstruction detection |
| Phase 3, field, ≥4–6 weeks | Unheated reference sensor in each shield | ≤ 1 false alarm per node-month, and ≥ 10 % RMSE gain before the index enters Concept A | — |

The first field deliverable is the in-shield ambient fluctuation spectrum.

Phases 0–2 fit before late January. The design implication is immediate: **put the SHT45 on a slotted or flex tip in the rev-A core PCB**. The tip helps Concept A's time constant, Concept B's signal and Sensirion's own heater guidance at negligible cost.

## 3. Only an artefact-free instrument at the site separates true site differences

### The estimand and the error terms, classified by what they travel with

The estimand must be **true air temperature at the sensor point**. Whether that point represents the yard is a siting and metadata question, which no instrument comparison at the point can answer. The model reading for head h, in shield unit k, at site s and time t is:

y = μ(t) + τ(s,t) + c_h(t) + R(k,s,t) + e0(s) + ε

| Term | What it is | Travels with |
|---|---|---|
| τ(s,t) | The site signal, the true air temperature | The site |
| c_h(t) | Chip bias plus drift, jumps and transport damage | The head |
| R(k,s,t) | Radiation error: a shield-unit factor a_k multiplied by site exposure (sun fraction, reflective surroundings, sheltered wind) | The factor a_k with the shield; the exposure with the site |
| e0(s) | Static installation artefact | The site |

Because R is **multiplicative**, moving shields separates a_k from exposure only if the weather driver is also modelled. Because e0 and exposure stay with the site, every swap design leaves them confounded with τ.

The GUM and its Monte Carlo supplement are the right frameworks for propagating the skewed radiation term ([JCGM 100](https://www.bipm.org/documents/20126/2071204/JCGM_100_2008_E.pdf/cb0ef43f-baa5-11cf-3f85-4dcd86f77bd6?version=1.24&t=1775224054694&download=true); [JCGM 101](https://www.bipm.org/documents/20126/2071204/JCGM_101_2008_E.pdf/325dcaad-c15a-407c-1105-8b7f322d651c?version=1.22&t=1775224331867&download=true)) [STD].

### Rank tests settle the identifiability question

A contrast is estimable if and only if it lies in the image of the design's information matrix. A block design is connected exactly when its incidence graph is connected ([Cameron, Block designs](https://webspace.maths.qmul.ac.uk/p.j.cameron/design/encyc/topics/bd.pdf)) [STD]. Applying this to six sites over four periods gives a sharp table [CALC]. Each cell counts how many of the 15 site or head pairs have an estimable contrast.

| Design | Chip differences | Chip vs reference | **True site differences** | Site total (g + e + r) |
|---|---|---|---|---|
| Head swaps, site differences constant | 15/15 | 0 | **0** | 15/15 |
| Head swaps, site differences **varying by period** | **0** | 0 | 0 | **0** |
| Whole-instrument swaps | 0 | 0 | 0 | 0 (only g + e) |
| Hub co-location before and after | 15/15 | 15/15 | 0 | 15/15 |
| Travelling reference visit | 0 | 0 | **15/15** | 0 |
| Rover + hub + reference, or + validated aspirated duct | 15/15 | 15/15 | **15/15** | 15/15 |

**Head swaps work only by assuming site differences are constant across periods**, which is exactly what weather and seasons break. Simultaneous same-air co-location is a block of size two, and it stays identified under any site variation.

Comparison topology also matters. Treat each comparison as a unit resistor; then Var(b̂_i − b̂_j) = σ² × effective resistance ([Bailey & Cameron](https://arxiv.org/abs/1111.3768v1)) [CALC]. For 40 residents, a leapfrog chain averages 14.5 resistance units against 2.0 for a star of petals returning to the hub. **Rovers must close every petal at the hub**, as ISO/IEC 17043 sequential schemes require items to be "checked at specific stages" ([ISO/IEC 17043:2023](https://www.mofe.gov.bn/Shared%20Documents/SDT%202024/ISO_IEC%2017043;2023%20ed.2%20-%20id.80864%20Publication%20Word%20%28en%29.pdf)) [STD].

### Monte Carlo: chips are easy, exposure is the residual

The base case is N = 40 sites with 200 replicates under assumed distributions (see Section 13). It shows that hub co-location fixes chips but leaves the sunny-hour error untouched [SIM].

| Design | All-hours site-difference RMSE | Sunny hours (S > 500 W/m²) |
|---|---|---|
| None (factory) | 0.100 K | 0.160 |
| Hub co-location before and after | 0.064 | 0.140 |
| Quarterly head swaps | 0.079 (**0.134 when site differences vary seasonally**) | 0.149 (0.195) |
| Summer travelling-reference visit, 7 days | 0.041 | **0.024** |
| Winter + summer visits | **0.026** | 0.028 |
| FWP aspirated duct + hub + rover | 0.023 | 0.031 |
| FWP aspirated duct + one summer visit | **0.019** | **0.016** |
| Poor ducts (0.2 K residual, CV 1.0) | 0.055 | 0.113 (0.020 after a visit) |
| ESN with network-mean correction and poor metadata | 0.070 | **0.210**, worse than no correction |

The N = 10 pilot shows the same pattern with wider intervals. A rover adds most value under transport damage: at 15 % damage per transit, swap designs reach 0.11–0.18 K chip error while rover + hub holds 0.037 K.

**Never calibrate to network consensus.** No estimator above uses the network mean as truth. Real 0.4–1 K spatial contrasts are therefore never shrunk.

### Terminology fix: the calibration hierarchy flows downward only

| Level | Instruments | Role and acceptance |
|---|---|---|
| L0 | Accredited lab or national metrology institute | External anchor; certificates on file |
| L1, laboratory reference | Accredited PT100 (±0.03 °C) on an ice-point control chart; salt fixed points cross-checked against an RH reference | Defines truth for the hub |
| L1f, travelling field reference | TS-100-class aspirated shield with two references of a type different from the nodes, plus a pyranometer | Two units agree within 0.05 K; pre/post-season shift within 0.05 K |
| L2, transfer standards | Rover heads | Each petal must close within 0.10 K |
| **L3, validated aspirated working instruments** | **FWP ducts, only after passing a summer visit** | Mean offset ≤ 0.05 K, sunny P95 ≤ 0.10 K, tach OK; revalidate yearly |
| L4 | Passive channels | Daytime contrasts carry an exposure-status flag |
| L5 | Experimental devices | Never calibrate anything |

Aspirated FWP ducts are **comparators**. They supply labelled passive-minus-aspirated differences. They earn L3 status per unit; it is not granted by design. Even commercial aspirated shields lack an absolute radiation standard ("There is no reference standard for the elimination of radiation effects" ([TS-100 manual](https://s.campbellsci.com/documents/au/manuals/TS-100.pdf))). Oklahoma Mesonet chooses field references that differ in type from station sensors "to guard against systematic errors" ([Fiebrich et al.](https://studio.m-anage.com/ams/pdfpapers/69096.pdf)) [MEAS].

For humidity, WMO is explicit: "Published tables of humidities generated by different salts are not a source of measurement traceability" ([WMO ETRP Humidity Part 3](https://etrp.wmo.int/pluginfile.php/97653/mod_folder/content/0/Training%20Material/5_3_Humidity%20Part%203%20Procedures.pdf)) [STD].

### Operations and publishability

The lowest-burden defensible design has four parts:
- hub co-location of every head and duct at deployment and retrieval;
- one or two hand-delivered rover stays per site per year, each a 5-minute plug-in task for the host;
- continuous FWP aspiration, validated by one summer reference visit;
- summer reference visits to a rotating sample of ESNs.

A single reference kit can serve about 11 sites per summer at 7 days each [CALC]. Rover postage at 4× per year for 40 sites would cost about $2.7–4.7k at current USPS rates ([USPS Notice 123](https://pe.usps.com/Archive/NHTML/DMMArchive20261102/Notice123.htm)) [PRICE]. Hand delivery is therefore the realistic mode.

Every ingredient has prior art: mesonet rotation, travelling standards, and rendezvous calibration of mobile sensors ([Delaine et al. 2019](https://core.ac.uk/download/226636832.pdf); [Arfire et al.](https://core.ac.uk/download/148014726.pdf)). No paper found treats the separation of chip bias, exposure artefact and true site difference in a home-hosted network as an estimability problem with field validation. A design-plus-simulation-plus-validation paper looks publishable in measurement-methods venues such as AMT, GI or JSSS, with code and data open. Delaine's review lists "no standard benchmarks" and little shared code among the open problems. The simulation alone is not enough.

## 4. A switched IR-cut pan–tilt camera can carry phenology, shade and snow alongside tracking

### Colour fidelity and night IR need a filter that moves, under host control

GCC (green chromatic coordinate) is G/(R+G+B) over a region of interest, summarised as the daily or 3-day 90th percentile. It is a mature method. Its non-negotiable rule is fixed white balance: "first, and most importantly" in the PhenoCam protocol ([Richardson et al. 2018](https://pmc.ncbi.nlm.nih.gov/articles/PMC5848786)). Midday day-to-day GCC noise at good sites is about 0.004 [MEAS]. A 1 % green-gain drift shifts GCC by about 0.0024, and a 5 % drift by 0.012, which is 17 % of an illustrative seasonal amplitude. **Auto white balance can manufacture phenology** [CALC, assumed canopy values].

NIR leakage in a NoIR camera pulls GCC toward 1/3. An equal NIR term of 30 % of the visible signal halves the apparent amplitude [CALC]. Arducam warns that daylight colour without an IR-cut filter is "more or less reddish or pinkish" ([Arducam](https://docs.arducam.com/Raspberry-Pi-Camera/IR-Sensitive-Camera-with-IRCUT/IR-Sensitive-Camera-with-IRCUT/)).

A software-switched IR-cut filter resolves the conflict. The StarDot cameras used by PhenoCam capture RGB and RGB+NIR frames about 30 s apart. Camera NDVI from those pairs reached field R² = 0.89. Exposure mismatch was the largest noise source ([Petach et al. 2014](https://dash.harvard.edu/server/api/core/bitstreams/7312037d-3a13-6bd4-e053-0100007fdf3b/content)) [MEAS]. Hobby modules that switch from their own light sensor are unsuitable. On one such module, "software control of the IR-CUT filter is no longer available" ([Core Electronics](https://core-electronics.com.au/5mp-motorised-ir-cut-ov5647-camera-for-raspberry-pi.html.plain.md)). Single-camera NoIR "Infragram" NDVI is qualitative at best. A calibrated route needs two cameras plus a six-target empirical line, which gave R² = 0.90 against a spectrometer at about $400–500 ([Stamford et al. 2023](https://link.springer.com/10.1186/s13007-023-00981-8)) [MEAS].

| Main-camera option | Day colour and GCC | Night mammals | Verdict |
|---|---|---|---|
| Standard IR-cut (Camera Module 3, or the IMX500 AI Camera, which has no NoIR version ([Raspberry Pi camera docs](https://www.raspberrypi.com/documentation/accessories/camera.html))) | Valid with fixed gains | Visible-light limited | **January 2027 default** |
| Host-controlled switchable IR-cut, state logged and verified from image statistics | Valid with the filter in | 940 nm illuminator | Long-term target; confirm an IMX708/IMX477 module with host control |
| NoIR without a switcher | Compressed and confounded | Good | Avoid as the main camera |

For night IR, 940 nm is "invisible to humans and most animals", while 850 nm glows faintly ([Wisconsin DNR](https://dnr.wisconsin.gov/topic/research/snapshot/articles/Oct2025)). In an Eld's deer study, 89 % of animals showed no reaction to IR cameras ([Wildlife Research WR22055](https://publish.csiro.au/WR/fulltext/WR22055)) [MEAS]. Illumination power scales with the square of range, so a 10 m reach needs 4× the power of 5 m [CALC].

### Repeatable presets make pan–tilt compatible with phenology

The camera's instantaneous field of view sets how much pointing error costs:
- **Camera Module 3 standard** (66°) is about 0.016°/px.
- **The Wide** (102°) is about 0.031°/px.
- **One ST3215 encoder count** (0.088°, from 4096 counts per revolution ([Waveshare ST3215](https://www.waveshare.com/st3215-servo.htm))) is about 5 px on the standard lens, or 1.5 cm at 10 m.
- **A 1° hobby-servo error** is about 62 px [CALC].

An SG90 bench test commanded to 45° reached about 30° under default pulse limits ([ServoTest](https://github.com/ZenDevelopmentSystems/LittleArduinoProjects/blob/master/playground/ServoTest)) [MEAS].

The protocol follows from that:
1. Define 5–7 presets per site, each with a reference image and region-of-interest masks. Candidates are a canopy, ground cover, a stewardship planting, the shield fiducial and a snow stake.
2. Visit each preset 3–6 times between 10:00 and 14:00, at fixed colour gains.
3. Register every frame to its reference with ORB/AKAZE plus RANSAC, refined by ECC. Add an AprilTag anchor where texture fails.
4. Reject frames with high registration residuals.

That costs roughly 20–40 frames a day. Those captures yield to active tracking, and the 3-day 90th-percentile product tolerates gaps. PTZ phenology has a precedent, but its repositioning error was never quantified ([Granados et al. 2013](https://escholarship.org/content/qt7c39z3mt/qt7c39z3mt.pdf?t=mucuzz)). Pan–tilt also lets the camera face north for phenology while tracking birds in any direction.

### The camera classifies shade but cannot measure irradiance

The MaRTiny biometeorological station computed shadow maps with 90 % precision ([Kulkarni et al. 2022](https://www.frontiersin.org/articles/10.3389/fenvs.2022.866240/full)) [MEAS]. Dedicated fisheye sky imagers trained against pyranometers still reach only 12.9 % nRMSE ([Campos & Tiba 2020](https://www.mdpi.com/1996-1073/13/24/6719/htm)). A luminance method gave 178 W/m² RMSE ([Dev et al.](https://arxiv.org/pdf/1910.04981)) [MEAS].

The camera's job is therefore to classify the shield as sunlit, partial/dappled or shaded, identify the shading object, and map shade duration. A **diffused, co-calibrated light sensor on the shield** supplies the magnitude. The AS7341 reached adjusted R² 0.991 for PAR against an LI-190 in one calibration ([Bäumker et al. 2021](https://pmc.ncbi.nlm.nih.gov/articles/PMC8152513)) [MEAS].

Canopy openness should be measured once per season with smartphone spherical panoramas. These correlate with DSLR hemispherical photos at R² > 0.9 but are biased +63 % ([Arietta 2020](https://www.biorxiv.org/content/10.1101/2020.12.15.422956.full.pdf)) [MEAS]. One method should therefore be used at every site.

**Snow depth** from a graduated stake reached 4–17 cm RMSE in published field tests, limited by lighting and lens snow rather than resolution ([Bongio et al. 2021](https://tc.copernicus.org/articles/15/369/2021/)) [MEAS].

**Insects are out of reach** for a pan–tilt camera metres away. A 10 mm bee at 10 m spans 2–4 px [CALC]. Insect monitoring needs a dedicated close-range camera ([Bjerge et al. 2024](https://www.biorxiv.org/content/10.1101/2024.04.12.589205.full.pdf)).

### Privacy must be enforced in firmware, not promised in a letter

In a survey of 235 camera-trap projects, 90.1 % captured people, yet only 26.6 % had a procedure in place. Informing locals did not significantly reduce interference (p = 0.28) ([Sandbrook et al. 2018](https://environmentandsociety.org/sites/default/files/key_docs/conservatsoc164481-2464901_065049_0.pdf)) [MEAS].

Biophilia therefore needs demonstrable technical limits:
- firmware pan/tilt "no-look" sectors around neighbours' windows, shown to neighbours in a test sweep;
- static privacy masks applied before any write;
- on-device person and vehicle detection that discards frames or blurs people;
- environmental products stored as derived numbers;
- short raw-frame retention;
- written host consent, plus a neighbour notice with an opt-out;
- 940 nm illumination aimed away from windows.

### Prior art: the ASU patent narrows what can be claimed

**US 12718553 B2** was granted on 25 Aug 2026 to Arizona State University, with Middel and Schneider among the inventors. Every independent claim requires a globe thermometer, UV sensor, anemometer, humidity sensor, thermometer and vision system. The processor must also detect a person, build a binary shadow map and use intersection-over-union to decide whether the person is in shade ([Google Patents](https://patents.google.com/patent/US12718553B2/en)).

A Biophilia FWP that flags only whether its *own shield* is sunlit, without a globe or people analytics, lacks elements of claims 1 and 11. The application published in April 2023 is still prior art for camera shade detection combined with biometeorological sensing. Claims must therefore stay narrow: a shield-located shade state used as a covariate in radiation-error correction, plus fiducial-based tamper and occlusion checks. No prior art was found for either in this limited search.

## 5. Integrated, the four contributions become one self-validating network

Taken separately, each contribution is a combination of known elements:
- A: aspiration-labelled correction;
- B: heater diagnostics;
- C: bias separation;
- D: camera exposure.

Each would make a modest application paper. Integrated, they answer one question that none answers alone: **how can a home-hosted network show, from its own data, that each node's daytime air temperature is trustworthy, and say when it stops being so?**

The integration has a clear causal structure:
1. C defines the estimand and the only designs that identify site differences.
2. A supplies the at-site artefact-free measurement that C requires, through a continuous aspirated duct.
3. C in turn validates A's ducts, through a summer travelling-reference visit that promotes a duct to L3 status.
4. B and the fan tach detect when a duct or shield leaves its validated state: stall, blocked duct, wetting, icing.
5. D labels the exposure regime of each interval (full sun, dappled, shade, overcast) and flags shield occlusion or relocation through a fiducial.
6. The node's passive channel, trained per regime on its own labels, is continuously re-validated against them. The drift of that residual is itself a health signal.

The acoustic self-validation loop in Section 8, where BirdNET detections cue the camera, applies the same logic to biodiversity data. It has the same structure: one sensor generates labels for another, and a reference anchors the chain.

**This is a stronger contribution** because the components close each other's gaps:
- A without C produces labels of unknown quality, and label bias passes straight into corrections.
- C without A cannot reach true site differences at unvisited FWPs between visits.
- B and D without A have nothing to protect.

In the simulation, combining an FWP duct with one summer visit gives **0.019 K all-hours and 0.016 K sunny-hour** site-difference error. Chip-only calibration gives 0.064 K and 0.140 K [SIM].

**The integration adds risk.** Coupled failures propagate: an invalid duct silently corrupts every ESN prior trained from it. Integration claims are also only as strong as their weakest validated link. Three rules contain this:
- each component passes its own pre-registered gate before it feeds another;
- every link keeps a held-out validation stream that is never used in fitting, such as the last 2–3 days of each reference visit or a random 20 % of visited sites;
- publication is staged: the bench and field validation of the duct first, the integrated network paper only after one leaf-on and one leaf-off season.

Framed as "an integrated design and validation for home-hosted networks", the work is defensible. Framed as invention, it is not.

## 6. Cheaper FWPs come from pixels and watts, not from TOPS

### The workload is set by pixels on a small bird

A 15 cm bird at 10 m covers only **53 px across a full 12 MP Camera Module 3 standard frame (66°) and 28 px on the Wide (102°)**. Shrunk to a 640-px detector input, that becomes 7.4 px and 3.9 px [CALC, pinhole model]. The fields of view and the 4608 × 2592 sensor come from Raspberry Pi's specifications ([Camera Module 3](https://www.raspberrypi.com/products/camera-module-3/); [camera docs](https://www.raspberrypi.com/documentation/accessories/camera.html)). At 640 px, whole-frame detection therefore works only within about 2–4 m on the Wide lens or 4–7 m on the 66° lens. Beyond that, the system needs tiling, motion-gated crops at native resolution, or a narrower lens. Slicing-aided inference raised small-object AP by 5–7 % without fine-tuning and by 13–15 % with it ([Akyon et al., SAHI](https://arxiv.org/abs/2202.06934)) [MEAS].

The workload therefore decomposes into five steps:
1. a cheap motion or coarse-detector stage on a low-resolution stream;
2. a nano detector at 5–15 FPS on native-resolution crops;
3. pan–tilt recentering and a full-resolution still;
4. upload of crops only;
5. species classification off-device, for example SpeciesNet's MegaDetector plus EfficientNetV2-M stack ([google/cameratrapai](https://github.com/google/cameratrapai)).

Feeder dwell times of **2.3 s** for chickadees, titmice and nuthatches and **9.0 s** for goldfinches ([Hughes, Mady & Bonter 2021](https://doi.org/10.1002/ece3.8352)) [MEAS] set the frame-rate floor. In a Monte Carlo with per-frame recall 0.6, the probability of an ID-grade still per visit rises with effective detection rate [SIM]:

| Effective detection rate | P(ID-grade still per visit) |
|---|---|
| 0.5 FPS | 0.31 |
| 1 FPS | 0.54 |
| 2 FPS | 0.75 |
| 5 FPS | 0.92 |
| 15 FPS | 0.985 |

**About 5 FPS on the pixels that matter is the practical floor.** Peak TOPS are a poor proxy, and the 8 GB Pi tier is not justified by this workload: nano detectors are 2–6 MB at INT8.

The 66° lens plus pan–tilt roughly doubles pixels on target compared with the Wide. Pan–tilt recovers the coverage the narrower lens gives up.

### Measured platforms fall into three tiers

| Platform | Measured throughput | Power | Price [PRICE 28 Nov 2026] and stock |
|---|---|---|---|
| Pi 5 + AI HAT+ (Hailo-8L) | YOLO26n **70.9 FPS** end-to-end; system power 3.3–3.9 W, estimated ([Dubinsky](https://danieldubinsky.github.io/personal-site/case-studies/yolo26-jetson-vs-hailo/)). User reports describe lower real-world rates ([Hailo community](https://community.hailo.ai/t/low-fps-with-yolov8m-640x640-on-raspberry-pi-5-only-16-fps-vs-130-expected/17313/2)) | Outlet-measured Pi 5: 3 W idle, 8.8 W full CPU; the HAT adds about 3.3 W plus 2–3 W under inference ([raspberry.tips](https://raspberry.tips/en/faq/raspberry-pi-power-consumption-update-2026-all-models-compared)) | Pi 5 8 GB $175 in stock; 2 GB $77.50 **out of stock**; AI HAT+ $76.95–84 |
| IMX500 AI Camera (on-sensor) | YOLO11n at 640: **58.8 ms (≈17 FPS)**; only YOLOv8n and YOLO11n export ([Ultralytics IMX500](https://docs.ultralytics.com/integrations/sony-imx500/)). 30 fps demos at under 10 % Pi CPU ([Tom's Hardware](https://www.tomshardware.com/raspberry-pi/raspberry-pi-ai-camera-review-ai-for-the-masses)) | Not measured; system ≈2.3 W while on [EST] | $77 Adafruit in stock ([Adafruit 6009](https://www.adafruit.com/product/6009)) |
| SG2002 (reCamera) | YOLO11n 640 INT8 at **20 FPS peak, 1.5 W average** ([Seeed](https://wiki.seeedstudio.com/recamera_benchmarking/)) | 1.5 W | Price not readable |
| Luckfox RV1106 (0.5 TOPS) | **No YOLO benchmark**. Toolchain friction is documented ([Luckfox RKNN wiki](https://wiki.luckfox.com/Luckfox-Pico-Pi/RKNN/)) | ≈1.8 W [EST] | $36.99–42.99, variant ambiguous ([Waveshare](https://www.waveshare.com/luckfox-pico-ultra.htm?sku=27985)) |
| Pi 5 CPU (ncnn / ONNX) | YOLOv8n 640 at 20 FPS, inference only, possibly overclocked ([Qengineering](https://github.com/Qengineering/YoloV8-ncnn-Raspberry-Pi-4)); YOLO11n ONNX 147 ms ([Ultralytics Pi guide](https://docs.ultralytics.com/guides/raspberry-pi/)) | ≈5.6 W while on [EST] | as above |
| Pi 4 CPU | YOLOv8n 3.1 FPS; NanoDet 13 FPS | 3.8 W under TFLite load ([Hackster 2024](https://hackster.io/limengdu0117/2024-mcu-ai-vision-boards-performance-comparison-998505)) | Pi 4 2 GB $67.50 **in stock** ([PiShop](https://www.pishop.us/product/raspberry-pi-4-model-b-2gb/)) |
| Pi Zero 2 W CPU | YOLO11n 640 at 0.36 FPS ([MJRovai](https://mjrovai.github.io/EdgeML_Made_Ease_ebook/raspi/object_detection/cv_yolo.html)) | 0.4–0.6 W idle ([CNX](https://www.cnx-software.com/2021/12/09/raspberry-pi-zero-2-w-power-consumption/)) | $17.25–19.05, **out of stock at three US resellers** |
| MCU NPU cameras (OpenMV AE3/N6, Grove Vision AI V2) | 27–30 FPS, but only on 96–192 px inputs ([CNX](https://www.cnx-software.com/2025/03/17/micropython-openmv-n6-and-ae3-ai-cameras-run-on-battery-for-years/); [Molloy](https://derekmolloy.ie/the-openmv-n6-a-micropython-camera-with-a-real-npu/)) | 0.25–0.75 W | AE3 $80 and N6 $120–180, prices conflict |

The Coral USB accelerator is "retired and no longer available" at one distributor ([Core Electronics](https://core-electronics.com.au/google-coral-usb-accelerator.html.plain.md)).

**Stock, not price, is the scaling risk.** On 28 Nov 2026 the Zero 2 W, Pi 5 2 GB and Pi 5 4 GB all showed out-of-stock flags. Software should run on both a Zero 2 W and a Pi 4 host, so units can be swapped.

### Pan–tilt: encoder bus servos, with a power caveat the earlier notes missed

**Bus servos (Feetech-class ST3215).** At $16.99–21.99 each they offer 12-bit position, load and voltage feedback on a daisy-chained UART, and 0.222 s per 60° slews ([Waveshare ST3215](https://www.waveshare.com/st3215-servo.htm)) [SPEC]. A 10° recenter takes about 37 ms, so a 5–15 Hz loop fits.

The same datasheet lists **2.7 A stall current at 12 V, about 32 W per servo**. A low-power host on a 13 W PoE-af budget, or a small Class 2 supply, needs servo torque limits set in firmware and bulk capacitance on the rail, or it will brown out during a jam or wind gust [CALC, self-audit finding]. The 30 kg·cm part is also oversized for a small camera. Bench-test a lower-torque variant.

**Hobby-servo kits.** SG90-class kits ($18–19) suit prototypes only.

**Commercial PTZ cameras.** The Reolink E1 Outdoor ($107.99) has excellent optics. Its 3× tele end puts about 65 px on a 15 cm bird at 10 m [CALC]. But it lacks the ONVIF relative-move commands that third-party closed-loop tracking needs ([Reolink community](https://community.reolink.com/topic/17870/onvif-ptz-support-for-frigate-autotracking)). It is a comparator, not a fleet standard.

**Geotagging.** This needs no GPS:
- host-entered coordinates, stored exactly in private and published at about 100–200 m precision;
- per-observation bearing and elevation from the pan encoder, which give "where in the yard".

### Duty-cycling discards the rare visits that matter most

**Plain duty-cycling.** Against 2.3–9 s dwells, captured visits fall in direct proportion to on-time: 10 of every 30 minutes captures 33 %. For a rare species visiting once a day, the chance of at least one ID still falls from 0.98 to 0.33 [SIM].

**Wake-on-trigger.** Waking a powered-off Linux board cannot catch the triggering visit. A CM5 needs about 7 s to reach the OS ([Raspberry Pi boot-time whitepaper](https://pip-assets.raspberrypi.com/categories/685-app-notes-guides-whitepapers/documents/RP-010196-WP-1-Optimising%20boot%20time%20on%20Raspberry%20Pi%20single-board%20computers.pdf)). The first IMX500 firmware load "can take several minutes" ([AI Camera docs](https://www.raspberrypi.com/documentation/accessories/ai-camera.html)). At 2 visits per hour, trigger-plus-hold saves two-thirds of the energy but yields ID stills for only 15 % of visits [SIM].

**PIR triggers.** PIR is a poor bird trigger: commercial camera traps averaged about 60 % capture at 1 m ([Randler & Kalb 2018](https://doi.org/10.1002/ece3.4240)) [MEAS].

The effective low-power strategy is a **low-watt platform running continuously in daylight**. B-class compute uses about 22 Wh/day and C-class about 17 Wh/day, against 192 Wh/day for an always-on Pi 5 with AI HAT [SIM, partly estimated power]. On-time must be logged as sampling effort for any occupancy analysis.

### Solar: NASA POWER is adopted, and cold and snow, not cloud, set the panel

Three resource estimates conflict:
- **Brookhaven ground record:** long-term December mean 1.61 kWh/m²/day horizontal ([BNL](https://www.bnl.gov/weather/4cast/MonthlySolarIrradiance_files/sheet001.htm)) [MEAS].
- **NASA POWER:** 1.62 horizontal and 2.92 at its 61.5° optimum ([NASA POWER climatology](https://power.larc.nasa.gov/api/temporal/climatology/point?parameters=SI_EF_TILTED_SURFACE,ALLSKY_SFC_SW_DWN&community=RE&longitude=-74.45&latitude=40.5&format=JSON)).
- **PVGIS-ERA5 (2005–2023):** 1.77 horizontal and 3.78 at 60° ([PVGIS MRcalc](https://re.jrc.ec.europa.eu/api/v5_3/MRcalc?lat=40.5&lon=-74.45&horirrad=1&optrad=1&selectrad=1&angle=40&d2g=1&outputformat=json)).

PVGIS is **9 % above the ground record horizontally and about 30 % above NASA on a 60° tilt (25 % at 40°)** [CALC]. Because NASA agrees with Brookhaven, **this report adopts NASA POWER**. Our Hay–Davies transposition ran 11 % above NASA's own tilted climatology, so it is calibrated down to match. Sizing then uses an hourly loss-of-load simulation over 24 winters, which models:
- cold-charge lockout of lithium cells below 0 °C ([Renogy](https://www.renogy.com/blogs/buyers-guide/self-heating-vs-low-temperature-protection-lithium-battery));
- snow cover, using NREL's sliding rule ([NREL/TP 68705](https://www.nrel.gov/docs/fy17osti/68705.pdf));
- shading, anchored to bare deciduous crowns blocking about 35 % of winter sun ([Heisler/McPherson in AUF](https://auf.isa-arbor.com/content/11/1/1)) [SIM].

| December load | PVGIS 60° mean-month | NASA mean-month | **Adopted: NASA hourly LOLP < 5 %, light shade, LFP kept +5 °C, 5-day battery** | Fleet (≈88 % of mixed-shade yards) |
|---|---|---|---|---|
| B or C daylight + environmental core (≈24 Wh/day, 1 W) | 10.6 W | 13.7 W (17.4 W worst December) | **20 W, 133 Wh LFP** | **40 W** |
| E, Pi 5 CPU (≈55 Wh/day) | 24 W | 31 W | ≈45 W | ≈80 W |
| A daylight (≈68 Wh/day) | 30 W | 39 W | ≈60 W | 100–150 W |
| Always-on Pi 5 + AI HAT (192 Wh/day) | 85 W | 110 W | 180 W, 1.07 kWh | 250–400 W |

Mean-month columns use η = 0.60 [CALC]. **PVGIS mean-month sizing understates the NASA mean-month panel by about 23 % and the reliability-sized panel by 2–4×.**

The outage diagnosis matters more than the dataset choice. Simulated outage events had near-normal preceding sunshine (1.7–3.5 kWh/m²/day). During them, 45–88 % of daylight hours were below 0 °C, or the panel was snow-covered for 30–85 % of daylight hours. 35 % of December–January panel energy arrives below 0 °C [SIM].

Keeping the battery about 5 °C above ambient cuts the required panel 2–3×. The cheapest lever is a sun-warmed insulated box, or a chemistry that tolerates cold charging. The LTO cold-charge datasheets conflict ([batteryspace](https://www.batteryspace.com/LTO-1865-Rechargeable-Cell-2.4V-1300-mAh-39A-rated-3.12Wh.aspx); [Nichicon SLB](https://www.nichicon.com/getmedia/7569ca20-9f48-44e9-9705-3beee442ee00/en_SLB01240L151_datasheet.pdf)). For ESNs drawing 0.1 W, 4× Li-FeS₂ AA cells (about 18 Wh, roughly 150 days) avoid the cold-charge problem entirely [CALC].

### A consolidated environmental core and a printed shield cut the shared core by about half

A custom ESP32-C6-MINI board carries:
- an SHT45 on a cabled, slotted tip;
- a BMP390;
- a diffused VEML7700;
- an ATECC608B for signed records;
- an RTC;
- unpopulated ports for a second SHT45 and a fan with tach.

At JLCPCB fees plus 35 % DDP duty it costs **$42 per node at 10 units, $33 at 50 and $28 at 100**, against $47–51 for breakouts [CALC]. The dominant verified parts are the SHT45 ($4.92–6.48 ([Digi-Key](https://www.digikey.com/en/products/detail/sensirion-ag/SHT45-AD1B-R3/16360965))), the VEML7700 (about $1.04–1.44) and the ATECC608B ($0.89–0.90) [PRICE 28 Nov 2026]. The PCB saves only $9 per node at 10 units. The real gains are about 1 h less assembly per node and fewer corrodible connectors.

**Shields.** Cheap passive shields cluster at **1–1.4 °C daytime RMSE**: printed plate stacks, plant saucers, Holden's radshield and PVC tubes ([Lefevre et al. 2026](https://www.mdpi.com/2673-8244/6/3/50); [Theisen et al. 2020, 3D-PAWS](https://amt.copernicus.org/articles/13/4699/2020/amt-13-4699-2020.pdf)) [MEAS]. A ventilated shield 30 cm from a sunlit façade still had ±1.3–1.5 °C 95 % bounds ([Teichmann et al. 2024](https://pmc.ncbi.nlm.nih.gov/articles/PMC10934819/)) [MEAS]. Siting near fences and sheds can therefore defeat aspiration.

**DeFord, Stoll & Pardyjak (JTECH 2025)** remains **closed access**. Its abstract claims only that the 3D-printed aspirated shield performs "as well as passive shields and commercial aspirated shields of significantly higher cost". It adds that "further testing is needed" on robustness ([OpenAlex](https://api.openalex.org/works/doi:10.1175/JTECH-D-24-0006.1)). No design numbers were found. Request the PDF and STL files from the Utah group, or through interlibrary loan, and design to no assumed DeFord number.

**What the energy-balance model says.**
- **The outer surface comes first.** Outer solar absorptance is the dominant passive-shield lever: a 1.2 K span at 800 W/m² and 1 m/s.
- **Aluminium tape inside plates gains almost nothing** (0.08 K), because hot plates then shed less heat.
- **For ducts, intake leakage dominates** (0.07 K span for 0–3 % leakage) [SIM, ±50 % indicative].

**Cost and validation.** A printed 8-plate white-ASA shield (P-8) costs about $7–8 against $130.50 for a Davis 7714. That saves about $6,100 at 50 nodes, contingent on passing co-location. ASA, not PLA, is mandatory: PLA deforms within 30–90 days outdoors ([HardwareX via Hackaday](https://hackaday.com/2022/02/04/3d-printed-radiation-shields-get-put-to-the-test)). Coating ageing can add up to 1.63 °C after five years ([Lopardo et al. 2014](https://iris.inrim.it/handle/11696/29646)) [MEAS], so plan cleaning and replacement.

### Complete-system costs, assembled consistently

The three earlier cost models each covered a different slice. Adding them naively double-counts the mast, USB supply and enclosure. The cost-assembly script rebuilds every architecture from flagged line items. It excludes labour, tax and shipping (except the PCB duty) and adds 10 % spares to fleet totals. Verified prices make up 36–43 % of the midpoint cost for the A and B variants, and 22–25 % for C and E. The rest are estimates, chiefly mounts, domes, brackets and supplies [CALC].

| Architecture (complete, installed) | Per node at 50 | Fleet 10 / 35 / 50 (incl. spares) | Energy | Detection evidence | Main risks |
|---|---|---|---|---|---|
| **FWP-A** Pi 5 + Hailo + CM3, bus servos, PoE+ | $485–832 | $5.5–9.3k / $18.8–32.2k / $26.7–45.8k | 68 Wh/day in daylight; 197 always-on | 70.9 FPS nano-YOLO; enough to tile | Price, heat; Hailo below benchmark in user reports |
| **FWP-B** Zero 2 W / Pi 4 + IMX500, bus servos, host DC | **$331–628** | **$3.8–7.1k / $12.9–24.4k / $18.2–34.6k** | ≈23–27 Wh/day | 17 FPS YOLO11n at 640 | Full-FOV downscale; only YOLOv8n/11n; Zero stock; manual focus |
| FWP-B on PoE-af + splitter | $367–662 | $4.2–7.5k / $14.3–25.7k / $20.2–36.4k | same | same | Servo peaks on a 13 W budget |
| FWP-B on solar (20–50 W, 154 Wh LFP) | $509–835 | $5.8–9.4k / $19.7–32.3k / $28.0–45.9k | 0 grid | same, daylight only | 2–5 % winter downtime in cold, snowy spells; snow brushing |
| FWP-C Luckfox RV1106 + 3 MP | $272–516 | $3.1–5.9k / $10.6–20.1k / $15.0–28.4k | ≈19–23 Wh/day | **None measured for YOLO** | Toolchain; 3 MP; 22 % of cost verified |
| FWP-E Pi 4/5 CPU + motion-gated ROI YOLO | $339–587 | $3.9–6.7k / $13.2–22.8k / $18.6–32.3k | ≈54–58 Wh/day | 5–20 FPS on crops | False motion triggers; Pi 4 too slow ungated |
| FWP-D Reolink PTZ + host (comparator) | $292–517 | — | ≈81–85 Wh/day | 5 MP, 3× zoom; opaque tracking | No relative ONVIF; IP-camera security; lock-in |
| **ESN** shared core + P-8 shield, host USB | **$77–110** | $1.0–1.4k / $3.1–4.4k / $4.3–6.1k | 0.1–0.2 Wh/day | — | Shield unvalidated |
| ESN + eco pack (mic, 2× ALAN, soil moisture + T) | $113–163 | $1.4–1.9k / $4.4–6.4k / $6.2–9.0k | same | — | Probe longevity |

**Shared costs.** These come on top of the per-node figures:
- a reference and calibration kit at **$1,447–1,881**, 89 % verified;
- validation rigs at $640–1,570 [EST];
- outdoor access points for an assumed 20–30 % of hosts, at $179–199 each ([Ubiquiti](https://store.ui.com/us/en/category/wifi-outdoor)).

**Example programmes.**

| Programme | Total, kit and rigs included |
|---|---|
| 10 FWP-B + 10 ESNs | **$6.8–11.9k** |
| 10 FWP-A + 10 ESNs | $8.5–14.2k |
| 35 FWP-B + 35 ESNs | $18.0–32.2k |
| 50 FWP-B + 50 ESNs | $24.6–44.1k |
| 5 FWP-A reference probes + 45 FWP-B + 50 ESNs | $25.5–45.3k |

**Electricity is host-borne and small:** about $2/yr for FWP-B and $18/yr for an always-on FWP-A at 24.64 ¢/kWh [CALC].

**Can the historical $150–250 FWP be approached?** Only for the wildlife subsystem. Compute, camera, pan–tilt and dome cost $117–194 for C, $176–307 for B and $184–266 for E, against $271–463 for A [CALC]. A complete probe adds:
- the environmental core with duct, at $77–111;
- the compute box and mount, at $56–109;
- host-outlet DC power, at $22–101.

That puts the floor near **$270 (C, unbenchmarked) to $330 (B, Zero 2 W in stock, host GFCI outlet present)**. Pan–tilt alone adds $70–129. Removing it would violate the product requirements.

## 7. One board in every shield keeps the ESN a strict and scientifically adequate subset

The strict-subset rule holds by construction. Every node carries the **same board, the same P-8 shield, the same mounting height and the same siting rules**. The FWP only populates additional ports and adds layers: the aspirated duct, the camera and the compute. The table reconciles the requirements scattered across the notes and the earlier report.

| Shared-core element | ESN | FWP | Requirement or metric | Reconciliation note |
|---|---|---|---|---|
| SHT45 on slotted/flex tip, 0.3–0.5 m cable, in P-8 shield at 1.5–2 m over natural ground, ≥1 m from any enclosure | ✓ | ✓ | Relative chip error ≤ 0.03 K after hub co-location [SIM]; PCB τ < 1 s target | The flex tip serves Concepts A and B and Sensirion's guidance at once |
| Heater use | Wetting and creep checks | Same, plus nightly flow-path train | Duty ≪ 10 %; mask 1–3 min after each pulse | Ventilation index is **[HYP]** until Phase 1 passes |
| Diffused light index (VEML7700 or photodiode) at the shield cap | ✓ | ✓ | Per-unit regression against SP-510; log as index, not W/m² | Its gain folds into self-trained coefficients |
| BMP390 pressure | ✓ | ✓ | QC, psychrometrics | Cheap enough to keep |
| RTC + NTP (UTC); ATECC608B signing; secure boot | ✓ | ✓ | Signed 1-min records; ≥ 30-day flash ring buffer | Replaces Feather S3 and FRAM in the earlier BOM |
| Health telemetry (supply, RSSI, resets, heater results) | ✓ | ✓ + fan tach and PV current where used | Triage of emergency visits | Mesonets budget 2–3 emergency visits per site per year ([Campbell Scientific](https://campbellsci.com/mesonets/operation-maintenance)) |
| Fan + tach port and second-SHT45 port | Unpopulated, or populated on an aspirated ESN | **Populated**: continuous duct at 30–50 % rpm | Duct must pass the Section 1 gates to reach L3 | Fan is 0.22 W, not 0.5 W; design for 1–2 m/s |
| Optional eco pack (mic, 2× TSL2591, capacitive soil probe, DS18B20) | ✓ if adopted | ✓ if adopted | On **both or neither** | The mic is shared; processing differs (Leq and rain flag on the ESN, live BirdNET on the FWP) |
| TMP117 like-instrument check | Optional | Optional | — | Price unverified; 26-week lead time; drop from core |
| Wind, IR, globe, PM | ✗ | ✗ (enhanced stations only) | — | Consumer anemometers are too loose; see Section 8 |

**Can a passive-only ESN be scientifically adequate?** Yes, for the claims it can support:
- night, overcast and windy regimes, where corrected relative errors are about 0.04–0.06 K [SIM];
- daily means flagged by exposure status;
- every non-temperature channel.

It is **not** adequate for unflagged sunny-hour contrasts. There the sunny-hour site-difference error stays near 0.14 K under chip-only calibration, and a pooled correction with poor metadata makes it worse (0.21 K) [SIM].

Two upgrades restore adequacy, and both preserve the subset rule:
- **A summer travelling-reference visit** brings the sunny-hour error to 0.025 K [SIM].
- **Aspirating host-USB ESNs** with the same duct. This adds $22–44 of parts and 1.2–1.6 Wh/day [CALC].

The second option is the most powerful single upgrade available for ESNs, because USB-powered ESNs already have the power budget for it. It should be the default for any ESN sited where daytime contrasts matter.

## 8. Sound, night light and soil wetting add the most ecology per dollar

### Placement by device tier

| Rank | Measurement | Placement | Hardware cost | Validity |
|---|---|---|---|---|
| 1 | **Acoustics:** BirdNET presence, Leq/L90 noise, rain QC flag | Mic in the shared core; live BirdNET on mains FWPs; ESN Leq only or duty-cycled clips | SPH0645 $6.95 ([Adafruit 3421](https://www.adafruit.com/product/3421)) plus windscreen | North America at default settings: vocalization precision 0.647, dataset recall 0.696 ([Funosas et al. 2026](https://cobra2.ic.ufmt.br/wp-content/uploads/2026/01/2026-1-perez_schuchmann_marques_global_assessment_birdnet_2026_compressed.pdf)). 50 expert checks per species bring about 80 % of species to ≥90 % precision ([Sethi et al. 2024](https://ueaeprints.uea.ac.uk/102783/1/rba10-sethi-et-al-2024-large-sc.doc)) [MEAS] |
| 2 | **ALAN** illuminance at habitat height | Shared core (2× TSL2591); SQM/TESS-W at 1–3 enhanced stations | ≈$14 ([Adafruit 1980](https://www.adafruit.com/product/1980)) | Firefly and moth thresholds are 0.05–15 lx ([Owens & Lewis 2018](https://pmc.ncbi.nlm.nih.gov/articles/PMC6262936/)). Zenith skyglow of 17–19.5 mag/arcsec² (SQM) is only 5–55 mlx at the ground [CALC], so direct light is the ecological variable |
| 3 | **Soil moisture (relative) and soil temperature** | Shared core; TEROS 10 at 2–4 enhanced stations | Capacitive probe ≈$5–10; genuine DS18B20 | Absolute RMSE 0.054–0.092 m³/m³ even after calibration ([Schwamback et al. 2023](https://pmc.ncbi.nlm.nih.gov/articles/PMC10007478/)), so use for event timing and dry-down. eBay/AliExpress DS18B20s were "all" counterfeit ([Petrich via Hackster](https://www.hackster.io/news/chris-petrich-warns-almost-all-ds18b20-sensors-not-bought-from-authorized-distributors-are-fake-afcc0a8befc5)) [MEAS] |
| 4 | Camera phenology (GCC), shade maps, snow | FWP | $0 incremental | Section 4 |
| 5 | **Precipitation** | External: MRMS radar (gauge-corrected daily MAE 7.2 mm, warm season ([Cocks et al. 2017](https://training.weather.gov/wdtd/courses/rac/flood/choosing-precip-source/story_content/external_files/1525-7541-jhm-d-16-0179_1.pdf))); plus calibrated gauges or CoCoRaHS at enhanced sites | $0 per node | Yard tipping buckets spread −9 % to +8 % and are "not recommended" out of the box ([Krüger et al. 2024](https://gi.copernicus.org/articles/13/163/2024/)) |
| 6 | **Hydrology:** rain-garden drawdown | Specialized, at green-infrastructure sites | Probe at basin base + camera | The NJ criterion is drainage within 24 h ([Rutgers rain garden manual](https://ocean.njaes.rutgers.edu/wp-content/uploads/2024/09/rain-garden-manual-NJ.pdf)) |
| 7–8 | Pollinators (Insect Detect, €530–700 ([Sittinger et al. 2024](https://pmc.ncbi.nlm.nih.gov/articles/PMC10990185/))); bats (AudioMoth at 384 kHz, 43 h on 3×AA ([Lapp et al. 2023](https://mdpi.com/1424-8220/23/11/5254))) | Specialized, rotated | — | — |
| 9 | **PAR / spectral light (AS7341)** | Optional shared core or enhanced station; Apogee quantum sensor as anchor | ≈$50 DIY | 1–5 % error versus an SQ-500 after calibration ([Rahman et al. 2025](https://www.preprints.org/manuscript/202504.1750/v1)) |
| 10 | **Air quality (PM2.5)** | Optional module, for example a winter wood-smoke project | PMS5003 $39.95 | EPA correction cuts RMSE from about 8 to 3 µg/m³ ([Barkjohn et al. 2021](https://amt.copernicus.org/articles/14/4617/2021/)). Fan draw is 45–100 mA, and the dense PurpleAir network already covers neighbourhood scale |
| 11 | Leaf wetness, UV, O₃/NO₂ | Infer, or omit | — | Low value or poor validity |

Context comes from external datasets: VIIRS night lights at about 500 m, NJWxNet soil stations at 5–50 cm ([njweather.org](https://njweather.org/soil)), and eBird priors for BirdNET species filters. Nodes add the sub-pixel, yard-scale signal those products miss.

The shared-core eco pack (mic, two ALAN sensors, soil probe and DS18B20) costs about **$36–53 per node** [CALC from PRICE and EST items].

### Opportunity: a sound-cued camera that validates BirdNET per yard

Audio-steered cameras are prior art in security: Axis cameras turn a PTZ "toward the sound" ([Axis](https://whitepapers.axis.com/en-us/directional-audio-detection)). Bird direction-of-arrival (DOA) arrays are prior art in ecology ([Rhinehart et al. 2020](https://pmc.ncbi.nlm.nih.gov/articles/PMC7381569/); [MAARU](https://dael.euracoustics.org/confs/fa2025/data/articles/000339.pdf)). Tolkova & Klinck reached about 5° mean angular error with a tetrahedral microphone on North American songbird playback ([Tolkova & Klinck 2022](https://par.nsf.gov/servlets/purl/10470622)) [MEAS].

What appears open is a different use:
1. A BirdNET detection plus a 4-mic DOA bearing slews the FWP camera.
2. The camera captures visual evidence.
3. The resulting audio–visual pairs estimate **BirdNET precision per species per yard**.

That automates the Sethi-style 50-validation step, which is the main validity bottleneck of backyard bioacoustics. Citizens review images, which is easier than spectrograms.

Two physical limits apply:
- **Optics.** A ±10° cue suffices to bring a source into a 30° view, but species-level visual confirmation beyond about 10 m needs 15–30° optics [CALC].
- **Foliage.** Visual-confirmation yield under foliage is unknown and must be measured.

Non-confirmation is not a false positive, so precision must be estimated with an occupancy-style detectability model. A patent titled "Microphone array apparatus for bird detection and identification" (US 12063484) exists, but its claims were image-only and unread. Freedom to operate is therefore unknown.

**Pilot gate:** camera-based precision agrees with expert audio review within ±0.1 for species with ≥20 visual opportunities.

### Opportunity: irrigation detection turns a hidden confounder into a covariate

An irrigation event is flagged when three conditions hold together:
- a capacitive-probe wetting step greater than k·σ within an hour;
- zero MRMS rain on the 1 km pixel;
- no acoustic rain flag.

Optional corroboration comes from a lawn probe that does not step, sprinkler hiss on the mic, or camera frames. A 5 mm application raises θ by about 0.05 in the top 10 cm. Probe slope errors of 10–30 % change the step size by only 0.005–0.03 m³/m³, so step timing is robust even though the absolute water content is not [CALC].

The event log supports three uses:
- a covariate in drought and establishment analyses;
- watering feedback to hosts;
- honest "no supplemental irrigation for 30 days" stewardship badges.

Validation compares the flags with host watering logs at 5–10 sites over 4–8 weeks. The prior-art search was minimal, so novelty is tentative.

The acoustic rain flag rests on a 2026 preprint: r ≈ 0.7 with rain rate, weaker at open temperate sites, and a 0.34 event false-negative rate in France ([Xavier et al. 2026](https://egusphere.copernicus.org/preprints/2026/egusphere-2026-3457/)). It should gate other data, never measure rain.

### Privacy rule for audio

Speech must be redacted in memory **before** any audio is written. The standard BirdNET app writes to disk first, so post-filters are too late ([Sage Continuum](https://sagecontinuum.org/science/2026/speech-redaction-at-the-edge)). The redaction recall of that approach is not yet measured. Store detection metadata and DOA by default. Make clip storage opt-in.

## 9. Corrections and qualifications to the earlier report

### Claim-level audit

| Earlier claim | Status | Correction |
|---|---|---|
| "Rivière et al. 2026": five shields, 1.00–1.67 °C daytime RMSE | Numbers verified; **author corrected** | First author is **Lefevre** (Lefevre, Malet-Damour & Rivière, *Metrology* 6(3):50). The reference was a *naturally ventilated* shield, so the errors are relative to a passive reference ([MDPI](https://www.mdpi.com/2673-8244/6/3/50)) |
| Gubler: "82.8 % of bias variance explained by sun and wind" | Overstated | "**Up to** 82.8 %", at one suburban site; others 0.385–0.647 ([Gubler et al. 2021](https://core.ac.uk/download/395399276.pdf)) |
| WMO: 0.1 K required "between −40 and +40 °C"; INFCOM-3 "revises" Annex 1.A | Partly wrong; wrong | Range −80 to +60 °C; 0.3 K required at ≤ −40 °C and 0.1 K above; achievable 0.2 K ([WMO-No. 8, 2018](https://old.wmo.int/extranet/pages/prog/www/IMOP/publications/CIMO-Guide/Prelim_2018_ed/8_I_1_en_MR_clean.pdf)). INFCOM-3 only **endorsed evolving** the annex ([INFCOM-3](https://meetings.wmo.int/INFCOM-3/English/3.%20SESSION%20ARCHIVE/INFCOM-3-d08-2%282%29-EVOLVEMENT-UNCERTAINTY-ANNEX-1A-OF-WMO-NO-8-draft1_en.docx)) |
| Ziter: canopy cooling "up to 10 °F" | Corrected | That figure was within-landscape variability (mean 3.5 °C, range 1.1–5.7 °C), not an isolated canopy effect ([Ziter et al. 2019](https://api.crossref.org/works/10.1073/pnas.1817561116)) |
| Middel et al. 2020, "ERL 15:064008"; reflected shortwave 118–144 W/m² | Citation corrected | ERL **15:064016**; +118 W/m² on average and up to 168 W/m² at noon ([Crossref](https://api.crossref.org/works/10.1088/1748-9326/ab87d4)) |
| Kimball 2020 "not found" | Resolved | It exists (*Atmosphere* 11:335) but tests **unshielded UAV bead sensors**, so its magnitudes do not transfer ([MDPI](https://www.mdpi.com/2073-4433/11/4/335/htm)) |
| TS-100 "within 0.03 °C" and Thomas & Smoot "±0.08 K" | Verified, with qualification | Both are **inter-shield agreement**, not absolute accuracy |
| Solar: always-on FWP needs "about 115 W" | **Wrong** | 192 ÷ 1.61 = 119 W with no losses on a horizontal basis. Adopted sizing: 180 W and about 1.07 kWh at a light-shade yard for LOLP < 5 % (Section 6) |
| Winter: S > 700 W/m² only "after late March" | Corrected | Clear-sky noon passes 700 W/m² around **26 Feb–2 Mar**, and 600 W/m² around 8–11 Feb [CALC] |
| "Ice point plus warm point" for SHT45 heads | **Corrected for safety and validity** | Never immerse electronics. The ice point checks only the sheathed PT100 ([NIST](https://www.nist.gov/pml/div685/grp01/upload/Ice-Melting-Point-Validation-Method-for-Data-Loggers.pdf)). Heads are compared in air |
| Aspirated FWP duct "turns every FWP into an in-situ reference" | **Wrong as worded** | Aspirated **comparator**; L3 status is earned by field validation (Section 3) |
| Bursts of 30 s every 5 min with exponential extrapolation | **Retracted** | Section 1 |
| Heater model C = 0.3 J/K, 0.65 K rise, "τ resolvable at 0.01 K" | **Retracted** | Real rise about 50 K at the die; flow signal 25–75 mK on a breakout; noise-limited outdoors (Section 2) |
| Fan "adds about 0.5 W" and "≥2.5 m/s" | Superseded | 0.22 W fan, 1.3–1.8 m/s at its operating point |
| Lean kit's Davis 7747 as the "reference" | Unverified | No performance data found; not a reference without co-location |
| Pi 5 8 GB in the FWP BOM | Not justified by the workload | 2 GB suffices for detection, or use a B-class host |
| Installed FWP $562–682 | Arithmetic | Upper bound is $686 (or $698 with the duct) |
| Bias "recoverable only to 0.10 K"; MDE tables; MRT, UTCI and RH sensitivities | Verified | Re-run reproduced every value |

### Power and minimum detectable effects: the dangerous terms do not shrink with N

The earlier MDE model assumed independent Gaussian AR(1) pair differences, with no spatial structure, common weather, selection, spillover or drift. The extended model adds all of these [SIM; parameters assumed and bracketed because no published SD of paired suburban-yard differences exists].

The terms that do not average away dominate:

| Bias source | Bias | False-positive rate |
|---|---|---|
| Systematic exposure × weather (treated yards load 0.1 K/SD more; after period 0.5 SD sunnier) | +0.05 K at any N | Raw size reaches **0.67 at 50 pairs**; regression on a reference weather series removes it (size 0.05–0.065) |
| Self-selected hosts with +0.1 K/yr trends | +0.10 K | Size reaches **1.00 at 50 pairs** |
| Drift without head swaps | — | Single-pair MDE rises 0.43 → 0.89 K as drift goes 0 → 0.2 K/yr; it holds near 0.21 K with swaps |

Several further findings shape the design:
- **Spillover.** Shifts the optimal control distance to 50–100 m when effects spill within about 30 m.
- **Several controls per site.** Give diminishing returns. The floor is about 1/√2 of the single-control MDE.
- **HAC tests.** Newey–West HAC SEs on 60 daily values have actual size **0.133**. Pre-register block-mean, AR(1)-GLS or permutation tests instead.
- **Few units.** Synthetic control needs about 20 or more clean donors for 5 % inference (minimum p = 1/(J+1)). Ten FWPs cannot provide that. This follows the small-number inference problems shown by Conley & Taber and by MacKinnon & Webb ([Conley & Taber](https://nber.org/papers/t0312); [MacKinnon & Webb 2018](https://academic.oup.com/ectj/article-abstract/21/2/114/5078969)).
- **Stepped wedge.** A randomized-timing stepped wedge of 10 sites over 5 months reaches an MDE of about 0.13 K, matching a parallel difference-in-differences design with roughly 15–20 sites. It removes selection bias by construction.
- **Regime conditioning.** When the effect itself is regime-specific (f = 0.35 of days), conditioning improves effect/MDE 1.87×. That corrects the earlier "√f rule".

**Per-property boundaries follow** [SIM, Table M].

| Claim at a single property | Effect ÷ MDE60 | Verdict |
|---|---|---|
| A shade sail over the sensor: surface −10 K, shortwave −500 W/m², MRT −20 K | 5–9 | Detectable in 1–3 weeks of regime days |
| Point air cooling under the sail, aspirated, clear afternoons, 30–60 regime days, control 10–100 m away | 2.9 at −0.7 K; 1.2 at −0.3 K | Plausible to marginal; sign uncertain (a shade mesh measured +1 K ([Meili et al. 2020](https://discovery.ucl.ac.uk/10118940/1/1-s2.0-S1618866720307871-main.pdf))) |
| A tree 10–30 m away that does not shade the sensor | about −0.07 K mature, −0.003 K sapling | **Not supportable**, by factors of 3–70 |

The shade-sail case needs an aspirated head, because a shaded passive shield's radiation error drops and would masquerade as cooling.

**Physical effect, attribution, net benefit and credit are separate claims.** Passing one does not license the next.

| Level | Claim | Requires |
|---|---|---|
| L1, physical effect | A detected change | Effect/MDE > 2 and instrument checks |
| L2, attribution | The intervention caused it | Before/after with an unchanged control (BACI), same season, swaps, placebo dates |
| L3, programme effect | An average effect across sites | Randomized stepped wedge and few-cluster-valid inference |
| L4, net benefit | A real improvement overall | Night, winter, persistence and embodied impacts accounted for |
| L5, credit | A payable unit | Additionality, permanence, uncertainty deduction and independent verification |

Physical successes can carry documented side effects. Reflective pavement raised midday MRT by about 4 °C ([Middel et al. 2020](https://dx.doi.org/10.1088/1748-9326/ab87d4)). Cool-pavement albedo fell about 30 % in a year ([Ko et al. 2022](https://iopscience.iop.org/article/10.1088/1748-9326/ac58a8)) [MEAS].

Crediting needs explicit discounting. Verra's VM0047 deems a project ineligible when the 90 % CI half-width exceeds 100 % of the estimate ([Verra VM0047](https://verra.org/documents/vm0047-afforestation-reforestation-and-revegetation-v1-1)). Forest offsets were over-credited by 29.4 % through adverse selection ([Badgley et al. 2022](https://pmc.ncbi.nlm.nih.gov/articles/PMC9299598)) [MEAS]. On that test, a single mature tree's −0.07 K effect would carry a 174 % half-width and be ineligible [CALC].

### Winter validation: what December–February can and cannot test

Clear-sky noon GHI between 21 Dec and 24 Jan is **443–521 W/m²** (Ineichen with climatological turbidity; envelope 363–544 W/m² across models) [CALC, pvlib]. The window therefore has **zero minutes above 600 W/m² on clear days**, and winter cannot validate the sustained high-irradiance regime where Lefevre et al. found the largest biases. Cloud enhancement reaches about 1.3–1.5× clear sky, but only for minutes: maximum durations above 1100 W/m² ran about 230–420 s in the literature ([Lappalainen & Kleissl 2020](https://escholarship.org/content/qt2x93f1fs/qt2x93f1fs.pdf)) [MEAS]. Those spikes vanish into 10–30 min means and shield lag.

**Snow days are the best stress test available.** Huwald measured snow albedo near 0.83 and found multiplate errors "always grow faster" with reflected than with incident shortwave ([Huwald et al. 2009](https://infoscience.epfl.ch/record/140742/files/Huwald%20et%20al..pdf?version=1)) [MEAS]. A January noon over snow puts about 430 W/m² onto a shield's underside, **about 2× summer noon over grass**. Total intercepted shortwave reaches 1.4–1.5× summer noon [CALC, incident-load model of a generic cylinder].

Winter therefore validates:
- offsets, noise and drift;
- the reflected-radiation pathway;
- icing, fan and tach behaviour;
- correction coefficients over 200–520 W/m².

Accelerated lamp tests can rank designs, but spectral mismatch means absolute errors need the March field campaign. Snow-day data must be analysed separately, never pooled into σ_d for MDE.

### Dry calibration procedures

| Procedure | Method | Budget or criterion |
|---|---|---|
| **T1, dry block** | Picnic cooler holding a 6061 aluminium block with drilled air pockets, the PT100 in the centre, and lid-level stirring that does not blow on the sensors. Electronics stay outside, as Sensirion's fixture guidance requires ([Sensirion](https://sensirion.com/en/media/documents/17D5076D/6350F402/Sensirion_Humidity_Sensors_Testing_at_Ambient_Conditions.pdf)). Setpoints: freezer, fridge, room and a 35–40 °C warm box. Latin-square pocket rotation | Accept at ≤ 0.01 K drift per 10 min, then log 30 min. About 0.025 K standard uncertainty per point [EST] |
| **T2, warm and cool points** | Sealed, desiccated bags or tubes in a stirred bath | — |
| **T3, ice point** | For the PT100 **only**, on a control chart | — |
| **RH1, salt jars** | Heads sit in the **headspace** with two SHT85s or a calibrated hygrometer, inside thermally massive, insulated sleeves. Order: LiCl 11.3 %, MgCl₂ 33 %, NaCl 75.3 % ([Greenspan 1977](https://nvlpubs.nist.gov/nistpubs/jres/81A/jresv81An1p89_A1b.pdf)), then K₂SO₄, running dry to wet | Accept at ≤ 0.1 %RH and ≤ 0.05 K drift per 30 min. A 1 K gradient costs about 6 % relative RH near saturation |

Salts are fixed points, not traceability. The traceable anchor is a calibrated reference hygrometer: $145–190 for a 2–3-point ThermoWorks calibration ([price list](https://www.thermoworks.com/pdf/ThermoWorks-Calibration-Price-List.pdf)).

### Patent claims actually read, and sources still blocked

**Claims read** (not legal advice):

| Patent | Status | What the claims cover |
|---|---|---|
| Davis US6247360 | Expired | Draw-through aspirated shield; solar fan |
| Vaisala US5954430 | Lapsed 2011 | Differential-absorptivity sensors, sondes only |
| CN102200590B | Active to 2030, China only | Irradiance-modelled fan speed |
| KR102101441B1 | Active to 2039, Korea and EP | A specific plate-frame geometry |
| WayBeyond US11815652B2 / US12147006B2 | Active to 2040 | Require *fan-less* louvred multi-sensor units in a **mesh** |
| Iotopon US11525745B2 | Active to 2039 | Two-speed single-sensor correction |
| ASU US12718553B2 | Active to 2045 | Globe, UV, anemometer, vision plus people-in-shade IoU |

The WayBeyond claims matter for ESN networking. A passive ESN mesh carrying a CO₂ sensor would approach '652 claim 1. A Wi-Fi star avoids it ([Google Patents](https://patents.google.com/patent/US11815652B2/en)).

**Not read:**
- US 10,401,314 (heater self-diagnosis);
- US 12063484 (bird microphone array);
- EP1830165A1;
- KR claim 11 in full.

**Resolved sources:** Kimball 2020; Schmidlin 1986 (NASA TP-2637); the "Lee 2018 KRISS" paper, which is actually Lee et al. 2022 ([AMT 15:2531](https://amt.copernicus.org/articles/15/2531/2022/)); Ziter; Middel; Ko 2022; WMO 2018; INFCOM-3.

**Still blocked:**
- the numeric results of DeFord 2025 and Gunter 2025 (Tempest: biases positive and wind "high", magnitudes unknown ([Crossref](https://api.crossref.org/works/10.1175/JTECH-D-24-0133.1)));
- the 2024 WMO Annex 1.A values;
- ISO 7726 Class S MRT accuracy.

## 10. A validation programme ordered by information value

**How the experiments are ranked.** Each experiment is ranked by the size of the decision it unlocks, divided by its cost and time. The first five can run in December on a few hundred dollars of equipment, and they decide most of the January hardware. Each has explicit pass and fail criteria.

**Equipment reused throughout.** Most experiments draw on one shared kit:
- the PT100 reference;
- the SP-510 thermopile pyranometer;
- the TS-110 aspirated shield;
- one lamp;
- a PC-fan tunnel with a hot-wire anemometer;
- the dry-block calibrator.

| # | Experiment (when) | Apparatus and reference | Variables | Acceptance / rejection | Cost [EST unless PRICE] | Failure modes and alternatives |
|---|---|---|---|---|---|---|
| 1 | **Duct bench: step and lamp tests** (Dec, 1–2 days) | Warm box; lamp at 300–950 W/m² on an SP-510; shaded aspirated SHT45 or PT100 | Duct type (single-wall, foil-lined, thin-wall); breakout vs flex tip; PWM 30/50/100 %; burst length | Accept a duct if fan-on residual mean ≤ 0.05 K and max ≤ 0.10 K at 950 W/m². Reject the breakout for bursts if τ63 > 10 s at 1.5 m/s | $100–250 | Lamp spectrum and IR bias absolute values: use a water filter and treat results as a ranking; spring sun decides |
| 2 | **Compute bake-off: recall vs pixels, throughput, latency** (Dec, 2–3 weeks) | 12 MP feeder footage at 2/5/8/12 m, 1–2k labelled birds; 1000-frame timing protocol | Platform A/B/C/E; input mode (full-FOV, crops, tiles); lens 66° vs 102° | Cheapest platform with ≥ 90 % visit detection, ≥ 70 % ID-still yield vs reference, ≥ 5 effective FPS, recenter < 0.5 s, build < 1 day | $150–300 for candidates | Small December species set: extend with public datasets. If B fails, use A at all 10 |
| 3 | **Heater Phase 0: still-air transients** (Dec, 1 week, before the rev-A order) | Foam box, shunt-measured pulse energy, unheated reference sensor | Mount (breakout, tab, flex); 6 heater commands | Tail CV ≤ 5 %. CV > 15 % abandons tail metrics | Part of $350–900 | I²C behaviour during heating: check on the bench |
| 4 | **Hub calibration of all heads** (Dec–Jan) | Dry block T1; salt jars RH1; PT100 on an ice-point control chart | 4 temperature setpoints, 4 RH points, pocket rotation | ≤ 0.025 K per point; heads outside the SHT45 spec are rejected | Kit $1,447–1,881 [PRICE+EST] | Block gradient: measure by rotation |
| 5 | **Pan–tilt repeatability, tracking, power, cold soak** (Dec–Jan) | Printed bird target on a slider at 5/10 m; AprilTag preset returns ×50; freezer at −10 °C | ST3215 vs SG90; torque limit; dome heater | Registered preset error within ROI tolerance; no brown-out at the limited stall current; boots and focuses at −10 °C | ≈$50 | Backlash, dome fogging: use a 7.4 V variant or a lower-torque servo |
| 6 | **Winter hub co-location (14 d) + σ_nat and σ_inst** (Jan–Feb) | All heads on one open-turf rack beside the TS-110 | Night, windy and overcast hours | Chip offsets known to ≤ 0.03 K. Re-run the MDE model with the measured σ values | $0 extra | Low irradiance limits shield coefficients; this is a known limit |
| 7 | **Compute field A/B at feeders** (Jan–Feb; winter feeders are busy) | Two candidates at one feeder plus phone-video ground truth | Distance, species | As #2, measured in the field | $0 extra | Weather downtime |
| 8 | **Heater Phases 1–2: tunnel and fault injection** (Jan–Feb) | PC-fan tunnel, 0–6 m/s, hot-wire reference; mesh, plug, thread webs, droplets, icing | Speed, orientation, temperature, fault | Ventilation claim only if σ_lnU ≤ 0.3; wetting sensitivity ≥ 95 % at ≤ 1 % false alarms | Part of $350–900 | Vane anemometers stall below about 0.3 m/s: use a moving-carriage method |
| 9 | **Snow-day reflected-radiation test** (opportunistic) | Rack + SP-510 up and down | Albedo, wind | Fits the albedo term; analysed separately | $0 | Few snow days (about 5 per December–January [SIM]) |
| 10 | **Spring field co-location: shields and ducts** (early Mar–Apr, ≥ 6 weeks) | 3–5 prototypes, P-8, Davis 7714, saucer stack, TS-110, SP-510, low-wind anemometer | Shield; duct mode; input set; S × U bins | Duct: \|bias\| ≤ 0.05 K, RMSE30 ≤ 0.08 K, sunny-calm P95 ≤ 0.15 K (promotes to L3). P-8 must match the Davis 7714 within 0.1 K sunny-calm after correction. Bursts dropped if sunny-calm bias > 0.1 K | $0 extra | Extend until ≥ 48 sunny-calm blocks. Borrow a sonic anemometer |
| 11 | **Acoustic DOA + camera pilot** (Apr–Jun, 2–3 FWPs) | 4-mic array; speaker playback at 5–40 m beside a house wall | Bearing, range, foliage | Camera precision within ±0.1 of expert audio review | $40–120 | Mirror bearings, low yield |
| 12 | **Out-of-site transfer + summer reference visits** (May–Aug) | Reference kit rotated about 11 sites per summer | Pooled vs self-trained models | Pooled ESN correction \|site bias\| ≤ 0.1 K both ways; otherwise ESNs need visits or aspiration | $0 extra | Kit capacity: borrow a second reference |
| 13 | **Irrigation detection** (Apr–Jun, 5–10 sites) | Host watering logs, MRMS | — | Precision and recall reported; ambiguity on convective days | $0 | Sub-pixel convective rain |

### The January 2027 deployment architecture versus longer-term development

**The January architecture** should be frozen around 13 December, after experiments 1–3. Its building blocks:
- **FWPs.** About 10 probes, B-class (an in-stock Pi 4 2 GB or a restocked Zero 2 W, plus the IMX500 AI Camera, which is 66°, standard IR-cut and daylight-only) if experiment 2 passes. One or two A-class reference probes go at the richest hotspots.
- **Pan–tilt.** Encoder bus servos with firmware torque limits, inside a dome, behind no-look sectors and privacy masks.
- **Environmental core.** On every node: cohort 1 built on breakouts on a carrier, while a rev-A custom board and a slotted or flex sensor-tip panel are ordered in the first week of December. The P-8 shield goes everywhere, with 2–3 Davis 7714 comparators.
- **Aspirated channel.** A continuous low-speed foil-lined duct with tach on every FWP. It is explicitly labelled a **comparator, unvalidated** until experiment 10.
- **Power.** Host-outlet low-voltage DC or PoE. Solar only where nothing else exists.
- **Calibration.** Dry-block and salt hub calibration plus a 14-day winter co-location.

Winter deployment then delivers offsets, drift baselines, σ_d and ρ, uptime, failure modes, workflow evidence and detection yield. It does not deliver summer radiation-error claims.

**Longer-term development** follows only after the spring evidence:
- a custom-PCB rev B for cohorts 2 and later;
- an isolated heater mount;
- a host-switched IR-cut camera with 940 nm night mode;
- the acoustic DOA array and BirdNET self-validation;
- the eco pack;
- aspirated ESNs where daytime contrasts matter;
- a fixed second phenology camera at 2–3 reference FWPs;
- solar variants for hosts without power;
- the integrated methods paper, after one leaf-on and one leaf-off season.

## 11. Buy the calibration chain now, decide compute in December, and defer volume

There is no committed budget, so procurement is staged. Each stage buys only what the next decision needs. Prices were seen on 28 Nov 2026 unless marked as estimates.

### Buy now (by about 5–10 December)

| Item | Quantity | Cost |
|---|---|---|
| Accredited PT100 reference ±0.03 °C ([ThermoWorks](https://www.thermoworks.com/Reference-Thermometer)) | 1 | $359.10 |
| Apogee TS-110-SS aspirated shield with thermistor | 1 | $530 |
| Apogee SP-510-SS thermopile pyranometer ([Apogee](https://www.apogeeinstruments.com/sp-510-ss-upward-looking-thermopile-pyranometer/)) | 1 | $385 |
| Sensirion SHT85 references | 2–4 | $73–146 |
| Salts, gasketed jars, cooler, aluminium block, stirring fan | — | $100–270 [EST] |
| Bench rig for experiment 1 (lamp, warm box, enclosure) | — | $100–250 [EST] |
| Heater Phase 0 parts (bare SHT45 chips $5.10–6.48, flex/tab panel, shunts) | ≈12–36 sensors | $100–300 [EST] |
| Compute bake-off: AI Camera $77, Pi 4 2 GB $67.50, CM3 standard $29.25, Luckfox Pico Ultra + SC3336 ≈$53, 2–4 ST3215 at $16.99–21.99, driver | 1 each | ≈$270–340 |
| Cohort-1 environmental parts with 20 % spares: Adafruit SHT45 at $11.25 (10+), XIAO ESP32C6 at $5.20, ATECC608, VEML7700/BMP390 breakouts, vents, boxes, white ASA filament at $24.99/kg | 12–15 nodes | ≈$800–1,300 [PRICE+EST] |
| Rev-A custom core order, including the sensor-tip panel | 10–20 boards | ≈$450–850 [CALC] |
| 40 mm 5 V tach fans (Noctua-class) | 12–15 | ≈$150–250 [EST; price not verified] |

**The buy-now set totals about $3.3–5.0k.** The reference kit (about $1.45–1.88k) is useful whatever the later decisions.

### Decide with evidence (December to March)

| Decision | Evidence that settles it | Money at stake for 10 FWPs |
|---|---|---|
| Compute platform: B vs A vs E | Experiments 2 and 7 | Wildlife subsystems ≈$1.8–3.1k (B) vs $2.7–4.6k (A) |
| Duct design and burst-vs-continuous | Experiment 1 | Small; it fixes the FWP core design |
| Cohort-1 shield: P-8 ($7–8) vs Davis 7714 ($130.50) | Bench ranking plus winter co-location. Final verdict from experiment 10 | ≈$1.2k for 10; ≈$6.1k at 50 |
| Heater mount: tab vs flex | Experiment 3 | Small; must be settled before the rev-A tip order |
| Servo variant and torque limits | Experiment 5 | Small |
| Power per host: DC, PoE or solar | Site survey | $22–101 vs $58–149 vs $200–308 per node |

### Do not buy in bulk yet

The following should wait:
- **35–50 compute and camera sets.** Stock risk and the bake-off both argue for waiting.
- **35–50 shields or ducts.** Wait for the spring test.
- **PCBs beyond rev A.**
- **Pi 5 8 GB boards.** Not justified by the workload.
- **Hailo HATs beyond 1–3 reference probes.**
- **Industrial microSD cards** ($132–143 each ([Digi-Key](https://www.digikey.com/en/products/detail/kingston-technology/SDCIT2-32GB/28521676))) beyond reference nodes. Use a read-only root on quality consumer cards instead, as Raspberry Pi's resilience guidance recommends ([Raspberry Pi whitepaper](https://pip-assets.raspberrypi.com/categories/685-app-notes-guides-whitepapers/documents/RP-003610-WP-3-Making%20a%20more%20resilient%20file%20system.pdf)).
- **Solar kits** beyond hosts with no power.
- **TEROS 10 probes** beyond 2–4 enhanced stations.
- **PM sensors, wind sensors, IR arrays or a fleet of PTZ IP cameras.**

### Preliminary per-node component list for the leading architecture (FWP-B on host DC, N = 35)

| Block | Contents | Cost per node |
|---|---|---|
| Environmental core | Custom C6 board, P-8 shield, box, vent, cables, diffuser | $57–70 |
| Aspirated comparator | Foil-lined duct, tach fan, second SHT45 on tip, extra arm | $22–44 [EST] |
| Wildlife compute | Host (Zero 2 W $17.25 out of stock, or Pi 4 2 GB $67.50), AI Camera $77–90.15, microSD | $106–178 |
| Pan–tilt | 2× ST3215 $33.98–43.98, driver, bracket, servo rail, dome, anti-fog | $70–129 |
| Enclosure and mount | Hammond 1554K2GY, glands, vent; mast, anchor, arms | $58–111 |
| Power | Class 2 PSU, DC cable, buck, optional GFCI kit | $22–101 |
| **Total** | | **$335–633** |

The optional eco pack adds $36–53.

## 12. What remains uncertain, what was rejected, and what to ask next

### The largest uncertainties, ranked by decision impact

1. **Field performance of a small double-walled duct at 0.5–2 m/s.** No source measures it. The model's 0.01–0.03 K is an optimistic floor; literature ducts span 0.08 K to 0.6 K. Experiments 1 and 10 decide.
2. **σ_nat for paired NJ yards.** This is the natural paired-difference SD, net of instrument error. No published value exists, and every MDE table is bracketed by assumption until the winter pilot measures it.
3. **Recall versus pixels on target for backyard birds with nano detectors.** No published curve was found. The 10–20 px detection and 60–100 px identification thresholds are hypotheses for experiment 2.
4. **The in-shield ambient fluctuation spectrum.** It decides whether heater tails are usable outdoors.
5. **Real power and boot behaviour.** Not measured for the AI Camera, a Zero 2 W pipeline, Reolink cameras, or a Luckfox RV1106 running YOLO.
6. **Absolute solar absorptance of white printed ASA.** This is the single most important passive-shield input. It is measurable cheaply against a white PTFE reference using the pyranometer.
7. **Battery-box temperature rise and LTO cold-charge limits.** Both are estimates or in conflict between datasheets, and both control solar reliability.
8. **About 57–64 % of the midpoint FWP cost is estimated rather than verified.** This is mostly mounts, domes, brackets, supplies and the fan.
9. **Freedom to operate.** Iotopon (intermittent architecture), ASU (if people analytics or a globe are added), US 12063484 (microphone array) and US 10,401,314 (heater self-test) all need professional review before any commercial claim.

### Rejected directions

| Direction | Why rejected | Evidence |
|---|---|---|
| 30 s bursts with exponential extrapolation | Unsettled labels; 23–36 % heavy tails | [SIM] |
| A single-channel intermittent duct as the measurement | Worst accuracy; overlaps Iotopon claims | [SIM]; patent |
| External wind speed from heater pulses | Needs a per-site transfer function | [SIM] |
| Head swaps as the primary bias-separation design | Identify nothing under time-varying site differences | [CALC] |
| Network-consensus calibration | Shrinks real contrasts | [SIM] |
| NoIR main camera without a switcher | Compresses and confounds GCC | [CALC] |
| Infragram single-camera NDVI | Qualitative only | — |
| Camera-derived irradiance | 13–30 % nRMSE even for dedicated sky imagers | [MEAS] |
| Insects from the pan–tilt camera | 2–4 px per bee at 10 m | [CALC] |
| Duty-cycled or PIR-triggered wildlife detection | Loses rare visits in proportion to off-time | [SIM]; [MEAS] |
| Always-on solar FWP | 180–400 W and about 1 kWh, still not outage-free | [SIM] |
| Reolink PTZ as fleet standard | No relative-move ONVIF; security and lock-in | — |
| DIY TDR on nodes | 55–70 ps per 0.01 m³/m³ step | [CALC] |
| Per-node rain gauges | — | [MEAS] |
| PM2.5 and electrochemical gases in the core | — | — |
| Per-property air-temperature credits for trees that do not shade the sensor | — | [SIM] |

Also carried forward from the earlier report: dual-diameter globes, differential-absorptivity beads as a primary method, and lux chips as pyranometers.

### Open questions for partners and next steps

- **Partners.** Will the NJ State Climate Office or Rutgers host a co-location, lend a chilled-mirror hygrometer or a sonic anemometer, or share NJWxNet calibration practice?
- **DeFord design files.** Will the Pardyjak group share the 2025 paper and STL files?
- **ASU group.** Will the group behind MaRTiny and US 12718553 collaborate on the shield-shade covariate? It is the most relevant prior-art group.
- **Camera module.** Does a host-controllable IR-cut module exist for the IMX708 or IMX477 at a usable price?
- **Climatology.** What fraction of NJ summer days are clear afternoons? NJWxNet irradiance could answer this. It sets the regime-conditioning gain.
- **Neighbour privacy.** What legal and consent standard applies to cameras and microphones that can capture neighbours in New Jersey? This was not researched.

## 13. Reproducibility and self-audit

### The accompanying code package

Every [CALC] and [SIM] number in this report is reproduced by scripts in the accompanying code package, **"Biophilia low cost instrumentation development code.zip"**. Its top-level README lists each script, the section it reproduces, its dependencies, seed, run command and runtime.

**Dependencies:**
- python3 (tested 3.13), numpy 2.5.3, scipy 1.18.1;
- pandas 3.0.5 and pvlib 0.16.1, for the winter clear-sky script only;
- pythermalcomfort 4.8.1, for the UTCI re-check only.

All scripts were re-run on 28 Nov 2026. Every saved output was reproduced exactly, except for printed run times, harmless NaN warnings on stderr, and one cost-model output whose saved copy had been truncated and was replaced.

| Section | Scripts |
|---|---|
| §1 | `aspiration_transient.py`, `aspiration_scenarios.py`, `fan_duct_operating_point.py`, `energy_duty.py`, `correction_inputs_transfer.py` |
| §2 | `heater_pulse_model.py`, `heater_pulse_detect.py` |
| §3 | `bias_separation_sim.py` (N = 40 and N = 10, 200 replicates) |
| §4 | `camera_geometry.py`, `gcc_sensitivity.py` |
| §6 | `fwp_power_detection.py`, `solar_sizing.py`, `worst_events.py`, `shield_energy_balance.py`, `core_bom.py`, `cost_model.py`, and the new `architecture_costs.py` |
| §8 | `ecological_measurements_calcs.py` |
| §9 | `mde_extended.py`, `winter_clearsky_shield_load.py`, `audit_recheck_calcs.py`, and the byte-identical earlier scripts in `prior/` |

One output is stale: `out_N10_base_200reps.txt` is a partial output from an interrupted run and should be ignored in favour of `out_N10_200reps.txt`.

### What the self-audit checked and changed

**Dimensions and arithmetic.**
- Nakamura–Mahrt's X = S/(ρ·c_p·T·U) is dimensionless. At 800 W/m², 1 m/s and 293 K it gives 0.06 + 373.3 × 0.00226 = 0.91 K, matching the energy-balance model's 0.94 K for the printed shield.
- Duct flow: 3 m/s in a 35 mm bore is 2.9 L/s (6.1 CFM).
- Sample size: RMSE to ±20 % at 95 % needs n = (1.96/0.2)²/2 ≈ 48 blocks.
- Fan energy: 0.22 W × 24 h = 5.28 Wh/day.
- Electricity: 8 W × 8.76 h/yr = 70.1 kWh/yr, or $17.27/yr at 24.64 ¢/kWh.
- Pixels on target: 4608 × 0.15/(2 × 10 × tan 51°) = 28 px.

All of these check out [CALC].

**Energy budgets.**
- **Fan price basis.** The earlier note priced fan energy at $0.20/kWh. It is corrected here to the EIA 24.64 ¢/kWh ($0.47/yr, not $0.39).
- **Fan power.** The 0.5 W fan figure was replaced by 0.22 W.
- **Servo stall current.** It was missing from every earlier power budget and is now flagged: ST3215 stall at 12 V is about 32 W. On PoE-af or small supplies this needs firmware torque limits.
- **Solar sizing.** The PVGIS and NASA conflict is resolved in favour of NASA. Panel sizes move from 10–14 W (PVGIS mean-month) to 20 W (single site) and 40 W (fleet) for a 1 W probe.

**Thermal modelling assumptions.** Both thermal models are lumped and unvalidated against any measured SHT4x cooling curve or duct transient. Their plastic properties and contact conductances are handbook-order assumptions. They omit fan-wake recirculation, sunlit outlet hardware, soiling and natural convection at the hot die. Their absolute floors are therefore optimistic. The shield energy-balance model reproduces the Nakamura–Mahrt magnitude near 1 m/s but underestimates it in calm air. It is indicative to about ±50 %.

**Statistical identifiability.** The rank analysis is additive and noise-free: estimability is necessary but not sufficient, and precision comes from the Monte Carlo. The Monte Carlo itself carries several optimistic assumptions:
- rover co-location sees identical air apart from a 0.02 K position error;
- the regression knows the correct radiation exponent;
- the ESN transfer model uses the true network-mean coefficient.

**Generalisation.** All correction-transfer numbers come from one synthetic world, built with assumed spreads of sheltering (0.25–1.0) and albedo (0.85–1.3). Only rankings should be carried forward.

**Prior art.** Novelty statements rest on limited searches: no Web of Science, CNIPA or Chinese-language search, and several patent claims unread. Every contribution is framed as a validated combination, never an invention.

**Prices.** Prices are as seen on 28 Nov 2026. Several items were out of stock (Zero 2 W, Pi 5 2 GB and 4 GB) or ambiguous (Luckfox variants, the VEML7700 suffix). LCSC prices were unverifiable, and the custom PCB assumes Digi-Key parts prices.

**Complete-system costs.** These were rebuilt to remove three double-counts: the mast and USB supply carried by core_bom.py, the enclosure in cost_model.py, and the exclusions in the wildlife table.

**Manufacturability.** The P-8 shield needs 6–10 printer-hours per unit, about 400 h for 50 shields [EST]. Neither the print time nor the 2.35 h per node of assembly has been timed.

**Requirement satisfaction.** Every recommended FWP architecture keeps motorised pan–tilt with encoder feedback, autonomous detection, high-resolution capture through recentering, preset hotspot inspection, geotagged and longitudinal records, and the identical shared core. The ESN remains a strict subset in every configuration, including the optional eco pack and the aspirated ESN, because the FWP carries both. Passive cooling remains deferred.

## Conclusion

The research changes where Biophilia's scientific ceiling sits. That ceiling is set by the **settling physics of a small plastic duct** and the **pixels a small bird occupies**, not by sensor chips or accelerator TOPS. Both are cheap to test in December and expensive to get wrong at 35–50 units. The four contributions are most valuable as one design. In that design:
- continuous low-speed aspiration supplies at-site labels;
- travelling-reference visits promote those ducts from comparators to validated instruments;
- heater pulses and tachs detect when a duct leaves its validated state;
- the camera labels exposure regimes.

The same label-generation logic extends to biodiversity, with sound-cued camera validation of BirdNET. That integrated, self-validating home-hosted network is a credible methods contribution. Its individual parts are not inventions, and it holds together only if each link passes its own pre-registered gate.

**The recommended direction** has four parts. First, freeze a January 2027 architecture around mains-powered FWPs, each with:
- a continuous foil-lined aspirated duct, labelled a comparator, not a reference;
- a B-class compute candidate (a small host plus the IMX500 AI Camera on a 66° lens, with encoder bus-servo pan–tilt) chosen only after the two-week bake-off, with one or two Pi 5 + Hailo probes kept as performance references;
- one shared custom core in a printed shield on every node, with 2–3 Davis comparators.

Second, buy the calibration chain now. Third, treat solar as a last resort sized on NASA POWER with a warmed battery. Fourth, hold all volume purchases until the March–April radiation campaign has ruled on the shield, the duct and the compute platform.

Two expectations should change. A complete FWP will cost about $330–630, not $150–250. The ESN's daytime science becomes adequate only where it is visited or aspirated, so aspirating USB-powered ESNs is the cheapest large gain still available.
