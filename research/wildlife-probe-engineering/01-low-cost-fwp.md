# The shared core, not the camera, prices the FWP

**A Full Wildlife Probe (FWP) that meets all of Biophilia's requirements cannot be built for $75–100 installed at 30–40 units with today's parts.** When every architecture is priced on one convention (verified prices where available, 35 % duty on China-direct goods, 10 % spares, expected Wi-Fi extenders), the cheapest compliant designs cost about **$243 (ESP32-P4 build) and $270 (RV1106 Linux build) per installed probe at 40 units**, falling to **$197–221 at 100** [CALC]. The binding cost is not the camera. A complete Wyze pan–tilt camera with motors, infrared and an IP65 housing sells for **$27.49** ([Wyze](https://www.wyze.com/products/wyze-cam-pan-v3)). What sets the floor is the non-camera stack every FWP carries: an environmental core identical to the Environmental Sensing Node (ESN), an aspirated temperature duct, a weatherproof enclosure, a mount, safe low-voltage power and Wi-Fi reach. That stack costs **about $145 per probe at 40 units**, and **$193 is the floor** for a compliant own-build even with zero duty, no spares and no shipping [CALC]. The cheaper designs in the earlier notes fail on substance, not price:
- **The $100 "A50L"** (an ESP32-S3 camera board on SG90 hobby servos) detects a chickadee only to about 1.3 m. Its servos are rated 0–55 °C ([TowerPro](https://tams.informatik.uni-hamburg.de/lehre/2023ss/vorlesung/es/doc/sg90.pdf)), and their potentiometers are estimated to wear out in 0.3–1.4 years at 2,000 moves a day. It must be reclassified as a feeder trigger camera, not an FWP.
- **The $88 Wyze route** puts ID-grade pixels on a small bird only within about 1.0–1.4 m, and once its ESN-identical core is priced properly it costs $181.

The design worth building pairs:
- a low-cost geared-stepper pan–tilt inside a fixed dome, which needs about 26 mN·m at most (×3 safety factor) against 29 mN·m available;
- a $5–22 narrower lens, which is what actually sets species-ID range;
- a motion-gated detector working on native-resolution crops, with an adaptive schedule that keeps a protected random sampling stream so activity rates stay design-unbiased;
- an acoustic channel that runs on its own, with direction-of-arrival cueing of the camera only when expected value pays.

Two decisions are not yet evidence-ready: the compute platform (RV1106 versus ESP32-P4) and the on-device model licence path. The Biophilia team prefers to train its own models rather than buy licences, so the plan is to train detectors with permissive (Apache/MIT) frameworks on its own footage, which fits a January timeline. An independent regional audio classifier does not, so BirdNET stays confined to non-rewarded research use while the team collects its own audio and seeks Cornell's view.

**Evidence labels.** The report uses these tags throughout:

| Tag | Meaning |
|---|---|
| **[MEAS]** | Measured result in a cited source |
| **[SPEC]** | Manufacturer specification |
| **[CALC]** | Our calculation |
| **[SIM]** | Simulation on assumed parameters; rankings transfer, absolute values do not, and simulated probabilities are not biological rates |
| **[EST]** | Engineering assumption or estimated price |
| **[HYP]** | Untested hypothesis |
| **[V 28–29 Nov]** | Price read on the vendor page on 28–29 November 2026 |
| **V\*** | Verified price that is out of stock, backordered or variant-ambiguous |
| **H** | Historical price from a dated secondary source |

Every [CALC] and [SIM] value comes from the accompanying code package (§20). Its new cost assembly re-prices every architecture from one line-item database. NPU TOPS figures are never treated as tracking performance.

| Deliverable requested | Section |
|---|---|
| Executive synthesis; lowest achievable cost | §1, §2 |
| Architectures with BOMs at 1/10/30/40/100/1000; traceable BOMs | §3, §12 |
| Embedded vision; optics and night; pan–tilt mechanics | §4, §5, §6 |
| Viewpoint scheduling; acoustics and DOA; models, data and licences | §7, §8, §9 |
| Original contributions; reconciliation with the environmental architecture | §10, §11 |
| Pareto and cost floor; prototypes; experiments | §13, §14, §15 |
| Path to 30–40; procurement; privacy, security and welfare; uncertainties; reproducibility | §16, §17, §18, §19, §20 |

## 1. Executive synthesis: requirements, not chips, set a floor near $200–270

The earlier notes disagreed about what a low-cost FWP costs because they priced different slices under different conventions:
- **The pricing model** found the A50L at about $100 and the RV1106-based A100L at $206 at 40 units. It added duty, spares and shipping but no aspirated duct.
- **The integration notes** concluded that $75–100 is unreachable with RV1106, pan–tilt and aspiration, and put "lean" builds at $132–179. They used a stale $42.99 Luckfox price and no duty, spares or shipping.
- **The consumer-camera notes** reached $88 for a Wyze Pan v3 route using a generic $39 environmental core that is not the ESN core.

The new assembly reproduces the pricing model exactly where the BOMs match ($100 for A50L). It then rebuilds every architecture with the same ESN-identical core, the same enclosure route, the same power and the same connectivity allowance [CALC].

| Discovery | Decision it forces | Evidence |
|---|---|---|
| The non-camera stack (ESN board, aspirated duct, enclosure, dome, seals, mount, 12 V power, antenna, extender share) costs ≈$145 per probe at 40 | $75–100 is infeasible for any architecture that keeps the ESN-identical core and aspiration; the floor is set by environmental and installation requirements | [CALC] on 15–55 % verified prices |
| A50L detects a 12 cm chickadee only to ≈1.3 m and identifies it only to 2.3 m; SG90 is rated 0–55 °C; potentiometer wear is 0.3–1.4 yr at 2,000 moves/day | Reclassify A50L as a feeder trigger camera; do not deploy it as an FWP | [CALC], [SPEC], [EST] |
| The Wyze Pan v3 (1080p, 120°) gives 64 px on a chickadee only within ≈1.0 m, and the T31X has no usable open NPU path | Feeder-distance probe or teardown donor only; buy 2 for teardown at the sale price | [CALC], [MEAS] |
| Species-ID range is set by the lens: SC3336 3.95→6→8→12 mm takes chickadee ID range from 3.0 to 4.6, 6.1 and 9.2 m | Choose optics first; a $5–22 lens beats a $50 SoC upgrade | [CALC] |
| Inside a fixed dome the camera load is ≤26 mN·m (×3 factor); a 28BYJ-48 geared stepper gives 29 mN·m pull-in, 59–118 mN·m unpowered holding, and coil-limited 0.16–0.30 A | Replace the earlier 30 kg·cm bus servos ($55 vs $22 per probe at 40) | [SPEC], [CALC], [SIM] |
| Trigger-driven recentring triples identifications but biases naive per-effort rates by +496 % to +1,617 % | Keep the trigger loop but add a protected ε ≈ 0.25 random stream with logged inclusion probabilities | [SIM] |
| Camera confirmation underestimates BirdNET precision by 0.44–0.52; a stratified blind expert audit is unbiased (RMSE ≈ 0.025) | Retract "camera-in-the-loop BirdNET precision calibration" | [SIM] |
| Rockchip's model zoo lists only Ultralytics-lineage YOLOv5/v10/11 (all AGPL) for RV1106; YOLOX appears only for larger chips | Training a permissive detector for RV1106 is a development risk to retire in the December bake-off | [Rockchip zoo](https://github.com/airockchip/rknn_model_zoo) |
| BirdNET models and custom classifiers trained with BirdNET-Analyzer are CC BY-NC-SA 4.0 | Restrict BirdNET to non-rewarded research data; build an own-licence audio path over 1–2 years | [BirdNET FAQ](https://birdnet-team.github.io/BirdNET-Analyzer/faq.html) |

## 2. The cheapest compliant probe costs ≈$243 at 40 units; $75 and $100 are not reachable

The table answers the price-point question directly, using the core configuration of each architecture (complete, installed, landed, spares included, labour excluded) [CALC].

| Target (installed) | Achievable at 30–40 units? | Achievable at 100 / 1,000? | What would have to give |
|---|---|---|---|
| **$50** | No | No | The ESN core board and duct alone cost ≈$55. The figure is below the shared non-camera stack. |
| **$75** | No | No | Same. Only a single custom PCB with a moulded housing at thousands of units could approach consumer-camera economics [HYP; no quotes]. |
| **$100** | Only the reclassified F0/A50L ($100), which is not an FWP | F0 at $83–85; no compliant design | Dropping the supervisor board, aspiration, 12 V power and pan–tilt cold rating, which violates the requirements |
| **$150** | No compliant design | The feeder-distance Wyze build F1 reaches $150–151 at 100–1,000 | The F1 optics (ID only within ≈1 m) |
| **$200** | No (F2 $243, F3 $270) | **F2 ESP32-P4 at $197 (100)**; F3 RV1106 at $221 (100) | Volume, duty relief, multi-pack prices for estimated items |

**What sets the floor.** With every cost lever pulled (0 % duty, no spares, no shipping), the ESP32-P4 build still costs **$193 at 40** and the RV1106 build $212. The blocks in the ESP32-P4 build are:

| Block | Cost |
|---|---|
| Environmental core + duct | $49.8 |
| Camera + compute | $37.6 |
| Enclosure, dome and weatherproofing | $32.3 |
| Power + wiring | $21.0 |
| Pan–tilt | $19.8 |
| Carrier PCB | $10.5 |
| Mount | $9.0 |
| Networking | $7.6 |
| Acoustics | $5.8 |

The three requirements that fix the floor are:
1. **The ESN-identical core with continuous aspiration**, about $50 bare and $55 landed. The cheapest legitimate cost-down is to put the sensors on the camera SoC's bus (option "E2"). It saves $19 but loses logging during SoC crashes, the hardware watchdog and night power-gating of the SoC.
2. **Safe outdoor installation**: a vented IP65 box, a dome, glands, a hood, a bracket and an indoor Class 2 adapter with a low-voltage run, about $60–70.
3. **A compute and ISP path that can run a detector on native-resolution crops**, about $38–83.

Pan–tilt is not the cost driver: geared steppers with homing and an absolute pan encoder cost about $20–26.

**Sensitivity.** Duty from 0 to 45 % moves F3 from $235 to $280 at 40 units. The cost model's convention prices estimated items at their one-unit tier until 100 are bought; buying those items as multi-packs brings F3 to about $222 of hardware at 40. Varying estimated lines by ±30 % gives F3 $222–318. **About 15–37 % of each total rests on verified prices (33–40 % if V\* lines count)**, so the true number could move by ±$50. It will not move by the $150 that would be needed to reach $100.

**Volume.** At 1,000 units the model keeps the highest verified quantity break rather than extrapolating, so the $195–218 figures are upper-ish bounds. Waveshare breaks fall only 1.5–3 % between qty 1 and 100+ ([Waveshare](https://www.waveshare.com/luckfox-pico-ultra.htm?sku=26790)). A real $75–100 product at scale is plausible only as a consumer-style single board with a moulded housing [HYP]. That is the economics of the $27.49 Wyze camera, not of a student build for January.

## 3. Five complete-device architectures, priced on one convention

### What each architecture is

**F0, XIAO ESP32-S3 Sense + 2× SG90 (the cost model's A50L, reclassified).** A $18.90 camera board ([Seeed](https://www.seeedstudio.com/XIAO-ESP32S3-Sense-p-5639.html)) on AliExpress servos, with sensors on the board's own bus and a printed housing. ESP32-S3 runs YOLO11n at about 1 FPS at 320 px input [CALC from [esp-dl](https://github.com/espressif/esp-dl/blob/master/models/coco_detect/README.md)]. Only Espressif's single-class ESPDet-Pico exceeds 7 FPS at 224 px ([esp-detection](https://github.com/espressif/esp-detection)). It fails the cold, tracking-range and wear requirements (§6). **It is not an FWP.**

**F1, adapted consumer pan–tilt.** A Wyze Cam Pan v3 flashed with thingino open firmware, plus the ESN core board, an aspirated duct and a small box. The camera itself is well matched to the job:
- Ingenic T31X SoC, GC2053 sensor, IP65, rated −20 to 50 °C, pan speed up to 110°/s, 850 nm IR ([Wyze](https://www.wyze.com/products/wyze-cam-pan-v3)).
- Thingino gives RTSP, snapshots, motor control with saved presets, motion scripts and SSH ([Hackaday](https://hackaday.com/2026/07/29/thingino-teaches-cheap-ip-cameras-new-tricks/)).

Its limits are serious:
- **Install.** The Pan v3 uses secure boot, so it needs master-branch thingino builds ([thingino wiki](https://github-wiki-see.page/m/themactep/thingino-firmware/wiki/Camera:-Hualai-(Wyze,-Atom,-Neos,-Personal))).
- **No on-device detector.** Open T41 NPU work reached only 1.75 s per tiny inference ([thingino-accel](https://awesome.ecosyste.ms/projects/github.com%2Fopensensor%2Fthingino-accel)), and the Pan v3's T31X has no usable NPU path, so detection would be motion boxes only.
- **Preset drift.** Wyze acknowledges drift from gear backlash with no fix for existing units ([Wyze forum](https://forums.wyze.com/t/wyze-cam-pan-v3-drift-update/273068)).

**F2, own build, MCU-class.** A Waveshare ESP32-P4-WIFI6 board ($13.99, with an ESP32-C6 for Wi-Fi 6; [Waveshare](https://www.waveshare.com/esp32-p4-wifi6.htm?sku=32020)) and a switchable IR-cut OV5647 camera ($25.99→$24.29; [Waveshare](https://www.waveshare.com/rpi-ir-cut-camera.htm)), on the A+ stepper pan–tilt (§6). The P4 pipeline has three properties that matter:
- **Detector speed.** YOLO11n runs at about 3.1 FPS at 320 px [CALC], and ESPDet-Pico at over 18 FPS at 224 px.
- **Dynamic range.** The ISP is linear-only, 42 dB, with no HDR ([Espressif](https://docs.espressif.com/projects/esp-techpedia/en/latest/esp-friends/solution-introduction/camera/dvp-mipi-csi-camera-solution.html)).
- **Chip revision.** The v1.3 silicon is entering end of life, and its v3.2 replacement is neither pin- nor software-compatible ([Espressif PCN](https://documentation.espressif.com/en/PCN202600801_ESP32-P4_Chip_Revision_v3.2_Upgrade_Chip_Revision_v1.3_Demand_Collection_and_EOL_Plan_Description.html)).

OV5647 support on the P4 board was **not verified**.

**F3, own build, Linux NPU (lead candidate).** A Luckfox Pico Zero (RV1106G3, 256 MB, 8 GB eMMC, Wi-Fi 6; $42.99→$42.31, V\*; [Waveshare](https://www.waveshare.com/luckfox-pico-zero.htm)) and an SC3336 3 MP module ($8.99→$8.31; [Waveshare](https://www.waveshare.com/sc3336-3mp-camera-b.htm)) behind a 6 mm M12 lens, on the A+ pan–tilt. The RV1106 datasheet documents:
- multi-channel video input, with a 3+2-path output;
- HDR (two-frame merge plus tone mapping);
- H.264/H.265/JPEG encoding;
- −20 to 85 °C ambient operation ([datasheet](https://atta.szlcsc.com/upload/public/pdf/source/20250728/0F25565987B346BAFAE15AD3F3BED3E9.pdf)).

Its real risk is software. Measured camera-live throughput is about 7 FPS for Luckfox's YOLOv5 demo at 720×480 ([Luckfox wiki](https://wiki.luckfox.com/Luckfox-Pico-Pi/MPI/)). A community project claims 30 FPS after moving pre-processing to the RGA engine ([luckfox_UAV_detection](https://github.com/alebal123bal/luckfox_UAV_detection)) [MEAS, self-reported]. A permissive-licence detector port has not been demonstrated (§9).

**F4, OEM module.** A Sipeed MaixCAM-Pro (SG2002, Wi-Fi 6, 4 MP), at $115 from a reseller ([Spotpear](https://spotpear.com/index.php/shop/Sipeed-MaixCAM-Pro-AI-YOLO-Camera-OpenCV/MaixCAM-Pro-04A10CAM-NO-Battery.html)); the historical price is $66.99. The SG2002 has the best whole-device measurement of any sub-$60 SoC: YOLO11n at 640 px, 20 FPS peak, 1.5 W ([Seeed reCamera](https://wiki.seeedstudio.com/recamera_benchmarking/)). It is expensive as a finished module. A LicheeRV Nano build (F4b) would be cheap, but its price is only historical ($8.90–13.90; [CNX](https://www.cnx-software.com/2024/02/08/licheerv-nano-low-cost-sg2002-risc-v-arm-camera-display-board-wifi-6-ethernet/)), and camera support was not verified. **F4b is treated as hypothetical.**

**F5, OEM reference.** The earlier report's leading "B-class" design, a Pi Zero 2 W with the IMX500 AI Camera, now with steppers. The IMX500 runs YOLO11n at 640 px in 58.8 ms, but only on the full field of view, and Ultralytics' IMX500 export supports only YOLOv8n and YOLO11n ([Ultralytics IMX500](https://docs.ultralytics.com/integrations/sony-imx500/)). Those models are AGPL. The Zero 2 W was backordered at the retailers checked ([Adafruit](https://www.adafruit.com/product/5291)).

### Common blocks in F1–F5

All five architectures share the same supporting hardware:
- **Supervisor.** The ESN-identical core board (ESP32-C6, SHT45, BMP390, VEML7700, ATECC608B, RTC; $34.42 per node at 35 units, composite estimate on verified parts) acts as supervisor MCU.
- **Temperature channel.** A continuous low-speed aspirated D-35 duct with one SHT45 tab.
- **Sound.** An on-board MEMS microphone, replacing the now-obsolete ICS-43434 ([Digi-Key](https://www.digikey.com/en/products/detail/tdk-invensense/ICS-43434/6140298)).
- **Enclosure.** The "R3" hybrid: a purchased IP65 box, a printed ASA hood and dome bay, a bought dome, a breathable vent, glands and a 0.5 W anti-dew heater.
- **Power.** A host-outlet adapter feeding 12 V over a low-voltage cable.
- **Mount.** A fence or post bracket.
- **Wi-Fi.** A u.FL dipole and the expected 24.5 % extender share at $22.97 ([Newegg](https://www.newegg.com/tp-link-usa-corporation/p/375-0094-000D6)).

### Totals at every quantity

Complete installed core configuration, per deployed device, including spares share and shipping share [CALC]:

| Architecture | 1 | 10 | 30 | 40 | 100 | 1,000 | % verified at 40 (V / V+V\*) |
|---|---|---|---|---|---|---|---|
| F0 XIAO S3 + SG90 (**not an FWP**) | $149 | $106 | $100 | $100 | $85 | $83 | 43 / 48 % |
| F1 Wyze Pan v3 + thingino + ESN core | $209 | $191 | $181 | $181 | $151 | $150 | 31 / 33 % |
| **F2 ESP32-P4 + OV5647 IR-cut + A+** | $362 | $262 | $244 | **$243** | **$197** | $195 | 35 / 37 % |
| **F3 RV1106 Pico Zero + SC3336 6 mm + A+** | $385 | $289 | $271 | **$270** | **$221** | $218 | 15 / 40 % |
| F4 MaixCAM-Pro SG2002 + A+ | $471 | $390 | $372 | $371 | $322 | $319 | 54 / 55 % |
| F4b LicheeRV Nano (hypothetical H/E price) | $332 | $262 | $246 | $246 | $188 | $186 | 11 / 13 % |
| F5 Pi Zero 2 W + IMX500 + A+ | $386 | $322 | $306 | $305 | $257 | $254 | 37 / 46 % |

The quantity-1 column is dominated by per-order shipping. The fall between 40 and 100 is partly real (Adafruit and LCSC 100+ breaks) and partly an artefact: estimated items carry only 1- and 100-unit prices.

### Where the money goes at 40 units (core)

| Block | F1 | F2 | F3 |
|---|---|---|---|
| Camera/optics + compute | $30.8 | $55.8 | $83.0 |
| Environmental core (ESN board + duct + tab) | $54.8 | $54.8 | $54.8 |
| Acoustics (core mic + membrane + windscreen) | $6.3 | $6.3 | $6.3 |
| Actuators/mechanics (A+) | — (in camera) | $26.2 | $26.2 |
| PCB/electronics + power conversion | $7.7 | $13.7 | $13.7 |
| Power supply + wiring | $23.1 | $23.1 | $23.1 |
| Storage | $13.2 | — | — (eMMC) |
| Networking | $9.2 | $9.2 | $9.2 |
| Enclosure, dome, shielding | $13.7 | $29.8 | $29.8 |
| Weatherproofing, connectors | $11.8 | $11.8 | $11.8 |
| Mounting | $9.9 | $9.9 | $9.9 |
| Duty included above | $4.0 | $27.8 | $34.8 |

### Optional enhancements, priced separately

| Option | Incremental at 40 / 100 | Flags |
|---|---|---|
| O1 4-mic 6 cm DOA array (ICS-52000 TDM) + ESP32-S3 audio front end | +$23.4 / +$20.5 | E/V |
| O2 night kit: IR-cut switcher + ~3 W 940 nm IR board + PIR | +$16.3 / +$8.9 | E |
| O3 label station: P-8 passive shield + second SHT45 tab | +$17.0 / +$14.4 | E/V |
| O4 EMT mast where no fence, post or eave exists | +$21.4 | V |
| O5 7-inch acrylic dome (verified $31.95 incl. shipping) in place of the estimated dome | +$23.3 | V |
| O6 solar (~1 W average: 20 W panel, ~130–180 Wh LFP, MPPT) in place of host power | +$158 | E fit on S prices |
| O7 Waveshare 8 mm M12 lens (verified $21.99) in place of the generic 6 mm | +$24.2 | V |

A full research configuration of F3 (core plus O1, O2 and O7) costs **$334 at 40 and $278 at 100**. An F3 configured as a label station costs $287.

### One-time, installation, maintenance and ongoing costs

**One-time costs, common to all architectures: $3,785** [CALC]. This sits on top of hardware and is $95 per probe at 40.

| Item | Cost | Basis |
|---|---|---|
| Bake-off kit (17 candidate boards, cameras and actuators, one each at qty-1 prices) | $448 | V |
| Duty and shipping on the kit | $145 | E |
| PCB rev A/B | $260 | E |
| Prototype filament | $113 | V |
| Tools | $150 | E |
| **Development subtotal** | **$1,116** | |
| Shared calibration references (PT100, aspirated travelling reference, pyranometer, SHT85s, salts) | $1,569 | 88 % verified |
| Validation rigs | $1,100 | E |

Two optional additions:
- **Printers.** Two enclosed ASA-capable printers at $449 each ([SimplyPrint](https://simplyprint.io/articles/best-3d-printer-for-print-farms)) are cheap schedule insurance (§16).
- **F1 teardown kit.** The Wyze route adds about $80 for two teardown units and a flash programmer.

**Running and lifetime costs.**

| Cost type | Amount | Basis |
|---|---|---|
| Labour | ≈270 person-hours for 40 F3 units (shop + field + fixtures), ≈$4,000 at a $15/h shadow rate | §16 |
| Maintenance allowance | $6–10 per probe-year | E |
| Cloud species ID and storage | <$100 per year for the fleet | §9 |
| Electricity (host-borne, P1/P2 policy) | ≈$2–5 per probe-year at NJ's 24.64 ¢/kWh | |
| **Three-year cost per F3 probe** (hardware, one-time share, maintenance, cloud) | **$393 at 40**, $287 at 100 | [CALC] |

## 4. Published camera-live data, not TOPS, ranks the vision platforms

Peak TOPS is a poor proxy for what the FWP needs. The binding task is a nano detector at five or more frames per second on the pixels that matter. The earlier report's Monte Carlo puts the probability of an ID-grade still per visit at 0.31 at 0.5 FPS, 0.75 at 2 FPS and 0.92 at 5 FPS [SIM]. Only a few sub-$60 platforms have any camera-live evidence.

| Platform | Best published evidence | Tag | ISP/pipeline | Toolchain risk | Board price and stock |
|---|---|---|---|---|---|
| SG2002 (reCamera, MaixCAM) | YOLO11n 640 INT8: 20 FPS, 50 ms end-to-end, 1.5 W whole device ([Seeed](https://wiki.seeedstudio.com/recamera_benchmarking/)) | [MEAS, vendor] | Multi-channel output not documented in MaixPy | TPU-MLIR ONNX→cvimodel; MaixPy decoders for YOLOv5/8/11 only ([Sipeed](https://wiki.sipeed.com/maixpy/doc/en/ai_model_converter/maixcam.html)) | MaixCAM-Pro $115 (reseller); Milk-V Duo all sold out ([Arace](https://arace.tech/products/milk-v-duo)) |
| RV1106G3 (Luckfox) | YOLOv5 at 720×480 ≈7 FPS vendor demo; 30 FPS community claim with RGA pre-processing | [MEAS] | VI multi-channel, VPSS/RGA crop and scale, HDR | RKNN: int8 I/O, C API, ReLU swaps; zoo lists YOLOv5/v10/11 for RV1106 ([Rockchip](https://github.com/airockchip/rknn_model_zoo)) | Pico Zero $42.99; Ultra W $46.99 |
| ESP32-P4 | YOLO11n: 0.72 FPS at 640, 3.1 FPS at 320 [CALC]; ESPDet-Pico >18 FPS at 224 | [V-NPU / claim] | Linear 42 dB ISP; PPA crop/scale | ESP-DL INT8 PTQ; 640→320 drops mAP 0.373→0.278 ([ESP-DL](https://docs.espressif.com/projects/esp-dl/en/latest/tutorials/how_to_deploy_yolo11n.html)) | $13.99 board; v1.3 EOL |
| ESP32-S3 | YOLO11n ≈0.25 FPS at 640, ≈1 FPS at 320 [CALC] | [V-NPU] | Basic | ESP-DL | $18.90 XIAO Sense |
| IMX500 | YOLO11n 640 in 58.8 ms, full FOV only | [MEAS] | On-sensor | Ultralytics-only export | $77 |
| RV1126B (Luckfox Aura, reCamera Pro) | "43 FPS YOLO11n 640" marketing claim ([CNX](https://www.cnx-software.com/2026/07/17/recamera-pro-open-ai-camera-supports-computer-vision-llm-vlm-stt-and-tts-workloads/)) | [V-claim] | 2× 4-lane CSI, HDR | RKNN; zoo lists YOLOX/PP-YOLOE for RV1126B | Aura ≈$52 ([CNX](https://www.cnx-software.com/2025/12/16/luckfox-aura-a-raspberry-pi-like-linux-sbc-powered-by-rockchip-rv1126b-soc-with-3-tops-npu/)) |
| STM32N6 | YOLOv8n 192 in 16 ms, NPU only ([ST](https://huggingface.co/STMicroelectronics/yolov8n)); one user measured 3.6 s without correct flags ([ST community](https://community.st.com/edge-ai-134/model-inference-on-stm32n6570-dk-much-slower-than-reported-3-6-s-vs-20-ms-158586)) | [V-NPU] | — | Silent CPU fallback | Not priced |
| Ingenic T31/T41 | 1.75 s per tiny model via a reverse-engineered runtime | [MEAS] | Thingino ecosystem | Closed Venus SDK | In consumer cameras |

**The RV1106 gap is the critical one.** No independent YOLOv8n or YOLO11n figure exists for it. Rockchip's RV1126 benchmark (2 TOPS, NPU only) gives YOLOv8n 35.4 FPS and YOLO11n 17.0 FPS at 640 px ([SenseCraft](https://sensecraft.seeed.cc/ai-lab/en/tutorials/rk/benchmark/cv)), which brackets what a 1 TOPS RV1106G3 might reach [HYP]. The 7-versus-30 FPS spread on the same chip shows that pipeline engineering (zero-copy RGA pre-processing, on-screen display instead of OpenCV drawing) matters more than TOPS.

**Power and sleep.** Measured active power is scarce. The SG2002 figure of 1.5 W is the anchor. For RV1106 the only figure is a user-reported 0.3 W in sleep, and Luckfox says it has "not conducted any relevant tests" on low-power modes ([Luckfox forum](https://forums.luckfox.com/viewtopic.php?p=8201)). That justifies an external supervisor MCU that cuts SoC power at night.

**Classical stages are nearly free.** On x86 they cost 0.06–4 ms per frame: frame difference 0.06 ms, MOG2 1.15 ms, ego-motion estimation 1.9 ms, all at 320×240 [MEAS-x86]. The A7/A53 figures are assumed 5–16× slower [EST]. The recommended pipeline is:
1. MOG2 or a running-average background on a 320-px low-resolution stream, with a persistence filter.
2. A nano detector on one to four native-resolution crops.
3. A 1 FPS downscaled whole-frame pass, because frame differencing missed a slowly moving bird in 0 % of frames.
4. A ByteTrack-style (MIT) centre-distance tracker with MOSSE between detections.
5. Laplacian-variance best-frame selection.

Distance rather than IoU matching matters for tiny birds: it raised SO-HOTA from 44.2 to 55.2 in the winning SMOT4SB entry ([arXiv 2507.12832](https://arxiv.org/pdf/2507.12832)).

## 5. A $5–22 lens decides species-ID range; night imaging is a mammal mode

**Thresholds.** Requirements are set in pixels across the animal, at the resolution where each task runs, and the levels differ by more than an order of magnitude:

| Task | Pixels across the animal | Where measured |
|---|---|---|
| Notice | ≥3 | Motion stream |
| Reliable CNN detection | ≥16 | Detector input |
| Broad taxon | ≥24 | Native crop |
| Species ID, minimum | ≥64 | Native crop |
| Species ID, good | ≥100 | Native crop |
| Behaviour | ≥150 | Native crop [EST] |

Two studies anchor the species threshold. In a six-way raptor study, accuracy reached 0.93–0.95 at 70–84 px crops, against 0.97 at 224 ([arXiv 2609.14247](https://arxiv.org/pdf/2609.14247)). On CUB birds, a model trained at high resolution fell to 21 % when tested at 50 px, against 51 % when trained at matching resolution ([Peng et al.](https://arxiv.org/pdf/1605.06695)). Biophilia must therefore train classifiers on downsampled crops.

**The bottleneck is detection, not classification.** For a chickadee on the 102° Camera Module 3 Wide, the broad-taxon range (9.8 m) is five times the whole-frame 640-px detection range (2.0 m) [CALC]. Detection must run on native-resolution crops or tiles. Tiling helps but is not free: slicing adds 5–7 AP without fine-tuning and 13–15 AP with it ([SAHI](https://arxiv.org/abs/2202.06934)).

**Lens sweep for F3.** The SC3336 sensor is 2304 px wide at 2.45 µm, using GoPhotonics' pitch; the brief said 2.0 µm, a conflict that should be measured on the bench [CALC].

| Lens | HFOV | Chickadee px at 5 / 10 m | ID (64 px) to | Fixed-focus sharp zone (f/2, CoC 2 px) |
|---|---|---|---|---|
| 3.95 mm (stock) | 71° | 39 / 19 | 3.0 m | 0.8 m–∞ |
| **6 mm** | **50°** | **59 / 29** | **4.6 m** | **1.8 m–∞** |
| 8 mm | 39° | 78 / 39 | 6.1 m | 3.3 m–∞ (focused at 6.5 m) |
| 12 mm | 27° | 118 / 59 | 9.2 m | 7.4 m–∞, or two to three focus presets |

The 6 mm lens is the best single fixed-focus compromise for yards with a feeder at 2–4 m. The 8 mm lens suits feeder-free yards where birds sit at 4–10 m. With pan–tilt, the narrower lens costs little coverage. Equivalent figures for the other architectures:
- **Wyze Pan v3**: 64 px on a chickadee only within 1.0 m; for a 15 cm bird, 60 px within 1.4 m.
- **OV5647 with a 3.6 mm lens**: 4.8 m.
- **IMX500 at 66°**: 5.7 m in native stills, but detection runs on the 640-px whole frame, which limits it to 3.6 m.

**Coverage and yield.** The yield Monte Carlo in the optics model (40,000 visits per cell, half at a feeder 4 m ahead) shows the trade-off [SIM]:
- With a feeder, a fixed moderate camera aimed at it gives the highest species-ID yield, 0.50 per visit against 0.07 for a wide lens.
- Without a feeder, a wide detector plus a narrow pan–tilt capture camera triples the species yield of any single camera (0.10–0.13 against 0.01–0.05).
- A hybrid policy that parks on the feeder and patrols when idle approaches both [HYP].

**Blur and exposure.** Birds fly at 8–23 m/s ([Alerstam et al.](https://journals.plos.org/plosbiology/article/info:doi/10.1371/journal.pbio.0050197)), about 115°/s at 5 m, which no candidate pan–tilt can follow. Tracking is therefore for perched, hopping and walking animals. At 1 klx (dark overcast), the exposure needed for SNR 20 gives tens of pixels of blur on a flying bird [CALC, ±2×]. Exposure should be capped near 1–2 ms with gain allowed to rise, and dusk treated as a perched-only regime.

**Night imaging** is feasible for mammals at modest power. The model ranges at 1/30 s and 3 W, 850 nm (±2× because absolute NIR quantum efficiencies were not found) are [CALC]:

| Sensor | Detect | Classify |
|---|---|---|
| IMX462 | ≈10 m | 5 m |
| SC3336 | ≈5.3 m | 2.7 m |
| IMX708 NoIR (small pixels) | ≈2.6 m | — |
| OV5647 NoIR (small pixels) | ≈2.1 m | — |

The 940 nm option costs about 25–30 % of range, but it is the conservative welfare choice. Ferrets responded to 870 nm IR above chance, while one ferret "definitely could not see IR at 920 nm" ([Newbold & King 2009](https://publish.csiro.au/wr/WR08083)). Feral cats showed no detection difference between white-flash and IR cameras ([Paton et al.](https://publish.csiro.au/ZO/fulltext/ZO24005)). Three night-mode design rules follow:
- **Energy.** Continuous IR costs 15–44 Wh per December night, while PIR-gated IR (50 events × 60 s at 3 W) costs about 2.5 Wh. Night mode should be PIR-gated and mammal-only.
- **Illuminator placement.** A dome camera reflects its own IR unless a seal ring touches the dome ([Axis](https://whitepapers.axis.com/en-us/ir-reflections-in-dome-cameras)). A camera moving inside a fixed dome cannot keep that seal, so the illuminator must sit outside the dome.
- **Night classifiers.** Day-trained models transfer poorly: sika deer recall was 0.63 when a day-trained model was tested on night IR crops ([SatoyamaCT](https://arxiv.org/pdf/2609.30278)). Night needs its own training data.

**Feasible versus aspirational taxa.** Birds and medium mammals are feasible within the ranges above. Squirrels reach species-minimum pixels at about 24 m on a 68° lens. Herptiles and insects are aspirational: a 5–6 cm frog or butterfly gets 3 px in a 640-px input at 5 m [CALC]. Insects need a dedicated close-range instrument (§19).

## 6. A geared stepper inside a fixed dome carries the camera with margin

**Loads.** Inertial torque is under 0.3 mN·m even at 1,000°/s² [CALC]. Torque needs, with a ×3 factor on gravity, friction and cable (friction and cable assumed 1–5 mN·m [EST]):

| Payload | Gravity torque | Tilt need (×3) |
|---|---|---|
| 45 g board + M12 lens, CG 8 mm off-axis | 3.5 mN·m | **14–26 mN·m** |
| Same, balanced to 2 mm with an M5 nut | — | ≤18 mN·m |

Wind is the reason for the dome:

| Head | Force at 20 m/s | Torque at the motors |
|---|---|---|
| Static 150 mm dome | 2.1 N, all reacted by the fixed shell and mast | 0 |
| Exposed head | — | Several mN·m, reversing inside the gear backlash band |

On an exposed head the reversing gust torque flaps the camera by the full 0.5–2° of backlash, which is 30–140 px. That is the strongest argument for the fixed dome.

| Actuator | Output torque | Unpowered hold | Resolution | Speed | Peak current | Cold rating | $ at 1 / 100 |
|---|---|---|---|---|---|---|---|
| SG90 | 176 mN·m | Gear friction | 0.95° (deadband) | 600°/s | ~0.65 A | **0–55 °C** | 2.50 / 1.20 [EST] |
| MG90S | 196 | Gear friction | 0.47° | 667°/s | 0.86 A | −25 to 70 °C | 4.95 / 2.20 |
| **28BYJ-48 + ULN2003** | **29.4 (pull-in)** | **59–118** | **0.088°** | **53–88°/s** | **0.16–0.30 A, coil-limited** | Not found | **3.00 / 1.60** |
| Feetech SCS0009 | 226 | Gear friction | 0.29° | 600°/s | 1.0 A | −15 °C | 9.9 / 7 [EST] |
| ST3215 (earlier baseline) | 2,942 | Gear friction | 0.088° | 270°/s | 2.7 A at 12 V | — | 21.99 / 16.99 |

Sources: the 28BYJ-48 datasheet ([PDF](https://cdn.shopify.com/s/files/1/0015/7571/4865/files/datasheet_28BYJ-48.pdf)) and measured gear ratio of 2,037.9 steps/rev ([splitflap](https://github.com/scottbez1/splitflap/wiki/Motor-info)); the SG90 datasheet ([PDF](https://tams.informatik.uni-hamburg.de/lehre/2023ss/vorlesung/es/doc/sg90.pdf)); the ST3215 ([Waveshare](https://www.waveshare.com/st3215-servo.htm)).

**The recommended mechanism, "A+",** follows the consumer-camera design a teardown found: a five-wire 64-step geared stepper, a ball bearing at the pan joint, a hard stop and a flat-flex cable loop instead of a slip ring ([Simplexity](https://www.simplexitypd.com/blog/pan-tilt-security-camera-teardown)). It has:
- two 28BYJ-48 steppers driving directly, pan through a 6804 or 608 bearing;
- printed hard stops at ±177° pan and −32°/+92° tilt;
- a $1.50–2.00 Hall home switch on tilt, and an MT6701 absolute magnetic encoder on pan ($1.51 at 30, but **0 in stock**; [LCSC](https://www.lcsc.com/product-detail/C2913974.html));
- the camera pupil on both axes and at the dome centre to within ±5 mm.

Its pan–tilt-plus-protection BOM is about $22 at 40 and $17 at 100, against $55 and $50 for the ST3215 baseline [CALC, ~60 % estimated].

**Repeatability comes from image registration, not motors.** In the revisit Monte Carlo (2,000 visits) [SIM]:
- open-loop unidirectional p95 is 0.31–0.34°;
- one registration-guided correction brings it to 0.04°;
- warping by the residual homography leaves about 0.6 px, a limit set by registration noise.

The MG90S stays at 0.43° after correction because of its deadband. All candidates land within the ±3.3° capture range. Wyze's own diagnosis of drift as backlash ([Wyze forum](https://forums.wyze.com/t/wyze-cam-pan-v3-drift-update/273068)) supports an algorithmic fix: approach from one direction, home once a day on the Hall switch, and flag step loss when the registration offset exceeds 3 half-steps.

**Power, noise and wear.**
- **Power.** Steppers must be de-energised after each move. Held through daylight, two motors would burn 19–36 Wh/day; switched off, the 59–118 mN·m friction still holds 20–270× the tilt load. Motion energy is then 0.09–0.89 Wh/day at 500–5,000 moves.
- **Peak current.** Peaks are coil-limited, so a jam cannot brown out the rail. A stalled ST3215 draws 2.7 A at 12 V.
- **Noise.** Airborne motor noise below 35 dB at 10 cm falls to about 15 dB at 1 m [CALC].
- **Wear.** At 2,000 moves/day, potentiometer-servo life is about 0.3–1.4 years against 1.4–14 years for the stepper gearbox [EST; no manufacturer life ratings exist]. A ±5 % deadzone before recentring cuts move counts 3–10×.

**Speed is the A+ weakness.** Its 53–88°/s is marginal for a 10° recentre in 0.3 s and unverified at high step rates. The fallback is variant "E": the same stepper pan with a 600°/s SCS0009 bus servo on tilt, about $26 at 40.

## 7. Keep the trigger loop, but protect a random sampling stream

**Prior art.** The overview → detect → recentre → burst → return → inspect loop is sound, and each ingredient already exists in a separate literature:
- **Robotic bird cameras.** CONE-Welder ran for about a year and identified 74 species, but it scheduled frames to satisfy human requests ([CONE](https://goldberg.berkeley.edu/pubs/CONE-Netrob-2009.pdf)). ACONE used fixed cameras ([ACONE](https://goldberg.berkeley.edu/pubs/dez-ni_ACONE_v15.pdf)).
- **Edge PTZ wildlife apps.** The Sage PTZ app logs detections with PTZ coordinates. Its page does not say whether visited viewpoints or dwell are logged ([Sage](https://sagecontinuum.org/labs/ptz-app)).
- **Statistics.** Adaptive selection biases naive estimators unless inclusion probabilities are known. This is Thompson's adaptive cluster sampling result ([Thompson 1989](https://www.math.ku.dk/bibliotek/arkivet/preprints-fra-ims/1989/preprint_1989_-_no_5_thompson__steven_k._-_adaptive_cluster_sampling.pdf)); bandit-collected data make IPW heavy-tailed without adaptive reweighting ([Hadad et al. 2021](https://pubmed.ncbi.nlm.nih.gov/33876748/)).

**Simulation set-up.** Six poses, 12 h of daylight, 16 species including 4 rare ones, 100 days, common random numbers across policies [SIM].

| Policy | IDs/day | Species/day | P(rare IDed when present) | Common-feeder share | Naive rate bias, feeder / hedge | Design-based HT |
|---|---|---|---|---|---|---|
| Fixed on feeder | 374 | 6.1 | 0.00 | 88 % | −11 % / n.a. | — |
| Patrol (60 s) | 137 | 10.6 | 0.18 | 46 % | −1 % / +1 % | — |
| Stratified random | 135 | 10.4 | 0.17 | 49 % | +2 % / +4 % | unbiased, daily CV 66 % |
| **Trigger (operating concept)** | **460** | **10.8** | 0.22 | 32 % | **+496 % / +1,617 %** | not available |
| Thompson sampling (diversity reward) | 228 | 10.2 | 0.12 | 65 % | +6 % / +19 % | — |
| Occupancy information gain | 105 | 10.0 | 0.12 | 62 % | −14 % / −41 % | — |
| **HYBRID (trigger + IG inspections + feeder saturation + ε = 0.25)** | **363** | **10.8** | 0.23 | 31 % | +215 % / +367 % | **unbiased, CV 104 %** |

Sources: [base_100d.txt in the code package]; ranges from the 13 sensitivity scenarios.

**The HYBRID policy is the "possibly superior adaptive implementation".** It keeps 79 % of the trigger's identifications and all of its species richness. It also gives every pose a known non-zero inclusion probability at every hour. Its three components:
- **Feeder saturation** ignores a pose for 120 s after a burst that saw only species already identified five or more times that day. This pushes effort to hedges and fences.
- **Information-gain inspections** are confined to ordering inspections. When priors were misspecified, information gain as a whole-schedule controller collapsed to 0.8 % minimum effort share, while HYBRID was unchanged.
- **The random stream at ε = 0.25** trades about 7 % of identifications against ε = 0.1 for half the HT variance. At ε = 0.5 identifications drop 19 %.

Pure bandits did not beat simple designs, because novelty reward accumulates at the feeder.

**Verification and pooling.** A 150-day check gave HT/truth of 0.97–1.04 for the random design and mostly 0.92–1.04 for hybrids [SIM]. Daily per-unit estimates are noisy (CV ≈ 1), so rates should be pooled over unit-days. 35 units × 7 days would give roughly 7 % CV if unit-days were independent [CALC], which they are not.

**Analysis rules.** A Poisson GLM with a log-effort offset on HYBRID data overestimated the feeder rate 3.2× and the hedge rate 4.8×. Only the random-stream stratum recovered the truth [SIM]. The resulting rules:
- Rates and diel curves use only random-stream blocks, or Horvitz–Thompson/Hájek weights.
- Adaptive bursts feed identification, richness, behaviour and image quality, and count only as presence data.
- Detections are reported as "IDs per standard minute", never as abundance.

**Ecological priors.** Two diel patterns are well supported:
- feeder use peaking 3–5 h after sunrise ([Lajoie et al. 2019](https://fael.forestry.oregonstate.edu/sites/default/files/2019_Lajoie%20et%20al._Ecol%20%26%20Evol.pdf));
- general activity peaking near sunrise, more concentrated in winter ([USGS](https://www.usgs.gov/publications/effect-time-day-bird-activity)).

Weather had no meaningful effect on feeder visits in direct measurements, so weather is logged, not scheduled on. Feeder poses are baited sites, so their diel curves must not be generalised ([Rowcliffe et al.](https://discovery.ucl.ac.uk/id/eprint/1446917/1/mee312278.pdf)).

**Effort log.** Every segment of camera time is a logged row carrying:
- pose ID and habitat class;
- commanded and measured pan/tilt;
- settled start and end times;
- a reason code (`random_std`, `overview_cue`, `acoustic_cue`, `inspect_ig`, `dwell_extension`, `maintenance` and others);
- the inclusion probability π, or NA for adaptive segments;
- detector version, threshold, exposure, gain, lux, IR state, weather;
- an unavailable flag with its cause;
- zero counts, because non-detections are data.

An example day of 997 segments is in the code package.

**Movement budget and short visits.** Moves per day run at 500–900 for adaptive designs [SIM]. For welfare (§18) they should be capped by a slew budget and an A/B disturbance test. Trigger designs catch short seed-grab visits poorly: P(ID | visit < 5 s) is 0.18 for the trigger policy against 0.62 for a fixed feeder view. That is why parking on the feeder when idle matters.

## 8. Acoustics run on their own; DOA cues the camera only when the gain pays

**Models and compute.**
- **BirdNET.** V2.4 has 6,522 classes and works from 48 kHz input. On a Raspberry Pi 3B+, 8-bit BirdNET took 0.978 s and 2.79 J per 3 s window ([Ciapponi et al.](https://arxiv.org/html/2509.20103v1)). Scaling that, real-time BirdNET is plausible on a Pi Zero 2 W but not on a single Cortex-A7 (RV1106, an estimated 4–8 s per window) or on the SG2002 CPU [EST].
- **MCU-class detectors** are proven only for few-species models. BioDCASE 2025 entries ran a single-species detector on an ESP32-S3 in 4–17 kB and 7–24 ms ([BioDCASE](https://biodcase.github.io/challenge2025/task3)).

The practical design is:
- an on-device speech gate and band-energy event detector;
- deferred local BirdNET analysis of triggered windows, queued by day and processed overnight on mains power [HYP];
- DOA computed on the buffered multichannel window only after a detection.

**Privacy pipeline.** Audio is the larger legal risk (§18). The standard BirdNET node writes a file before classifying. The Sage edge redaction instead zeroes speech in RAM before saving and fails closed, but its recall is unmeasured ([Sage](https://sagecontinuum.org/science/2026/speech-redaction-at-the-edge)). The default should therefore be detections and DOA metadata only, with speech-flagged windows dropped whole. Clip upload is opt-in per host.

**Hardware.** All microphones must share one sample clock. In simulation, a 3-sample (62.5 µs) skew on one microphone drove median error to 12–27.5° [SIM]. The digital options:
- the ICS-52000 TDM chain, up to 16 microphones on one line sampling synchronously ([datasheet](https://www.farnell.com/datasheets/2632667.pdf));
- T5838 PDM pairs.

The camera SoCs' codecs are not enough: Luckfox's ADC defaults to the left channel only ([Luckfox audio](https://wiki.luckfox.com/Luckfox-Pico-Ultra/Audio/)), and MaixPy documents only one-channel recording. Option O1 therefore uses an ESP32-S3 module ($3.96 at 30; [LCSC](https://www.lcsc.com/product-detail/C2913201.html)) as the audio front end. Foam windscreens attenuate wind noise by 15–25 dB with under 0.4 dB loss below 1 kHz ([Hill et al.](https://physics.byu.edu/docs/publication/1581)).

**Array maths.** Spatial aliasing sets in at 5.7 kHz for 3 cm spacing, 2.9 kHz for 6 cm and 1.7 kHz for 10 cm, all inside the bird band. Broadband steered-response search tolerates this; tonal calls do not. The Cramér–Rao bound is under 1° for a 0.1 s call at 0 dB [CALC]. Observed errors are much larger, so multipath, ambiguity and interference, not noise, limit accuracy.

**Simulated DOA performance** (yard model with lawn and house-wall reflections, diffuse traffic noise, 60 trials per configuration) [SIM]:

| Configuration | Result |
|---|---|
| 3-mic triangle, 6 cm, 3-D SRP-PHAT | Median azimuth error 1.4–2.6°; P(error <15°) 0.93–1.00 at SNR 0–20 dB |
| 4-mic square, 6 cm | Median 1.1–2.0°; P(<15°) 0.97–0.98 |
| 4-mic square, tree-top sources, **azimuth-only grid** | **P(<15°) collapses to 0.27** |
| Same, elevation included in the search | P(<15°) 1.00; elevation median 2.2° |
| Tonal whistle | P(<15°) 0.17–0.23; 0.48–0.63 with species-band masking |
| Fan at 10 dB SIR, species mask | P(<15°) 0.85 (3-mic) / 0.95 (4-mic) |
| Two equal-level simultaneous singers | Both resolved in only 22–52 % of trials |

Four rules follow:
- always search elevation;
- mask by the species' own band, which comes free from the classifier;
- mute during camera moves;
- never count two individuals from one array.

For comparison, a 16-channel HARKBird array measured about 5° azimuth error in a forest ([Suzuki et al. 2023](https://doaj.org/article/8ecf165d54cc4bdf8fbfef79bc629a80)), and the DCASE 2025 stereo SELD baseline had 23° error ([arXiv 2507.12042](https://arxiv.org/html/2507.12042v1)). The 16-channel figure is a sensible field ceiling.

**Ranges.** Measured songbird source levels convert to about 75–86 dB SPL at 1 m ([Dutilleux](https://arxiv.org/html/2409.10957v1)). An 80 dB source over a 45 dBA background is detectable to about 82 m, and DOA meets a conservative +10 dB requirement to about 37 m [CALC, assumed thresholds]. Acoustic range therefore far exceeds camera ID range.

**Cueing policy.** Because the microphone hears far beyond camera range, a value-of-information rule decides slews. Slew only if:

E[gain] = P(true) × P(still present) × P(in FOV) × p_vis × P(range ≤ ID range) × value − cost(view loss, tracking interruption)

is positive and beats waiting one more window. In simulation [SIM]:
- **Quiet view:** this rule gave the most cue confirmations (45.6/day, against 42.5 for always-slew and 40.4 for a threshold rule), with zero tracking interruptions.
- **Busy feeder view:** it removed all interruptions, against 63.7/day for the threshold rule.

A randomised version with logged propensities costs about 9 % of confirmations but allows off-policy evaluation. In the viewpoint simulation, acoustic cues gave no measurable gain in identifications or richness. Cueing is therefore optional, never mandatory, and the camera works without audio.

**Verification bias corrects the earlier report.** Counting camera confirmations as truth underestimated BirdNET precision by 0.44–0.52. Correcting with a modelled confirmation probability still left RMSE of 0.26–0.28. A stratified random expert audio review, blind to the camera, gave bias of about 0 and RMSE of 0.025 at 50 episodes per species per device-season [SIM]. That is consistent with:
- Begg–Greenes missing-at-random logic ([tutorial](https://arxiv.org/html/2509.12217v1));
- validated-subset occupancy models ([Chambert et al.](https://www.usgs.gov/publications/a-new-framework-analysing-automated-acoustic-species-detection-data-occupancy); [Stratton et al.](https://www.usgs.gov/publications/coupling-validation-effort-situ-bioacoustic-data-improves-estimating-relative-activity)).

**Fusion and modelling.** The camera belongs in a multi-method false-positive occupancy model ([Miller et al. 2011](https://www.usgs.gov/publications/improving-occupancy-estimation-when-two-types-observational-error-occur-non-detection)), not in the denominator of a precision estimate. Late fusion should combine calibrated per-species probabilities: raw BirdNET calibration error was 0.17–0.28, and "fusing uncalibrated scores did not fix calibration" ([Sajja et al. 2026](https://arxiv.org/pdf/2609.35863)).

## 9. Train permissive detectors on Biophilia's own data now; an own audio classifier is a multi-year project

*This section is engineering guidance on licences, not legal advice. A mentor with IP experience, or counsel, should review the final model and data inventory before any incentive payments rely on model outputs.*

**Visual models.** Ultralytics states that "all Ultralytics YOLO trained models fall under the AGPL-3.0 License by default". It says the licence "covers the training code and the models produced by that training code". Proprietary or embedded use without open-sourcing needs an Enterprise licence ([Ultralytics](https://www.ultralytics.com/license)). So training your own detector with Ultralytics code does not escape AGPL. AGPL is copyleft, not a non-commercial licence: Biophilia could comply for free by publishing the complete device firmware, training code and weights, including for network use. If any part of the incentive or financial system is to stay closed, the clean route is to train with permissive frameworks:
- YOLOX, NanoDet, PaddleDetection PicoDet, RT-DETR, D-FINE and RF-DETR (all Apache-2.0);
- the MIT "YOLO" re-implementation by Wong and Tsui;
- ByteTrack and BoT-SORT (MIT) for tracking, rather than SORT (GPL-3.0) or BoxMOT (AGPL-3.0).

The licence files for all of these were checked ([YOLOX](https://raw.githubusercontent.com/Megvii-BaseDetection/YOLOX/main/LICENSE); [NanoDet](https://raw.githubusercontent.com/RangiLyu/nanodet/main/LICENSE); [RT-DETR](https://raw.githubusercontent.com/lyuwenyu/RT-DETR/main/LICENSE); [PaddleDetection](https://raw.githubusercontent.com/PaddlePaddle/PaddleDetection/release/2.8/LICENSE); [MIT YOLO](https://raw.githubusercontent.com/MultimediaTechLab/YOLO/main/LICENSE); [ByteTrack](https://raw.githubusercontent.com/ifzhang/ByteTrack/main/LICENSE)). Two traps to avoid:
- **YOLOv5, YOLOv10 and Rockchip's YOLOv5 fork all descend from Ultralytics-era code.** YOLOv10's repository is AGPL-3.0 and Ultralytics YOLOv5 is AGPL.
- **MegaDetector licences differ by variant.** The MDv6 Ultralytics variants are AGPL; the MIT YOLOv9-c (9.7 M parameters, animal recall 74.8) and Apache RT-DETR-c (20 M, 81.1) variants are permissive ([MegaDetector zoo](https://microsoft.github.io/CameraTraps/model_zoo/megadetector)). The permissive ones are good starting weights and server-side teachers. At 10–20 M parameters they are too heavy for the edge.

**Deployability on the chosen NPUs is the open technical question.**

| Toolchain | What the documentation shows | Status for a permissive detector |
|---|---|---|
| RKNN (RV1106) | Rockchip's Apache-2.0 model zoo marks RV1103/RV1106 support as "limited". Its RV1106 detection entries are YOLOv5, YOLOv10 and YOLO11; YOLOX and PP-YOLOE are listed only for RV1126B and the RK35xx parts ([Rockchip](https://github.com/airockchip/rknn_model_zoo)). RT-DETR's LayerNorm is unsupported on RV1106 (earlier notes). | Unverified. YOLOX-nano and NanoDet use plain convolutions and should convert with ReLU swaps [HYP]. |
| TPU-MLIR (SG2002) | Accepts fixed-shape ONNX with supported operators; MaixPy ships decoders only for YOLOv5/8/11 ([Sipeed](https://wiki.sipeed.com/maixpy/doc/en/ai_model_converter/maixcam.html)). | A permissive model needs its own post-processing code. |
| ESP-DL (ESP32-P4) | Deploys quantised custom models; Espressif's YOLO11n example is Ultralytics-derived. | ESPDet-Pico's licence was not verified. |
| IMX500 | Ultralytics-only export. | Fails the permissive gate unless Sony's own converter handles another architecture (unverified). |

**Retire this risk first.** In the first bake-off week, export YOLOX-nano and NanoDet-Plus at 320 px and check three things on RKNN, TPU-MLIR and ESP-DL: (a) whether conversion succeeds; (b) INT8 mAP against FP32 on a held-out Biophilia set; (c) camera-live FPS on the board. If the RV1106 conversion fails, the interim choice is explicit: run YOLO11n under AGPL and open-source firmware and weights, or move to RV1126B, where YOLOX is listed. Both preserve the plan.

**Training data carries its own licences.** Know the terms of every public source before training on it:

| Source | Terms | Use |
|---|---|---|
| NABirds | "Supplied for non-commercial research purposes only"; may not be used "to make products of any kind" without permission ([Cornell](https://dl.allaboutbirds.org/merlin-computer-vision-terms-of-use)) | Benchmarking only; never in shipped weights |
| CUB-200-2011 | Restricted to non-commercial research and education ([Caltech](https://www.vision.caltech.edu/datasets/cub_200_2011/)) | Same |
| iNaturalist 2021 | Each image carries its own licence field; the competition rules ask users not to scrape iNaturalist or GBIF ([iNat comp](https://raw.githubusercontent.com/visipedia/inat_comp/master/2021/README.md)) | Filter to CC0 and CC-BY items only |
| Xeno-canto | Recordings are published under Creative Commons licences, chosen per recording ([Wikipedia](https://en.wikipedia.org/wiki/Xeno-canto)); the NC share was not verified | Filter to CC0, CC-BY or CC-BY-SA after legal review |
| Macaulay Library | Media are not for personal download; research access is by request; "for all commercial uses … a license agreement is required" ([eBird support](https://support.ebird.org/en/support/solutions/articles/48001064551-requesting-and-downloading-media)) | Only with a written agreement |
| LILA camera-trap sets (ENA24, NACTI, Caltech Camera Traps, Ohio/Indiana small animals) | Not shown on the index page ([LILA](https://lila.science/datasets)) | Mammal and herptile pretraining once each dataset's licence is confirmed |

The most valuable and least encumbered source is Biophilia's own footage and audio, collected under host consent (§18). It also matches the elevated backyard viewpoint that no public dataset has.

**Acoustic models.** The BirdNET FAQ states that the models are CC BY-NC-SA 4.0 and that **"custom models trained with BirdNET-Analyzer are also subject to the same licensing terms"** ([BirdNET FAQ](https://birdnet-team.github.io/BirdNET-Analyzer/faq.html)). A regional classifier built on BirdNET embeddings therefore stays non-commercial. Two alternatives fall short for now:
- **Perch 2.0** (12 M parameters, 14,795 classes) is a stronger foundation model ([arXiv 2508.04665](https://arxiv.org/html/2508.04665v1)). A community ONNX conversion is tagged Apache-2.0, but the licence of Google's original weights was not confirmed ([tphakala](https://huggingface.co/tphakala/Perch-v2-Models)).
- **A fully independent New Jersey classifier for about 150–250 species** is a longer-term project. Small own models reach roughly 70 % on 70 species ([WrenNet](https://arxiv.org/html/2509.20103v1)), and every species needs hundreds of labelled clips. At about 300 clips per species for 200 species, that is about 60,000 labelled clips [EST], realistically one to two field seasons of Biophilia recordings plus permissively licensed Xeno-canto items.

The interim plan:
- use BirdNET only for research and educational data that no reward or payment depends on;
- write to ccb-birdnet@cornell.edu for written clarification, or a licence, before any incentive uses acoustic outputs;
- meanwhile collect and label Biophilia's own audio, starting with a few-species own-licence detector of the BioDCASE kind for the commonest NJ yard species.

**Feasible January timeline for vision.**
- **Pretraining.** Start from a permissive pretrained checkpoint (COCO-pretrained YOLOX-nano or NanoDet), plus pseudo-labels from MegaDetector v6 MIT/Apache run server-side on the first two to three weeks of cohort-1 footage.
- **Labelling.** Fine-tune on about 3,000–5,000 labelled frames with 2–4 classes (bird, mammal, herptile, person), using native-scale crops. Camera-trap active learning reached state-of-the-art accuracy with about 0.44 % of 3.2 M images labelled ([Norouzzadeh et al.](https://arxiv.org/abs/1910.09716v1)), which supports pre-label-and-correct workflows.
- **Annotation effort.** At an estimated 10–20 s per frame with pre-labels, 4,000 frames take about 11–22 person-hours, or 17–33 h with 50 % quality-control review [EST].
- **Test set.** Build a stratified test set with distance stakes at 2–15 m. About 100 positives per pixel bin gives ±6–8 point recall confidence intervals [CALC].
- **Compute.** Free tiers suffice for fine-tuning a nano model. Kaggle provides T4/P100-class GPUs, with users reporting about 30 h a week (Kaggle publishes no number), and Colab's free tier offers limited T4 sessions; Modal's Starter plan includes $30 a month ([gpuperhour, Sep 2026](https://gpuperhour.com/blog/free-cloud-gpus-and-credits); [Modal](https://modal.com/pricing)). A few-thousand-image nano fine-tune is a matter of GPU-hours, not days [EST].
- **Server-side species ID.** Cloud ID on uploaded crops costs about $0.005–0.02 per 1,000 crops at list prices [CALC]. Apache-licensed SpeciesNet is the mammal and general backbone ([google/cameratrapai](https://github.com/google/cameratrapai)). A Biophilia bird classifier fine-tuned on CC0/CC-BY images and its own crops comes later.

The total direct cost of the vision model plan is about $0–100 of compute plus 30–60 person-hours of labelling for cohort 1 [EST].

## 10. What is original, and what is prior art

**Prior art; claim none of it:**
- **Sound-steered PTZ cameras.** Axis directional audio detection turns a PTZ toward sound ([Axis](https://whitepapers.axis.com/en-us/directional-audio-detection)).
- **Bird microphone arrays computing azimuth and elevation.** US 12063484 claims a common-clock PDM microphone array, CIC decimation and azimuth-plus-elevation output, and mentions no camera ([Google Patents](https://patents.google.com/patent/US12063484)).
- **Pan–tilt wildlife cameras with audio corroboration.** US 11134221 describes audio classification that corroborates visual counts but not audio steering ([Google Patents](https://patents.google.com/patent/US11134221B1/en)).
- **Robotic bird cameras** (CONE, ACONE).
- **Audio–video synchronised localisation** ([Verreycken et al.](https://pmc.ncbi.nlm.nih.gov/articles/PMC8581004)).
- **Multi-method and false-positive occupancy models.**
- **Information-gain review selection** ([ACORN](https://arxiv.org/pdf/2609.25657)).

**Plausibly original** contributions, framed as validated integration plus method and pending a proper patent and literature search:
- **(i)** An adaptive PTZ viewpoint policy whose adaptive effort is fully logged and which keeps a protected randomised stream with known inclusion probabilities. No published wildlife PTZ system with this combination was found.
- **(ii)** Decision-theoretic acoustic-cue camera attention with explicit view opportunity cost and logged propensities, allowing IPW and off-policy evaluation.
- **(iii)** Treating the cued camera as a conditional imperfect reference inside a multi-method false-positive occupancy model, with precision taken from a camera-independent audit.
- **(iv)** Network co-hearing analytics.

**Distributed cooperation among neighbouring FWPs** is physically limited:
- **Multilateration across yards is infeasible.** One millisecond of NTP error equals 0.34 m of range-difference error, and Internet NTP is typically limited to about 1 ms ([NIST](https://tf.nist.gov/general/pdf/2776.pdf)). Free-running crystals drift 1.2–3 ms per minute. At 100 m spacing and a 60 m detection radius, only 4 % of heard calls reach three or more probes [SIM].
- **Two-probe bearing intersection is coarse.** With surveyed private positions and calibrated orientation it gives median 8–18 m and p90 18–38 m error. On privacy-coarsened coordinates it fails (159 m median) [SIM].

Feasible network products are therefore statistical:
- detection-radius estimates from co-hearing;
- neighbour corroboration likelihood ratios, useful only for dense pairs and rare loud species;
- dawn-chorus and migration timing maps at 100–200 m;
- shared hierarchical calibration;
- staggered exploration schedules.

The "co-hearing" analyses are the defensible network contribution, never individual tracking.

## 11. Reconciliation with the environmental instrumentation architecture

**ESN ⊂ FWP holds by construction.** Every FWP carries the same ESP32-C6 core board, firmware, sensor tab, calibration path and siting rules as the ESN. The FWP only populates additional ports and adds three supervisor duties: SoC power gating, a hardware watchdog, and relaying provisioning credentials to the SoC.

**The separate supervisor costs $15–20 more** than putting the sensors on the camera SoC's bus. It buys four things:
- environmental logging through Linux crashes and over-the-air updates;
- native signed A/B updates with rollback on the ESP32 ([ESP-IDF OTA](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c6/api-reference/system/ota.html)), whereas the Luckfox SDK documents no A/B scheme ([Luckfox SDK](https://wiki.luckfox.com/Luckfox-Pico-Ultra/SDK/));
- a hardware watchdog;
- night power-gating worth 4.4–5.5 Wh/day [CALC].

The cost assembly therefore keeps it in every architecture. The E2 cost-down (sensors on the SoC bus) is reported but not recommended.

**One conflict needs an explicit resolution.** The earlier report put a P-8 passive shield on every node plus a duct on every FWP. The integration notes propose an aspirated-only channel on most FWPs, with dual passive-plus-aspirated "label stations" on 12 of 40, saving $378–434 and 168–280 printer-hours. The resolution:
- **All 10 first-cohort FWPs are dual-channel label stations (+$17 each).** They are the comparator and training set the ESN correction needs.
- **Units 11–40 move to the 12-of-40 stratified mix** once co-location shows the aspirated channel behaves.
- **The rule is at the variable level.** Aspirated FWPs remain a strict superset of the ESN's variables, and the label stations keep the instrument-level subset where it matters for correction training.

**Other choices carried over or corrected:**

| Topic | Decision |
|---|---|
| Aspiration | Continuous low-speed aspiration is kept. The Noctua-class fan is rated only to −10 °C ([Noctua](https://www.noctua.at/products/nf-a4x10-5v/specifications)), so tach and current are logged and spare fans stocked. |
| Duct siting | Never above the box: a 2 W box raises air 1.2 K at 0.5 m directly above it in calm air. The duct goes at least 0.3–0.5 m sideways and at the same height or below, with the fan at least 0.3 m from the microphone [CALC]. |
| Solar | NASA POWER sizing from the earlier reports stands. The P2 mid policy (0.97 W average) needs a 20 W panel and 129 Wh of warmed LFP at LOLP < 5 % ([NASA POWER](https://power.larc.nasa.gov/api/temporal/climatology/point?parameters=SI_EF_TILTED_SURFACE,ALLSKY_SFC_SW_DWN&community=RE&longitude=-74.45&latitude=40.5&format=JSON)). That matches the earlier 20 W/133 Wh for 1 W. At about $120–210, solar remains a special case. |
| Pan–tilt | The earlier ST3215 bus-servo recommendation is superseded by A+ steppers. |
| Compute | The earlier B-class IMX500 recommendation is demoted by the AGPL export path, full-FOV-only detection and Zero 2 W stock. |
| BirdNET validation | "Camera-in-the-loop BirdNET precision calibration" is retracted (§8). |
| Instrument health | The camera views a fiducial on the duct in a fixed calibration pose. Paired with the fan tach and the nightly heater pulse, it separates "fan dead" from "intake blocked or iced". |

**Power and connectivity.** The recommended FWP power feed is an indoor listed Class 2 12 V adapter, then 18–20 AWG low-voltage cable, then a buck converter with fuse, TVS and reverse protection at the node:
- At the 13.4 W high-case peak, 12 V over 10 m of 20 AWG drops 6 %, while 5 V over 5 m of 24 AWG drops 45 % [CALC].
- Students should never install 120 V wiring. Outdoor receptacles must be GFCI-protected ([Eaton](https://ssl-uk.eaton.com/us/en-us/markets/residential/nec-2023-updates/gfci-210-8f-outdoor-outlets.html)), and cords must not run through windows or doors ([IAEI](https://iaeimagazine.org/electrical-fundamentals/holiday-lighting-outside-electrical-receptacles)).
- On Wi-Fi, a module's PCB antenna inside the housing leaves about 51 % of simulated NJ homes short of a 10 dB uplink margin. An external dipole cuts that to about 29 %, and an extender to about 13 % [SIM, mostly assumed inputs; sensitivity 14–62 %]. Low-E windows cost 23.6–26.3 dB on average ([Zhekov et al.](https://vbn.aau.dk/ws/files/287592036/mat_attenuation_VBN.pdf)) and dominate failures.

## 12. Traceable BOM for the lead candidate (F3 core, fleet of 40)

Every line carries its flag, vendor price, landed price (×1.35 for China-direct goods) and per-device cost including the 10 % spares share. All seven architectures, with URLs, are in the code package's `bom_lines_fleet40.csv` [CALC].

| Block | Item | Flag | Unit → landed | Per device |
|---|---|---|---|---|
| Compute | Luckfox Pico Zero RV1106G3, Wi-Fi 6, 8 GB eMMC | V\* | $42.59 → $57.50 | $63.25 |
| Camera/optics | SC3336 3 MP module (B) | V | $8.31 → $11.22 | $12.34 |
| Camera/optics | M12 6 mm f/2 lens (generic) | E | $5.00 → $6.75 | $7.42 |
| Environment | ESN core board (ESP32-C6 + SHT45 + BMP390 + VEML7700 + ATECC608B + RTC; JLCPCB, DDP) | E (V parts) | $34.42 | $37.86 |
| Environment | SHT45 tab PCB + 0.5 m cable | E | $2.40 | $2.64 |
| Environment | D-35 double-wall aspirated duct + 40 mm tach fan + mesh | E | $13.00 | $14.30 |
| Acoustic | MEMS microphone (MMICT5837 class) | V\* | $2.76 | $3.04 |
| Acoustic | Acoustic membrane vent + windscreen | E | $3.00 | $3.30 |
| Actuators | 2× 28BYJ-48 + ULN2003 | E | $2.50 → $3.38 each | $7.42 |
| Actuators | Hall home switch | V | $1.75 | $1.93 |
| Actuators | MT6701 absolute angle sensor (0 stock) | V\* | $1.51 → $2.03 | $2.24 |
| Mechanics | Magnets; 6804/608 bearing; 300 mm FFC; printed yoke | E | — | $14.57 |
| PCB/power conversion | FWP carrier: SoC load switch, 12→5 V 3 A buck, PTC/TVS/reverse protection, drivers, connectors | E | $5.50 → $7.43 | $8.17 |
| Wiring | Harness, connectors, conformal coat, labels | E | $5.00 | $5.50 |
| Power | 12 V 2 A indoor adapter (UL listing not checked) | V | $11.99 | $13.19 |
| Power | 10–15 m outdoor low-voltage cable + pass-through | E | $9.00 | $9.90 |
| Network | u.FL dipole + pigtail | E | $2.00 → $2.70 | $2.97 |
| Network | Extender share (24.5 % × $22.97) | E (V price) | $5.63 | $6.19 |
| Enclosure | IP65 ABS box | E | $7.00 → $9.45 | $10.40 |
| Enclosure | Printed ASA hood, dome ring, chassis, arm | E | $6.00 | $6.60 |
| Enclosure | Clear dome + gasket; 0.5 W anti-dew heater | E | — | $12.77 |
| Weatherproofing | Breathable vent (Amphenol); 2× PG7 glands; mesh, desiccant, A2 hardware | V/V/E | — | $11.78 |
| Mount | Printed bracket; 2× SS hose clamps | E/V | — | $9.86 |
| **Total** | Hardware $267.63 + shipping share $2.60 | 15 % V, 40 % V+V\* | | **$270.23** |

**Self-audit.** The BOM was checked for double counting and for missing supporting parts:
- The SHT45 is counted once (on the core board), and the tab line covers only its PCB and cable.
- The dome appears only in the enclosure block.
- The buck converter and protection sit only on the carrier.
- The 8 GB eMMC removes the microSD.
- Heater, antenna and seals are included.
- Absent: an AprilTag fiducial (negligible) and the IR-cut switcher, which sits in O2 because SC3336 (B)'s IR-cut status was not verified.

**Power budget.** The peak is about 1.5–2 W for the SoC, plus 1.6–3 W for two energised steppers during moves, plus about 3 W of IR when used, plus fan, supervisor and heater. With IR locked out during slews that stays under the 8.8 W peak in the power model, inside the 24 W adapter and 15 W buck [CALC].

## 13. Pareto analysis: three efficient compliant designs, and gates that sort them

The objectives are: minimise installed cost at 40; maximise the effective chickadee range, min(detection range, 64 px ID range); and maximise conservative published ROI throughput. Three hard gates apply: a cold rating, a permissive model path and an on-device tracking loop. The table excludes the hypothetical F4b [CALC].

| Architecture | $ at 40 | Detection m | ID m | Effective m | ROI FPS (conservative) | Gates (cold / licence / track) | Pareto |
|---|---|---|---|---|---|---|---|
| F0 XIAO S3 + SG90 | 100 | 1.3 | 2.3 | 1.3 | 1.0 | **FAIL** / ok / ok | efficient but **infeasible** |
| F1 Wyze + thingino | 181 | — (no NN) | 1.0 | 0 | 0 | ok / ok / **FAIL** | dominated |
| **F2 ESP32-P4** | **243** | 19.3 | 4.8 | **4.8** | 3.1 | ok / ok* / ok | **efficient** |
| **F3 RV1106** | **270** | 18.4 | 4.6 (6.1 with 8 mm) | **4.6** | **7.0** | ok / ok* / ok | **efficient** |
| F4 MaixCAM-Pro | 371 | 11.4 | 2.9 | 2.9 | **20** | ok / ok* / ok | efficient |
| F5 Pi + IMX500 | 305 | 3.6 | 5.7 | 3.6 | 17 | ok / **FAIL** / ok | efficient but fails licence gate |

\*The permissive model path still has to be demonstrated (§9).

The Pareto front has three lessons:
- **Effective range is set by optics.** The ID ranges of F2, F3 and F4 differ only because of the lenses assumed, and a $5–22 lens swap changes them by 30–100 %.
- **Throughput separates the designs.** The conservative evidence ranks SG2002 > RV1106 > ESP32-P4 for crop detection. ISP quality points the same way: RV1106 has HDR, the P4 has a 42 dB linear ISP, and SG2002's multi-channel output is undocumented.
- **The real trade-off.** F2 saves $27 and is simplest to make secure and update, but it risks dawn, dusk and backlit failures and caps the detector at about 3 FPS for 80-class YOLO. F3 costs more and carries more toolchain risk, but has HDR and dual-stream hardware. If a cheap SG2002 board with a supported camera were verified (F4b, about $246), it would dominate both.

**Manufacturing trade-offs.**

| Enclosure route | Printer-hours per probe |
|---|---|
| R3 hybrid enclosure | 10–16 |
| Fully printed housing | 17–25 |
| Fully purchased enclosure | 7–11 |

**Steppers instead of bus servos** remove the earlier report's brown-out and PoE-budget problem and save about $33 per probe. **A custom carrier PCB** saves less than an hour of assembly per node at 40 units. It is justified by connector reliability, not price. **Volume** helps little below 100 units, and duty matters more than volume at 30–40.

## 14. Prioritised physical prototypes

Ranked by decision value per dollar:

| Rank | Prototype | Settles | Approximate cost | By |
|---|---|---|---|---|
| 1 | **Compute/optics bake-off rig**: F3 (Pico Zero + SC3336 at 3.95, 6 and 8 mm), F2 (P4 + OV5647 IR-cut), and an SG2002 board if obtainable, all on one tripod at a feeder with distance stakes at 2–15 m | ROI pipeline FPS, dual-stream crop, HDR, permissive-model conversion, ID pixels | ≈$250–350 | 12 Dec |
| 2 | **A+ pan–tilt in a 150 mm dome**, three units, plus the "E" variant (stepper pan + SCS0009 tilt) | Torque at rate, repeatability, noise, cold | ≈$100 | 12 Dec |
| 3 | **Two Wyze Pan v3 teardowns** at the $27.49 sale price | Lens mount (M12?), motor type, homing, thingino install route, feeder-distance fallback | $55 | 6 Dec |
| 4 | **Integrated R3 enclosure first article** with ESN board, duct, mic port and heater | Rain, condensation, heat plume, fan noise at the mic, IR glare | ≈$80 | 15 Dec |
| 5 | **Dome optics coupons**: AliExpress PC dome, dummy-dome 4-pack ($27.49; [eBay](https://www.ebay.com/p/691138947)), 7-inch acrylic dome | MTF loss, decentring, 940 nm glare | ≈$65 | 12 Dec |
| 6 | **4-mic TDM array on an ESP32-S3** | Sync, DOA playback error, fan and stepper interference | ≈$40 | January |
| 7 | **Night kit**: switchable IR-cut + 940 nm board + PIR on F3 | Night range, IR-cut state logging | ≈$30 | January |

## 15. Experimental programme with acceptance criteria

**Detection and optics (bake-off, December–January).** Plant printed and decoy birds (10, 15, 25 cm) at the stakes, then record two weeks of natural footage at 2–3 yards. Measure recall in pixel bins (<10, 10–16, 16–32, 32–64, >64 px) for the motion-proposal, detector and end-to-end stages. Also measure false positives per hour on windy versus calm days, and visit-to-identifiable-crop success against two to four hours of human-logged visits per site. About 50 h of footage gives false-positive rate CIs of roughly ±20–35 % [CALC]. The benchmark-to-field gap is real: small-bird AP50 fell from 73.2 on the public test to 27.2 on the private one ([arXiv 2401.01018](https://arxiv.org/pdf/2401.01018)).

| Test | Accept if |
|---|---|
| Recall at ≥16 px native | ≥0.8 |
| Species-ID-grade crops (≥64 px) at a feeder at 4 m | In ≥50 % of human-logged visits |
| ROI detector, camera live | ≥5 FPS |
| Simultaneous full-resolution crop while the low-resolution stream feeds the NPU | Demonstrated |
| Permissive detector, INT8 vs FP32 mAP on the Biophilia set | Drop ≤3 points |

**Mechanics** (from the pan–tilt test plan; three units each):

| Test | Accept if |
|---|---|
| Load torque | Un-factored load ≤1/3 of motor torque at the operating step rate |
| Preset repeatability (10 presets × 50 returns, randomised approach, reboot every 10) | Open-loop p95 ≤3°; ≤0.25° after correction; ≤1 px after warp |
| Tracking (target on a slider at 10–60°/s, 5 m) | 10° recentre ≤0.3 s; target held in the central 50 % at ≥45°/s |
| Peak current | ≤0.6 A on 5 V with <5 % droop |
| Noise | ≤25 dBA at 1 m [EST target] |
| Cold soak (12 h at −20 °C, then 200 moves) | No lost steps |
| Hose test | No water ingress |
| Fridge-to-humid transfer | No fog within 10 min with the heater on |
| Dome optics | MTF50 loss ≤20 %; no 940 nm halo |
| Accelerated life (100,000 moves + 20,000 full pan sweeps of the flat cable) | Backlash growth ≤50 %; cable continuity |

**Acoustics.**
- **DOA playback** of NJ species songs at 5–80 m and 0–330°, in the open and beside a house wall. Accept a median DOA error ≤10° at ≤20 m near houses.
- **Expert audit**: 50 stratified BirdNET episodes per site × species × season, reviewers blind to the camera, plus random no-detection clips for recall. Accept a PPV CI half-width ≤0.1 per common species per site-season.
- **Speech gate**: staged conversations at 3–15 m. Report recall with confidence intervals and never claim zero speech.

**Observation strategy.**
- **Policy trial**: randomise days between HYBRID and pure trigger on 3–6 FWPs with logged propensities.
- **Disturbance test**: A/B days with pan–tilt enabled versus fixed, comparing visit rate and dwell. Accept no significant drop.
- **Visibility audit**: estimate p_vis by bearing sector, the single most important unknown for acoustic cueing.

**Integrated device acceptance (every unit).** A pass/fail sheet:
- power-on and peak current within limits;
- all I²C devices present;
- SHT45 within ±0.3 K and ±3 %RH of the reference after 72 h co-location;
- fan tach within 20 %;
- focus target and AprilTag detected;
- pan–tilt range and homing within limits;
- microphone noise floor with the fan on and off;
- RSSI at 10 m through one wall;
- 48 h burn-in without reboot;
- OTA A→B→rollback;
- hose test on 1 in 10 units;
- photographs of the internals.

## 16. Path to 30–40 FWPs: the PCBA order and three printers set the calendar

**Workload for 40 FWPs** (46 builds including 10 % spares and two first-article sets) [CALC; per-part times estimated]:

| Item | Amount |
|---|---|
| Printer-hours (R3 enclosure, P-8 shields on 12 label stations) | **547–866**, i.e. 11–22 days on three printers or 16–33 days on two; 758–1,234 h with P-8 on every unit |
| ASA filament | 12–21 kg |
| Labour | 232–324 person-hours, i.e. 7–10 working days for 8 students at 4 h/day |
| Per-unit shop work | 3.1–4.0 h |
| Per-unit field work | 2–3 h |

**Dated critical path** (plan targets):

| Date | Step |
|---|---|
| 1–5 Dec | Design freeze |
| 4–6 Dec | All orders placed, AliExpress by 6 Dec |
| 1–12 Dec | Bake-off and EVT on breakout prototypes |
| 16–22 Dec | JLCPCB PCBA arrives (5–6 d build + DHL 3–7 d + customs) |
| 8–21 Dec | Production printing |
| 18–30 Dec | Assembly |
| 21 Dec–4 Jan | 48 h burn-in plus 72 h hub co-location in batches of 10–15 |
| 28 Dec–24 Jan | Installations at 3–4 per team-day |

**The first cohort of 10 should not wait for the custom PCB.** Build the ESN cores from XIAO ESP32-C6 boards and STEMMA breakouts ($47–51 per node, US stock, 2–5 day delivery). That removes PCBA arrival from the critical path. Order rev-A boards in parallel for units 11–40.

**Procurement risks.**

| Item or factor | Risk | Source |
|---|---|---|
| AS5600 and MT6701 encoders | 0 stock at LCSC | |
| Pi Zero 2 W | Backordered | |
| Milk-V Duo SG2002 boards | Sold out | |
| ESP32-P4 | Chip revision transition | |
| Waveshare | Stock not displayed; ships from China with duty left to the buyer; e-packet 7–15 working days | ([Waveshare](https://www.waveshare.com/shipping)) |
| JLCPCB DDP | Rate quoted as about 35–92.5 % | ([JLCPCB](https://jlcpcb.com/help/article/us-tariff-policy-faq)) |
| De minimis exemption | Suspended for low-value shipments | ([Fulfillbot](https://fulfillbot.com/?p=1000518)) |
| Calendar | Holiday carrier slowdowns around 25 Dec and 1 Jan; the Chinese New Year slowdown around 6 Feb 2027 [EST] for spares | |

## 17. Procurement: buy the bake-off now, defer the fleet

**Buy now** (by 5–6 December):
- 2 Luckfox Pico Zero and 1 Pico Ultra W;
- 4 SC3336 modules;
- M12 lenses at 3.6, 6, 8 and 12 mm (Waveshare 8 mm at $21.99 V, 25 mm at $11.99 V, plus generic AliExpress lenses);
- 2 ESP32-P4-WIFI6 and 2 OV5647 IR-cut cameras;
- 2 Wyze Pan v3 at the sale price;
- one SG2002 board if a verified-price source appears;
- 10 28BYJ-48 + ULN2003 sets, Hall switches, AS5600 breakouts ($5.36 at 10+, in stock) as the MT6701 fallback, and 2 SCS0009 servos;
- 3 dome types; 2–3 IP65 boxes; 40 mm tach fans;
- ICS-52000 or T5838 microphone samples and an ESP32-S3 module;
- an IR-cut switcher, a 940 nm board and a PIR;
- the cohort-1 breakout environmental parts, and the earlier report's calibration chain ($1.4–1.9k), which is useful whatever is chosen.

**Decide with evidence (by about 13 December):**
- compute platform (F3 versus F2, or SG2002 if a board is verified);
- lens focal length;
- A+ versus the E variant;
- dome type;
- the permissive detector and its conversion.

**Do not buy in quantity:**
- SG90 or other potentiometer hobby servos (cold rating, wear);
- ST3215 bus servos (oversized, 2.7 A stalls);
- Pi Zero 2 W plus AI Camera fleets (AGPL export path, stock, full-FOV detection);
- MaixCAM-Pro at $115 for 40 units;
- 40 consumer PTZ cameras before teardown;
- Hailo, Pi 5 or industrial microSD for ordinary nodes;
- solar kits beyond hosts with no power;
- reSpeaker USB arrays (16 kHz DSP-processed);
- PCBs beyond rev A;
- any NABirds- or CUB-trained weights.

## 18. Privacy, security and wildlife welfare are designed in, strongest layer first

**The legal risk sits with audio.** New Jersey's wiretap act defines interception as "the aural or other acquisition of the contents" of an oral communication made under a justified expectation of privacy ([N.J.S.A. 2A:156A-2](https://law.justia.com/codes/new-jersey/title-2a/section-2a-156a-2/)). An unattended yard microphone is a party to no conversation. Unlawful interception is a third-degree crime with civil damages of at least $1,000 ([RCFP](https://www.rcfp.org/reporters-recording-guide/new-jersey/)). The engineering position is therefore: intelligible speech never leaves volatile memory, the default stores detections only, and counsel confirms. Video is less restricted but must never view windows, pools or changing areas.

**The safeguard stack**, strongest first:
1. **Siting.** A narrow lens aimed low at habitat.
2. **Hardware and firmware limits.** Opaque vinyl masks inside the fixed dome over forbidden sectors, which hold even against software bugs or step loss. Hard pan stops. Sector limits enforced in the supervisor MCU and changed only by signed configuration, with a recorded verification sweep for the host.
3. **Pre-encode masks.** Masks applied to the YUV buffer before any encoding.
4. **Person, face and vehicle gate.** A low-threshold gate that discards the whole burst. It is never the guarantee: pedestrian recall was about 0.77 at the operating point, and range collapsed about 4× at lower resolution ([arXiv 2209.08237](https://arxiv.org/pdf/2209.08237)).
5. **Upload rules.** Crop-only upload with retention limits.
6. **Location.** Encrypted true coordinates; public cells with k ≥ 3 probes each.

Among camera-trap projects, 90.1 % captured people and 91.9 % did not intend to ([Sandbrook et al.](https://environmentandsociety.org/sites/default/files/key_docs/conservatsoc164481-2464901_065049_0.pdf)).

**Security.** The cheap-camera failure modes are blank default passwords, hidden accounts, P2P clouds and unsigned firmware ([Krebs](https://krebsonsecurity.com/2018/10/naming-shaming-web-polluters-xiongmai/)). The baseline answers each:
- per-device secrets provisioned over BLE (ESP-IDF Security 2);
- no inbound ports; outbound mTLS only;
- secure boot and signed A/B updates, on the ESP32 ([ESP-IDF security](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/security/security.html)) and with the RV11xx's TrustZone, OTP and secure-boot primitives ([PSA Certified](https://products.psacertified.org/products/rv11xx-series));
- an ATECC608B-signed record for each observation, described honestly as tamper-evidence after capture, not physical truth.

For F1, flashing thingino removes Wyze's cloud binaries, but the camera must still be firewalled.

**Welfare.**
- 940 nm, PIR-gated, lowest-power IR, with no visible LEDs.
- A slew budget, no large slews when an animal is within about 2 m, and the A/B disturbance test.
- Installation and service outside nest season where possible. NestWatch limits nest visits to "no longer than 1 minute" ([NestWatch](https://nestwatch.org/learn/how-to-nestwatch/code-of-conduct/)), and most nests are protected under the Migratory Bird Treaty Act ([USFWS](https://fws.gov/story/bird-nests)).
- Feeder-hygiene prompts in the app, because disease at encouraged feeders is probably the largest real welfare risk.

## 19. Uncertainties, rejected architectures and open questions

**Largest uncertainties, ranked by decision impact:**
1. Camera-live RV1106 throughput for a permissive nano detector, and whether a full-resolution crop can be taken while the NPU stream runs.
2. Detection recall versus pixels for backyard birds; the 10–16 px detection logistic is assumed.
3. 28BYJ-48 torque at 600–1,000 half-steps per second, its cold behaviour and gearbox life.
4. About 45–85 % of each BOM rests on estimated prices: domes, boxes, AliExpress actuators, the carrier PCB and the duct.
5. Absolute NIR quantum efficiency, which gives night ranges ±2×.
6. p_vis and the bout-persistence curves that decide whether acoustic cueing is worth its moves.
7. Wyze Pan v3 lens mount and motor homing.
8. SC3336 pixel pitch (2.0 versus 2.45 µm) and IR-cut status.
9. The true duty rates for modules and boards.
10. Freedom to operate around US 12063484 for any PDM-array design.

**Rejected or demoted:**

| Option | Status and reason |
|---|---|
| A50L as an FWP | Reclassified as a feeder trigger camera |
| Hobby SG90 servos | Rejected: cold rating and wear |
| ST3215 bus servos | Superseded |
| Pi + IMX500 as fleet standard | Demoted: licence, stock, full FOV |
| Ingenic T41 on-camera AI | Rejected for this deployment |
| Consumer PTZ with vendor firmware | Rejected: cloud dependence, no security |
| RT-DETR on RV1106 | Rejected: unsupported operators |
| Azimuth-only DOA grids | Rejected: fail on tree-top birds |
| Camera-confirmation BirdNET precision | Retracted |
| Network multilateration | Infeasible |
| Continuous night IR | Rejected: energy |
| Solar as default power | Rejected |
| Insects from the pan–tilt camera | Rejected: 2–4 px per bee at 10 m; a close-range insect camera such as the €530–700 Insect Detect ([Sittinger et al.](https://pmc.ncbi.nlm.nih.gov/articles/PMC10990185/)) belongs to specialised stations |

**Open questions:**
- Will Cornell clarify BirdNET use in an incentive network?
- Is the original Perch 2.0 weight licence permissive?
- Will a cheap SG2002 board with a supported 4 MP camera become verifiably available?
- Can a Luckfox Core1106 castellated SoM be priced?
- Will hosts accept visible dome masks?

## 20. Reproducibility and self-audit

**The accompanying code package** ("Low cost Full Wildlife Probe engineering code.zip") contains every script, saved output, simulation output folder and the NASA POWER data needed by the solar sizing. Its top-level README lists:
- each script and the section it reproduces;
- dependencies: Python 3.13, numpy 2.5.3, scipy 1.18.1, OpenCV 5.0.0 for the classical-vision benchmark only, pyroomacoustics 0.10.1 for the DOA MUSIC cross-check only;
- seeds (20261128 throughout; 20261130 for the Wi-Fi model);
- run commands and runtimes.

The new `fwp_architecture_assembly.py` imports the price database and conventions of the earlier cost model and the geometry of the optics model. It produces every BOM, total, option, Pareto and sensitivity number in §2, §3, §12 and §13, and writes CSVs.

**Checked on 29 November 2026.**
- **Re-runs.** These reproduced their saved outputs byte-for-byte: the cost model, cost integration, consumer route, optics, pixels and evaluation, power and energy, Wi-Fi link budget, manufacturing schedule and integration physics. So did the 100-day viewpoint simulation (apart from its log-file line) and the full multimodal simulation. The classical-vision benchmark differs only in machine-dependent timings.
- **DOA.** The 28-minute 60-trial DOA run was not repeated. A 4-trial quick run reproduced the CRB and range tables exactly and the qualitative tree-top result.
- **Seed caveat.** `viewpoint_scheduling_sim.py` subsets (`--only` and the ε and acoustic sweeps) reproduce saved numbers only with the same policy subset, because the policy RNG index is its position in the list.

**Self-audit findings.**

| Area | Check |
|---|---|
| Torque | 0.045 kg × 9.81 × 0.008 m = 3.5 mN·m; the ×3 need is 14–26 mN·m against 29.4 mN·m pull-in (1.1× margin unbalanced, 1.6–4.7× balanced). Torque at speed remains unverified. |
| Wind | 0.5 × 1.2 × 20² × 0.5 × 0.0177 m² = 2.1 N on a 150 mm dome. |
| Hyperfocal | f²/(N·c): 6 mm at f/2 with c = 4.9 µm gives 3.7 m. |
| Aliasing | c/2d at 6 cm = 2.86 kHz. |
| TDOA | 1 ms × 343 m/s = 0.34 m. |
| Power | Peaks stay under the 24 W adapter and 15 W buck with an IR–slew interlock. Cable drop was checked at 12 V and 5 V. |
| Latency | Detect, 10° slew (0.32 s), 0.5 s settle and capture take about 1 s, against 2.3 s mean seed-grab dwell. That is why the fixed feeder view still wins on short visits. |
| Double counting | Removed (§12). |
| Licensing | Rechecked against fetched licence pages. RKNN support for permissive detectors on RV1106 was found to be absent from the official zoo, which changed the licence gate from "ok" to "path unverified". |
| Prices | Prices that conflicted between notes were resolved to the most recent verified reading: Luckfox Ultra W $46.99, not the stale $42.99 or the 2024 $29.99. |
| Observation bias | The simulations show naive per-effort rates are badly biased under triggers. Only random-stream estimates are reported as rates. |
| Novelty | Every novelty statement rests on limited searches and is framed as integration plus method. |

## Conclusion

The $75–100 aspiration was implicitly a camera price. But the camera is the cheap part: consumer pan–tilt cameras retail for $27–50. What makes a Biophilia probe scientifically useful also sets its cost: the ESN-identical supervisor, aspirated temperature, a sealed, vented and heated optical enclosure, safe low-voltage power, and the effort logging that keeps adaptive data unbiased. That stack costs about $145 per installed probe before any camera. A compliant FWP therefore costs about $240–270 at 40 units and about $200–220 at 100. The cheap pieces are where the leverage lies:
- a $5–22 lens decides species-ID range more than any SoC;
- a $3 geared stepper inside a fixed dome beats a $20 bus servo;
- a protected random sampling stream costs about 20 % of identifications and buys design-unbiased activity rates.

The recommended direction is a two-candidate December bake-off:
- **F3** (RV1106, SC3336 with a 6–8 mm lens, A+ steppers in a fixed dome), which leads on ISP and throughput evidence;
- **F2** (ESP32-P4), which is cheaper and simpler but has HDR and full-YOLO limits;
- two Wyze teardowns as a feeder-distance fallback.

The choice should be fixed around 13 December only after camera-live FPS, dual-stream crop capture and permissive-detector conversion are demonstrated on the boards. Cohort 1 runs on breakout-based environmental cores as label stations, trained-in-house permissive detectors, the HYBRID schedule, and acoustics that work independently of the camera. If the permissive conversion fails on RV1106, open-sourcing the stack under AGPL or moving to RV1126B keeps the plan intact. Either way, Biophilia's own consented footage and audio become its most valuable asset.
