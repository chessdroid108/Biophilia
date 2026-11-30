# Shielding and calibration decide Biophilia's science

Biophilia's network can credibly resolve **yard-to-block air-temperature contrasts of roughly 0.3–1 K, surface-temperature and albedo changes of several kelvin, and network-averaged intervention effects near 0.1–0.2 K**. It can do this only if it treats radiation shielding, sensor-to-sensor comparability and study design as the real instrument. The target signals for single interventions (0.1–0.5 K) are smaller than the 1–2 K daytime errors of ordinary low-cost shields. The sensor chip is not the bottleneck. An SHT45 is specified at ±0.1 °C, yet five low-cost shields around SHT31 sensors showed **1.0–1.7 °C daytime RMSE** in a 2026 field test, while properly aspirated shields agree within about 0.03–0.1 °C. The minimum-detectable-effect arithmetic is just as decisive. One treated and one control yard, with 30 days before and 30 after, has only **about 48% power to detect 0.2 K**. Ten such pairs reach about 97%. Comparisons without a baseline cannot resolve anything below about 1–3 K. Per-yard air-cooling "outcome credits" are therefore not supportable. Monitoring rewards, verified actions and radiative outcomes (surface temperature, albedo, shade) are. Four contributions look genuinely worth pursuing: mains-powered FWPs used as distributed aspirated references that train the passive-shield correction; a zero-hardware heater-pulse ventilation and health diagnostic; a sensor-head swap design that separates instrument bias from real microclimate; and the camera as an exposure and phenology instrument. Three ideas fail on physics: dual-diameter globes, differential-absorptivity beads as a primary method, and lux chips as pyranometers. Winter deployment is ideal for calibration, baselines and workflow tests. It cannot validate summer radiation error, because clear-sky noon irradiance in central NJ peaks at only **about 430–500 W/m² between 21 Dec and 24 Jan** [CALC]. Prices verified on 28 Nov 2026 put an installed FWP at roughly **$560–700**: the Pi 5 4 GB is out of stock at $110–130, so the BOM uses the 8 GB at $175. Ten FWPs plus a calibration and reference kit therefore cost about $6.9–9.0k. The historical $150–250 per FWP is 2–3× too low, and 35–50 FWPs do not fit a $10,000 budget without cost-sharing or a cheaper compute design.

**Labels used throughout.**
- **[STD]** a standard or guidance document.
- **[MEAS]** a measured field or lab result in a cited study.
- **[SPEC]** a manufacturer specification.
- **[SIM]** a simulation or model by others.
- **[CALC]** our own calculation. The scripts are in /home/claude/scripts/ (mde.py, feas.py–feas4.py) and all were re-run on 28 Nov 2026 and reproduced. New calculations in this report (clear-sky irradiance, band-limited IR emissivity error, BOM totals) were run separately and are stated with their assumptions.
- **[HYP]** an untested design or hypothesis.
- **[PRICE]** a price read on the vendor's page on 28 Nov 2026.

Unverified items are marked as such. The project's most recent strategic decisions govern this report. Section 13 of the Strategy tab, dated 28 Nov 2026, defers a standalone cooling device. It makes instrumentation a separate early workstream "because it informs hardware purchasing and deployment", and requires that "FWP and ESN should share the same validated environmental measurement core" ([Project Strategy §13](https://docs.google.com/document/d/1OsTWOQSce4bzmugRS3Y50VI4otnbO3IYw0aO2Dmyb7U/edit?tab=t.hb2x7x5eyytu)).

| Decision needed by about 13 Dec (order settled parts) | Recommendation | Why |
|---|---|---|
| T/RH element for the shared core | SHT45, read with its own die temperature; BME280 for pressure only | SHT45 is 3× better on RH and has a heater for creep. The BME280 reading includes PCB and self-heating, and its RH accuracy is unspecified above 80 %RH |
| Where the sensor sits | Separate MCU core in its own shield, ≥1 m from the Pi enclosure, 1.5–2 m over natural ground | A Pi 5 alone dissipates 3–9 W, and up to about 16 W at extreme load |
| Shield for cohort 1 | One identical shield on every node. Use the Davis 7714 unless a DIY design wins a co-location test before ordering | Mixing shields creates weather-dependent biases that look like microclimate |
| Aspiration | Continuous on mains-powered FWPs (adds about 0.5 W); none on battery ESNs | Turns every FWP into an in-situ radiation-error reference |
| FWP power | Mains or PoE, not solar | An always-on December solar FWP needs about a 115 W panel and about 1 kWh of battery [CALC] |
| Reference and calibration kit | Buy now, about $1.3–2.2k | Everything downstream depends on it |
| 35–50-unit shield and PCB volumes | Do not buy before spring radiation tests | Winter sun cannot test the high-irradiance regime |

## A ±0.1 °C chip sits inside a 1–2 °C shield error

### Requirements follow the signal, not the WMO table

