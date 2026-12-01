# Commodity cameras cut FWP costs, but not to $125

No catalogue, distributor or OEM listing reachable on 30 November 2026 offers a complete, programmable, motorized, weather-resistant AI camera for $20–40, and no fully functional Full Wildlife Probe built from hardware we could find reaches $100 or $125 installed. The $20–40 band buys one of two incomplete halves. The first is an outdoor IP65 pan–tilt consumer camera with no usable NPU: the TP-Link Tapo C500 at $33.99, or the Wyze Cam Pan v3 at $26.32–27.49. The second is a programmable NPU board and sensor with no motors or housing: the SG2002 LicheeRV Nano-W plus GC4653, about $23 at 2024 launch prices, or the Luckfox Pico Max plus MIS5001 at $49.98. The cheapest credible full-function design joins the two halves. It uses a Tapo C500 as a donor shell and motor set and replaces the camera's electronics with an SG2002 board and a 12 mm lens (architecture **B1**). Under one normalised costing convention it costs **$211 installed per device at 40 units** ($173 in an optimistic "lean" scenario). For comparison, the self-built SG2002 design costs $234, and the previous standard FWP costs $282 when re-costed the same way; that previous design is not even buildable as specified. **No full-function design reaches $150 in any of 5,000 Monte Carlo draws.** The only device under $150 is the Tapo camera used as-is with an environmental sidecar ($149; $118 lean). It lacks meaningful local species classification, so it is a reduced-functionality device, not an FWP. The binding constraints are not the processor; SG2002 compute plus camera costs about $23. They are, in order:

- outdoor mechanics and enclosure, about $35–45 for a self-built probe;
- storage, about $25 per card after the 2026 NAND price surge;
- an environmental science core of about $22–31 that cannot be cut without breaking the temperature target;
- installation hardware;
- a landing multiplier of about 45%, built from 37.5% duty on China-direct cameras, New Jersey tax, spares and assembly yield.

Nothing was physically measured. Every installed cost here is a model built on labelled inputs, and no supplier was contacted. The decisive next step is cheap and fast:

- send six supplier inquiries and buy about $971 of sample hardware by 2 December;
- enforce a hard "stop waiting for OEMs" gate on 15 December, so that January deployment falls back to a catalogue-only SG2002 build rather than depending on a supplier relationship.

## How to read the evidence in this report

The brief asks for verified prices to be kept separate from listings, estimates and quotations, and for measured performance to be kept separate from modelled performance. Every figure below carries one of the labels in the following table, or its source makes the class obvious. Prices were retrieved on 30 Nov 2026 unless stated otherwise.

| Label | Meaning |
|---|---|
| **V** | Verified listing read directly on 30 Nov 2026 (V\* = verified with a stock or specification caveat; Vd = derived from a verified price) |
| **VP** | Price reported in press or an aggregator, with its date; not re-verified on the vendor store |
| **I** | Indicative: a marketplace listing, or a stale or launch-era price |
| **E** | Engineering estimate |
| **QN** | Quotation needed; no public price exists |
| **CALC** | Arithmetic executed by the scripts in `/home/claude/artifacts/` |
| **Simulator** | Prior TPU-MLIR/RKNN sandbox conversions, carried over from the predecessor report, not re-run |
| **Theoretical** | Roofline or utilisation estimate |
| **Vendor benchmark** | Manufacturer-published latency or power figure |
| **Community** | Third-party measurement or report, not vendor-endorsed |
| **Physical (Biophilia)** | **None exist.** No board, lens, fan or housing was bought, flashed or measured |

These rules held for the whole investigation:

- No supplier was contacted and no order was placed.
- No quotation was invented.
- Every hypothetical supplier answer is phrased as a question in the inquiry templates, not as a finding.

The canonical Google Document, including §14 of the Project Strategy tab, was readable through the Drive connector. The GitHub research index was read through an anonymous clone at commit `86e6e057`, dated 29 Nov 2026. The predecessor computational ZIPs were absent from GitHub, but the predecessor scripts were available locally and one was re-executed. The sources that could not be accessed are listed in the uncertainties section.

The twenty deliverables in brief §20 map onto this report as follows. (1) Executive synthesis: the opening summary and the next section. (2) OEM/ODM survey and (3) promising integrated assemblies: "Fifteen SoC vendors searched". (4) Firmware and SDK analysis and (5) local inference feasibility: "Programmable NPUs and motors never share a box". (6–8) Strategies A, B and C: "Three reuse strategies". (9) Optics: "A $3 lens triples detail". (10) Environmental consolidation and (11) sourcing: "The science core resists cuts". (12) Normalised cost models: "Normalised costs". (13) Manufacturing, weatherproofing and compliance: "Opening the shell". (14–18) Shortlist, inquiries, shopping list, experiments and selection strategy: "Pursue Sipeed and Tapo now", with Appendices A–C. (19) Artifacts and (20) uncertainties and rejected alternatives: "What remains unknown" and Appendix D. The concluding questions are answered in their own section near the end.

## Eight discoveries reshape the cost-reduction plan