The WMO CIMO Guide "required" numbers are a synoptic and climate convention, and WMO itself lists looser "achievable" values. Air temperature is required to 0.1 K between −40 and +40 °C, with a 20 s time constant and 1-minute averaging, but the **achievable uncertainty is 0.2 K**. RH is required to 1 %, but solid-state sensors achieve about **3 % with a 40 s time constant**. Pressure is required to 0.1 hPa. Wind speed is required to 0.5 m/s up to 5 m/s and 10 % above, with 2- or 10-minute averages and 3 s gusts [STD] ([WMO CIMO Guide 2018 prelim., Vol I Ch 1](https://old.wmo.int/extranet/pages/prog/www/IMOP/publications/CIMO-Guide/Prelim_2018_ed/8_I_1_en_MR_clean.pdf)). The text checked is the 2018 preliminary edition. A WMO INFCOM-3 document revises these Annex 1.A values, and the 2023 and 2024 provisional editions were not read ([INFCOM-3](https://meetings.wmo.int/INFCOM-3/English/3.%20SESSION%20ARCHIVE/INFCOM-3-d08-2(2)-EVOLVEMENT-UNCERTAINTY-ANNEX-1A-OF-WMO-NO-8-draft1_en.docx)).

Siting dominates these chip-level figures. Under the WMO/ISO 19289 classification, **class 3 adds up to 1 °C, class 4 up to 2 °C and class 5 up to 5 °C**. "Complex terrain or urban areas generally lead to high class numbers", and an "S" flag can mark urban sites. Sensor height should be 1.25–2 m, and the difference between 1.5 and 2 m is under 0.2 °C [STD] ([WMO CIMO Guide](https://old.wmo.int/extranet/pages/prog/www/IMOP/publications/CIMO-Guide/Prelim_2018_ed/8_I_1_en_MR_clean.pdf)).

Oke's urban guidance has three consequences for Biophilia's nodes. First, a screen-level sensor "sees" only **a few tens of metres** in neutral conditions. Second, forced ventilation is recommended in the lower urban canopy layer. Third, each site should carry a fisheye zenith photo, a horizon survey and cardinal-direction photos, updated yearly [STD] ([Oke 2006, WMO/TD-1250](https://www.weather.gov/media/epz/mesonet/CWOP-WMO1250.pdf)).

Almost every backyard will be WMO class 3–5. The right framing is therefore that each node is a documented microsite sampler, not a "representative" station.

Human-comfort standards are looser on temperature but far stricter on air speed. For ISO 7726 Class C, air temperature must be within ±(0.3 + 0.005|ta|) °C, air velocity within ±(0.1 + 0.05va) m/s with **≤2 s response**, and RH within ±3 % ([REHVA summary of ISO 7726 revision](https://www.rehva.eu/rehva-journal/chapter/measurement-and-quantification-of-thermal-environments-iso-7726-ergonomics-of-the-thermal-environment-instruments-and-methods-for-measuring-and-monitoring-physical-quantities)). ISO 7726:1998 requires MRT to ±2 °C, with ±0.2 °C desirable ([Gameiro da Silva et al. 2018](https://estudogeral.sib.uc.pt/bitstream/10316/101887/1/Uncertainty-Analysis-of-the-Mean-Radiant-Temperature-Measurement-based-on-Globe-Temperature-ProbesJournal-of-Physics-Conference-Series.pdf)). The commonly quoted heat-stress (Class S) MRT values of ±5/±0.5 K could not be verified, and ISO 7726 was revised in 2025 ([ANSI preview](https://webstore.ansi.org/preview-pages/ISO/preview_ISO+7726-2025.pdf)) in a form not read here.

The signal sizes measured in the field set the real requirement.

**Neighbourhood canopy contrast.** Ziter's Madison bike transects found canopy cooling of **up to 10 °F (about 5.6 K)** by day, with the largest effect above **40 % canopy at block scale** [MEAS] ([ScienceDaily on Ziter et al. 2019](https://www.sciencedaily.com/releases/2019/03/190325173305.htm)). A comment letter notes that the high-canopy data are sparse ([Drescher 2019](https://pmc.ncbi.nlm.nih.gov/articles/PMC6936521/)).

**Canopy coefficient.** On a 25-sensor campus network, Tmax fell by −0.029 °C per 1 % canopy within 30 m [MEAS] ([Mallen et al. 2020](https://c14750.wpmucdn.com/1440/files/2021/09/Thermal-impacts-of-built-and-vegetated-environments.pdf)).

**Cool pavement (Middel et al. 2020, Los Angeles: Sun Valley and Pacoima, not Tempe).**
- Surface temperature was **4–6 °C** lower.
- Afternoon air temperature was only **0.4–0.5 °C** lower.
- After sunset the air difference was 0.1–0.2 °C, "within sensor accuracy".
- MRT rose **about 4 °C at midday**, because reflected shortwave rose by 118–144 W/m² as albedo went from 0.06–0.08 to 0.18–0.25 [MEAS] ([Middel et al. 2020, ERL 15:064008](https://dx.doi.org/10.1088/1748-9326/ab87d4)).

The ~0.2 °C "LA field study" in §13.1 (doi 10.1088/1748-9326/ac58a8) is a different, later LA study ([Project Strategy §13.1](https://docs.google.com/document/d/1OsTWOQSce4bzmugRS3Y50VI4otnbO3IYw0aO2Dmyb7U/edit?tab=t.hb2x7x5eyytu)). The two should not be conflated.

Against these signals, non-ventilated shields have overestimated air temperature by **up to 2.8 K** on sunlit façades [MEAS] ([Teichmann et al. 2024](https://pubmed.ncbi.nlm.nih.gov/38475098/)).

Error propagation shows which variable actually limits radiant-exposure measurement [CALC]. With the ISO 7726 forced-convection globe equation (Ta 30 °C, true MRT 55 °C, 1 m/s), a ±0.5 m/s wind error produces **+4.1/−5.3 K of MRT error on a 150 mm globe**. A ±0.5 K error in air or globe temperature produces about 1 K. At 0.3 m/s, ±0.2 m/s alone gives about +4/−5.5 K. UTCI responds only about 0.25 K per K of MRT in heat. In the winter case (Ta 0 °C, v10 2 m/s), +0.5 m/s of wind moves UTCI by about −1.9 K. Globe-derived MRT therefore needs wind at the globe to about ±0.1–0.2 m/s, so WMO-class wind accuracy is inadequate. Winter comfort analysis needs wind more than MRT.

The derived requirements tier as follows. The numbers are synthesized recommendations, not quotations from any standard.

| Tier | Purpose | Air T | RH | Wind | Radiation / MRT | Sampling |
|---|---|---|---|---|---|---|
| A – Mapping | Block/yard contrasts of 1–5 K | ±0.5 K absolute; ≤0.2 K between nodes after co-location; characterized or ventilated shield | ±3 % | Reference node only | Shortwave in (for flagging shield error) | 1-min sample, store 1-min and 10-min |
| B – Intervention effects | 0.1–0.5 K air; 4–6 K surface; Δalbedo 0.1–0.2 | ≤0.1 K **relative** (swaps, aspiration, drift log) | ±2 % relative | 1-min mean and σ at sensor height | Up/down shortwave ±5 %; IR surface ±0.5–1 K with known ε | BACI; ≥1 season before and after |
| C – Thermal comfort | MRT ±2 K, UTCI ±1 K | ±0.2 K matched to globe | ±3 % | ±0.1–0.2 m/s at 0.3–1 m/s, ≤2 s | Corrected 150 mm globe, or six-direction radiometer campaigns | ≥5–10 min MRT means |
| D – Habitat | Organism-relevant conditions | ±0.5 K at 5 cm, understory, 1.5 m | ±3 %, report VPD | Qualitative | Shade, ALAN, camera GCC | 10 min to daily |
| E – External science | Data others can use | 0.1–0.2 K, traceable | 1–3 % | WMO, with siting class documented | Pyranometer 2–5 % | WMO 20 s τ / 1 min |

**The real necessities are:**
- shield and ventilation control;
- inter-sensor comparability of about 0.1–0.2 K;
- accurate low-speed wind wherever MRT is claimed;
- known emissivity for IR surface temperature;
- siting metadata.

**Conventions that do not bind Biophilia:**
- 10 m wind height (organisms and pedestrians live at 0–2 m);
- WMO class 1–2 siting (impossible in yards);
- 0.1 K *absolute* accuracy;
- 150 mm globes by default.

Fixed nodes need 1-minute sampling and 10-minute aggregates, which matches WMO's 20 s time constant and 1-minute averages. Wind should be sampled at about 1 Hz to store the mean, σ and 3 s gust [STD] ([WMO](https://old.wmo.int/extranet/pages/prog/www/IMOP/publications/CIMO-Guide/Prelim_2018_ed/8_I_1_en_MR_clean.pdf)).

Several overlooked variables carry high ecological value per dollar:
- **Camera greenness (GCC)** for phenology. The PhenoCam method requires **fixed white balance**, and an inexpensive webcam was the outlier in its camera comparison ([Richardson et al. 2018](https://pmc.ncbi.nlm.nih.gov/articles/PMC5848786)).
- **Incoming shortwave**, which records shade and drives shield error.
- **Soil temperature and moisture.**
- **Artificial light at night.**
- **Winter wood-smoke PM2.5.** The EPA PurpleAir correction cuts RMSE from about 8 to 3 µg/m³ but needs co-located RH ([Barkjohn et al. 2021](https://amt.copernicus.org/articles/14/4617/2021/)).

### Field performance runs 5–20× worse than datasheets

| Instrument class | Datasheet or lab | Field reality | Source |
|---|---|---|---|
| SHT45 | ±0.1 °C, ±1.0 %RH typ; drift <0.03 °C/yr, <0.2 %RH/yr; **+3 %RH creep after 60 h >80 %RH**; heater 20–200 mW [SPEC] | No independent multi-year outdoor drift study found | [SHT4x datasheet v7.3](https://sensirion.com/media/documents/33FD6951/6A7C10A0/HT_DS_Datasheet_SHT4x_V7.3.pdf) |
| BME280 | ±0.5 °C at 0–65 °C, **±1.25 °C at −20–0 °C** ("target"); ±3 %RH only at 20–80 %RH; output "depends on the PCB temperature, sensor element self-heating" [SPEC] | +0.5 °C self-heating at full-speed sampling [MEAS, careful hobbyist] | [Bosch datasheet](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bme280-ds002.pdf); [R.J. Smith](http://www.kandrsmith.org/RJS/Misc/Hygrometers/calib_many.html) |
| Davis 7714 passive multi-plate | No numeric error on product page | Daytime mean +0.23–0.32 °C; **corrected RMSE 0.11–0.14 °C** with an irradiance/wind model [MEAS] | [Nakamura & Mahrt](https://studio.m-anage.com/ams/pdfpapers/78111.pdf) |
| Commercial passive (RM Young 41003) | — | **About 10 °C over snow in calm sun**; about 2 °C at about 7 m/s [MEAS] | [Huwald et al. 2009](https://infoscience.epfl.ch/record/140742/files/Huwald%20et%20al..pdf?version=1) |
| Low-cost and 3D-printed shields (SHT31) | — | Daytime RMSE 1.00 (fan) to 1.67 °C; night <0.30 °C; RH bias −3.1 to −3.7 %RH per °C [MEAS] | [Rivière et al. 2026](https://www.mdpi.com/2673-8244/6/3/50) |
| Bern 79-node low-cost network | — | Day bias +0.61–0.93 K (RMSE 0.78–1.17); night RMSE 0.19–0.34 K; 82.8 % of bias variance explained by sun and wind [MEAS] | [Gubler et al. 2021](https://core.ac.uk/download/395399276.pdf) |
| Ad hoc shields in ecology | — | 0.8–3.0 °C vs 0.2 °C for Gill shields; **+0.7 °C per 10 % impervious cover** [MEAS] | [Terando et al. 2017](https://www.usgs.gov/publications/ad-hoc-instrumentation-methods-ecological-studies-produce-highly-biased-temperature) |
| Aspirated shields | TS-100: 6 m/s at 80 mA/12 V; 3 m/s at about 25 mA [SPEC] | Within 0.03 °C of Met One and RM Young above 800 W/m² and below 2 m/s (manufacturer test); USCRN vs ASOS solar bias ≤0.12 °C [MEAS] | [TS-100 manual](https://s.campbellsci.com/documents/au/manuals/TS-100.pdf); [Sun (NCEI)](https://www.ncei.noaa.gov/pub/data/uscrn/documentation/research/Sun.pdf) |
| Economical double-walled aspirated | — | **±0.08 K** of a triple-walled reference at ≥1000 W/m² and calm winds [MEAS] | [Thomas & Smoot 2013 (abstract)](https://api.crossref.org/works/10.1175/JTECH-D-12-00044.1) |
| Silicon pyranometer | — | >10 % off uncorrected; ±1 % (clear) / ±5 % (cloudy) after correction [MEAS] | [King & Myers 1997](https://gml.noaa.gov/aftp/pub/michalsky/mikereynolds/si_pyran_king.pdf) |
| DIY photodiode + PTFE diffuser | — | 1.5–2.3 % annual error vs a secondary standard, about €55–70 [MEAS] | [Martínez et al. 2009](https://pmc.ncbi.nlm.nih.gov/articles/PMC3291930) |
| Lux chips (VEML7700, TSL2591, OPT3001) | — | TSL2591 clips about 88 klx; OPT3001 stops at 75 klx; bias up to 60 % [MEAS] | [Guillán Lorenzo et al. 2022](https://mdpi.com/1424-8220/22/19/7107) |
| Consumer wind | WS90 ±1 m/s below 10 m/s, start 0.5 m/s; Tempest ±0.5 mph [SPEC] | Tempest: "high bias in wind speed" in the only peer-reviewed test; Davis cups 0.6 m/s inter-unit RMSD [MEAS] | [WS90 manual](https://oss.ecowitt.net/uploads/20241106/WS90%20Manual.pdf); [Gunter 2025](https://api.crossref.org/works/10.1175/JTECH-D-24-0133.1); [Caverzam Barbosa 2020](https://www.hva.nl/binaries/content/assets/subsites/kc-techniek/publicaties-klimaatbestendige-stad/caverzam_barbosa_2020_weather_stations_comparison.pdf) |
| Globe MRT | — | ±15–20 °C uncorrected; **SD 4.4–6.3 °C after correction**; ping-pong globes "not reliable" [MEAS] | [Vanos et al. 2021](https://link.springer.com/article/10.1007/s00484-021-02131-y); [Teitelbaum et al. 2022](https://pmc.ncbi.nlm.nih.gov/articles/PMC9019106/) |
| IR thermometers | MLX90614 ±0.5 °C only for 0–50 °C under isothermal conditions; Lepton max(±5 °C, 5 %) [SPEC] | No outdoor surface validation found; MLX sky-ΔT vs cloud R = 0.88 with N = 27 [MEAS] | [MLX90614 datasheet](https://www.melexis.com/-/media/files/documents/datasheets/mlx90614-datasheet-melexis.pdf); [FLIR Lepton](https://cdn.sparkfun.com/assets/8/b/a/2/d/lepton-engineering-datasheet---with-radiometry.pdf); [Schneider 2026](https://amt.copernicus.org/articles/19/3137/2026/) |
| Capacitive soil probe v1.2 | — | Ungrounded R4 design fault; 555 timer near its limit; compaction-dependent; >5 % between units [MEAS] | [Placidi et al. 2020](https://pmc.ncbi.nlm.nih.gov/articles/PMC7348898) |
| Davis tipping bucket | — | Type A −13.2 %/tip; field spread −9.3 to +7.6 %; snow blockage [MEAS] | [Krüger et al. 2024](https://gi.copernicus.org/articles/13/163/2024/) |
| Sky-quality meter | — | Up to ±0.19 mag/arcsec² unit-to-unit [MEAS] | [COST LoNNe](https://cost-lonne.eu/research-data/sqm-buyers-guide/) |

Physics explains the pattern. Inside a Gill-type passive shield, 1 m/s of ambient wind produces only about **0.18–0.3 m/s of internal airflow** ([Kurzeja, SRNL](https://digital.library.unt.edu/ark:/67531/metadc927255/m2/1/high_res_d/966782.pdf)). Burt measured a Stevenson-screen mean of 0.2 m/s, with a bare PRT time constant of 65 s at 0.2 m/s versus 13 s at 5 m/s ([Burt 2022](https://gi.copernicus.org/articles/11/263/2022/gi-11-263-2022.pdf)). Radiation error scales with irradiance over ventilation. This is the Nakamura–Mahrt variable X = Rad/(ρ·cp·T·U), which is dimensionless as written. Brighter ground (snow, pale paving) adds error from below.

Humidity inherits temperature error. A 1 °C warm bias at 70 %RH and 20 °C gives **−4.2 %RH absolute**, not 6 %RH [CALC, Magnus]. Dew point or vapour pressure is far less sensitive than RH and should be the primary published humidity variable. When T and RH come from different chips, RH must be computed from the SHT45's own die temperature.

### Existing networks show what quality control can and cannot rescue

Crowdsourced Netatmo data become usable for climate work only after heavy statistical filtering. CrowdQC+ kept about **20.7 % (Amsterdam) and 29.5 % (Toulouse)** of raw data. Daytime radiative errors persisted after QC, and networks of 50–100 stations performed comparably to larger ones while **10 random stations gave the largest deviations** [MEAS] ([Fenner et al. 2021](https://www.frontiersin.org/articles/10.3389/fenvs.2021.720747)). In Berlin, QC'd stations still deviated from references by an hourly RMSD of 1.43 K ([Napoly et al. 2018](https://www.frontiersin.org/articles/10.3389/feart.2018.00118)). At 10–50 nodes, Biophilia sits at the low end of where statistical buddy checks work. It must anchor to professional stations rather than to its own consensus.

UCAR's Raspberry-Pi-based 3D-PAWS reached about **1 °C temperature RMSE** against the Oklahoma Mesonet. Its humidity sensor failed in month 6, its anemometer head sheared, and insects nested in print grooves ([Theisen et al. 2020](https://amt.copernicus.org/articles/13/4699/2020/)). That is the realistic maintenance profile for 3D-printed hardware.

**WeatherXM** documents the most complete incentive design: reward = proof-of-location × quality-of-data × station-photo multiplier, with per-H3-cell caps and an INDOORS_CONFIRMED rule that zeroes QoD ([WeatherXM docs](https://docs.weatherxm.com/rewards/reward-mechanism)). **BirdWeather** grew to about 2,000 active audio stations with open data and **no host incentives** ([BirdWeather](https://www.birdweather.com/about)). The incentive threat is real. Paris CDG readings were reportedly manipulated in April 2026, probably with a hairdryer or lighter, and a prediction-market bettor profited by $20,000 ([MIT Technology Review, Jul 2026](https://www.technologyreview.com/2026/07/17/1140622/weather-data-sabotage/)).

The natural reference for Biophilia is the **Rutgers NJ Weather & Climate Network**. It has **70 NJSCO-operated stations polled every 5 minutes** ([Rutgers NJWxNet](https://climate.rutgers.edu/njwxnet)) inside a larger NJWxNet that ingests ASOS, RWIS, RAWS and USGS stations, totalling more than 150 in a 2018 count ([ONJSC 2018 handout](https://climate.rutgers.edu/stateclim/misc/ONJSC_2018_handout.pdf)). Its station list, instruments and licensing for Middlesex, Mercer and Somerset counties were not retrieved and need direct contact. NOAA/CAPA Heat Watch campaigns in NJ have run in Jersey City, Newark and Elizabeth ([NRCC webinar 2024](https://www.nrcc.cornell.edu/workshops/webinars/2024/07/present_1.pdf)). No suburban central-NJ campaign was found, which is a gap Biophilia can fill.

### Room for improvement remains in five places

Five problems are unsolved for an affordable network, and each is a place where a student team can contribute.

1. **Daytime radiation error in sheltered, low-wind yards.** Passive shields are worst at 0–1 m/s, and no low-cost design has been validated there across seasons. DeFord et al.'s open 3D-printed aspirated shield (JTECH 2025, the paper the project doc cites) "performed as well as passive shields and commercial aspirated shields of significantly higher cost", but its numbers were not retrievable, and the authors say "further testing is needed to better quantify the long-term robustness" ([Crossref abstract](https://api.crossref.org/works/10.1175/JTECH-D-24-0006.1)).
2. **Low-speed wind at 1–2 m for under about $100.** No consumer unit has a verified spec good enough.
3. **Separating instrument bias from persistent real site differences in small networks.** This is the identifiability problem analysed below.
4. **Outdoor validation of cheap IR thermometers and lux-based irradiance.** None was found.
5. **Shield health in winter.** Icing, snow ingestion, spider silk and fan failure are not addressed even in commercial manuals ([TS-100 manual](https://s.campbellsci.com/documents/au/manuals/TS-100.pdf)).

## Four contributions survive scrutiny; three ideas fail on physics

The table ranks candidate original contributions. "Novelty" here means only that a limited search (about 40 queries) found no identical prior art. That does not establish originality or patentability.

| Candidate | Closest prior art found | Physics and quantitative feasibility | Verdict |
|---|---|---|---|
| **A. Aspiration-labelled, self-trained passive correction**, with FWPs as distributed references | Nakamura–Mahrt regression; Davis US6247360 (sun-driven fan, expired); CN102200590B (irradiance-threshold PWM fan, listed active to 2030); TS-100 half-speed mode | Each aspirated reading gives a labelled pair (T_passive − T_aspirated, S, U). Fit E = C1 + C2·X per node. Continuous aspiration costs 23 Wh/day (TS-100 class); bursts of 30 s every 5 min with a 0.5 W fan cost 0.4–1.2 Wh/day [CALC]. Published corrected floor is 0.11–0.14 °C RMSE [MEAS]; a node-specific fit target of 0.05–0.08 °C is [HYP] | **Pursue.** A method or validation contribution, not an invention; it combines known elements |
| **B. SHT4x heater-pulse in-shield ventilation and health index** | General hot-bead/thermistor anemometry; Sensirion creep note | Lumped model with ASSUMED C = 0.3 J/K: decay τ ≈ 75 s blocked → 44 s → 33 s → 19 s with fan on, about a 4× span [CALC, feas4.py]. 0.2 J per pulse | **Pursue.** Zero hardware cost. Detects webs, snow and fan failure, and may replace external U in X |
| **C. Sensor-head swap design plus drift tracking from natural events** | Metrology round-robins; mobile "rendezvous" calibration (Delaine review) | Simulation: windy/overcast events estimate bias + static site difference to about 0.02 K, but **bias alone only to about 0.10 K regardless of hours** [CALC, feas3.py]. Swaps break the confound | **Pursue.** Essential for 0.1 K defensibility; a methodological contribution |
| **D. Camera as exposure, shade and phenology instrument** | PhenoCam GCC; US 12718553 "Biometeorological sensing device with embedded computer vision" (claims unread) | Fiducial on shield gives a sun/shade flag at the shield for the correction model; daily fixed-white-balance GCC | **Pursue GCC as adopted method; shade flag as plausible refinement.** Read US 12718553 before any claim |
| Heated twin 40 mm globe (anemometer-free MRT) | Hot-sphere anemometry (established) | σ(MRT) 0.3–1.9 K at 0.5 W, but noise-only [CALC]; ignores mixed-convection correlation error that Teitelbaum shows is large | **Low priority.** Realistic error is larger than computed |
| Differential-absorptivity bead pair or triplet at 2 m | Schmidlin 1986 (NASA); Vaisala US5954430 (expired); KRISS dual thermistor (U = 0.35 °C, k = 2) | Removes SW exactly (noise ×1.29), but LW residual −0.15 to −0.22 K unless metal-coated; soiling a_w 0.20→0.25 leaves +0.087 K [CALC]. Cannot remove shield-heated air | **Reject as primary**; possible research sub-study |
| Dual-diameter globe (solve wind from two globes) | — | **MRT SD 2.5–16 K with 0.1 K noise**, vs 0.4–2.4 K for one globe plus a 20 %-error anemometer [CALC, feas2.py]; h ∝ D^−0.4 makes the pair nearly redundant | **Reject** |
| Acoustic (sound-speed) thermometry | Ziemann et al. 1999 tomography; open-source sonics | 0.1 K ≈ 99 ns over 0.2 m; PLA frame expansion gives 1.23 K apparent error per 30 K swing; humidity offset 1.5 K at 10 g/kg, correctable to about 0.06 K [CALC] | **Stretch goal only.** Radiation-immune reference channel; high risk |
| Lux chips as pyranometers | — | Saturate below full sun (≈100–120 klx); 7 % diffuse-spectrum calibration shift even for silicon pyranometers [MEAS] | **Reject** unless diffused, ND-attenuated and co-calibrated |

The strongest candidate engineering design follows from three facts.

**Separate the sensor from the computer.** A Pi 5 draws about 3 W idle, 8.8 W at full CPU and up to about 16 W at extreme load. The AI HAT+ adds about 3.3 W plus 2–3 W during inference [MEAS, outlet] ([raspberry.tips 2026](https://raspberry.tips/en/faq/raspberry-pi-power-consumption-update-2026-all-models-compared)). That is enough heat to bias any sensor mounted on the probe. The environmental core must therefore be a separate low-power MCU board in its own shield. The FWP should contain one unmodified core, which makes "ESN is a strict functional subset" true by construction.

**FWPs need mains or PoE anyway.** BNL's long-term record gives December mean irradiance of 67 W/m², or 1.61 kWh/m²/day ([BNL](https://www.bnl.gov/weather/4cast/MonthlySolarIrradiance_files/sheet001.htm)). An always-on Pi 5 + AI HAT (about 192 Wh/day) would need about **115 W of panel (180 W in a bad December) and about 960 Wh of battery** for four days of autonomy [CALC]. LiFePO4 also cannot charge below 0 °C ([Renogy](https://www.renogy.com/blogs/buyers-guide/self-heating-vs-low-temperature-protection-lithium-battery)).

**Aspiration is therefore nearly free on FWPs.** A 0.5 W fan running continuously uses 4.4 kWh/yr, under $1/yr at an assumed $0.20/kWh [CALC]. Every FWP can carry an aspirated duct beside its passive shield. That turns ten FWPs into ten in-situ radiation-error references that train the passive correction used by every node with the same shield, including battery ESNs.

The resulting architecture has four layers:

1. **Core (on every node).** An ESP32-S3/C6-class MCU, an SHT45 on a 0.3–0.5 m cable inside the standard shield, an optional TMP117 in the same shield for a like-instrument fault check, a secure element for signed records, a diffused light/shade sensor, and health telemetry (heater-pulse τ, RSSI, resets, supply).
2. **ESN.** The core alone. It runs on host USB, or on primary lithium cells for 4-week winter deployments. A passive ESN with Wi-Fi reporting every 5 min uses about 0.12 Wh/day [CALC].
3. **FWP.** The core plus a mains/PoE camera computer and a continuous aspirated duct. The duct is a TS-100- or Thomas-&-Smoot-style double-walled tube about 30–40 mm bore by 150–200 mm, white outside and reflective inside, with a fan downstream of a second SHT45 and a tachometer [HYP]. It should be mounted ≥1 m from the enclosure, upwind of the prevailing winter NW wind if possible, and never above the box.
4. **Reference station (one or two).** Aspirated reference thermometry, a thermopile pyranometer and low-speed wind, rotated between sites.

The ESN-as-subset rule holds because an ESN lacks only the aspiration and camera layers. FWP passive readings remain directly comparable with ESN readings.

Concept A runs on this hardware. Burst control is needed only for battery ESNs, using 30 s bursts every 5 min when S > 150 W/m² plus hourly bursts at night. The firmware fits an exponential to the last 20 s of each burst to recover the asymptote and τ. The draft error budget is: SHT45 ±0.1 K absolute; 0.02–0.03 K relative after co-calibration [HYP]; fan-on residual ≤0.05 K (to be measured against a TS-100) [HYP]; and 0.06–0.1 K combined relative uncertainty for a corrected 30-minute mean [HYP]. Validation means co-locating three to five prototypes with an aspirated reference on open turf for at least 6 weeks, stratified by S and U bins (especially S > 600 W/m², U < 1.5 m/s), then repeating at one shaded yard.

Concept B fires one 200 mW, 1 s pulse per hour right after a logged reading. That is well under the datasheet's 10 % duty limit, and Sensirion's own creep mitigation uses 200 mW for 1 s per minute, about 3.3 mW average ([Sensirion creep note](https://sensirion.com/en/media/documents/A88858C9/629626D4/Application_Note_Creep_Mitigation_SHT4x.pdf)). The firmware samples for 3 minutes and fits τ. Air-temperature data are invalid for about 3–5τ after each pulse, so the pulse schedule must be pre-registered and masked in QC. Validation uses a box-fan with a reference anemometer at 0–4 m/s, plus deliberate fouling (thread mesh, dust film, snow plug, disconnected fan), reported as ROC curves.

For connectivity, host Wi-Fi is the default, with local buffering (FRAM or flash ring on the ESN, SD on the FWP), NTP time in UTC with an RTC fallback, signed OTA, and ECDSA-signed records. Public LoRaWAN is sparse locally. Packet Broker showed **one online TTN-community gateway within 10 km of New Brunswick/Edison and one near Princeton**, so LoRa means a project-owned gateway ([Packet Broker query](https://mapper.packetbroker.net/api/v2/gateways?distanceWithin%5Blatitude%5D=40.4862&distanceWithin%5Blongitude%5D=-74.4518&distanceWithin%5Bdistance%5D=10000)). Cellular costs about $0.69–1.03 per node per month at 1 MB ([Hologram](https://www.hologram.io/pricing/); [Soracom](https://soracom.io/wp-content/uploads/2026/08/fee_schedule.pdf)), which is suitable for one or two sites without Wi-Fi.

Two procurement-relevant camera facts matter for the measurement mission, while the final camera design belongs to the product workstream. A NoIR camera compromises daytime colour and GCC, because GCC requires fixed white balance and a normal colour response. The AI HAT+ is rated for **0 °C to 50 °C ambient** ([SparkFun](https://www.sparkfun.com/raspberry-pi-ai-hat-13-tops.html)), which a cold start in a January outage can violate.

## Calibration must separate sensor bias from the microclimate it measures

### A traceable chain costs under $1,000

A defensible temperature chain needs three parts:
- an **accredited PT100 reference thermometer**: the ThermoWorks unit is $359.10 sale, ±0.03 °C, with a UKAS 5-point certificate [PRICE] ([ThermoWorks](https://www.thermoworks.com/Reference-Thermometer));
- a **NIST-procedure ice-melting-point bath**: ±0.01 °C with distilled water, 10 min to equilibrate, then 30 min of recording, with results tracked on a control chart [STD] ([NIST](https://www.nist.gov/pml/div685/grp01/upload/Ice-Melting-Point-Validation-Method-for-Data-Loggers.pdf));
- a **stirred warm-water point** checked against the PT100.

For humidity, Greenspan's saturated salts give fixed points of LiCl 11.3 %, MgCl₂ 33 % and NaCl 75.3–75.5 %, with uncertainties of 0.12–0.31 %RH stated at 3σ ([Greenspan 1977](https://nvlpubs.nist.gov/nistpubs/jres/81A/jresv81An1p89_A1b.pdf)). Mg(NO₃)₂ should be avoided because it changes by −0.3 %RH/°C. A Boveda 75 % kit costs $8.99, and SHT85 transfer units cost $36.62 each [PRICE] ([Boveda](https://store.bovedainc.com/products/calibration-kit); [Digi-Key SHT85](https://www.digikey.com/en/products/detail/sensirion-ag/SHT85/9666378)). A $1,575 dry-well or a $2,910 Fluke 1524 readout is unnecessary for a ±0.1–0.2 °C target ([ThermoWorks dry-well](https://www.thermoworks.com/dry-well-calibrator-mini-heat-source-3001-3002); [Fluke 1524](https://fluke.com/en-us/product/calibration-tools/pressure-calibrators/fluke-calibration-1524)).

Lab two-point calibration of 33 Netatmo sensors reached **0.083 °C and 1.42 %RH RMSE**, with 25–35 min to equilibrate per step ([ASR 2022](https://asr.copernicus.org/articles/19/81/2022/)). Offset tables fixed temperature but not RH for low-cost sensors, so RH needs at least 2–3 salt points ([Cao et al. 2020](https://xleelab.sites.yale.edu/sites/default/files/files/cao_jtech_2020.pdf)).

The worked budget for one calibrated node in overcast, windy conditions is below. It uses standard uncertainties in °C and is our GUM-style inference built from cited component values ([JCGM 100](https://www.bipm.org/documents/20126/2071204/JCGM_100_2008_E.pdf/cb0ef43f-baa5-11cf-3f85-4dcd86f77bd6?version=1.24&t=1775224054694&download=true)).

| Component | u (°C) | Basis |
|---|---|---|
| Reference PT100 (0.03/2) | 0.015 | Certificate |
| Transfer on co-location rack (gradient, lag) | ~0.03 | Assumed |
| Offset fit residual | ~0.01 | Type A |
| Resolution and noise | ~0.01 | SHT45 repeatability |
| Drift over 1 yr (0.03/√3) | ~0.017 | SHT4x typical drift |
| **Combined / expanded (k = 2)** | **≈0.04 / ≈0.08** | [CALC] |

Two independent nodes with this budget have a 95 % minimum detectable difference of about 0.11 °C. Errors common to both nodes cancel; independent residuals do not. In clear, calm daytime conditions a non-Gaussian radiation term of about 0.3–0.6 °C dominates. Where sun and wind exposure differ between sites, that term does not cancel, and the minimum detectable difference rises to several tenths. This term should be propagated by Monte Carlo per JCGM 101 ([JCGM 101](https://www.bipm.org/documents/20126/2071204/JCGM_101_2008_E.pdf/325dcaad-c15a-407c-1105-8b7f322d651c?version=1.22&t=1775224331867&download=true)).

### Stage gates with acceptance criteria

| Stage | When | Tests | Acceptance criteria (proposed, not standards) |
|---|---|---|---|
| 0 – Before architecture selection | By about 13 Dec | Ice point plus warm point for 5–10 SHT45 heads vs the PT100; salts at 33/75 %; board self-heating (radio on/off, MCU load); Pi-enclosure plume test at 0.5/1/2 m | Offset ≤0.1 °C pre-correction (spec check); RH within ±1.5 %RH; self-heating ≤0.05 °C; plume ≤0.05 °C at the chosen separation |
| 1 – Before manufacturing cohort 1 | 14–28 Dec, running to about 4 Jan | All heads on one outdoor rack beside an aspirated reference for ≥2 weeks (clear/calm, windy, overcast, snow if possible); shield A/B (Davis vs DIY vs duct); freezer test at −15 °C; 48 h burn-in | After offset: per-node \|bias\| ≤0.1 °C and RMSE ≤0.2 °C vs reference in windy/overcast hours; inter-node night spread ≤0.1 °C; RH RMSE ≤2 %RH; fan tach and heater-τ telemetry working |
| 2 – During deployment | 28 Dec onward | Daily offsets vs golden nodes in windy/overcast windows; CUSUM; quarterly head swaps; travelling-reference visits | CUSUM alarm at a sustained 0.1 °C or 1 %RH triggers a swap; ≥80 % valid data per day |
| 3 – Radiation acceptance | Late March–April 2027 | S and U binned error vs aspirated reference | 95th-percentile radiation error ≤0.3 °C at S > 700 W/m² and U < 1 m/s, for any shield used in comfort or intervention claims |

The criteria are consistent with the Cologne lab results and the SHT4x specs ([ASR 2022](https://asr.copernicus.org/articles/19/81/2022/)). Stage 3 cannot be run before deployment for a physical reason. Clear-sky noon global irradiance at 40.35° N is about **426 W/m² on 21 Dec and 493 W/m² on 24 Jan**, rising to about 766 W/m² at the March equinox and 881 W/m² by mid-April [CALC, Haurwitz clear-sky model]. Rivière found errors "near zero below about 300 W/m²" and the largest biases above about 600 W/m² ([Rivière et al. 2026](https://www.mdpi.com/2673-8244/6/3/50)). A winter co-location therefore samples only the lower half of the error-driving range. The one exception is snow, which raises reflected shortwave and can multiply passive-shield errors ([Huwald et al. 2009](https://infoscience.epfl.ch/record/140742/files/Huwald%20et%20al..pdf?version=1)). Snow days are valuable test cases, not data to discard.

### Distinguishing bias from real spatial variability

The central identifiability result is our simulation of 30 sensors with bias SD 0.15 K and real static site differences of 0.10 K [CALC, feas3.py]. Estimating offsets from the hourly network median in windy, overcast "calibration events" recovers **bias plus site difference to 0.004–0.06 K**, but sensor bias alone only to about **0.10 K, however many hours are used**. Natural events can track drift, as a change in a node's residual. They cannot establish absolute bias, and forcing nodes to consensus erases exactly the persistent contrasts Biophilia wants to measure. Delaine et al.'s review agrees that blind methods assume oversampling and lack an absolute anchor, and that chained calibration error grows with the number of hops ([Delaine et al. 2019](https://core.ac.uk/download/226636832.pdf)).

The remedy is design rather than algorithm. Co-locate every head before and after deployment. Swap heads between sites on a planned rotation, since a difference that follows the head is bias and one that stays with the site is real. The crossover algebra cancels a stable bias exactly: (D₁ + D₂)/2 = effect + site difference [CALC, mde.py]. Fit T_obs = μ_t + s_j + b_i + d_i(t) + ε, with priors on b_i from the lab and a random-walk d_i constrained by event residuals. Apply a 0.0065 K/m lapse-rate correction before comparing sites, as CrowdQC+ does ([Fenner et al. 2021](https://core.ac.uk/download/491515976.pdf)). Never calibrate on clear, calm nights, because they maximize real cold-air-pooling contrasts.

Wind sharply suppresses inter-sensor differences. Twelve identical unshielded sensors went from a 0.30 °C mean absolute difference at 0–1 m/s to 0.06 °C at 4–6 m/s ([Kimball et al. 2020](https://www.mdpi.com/2073-4433/11/4/335/htm)). One research pass could not find this paper via Crossref, but another fetched it directly. Re-confirm the citation before publishing it.

### A small network should be designed as matched contrasts, not a map

Canopy acts on air temperature within about 30–100 m ([Mallen et al. 2020](https://c14750.wpmucdn.com/1440/files/2021/09/Thermal-impacts-of-built-and-vegetated-environments.pdf)). Madison's 150 pole sensors "one mile or more apart" were too sparse for block-level resolution ([ScienceDaily](https://www.sciencedaily.com/releases/2019/03/190325173305.htm)). Mapping central NJ at block resolution with 10–50 nodes is therefore impossible. Ten to fifty nodes can instead resolve **stratified contrasts**:
- canopy classes such as <20 %, 20–40 % and >40 % within 50 m;
- impervious class;
- matched treatment and control pairs within a few hundred metres, chosen on pre-period trajectory as well as geography;
- one or two nodes co-located at an NJWxNet station for calibration transfer.

**Standardized mounting is worth more than extra nodes**, because home siting raises the persistent between-site variance that no statistics remove. Per site, record:
- height;
- surface beneath and around the sensor;
- distances to walls, vents and AC units;
- the WMO siting class with an S flag;
- an Oke-style fisheye and cardinal photo set, taken with a phone fisheye at shield height and updated after any change ([Oke 2006](https://www.weather.gov/media/epz/mesonet/CWOP-WMO1250.pdf)).

QC should follow the Oklahoma Mesonet pattern: range, step, persistence, spatial and like-instrument tests, with four flags (good, suspect, warning, failure) and manual review ([Fiebrich, WMO TECO-2012](https://old.wmo.int/extranet/pages/prog/www/IMOP/publications/IOM-109_TECO-2012/Session3/O3_07_Fiebrich_Oklahoma_Mesonet.pdf)). Two adaptations are needed. First, a tight co-housed like-instrument threshold of |ΔT| > 0.3–0.5 °C between SHT45 and TMP117. Second, a CrowdQC+ buddy check using the Student-t option, a wider radius and NJWxNet neighbours, because ≥5 buddies within 3 km will rarely exist. "Suspect" data should be kept, and flags reserved for gross errors so real cold pools are not deleted.

## Ten probes can verify actions, not single-yard air cooling

### Minimum detectable effects decide what can be claimed

Our power analysis is in mde.py, re-run with an analytic SE that matched a 20,000-replicate Monte Carlo (0.1044 vs 0.1042). It uses daily paired differences with residual SD σ_d and lag-1 autocorrelation ρ. These are assumed values, bracketed by the Bern residual errors of 0.30–0.36 K and night RMSE of 0.19–0.34 K ([Gubler et al. 2021](https://core.ac.uk/download/395399276.pdf)).

| Design (α = 0.05 two-sided, 80 % power) | MDE (K) [CALC] |
|---|---|
| 1 pair BACI, σ_d 0.3, ρ 0.3, 30 + 30 days | **0.29** (power for 0.2 K = 48 %) |
| Same, 90 + 90 days | 0.17 |
| Same, plus 0.10 K independent drift per sensor between periods | 0.49 |
| 10 pairs BACI, effect heterogeneity τ = 0.1 K | **0.14** (power for 0.2 K = 97 %) |
| 25 pairs, τ = 0.1 | 0.08 |
| 1 pair, no baseline (bias SD 0.1–0.5, site SD 0.3–1.0) | **0.95–3.4** |
| 25 treated vs 25 control, no baseline (site SD 0.5, bias 0.3) | 0.47 |

Ignoring autocorrelation is dangerous. At ρ = 0.6, a naive t-test on 30 vs 30 days rejected a true null **33 % of the time instead of 5 %** [CALC]. Conditioning on weather regimes helps only if it cuts σ_d by more than the square root of the fraction of days lost (Table F in mde.py).

These numbers sort intervention claims into three classes:
- **Per-yard air-temperature outcomes are not measurable.** A modest tree adding about 5 % canopy within 30 m implies about 0.15 K Tmax at maturity, by extrapolating the Atlanta coefficient [CALC]. Cool-pavement after-sunset effects are 0.1–0.2 K. Both fall below single-pair MDEs.
- **Per-yard radiative outcomes are measurable within days**, because their signals are 10–100× the node uncertainty: surface temperature (4–6 K), albedo (Δ about 0.1–0.2), shade fraction and shortwave reduction.
- **Program-level air-temperature effects of about 0.1–0.2 K need ≥10 matched pairs** with baselines, controlled drift and swap-checked instruments.

Even then, significance shows that a difference exists, not that the intervention caused it.

### Causal designs that survive scrutiny

The recommended designs, in order:
1. A **staggered (stepped-wedge) rollout with randomized timing** among enrolled hosts, analysed with a staggered-DiD estimator rather than two-way fixed effects.
2. **Randomized encouragement** when the program cannot assign treatment.
3. **Synthetic control** for single high-value sites.
4. Single-pair BACI only as a pilot.

Underwood's "beyond BACI" argument for multiple controls is the ecological precedent ([NCEAS reference list](https://groups.nceas.ucsb.edu/monitoring-kb/resources/references/underwood-1994.html)). The design details beyond that are standard methodology, not source-verified here.

An attribution claim should pass six checks:
- pre-period parallel trends;
- placebo dates and placebo sites;
- instrument bias below the effect size, shown by swaps;
- the effect appearing in the physically expected regime (sunny afternoons for shade and albedo, calm nights for thermal mass) and not in others;
- a magnitude consistent with the literature;
- replication across cohorts.

Seasonal non-stationarity means a winter "before" cannot serve a summer "after". The same season in successive years, or concurrent controls, is required.

### What this means for the three reward classes

| Reward class (project design) | What the network can verify | Evidence standard | Feasible by late Jan 2027? |
|---|---|---|---|
| 1. Monitoring contributions | Uptime; QC-passed fraction; shield health (fan tach, heater τ); calibration currency (days since co-location or swap); metadata completeness; location validity | WeatherXM-style score: location × QoD × install-photo × per-cell cap; zero for indoor or unshielded installs | **Yes**, as a real pilot |
| 2. Verified stewardship | The action happened, and its direct physical signature where one exists (surface-IR and albedo change at a coating; shortwave drop under a shade structure; soil-moisture response of a rain garden) | Before/after camera frames, timestamps, receipts, plus sensor signature; independent review | **Yes for workflow**; physical signatures only for radiative actions |
| 3. Outcome credits | Radiative outcomes per site; air temperature only at program level; canopy via modelled outcomes validated against the network | BACI or staggered DiD; pay on the lower confidence bound; buffer pool; adverse-selection discount; pre-registered analysis; independent verification | **No.** Needs pre-period baselines (spring/summer 2027) and an accepted methodology |

The project's own rules already forbid crediting raw temperature differences or converting temperature directly into kWh or carbon ([Project Strategy §13.4](https://docs.google.com/document/d/1OsTWOQSce4bzmugRS3Y50VI4otnbO3IYw0aO2Dmyb7U/edit?tab=t.hb2x7x5eyytu)). Carbon markets show why. California forest offsets were over-credited by **29.4 % (90 % CI 20.1–37.8 %)** through coarse baselines and adverse selection ([Badgley et al. 2022](https://pmc.ncbi.nlm.nih.gov/articles/PMC9299598)). REDD+ projects claimed nearly **3× the mitigation** synthetic controls found ([West et al. 2023 via EurekAlert](https://www.eurekalert.org/news-releases/999039)). Hosts with already-shady yards will enrol first, so payment must key on change against counterfactuals the host cannot control, never on levels.

Signatures protect records after collection but cannot prove placement, calibration or exposure ([Project Strategy §4.5](https://docs.google.com/document/d/1OsTWOQSce4bzmugRS3Y50VI4otnbO3IYw0aO2Dmyb7U/edit?tab=t.hb2x7x5eyytu)). Physical cross-checks must close that gap:
- **Relocation:** a camera scene hash and fiducial on the shield.
- **Covering or wrapping the shield:** an abrupt heater-τ shift, which Concept B detects for free.
- **Heat sources** (the CDG hairdryer case): physically implausible steps relative to irradiance, wind and neighbours; disagreement between aspirated and passive channels.
- **Misting:** dew point inconsistent with neighbours and NJWxNet.
- **Coordinated drift across many nodes:** WeatherXM-style relocation penalties and seniority resets; unannounced audits with a travelling reference; delayed payout after QC.

## Verified prices put ten calibrated probes near $7,000–9,000

### Prices on 28 Nov 2026 and what they imply

| Item | Price [PRICE] | Stock | Source |
|---|---|---|---|
| SHT45 IC (AD1B-R3) | $6.48 (1), $4.92 (100) | 14,262 | [Digi-Key](https://www.digikey.com/en/products/detail/sensirion-ag/SHT45-AD1B-R3/16360965) |
| SHT45-AD1F (polyimide-membrane variant) | $6.90 (1), $5.65 (25) | 11,016; 12-week lead | [Digi-Key](https://www.digikey.com/en/products/detail/sensirion-ag/SHT45-AD1F-R2/17180856) |
| SHT45 / TMP117 breakouts | $12.50 / $11.50 (10–99: $11.25 / $10.35) | In stock | [Adafruit 5665](https://www.adafruit.com/product/5665); [Adafruit 4821](https://www.adafruit.com/product/4821) |
| Feather ESP32-S3 / XIAO ESP32S3 / XIAO ESP32C6 | $17.50 / $7.49 / $5.20 | In stock | [Adafruit 5477](https://www.adafruit.com/product/5477); [Seeed](https://www.seeedstudio.com/XIAO-ESP32S3-p-5627.html); [Seeed C6](https://www.seeedstudio.com/Seeed-Studio-XIAO-ESP32C6-p-5884.html) |
| ATECC608 breakout | $4.95 | In stock | [Adafruit 4314](https://www.adafruit.com/product/4314) |
| Pi 5 4 GB | $110 (PiShop, SparkFun) to $130 (Adafruit) | **Out of stock at all three** | [PiShop](https://www.pishop.us/product/raspberry-pi-5-4gb/) |
| Pi 5 8 GB | $175–200 | In stock | [PiShop](https://www.pishop.us/product/raspberry-pi-5-8gb/) |
| AI HAT+ 13 TOPS | $76.95–84 | In stock | [PiShop](https://www.pishop.us/product/raspberry-pi-ai-hat-13-tops/) |
| Camera Module 3 Wide (standard) | $38.50 (Adafruit/PiShop, out of stock); $45.05 (SparkFun, in stock) | Mixed | [SparkFun](https://www.sparkfun.com/raspberry-pi-camera-module-3-noir-wide-angle.html) |
| Waveshare PoE HAT (F) for Pi 5 / PoE+ injector | $19.99 / $38.75 | In stock | [Waveshare](https://www.waveshare.com/poe-hat-f.htm); [SparkFun](https://www.sparkfun.com/raspberry-pi-poe-hat.html) |
| Davis 7714 passive shield | $130.50 | Available | [Davis](https://www.davisinstruments.com/products/radiation-shield) |
| Davis 7747 daytime fan-aspirated kit / 6838 24-h | $234 / $616.50 | Available | [Davis 7747](https://www.davisinstruments.com/products/daytime-fan-aspirated-radiation-shield-kit-2) |
| Apogee TS-100-SS / TS-110-SS (with thermistor) | $455 / $530 | In stock | [Apogee TS-110](https://www.apogeeinstruments.com/ts-110-ss-12-v-aspirated-radiation-shield-thermistor-included/) |
| Apogee SP-110-SS silicon / SP-510-SS thermopile pyranometer | $255 / $385 | In stock | [Apogee SP-510](https://www.apogeeinstruments.com/sp-510-ss-upward-looking-thermopile-pyranometer/) |
| Davis 6415 sonic anemometer | $580 | Available | [Davis](https://www.davisinstruments.com/products/sonic-anemometer) |
| ASA filament | $19.99–24.99/kg | — | [Overture](https://www.overture3d.com/products/overture-asa-filament-1-75mm) |
| MLX90614 | Discontinued (Adafruit); out of stock (SparkFun) | — | [Adafruit](https://www.adafruit.com/product/1747) |

The Pi 5 sticker prices conflict across sources. Raspberry Pi announced +$15 for 4 GB and +$30 for 8 GB in February 2026 ([Raspberry Pi](https://raspberrypi.com/news/more-memory-driven-price-rises)). The Pi 5 2 GB went to $77.50 on 1 Oct ([OMG! Ubuntu](https://www.omgubuntu.co.uk/2026/10/raspberry-pi-2gb-costs-how-much-now/amp)), yet SparkFun lists it at $70, out of stock. Observed reseller prices are what the project will actually pay, so the BOM uses them, with a contingency for further increases.

The BOM totals below combine verified prices with labelled estimates for enclosures, harnesses, mounts, supplies and SD cards [CALC].

| Configuration | Contents | Approximate cost |
|---|---|---|
| Lean ESN core | XIAO ESP32S3 + SHT45 + ATECC608 + enclosure, vent, harness, mast, USB supply (≈$24 verified electronics + ≈$49 estimated) | **$73 + shield** → $83 (DIY ASA shield) or $203 (Davis 7714) |
| Standard core (FWP's environmental subsystem) | Feather ESP32-S3, SHT45, TMP117, ATECC608, RTC, light sensor, enclosure, mast | $114–118 + shield |
| FWP add-on | Pi 5 8 GB, AI HAT+ 13, Camera 3 Wide, PoE HAT (F), injector, cable, SD, enclosure, heater ($362 verified + $76 estimated) | $438 ($373 if a 4 GB Pi is found) |
| Installed FWP | Add-on + standard core + shield (+ ≈$12 aspiration duct) | **$562–682 (≈$575–695 with duct)** |
| Reference/calibration kit, full | PT100 reference, TS-110-SS, SP-510-SS, Davis 6415, 3 × SHT85, salts, Boveda, logger | ≈$2,160 |
| Reference kit, lean | Same, with Davis 7747 instead of TS-110 and no sonic | ≈$1,290 |
| **10 FWPs (DIY shields) + 10 ESNs + lean kit** | — | **≈$7,700** |
| 10 FWPs (Davis) + 10 ESNs (Davis) + lean kit | — | ≈$10,100 |
| 35 / 50 FWPs | — | ≈$20–24k / $28–34k |

The historical "$150–250 per FWP, not quotes" ([Project Strategy §4.1](https://docs.google.com/document/d/1OsTWOQSce4bzmugRS3Y50VI4otnbO3IYw0aO2Dmyb7U/edit?tab=t.hb2x7x5eyytu)) is below even the verified compute-and-camera subtotal of $362. The provisional "~$50–100 sensing module" holds only with a DIY shield; the Davis shield alone costs $130.50. The cost-relevant levers are the shield choice (about $120 per node), the Pi memory tier (out-of-stock 4 GB vs in-stock 8 GB, $65), and whether on-device AI is needed at all. An IMX500 AI Camera at $77 on a much smaller host is a product-workstream option worth costing, but its suitability for bird ID was not evaluated here ([Adafruit AI Camera](https://www.adafruit.com/product/6009)).

Tariffs on any China-made PCB add about **35 % DDP** for individual buyers ([JLCPCB tariff FAQ](https://jlcpcb.com/help/article/us-tariff-policy-faq); [JLCPCB logistics](https://jlcpcb.com/blog/logistics-policy-updates-due-to-the-us-tariff-on-china)). That matters little for 10–50 small boards. The bigger risk is the schedule: no rev B is possible before 24 Jan unless rev A is ordered in the first week of December.

### What to buy now and what to hold

| Buy now (by about 5–10 Dec) | Hold until evidence exists |
|---|---|
| Calibration chain: PT100 reference, salts, Boveda, 2–3 SHT85 | 35–50 shields of either type, until the spring radiation test (and a winter A/B co-location for cohort 2) |
| One aspirated reference (TS-110-SS, or Davis 7747 if budget-limited) and one SP-510-SS or SP-110-SS | A custom PCB beyond a rev A of 10–20 |
| 15–25 SHT45 breakouts plus 10 bare SHT45-AD1F; 5–10 TMP117; MCUs with 20 % spares | Wind sensors for every node; consumer units are 5× too loose for MRT |
| Compute for 10 FWPs (8 GB in stock; buy before further increases) | Globes for MRT on ordinary nodes |
| 10–12 Davis 7714 for cohort 1, **or** 10–12 DIY shields if a pre-order A/B shows parity; plus 2–3 of the other for comparison | IR surface arrays (MLX90640, Lepton) beyond one or two enhanced sites |
| Filament, fans with tachometers, vents, enclosures | Soil-moisture probes beyond pilot sites; cheap capacitive probes need per-soil calibration |

### Roadmap

| Horizon | Deliverables | Evidence produced |
|---|---|---|
| **By 24 Jan 2027** (Earth Prize window) | Stage 0–2 calibration; 10 FWPs plus about 10 ESNs in cohorts; NJWxNet co-location request; deployment log, BOM ledger, consent records; Class 1 reward pilot; Class 2 workflow with a localized radiative test (e.g., dark vs reflective panels with IR and up/down shortwave); heater-τ firmware | Inter-device agreement, drift baseline, σ_d and ρ estimates (recompute the MDE tables), uptime and failure modes, verified-action workflow. Not summer cooling |
| **By March 2027** | Spring radiation-error characterization (S > 700 W/m²); shield decision for cohort 2; Concept A duct validation vs aspirated reference; Concept B ROC tests; first planned head swap; rev B PCB; pre-period baselines for summer pairs | Acceptance or rejection of the DIY shield and duct; per-shield correction table; cost-down BOM |
| **Longer term** (summer 2027 onward) | Staggered summer intervention rollout with ≥10 pairs; leaf-on canopy contrasts; MRT campaigns with a reference node; outcome-credit methodology with independent review; manuscript on swap-design calibration and FWP-as-reference correction | Program-level effects with uncertainty; publishable methods |

## Open questions, dead ends and corrections

### Corrections to the brief and prior project reports

| Claim in brief or prior report | Correction | Source |
|---|---|---|
| Middel 2020 cool-pavement study in Tempe/Phoenix | It was in **Los Angeles (Sun Valley, Pacoima)**. The §13.1 "~0.2 °C LA" figure is a separate study (doi …ac58a8) | [Middel et al. 2020](https://dx.doi.org/10.1088/1748-9326/ab87d4) |
| "1 °C mismatch ≈ 6 % RH at 70 % RH" | About 6 % *relative*, which is **≈4.2 %RH absolute** at 20 °C [CALC]; field slopes −3.1 to −3.7 %RH/°C | [Rivière et al. 2026](https://www.mdpi.com/2673-8244/6/3/50) |
| SHT4x filter membrane is PTFE | Sensirion's AD1F membrane is **polyimide**; the v7.3 datasheet corrects "PTFE" | [SHT4x datasheet](https://sensirion.com/media/documents/33FD6951/6A7C10A0/HT_DS_Datasheet_SHT4x_V7.3.pdf) |
| Section 122 tariff of 12.5 % in force | Section 122 **expired by statute on 24 Jul 2026**. It was replaced the same day by Section 301 forced-labor tariffs, with China at 12.5 %, on top of the 25 % Section 301 rate. JLCPCB's label is a mislabel; the effect is about 35 % DDP | [ABA](https://www.americanbar.org/groups/public_contract_law/resources/procurement-lawyer/2026-fall/ieepa-tariffs-struck-down-replacement-tariffs-expired/); [EY](https://taxnews.ey.com/news/2026-1607-ustr-finalizes-section-301-forced-labor-tariffs-on-60-economies-additional-tariffs-of-10-percent-or-125-percent-take-effect-24-july-2026) |
| R7: "low-cost pyranometer (e.g. Apogee SQ-110)" | SQ-series are **PAR quantum sensors**; the pyranometers are the SP-series. SQ-110 is not in Apogee's current sitemap; the SQ-100X-SS is $235 | [Apogee SQ page](https://www.apogeeinstruments.com/sq-110-ss-sun-calibration-quantum-sensor/) |
| R6: SHT85 "~$10 vs $5" for BME280; BME280 "only ±1 °C" | SHT85 is **$36.62** (qty 1). BME280 is ±0.5 °C at 0–65 °C and ±1.25 °C at −20–0 °C | [Digi-Key](https://www.digikey.com/en/products/detail/sensirion-ag/SHT85/9666378); [Bosch](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bme280-ds002.pdf) |
| R7: TMP117 is "the IR temperature sensor"; R5B: TMP117 array maps radiative flux | TMP117 is a contact sensor, not a radiometer | [Reliability register](https://github.com/chessdroid108/Biophilia/blob/main/research/passive-cooling/README.md) |
| R6/R7 satellite resolutions (Landsat LST "30 m", ECOSTRESS "10 m", Sentinel-3 "30 m OLCI") | Landsat thermal about 100 m native (resampled to 30 m), ECOSTRESS about 70 m, Sentinel-3 SLSTR thermal about 1 km, Sentinel-2 has no thermal band | [Reliability register](https://github.com/chessdroid108/Biophilia/blob/main/research/passive-cooling/README.md) |
| NJWxNet "~70" (R6) vs "~48 sites, ~20 km apart" (R7) | 70 NJSCO-operated stations within a network of more than 150 feeds (2018 count). R7's figure is unsupported | [Rutgers](https://climate.rutgers.edu/njwxnet); [ONJSC 2018](https://climate.rutgers.edu/stateclim/misc/ONJSC_2018_handout.pdf) |
| R7: rewards must convert sensor signals to energy equivalents | Conflicts with §13.4 and with the three-class design | [Project Strategy §13.4](https://docs.google.com/document/d/1OsTWOQSce4bzmugRS3Y50VI4otnbO3IYw0aO2Dmyb7U/edit?tab=t.hb2x7x5eyytu) |
| R1: Pacoima reported modest MRT/PET improvement over reflective pavement | Middel 2020, measured partly in Pacoima, found **MRT about +4 °C at midday**. Either R1 cites a different Pacoima study or it is wrong; check before reuse | [Middel et al. 2020](https://dx.doi.org/10.1088/1748-9326/ab87d4); [R1](https://github.com/chessdroid108/Biophilia/blob/main/research/passive-cooling/01-scientific-foundations.md) |
| Historical $150–250 per FWP | About $560–700 at verified 28 Nov prices [CALC] | Price table above |

### Self-audit: what was checked and what changed

**All five scripts reproduced their published numbers when re-run.** One table entry was incomplete. With 24 event hours and AR(1) φ = 0.9, the bias-plus-site RMSE is 0.056 K, not about 0.02 K. The finding is unchanged: bias alone stays at about 0.10 K.

**Units and formulas were checked.**
- The Nakamura–Mahrt X is dimensionless.
- The ISO globe constant 1.1 × 10⁸ equals 6.3/σ.
- The bead shortwave error aS/(4h) follows from projected over total area.
- The solar arithmetic is consistent: 67 W/m² × 24 h = 1.61 kWh/m²/day, giving a 115 W panel.
- The creep heater average (3.3 mW) is consistent with the pulse schedule.

**Two estimates were tightened.**
- The −2.6 K IR emissivity-error example assumed broadband T⁴. For an 8–14 µm sensor the effective exponent at 50 °C is about 4.45, so the error is **about −2.3 K** [CALC], and reflected sky radiance partly offsets it. The order of magnitude stands.
- The heated-twin-globe σ(MRT) of 0.3–1.9 K counts only noise. Teitelbaum's mixed-convection evidence implies real errors are larger, so it was down-ranked.

**The winter limitation is new to this synthesis.** The notes proposed a radiation acceptance test at S > 700 W/m², but central NJ cannot reach that before about late March (Haurwitz clear-sky model, which ignores turbidity; real values are slightly lower). That test was therefore moved from "before manufacturing" to spring.

**Novelty claims were reduced** to "plausible methodological contributions" because:
- the Davis and CN patents cover irradiance-driven fans;
- the Vaisala, Schmidlin and KRISS work covers differential absorptivity;
- US 12718553 (camera plus biometeorology) and US11815652B2/US12147006B2 were not read.

No freedom-to-operate conclusion is offered.

**The architecture claim that FWPs make good references rests on mains power.** If hosts cannot supply mains or PoE, it collapses to burst aspiration and its unvalidated duct.

### Remaining uncertainties and decisions that need evidence

The decisive unknowns are measurable within months. The first is whether a cheap 3D-printed duct reaches ≤0.05 K fan-on error. DeFord's numbers were not retrievable, and Waugh's U-tube showed 0.3–0.6 °C peak deviation at about 5 m/s under a 950 W/m² lamp ([Waugh 2021](https://repository.library.noaa.gov/view/noaa/32056/noaa_32056_DS1.pdf)), so geometry matters as much as flow. The others are:
- whether correction coefficients learned at FWP sites transfer to ESN sites with different shelter;
- how large real static site differences are in windy, overcast suburban weather (assumed 0.10 K);
- what Biophilia's own σ_d and ρ are, to be estimated from January data;
- whether shields and fans survive icing and snow;
- whether the AI HAT+ cold-start and PoE HAT/AI HAT stacking work;
- what NJWxNet will permit for co-location and data reuse.

Several items remain unverified: TMP117 bare-chip price and drift; METER TEROS and ATMOS prices; Hukseflux SR05; HMP155; enclosure, vent and fan prices; the Davis 6415's interface outside the Davis ecosystem; Gunter's Tempest bias magnitude; ISO 7726:2025 changes; and WMO 2023/2024 Annex 1.A values.

Dead ends worth recording so they are not revisited:
- dual-diameter globes;
- differential-absorptivity beads as a primary method;
- lux chips as pyranometers;
- solar-powered Pi 5 FWPs in December;
- blind consensus calibration;
- per-yard air-temperature outcome credits.

The decisions that need the user's explicit sign-off under §12's conflict rule are:
- shield choice for cohort 1 (Davis vs DIY);
- whether FWPs carry continuous aspiration;
- whether to drop NoIR and pan-tilt for measurement reasons;
- the reward-class scope for January.

## Conclusion

The most important finding changes what Biophilia should claim to be inventing. Its scientific value does not come from better sensors, which are already a few dollars each and an order of magnitude more accurate than the system around them. It comes from a network built so that bias is known. That means identical shields, FWPs doubling as aspirated references, swap-based separation of instrument from site, and pre-registered paired designs. Built that way, a student network can measure the radiative effects of interventions per yard and their air-temperature effects at program scale, both of which existing crowdsourced and DePIN weather networks cannot do credibly. The same discipline gives the incentive system a defensible foundation. Monitoring rewards can be tied to quantified data quality and calibration currency, stewardship can be verified by physical signatures, and outcome credits can wait for baselines rather than being inferred from raw temperature differences.

The second takeaway concerns time and money. January can prove the workflow, the inter-device agreement and the verification pipeline, which are exactly the "proof of concept" and "validate your solution" evidence the Earth Prize rubric rewards. The physics of winter sunlight, and verified prices that make each FWP about three times costlier than planned, both argue for a calibrated cohort of ten in January and a spring decision on scale. Ordering 50 of anything now would be premature.

## Bibliography

Standards and guidance
- WMO, Guide to Instruments and Methods of Observation (WMO-No. 8), 2018 preliminary ed., Vol I Ch 1, Annexes 1.A, 1.D — https://old.wmo.int/extranet/pages/prog/www/IMOP/publications/CIMO-Guide/Prelim_2018_ed/8_I_1_en_MR_clean.pdf
- WMO INFCOM-3, Evolvement of Annex 1.A uncertainty requirements (draft) — https://meetings.wmo.int/INFCOM-3/English/3.%20SESSION%20ARCHIVE/INFCOM-3-d08-2(2)-EVOLVEMENT-UNCERTAINTY-ANNEX-1A-OF-WMO-NO-8-draft1_en.docx
- Oke, T.R. (2006) Initial Guidance to Obtain Representative Meteorological Observations at Urban Sites, WMO/TD-1250 — https://www.weather.gov/media/epz/mesonet/CWOP-WMO1250.pdf
- Hodder/REHVA, ISO 7726 revision summary — https://www.rehva.eu/rehva-journal/chapter/measurement-and-quantification-of-thermal-environments-iso-7726-ergonomics-of-the-thermal-environment-instruments-and-methods-for-measuring-and-monitoring-physical-quantities
- Gameiro da Silva et al. (2018) Uncertainty analysis of MRT from globe probes (ISO 7726:1998 table) — https://estudogeral.sib.uc.pt/bitstream/10316/101887/1/Uncertainty-Analysis-of-the-Mean-Radiant-Temperature-Measurement-based-on-Globe-Temperature-ProbesJournal-of-Physics-Conference-Series.pdf
- ISO 7726:2025 preview — https://webstore.ansi.org/preview-pages/ISO/preview_ISO+7726-2025.pdf
- JCGM 100:2008 (GUM) — https://www.bipm.org/documents/20126/2071204/JCGM_100_2008_E.pdf/cb0ef43f-baa5-11cf-3f85-4dcd86f77bd6?version=1.24&t=1775224054694&download=true ; JCGM 101:2008 — https://www.bipm.org/documents/20126/2071204/JCGM_101_2008_E.pdf/325dcaad-c15a-407c-1105-8b7f322d651c?version=1.22&t=1775224331867&download=true
- NIST Ice Melting Point Validation Method — https://www.nist.gov/pml/div685/grp01/upload/Ice-Melting-Point-Validation-Method-for-Data-Loggers.pdf
- Greenspan (1977) Humidity fixed points of binary saturated aqueous solutions, J. Res. NBS 81A — https://nvlpubs.nist.gov/nistpubs/jres/81A/jresv81An1p89_A1b.pdf

Air temperature, humidity and shields
- Sensirion SHT4x datasheet v7.3 — https://sensirion.com/media/documents/33FD6951/6A7C10A0/HT_DS_Datasheet_SHT4x_V7.3.pdf ; Creep mitigation app note — https://sensirion.com/en/media/documents/A88858C9/629626D4/Application_Note_Creep_Mitigation_SHT4x.pdf
- Bosch BME280 datasheet — https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bme280-ds002.pdf
- R.J. Smith, hygrometer comparison — http://www.kandrsmith.org/RJS/Misc/Hygrometers/calib_many.html
- Nakamura & Mahrt, radiation error of Davis 7714 (AMS BLT) — https://studio.m-anage.com/ams/pdfpapers/78111.pdf
- Huwald et al. (2009) Albedo effect on radiative errors — https://infoscience.epfl.ch/record/140742/files/Huwald%20et%20al..pdf?version=1
- Kurzeja (SRNL), naturally aspirated shield — https://digital.library.unt.edu/ark:/67531/metadc927255/m2/1/high_res_d/966782.pdf
- Sun et al., ASOS vs USCRN — https://www.ncei.noaa.gov/pub/data/uscrn/documentation/research/Sun.pdf
- Rivière et al. (2026) Metrology 6(3):50 — https://www.mdpi.com/2673-8244/6/3/50
- Terando et al. (2017) Ecology and Evolution — https://www.usgs.gov/publications/ad-hoc-instrumentation-methods-ecological-studies-produce-highly-biased-temperature
- Teichmann et al. (2024) Sensors 24:1564 — https://pubmed.ncbi.nlm.nih.gov/38475098/
- DeFord, Stoll & Pardyjak (2025) JTECH 42(2) — https://api.crossref.org/works/10.1175/JTECH-D-24-0006.1
- Thomas & Smoot (2013) JTECH 30 — https://api.crossref.org/works/10.1175/JTECH-D-12-00044.1
- Waugh (2021) U-Tube, JTECH 38 — https://repository.library.noaa.gov/view/noaa/32056/noaa_32056_DS1.pdf
- Burt (2022) GI 11:263 — https://gi.copernicus.org/articles/11/263/2022/gi-11-263-2022.pdf
- Apogee/Campbell TS-100 manual — https://s.campbellsci.com/documents/au/manuals/TS-100.pdf
- Kimball et al. (2020) Atmosphere 11:335 (citation to re-confirm) — https://www.mdpi.com/2073-4433/11/4/335/htm

Radiation, MRT, wind, IR, soil, rain, ecology
- King & Myers (1997) Silicon pyranometer corrections — https://gml.noaa.gov/aftp/pub/michalsky/mikereynolds/si_pyran_king.pdf
- Martínez et al. (2009) Sensors 9:4615 — https://pmc.ncbi.nlm.nih.gov/articles/PMC3291930
- Guillán Lorenzo et al. (2022) Sensors 22:7107 — https://mdpi.com/1424-8220/22/19/7107
- Vanos et al. (2021) IJB 65:967 — https://link.springer.com/article/10.1007/s00484-021-02131-y
- Teitelbaum et al. (2022) Sci. Rep. 12:6473 — https://pmc.ncbi.nlm.nih.gov/articles/PMC9019106/
- Caverzam Barbosa (2020) HvA station comparison — https://www.hva.nl/binaries/content/assets/subsites/kc-techniek/publicaties-klimaatbestendige-stad/caverzam_barbosa_2020_weather_stations_comparison.pdf
- Middel et al. (2020) ERL 15:064008 — https://dx.doi.org/10.1088/1748-9326/ab87d4
- Schneider (2026) AMT 19:3137 — https://amt.copernicus.org/articles/19/3137/2026/
- Melexis MLX90614 datasheet — https://www.melexis.com/-/media/files/documents/datasheets/mlx90614-datasheet-melexis.pdf ; FLIR Lepton radiometry datasheet — https://cdn.sparkfun.com/assets/8/b/a/2/d/lepton-engineering-datasheet---with-radiometry.pdf
- Ecowitt WS90 manual — https://oss.ecowitt.net/uploads/20241106/WS90%20Manual.pdf ; Gunter (2025) Tempest evaluation — https://api.crossref.org/works/10.1175/JTECH-D-24-0133.1
- Placidi et al. (2020) capacitive soil sensors — https://pmc.ncbi.nlm.nih.gov/articles/PMC7348898 ; METER TEROS 10 specs — https://metergroup.com/products/teros-10/teros-10-tech-specs/
- Krüger, Karrasch & Eltner (2024) GI 13:163 — https://gi.copernicus.org/articles/13/163/2024/
- Richardson et al. (2018) PhenoCam, Sci. Data — https://pmc.ncbi.nlm.nih.gov/articles/PMC5848786
- Barkjohn et al. (2021) AMT 14:4617 — https://amt.copernicus.org/articles/14/4617/2021/
- COST LoNNe SQM guide — https://cost-lonne.eu/research-data/sqm-buyers-guide/

Networks, calibration, QC, causal inference
- Napoly et al. (2018) — https://www.frontiersin.org/articles/10.3389/feart.2018.00118 ; Fenner et al. (2021) CrowdQC+ — https://www.frontiersin.org/articles/10.3389/fenvs.2021.720747
- Gubler et al. (2021) Urban Climate 37 — https://core.ac.uk/download/395399276.pdf
- Theisen et al. (2020) 3D-PAWS, AMT 13:4699 — https://amt.copernicus.org/articles/13/4699/2020/
- Rutgers NJWxNet — https://climate.rutgers.edu/njwxnet ; ONJSC 2018 handout — https://climate.rutgers.edu/stateclim/misc/ONJSC_2018_handout.pdf
- NRCC Heat Watch webinar (2024) — https://www.nrcc.cornell.edu/workshops/webinars/2024/07/present_1.pdf
- WeatherXM reward mechanism — https://docs.weatherxm.com/rewards/reward-mechanism
- BirdWeather — https://www.birdweather.com/about
- Kuglitsch et al. (2026) MIT Technology Review — https://www.technologyreview.com/2026/07/17/1140622/weather-data-sabotage/
- Fiebrich, Oklahoma Mesonet (WMO TECO-2012) — https://old.wmo.int/extranet/pages/prog/www/IMOP/publications/IOM-109_TECO-2012/Session3/O3_07_Fiebrich_Oklahoma_Mesonet.pdf
- Delaine, Lebental & Rivano (2019) in-situ calibration review — https://core.ac.uk/download/226636832.pdf
- ASR 19:81 (2022) Netatmo lab calibration — https://asr.copernicus.org/articles/19/81/2022/ ; Cao et al. (2020) JTECH — https://xleelab.sites.yale.edu/sites/default/files/files/cao_jtech_2020.pdf
- Mallen et al. (2020) Urban Climate 32 — https://c14750.wpmucdn.com/1440/files/2021/09/Thermal-impacts-of-built-and-vegetated-environments.pdf ; Ziter et al. (2019) summary — https://www.sciencedaily.com/releases/2019/03/190325173305.htm ; Drescher (2019) — https://pmc.ncbi.nlm.nih.gov/articles/PMC6936521/
- Badgley et al. (2022) — https://pmc.ncbi.nlm.nih.gov/articles/PMC9299598 ; West et al. (2023) summary — https://www.eurekalert.org/news-releases/999039
- Underwood (1994) reference list — https://groups.nceas.ucsb.edu/monitoring-kb/resources/references/underwood-1994.html

Prior art (patents)
- US6247360B1 (Davis) — https://patents.google.com/patent/US6247360 ; CN102200590B — https://patents.google.com/patent/CN102200590B/en ; US5954430A (Vaisala) — https://patents.google.com/patent/US5954430 ; Lee et al. (2022) KRISS dual thermistor, AMT 15:2531 — https://amt.copernicus.org/articles/15/2531/2022/ ; US 12718553 (unread) — https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12718553

Hardware, power, prices, tariffs
- raspberry.tips Pi power 2026 — https://raspberry.tips/en/faq/raspberry-pi-power-consumption-update-2026-all-models-compared ; Jeff Geerling Pi 5 halt power — https://www.jeffgeerling.com/blog/2023/reducing-raspberry-pi-5s-power-consumption-140x/
- BNL monthly solar irradiance — https://www.bnl.gov/weather/4cast/MonthlySolarIrradiance_files/sheet001.htm ; Renogy LiFePO4 low-temperature — https://www.renogy.com/blogs/buyers-guide/self-heating-vs-low-temperature-protection-lithium-battery
- Vendor pages as cited in the price table (Digi-Key, Adafruit, SparkFun, PiShop, Seeed, Waveshare, Davis, Apogee, ThermoWorks, Boveda, Overture), seen 28 Nov 2026
- Raspberry Pi price rises (Feb 2026) — https://raspberrypi.com/news/more-memory-driven-price-rises ; OMG! Ubuntu (Oct 2026) — https://www.omgubuntu.co.uk/2026/10/raspberry-pi-2gb-costs-how-much-now/amp
- JLCPCB US tariff FAQ — https://jlcpcb.com/help/article/us-tariff-policy-faq ; ABA Procurement Lawyer (Fall 2026) — https://www.americanbar.org/groups/public_contract_law/resources/procurement-lawyer/2026-fall/ieepa-tariffs-struck-down-replacement-tariffs-expired/ ; EY (24 Jul 2026) — https://taxnews.ey.com/news/2026-1607-ustr-finalizes-section-301-forced-labor-tariffs-on-60-economies-additional-tariffs-of-10-percent-or-125-percent-take-effect-24-july-2026
- Packet Broker gateway query — https://mapper.packetbroker.net/api/v2/gateways?distanceWithin%5Blatitude%5D=40.4862&distanceWithin%5Blongitude%5D=-74.4518&distanceWithin%5Bdistance%5D=10000 ; Hologram pricing — https://www.hologram.io/pricing/ ; Soracom fee schedule — https://soracom.io/wp-content/uploads/2026/08/fee_schedule.pdf

Project sources
- Biophilia Project Strategy (R&D), §1–13, dated 28 Nov 2026 — https://docs.google.com/document/d/1OsTWOQSce4bzmugRS3Y50VI4otnbO3IYw0aO2Dmyb7U/edit?tab=t.hb2x7x5eyytu
- Passive-cooling reliability register and reports R1–R7 — https://github.com/chessdroid108/Biophilia/blob/main/research/passive-cooling/README.md