**Industrial integration is real, but it is locked to processors without usable NPUs.** Every outdoor pan–tilt camera near $30 whose open firmware controls the motors and microphone is built on Ingenic's T31 class. The Tapo C500 (US FCC revision: T31L, SC2336 sensor, RTL8188FTV Wi-Fi) and the Wyze Pan v3 (T31X, GC2053, ATBM6031) have SIMD extensions but no neural accelerator ([thingino tp-link.md](https://github.com/themactep/thingino-firmware/blob/master/docs/brands/tp-link.md); [CNX on T31](https://www.cnx-software.com/2020/04/26/ingenic-t31-ai-video-processor-combines-xburst-1-mips-and-risc-v-lite-cores/)). The pan–tilt cameras that do carry an NPU-capable T41NQ, such as the Cinnado D1 3K and Noorio T110, are indoor units. On them, the only open custom-inference runtime takes **1.75 s per inference** of a 202k-parameter detector ([thingino-accel/Mars](https://awesome.ecosyste.ms/projects/github.com%2Fopensensor%2Fthingino-accel)). No Rockchip, Sophgo, Realtek or Allwinner product found combines an accessible NPU with a low-cost motorized housing. The one motorized SG2002 camera, Seeed's reCamera Gimbal, costs **$203.60** and uses CAN-bus brushless gimbal motors ([Seeed](https://www.seeedstudio.com/reCamera-Gimbal-2002w-8GB-p-6402.html)).

**The Luckfox camera correction is stricter than the brief states.** The Pico Zero officially supports only the IMX415-98 IR-CUT camera and the ISG1321 monochrome global-shutter camera ([Luckfox wiki](https://wiki.luckfox.com/Luckfox-Pico-Zero/CSI-Camera)). The MIS5001 is explicitly incompatible with it ([Luckfox MIS5001](https://www.luckfox.com/MIS5001-5MP-Camera-A)). The IMX415-98 now costs **$53.99 (1) / $52.97 (4+)**, not the $29.99 the GPT report used ([Waveshare](https://www.waveshare.com/imx415-98-ir-cut-camera.htm)) [V]. The prior plan of "42 Pico Zero, 42 SC3336" is therefore invalid as written. Correcting its camera raises the re-costed prior design to $357.72.

**A community bug report threatens the RV1106's core assumption, concurrent camera capture and NPU inference.** rknn-toolkit2 issue #544 reports `rknn_run()` returning "failed to submit!" while the ISP streams on exactly the Pico Zero + IMX415 pair. Concurrent success rates were 0/8 for YOLOv5 and 7/30 for RetinaFace. The only reliable workaround stops the ISP before each inference and costs about 1,063 ms to resume ([issue #544](https://github.com/airockchip/rknn-toolkit2/issues/544)) [Community]. A separate project reports 30 FPS of YOLOv5 with live RTSP on the 2-lane Pico Pro/Max ([luckfox_UAV_detection](https://raw.githubusercontent.com/thanospaz/luckfox_UAV_detection/main/README.md)) [Community]. The conflict is unresolved, and it must be the first hardware test.

**The GPT back-solve is arithmetically right but rests on an incomplete hardware list.** All eight installed values and all five camera ceilings reproduce exactly (for example, $8.80 at $100 and $28.49 at $125). However, the $63.12 of "remaining hardware" omits:

- buffer storage, which 16 MB-NOR cameras need;
- an interface enclosure;
- a Wi-Fi extender share for weak-signal sites;
- about $3 of duct and fan cost.

Itemised at current prices, the remaining hardware is **$78–98 by default and $54–71 in the lean scenario** [CALC].

**Duty dominates the camera ceiling.** A complete camera imported directly from China under HTS 8525.89.50 carries **37.5%** duty (25% List 3 plus 12.5% Section 301 forced-labour) ([Wove/CBP HTS](https://tariffs.wove.com/us/tariff/8525.89.50.50/reolink-argus-3-pro-battery-camera/from/CN)). De minimis is suspended for all countries ([Federal Register 2026-12670](https://www.federalregister.gov/documents/2026/06/24/2026-12670/indefinite-suspension-of-the-de-minimis-exemption-for-merchandise-arriving-through-all-modes-other)). Buying the camera assembly at US retail, or on a delivered-duty-paid (DDP) quote, is worth about **$8–9 of affordable camera price** at the $125 target [CALC].

**Narrow optics are the cheapest performance upgrade available.** A **$3.36** 12 mm M12 board lens on a 3 MP SC3336 delivers 85.5 px/degree. That is 3× the stock 3.95 mm lens and 7.7–8.8× the Wyze lens, and it extends the 64-pixel songbird range from about 3 m to **9.2 m** [CALC]. The new bottleneck is focus: a 12 mm F2 lens focused at 6 m is sharp only between about 4.3 and 10.1 m.

**Reusing commodity mechanics wins on paper.** The Tapo donor architecture (B1) is about **$22 per device cheaper** than the self-built SG2002 design at 40 units. This holds even after writing off about $34 of donor electronics and assuming 85% assembly yield. The saving disappears if donor yield falls below about 0.75 [CALC]. It is unproven until the fit and reseal tests are run.

**The canonical documents already removed about $35 of predecessor hardware.** Canonical §14.2 states that ESN/FWP equivalence is "NOT a requirement for identical PCBs, identical firmware binaries, a separate environmental supervisor" and makes secure elements and independent RTCs "negotiable" ([canonical §14](https://docs.google.com/document/d/1OsTWOQSce4bzmugRS3Y50VI4otnbO3IYw0aO2Dmyb7U/edit?tab=t.hb2x7x5eyytu)). §14.3 drops the requirement for dual passive and aspirated heads on every FWP. Together these legitimately remove a $15–20 supervisor, about $2.4 of secure element plus RTC, and a $17 second channel. The temperature-integrity requirement is explicitly not relaxed.

## Fifteen SoC vendors searched; none sells the target assembly

The survey covered the Rockchip RV1103/RV1106/RV1106B/RV1126B, Ingenic T31/T32/T40/T41, Sophgo SG2002/SG2000, SigmaStar SSC33x/SSC377, Allwinner V851s/V853/V821/V861, Realtek AmebaPro2, Espressif ESP32-P4, Axera AX630 and the HiSilicon, Goke, Fullhan, Anyka, Novatek, Beken and Augentix camera SoCs. It read manufacturer pages in English and Chinese, thingino and OpenIPC configuration files, FCC IDs, distributor JSON feeds, Alibaba and AliExpress listings where they rendered, and press coverage. The result is a clean split. Cheap integration and accessible NPUs exist in different products, and no one sells them together at the target price.

| Ecosystem | Closest product(s) found | NPU accessible to us? | Motors | Housing | Price evidence |
|---|---|---|---|---|---|
| Rockchip RV1106 | Thinkcore TC-RV1106 38-board; Vencreat RV1106 38-board; Firefly CT36L/B; Luckfox Pico/Core1106 | Luckfox/Firefly: yes (RKNN); Thinkcore/Vencreat: claimed, SDK unseen | None found | CT36: IP67 fixed bullet | Luckfox V; CT36L $39 VP (Jan 2024); OEM boards QN |
| Rockchip RV1126B | Luckfox Aura; Firefly CQ38W; Boardcon, Forlinx and Vencreat SoMs | Luckfox: yes; others SDK-to-customers | None | CQ38W IP67 | Aura $50.99–145.99 V; CQ38W-3576 $149 VP; SoMs QN |
| Ingenic T31/T23 | Tapo C500, Wyze Pan v3, Imou Ranger 2, about 80 thingino PTZ profiles | No NPU | Yes | IP65 (Tapo, Wyze) | Tapo $33.99 V; Wyze $26.32–27.49 V |
| Ingenic T41/T40/T32 | Cinnado D1 3K, Noorio T110/T120, Eufy S350, Wyze Pan v4 (T32NQ) | Open path 1.75 s per tiny model; vendor Magik under NDA | Yes | Indoor (T41); Pan v4 IP65 | Pan v4 $49.98 V; T41 PTZs QN |
| Sophgo SG2002/SG2000 | Sipeed LicheeRV Nano-W, MaixCAM, MaixCAM-Pro; Milk-V Duo S; Seeed reCamera | Yes (BSD-2 TPU-MLIR) | Only the reCamera Gimbal (BLDC/CAN) | None rated | Nano-W $13.90 I (2024); MaixCAM $39.99 I; Gimbal $203.60 V; Milk-V out of stock |
| SigmaStar | SSC338Q/SSC377 OpenIPC cameras | DLA/IPU SDK under NDA | In generic PTZs | Yes | No SoC-confirmed priced PTZ found |
| Allwinner | Avaota F2 (V861, PTZ motor pads); Yuzukilizard (V851s) | V861 toolchain not public; V853 community-demonstrated | Motor pads only | None | F2 $51.59 I |
| Realtek AmebaPro2 | AMB82-mini | Online converter for listed models; offline Acuity by application | None | None | €36.70 V (EU, incl. VAT) |
| ESP32-P4 | Waveshare P4-WIFI6; ESP32-P4X-EYE; M5Stack Tab5 | Yes (ESP-DL) | None | None | P4-WIFI6 $13.99 V |
| Axera AX630 | Sipeed MaixCAM2 | Yes (MaixPy) | None | None | $69 Kickstarter I |
| HiSilicon/Goke/Fullhan/Anyka/Novatek/Beken/Augentix | Generic PTZs, OpenIPC video | No public NPU path found | In many PTZs | Yes | Not SoC-confirmed |

### Rockchip: open boards, quote-only modules and no pan–tilt product

**Vencreat's starting lead is a generic 38 mm IPC module, not a sourced assembly.** Its page describes "A 5MP integrated camera module (38-board) built on Rockchip RV1106" with "Onboard 256MB", "dual-mic noise reduction" and an "Onboard NPU". It publishes no sensor, lens mount, interfaces, Wi-Fi module, SDK, MOQ or price, and says only: "Request a quote. Pricing follows memory, storage and accessory configuration" ([Vencreat](https://vencreat.com/product/rv1106-camera-module-en/)) [QN]. Vencreat contradicts itself. Its CM38-RV1126B page lists the RV1106 as "4M ISP … 3M@30 [encode]" ([Vencreat CM38-RV1126B](https://vencreat.com/product/cm38-rv1126b-core-board-en/)), and its self-service configurator lists no RV1106 at all ([configurator](https://vencreat.com/en/custom-configuration-quotation/)). The company is real: founded in Shenzhen in 2016, it reports more than 500,000 modules shipped ([About](https://vencreat.com/en/about-en/)). Its default firmware is a P2P/GB28181 cloud IPC stack, and its catalogue contains no PTZ product.

**Thinkcore (思核科技) publishes far more for what appears to be the same reference design.** Its TC-RV1106 38-board specification includes:

- "lens, Sensor, main chip" on one 38×38 mm board, with an SC530AI 5 MP sensor;
- "2Gb NAND", an "Analog Omnidirectional MIC", SDIO Wi-Fi b/g/n and an RTC;
- operation from −20 to 70 °C;
- "Support RKNN AI framework".

The price is by "Send Inquiry" ([Thinkcore EN](https://www.thinkcorearm.com/rv1106-ip-camera-38-board.html)) [QN]. The Chinese page specifies "128M DDR+2Gbit NAND", which means the G2 part ([Thinkcore CN](http://thinkcore.cn/product/detail/23/55)). Thinkcore's TP-RV1106 development kit is advertised with a "Free SDK … completely open source … PDF schematics" and an AIC8800DL30 Wi-Fi 6 chip ([think-core.com](http://www.think-core.com/product/detail/9/94)). The 38-board is the only integrated OEM camera module found that bundles sensor, lens, Wi-Fi, microphone and an RKNN claim. Neither Thinkcore nor Vencreat offers motors.

**Firefly's CT36 is the only finished, outdoor, programmable Rockchip camera, and it is fixed.** It uses an RV1106G2 with 128 MB RAM and an SC3336 behind a 3.95 mm, 98.3° lens, in an IP67 bullet rated −20 to 50 °C. The CT36L has 16 MB of SPI flash and no Wi-Fi. The CT36B adds 8 GB eMMC and 2.4 GHz Wi-Fi. Neither lists a microphone ([Firefly spec](https://cdn.shopify.com/s/files/1/0592/4965/5892/files/CT36L_CT36B_Specification_EN.pdf)). The CT36L was **$39 plus shipping** in January 2024, and the CT36B has no published price ([CNX](https://www.cnx-software.com/2024/01/19/firefly-ct36l-ai-smart-camera-features-rockchip-rv1106g2-with-0-5-tops-npu-100mbps-ethernet-with-poe-support/)) [VP].

**Luckfox and Waveshare are the open, priced route.** Verified prices are:

- Pico Max (RV1106G3, 256 MB RAM, 256 MB SPI NAND, Ethernet, RTC header, no Wi-Fi or mic) **$37.99**, and Pico Pro **$32.99** ([Waveshare sku 25719](https://www.waveshare.com/luckfox-pico-pro.htm?sku=25719)) [V];
- Pico Zero **$42.99 / $42.59 (10–49) / $42.31 (100+)** ([Waveshare](https://www.waveshare.com/luckfox-pico-zero.htm)) [V];
- Core1106 SoM $26.99–44.99, with "Analog differential MIC interface" ([Waveshare](https://www.waveshare.com/core1106.htm); [Luckfox wiki](https://wiki.luckfox.com/Core1106/Introduction/)) [V].

The volume discount is trivial, about 1.6% from 1 to 100+. A third-party aggregator gives single-unit LCSC prices of $14.24 for the bare RV1106G2 SoC and $25.29 for the G3 ([Groundplane](https://groundplanestudio.com/silicon/rv1106)) [I]. At those prices, a complete $20–40 RV1106G3 camera is implausible at 10–40 units outside an ODM's volume pricing.

**RV1126B SoMs are faster but quote-only.** Boardcon's Tiny1126B ships "an SDK to customers" only, with no pricing ([CNX](https://www.cnx-software.com/2026/04/17/boardcon-tiny1126b-smaller-lighter-rockchip-rv1126b-system-on-module-yet-with-more-ios/)). Forlinx "will not usually provide price information" ([CNX](https://www.cnx-software.com/2025/12/29/forlinx-fet1126bx-s-low-power-rockchip-rv1126bj-industrial-som-powers-sbc-with-40-pin-gpio-header/)). The Luckfox Aura starts at $50.99 ([Luckfox](https://www.luckfox.com/Luckfox-Aura)) [V].

**No Rockchip pan–tilt consumer camera was identified.** One Chinese solution site cites a TP-Link TL-IPC544EL-WB4GY as an RV1106-class AOV deployment, and describes Rockchip's AOV reference board as having an expansion board for "电机驱动" (motor drive) ([52solution](https://www.52solution.com/news/80060738/)). An ODM could therefore build one, but none is listed.

### Ingenic and consumer PTZ cameras: excellent mechanics, wrong silicon

Thingino has the deepest coverage of consumer PTZ cameras, with about 80 motorized profiles. The Tapo C500 is on its main list with motors and audio enabled. The datasheet gives IP65, −30 to 60 °C, a 9 V/0.85 A adapter included, 2.3 W typical, and a 1/3" sensor behind a 3.99 mm lens (73.5° horizontal FOV) ([Tapo C500 datasheet](https://static.tp-link.com/upload/product-overview/2026/202608/20260814/Tapo%20C500%202.0&2.6&2.8_Datasheet%20(for%20EG).pdf)). The price is **$33.99** at the Tapo US store [V], and the FCC ID is **2AXJ4C500**. The hardware revision varies: the US FCC revision uses a T31L, while EU revision 2.0 uses a T23N with an SPI TMI8152 motor driver.

The Wyze Pan v3 costs **$27.49**, or $26.32 each in a 3-pack ([Wyze](https://www.wyze.com/products/wyze-cam-pan-v3)) [V]. It is a poorer donor on four counts:

- its thingino support exists only as an experimental profile;
- secure boot means "GitHub release downloads and thingino.com website builds will NOT boot" ([thingino wiki](https://github-wiki-see.page/m/themactep/thingino-firmware/wiki/Camera:-Hualai-(Wyze,-Atom,-Neos,-Personal)));
- its lens is 120°;
- Wyze acknowledges pan drift and has no fix for shipped units ([Wyze forum](https://forums.wyze.com/t/wyze-cam-pan-v3-drift-update/273068)).

The 4K Pan v4 moves to a T32NQ at $49.98, but its thingino profile is experimental ([Wyze Pan v4](https://www.wyze.com/products/wyze-cam-pan-v4)).

Ingenic's Magik toolkit is publicly mirrored. The mirror contains Venus runtimes for T40 ("nna1") and T41 ("nna2"), quantization-aware-training wheels and English manuals. The TransformKit converter is absent from the mirror, and the T41 runtime is built only for glibc, whereas thingino uses musl ([magik-toolkit-ingenic](https://github.com/themactep/magik-toolkit-ingenic)). An MIT LICENSE file on a third-party mirror does not establish Ingenic's redistribution terms.

The search found no **empty** PTZ shell with motors sold on its own:

- Alibaba "mini PTZ" results were complete zoom modules at $99–170 per set, with MOQs in the hundreds ([Alibaba](https://www.alibaba.com/product-introduction/Mini-Size-4MP-network-IP-PTZ_1600100085853.html));
- AliExpress returned bare 24BYJ48 motors at $1.09–2.57 ([AliExpress](https://www.aliexpress.com/w/wholesale-ptz-camera-housing-motor.html)).

The cheapest available pan–tilt plus IP65 housing is therefore a complete consumer camera.

### Sophgo, Realtek, Allwinner, SigmaStar, ESP32-P4 and the rest

**SG2002 is the strongest legitimately programmable silicon at the price, and its constraint is supply.** The LicheeRV Nano-W launched in February 2024. It carries an SG2002 with 256 MB DDR3, a 4-lane CSI connector, an onboard analog microphone, Wi-Fi 6, and microSD/SD-NAND boot, on a 35.56×22.86 mm board. It cost **$13.90**, with a GC4653 camera at **$8.90** ([CNX](https://www.cnx-software.com/2024/02/08/licheerv-nano-low-cost-sg2002-risc-v-arm-camera-display-board-wifi-6-ethernet/)) [I, stale]. No current price could be retrieved. Every Milk-V Duo board at Arace, Milk-V's official distributor, was **out of stock** on 30 Nov 2026, while accessories remained in stock ([Arace](https://arace.tech/products.json?limit=250)) [V]. In the same year Pine64 paused Linux devices over RAM and eMMC prices ([CNX](https://www.cnx-software.com/2026/08/19/pine64-hits-pause-on-linux-devices-due-to-ram-and-emmc-shortage-high-prices?amp=1)). Other SG2002 prices:

- MaixCAM: $39.99–41.99 on Amazon via an aggregator [I];
- MaixCAM-Pro: $66.99 at its December 2024 launch [I];
- reCamera core board: $99.99 ([OpenELAB](https://openelab.com/products/seeed-studio-recamera-2002w-8gb.js)) [V].

**Realtek's AMB82-mini is the cheapest complete camera dev board with an NPU and dual-band Wi-Fi.** It costs €36.70 ([OpenELAB.io](https://openelab.io/products/seeed-studio-realtek-amb82-mini-iot-ai-camera.js)) [V, EU]. Its limits are a 0.4 TOPS NPU, at most 128 MB of DDR and a FreeRTOS environment. Arbitrary models need an offline Acuity toolkit, released by application "by using your company email account" ([Ameba forum](https://forum.amebaiot.com/t/can-i-convert-model-by-our-local-machine/3975)). Users report poor accuracy with custom YOLOv7-tiny conversions.

**Allwinner's V861 is architecturally interesting and practically blocked.** The Avaota F2 offers a 1 TOPS NPU, PTZ motor pads and two microphone inputs, but it has no Wi-Fi and no public NPU toolchain, and sells for $51.59 from an AliExpress seller ([CNX](https://www.cnx-software.com/2026/10/02/avaota-f2-allwinner-v861-risc-v-sbc-targets-ai-cameras-with-ptz-and-audio-support/)).

**SigmaStar's DLA/IPU SDK requires an NDA** ([CNX](https://www.cnx-software.com/2021/05/05/sigmastar-ssc33x-camera-soc-pin-to-pin-compatible-hisilicon-hi3516-hi3518/)). OpenIPC streams video on SSC338Q and SSC377 cameras, but no open custom-model inference was found.

**No integrated ESP32-P4 pan–tilt or weatherproof camera exists.** The Waveshare ESP32-P4-WIFI6, now built on rev v3.x P4NRW32X silicon, costs **$13.99** ([Waveshare](https://www.waveshare.com/esp32-p4-wifi6.htm)) [V].

**The remaining vendors offer no accessible NPU path.** HiSilicon, Goke, Fullhan, Anyka, Novatek, Beken and Augentix dominate cheap PTZ cameras, but no public, legitimately obtainable NPU toolchain was found for any of them. They matter only as mechanical donors.

### The closest integrated assemblies

| Assembly | Compute/NPU | Sensor/ISP | Lens | Wi-Fi | Mic | Pan–tilt | Motor electronics | Power | Housing | Price |
|---|---|---|---|---|---|---|---|---|---|---|
| Tapo C500 | T31L/T23N, no NPU | SC2336 1080p | 3.99 mm, 73.5° | Yes (FCC 2AXJ4C500) | Yes | Yes | Yes | 9 V adapter | IP65 | $33.99 V |
| Wyze Pan v3 | T31X, no NPU | GC2053 1080p | 120° | Yes | Yes | Yes | Yes | Indoor adapter | IP65 | $26.32–27.49 V |
| Cinnado D1 3K / Noorio T110 | T41NQ 1.2 TOPS (inaccessible in practice) | SC5336 / GC4023 | Stock | Yes | Yes | Yes | Yes | USB-C | Indoor | QN |
| Thinkcore TC-RV1106 38-board | RV1106 G2, "RKNN" | SC530AI 5 MP | Integrated, mount unknown | b/g/n | Analog | No | No | — | No | QN |
| Vencreat RV1106 38-board | RV1106, 256 MB | Unpublished | "wide/zoom" | Unpublished | "dual-mic" | No | No | — | Custom | QN |
| Firefly CT36B | RV1106G2, RKNN | SC3336 | 3.95 mm fixed | 2.4 GHz | No | No | No | 12 V/PoE | IP67 | QN (CT36L $39, 2024) |
| MaixCAM | SG2002, TPU-MLIR | GC4653/OS04A10 | Stock | Wi-Fi 6 | Yes | No | No | USB | Case only | $39.99 I |
| AMB82-mini | RTL8735B 0.4 TOPS | Unconfirmed | Stock | 2.4/5 GHz | Codec | No | No | USB | No | €36.70 V |
| reCamera Gimbal | SG2002 | OV5647 65° | Fixed | 2.4/5 GHz | Yes | Yes (BLDC/CAN) | Yes | 12 V | No IP rating | $203.60 V |

## Programmable NPUs and motors never share a box

Firmware access separates the candidates more sharply than hardware does. The brief's four-way classification gives the following.

| Class | Platforms | Basis |
|---|---|---|
| **1. Manufacturer-supported custom inference** | Sophgo SG2002 (Sipeed, Seeed, Milk-V); Rockchip RV1106/RV1126B on Luckfox, Think-core dev kit and Firefly; ESP32-P4 (ESP-DL); Realtek AmebaPro2 (restricted); Axera AX630 | Public compilers and runtimes, vendor examples |
| **2. Demonstrated open-firmware custom inference** | Ingenic T41 via Mars (1.75 s per tiny model); Allwinner V853 via community "pegasus" YOLOv5 (no timing) | Community repos, posts |
| **3. Theoretically possible, unverified** | Thinkcore and Vencreat 38-boards; Boardcon/Forlinx RV1126B; Ingenic Venus nna2 on thingino with glibc; SigmaStar via ODM; Allwinner V861 | NPU present, SDK not in hand |
| **4. Inaccessible or unsuitable** | All T31/T23 cameras (no NPU); SigmaStar SSC333/335/337 and Allwinner V821 (no NPU); HiSilicon, Goke, Fullhan, Anyka, Novatek, Beken, Augentix NPUs | No NPU, or no obtainable toolchain |

**Rockchip's licence and toolchain support Biophilia's use, but RV1106 support is thin.** The RKNN SDK licence grants a "royalty-free copyright license to use, reproduce, modify … and redistribute" derivatives "solely for … applications that are compatible with Products … of Rockchip". It forbids reverse engineering and promises no support ([RKNN licence](https://raw.githubusercontent.com/airockchip/rknn-toolkit2/master/LICENSE)). RKNN-Toolkit2 v2.5.0 lists RV1103/RV1106 and RV1103B/RV1106B. The model zoo, however, gives the RV1106 only "Limited support" and **publishes no RV1106 benchmark column** ([rknn_model_zoo](https://raw.githubusercontent.com/airockchip/rknn_model_zoo/main/README.md)). The Luckfox SDK (v1.4, kernel 5.10.160) has no LICENSE file at its root. Further limits:

- the rkaiq ISP stack is closed;
- per a third-party aggregator, mainline Linux has no RV1106 devicetree as of 7.3-rc7 ([Groundplane](https://groundplanestudio.com/silicon/rv1106)).

On the positive side, Luckfox boards expose a BOOT/MaskROM button for USB recovery, and the RGA block crops and scales in hardware, cutting preprocessing from 38 ms to 2 ms in one community project ([luckfox_UAV_detection](https://raw.githubusercontent.com/thanospaz/luckfox_UAV_detection/main/README.md)). For any OEM 38-board, secure-boot fuse state, delivery of source-level SDK and IQ files, and redistribution of the rkaiq/MPI binaries must all be requested in writing.

**Sophgo is the cleanest path at the compiler level.** TPU-MLIR is "licensed under the 2-Clause BSD License" and installs with pip ([LICENSE](https://raw.githubusercontent.com/sophgo/tpu-mlir/master/LICENSE)). Sipeed documents custom-model deployment through MaixPy/MaixCDK ([Sipeed](https://wiki.sipeed.com/hardware/en/maixcam/maixcam_pro.html)). The development boards boot from removable media, so recovery means swapping an SD card. The predecessor's **simulator** conversions targeted the SG2002 and reached output cosine **0.946 for NanoDet-Plus** and **0.9999 for MobileNetV4-Conv-S** ([prior report](/home/claude/inputs/prior_wildlife_ai_pcb_codesign.md)). They were not re-run, because they already resolve the conversion question. What remains unread is the licence of the cvitek MMF/ISP binary libraries, which governs redistribution of a complete firmware image. The NPU rating is also disputed: CNX reported that beta LicheeRV Nanos were "only stable at 0.5T", although Sipeed and Seeed rate the SG2002 at 1 TOPS.

**The ESP32-P4 has the best-documented vendor benchmarks, and the tightest limits.** Espressif's esp-dl READMEs give these figures at 400 MHz with 250 MHz PSRAM (rev v3.x conditions) [Vendor benchmark]:

| Model | Input | Latency |
|---|---|---|
| ESPDet-Pico | 224 | 45.4 ms model, 48.6 ms end-to-end |
| YOLO11n | 320 | 312.5 ms |
| MobileNetV2 (multi-core) | 224 | 125.1 ms |

Sources: [coco_detect](https://raw.githubusercontent.com/espressif/esp-dl/master/models/coco_detect/README.md); [cat_detect](https://raw.githubusercontent.com/espressif/esp-dl/master/models/cat_detect/README.md); [imagenet_cls](https://raw.githubusercontent.com/espressif/esp-dl/master/models/imagenet_cls/README.md).

The silicon is mid-transition. Revision v1.3 is entering end of life, while v3.2 raises the clock to 400 MHz and adds ISP black-level correction (BLC), defect-pixel correction (DPC), lens-shading correction (LSC) and crop. However, v3.2 needs a changed pin 54 and cannot share binaries with v1.3 ([Espressif PCN](https://documentation.espressif.com/PCN202600801_ESP32-P4_Chip_Revision_v3.2_Upgrade_Chip_Revision_v1.3_Demand_Collection_and_EOL_Plan_Description.pdf)). The ISP accepts at most **1920×1080** and has no HDR block ([datasheet](https://documentation.espressif.com/esp32-p4_datasheet_en.html)).

A tool-reliability note: the WebFetch summariser returned stale esp-dl latencies about 1.8× slower than these. The figures above come from direct snapshots stored in `/home/claude/artifacts/optics_workload/sources/`.

**AmebaPro2 restricts models to a fixed family.** Realtek's online converter accepts listed families only: YOLOv3/4/7-tiny, SCRFD, MobileFaceNet, YAMNet and simple CNNs ([Ameba](https://www.amebaiot.com/?p=44036)). NanoDet-Plus and MobileNetV4 would need the offline toolkit.

**No new model conversion was executed in this round.** RKNN and TPU-MLIR conversions were already adequately covered. The toolchains that would have resolved new uncertainties were not publicly obtainable: Ingenic's TransformKit, Realtek's offline Acuity and SigmaStar's SGS converter. That gap is itself a finding.

### Whether the complete workload fits

The executed workload model (`/home/claude/artifacts/optics_workload/workload_budget.py`) combines vendor, community and estimated latencies. It applies them to the brief's illustrative workload:

- 10 FPS overview;
- a detector at 1–2 Hz;
- tracking at 5–10 Hz;
- 2–3 crop classifications per second;
- audio inference every 1.5 s;
- 8–15% OS and network overhead.

| Platform | Encounter-scenario utilisation | First-label latency | Evidence quality | Verdict |
|---|---|---|---|---|
| RV1106G3 | NPU 7–48%, CPU 10–22% | 0.13–0.26 s | Estimates and community figures; no published RV1106 classifier latency | Credible, conditional on #544 |
| SG2002 | NPU 5–27%, CPU 10–22% | 0.12–0.16 s | Vendor anchor: YOLO11n-640 at 50 ms, 1.5 W ([Seeed](https://wiki.seeedstudio.com/recamera_benchmarking/)) | Credible, strongest anchor |
| ESP32-P4 | 48–187% (single CPU budget) | 0.18–0.55 s | Vendor benchmarks | Fits only with ESPDet-Pico-224, CPU tracking and a MobileNetV4-Conv-S-160 classifier (48–59%) |
| AmebaPro2 | NPU 22–79%, CPU 15–44% | — | Vendor (third-party) and estimates | Plausible, evidence-poor |
| Ingenic T41 (open path) | >175% from the detector alone | 1.85 s | Community | Unsuitable without the vendor SDK |

Memory is adequate on paper. The RV1106G3 needs about 137 of 256 MB with 3 MP buffer pools, and the ESP32-P4 about 21 of 32 MB of PSRAM [CALC/E].

Power does not decide between platforms. Average draw is 1.2–4.1 W (30–98 Wh/day) across the platforms, and infrared illumination dominates the variance. Peaks reach 7–8.7 W with IR, both steppers and the fan all running, which an IR/slew interlock halves [CALC].

The decisive unknowns are system effects that no paper model resolves: ISP, encoder and NPU memory-bandwidth contention, and a single small CPU core serving audio, NMS, tracking and networking at once.

## Three reuse strategies, tested against real products

Each strategy was turned into concrete, costable implementations using named parts. All costs below are installed cash per device at 40 units under the normalised convention described in the cost section [CALC, `/home/claude/artifacts/cost_model/outputs/summary_at_40.csv`].

### Strategy A: reuse the entire camera

**A1, the Tapo C500 used as-is, is the cheapest device in the study at $148.82, but it is reduced-functionality.** The camera keeps its factory IP65 seal. It is flashed with thingino from the main-list profile, which keeps motors, audio and RTSP working. A separate wireless environmental "sidecar" sits outside the shell in a $6.99 IP65 box: an ESP32-C3-MINI module reading the SHT45, BMP581 and VEML7700 and controlling the fan. It is powered from a DC Y-splitter on the Tapo's own 9 V supply. A $24.98 high-endurance microSD card provides buffering.

Because the T31 has no NPU, species classification would have to run in the backend. That violates the brief's "meaningful local species classification" requirement. The 73.5° stock lens also delivers far too few native pixels for small taxa beyond about 3 m.

**A2 (Wyze Pan v3, $161.70) is worse on every axis.** It needs an outdoor adapter, its firmware is experimental and blocked by secure boot, and it has a 120° lens.

**A3, a T41NQ indoor PTZ in an outdoor dome ($207.39, camera price QN), is also reduced-functionality.** Its NPU is unusable without Ingenic's NDA SDK.

**Strategy A therefore yields a credible environmental-plus-acoustic-plus-streaming node, not an FWP.** Its value is as a baseline and as a fallback if every NPU platform fails at the G1 gate.

### Strategy B: reuse mechanics and enclosure, replace the electronics

**B1 replaces the Tapo C500's electronics with an SG2002 board: $211.13 installed, $172.67 lean.** The design opens the Tapo head and discards the T31 board, sensor and Wi-Fi (about $34 sunk). In their place go:

- a LicheeRV Nano-W (35.6×22.9 mm) and a GC4653 sensor behind a $3.36 12 mm M12 lens;
- the stock 5-wire steppers, re-terminated onto a small adapter PCB carrying two ULN2003 drivers and a buck converter;
- the donor's IR LEDs, window, microphone port and 9 V adapter, kept as they are;
- a PCF85063-class RTC with supercap, a microSD card and one PG7 gland for the 4-core sensor cable.

The environmental extension reads its sensors over SoC-direct I²C. A gasket and sealant kit, a hose test and a 0.85 yield assumption cover the reseal risk, and labour rises to 5.75 h per device.

**B2 substitutes a Luckfox Pico Max, MIS5001 and a certified ESP32-C6 radio, and costs $271.92.**

**The economics favour B over self-built mechanics, conditionally.** At US retail with no added duty, the $33.99 shell displaces about $40 of self-built parts: $12.30 of pan–tilt mechanism, $13.27 of dome and housing, about $10 of glands and IR hardware, and the 12 V adapter. B1 therefore beats the equivalent self-build (SG, $233.58) by about $22. Valuing the extra 0.5 h of labour at $20/h, that advantage falls to zero only if donor yield drops below about 0.75 (B1 at 0.75 yield: $225.85 + $10 versus SG at $233.58) [CALC].

The open questions are physical:

- whether the board and sensor fit the head with the sensor at the window without cutting ribs;
- whether the flat-flex cable can be re-terminated;
- whether the head reseals to a hose test.

Experiments E4 and E9 answer them.

### Strategy C: integrated OEM camera mainboard plus commodity mechanics

**C1 pairs an RV1106 38-board from Thinkcore or Vencreat with a printed 28BYJ-48 pan–tilt and a lean dome: $227.79.** The board price is an estimate ($26 at 40, QN). Its tornado swing is $117, the widest of any design, because every material fact about the board is unquoted. It is the right target for spring procurement, once quotes and SDK samples arrive, and the wrong dependency for January.

**C2, a Firefly CT36L used as a fixed IP67 camera with an audio sidecar and PoE ($180.20), is reduced-functionality.** The brief states that fixed cameras are not equivalent to physical tracking, and C2 has no motors.

### Self-build fallbacks for comparison

| Design | Installed @40 | Notes |
|---|---|---|
| **SG** (LicheeRV Nano-W, GC4653, 12 mm, IR-cut, IR board, printed pan–tilt, lean dome) | $233.58 | All catalogue parts |
| **P4** (ESP32-P4-WIFI6, 1080p SC2336/GC2053-class sensor at $9 QN, 12 mm, same mechanics) | $234.86 | — |
| **RM** (Pico Max, MIS5001, certified C6) | $288.30 | — |
| **PREV** (previous design re-costed) | $281.91 | Pico Zero + SC3336; not buildable |
| **PREVc** (previous design with the supported IMX415-98) | $357.72 | — |

## A $3 lens triples detail; focus becomes the new limit

Security-camera optics are the wrong tool for small wildlife, and the fix is cheap. The common cheap sensors are 1/2.7"–1/3" formats with 5.3–6.6 mm diagonals. Ordinary 12–16 mm M12 board lenses, with 7.2–9.4 mm image circles, cover them fully. The Weesee 12 mm board lens costs **$3.36** ([Oriwhiz](https://oriwhiz.com/products/weesee-3mp-12mm-m12-26-2-degree-horizontal-viewing-angle-f2-0-fixed-lris-ir-board-cctv-lens-for-hd-security-camera)) [V]. IR-corrected, low-distortion alternatives cost more: the Commonlands CIL123 12.5 mm is $29 and the CIL162 16 mm is $70 ([Commonlands CIL123](https://commonlands.com/products/ir-corrected-12mm-m12-lens-5mp)) [V].

The GPT table of 12 cm bird pixels at 5 m is arithmetically correct as stated (13.3 / 31.1 / 48.8 / 75.1 / 111.2 px). Two qualifications apply. If Wyze's "120°" is diagonal rather than horizontal, the bird spans 15 px rather than 13. A 2,880-px-wide 3K sensor adds 11% to the "5 MP" column [CALC, `gpt_table_recheck.csv`].

| Configuration | 64-px range, 12 cm bird | 64-px range, 30 cm subject |
|---|---|---|
| Wyze stock lens | 1.0 m | 2.6 m |
| SC3336 stock 3.95 mm | 3.0 m | 7.6 m |
| SC3336 + 8 mm | 6.1 m | — |
| SC3336 + 12 mm | **9.2 m** | 23.0 m |
| 1080p (GC2053/OV2710) + 12 mm | 7.5–8.0 m | — |
| 5 MP (SC5336/IMX335/MIS5001) + 12 mm | 11.3 m | — |
| IMX415 + 12 mm | 15.5 m | — |

**Physical tracking with narrow optics is the only cheap way to get identification-grade pixels beyond 3–4 m.** Digital zoom on a wide lens adds no native detail. The executed coverage model asks how often an animal in a 180°×40° field of regard is imaged at least once at 64 px or more [CALC, `strategy_comparison.csv`]:

| Strategy | 12 cm songbird | 30 cm subject |
|---|---|---|
| Fixed wide stock camera | 0.021 | 0.088 |
| 12 mm pan–tilt scan, focus fixed at 6 m | **0.41** | 0.32 |
| Hybrid: wide camera cues the narrow pan–tilt | 0.07 | 0.15 |

The hybrid underperforms because the wide camera sees only about 71° of the field, and its 32-px detection range is shorter than the narrow lens's 64-px identification range. The model is a comparative stochastic-geometry tool, not a prediction of field detection rates.

Three optical constraints replace field of view as the limits:

1. **Focus.** At 12 mm and F2.0, the depth of field focused at 5 m is 3.7–7.6 m. A 5 cm subject at 1–4 m is never sharp. The options are an 8 mm lens (hyperfocal 6.5 m; 14 s scan revisit; 6.1 m songbird range), per-site focus, or a motorized-focus M12 lens, which was not priced.
2. **Night motion blur.** At a 1/30 s IR exposure, a subject moving 1 m/s at 5 m smears about 33 px.
3. **Chief-ray-angle mismatch.** Sensors designed for wide lenses (OV2710 CRA 23.6°) suffer colour shading behind telephoto M12 lenses (CRA about 5°), which needs ISP lens-shading correction. On the P4, LSC exists only on rev v3.x.

A cheap 3 W 850 nm IR board is rated for about 3 m of imaging ([Waveshare](https://www.waveshare.com/product/infrared-led-board-b.htm)). That is short for 5–10 m narrow-field work, so narrow-beam IR co-aimed with the lens on the pan–tilt is the better design.

On the ESP32-P4, the 1080p ISP cap limits a 12 mm design to about 8 m for songbirds. Espressif's driver list includes the SC2336, GC2053 and OS04C10, but not the SC3336, SC4336, SC5336 or IMX415 ([esp_cam_sensor](https://raw.githubusercontent.com/espressif/esp-video-components/master/esp_cam_sensor/README.md)).

Whether the Tapo, Wyze and MIS5001 lens holders are M12, and so can be swapped without desoldering, is unverified and is the first item in experiment E3.

## The science core resists cuts; storage and cold break the $45 target

**The $45 remaining-hardware target is credible only conditionally.** It holds at about $41 if the OEM assembly already supplies a usable microphone, at least 256 MB of free flash, IR hardware and a listed power supply, and if a −10 °C-rated $5 fan passes a cold-start test. Each failed condition adds cost:

- a purchased microSD card adds about $25;
- a −20 °C fan adds about $10;
- an outdoor-listed adapter adds $15–23.

With those additions the line returns to $55–70. For bare-mainboard and gutted-camera strategies, expect $50–60, because power, storage and sealing come back. Itemised against real architectures at current prices, the remaining hardware is $78–98 by default ($54–71 lean) [CALC].

| Line (per probe, about 40 units) | GPT | Low | **Target** | High | Basis |
|---|---|---|---|---|---|
| Lens, adapter, IR | 6.00 | 0 | **4.00** | 8.00 | E; $0 if OEM optics suffice |
| Microphone and acoustic protection | 2.50 | 0.50 | **1.00** | 2.50 | E; OEM mic plus ePTFE vent and foam |
| Storage and RTC | 6.00 | 0.60 | **1.50** | 25.00 | High = 32 GB high-endurance card at $24.98 V |
| Sensor ICs | 8.62 | 8.31 | **8.31** | 9.00 | V |
| Environmental PCB assemblies | 6.00 | 1.50 | **2.50** | 6.00 | E with V JLCPCB fees |
| MCU/interface | 4.00 | 0.30 | **1.00** | 4.00 | V parts / E |
| Aspiration and shielding | 10.00 | 8.52 | **9.02** | 20.32 | V fan + E duct; high = −20 °C San Ace |
| Power, cable, protection | 12.00 | 4.00 | **8.00** | 14.00 | E; high = buy an outdoor adapter |
| Mount, arm, harness, sealing | 8.00 | 4.00 | **6.00** | 9.00 | E |
| **Total** | **63.12** | **27.73** | **41.33** | **97.82** | `/home/claude/artifacts/environmental_peripheral/peripheral_budget_output.txt` |

**About $22 per probe is irreducible without compromising temperature integrity:**

- the SHT45 with PTFE filter, BMP581 and VEML7700 (about $8.3);
- a passive SHT45 tip PCB (about $1.5);
- a tach-monitored fan and double-wall duct with insect mesh (about $8.5);
- a 0.5 m sensor arm (about $4).

The calibration chain is shared equipment, not per-probe hardware.

**Four lines legitimately shrink:**

- the MCU line, from $4 to $0.3–1.2;
- environmental PCBs, from $6 to about $2.5 (one tip and one light tab; no Env Core PCBA);
- storage, but only if the OEM supplies flash;
- power, if the OEM supply is reused.

A shared sensor-head design (tip, light tab and duct) can serve both FWPs and ESNs, provided ESNs measure the same quantities with demonstrated comparable accuracy, as canonical §14.2 requires. This is an inference.

**The camera SoC can run the environmental extension directly.** The RV1106 documents five I²C buses and 12 PWM channels. The SG2002 family offers six I²C, 16 PWM and an 8051 core for real-time I/O ([CNX](https://cnx-software.com/2024/02/07/sophgo-sg2000-sg2002-ai-soc-features-risc-v-arm-8051-cores-android-linux-freertos)). Userspace `i2c-dev` reads all three sensors without kernel drivers ([kernel.org](https://kernel.org/doc/html/next/i2c/dev-interface.html)). I²C rise time is 242 ns at 1 m and 429 ns at 2 m with 2.2 kΩ pull-ups, well inside the 1,000 ns standard-mode limit [CALC].

The case for a separate logging MCU is weak. Five 45-second reboots a day lose only **0.26%** of 10-second samples [CALC].

Fan continuity is a hardware rule, not a reason for an MCU. Drive the fan through a low-side FET whose gate is pulled up, or leave a 4-wire fan's PWM input floating. The duct then stays aspirated through reboots and over-the-air updates, and the record carries a "fan state unknown" flag for those seconds.

The interface options and where each fits:

| Option | Parts | Cost per probe | Use with |
|---|---|---|---|
| S0 | SoC-direct I²C (ESD, pull-ups, fan FET) | about $0.30 | Strategies B and C, where the housing is opened anyway |
| S1 | CH32V003 watchdog and logger | about $1.15 | Optional insurance |
| S3 | ESP32-C3-MINI wireless sidecar | about $2.87 | Strategy A, because it avoids drilling a sealed consumer shell |

**Siting needs only a 0.5 m arm, not a complex mechanism.** A turbulent-plume model of a 1–3 W camera body gives 0.56–1.16 K of excess temperature at 0.5 m directly above, but a plume half-width of only about 6 cm. In a downwind wake at 1 m/s, a 3 W body adds 0.024 K at σ = 10 cm [CALC]. The rule is never above the camera, at least 0.5 m sideways, intake facing away. A sunlit camera shell and a nearby wall matter more than electrical dissipation. A ventilated shield 30 cm from a sunlit façade still showed ±1.3–1.5 °C bounds (Teichmann et al. 2024, via [prior instrumentation report](/home/claude/inputs/prior_low_cost_instrumentation.md)).

### Actual component sourcing on 30 November 2026

| Part | Source | 1 | 10 | 25/30 | 100 | Stock / note | Label |
|---|---|---|---|---|---|---|---|
| SHT45-AD1F-R2 (PTFE filter) | [DigiKey](https://www.digikey.com/en/products/detail/sensirion-ag/SHT45-AD1F-R2/17180856) | 6.51 | 5.615 | 5.327 | 4.949 | 15,024 | V |
| BMP581 | [DigiKey](https://www.digikey.com/en/products/detail/bosch-sensortec/BMP581/16036134) | 3.07 | 2.613 | 2.466 | 2.274 | **462**; 16-week lead time | V\* |
| BMP581 | [LCSC](https://www.lcsc.com/product-detail/C5362283.html) | 2.234 | 1.965 | 1.776 | 1.451 | 16,072; duty applies | V |
| BMP390 | DigiKey / LCSC | — | — | — | — | **Out of stock in both** | V\* |
| VEML7700-TT | [DigiKey](https://www.digikey.com/en/products/detail/vishay-semiconductor-opto-division/VEML7700-TT/6210690) | 1.53 | 1.282 | 1.204 | 1.101 | 19,044 | V |
| Sunon MF40100V1 fan (−10 °C) | [DigiKey](https://www.digikey.com/en/products/detail/sunon-fans/MF40100V1-1000U-G99/7927772) | 6.74 | 5.49 | 5.02 | — | 2,933 | V |
| San Ace 9GA0405P6F001 fan (−20 °C) | [DigiKey](https://www.digikey.com/en/products/detail/sanyo-denki-america-inc/9GA0405P6F001/6191150) | 20.85 | 16.82 | 15.32 | — | 403 | V |
| CH32V003J4M6 | [LCSC](https://www.lcsc.com/product-detail/C5299908.html) | — | — | — | — | $0.27 (5) / $0.214 (50); 23,275 | V |
| Kingston industrial microSD 8 GB | [DigiKey](https://www.digikey.com/en/products/detail/kingston-technology/SDCIT2-8GBCA/24629571) | 82.02 | — | 73.21 | — | Out of stock, no backorders | V\* |
| SanDisk High Endurance 32 GB | [Walmart/Newegg](https://www.walmart.com/ip/886498733) | 24.98 | — | — | — | — | V |

The sourcing actions follow directly from the table:

- Drop the BMP390 and use the BMP581.
- Buy the BMP581 and VEML7700 for the full fleet plus 20% spares now, given 462 BMP581s at DigiKey and 92 VEML7700s at LCSC.
- Buy sensor ICs from US distributors. Their prices are effectively duty-paid, whereas LCSC shipments carry duty and brokerage with no de minimis.
- Note that GPT's VEML7700 prices matched DigiKey's Digi-Reel column, which carries a $7 reeling fee.

## Normalised costs put every full-function design above $170

### Verifying and correcting the back-solve

The GPT back-solve reproduces exactly when installed cost = ((H·(1 + 0.15·m) + F)·1.06625)·1.10 + 4, where:

- H is hardware cost;
- F is freight: $4 at 40 units and $7 at 10;
- m is the imported share: 55% for the OEM column, and 45% (back-derived, never stated in the GPT report) for the P4, RV1106 Max and Pico Zero columns.

On that basis all eight installed values and all five ceilings reproduce ($8.80 / $28.49 / $48.18 / $67.87 / $87.56) [CALC, `backsolve_gpt_reproduction.csv`]. An earlier reproduction got $9.03 only because it applied tax before freight.

The corrected convention uses per-category duty, per-vendor freight and brokerage, 10% spares, assembly yield and $5 of consumables. Under it, the affordable integrated camera price at 40 units is:

| Remaining hardware | $100 target, US retail | $100, China-direct | $125, US retail | $125, China-direct | $150, US retail | $150, China-direct |
|---|---|---|---|---|---|---|
| $63.12 | $10.55 | $7.67 | $31.22 | $22.71 | $51.90 | $37.74 |
| $45 | $29.19 | $21.23 | $49.87 | $36.27 | $70.54 | $51.30 |
| $41.33 | $32.97 | $23.98 | $53.64 | $39.01 | $74.32 | $54.05 |

Using each architecture's own itemised remaining hardware instead gives much tighter ceilings. A1 allows $11.19 at $125 by default and $36.92 lean. B1 allows $12.36 by default and $36.74 lean. At $100, even the lean scenario allows only **$15–18** for the camera assembly [CALC, `backsolve_corrected.csv`].

### Cost layers by architecture

The costing convention is identical for every architecture. Unit prices are taken at the fleet order quantity at the highest published price break, with no invented discounts. Duty applies only to China-direct purchases:

- cameras 37.5%;
- network modules 7.5%;
- processor ICs 50%;
- JLCPCB PCBAs 35%, the lower bound of JLCPCB's DDP 35–92.5% ([JLCPCB](https://jlcpcb.com/help/article/us-tariff-policy-faq));
- development boards 37.5% (E).

Freight and informal-entry brokerage are charged per vendor order. NJ tax is 6.625%. Spares are 10%, yield is 0.85–0.98 on assembly groups, and consumables are $5 per device. Labour, calibration, shared equipment, NRE, compliance and recurring costs are reported separately. Sponsorship is never counted.

| Arch | Class | 10 units | **40 units** | 100 units | 1,000\* | Lean @40 |
|---|---|---|---|---|---|---|
| A1 Tapo as-is + sidecar | Reduced | 166.24 | **148.82** | 144.31 | 141.53 | 117.95 |
| A2 Wyze as-is + sidecar | Reduced | 179.23 | **161.70** | 157.21 | 154.43 | 130.39 |
| C2 CT36L fixed + audio | Reduced (fixed) | 201.16 | **180.20** | 176.78 | 172.13 | 148.78 |
| A3 T41NQ PTZ in dome | Reduced | 225.29 | **207.39** | 204.48 | 200.11 | 169.64 |
| **B1 Tapo donor + SG2002** | Promising | 234.53 | **211.13** | 207.29 | 202.24 | **172.67** |
| C1 RV1106 38-board (QN) | Promising | 258.90 | **227.79** | 220.24 | 204.94 | 185.58 |
| SG self-build SG2002 | Promising | 260.15 | **233.58** | 230.71 | 223.82 | 190.98 |
| P4 self-build ESP32-P4 | Promising | 258.64 | **234.86** | 232.56 | 225.85 | 192.12 |
| B2 Tapo donor + Pico Max | Promising | 292.12 | **271.92** | 263.92 | 258.93 | 229.65 |
| PREV (Pico Zero + SC3336) | Invalid | 297.60 | **281.91** | 274.15 | 263.27 | 265.48 |
| RM self-build Pico Max | Promising | 308.08 | **288.30** | 282.00 | 275.45 | 242.32 |
| PREVc (Pico Zero + IMX415) | Promising | 373.42 | **357.72** | 349.96 | 339.09 | 336.35 |

\*The 1,000-unit figures are upper bounds: consumer cameras have no volume price, and the OEM board's price there is an estimate. The lean scenario applies every unvalidated cost-down at once: an $8 16 GB card, generic glands, no Wi-Fi extender, 5% spares and +2 points of yield. It is a bound, not a plan.

| Layer at 40 units | A1 | B1 | C1 | P4 | SG |
|---|---|---|---|---|---|
| Bare hardware | 101.75 | 128.93 | 135.72 | 138.88 | 137.19 |
| Complete hardware | 116.58 | 143.76 | 158.26 | 161.42 | 159.73 |
| Duty | 2.39 | 13.87 | 22.85 | 23.58 | 23.51 |
| Freight and brokerage | 3.08 | 3.95 | 4.45 | 4.20 | 5.08 |
| Tax | 8.09 | 10.70 | 12.29 | 12.53 | 12.48 |
| **Landed** | 130.13 | 172.28 | 197.85 | 201.74 | 200.79 |
| Spares + yield | 13.70 | 33.85 | 24.94 | 28.13 | 27.78 |
| **Installed cash** | **148.82** | **211.13** | **227.79** | **234.86** | **233.58** |
| Camera assembly | 33.99 | 65.28 | 62.74 | 63.53 | 63.34 |
| Remaining hardware | 82.59 | 78.48 | 95.52 | 97.89 | 96.39 |

The previous standard design rises from $230.28 to $281.91 under this convention for four reasons:

- it had no NJ tax (+$15.08);
- it assumed smaller spares and no yield allowance (+about $20);
- it had no consumables (+$5);
- it assumed lower shipping.

Re-running the prior script locally at 0% duty gives $193.01, so $37.27 of the original $230.28 was duty.

| Separately reported (E unless noted) | A1 | B1 | C1 | P4 | SG |
|---|---|---|---|---|---|
| Labour h/device (incl. 0.5 h calibration) | 3.75 | 5.75 | 4.75 | 5.25 | 5.25 |
| Labour for 40 devices | 150 h | 230 h | 190 h | 210 h | 210 h |
| NRE cash | $300 | $600 | $900 | $400 | $400 |
| Compliance-related cash | $1,500 | $2,500 | $2,500 | $1,500 | $2,500 |
| Recurring cash per device-year | $21.90 | $24.85 | $21.32 | $19.03 | $20.10 |
| Project cash, 10 devices | $5,644 | $7,627 | $8,171 | $6,668 | $7,684 |
| Project cash, 40 devices | $9,935 | $13,727 | $14,694 | $13,477 | $14,425 |

Shared reference equipment is a one-time **$2,182** [`shared_reference_equipment.csv`]. It includes the predecessor's verified PT100 ($359.10), Apogee TS-110-SS ($530), SP-510 ($385) and two SHT85s ($73). Recurring costs comprise:

- electricity at $0.2464/kWh ($5.8–8.6 per year);
- 6–12% per year core-module replacement;
- fan and microSD wear;
- a $2 backend share;
- 1.6–1.7 visit-hours per device-year.

SG and B1 carry a higher compliance line because their onboard radio's FCC ID is unknown.

### Sensitivity, Monte Carlo and Pareto

**Price uncertainty in the camera/compute assembly dominates every promising design.** Its tornado swing is $55 for B1, $113 for SG (because of stale 2024 prices) and $117 for C1 (because of the quote-needed board). The next factors are spares policy (±$15–30), storage price ($26), the NJ tax exemption ($9–14), yield, and a −20 °C fan (+$12). Duty swings are smaller, about $10–22, because the peripherals are bought US-side [CALC, `tornado_at_40.csv`].

A 5,000-draw Monte Carlo (seed 20261130) gives the following at 40 units [CALC, `montecarlo_at_40.csv`]:

| Arch | P5 | P50 | P95 | P(≤ $150) |
|---|---|---|---|---|
| A1 | $141.76 | $157.49 | $175.92 | 0.22 |
| A2 | $153.43 | $170.33 | $188.56 | 0.02 |
| B1 | $207.40 | $230.31 | $255.11 | **0** |
| SG | $237.39 | $266.35 | $299.94 | **0** |
| P4 | $240.12 | $270.47 | $301.15 | **0** |

The medians sit above the deterministic values because the estimate bands are right-skewed (E 0.7–1.5×).

Functional fit was scored 0–2 on ten requirements derived from brief §4 (a judgement, recorded in `requirement_scores.csv`):

| Score /20 | Architectures |
|---|---|
| 19 | SG, RM, PREVc |
| 18 | B1, B2 |
| 17 | C1, P4 |
| 16 | C2 |
| 13 | PREV |
| 12 | A1 |
| 11 | A3 |
| 10 | A2 |

**The cost–function Pareto frontier at 40 units runs A1 → C2 → B1 → SG.** Only B1 and SG are both Pareto-efficient and full-function candidates. Under §17's classification:

- **no design is fully compliant and demonstrated**;
- B1, B2, C1, P4, RM, SG and PREVc are **promising but unvalidated**;
- A1, A2, A3 and C2 are **reduced-functionality**;
- PREV is **invalid as specified**.

Plots: `/home/claude/artifacts/cost_model/outputs/pareto_cost_vs_function.png`, `installed_cost_by_arch.png`, `tornado_at_40.png`, `montecarlo_at_40.png` and `backsolve_camera_ceiling.png`.

**Sponsorship is evaluated separately and not counted.** The inquiry template asks every vendor about education or research programmes and states that Biophilia will not assume one exists. For scale only (simple arithmetic, not a modelled scenario): bringing B1 from $211 to $150 would require about $61 per device of installed-cost relief, roughly the whole landed camera assembly.

## Opening the shell transfers IP65 and FCC duties to Biophilia

**Consumer PTZ mechanics are cheap because they are crude.** A teardown of an inexpensive Wi-Fi pan–tilt camera found:

- a 5 V, 5-wire stepper with a 32:1 gearbox;
- a 4-stage plastic spur gearbox;
- no encoder, with homing done by driving into a stop;
- a flat-flex cable through the pan joint, with no slip ring.

([Simplexity](https://www.simplexitypd.com/blog/pan-tilt-security-camera-teardown)). Thingino's motor daemon confirms the homing method; it includes a patch to "re-anchor counters after homing stop slam".

Wyze attributes Pan v3 drift to "gear backlash … motor air gap … assembly clearance" ([Wyze forum](https://forums.wyze.com/t/wyze-cam-pan-v3-drift-update/273068)). The predecessor's 0.5–2° backlash band translates to 30–140 px of gust-induced flapping on a narrow lens, so control must use unidirectional approach, periodic re-homing and image-registration correction. Commodity 24BYJ48 motors are rated only from **−10 to +50 °C** ([datasheet](https://resourcewebsite.singoo.cc/16010303972758618/en/pdf/1692141760467/24BYJ.pdf)), below the −20 to −30 °C ratings the cameras are marketed with. Forum anecdotes report a Pan v3 losing connectivity near −26 °C, fogging after seal failure, and motor-bushing noise developing within months [Community]. No published field-failure statistics for consumer PTZ cameras outdoors were found.

**Each strategy changes who owns ingress protection.** Strategy A keeps the factory IP65 seal only if nothing penetrates the shell, which is why the wireless sidecar exists. A lens swap means opening the front and breaking the gasket. Strategy B makes every reseal Biophilia's responsibility, and housings with screw-retained gaskets should be preferred over ultrasonic welds. Strategy C needs at least two glands plus a breathable vent, and condensation management becomes a design item.

**Noise remains manageable if it is engineered.** Terrestrial wildlife responses "begin at noise levels of approximately 40 dBA" ([Shannon et al. 2016](https://sites.warnercnr.colostate.edu/wp-content/uploads/sites/146/2020/11/biologicalreviews2015.pdf)). A Noctua-class fan rated at 17.9 dB(A) computes to 28.4 dB(A) at 0.3 m from the microphone. A 10k-rpm fan computes to 49.5 dB(A) and is excluded [CALC]. The design rules follow canonical §14.4:

- mount the fan downstream, facing away from the microphone;
- auto-flag motor-move windows;
- log noise-masked windows as missing, not as silence.

**FCC rules make firmware replacement plausible but put modified devices on Biophilia.** The software-change rule (47 CFR 2.1043(a)) states: "Changes to the software installed in a transmitter that do not affect the radio frequency emissions do not require any additional filings and may be made by parties other than the holder of the grant" ([LII](https://www.law.cornell.edu/cfr/text/47/2.1043)). Logging the regulatory domain and transmit power before and after thingino therefore matters.

Under §2.909, "the party performing the modification is responsible for compliance". For equipment authorized by Supplier's Declaration of Conformity (SDoC), a US modifier "becomes the new responsible party" ([LII](https://www.law.cornell.edu/cfr/text/47/2.909)). Adding sensors and a fan therefore likely makes Biophilia responsible for the composite device's Part 15B compliance.

The home-built exemption covers only devices "built in quantities of five or less for personal use" ([§15.23](https://www.law.cornell.edu/cfr/text/47/15.23)). Free hosting may fall outside §2.803's sale-or-lease definition of marketing, but host co-payments could look like sale. **This is not legal advice; qualified review is needed before distributing 30–40 devices.**

The compliance position by strategy:

- **Strategy A** reuses an existing FCC ID, 2AXJ4C500 for the Tapo. That is the strongest practical compliance advantage among the options.
- **Strategy B** discards the donor's grant entirely.
- **Luckfox W boards** still have no FCC ID that anyone could find. FCC EAS, fccid.io, fcc.report and TechInfoDepot all blocked automated access, so the FCC EAS grantee search must be done manually in a browser. Until a grant is supplied, treat these boards as unauthorized for fleet distribution, and fall back to a non-W board plus a certified ESP32-C6-MINI-1 (FCC ID 2AC7Z-ESPC6MINI1) or Ethernet.

**Covered List rules exclude some brands and SoCs.** FCC 26-50 (July 2026) prohibits authorizing devices that incorporate logic-bearing components from Covered List entities. Huawei and ZTE video-surveillance equipment is covered without a use condition ([FCC 26-50](https://docs.fcc.gov/public/attachments/FCC-26-50A1.txt)). Biophilia should therefore avoid Hikvision, Dahua, Huawei and ZTE assemblies and their affiliates. For any new authorization it should also avoid HiSilicon SoCs; HiSilicon's affiliation was not verified here.

**Electrical safety and privacy carry over unchanged.** Use GFCI-protected outdoor receptacles and an indoor listed Class 2 adapter with a low-voltage run; students should not install 120 V wiring (prior reports, not re-verified). New Jersey is a one-party-consent state, and an unattended yard microphone is a party to no conversation ([RCFP](https://www.rcfp.org/reporters-recording-guide/new-jersey/)). Keep acoustic monitoring as a capability, but:

- discard speech-classified frames in RAM behind a high-recall speech gate;
- store detections, not continuous audio;
- obtain written host consent and notify neighbours;
- obtain qualified legal review before residential operation.

## Pursue Sipeed and Tapo now, Thinkcore by email

### Prioritised shortlist

Candidates are ranked by total feasibility, not advertised price. The full fifteen-entry table, with links, specifications, quote status, open questions, effort and scores, is in `/home/claude/artifacts/cost_model/supplier_shortlist.md` and `.csv`.

| Rank | Supplier / product | Firmware class | Price status | Why | Decision |
|---|---|---|---|---|---|
| 1 | **Sipeed LicheeRV Nano-W / MaixCAM (SG2002)** | 1 | Nano-W $13.90 + GC4653 $8.90 I (2024); MaixCAM $39.99 I | BSD-2 compiler already passed simulator conversions; mic, Wi-Fi 6, SD recovery, Linux | Buy 1 MaixCAM + 2 Nano-W + 2 GC4653; inquire on current price, FCC ID, NPU clock |
| 2 | **TP-Link Tapo C500** | 4 for NN | $33.99 V | IP65, −30 °C rating, adapter included, US retail (no added duty), thingino main list, FCC 2AXJ4C500 | Buy 2 (one intact baseline, one teardown donor) |
| 3 | **Luckfox/Waveshare Pico Max + MIS5001 (RV1106G3)** | 1 | $37.99 + $11.99 V | Open RKNN path; officially supported sensor pair | Buy 1 for the #544 concurrency test; inquire on FCC and #544 |
| 4 | **Espressif/Waveshare ESP32-P4-WIFI6 (P4NRW32X)** | 1 | $13.99 V | Vendor benchmarks; certified-C6 radio path (module identity unverified) | Buy 1 as fallback |
| 5 | **Thinkcore TC-RV1106 38-board** (Vencreat alternate) | 3 | QN | The only integrated OEM modules with sensor, lens, Wi-Fi, mic and an RKNN claim | Send inquiries now; samples after answers |
| 6–7 | Vencreat; Firefly CT36B | 3; 1 | QN; CT36L $39 VP | Alternates; CT36B is fixed | Inquire |
| 8–15 | Seeed reCamera, Realtek AMB82-mini, Milk-V, Wyze Pan v3, Cinnado/Noorio, ArmDesigner IdeaT41, Avaota F2, unnamed PTZ-housing ODM | Various | Mixed | Price, access, stock or immaturity | Hold, watch, or inquire only (PTZ ODM: inquire) |

**Rejected outright:**

- Luckfox Pico Zero + IMX415 as a production route: $95.56 for compute plus camera at 10–49 units, on the exact pair that failed in #544.
- Wyze Pan v3 as the primary donor: the Tapo dominates it.
- reCamera Gimbal: 5–10× over budget.
- T41 PTZs for January.
- SigmaStar via OpenIPC for inference.
- HiSilicon, Hikvision, Dahua, Huawei and ZTE: Covered List exposure.

### Inquiries to send immediately

Subject to team approval, send inquiries to Thinkcore, Vencreat, Sipeed, Luckfox/Waveshare (FCC ID and #544), Firefly (CT36B) and one Shenzhen PTZ-housing ODM via Alibaba or 1688. Seeed (education pricing) is optional. Every quote request asks for **DDP New Jersey pricing with the declared HTS code**. That single request converts the largest tariff uncertainty (37.5% for cameras versus 7.5% for modules versus 50% for ICs) into a quoted number. The ready-to-send text is in Appendix A.

### Samples and experiments

The minimal shopping list (Appendix B) costs **about $971**: $808.31 of landed hardware including estimated duty and tax, plus about $163 of estimated shipping and brokerage. Reference instrumentation adds $2,152.10 plus tax, and OEM samples are QN (placeholder $150–300). The list buys one SG2002 path and one RV1106 path rather than three Linux boards, with the ESP32-P4 as a $20 fallback item. It adds two Tapo C500s, environmental parts and duct materials, and drops the Pico Zero + IMX415 (about $97 for the pair).

The total exceeds GPT's $350–400 because that figure excluded tax, duty, freight, PCB orders and the second donor camera.

Eleven experiments with explicit go/no-go gates (Appendix C) are scheduled from 2 December to 10 January.

### Recommended architecture-selection strategy

Run the decision as a funnel with hard dates, not as a bet on one supplier:

1. **G0 (2 Dec):** orders and inquiries go out.
2. **G1 (11 Dec):** choose the compute platform. The candidate order is SG2002 first, then RV1106, then ESP32-P4. Pass means a custom detector, classifier and audio running concurrently for two hours with zero NPU submit failures and at least 20% RAM headroom.
3. **G2 (15 Dec):** a hard stop on waiting for OEMs. Unless Thinkcore, Vencreat or Firefly has supplied a written quote, an SDK sample and confirmation of unfused boot at a module price of $30 or less at 40 units, cohort 1 uses the catalogue-only fallback, and OEM talks continue for spring.
4. **G3 (18 Dec):** choose between the Tapo donor (B1) and self-built printed mechanics (SG), on fit, reseal and homing.
5. **G4 (28 Dec):** integrated probes pass a 72-hour burn-in.
6. **G5 (10 Jan):** at least 9 of 10 cohort units stay online for 7 days with no ingress or data corruption before any scale-up to 30–40.

**If OEM sourcing fails, build the SG2002 self-build.** Use a LicheeRV Nano-W (or MaixCAM if Nano-W stock fails), a GC4653 and a 12 mm M12 lens. House it in a Tapo donor shell if G3 passes, otherwise in a printed pan–tilt and lean dome. Read the environmental sensors over SoC-direct I²C, and add a certified ESP32-C6 module (+$3.2) if the Sipeed radio's FCC ID cannot be confirmed. The ESP32-P4 is the second fallback. Every part is a catalogue item.

## What remains unknown, and the reproducible record

### Reproducible artifacts

All executed work is preserved in `/home/claude/artifacts/` and zipped as `/home/claude/artifacts/biophilia_oem_fwp_artifacts.zip` (137 files). The cost model's core path uses only the Python standard library; plots need matplotlib ≥ 3.7. Runs are deterministic for a given seed. Appendix D indexes the files and gives reproduction commands.

Three classes of input are not reproducible from scripts alone:

- raw HTML/JSON price snapshots, kept as untrusted data and parsed with `python3 -I`;
- prior-report mechanical and duct line items labelled PRIOR;
- judgement-based functional scores.

### Uncertainties that must be resolved before production quantities

The following must be resolved before buying production quantities:

- the current SG2002/LicheeRV price and stock;
- FCC IDs for the Sipeed and Luckfox W radios;
- ISP + NPU concurrency on the chosen sensor and board pair;
- Tapo head fit, FFC re-termination and IP65 reseal;
- cold starts of the fan and motors at −18 to −20 °C;
- microSD endurance under continuous crop logging;
- the duct's radiation error against the reference shield, and the camera plume at the chosen offset;
- acoustic masking from fan and motors;
- OEM quotes, SDK delivery and secure-boot state;
- HTS classification, via DDP quotes;
- the licences of the cvitek MMF/ISP and Rockchip rkaiq binaries;
- qualified legal review of residential audio and device distribution.

Lens holder type (M12 or glued) on the Tapo, MIS5001 and GC4653 modules is a smaller but early unknown.

### Self-audit against brief §4

| Cost reduction | §4 requirement at risk | Preserved? |
|---|---|---|
| Whole-camera reuse (A1/A2) | Local classification, native crops, multi-taxa | **No.** Classed as reduced-functionality |
| T41 indoor PTZ (A3) | Local classification | Unproven. Reduced-functionality |
| Fixed CT36 (C2) | Physical tracking | **No.** Reduced-functionality |
| Removing ESN-identical Env Core, secure element, RTC, supervisor | Temperature integrity, security | Yes, because canonical §14.2 makes these negotiable; fan defaults ON in hardware |
| SoC-direct I²C instead of an MCU | Logging continuity | Yes: 0.26% sample loss at five 45 s reboots per day |
| −10 °C Sunon fan default | Winter aspiration | **Conditional** on a cold-start test; −20 °C fan modelled as +$12 |
| Duct, arm, sensor ICs | ±0.1–0.2 °C target | Kept in full; validated in E6 |
| Lean $8 storage | Offline buffering | **At risk.** Lean scenario only |
| Lean: no Wi-Fi extender | Backend sync | Site-dependent. Lean only |
| Lean: generic glands | Outdoor reliability | Unverified. Hose test |
| Donor shell (B) | IP65, reliability | **At risk** until reseal passes; yield 0.85 |
| OEM microphone reuse | Independent acoustics | Conditional on raw PCM access (E7) |
| ESP32-P4 | Detection breadth, native crops | Partially: small detector, 1080p cap |
| 12 mm narrow lens | Near and small taxa | Trade-off: 4.3–10.1 m depth of field; 8 mm alternative |
| Privacy (audio, imagery) | Residential privacy | Unchanged: speech gate, consent, legal review |

**No default-model cost reduction removes a §4 function from a design labelled promising.** The known modelling biases pull in opposite directions:

- Yield applied to whole assembly lines is conservative by about $8–15 per device.
- Stale 2024 SG2002 prices are probably optimistic by $10–30.
- Every installed cost is a model, not a quote.

### Rejected alternatives and abandoned assumptions

Rejected hardware:

- Pico Zero + IMX415 for production;
- Wyze Pan v3 as the reference donor;
- T31-class cameras as full FWPs;
- T41 consumer PTZs and SigmaStar for custom inference;
- reCamera Gimbal on price;
- AmebaPro2 on toolkit access, held rather than rejected;
- Allwinner V861 on its missing toolchain and Wi-Fi;
- Milk-V while it is out of stock;
- the hybrid wide-cue/narrow-look optical architecture, which underperformed in the coverage model.

Assumptions to abandon:

- the Pico Zero + SC3336 pairing and the $29.99 IMX415 price;
- the belief that "an integrated $35 programmable motorized OEM camera exists";
- a 15% blended duty for China-direct cameras;
- the $63.12 remaining-hardware allocation as a complete list;
- a $4–5 fan where −20 °C operation is needed;
- the ESN-identical Env Core, ATECC608B and RTC on every FWP, superseded by canonical §14;
- the prior $230.28 as a normalised figure ($282 under this convention);
- the BMP390 as the pressure sensor.

### Sources that could not be accessed

The following were not read:

- **Marketplaces:** Alibaba product pages 1601047608396 and 1600446432102 (empty JavaScript renders); 1688 and Taobao (not retrievable); AliExpress item 3256808617137364 (HTTP 302).
- **Sourcing portals and distributors:** Made-in-China and Global Sources RV1106 listings (not reached); Mouser (bot wall); findchips (JavaScript-only); the LCSC search API (direct product pages worked).
- **Stores with price walls:** the Tapo store JSON (HTTP 403, so no multi-pack price); Wyze product JSON (404); Youyeetoo (currency-ambiguous JSON); OpenELAB, Arace, rees52, Newegg and some DigiKey tier tables (bot walls on 30 Nov); the Firefly store (connection failure).
- **FCC databases:** fccid.io, fcc.report, FCC EAS and TechInfoDepot (403 or bot challenges). No Luckfox, Sipeed or Realtek module grant was opened.
- **Primary regulatory texts:** ecfr.gov (LII used instead); KDB 996369 and 594280 (not fetched).
- **Code repositories:** the GitHub REST API (403 in this session; read by tree clone or raw fetch instead); oshwhub and gitee RV1106 vision modules (connection failures).
- **Vendor and Ingenic pages:** the ArmDesigner T41 brief PDF and CSDN T41 pages (client errors); ingenic.com.cn (not fetched); the Qualcomm Augentix page (JavaScript-only); the Ameba online-converter guide (login wall); Luckfox forum threads (403).
- **Papers and articles:** the Scientific Reports 2026 edge-SoC benchmark (Nature and PMC both failed); Newey et al. 2015 (CAPTCHA); the Medium Luckfox classification article (403); the DeFord et al. aspirated-shield paper (closed access).
- **Partially verified:** the Espressif PCN was read only through a summariser, though corroborated by CNX and Espressif advisory AR2026-004.

## Answers to the concluding questions

**What are the five most promising actual OEM products or suppliers?**

1. Sipeed LicheeRV Nano-W and MaixCAM (SG2002).
2. TP-Link Tapo C500, as baseline and as mechanical donor.
3. Luckfox Pico Max with MIS5001 (RV1106G3), via Waveshare.
4. Espressif/Waveshare ESP32-P4-WIFI6 on rev v3.x silicon.
5. Thinkcore's TC-RV1106 38-board, with Vencreat as the alternate. These two are the only integrated OEM camera-module leads, and both are quote-only.

**Can a sufficiently programmable motorized camera assembly realistically be obtained for $20–40?** Not as a purchasable product. The band buys either motors and an IP65 housing with no usable NPU, or a programmable NPU and sensor with no motors or housing. The cheapest combination (the B1 camera assembly) costs $65.28 pre-landing at 40 units. An OEM RV1106 38-board might reach $20–30, but it is unquoted and has no motors.

**What is the cheapest credible integrated camera architecture?** B1: a Tapo C500 donor shell and motors with a LicheeRV Nano-W, GC4653 and 12 mm M12 lens. It costs $211.13 installed at 40 units ($172.67 lean), and is credible only if the fit and reseal tests pass. The next-cheapest is the SG self-build at $233.58, whose mechanics are entirely catalogue parts.

**Is reusing commodity camera mechanics economically preferable to manufacturing our own?** On paper, yes, by about $22 per device at 40 units. A $33.99 US-retail shell displaces about $40 of self-built pan–tilt, dome, glands, IR and adapter, and it avoids China-direct duty. The advantage disappears below about 75% donor yield, and it is unproven until experiments E4 and E9.

**Can the remaining non-camera hardware cost be reduced from approximately $63 to $45 or below?** Only conditionally. About $41 is reachable if the OEM provides usable flash, microphone, IR and a listed supply, with no extender and no separate interface box. Itemised against real architectures at current prices, the remaining hardware is $78–98 by default and $54–71 lean. Storage is the largest single swing. The roughly $22–31 science core cannot be cut without losing temperature integrity.

**Is $100 per fully functional FWP realistically achievable?** No. Even the lean Tapo-as-is device, which is not fully functional, costs $117.95. At $100, the corrected back-solve leaves only $15–18 for the camera assembly.

**Is $125 realistically achievable?** Not with any hardware found. The lean back-solve allows about $37 for a US-retail integrated assembly, or $20–22 China-direct. The cheapest programmable motorized combination costs $63–65 before landing. Reaching $125 would need a quoted OEM motorized programmable module at $20 or less DDP, plus every lean cost-down validated.

**What is the best fallback under $150, if any?** No full-function design reaches $150 under default assumptions or in any Monte Carlo draw. Below $150, only reduced-functionality options exist: the Tapo C500 as-is with a sidecar ($149 default, $118 lean) and the lean fixed CT36L ($149). With full function, the best credible fallback is B1 or the SG2002 self-build at about $173–234 depending on lean measures. That is $20–60 above the provisional $150 target, with $170–190 the realistic expectation for a lean SG2002 device.

**Which supplier inquiries should we send immediately?** Thinkcore, Vencreat, Sipeed, Luckfox/Waveshare (FCC ID and #544), Firefly (CT36B), and one Shenzhen PTZ-housing ODM via Alibaba or 1688. All should ask for DDP New Jersey quotes with HTS codes.

**Which specific physical samples should we purchase?**

- **P1:** one MaixCAM, two LicheeRV Nano-W, two GC4653, one Pico Max, one MIS5001, four 12 mm M12 lenses, one CIL123, one CLA216 and three high-endurance cards.
- **P2:** two Tapo C500s, one ESP32-P4-WIFI6 and one OV5647 IR-cut module.
- **P3:** environmental ICs, fans (Sunon and San Ace), C3 modules, IP65 boxes, a JLCPCB prototype order and duct materials.
- **P4:** a stepper set, the Adafruit bench rig and flashing tools.

Total: about $971 including estimated shipping, plus the $2,152 reference kit. Do not buy the Pico Zero + IMX415.

**What uncertainties must be resolved before buying production quantities?** The twelve listed in the uncertainties section. Above all: SG2002 price and stock, radio grants, ISP + NPU concurrency, donor fit and reseal, cold start, storage endurance, and duct accuracy.

**What architecture should we pursue if OEM sourcing is unsuccessful?** The SG2002 self-build: B1 in a Tapo donor shell if the reseal passes, otherwise SG with printed mechanics, with ESP32-P4 as the second fallback. All are catalogue parts, with no supplier relationship required.

**Which previous architectural assumptions should be abandoned?** Those listed under rejected alternatives: above all, the Pico Zero + SC3336 pairing, the existence of a $35 programmable motorized OEM camera, 15% blended duty on China-direct cameras, the completeness of the $63.12 allocation, and the $230.28 baseline as a comparable figure.

## Conclusion

The GPT investigation was right that industrial integration is the lever, and wrong about where that integration can be bought. Mass-market PTZ makers have integrated motors, optics, sealing, power and radios at subsidy prices. They did it around SoCs whose NPUs are either absent or locked behind NDAs, while the vendors with open NPU toolchains sell bare boards. The economically rational move is therefore surgical, not wholesale: buy the integration that is cheap and commoditised (a US-retail IP65 pan–tilt shell with a certified adapter) and pair it with a $23 programmable board and a $3 lens. That single combination outperforms both the predecessor's custom build and every OEM lead that could be priced.

What the investigation changes most is the target, not the design. Once storage, enclosure, landing costs and an uncompromised temperature core are counted honestly, the floor for a fully functional, locally intelligent, physically tracking FWP at 40 units sits near **$170–190**, not $100–125. The way to break through that floor runs through quotes and physical tests, not further SoC hunting: an OEM motorized module at $20 or less DDP, a donor reseal that passes a hose test, and a −10 °C fan that starts at −20 °C. Each of these can be confirmed or killed within three weeks for under $1,000 in samples. If sub-$150 full function matters more than January, the spring OEM negotiation is where it can be won.

---

## Appendix A — Ready-to-send OEM inquiry template

Source: `/home/claude/artifacts/cost_model/oem_inquiry_templates.md`, drafted 30 Nov 2026. **Nothing has been sent.** Send from a project or school address; some vendors, including Realtek's offline toolkit team, ask for an organisational email. Attach a one-page project sheet with a block diagram, quantities and non-commercial status. Ask for written answers and keep every reply as compliance evidence. Replace the `[ ]` fields before sending.

### A.1 Generic inquiry (all suppliers)

**Subject:** Sample + quotation request: programmable AI camera module, 10 / 40 / 100 / 1,000 units (environmental research network, New Jersey, USA)

Hello [name / sales team],

We are Biophilia, a student-led environmental-monitoring project in New Jersey, USA. We are building 10 units in January 2027, then 30–40, and possibly 100+ later. Each unit is an outdoor wildlife-observation camera. It runs **our own** neural-network models locally and offline, controls a pan–tilt mechanism, records audio for wildlife-sound classification, and reads external I²C environmental sensors.

We are interested in **[product / model, link]**. Please answer the points below. "Unknown" or "not available" is a useful answer.

**1. Hardware configuration**

a) Exact SoC part number and revision (e.g. RV1106G2/G3/RV1106B, SG2002, T41NQ). RAM size and type. Flash type and size (SPI NOR/NAND, eMMC). microSD slot (yes/no).

b) Image sensor part number, and whether its ISP tuning (IQ) file is included. Lens mount (M12/S-mount?), focal length and FOV. Are **narrow-field lenses (8, 12 or 16 mm)** and IR-corrected lenses available? IR-cut filter, and how it is driven.

c) Microphone: analog or digital, count, and whether the **raw PCM audio stream** is accessible.

d) Wi-Fi/BT module part number. **FCC ID of the module or complete device**, antenna type and gain, and the grant's integration conditions.

e) Available interfaces, with pinout and connector part numbers: GPIO, UART, I²C, SPI, PWM, I²S, USB, Ethernet. How many free GPIO/PWM can drive **two stepper-motor drivers**?

f) Input voltage, typical and peak power, operating-temperature range, dimensions and a mechanical drawing.

**2. Software and inference**

g) Can we **build and flash our own firmware** (Linux kernel + rootfs) and **deploy our own neural-network models** (ONNX → vendor NPU format) without your involvement? Which SDK/toolchain and version (e.g. RKNN-Toolkit2, TPU-MLIR, Magik, ESP-DL)? Which NN operators are supported?

h) Access to the **camera ISP** (V4L2/MPI): full-resolution frames, hardware **crop/scale of a region at native resolution**, exposure and IR-cut control, and simultaneous NPU inference while the ISP streams.

i) Does the default firmware **depend on a cloud/P2P service**? Can the device run **fully offline**, with local storage and our own server?

j) **Firmware recovery**: MaskROM/USB/UART/SD recovery path. Is **secure boot or OTP fused** on shipped units? Can you ship unfused units, or provide signing keys?

k) Secure-update mechanism (A/B partitions, signed images).

l) **SDK documentation and licence**: may we redistribute firmware images containing your binaries (ISP, MPI, NPU runtime) to our own 30–40 devices? Is an NDA required? Is there any SDK or licence fee?

**3. Motorisation and enclosure**

m) Do you offer this board in a **motorized pan–tilt outdoor housing** (IP65 or better), or an empty pan–tilt housing with motors? Motor type, gear ratio, homing method, and the operating temperature of the motors and lubricant.

**4. Commercial**

n) Unit price for **module only** and for the **complete assembly** (housing, lens, power supply) at **1, 5, 10, 30, 40, 100 and 1,000** pcs.

o) MOQ, **sample availability and sample price**, lead time, Incoterms. Please quote **DDP New Jersey** if possible, with the HTS code you use. Shipping options, customisation or NRE charges, warranty and replacement terms.

p) Engineering support available to a student team (English documentation, response channel).

We will **not** use a cloud service and **not** resell the devices. Units are hosted by volunteers for ecological research. If you have an education or research sponsorship programme, please tell us. We will not assume one exists.

Thank you,
[Name], Biophilia project — [school / email / phone] — [project URL]

### A.2 Manufacturer-specific follow-up questions

**Vencreat (sales@vencreat.com), RV1106 integrated 5 MP 38-board.**

1. Your page lists "Onboard 256 MB". Is that RV1106G3, or RV1106B? Your CM38-RV1126B table lists the RV1106 as "4M ISP, 3M@30 encode". Which is correct for this module?
2. What is the sensor part number (SC530AI? SC5336? GC5603?) and lens mount? Is a zoom or narrow-FOV lens available, given that "wide/zoom" is offered?
3. Will you supply the RV1106 IPC SDK in source form (kernel, rkaiq IQ file, RGA, librknnmrt, build system)? Under what licence or NDA?
4. Can the default P2P/GB28181 cloud stack be removed so that the device runs fully offline?
5. Your CM38-RV1126B page mentions "pan-tilt/PTZ linkage". Do you have a motor-driver expansion board or PTZ housing for the RV1106 module?
6. Please send the "spec sheets (Word/PDF)" your page offers.

**Thinkcore / 思核科技 (developer@thinkcore.cn), TC-RV1106 38-board (SC530AI).**

1. The EN page says "1Gb–2Gb DDR3L" and the CN page says "128M DDR". Can you supply a G3 (256 MB) build, and at what price difference?
2. Is the SC530AI IQ file included for rkaiq? Is the lens M12, and which focal lengths are available?
3. Is the 38-board SDK the same "completely open source" buildroot SDK as your TP-RV1106 development board? Is it compatible with RKNN-Toolkit2 v2.x?
4. For the analog mic and RTC: is a backup-battery input available for the RTC?
5. Do you have the Rockchip AOV-style motor-driver or light-board expansion for this module?
6. What are the Wi-Fi module part number and FCC ID? Is an Ethernet-only variant available?
7. Please give Taobao/Alibaba listing IDs for small sample orders.

**Firefly / T-Chip (global@t-firefly.com), CT36L / CT36B.**

1. What is the current price of the CT36L and CT36B at 1, 10 and 40 units? Is the CT36B Wi-Fi module FCC-certified, and what is its FCC ID?
2. Is the SC3336 lens replaceable (M12)? Can you supply a 6, 8 or 12 mm lens variant?
3. Are UART, I²C, GPIO or USB accessible inside the housing for an external microphone and sensor cable? Is there any audio input?
4. Is the Buildroot/Debian SDK source available, and which RKNN runtime version does it use? Is secure boot off?

**Luckfox / Waveshare, Pico Max / Ultra W / Core1106 / Pico Zero.**

1. What is the FCC ID or modular grant for the Wi-Fi radio on the Pico Ultra W, Pico Zero and Core1106 (xx12/xx14)? If none exists, please say so.
2. Is the rknn-toolkit2 issue #544 failure ("failed to submit" while the ISP streams) known? Does it occur on the Pico Max + MIS5001 (2-lane)? Is there an offline-ISP or CMA fix?
3. Does the MIS5001 module use an M12 holder? Is an IMX415 variant with an M12 holder or narrower lens available?
4. What are the quantity prices for the Pico Max and Core11060408 at 40 and 100? Is a 40-unit discount available beyond the web tiers?
5. Which sensors are supported on the Core1106 4-lane CSI?

**Sipeed, LicheeRV Nano-W, MaixCAM, MaixCAM-Pro.**

1. What are the current price and stock for the LicheeRV Nano-W + GC4653 at 10, 40 and 100? Do you expect price changes from the 2026–27 memory shortage?
2. What are the Wi-Fi module part number and FCC ID?
3. Is the production NPU guaranteed at 1 TOPS? CNX reported beta boards as stable only at 0.5 T.
4. What is the GC4653 lens mount (M12?), and which focal lengths are available? What does the OS04A10 module cost?
5. What is the operating-temperature range of the board and module?
6. Under what licence are the bundled cvitek MMF/ISP binaries supplied? Is an ISP tuning tool available?
7. Is there any PWM-servo or stepper pan–tilt reference design?

**Milk-V / Arace, Duo S and Duo Module 01.**

1. When will the Duo S (8 GB eMMC + Wi-Fi) and Duo Module 01 (Wi-Fi) be restocked, and at what 2026 price for 10, 40 and 100 units?
2. Which sensors are supported on each Duo S CSI connector? Is the NPU rated 0.5 or 1 TOPS?
3. What are the Wi-Fi/BT chip and FCC ID?

**Seeed Studio, reCamera 2002w / Gimbal.**

1. Is there an education or nonprofit price for the reCamera core board 2002w and the Gimbal at 10 and 40 units?
2. Is a lower-cost stepper pan–tilt option available instead of CAN BLDC? What is the IP rating of the gimbal?
3. What are the Wi-Fi module and FCC ID? Under what licence are the SG2002 MMF/ISP libraries in reCamera OS supplied?

**Realtek AmebaPro2 (AmebaAIoT@realtek.com), AMB82-mini / RTL8735BDM.**

1. Will you grant offline Acuity toolkit access to a student research project without a company email? Under what licence?
2. Which operators does the VIP8000NANONI support? Can it run NanoDet-Plus and MobileNetV4-Conv-S? What is the measured YOLOv7-tiny latency?
3. Which sensor and lens does the AMB82-mini use, and does it have an onboard mic? What is the RTL8735BDM FCC ID?
4. What are the prices at 40 and 1,000 units? Do RTL8735B PTZ reference designs exist?

**Ingenic authorised distributor (e.g. ArmDesigner IdeaT41), T41 / T32.**

1. Can a student project obtain the T41 ISVP-SDK and the Magik TransformKit (ONNX → Venus)? Under what licence and fee? Is redistribution of libvenus on our own devices permitted?
2. Are musl/uClibc builds of the nna2 libvenus available? What is the operator list?
3. What is the measured Venus latency for YOLOv5s or a MobileNet on the T41NQ? What is the T32NQ NPU specification?
4. What is the secure-boot/OTP policy per variant? What does the IdeaT41 cost at 1 and 10 units?

**Tuya-ecosystem / Shenzhen PTZ housing ODM (Alibaba / 1688 / Made-in-China contact).**

1. Do you sell an empty outdoor mini-PTZ housing (IP65/66) with pan and tilt steppers, gearbox, slip ring or FFC, IR LED board and window, without the camera mainboard? What are the price at 10, 40, 100 and 1,000 units and the MOQ?
2. What is the internal board-mount space (38×38 mm? 50×50 mm?), the lens-window position and the motor connector pinout? What are the motor model, gear ratio, homing method and steps per revolution?
3. What are the rated operating temperatures of the motors and grease? Is the seal screw + gasket (preferred) or ultrasonic weld?
4. Can you supply the same housing with our mainboard installed (an RV1106 or SG2002 38-board from a named supplier) as an OEM assembly? What are the NRE and tooling charges?
5. Do you ship DDP to New Jersey? Which HTS code do you declare for a camera housing without electronics?

## Appendix B — Minimal prioritised prototype shopping list

Source: `/home/claude/artifacts/cost_model/outputs/prototype_shopping_list.csv` (generated by `shopping_list.py`). "Landed" includes estimated duty and 6.625% NJ tax. Labels follow the evidence key.

| Pri | Qty | Item | Unit $ | Landed $ | Label |
|---|---|---|---|---|---|
| P1 | 1 | Sipeed MaixCAM (SG2002, GC4653, Wi-Fi 6, mic), Amazon | 39.99 | 42.64 | I |
| P1 | 2 | Sipeed LicheeRV Nano-W (SG2002, 256 MB, Wi-Fi 6, mic) | 13.90 | 40.76 | I |
| P1 | 2 | GC4653 4 MP MIPI camera | 8.90 | 26.10 | I |
| P1 | 1 | Luckfox Pico Max (RV1106G3, 256 MB, SPI NAND, Ethernet) | 37.99 | 55.70 | V |
| P1 | 1 | Luckfox MIS5001 5 MP camera | 11.99 | 17.58 | V |
| P1 | 4 | 12 mm M12 IR board lens, F2.0, 26.2° H (Weesee) | 3.36 | 19.70 | V |
| P1 | 1 | Commonlands CIL123 12.5 mm IR-corrected lens | 29.00 | 30.92 | V |
| P1 | 1 | Commonlands CLA216 M12 IR-cut switcher | 12.00 | 12.79 | V |
| P1 | 3 | SanDisk High Endurance 32 GB microSD | 24.98 | 79.90 | V |
| P2 | 2 | TP-Link Tapo C500 (one intact, one donor) | 33.99 | 72.48 | V |
| P2 | 1 | Waveshare ESP32-P4-WIFI6 (P4NRW32X v3.x + C6) | 13.99 | 20.51 | V |
| P2 | 1 | Waveshare RPi IR-CUT camera OV5647 5 MP | 25.99 | 38.10 | V |
| P3 | 6 | Sensirion SHT45-AD1F-R2 | 6.51 | 41.65 | V |
| P3 | 5 | Bosch BMP581 (DigiKey) | 3.07 | 16.37 | V\* |
| P3 | 5 | Vishay VEML7700-TT | 1.53 | 8.16 | V |
| P3 | 3 | Sunon MF40100V1 40 mm 5 V tach fan (−10 °C) | 6.74 | 21.56 | V |
| P3 | 1 | San Ace 9GA0405P6F001 40 mm fan (−20 °C) | 20.85 | 22.23 | V |
| P3 | 3 | ESP32-C3-MINI-1-H4 (Strategy A sidecar) | 3.10 | 10.65 | V |
| P3 | 2 | LeMotech IP65 ABS box 158×90×60 mm | 6.99 | 14.91 | I |
| P3 | 1 | JLCPCB prototype order: SHT45 tip, light tab, interface, donor adapter | 70.00 | 100.76 | E |
| P3 | 1 | Duct materials: PVC 1¼" and 2", foil tape, mesh, ASA filament | 45.00 | 47.98 | E |
| P4 | 1 | 4× 28BYJ-48 + ULN2003 boards (self-built pan–tilt fallback) | 10.00 | 14.66 | E |
| P4 | 1 | Adafruit 1967 mini pan–tilt kit (bench rig only) | 18.95 | 20.21 | V |
| P4 | 1 | USB-UART ×3, CH341A + SOIC-8 clip, USB-C/OTG cables | 30.00 | 31.99 | E |

| Priority | Landed subtotal |
|---|---|
| P1 | $326.09 |
| P2 | $131.10 |
| P3 | $284.26 |
| P4 | $66.85 |
| **Sample hardware** | **$808.31** |
| Estimated shipping and brokerage | +$163 |
| **Total** | **≈ $971.31** |

Separate budgets:

- **Reference instrumentation:** $2,152.10 + $142.58 tax. It comprises the PT100 reference, Apogee TS-110-SS, SP-510 pyranometer, two SHT85s, the calibration kit, the duct bench rig, a measurement mic, a sound-level meter, a power meter and PSU, a near-field probe with RTL-SDR, and freezer access.
- **OEM samples** (Thinkcore/Vencreat 38-board ×2): QN, placeholder $150–300 including DHL.

Waveshare and Sipeed checkout shipping and tariff charges were not observed.

## Appendix C — Physical experiment programme and go/no-go gates

Source: `/home/claude/artifacts/cost_model/experiment_programme.md`. Dates are proposed milestones. Delivery assumptions [E]:

| Source | Assumed delivery |
|---|---|
| US stock | 2–5 days |
| China | 7–14 days |
| JLCPCB | About 10 days |
| OEM samples | Unknown |

| Gate | Date | Go if | No-go → |
|---|---|---|---|
| G0 Orders and inquiries out | Wed 2 Dec | P1–P3 ordered; inquiries sent | — |
| G1 Compute platform | Fri 11 Dec | E1 + E2 pass on ≥1 platform: custom detector, classifier and audio running concurrently, ≥20% RAM headroom, no NPU submit failures over 2 h | SG2002 fails, RV1106 passes → RV1106. Both fail → ESP32-P4 with ESPDet-Pico. All fail → no January FWP with local classification; deploy environmental + acoustic units only |
| G2 OEM sourcing | Tue 15 Dec | Written quote, SDK sample and unfused-boot confirmation from Thinkcore, Vencreat or Firefly, at ≤ $30 module price @40 | Stop waiting on OEMs for January; cohort 1 uses the fallback; OEM talks continue for spring |
| G3 Mechanics and housing | Fri 18 Dec | E4 + E9a: Tapo donor head accepts the board, reseals (hose test), motors home repeatably | Printed pan–tilt in a lean dome (SG/P4) |
| G4 Integrated prototype | Mon 28 Dec | 2–4 complete probes pass E5–E8 and a 72 h burn-in | Fix and re-test; cohort shrinks to what passed |
| G5 Cohort-1 field gate | Sun 10 Jan | 10 units installed; ≥9/10 online for 7 days; no ingress or data corruption | No scale-up to 30–40; report the smaller network honestly |

| Exp. | Dates | Equipment / cost | Procedure (summary) | Acceptance | Failure | Decides |
|---|---|---|---|---|---|---|
| E1 Firmware access, custom models, recovery | 3–9 Dec | MaixCAM, Nano-W, Pico Max, P4, Tapo #1, UART, CH341A; in P1/P2 | Build SDKs; flash own images; deploy predecessor NanoDet-Plus/MobileNetV4 via TPU-MLIR, RKNN, ESP-DL; brick and recover 3×; thingino on Tapo, log hardware revision | Output cosine ≥0.99 (MobileNetV4) / ≥0.94 (NanoDet) vs simulator; recovery 3/3 in <15 min with no proprietary tools; Tapo install reproducible, motors and mic work | Blob licence forbids redistribution; secure boot blocks images; vendor needed for recovery; unsupported Tapo revision | Which SoCs stay in G1; Strategy A usable as baseline |
| E2 Concurrent AI workload | 5–11 Dec | E1 boards, 1,000-frame replay, power meter; $0 | 2 h of brief workload with every NPU return code checked; latency, drops, overruns, RAM, temperature, power | 0 submit failures; ≤1% dropped frames; 0 audio overruns; ≥20% RAM headroom; first label ≤0.5 s; SoC ≤85 °C at 25 °C ambient in housing | Any submit failure under streaming; audio gaps; throttling | G1; whether IMX415/Pico Zero is dropped permanently |
| E3 Camera and optics | 8–14 Dec | M12 lenses, CIL123, CLA216, sensor modules, targets at 2–15 m, IR board; in P1 | Fit lenses, focus at 6 m, measure px on target, MTF50, shading, day/850 nm focus shift, classifier on native crops | ≥64 px on 12 cm at ≥8 m; corner illumination ≥60% after LSC; IR shift correctable or CIL123 adopted | Holder not M12; uncorrectable shading; IR shift > depth of field | 8 vs 12 mm; whether the IR-corrected lens (+$26) enters the BOM; P4 1080p acceptability |
| E4 Motors, tracking, donor fit | 7–18 Dec | Tapo #2, ULN2003, Nano-W/Pico Max, Adafruit rig, laser, printed adapter; in P2/P4 | Teardown and record; fit board and sensor; drive stock steppers; 1,000 random moves with re-homing; close tracking loop | Fit without cutting ribs; repeatability ≤0.5° (2σ); homing 100/100; tracks 0.5 m/s at 5 m | No fit; FFC cannot be re-terminated; backlash >2°; homing damages stop | G3: donor (B1/B2) vs self-built (SG/P4), the ~$22 question |
| E5 Environmental interfaces | 9–18 Dec | JLC PCBs, sensors, 1–3 m cable, C3 sidecar, logic analyser; in P3 | SoC-direct I²C at 0.5–3 m; sidecar over Wi-Fi; tach/PWM; 100 SoC reboots | I²C error rate <10⁻⁴ at ≤2 m; fan never stops during reboot or OTA; gap ≤1 reboot, flagged; sidecar survives camera outage | I²C errors at deployed length; fan drops on reboot | S0 vs S1 vs S3; cable-length limit |
| E6 Shielding and aspiration | 9–23 Dec, then spring | PT100, TS-110-SS, SP-510, lamp rig, 3 ducts, both fans, mesh; shared + P3 | Predecessor duct bench at 300–950 W/m² with mesh; duct at 0.3/0.5/1 m from a powered vs unpowered camera; dry-block calibration of every tip | Residual mean ≤0.05 K, max ≤0.10 K at 950 W/m²; camera-on minus camera-off ≤0.02 K; tips within 0.025 K/point | Radiation error over budget; plume measurable at 0.5 m | Duct design, arm length; winter results provisional until high-sun validation |
| E7 Acoustic interference | 14–20 Dec | UMIK-1-class mic, SLM, playback speaker, housings; shared | Calls at 5/10/20 m-equivalent SPL with fan, motors, rain and wind; run classifier | Recall drop with fan ≤5 points; motor windows flagged 100%; fan ≤30 dBA at 1 m | Fan audible at 0.5 m; OEM audio path over-processed | Fan model and placement; OEM mic vs +$1.5 mic |
| E8 Power | 10–18 Dec | Power meter, PSU; shared | Idle, workload, IR, slew, fan; 24 h profile | Average ≤4 W; peak ≤8 W with interlock; ≥50% adapter margin (Tapo 9 V/0.85 A checked with fan/sidecar) | OEM adapter overloaded | Adapter line |
| E9 Cold and endurance | 9a 14–18 Dec; 9b 21–28 Dec; field from 4 Jan | Freezer −18/−20 °C, thermocouple, hose, prototypes; shared | 12 h soak, then 50 pan sweeps, 20 fan cold starts, Wi-Fi reconnect, 20 power cycles; 72 h burn-in with power cuts; hose test; condensation cycle | 50/50 sweeps; 20/20 fan starts; 20/20 boots; no ingress or fogging; no filesystem corruption after 20 hard cuts | Sunon fails cold start → San Ace in BOM (+$10.3); any ingress → no reseal-based Strategy B | Fan line; G3/G4; storage and filesystem choice |
| E10 Manufacturing effort | 21–28 Dec | Build 4 probes with jigs; parts already bought | Time every step; count rework; record yield | ≤5.5 h/device incl. calibration and install; first-pass yield ≥85% | >8 h/device or yield <70% | Labour plan; whether donor labour cancels its ~$22 saving |
| E11 Compliance evidence | 7 Dec – 8 Jan | Near-field probe, SDR; shared | Log regulatory domain and Tx power before/after thingino; pre-scan composite; collect FCC IDs and grant conditions; draft consent and speech-gate policy; seek qualified review | Documented grant for every radio; no obvious spurs from fan/stepper cabling | Radio with no grant → certified C6 or Ethernet | Radio BOM; whether a paid lab pre-scan (~$1–2.5k E, QN) is needed before 30–40 units |

## Appendix D — Artifact index and reproduction

| Path | Contents |
|---|---|
| `/home/claude/artifacts/biophilia_oem_fwp_artifacts.zip` | Complete tree (137 files) |
| `cost_model/price_db.py`, `outputs/price_db.csv` | Evidence-labelled price database (tiers, duty category, vendor, label, URL, date) |
| `cost_model/fwp_cost_model.py` | Normalised model: 12 architectures × 10/40/100/1,000 units; GPT back-solve reproduction and correction; tornado; Monte Carlo; Pareto; plots |
| `cost_model/outputs/cost_layers_by_arch_qty.csv`, `bom_lines_at_40.csv`, `summary_at_40.csv`, `fleet_project_budget.csv`, `shared_reference_equipment.csv` | Cost layers, every BOM line with label and URL, summaries, project cash |
| `cost_model/outputs/backsolve_gpt_reproduction.csv`, `backsolve_corrected.csv` | Back-solve reproduction and correction |
| `cost_model/outputs/tornado_at_40.csv/.png`, `montecarlo_at_40.csv/.png`, `pareto_at_40.csv`, `pareto_cost_vs_function.png`, `installed_cost_by_arch.png`, `backsolve_camera_ceiling.png`, `requirement_scores.csv` | Sensitivity, uncertainty, Pareto and plots |
| `cost_model/shopping_list.py`, `outputs/prototype_shopping_list.csv/.txt`, `reference_instrumentation.csv` | Shopping list |
| `cost_model/supplier_shortlist.md/.csv`, `oem_inquiry_templates.md`, `experiment_programme.md`, `README.md`, `requirements.txt` | Procurement and validation documents |
| `cost_model/raw_price_checks/` | Raw HTML/JSON snapshots of the 30 Nov price lookups |
| `optics_workload/optics_calc.py`, `selftest_pcatch.py`, `outputs/optics/*` | Pixels on target, ranges, FOV matrix, image circles, depth of field, diffraction, motion blur, scan revisit, coverage model; self-test PASS (max diff 0.001) |
| `optics_workload/workload_budget.py`, `outputs/workload/*` | Latency inputs (labelled), utilisation, ESP32-P4 sweep, memory and power budgets |
| `optics_workload/sources/` | Raw esp-dl README snapshots behind every P4 latency |
| `environmental_peripheral/lcsc_prices.py`, `raw/lcsc/`, `raw/*.csv` | LCSC price extractor, cached pages, DigiKey/retail price transcriptions |
| `environmental_peripheral/peripheral_budget.py`, `peripheral_budget_output.txt` | Tier prices, $63.12 → $41.33 challenge, plume and wake model, fan noise, I²C rise time, interface options, duty sensitivity, storage sizing |

To reproduce the cost model:

```bash
cd /home/claude/artifacts/cost_model
python3 fwp_cost_model.py              # writes outputs/*.csv, *.png, cost_model_report.txt (~6 s)
python3 fwp_cost_model.py --no-plots   # standard-library-only path
python3 shopping_list.py
```

To reproduce the optics and workload calculations:

```bash
cd /home/claude/artifacts/optics_workload
python3 -I optics_calc.py && python3 -I selftest_pcatch.py && python3 -I workload_budget.py
```

To reproduce the peripheral budget:

```bash
cd /home/claude/artifacts/environmental_peripheral
python3 -I peripheral_budget.py
```

The scripts were tested on Python 3.13; Python 3.9+ is required for the cost model and 3.8+ for the optics scripts. The cost model's Monte Carlo is seeded (20261130), and the optics self-test is seeded (1).
