# Win on probe data, not on backbones

**Biophilia cannot out-pretrain BioCLIP 2.5, and it does not need to: what it can build by January 2027 is a probe whose recognition accuracy comes from its own site-held-out data, permissive teachers and correlation-aware evidence fusion, running on a $43 Linux camera module through operators that survive INT8.** BioCLIP 2.5 Huge (MIT licence, 61.3 % mean zero-shot top-1 across ten species tasks) is the right backend teacher, and a "we beat BioCLIP" claim is defensible only as a *system* result on Full Wildlife Probe (FWP) data, compared against BioCLIP 2.5 both zero-shot and fine-tuned on the same data; a competing foundation model would cost roughly $33k–130k of GPU time alone [CALC]. On the device, sandbox conversions (x86 INT8 simulators, no board attached) agree across three toolchains that ReLU-only convolutional models (MobileNetV4-Conv-S and EfficientNet-Lite0 classifiers, the NanoDet-Plus detector, a conv spectrogram student) keep simulator cosine 0.978–0.9998 against float, while MobileNetV3, RepViT, PicoDet and YOLOX-nano fall to 0.37–0.66 under default quantization [SANDBOX-SIM]. Two November 2026 licence changes, BirdNET+ V3.0 weights under Apache-2.0 (verified on Zenodo) and Perch 2.0 under Apache-2.0 on its mirrors, make a permissive two-teacher distillation into an on-device regional audio student legal for the incentive system. On hardware, one consolidated cost assembly prices the complete installed probe at **$230** for the January-feasible build (a Luckfox Pico Zero socketed on a two-layer carrier with the ESN's own Env Core board as a mezzanine), **$201** for its unverified lean variant and **$236–242** for system-on-module (SoM) and fully custom boards [CALC, 35 % duty, 40 units], because a verified Core1106 SoM at $44.31 costs more than the complete dev board. **$200 is reachable only near 100 units, and $150, $125, $100, $75 and $50 are not reachable under the measurement and autonomy requirements**, since the non-compute floor alone is $122–151 per probe. The recommended direction is to build the two-layer carrier with the Env Core mezzanine and a passive SHT45 tip for the January fleet, pilot an FCC-clean Core1106 mainboard on the 10–12 research units, and spend the scientific effort on a preregistered, leakage-controlled FWP benchmark rather than on new backbones or a fully custom SoC.

**Evidence labels used throughout**

| Tag | Meaning |
|---|---|
| **[MEAS]** | Measured result in a cited source (device-reported by a vendor or third party) |
| **[SPEC]** | Manufacturer specification or documentation |
| **[V 29 Nov]** | Price read on the vendor page on 28–29 November 2026 |
| **V\*** | Verified price, but stock 0/low, tier basis ambiguous (LCSC "starting price") or shipping not shown |
| **[E]** | Estimated price or engineering estimate |
| **[CALC]** | Our calculation (cost assembly, budgets, sample sizes) |
| **[SIM]** | Synthetic simulation: mechanisms and orders of magnitude, not field performance |
| **[SANDBOX-SIM]** | x86 toolchain INT8-simulator result, compared with float ONNX: quantization error, never on-device accuracy or latency |
| **[EST]** | Roofline or scaling estimate, not measured |
| **[ASSUMP] / [HYP]** | Assumption / untested hypothesis |
| **[HYP-SPONSOR]** | Sponsorship scenario that no published programme offers |

Every [CALC], [SIM], [SANDBOX-SIM] and [EST] number comes from the accompanying code package (§24). Nothing here is legal advice.

| Deliverable | Section | Deliverable | Section |
|---|---|---|---|
| 1 Executive synthesis | §1 | 13 Block diagrams, supporting circuitry, configurations | §13 |
| 2 Visual and acoustic state of the art, licences | §2 | 14 Microphone and environmental sensing | §14 |
| 3 Feasibility of outperforming BioCLIP 2.5 | §3 | 15 PCB manufacturing and sponsorship | §15 |
| 4 Backend architectures and training | §4 | 16 Cost models at 1–1,000 | §16 |
| 5 Embedded models and compression | §5 | 17 Pareto and price-point routes | §17 |
| 6 Acoustic teacher–student | §6 | 18 Compute and training budgets | §18 |
| 7 Multi-frame and multimodal fusion | §7 | 19 Benchmark programme | §19 |
| 8 Datasets, annotation, licensing | §8 | 20 Original contributions | §20 |
| 9 Hardware–AI co-optimization (sandbox) | §9 | 21 Prototype and implementation priorities | §21 |
| 10 Candidate platforms | §10 | 22 Pathway to 30–40 FWPs | §22 |
| 11 PCB architectures A/B/C | §11 | 23 Uncertainties, rejected options, procurement risks, self-audit | §23 |
| 12 SoM vs custom, FCC | §12 | 24 Reproducible artifacts | §24 |

## 1. Executive synthesis: three decisions carry most of the accuracy and most of the cost

The joint optimization has a clear structure once the evidence is assembled. **Recognition accuracy** depends mostly on in-domain labelled data, priors, track fusion and calibration, and much less on architecture. Per-site adaptation beats zero-shot BioCLIP 2 on 474 of 546 camera traps when done right, but naive fine-tuning loses to it on about 40 % ([Jeon et al., arXiv 2603.20509](https://arxiv.org/html/2603.20509v1)). **Computational overhead** on the probe depends on operator compatibility, not MACs. **Device cost** depends on a non-compute floor of environmental core, duct, enclosure, power and mounting that no compute choice can remove. The table below states each decision this report takes.

| Decision | Choice | Why (key evidence) |
|---|---|---|
| Backend teacher | BioCLIP 2.5-H (MIT) + BioCLIP 2-L + DINOv2-L (Apache) ensemble; kNN over verified FWP crops | Best zero-shot and frozen-feature biology results; DINOv2 retrieval most shift-robust (§2–§4) |
| Claim to pursue | System beats BioCLIP 2.5 zero-shot *and* fine-tuned on site/time-held-out FWP tracks | Backbone-vs-backbone wins unlikely; FWP-domain wins likely (§3) |
| Edge vision models | NanoDet-Plus-m detector; MobileNetV4-Conv-S (primary) or EfficientNet-Lite0 classifier; INT8 per-channel, probe-crop calibration | Only conv/ReLU graphs were robust in all three simulators (§5, §9) |
| Edge audio | ~1–2 M-param ReLU CNN on CPU-computed PCEN mel, distilled from Perch 2.0 + BirdNET+ V3.0.1 | Teachers need 236–409 MB; student costs ~1.5–6 ms per window on the NPU [EST] (§6) |
| Fusion | Quality-weighted log pooling with effective sample size; association-mixture audio term; tempered, floored priors | Naive product: ECE 0.24 and 22 % wrong "≥95 %" calls [SIM] (§7) |
| Compute module | RV1106G3, 256 MB (Pico Zero now; Core1106 later) | Best-documented dual-stream ISP pipeline; open RKNN toolchain (§10) |
| PCB level for January | A: 2-layer carrier, Pico Zero socketed, Env Core mezzanine | SoM saves nothing at 40 ($242 vs $230) and adds risk (§11, §16) |
| Supervisor / ESN subset | The ESN's own Env Core PCBA as mezzanine; passive SHT45 tip and VEML7700 head on cables | Hardware-level identity for +$1–3 (§13) |
| Radio compliance | Ask Luckfox for FCC grant; design B3 path (no-Wi-Fi SoM + certified ESP32-C6-MINI-1) | No FCC ID found for Luckfox radios; 30–40 units exceed the 5-unit home-built allowance (§12) |
| Price target | Plan on ≈$200–230 at 40; $200 only at ~100 units | Non-compute floor $122–151 per probe at 40 [CALC] (§17) |

Measurement integrity is treated as non-negotiable throughout. Four rules carry it:
1. No SHT45 footprint exists on any board carrying electronics.
2. The tip carries only the sensor and its capacitors.
3. The duct runs continuously with a tachometer.
4. The environmental record is produced by the same firmware binary on every node, ESN or FWP, and keeps logging through camera-SoC crashes.

None of the cost-downs here touches the duct principles; the lean variants only substitute unverified suppliers, and those variants must re-pass the duct gate.

## 2. State of the art: BioCLIP 2.5 leads open species ID, and permissive acoustic teachers finally exist

### Visual models

**BioCLIP 2.5 Huge is the open zero-shot leader.** It is a ViT-H/14 trained 25 epochs on 32 H100s for 11 days on an updated TreeOfLife-200M (+19M images), released under MIT ([model card](https://huggingface.co/imageomics/bioclip-2.5-vith14)). Its ten-task zero-shot mean is **61.3 %**, against 55.6 % for BioCLIP 2 and 37.6 % for BioCLIP. The gains are uneven:
- Rare Species: 85.5 vs 76.8;
- camera traps: 58.7 vs 53.9;
- NABirds: only +0.9 (75.8 vs 74.9), even though the encoder is 2.3× larger.

It has no paper. Its cost per image is **325 GFLOPs at 986M parameters**, against 155 GFLOPs at 428M for BioCLIP 2 ([Imageomics ecosystem](https://imageomics.github.io/bioclip-ecosystem/pages/models.html)).

**General backbones lose on biology but are strong distillation sources.** On frozen non-species tasks, DINOv3 averages 48.6 and SigLIP 2 46.6, against 57.5 for BioCLIP 2 and 61.0 for BioCLIP 2.5. DINOv3 7B holds the best iNat21 linear probe anywhere (89.8 %), and its distilled family runs from ConvNeXt-T (29M, 5 GFLOPs at 256 px) to ViT-H+ ([DINOv3, arXiv 2508.10104](https://arxiv.org/html/2508.10104)).

**Supervised fine-grained systems with metadata still hold the closed-vocabulary records:**
- MetaFormer: 92.7 % on NABirds and 92.3 % on CUB ([arXiv 2203.02751](https://arxiv.org/abs/2203.02751));
- InternImage-H: 92.6 % on iNat2018 at 384 px ([arXiv 2211.05778](https://arxiv.org/html/2211.05778)).

**Vision-language models are not species classifiers.** On clean species ID, 2–8B edge VLMs trail BioCLIP by 33–59 points and fabricate non-existent names in 5.9–9.6 % of open answers ([arXiv 2609.11916](https://huggingface.co/papers/2609.11916.md)). On RealBirdID, GPT-5 and Gemini 2.5 Pro reach 10.4 % and 12.7 % species accuracy against 17.0 % for BioCLIP ([RealBirdID, arXiv 2603.27033](https://arxiv.org/html/2603.27033)). The same paper found that **56.5 % of its answerable test images overlap BioCLIP 2's training data**, a direct warning that public benchmarks flatter BioCLIP-family models.

| Model | Architecture / scale | Key result | Weights licence (status) | Role for Biophilia |
|---|---|---|---|---|
| BioCLIP 2.5 Huge | ViT-H/14, ~986M params, 224 px | 61.3 % 10-task zero-shot; 58.7 camera trap | **MIT** (HF card, verified) | Hard-case backend teacher |
| BioCLIP 2 | ViT-L/14, 428M | 55.6 % zero-shot; 5-shot NABirds 92.4 | **MIT** ([HF](https://huggingface.co/imageomics/bioclip-2)) | Routine backend, LoRA base |
| SpeciesNet | EfficientNetV2-M ensemble with geofence/rollup, >65M images | NE-mammal crops: 90 % vs 97 % for DeepFaune NE ([PMC12617260](https://pmc.ncbi.nlm.nih.gov/articles/PMC12617260/)) | Code **Apache-2.0** ([LICENSE](https://raw.githubusercontent.com/google/cameratrapai/main/LICENSE)); Kaggle weight page **unverified** | Teacher for mammals, geofence logic |
| MegaDetector v6 | YOLOv9-c 9.7M (MIT), RT-DETR-c 20M (Apache); Ultralytics variants AGPL | Animal recall 74.8 / 81.1 | **MIT / Apache** for those two; **AGPL** others ([zoo](https://microsoft.github.io/CameraTraps/model_zoo/megadetector)) | Server box proposals |
| DINOv3 | ViT-7B → ConvNeXt-T/ViT-S+ distilled | iNat21 linear 89.8 | **DINOv3 License** (custom, gated; commercial use allowed; derivatives under same terms; licensee of legal age; unilateral amendment) ([LICENSE](https://raw.githubusercontent.com/facebookresearch/dinov3/main/LICENSE.md)) | Optional teacher after legal review |
| DINOv2 | ViT-L/g | Most shift-robust retrieval in an African cross-site study | **Apache-2.0** ([HF](https://huggingface.co/api/models/facebook/dinov2-large)) | Ensemble member, kNN features |
| SigLIP 2 | so400m / g | Non-species mean 46.6 | **Apache-2.0** ([big_vision](https://raw.githubusercontent.com/google-research/big_vision/main/README.md)) | Permissive generalist fallback |
| DeepFaune (UK/NE) | DINOv2-L last-layer retrain | 88.8–90.6 % on 28 UK classes | **CC BY-SA** per [arXiv 2610.32573](https://arxiv.org/pdf/2610.32573) | Comparator only |
| BioTrove-CLIP, TaxaBind | CLIP-B variants | 26.2 % 10-task mean (BioTrove) | **MIT** tags; iNat per-photo licences apply | Not needed |
| iNaturalist CV v2.30, Merlin | Closed | 117,318 taxa ([iNat blog](https://www.inaturalist.org/blog/128015)) | Closed | Not usable |

**The licence trap is in the training data, not the weights.** TreeOfLife-200M is CC0 as a compilation, but it carries FathomNet CC BY-NC-ND, a CC BY-NC GBIF occurrence snapshot and per-image licences up to CC BY-NC-SA ([dataset card](https://huggingface.co/datasets/imageomics/TreeOfLife-200M)). Whether MIT weights trained on NC images can serve an incentive system is an open legal question (§8).

### Acoustic models

**BirdNET+ V3.0 changed the acoustic plan.** Released 13 November 2026 (V3.0.1 on 19 November), it ships weights under **Apache-2.0**, verified on Zenodo ([V3.0](https://zenodo.org/records/24162518); [V3.0.1](https://zenodo.org/records/24362980)). It covers:
- 11,709 species plus 16 non-animal classes;
- an Apache-licensed geomodel for regional species lists.

Its developers report a WABAD average precision of 0.552, against 0.272 for V2.4. Its acceptable-use policy is guidance that "does not add conditions" ([tphakala/BirdNET-Plus-V3.0](https://huggingface.co/tphakala/BirdNET-Plus-V3.0)).

**Perch 2.0** is an EfficientNet-B3 (~12M parameters plus a 91M species head) trained on 1.54M recordings and 14,795 classes. It is state of the art on BirdSet, with mean AUROC 0.908 and SSW AUROC 0.974 ([arXiv 2508.04665](https://arxiv.org/html/2508.04665v1)). It is labelled **Apache-2.0 on Hugging Face mirrors of the Kaggle card** ([cgeorgiaw/Perch](https://huggingface.co/cgeorgiaw/Perch)). **The Kaggle page itself did not render, so someone must open it in a browser and record the licence field before Perch enters the production chain.**

**Reconciliation (f): the acoustic licence picture has changed.** **BirdNET V2.4 remains CC BY-NC-SA 4.0** ([FAQ](https://birdnet-team.github.io/BirdNET-Analyzer/faq.html)). The V3.0 developer previews were CC BY-SA 4.0 ([Zenodo 17571190](https://zenodo.org/record/17571190)). The earlier recommendation to confine BirdNET to non-rewarded research use therefore now applies only to V2.4 and the previews; BirdNET+ V3.0.1 can serve as a production teacher, and Perch 2.0 joins it once its Kaggle licence field is confirmed by hand.

| Model | Licence of weights | Status | Use |
|---|---|---|---|
| BirdNET+ V3.0/3.0.1 | Apache-2.0 | Verified (Zenodo) | Teacher #2, geomodel species list, non-target classes |
| Perch 2.0 | Apache-2.0 | Mirrors only; Kaggle unverified | Teacher #1, 1536-d embeddings |
| BirdNET V2.4 | CC BY-NC-SA 4.0 | Verified | Research comparator only |
| AudioProtoPNet | CC BY-NC 4.0 ([HF](https://huggingface.co/DBD-research-group/AudioProtoPNet-5-BirdSet-XCL)) | Verified | Comparator only |
| Bird-MAE (highest BirdSet cmAP 0.440, fine-tuned) | No tag; BirdSet data CC BY-NC | Unverified | Comparator only |
| ESP AVES2, NatureLM-audio | CC BY-NC-SA 4.0 ([HF](https://huggingface.co/EarthSpeciesProject/NatureLM-audio)) | Verified | Comparator only |
| EfficientAT, HTS-AT, BEATs code, LEAF | MIT / Apache code ([EfficientAT](https://github.com/fschmid56/EfficientAT)) | Verified (code) | Student recipes |
| AVISNet | — | **Not found** under that name in two searches | Treat as a likely confusion with BirdNET, AVES or WrenNet |

## 3. Outperforming BioCLIP 2.5 is six different claims, and only two are worth making

The phrase "outperform BioCLIP 2.5" hides six claims with very different odds.

**(1) Against zero-shot BioCLIP 2.5 on established benchmarks**, any supervised model wins. NABirds zero-shot is 75.8 against 92.7 for supervised MetaFormer, and BioCLIP 2's own 5-shot linear probe reaches 92.4 ([BioCLIP 2, arXiv 2505.23883](https://arxiv.org/html/2505.23883)). The comparison pits a model that saw labels against one that did not, so it is **near-certain but scientifically weak**. A *true* zero-shot win, with no target-class labels, is infeasible without foundation-scale image-text data.

**(2) Against an equally fine-tuned BioCLIP 2.5**, no published full fine-tune numbers exist, so Biophilia would have to produce the baseline itself. On frozen-feature biology tasks BioCLIP 2.5 leads DINOv3 by 12 points. A single alternative backbone will most likely tie or lose. A heterogeneous ensemble plus priors plus track fusion is likely to beat BioCLIP 2.5 fine-tuned alone by a few points [HYP]. That is a *system* claim.

**(3) On FWP imagery**, three things favour Biophilia:
- BioCLIP drops from 89.7 % on clean images to 71.0 % on camera-trap crops;
- it sits at 50–80 % balanced accuracy on 162 of 546 traps;
- it has never seen Biophilia's elevated backyard viewpoint or 850 nm night IR.

A specialized system is **very likely to beat zero-shot BioCLIP 2.5 and plausible against it fine-tuned**. The fair baseline must include BioCLIP 2.5 restricted to the New Jersey species list, because vocabulary restriction is the largest specialist advantage and BioCLIP can use it too.

**(4) Lower-compute parity** is feasible on the regional task. Raptor students of 4–22M parameters reach 90–95 % against a 97.8 % DINOv2-L teacher ([arXiv 2607.26238](https://arxiv.org/html/2607.26238)). A distilled ViT-S+ (16 GFLOPs at 256 px) against BioCLIP 2.5-H (325 GFLOPs) is a **~20× compute ratio** [CALC]. Expect parity within about 1–3 points on the FWP vocabulary, not on the 950k-taxon benchmark suite.

**(5) A broad wildlife-specific model** for the north-eastern US is competitive regionally. Supervised training on iNat-scale data reaches 88–94 % at 10k species with metadata. A full fine-tune of a permissive ViT-L costs about **31 RTX 4090-hours per million images per 10 epochs** [CALC]. It will not be competitive globally.

**(6) An own biological foundation model** is out of reach:

| Model | Pretraining compute | Reported source |
|---|---|---|
| BioCLIP 2 | 7,680 H100-hours | [model card](https://huggingface.co/imageomics/bioclip-2) |
| BioCLIP 2.5 | 8,448 H100-hours | [model card](https://huggingface.co/imageomics/bioclip-2.5-vith14) |
| DINOv3 7B | 61,440 H100-hours | [MODEL_CARD](https://raw.githubusercontent.com/facebookresearch/dinov3/main/MODEL_CARD.md) |

A BioCLIP-2-scale reproduction with overhead costs **$33k–130k** in GPU time plus about 19 TB of storage [CALC]. The realistic ceiling is continued pretraining of BioCLIP 2-L on about 10M regional and FWP images, roughly 157 RTX 4090-hours, and its benefit over plain fine-tuning is unmeasured.

| Claim | Feasibility | Likely outcome | What would make it rigorous |
|---|---|---|---|
| (1) vs zero-shot, public benchmarks | High | Win, but weak | Protocol in the table title; also report BioCLIP 2.5 linear-probe and few-shot rows; hash-dedupe test images |
| (2) vs equally fine-tuned | Low (backbone) / moderate (system) | Tie or loss for a backbone; a few points for a system | Identical data, epochs, HPO budget and ≥3 seeds per arm; paired tests; compute in GPU-hours |
| (3) on FWP imagery | High vs zero-shot; moderate vs fine-tuned | Wide margin vs zero-shot; night IR is the most beatable domain | Preregistered, site- and time-held-out, track-level test (§19) |
| (4) lower-compute parity | Moderate–high on the regional task | Within 1–3 points at ~20× less compute | Accuracy–FLOPs–measured-latency Pareto on the actual NPU |
| (5) broad regional model | Moderate | Regionally competitive | Region-filtered NABirds/iNat subsets, ENA24, out-of-region open-set tests |
| (6) own foundation model | Very low | Not advisable for 2027 | BioCLIP 2 frozen-probe suite before and after continued pretraining |

**The defensible sentence for the Earth Prize** follows a claim template:

> "On FWP-NJ-Test-2027 (N tracks; sites and months held out; two independent labellers plus an adjudicator), the Biophilia system reaches species-level balanced accuracy X [95 % site-cluster bootstrap CI]. BioCLIP 2.5-H reaches Y zero-shot with the New Jersey list, and Z when LoRA-fine-tuned on identical training data (paired p). Inference costs … GFLOPs per track."

Detecting a 3-point difference at 10 % discordance needs about 870 independent tracks; 2 points needs about 1,960 [CALC]. Count tracks, not frames: with six frames per track and an assumed intraclass correlation of 0.6, a frame is worth about 0.25 of an independent item.

## 4. The backend should be a calibrated ensemble with retrieval, and compute is not the constraint

**The cheapest large accuracy gains are documented, and none of them needs a new architecture:**

| Lever | Documented effect | Source |
|---|---|---|
| In-domain labels | ~150 crops per class saturated a UK camera-trap model (macro-F1 0.838 vs 0.839 with 10× more data) | [arXiv 2610.32573](https://arxiv.org/pdf/2610.32573) |
| LoRA + Balanced Softmax | 90.3 % vs 85.9 % for full fine-tune with cross-entropy on 20 camera traps | [arXiv 2603.20509](https://arxiv.org/html/2603.20509v1) |
| Calibration and model selection | +4.4 and +6.3 points | [arXiv 2603.20509](https://arxiv.org/html/2603.20509v1) |
| Spatio-temporal priors | SINR +4.6 to +6.8 top-1; MetaFormer metadata +3.2 to +4.2 on iNat21 | [arXiv 2306.02564](https://ar5iv.labs.arxiv.org/html/2306.02564); [arXiv 2203.02751](https://arxiv.org/pdf/2203.02751) |
| Track fusion | +2.0 to +5.1 weighted F1 | [arXiv 2605.16672](https://arxiv.org/abs/2605.16672) |
| Retrieval under shift | DINOv2 + FAISS lost 13–16 points out of domain, vs 38–56 for fine-tuned BEiTv2 | [bioRxiv](https://www.biorxiv.org/content/10.64898/2026.06.24.734283v1.full) |
| Detector cropping | Cross-domain accuracy 28 → 64 % | same |

Hierarchical losses mostly trade top-1 for lower mistake severity, and "no prior art significantly outperforms the cross-entropy baseline" in top-1 ([Karthik et al., arXiv 2104.00795](https://ar5iv.labs.arxiv.org/html/2104.00795)). Taxonomy should therefore act at *decision* time, not inside the loss.

### The recommended per-track pipeline

**Provenance first.** Each device prediction is stored immutably, with:
- model hash, top-k logits and quality features;
- pixel size, IR flag, timestamp and probe ID.

Every backend output is a new versioned record that links back to the device record and names the model, prior and decision-rule versions.

**Quality gating** then routes each crop by native size, consistent with the raptor resolution study ([arXiv 2609.14247](https://arxiv.org/html/2609.14247)):
- below 32 px: coarse labels only;
- 32–64 px: a species attempt under a strict threshold;
- 64 px and above: the full species path.

**The routine scorer** combines, by temperature-calibrated log-linear pooling with weights fit on a site-disjoint validation split:
- BioCLIP 2-L, LoRA-tuned with balanced softmax and resolution-mix augmentation;
- DINOv2-L with a LoRA head (Apache);
- a kNN head over a gallery of verified FWP crops;
- BioCLIP zero-shot logits over the New Jersey list, as a rare-species safety net.

**The remaining stages:**
- **Track fusion** follows §7.
- **The prior** is applied once, tempered and floored.
- **The decision layer** chooses the reported taxonomic rank by conditional risk under taxonomic distance, and abstains or rolls up using hierarchical conformal sets at α = 0.05–0.10 ([arXiv 2508.13288](https://arxiv.org/html/2508.13288v1)). Annotators significantly preferred these sets to flat ones.
- **A hard-case path** for 10–20 % of tracks adds BioCLIP 2.5-H and test-time augmentation. Anything still uncertain goes to human review.

**Specialists or generalist?** A single generalist backbone should carry the routine path, with two small specialist heads where the evidence says domain matters:
- **mammals at night IR**, where daytime-trained models fail (sika deer recall was 0.63 on night IR in one study, [arXiv 2609.30278](https://arxiv.org/pdf/2609.30278));
- **look-alike bird pairs**, where track-level evidence and part visibility decide.

Abstention needs explicit design. RealBirdID found "no significant correlation between classification accuracy and abstention ability", and SigLIP abstains better than BioCLIP. Out-of-distribution flags should therefore combine kNN distance to the gallery, ensemble disagreement and an energy score, not softmax confidence alone.

**Compute is trivial at FWP scale** [CALC, assuming 36,000 crops per day across 40 probes and 25 % of peak tensor throughput]:

| Stack | Cost |
|---|---|
| BioCLIP 2-L + DINOv3-L ensemble | ~12.6 L4 GPU-minutes per day |
| Ensemble + BioCLIP 2.5-H on 20 % hard cases | 15.2 L4 GPU-minutes per day, ≈$0.18 per day at $0.70 per hour |

Training a full BioCLIP 2-L fine-tune on 100k crops for 15 epochs is about 5 RTX 4090-hours [CALC]. The binding constraint is labelling and evaluation, not FLOPs.

## 5. On RV1106-class NPUs, operator sets decide the model, not ImageNet rank

**MobileNetV4's authors spell out why MACs mislead on accelerators.** Depthwise and pointwise convolutions, ReLU and BatchNorm map well; SE is "slow on accelerators"; GELU and LayerNorm have limited support; MAC counts correlate with latency at only 0.76–0.86 on DSPs and EdgeTPUs ([arXiv 2404.10518](https://arxiv.org/html/2404.10518v1)). Their hybrid models "Failed" on the Hexagon DSP.

**Rockchip's RV1103/RV1106 documentation leaves no ambiguity about what to avoid** [SPEC]. Its NPU list lacks LayerNorm (exNorm), Gather, GRU, ReduceMax and Sin/Cos. Its CPU fallback set is a short list: Concat, DataConvert, Div, exLayerNorm, Exp, Gather, ReduceL2, ReduceMax, Reshape, ScatterND, Softmax and Pow ([rknn-toolkit2 docs](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)). On a single Cortex-A7, any mid-graph fallback serialises the model.

**The shortlist:**

| Model | Params | GMAC @128 / @224 | Unfriendly ops | RV1106G3 est. latency [EST] | Sandbox INT8 cosine | Verdict |
|---|---|---|---|---|---|---|
| MobileNetV4-Conv-S | 2.62M | 0.061 / 0.185 | none | 3.7 ms @128, 5.6 ms @224 | 0.9998 | **Primary classifier** |
| EfficientNet-Lite0 | 3.50M | 0.126 / 0.384 | none (ReLU6, no SE) | 6.5 ms @128, 13.1 ms @224 | 0.995 | **Known-good INT8 baseline** |
| HGNetV2-B0 | 4.15M | 0.106 / 0.320 | none | 7.2 ms @224 | not converted | Backup |
| MobileOne-S0 | 1.16M | 0.090 / 0.274 | none, but re-parameterized | 6.6 ms @224 | 0.859 (0.977 MMSE) | Needs MMSE or QAT; Apple weight licence |
| MobileNetV3-S/L | 2.5–4.3M | 0.072 / 0.215 (L) | SE, Hardswish | 10.4 ms @224 (L) | **0.660** | Avoid unless QAT |
| RepViT-M0.9 | 4.72M | — / 0.815 | GELU, SE | 105 ms @224 (if GELU falls back) | **0.565** | Avoid on RV1106 |
| TinyViT, MobileViT, LeViT, FastViT | — | — | LayerNorm, attention | >100 ms (fallback cliff) | 0.69 (MobileViTv2) | Server or RV1126B only |

Architecture data come from timm 1.0.31 graphs [CALC]; latencies are roofline estimates calibrated to Rockchip-zoo RK3566 anchors [EST]; cosines are x86 RKNN simulator results [SANDBOX-SIM]. **Latency estimates are ranking aids, not predictions.** The same calibration mis-predicts RV1126 by 1.5–1.7×, because ResNet-50 runs no faster on the "2 TOPS" RV1126 than on the "1 TOPS" RK3566 ([rknn_model_zoo](https://github.com/airockchip/rknn_model_zoo)). **There is still no published RV1106 classifier latency anywhere.** Measuring one with `eval_perf` on a $40 board is the single most important missing number.

**For detection**, NanoDet-Plus-m is the permissive choice ([RangiLyu/nanodet](https://github.com/RangiLyu/nanodet)):
- Apache-2.0, 1.17M parameters, 0.9 GFLOPs at 320 px, COCO mAP 27.0;
- simulator cosine 0.978 (0.993 with MMSE) [SANDBOX-SIM];
- run on 3–4 super-classes (bird, mammal, herp, human), cut before decode so that decode and NMS run on the A7 with an early confidence filter.

PicoDet-S (cosine 0.37) and YOLOX-nano (0.64) need MMSE, int16 heads or quantization-aware training (QAT). The Ultralytics models that Rockchip's zoo lists for RV1106 are AGPL. DETR-family nano detectors (D-FINE-N AP-small 22.9 vs 15.8 for YOLOv8n; [arXiv 2511.09554](https://arxiv.org/html/2511.09554v2)) belong on the server or on RV1126B.

### Compression that preserves fine-grained accuracy

INT8 per-channel post-training quantization (PTQ) costs 0.03–0.6 ImageNet points for MobileNetV2 and EfficientNet-Lite once cross-layer equalisation and bias correction are applied. Naive per-tensor PTQ of MobileNetV2 collapses to 0.12 %. INT4 weights cost 1.4–4.2 points even with care ([Qualcomm white paper, arXiv 2106.08295](https://arxiv.org/pdf/2106.08295)). The protocol follows:
1. Per-channel INT8 with 200–1,000 real probe crops, including IR and blur, as calibration.
2. Accept PTQ only if every class with ≥20 test images loses ≤1 point of recall; otherwise run 5–10 epochs of QAT with KD from the FP32 model.
3. Recalibrate temperature *after* quantization.
4. Never ship INT4 species heads.

**Resolution-aware training is the largest cheap lever.** Retraining MobileNetV4 at deployment resolution recovers +18.0 points at 48 px and +33.5 at 32 px over a 224-trained model fed degraded input, while large self-supervised ViTs are *hurt* by low-resolution retraining ([arXiv 2609.14247](https://arxiv.org/html/2609.14247)). Two operating points therefore suit the edge: 96 px for small crops and 160 px for large ones, routed by native box size. The backend ViTs train at 224 px with resolution-mix augmentation.

**Distillation is for compute, not accuracy.** At equal labelled data expect +1–3 points; the real gain is semi-supervised use of unlabelled probe crops. One five-seed raptor study found no clear benefit of KD over plain cross-entropy (−0.34 ± 0.46 points). The recipe:
- server teachers see the full-resolution crop;
- the student sees the same crop downsampled ("consistent views", [arXiv 2106.05237](https://arxiv.org/abs/2106.05237));
- genus/family/order heads let the student roll up on-device.

Out-of-distribution handling costs a handful of scalar operations on the CPU. The device applies:
- logit adjustment by log prior ([arXiv 2007.07314](https://arxiv.org/abs/2007.07314));
- temperature scaling;
- an energy score, which cut FPR95 by 18 % against softmax on CIFAR-10 ([arXiv 2010.03759](https://arxiv.org/abs/2010.03759)).

Anything that is out of distribution, low-confidence or on a rare-species list is uploaded, with a target upload fraction of ≤10–20 %.

## 6. Distil Perch 2.0 and BirdNET+ V3.0 into a regional student that costs ~2 % of the A7

**The teachers do not fit on the probe**:

| Teacher | Size / RAM | Estimated A7 latency |
|---|---|---|
| BirdNET+ V3.0 regional | 236 MB peak RAM; 743 ms per 5 s on a Pi 4B ([tphakala](https://huggingface.co/tphakala/BirdNET-v3.0-Models)) | 5.6–14.9 s per 5 s window [EST] |
| Perch 2.0 | 409 MB FP32 ONNX | — |
| Memory available | 256 MB on the RV1106G3, shared with Linux and the camera pipeline | — |

They belong on the host, where 20,000 triggered clips per day cost about 1,400 s on an i7 laptop [CALC].

**The student is cheap enough to run on every window** [EST]. It is a ~1–2M-parameter 2-D CNN on PCEN log-mel spectrograms:

| Step | Cost |
|---|---|
| Front end, 18.1 MFLOP per 3 s window | ~1.5 % of the A7 run continuously |
| Network, 16–50 MMAC per window | 1.5–6 ms on the NPU; ~2–5 % of the A7 if run on the CPU |

**One conflict is resolved here.** EfficientAT's efficient audio models are MobileNetV3s with hard-swish and SE. MobileNetV3 was the worst INT8 model on all three toolchains. The student therefore uses **EfficientAT's transformer-to-CNN KD recipe on a MobileNetV4-Conv-S-style ReLU backbone**, not EfficientAT's MobileNetV3 weights. The sandbox stand-in (MNv4-conv-small on a 1 × 128 × 384 mel input) held:
- RKNN cosine 0.989 (0.993 with MMSE);
- TPU-MLIR 0.9993;
- ESP-DL P4 noise 0.9 %.

All three are [SANDBOX-SIM], with random weights, so they test operators and quantization stability only.

**The front end must run on the CPU.** An STFT → mel → log graph built for RV1106 and matched onnxruntime in the simulator (cosine 0.9995). Neither STFT nor Log appears in the RV1106 NPU or CPU operator lists, so it would likely fail on the board. The mel/PCEN code must be bit-matched between training and device, and GRU and LayerNorm stay out of the student.

**The training recipe:**
- **Teacher ensemble.** Perch 2.0 logits sliced to the New Jersey list, plus its 1536-d embedding as a feature target, plus BirdNET+ V3.0.1 sigmoid scores and non-animal classes. Both are calibrated per species by isotonic or Platt scaling on verified clips, then averaged or stacked.
- **Loss.** α·BCE to calibrated teacher probabilities at T ≈ 2, plus β·BCE to human labels, plus γ·cosine to the Perch embedding. N-way mixup is re-labelled by the teacher on the mixture.
- **Head.** Multi-label sigmoid over 150–250 species from the BirdNET+ geomodel for Plainsboro by week, plus anurans and 10–20 non-target classes: speech, dog, vehicle, aircraft, rain, wind, own fan, own actuator, lawn equipment.
- **Thresholds.** Per species, set on fleet validation data to a target precision.
- **Pseudo-labelling.** At most two rounds with leave-one-site-out folds. Pseudo-labels on unlabeled soundscapes were the largest single gain in BirdCLEF 2025 (EffNetV2-S ROC-AUC 0.881 → 0.910), and a third round plateaued ([CEUR Vol-4038](https://ceur-ws.org/Vol-4038/paper_256.pdf)).

**Expected retention is 85–95 % of teacher AUROC/mAP on a closed regional list** [HYP], based on EfficientAT, BioME-Edge (57 vs 61.7 for its BEATs teacher, [arXiv 2602.09970](https://arxiv.org/pdf/2602.09970v1)) and WrenNet. No published Perch/BirdNET+ distillation into a sub-5M student with North American soundscape results was found, so Biophilia would be measuring it first.

**Robustness comes from design, not hope.** PCEN plus site-context normalisation is the best-evidenced fix for day/night and cross-sensor shift, and context adaptation did not help a log-mel model ([Lostanlen et al., arXiv 1905.08352](https://ar5iv.labs.arxiv.org/html/1905.08352)). Mixup uses real backyard noise: fleet "empty" windows, the probe's own fan and pan–tilt recordings, and the CC0/CC-BY share of FSD50K (14,959 CC0 and 20,017 CC-BY dev clips; [Zenodo 4060432](https://zenodo.org/records/4060432)). At run time:
- windows within ±200 ms of actuator motion are masked;
- wind, rain and speech are flagged;
- a "noise-only false positives per hour" test with fan, rain and wind playback is part of acceptance, because false positives drive incentive integrity.

**Clean-licence acoustic data exist for training and evaluation.** For evaluation:
- Sapsucker Woods, NY: 285 h, 81 species, CC BY 4.0 ([Zenodo 7079380](https://zenodo.org/records/7079380));
- Powdermill, PA: CC0 ([Zenodo 4656848](https://zenodo.org/records/4656848));
- WABAD: CC BY 4.0.

For training, CC0/CC-BY Xeno-canto and iNaturalist recordings are filtered per file. BirdSet as packaged is CC BY-NC 4.0 and stays internal.

## 7. Fuse correlated frames and uncertain audio honestly, and keep the random stream protected

**Frames of one encounter are not independent, and treating them as independent breaks calibration.** In the synthetic fusion model the naive product looks fine on accuracy and fails on everything that matters for abstention [SIM]:

| Rule | Accuracy | ECE | Error among "≥95 %" calls |
|---|---|---|---|
| Single random frame | 0.615 | 0.010 | — |
| Naive sum of log-probabilities | 0.691 | **0.241** | **22 %** |
| Quality-weighted log pooling with NLL-fitted effective sample size n_eff = n/(1+(n−1)ρ) | **0.727** | 0.014 | 2.9 % |

Across a 12-setting correlation sweep, the correlation-aware rule kept ECE at 0.013–0.064. The naive product's ECE reached 0.34. Two practical rules follow:
1. Fit ρ by negative log-likelihood on labelled sequences, not by a residual intraclass correlation (0.68 vs 0.48 here).
2. Apply the context prior once, to the fused posterior, never per frame.

**Audio–visual association must be a probability.** The audio term is modelled as a mixture: P(A=1|g) · p_a(y)/π_a(y) + P(A=0|g) · 1. Here g holds DOA-minus-bearing, time overlap and SNR-versus-box-size plausibility. When the call came from an off-camera interferer, the naive product dropped accuracy from 0.728 to 0.485 with ECE 0.32. The mixture held 0.722, and still raised accuracy from 0.708 to 0.919 when the seen animal called [SIM]. Audio-only encounters reached 0.731 on their own, so each modality stands alone. Three further rules:
- "Missing" (mic down, clipped, rain-masked) and "observed silence" stay distinct states in the schema.
- Species agreement is never added as a separate association feature, which would double-count.
- BirdNET's own location filter is disabled upstream so the prior enters only once.

**Priors buy precision and cost rare-species recall.** Geo priors lifted iNat2018 top-1 from 60.2 to 72.7 % ([Mac Aodha et al., arXiv 1906.05272](https://arxiv.org/pdf/1906.05272v3.pdf)). In the simulation, a full Bayes prior raised accuracy from 0.712 to 0.780 but cut recall of a 1 %-frequency look-alike from 0.706 to 0.320, and to 0.010 when the prior wrongly put it out of range. A tempered (λ ≈ 0.5), floored prior cost little accuracy (0.767) and kept recall at 0.517, with the best calibration (ECE 0.005) [SIM].

Image-only output had only 0.081 precision for that rare species, so some prior is necessary. Every encounter therefore stores three outputs:
1. the image-only (or audio-only) posterior;
2. the context-adjusted posterior;
3. a prior-conflict flag.

Range-shift and vagrancy analyses use output (1) plus human review, never output (2); otherwise they would be circular.

**Active observation can save frames without biasing effort.** A pan–tilt probe cannot orbit an animal; its actions are continue, zoom-crop, recentre and stop. A stopping rule on correlation-corrected evidence saved 10–33 % of frames at unchanged accuracy, and its confidence at stop matched reality (claimed 0.963, actual 0.953). The naive-evidence rule saved 45 % but was confidently wrong (claimed 0.979, actual 0.748) [SIM].

The controller lives inside the earlier HYBRID schedule. The protected random standard stream (ε ≈ 0.25, logged π) cannot be extended or redirected; only digital zoom at the same pose is allowed, so Horvitz–Thompson detection estimates stay design-unbiased. Adaptive tracking time is logged with reason codes and excluded from effort denominators. A logged **audit full-track sub-stream** (δ ≈ 0.1–0.25) is required: ρ estimated from adaptively stopped encounters came out biased low (0.414 vs 0.481) [SIM].

These simulation numbers are mechanisms under Gaussian, conditionally independent assumptions. They must be re-estimated on 300–500 labelled multi-frame encounters from the protected and audit streams.

## 8. Ship weights trained only on Tier-A data; New Jersey's permissive pool is real but thin

**Only about 11 % of New Jersey's research-grade bird observations carry a CC0 or CC-BY photo** (31,858 of 288,415, covering 393 species). Adding CC BY-NC raises that to 74 % [CALC, iNaturalist API, 29 Nov]:

| Taxon | Permissive observations | Species | Permissive share |
|---|---|---|---|
| Mammals | 4,834 | 44 | 10.7 % |
| Reptiles | 3,271 | 39 | 7.3 % |
| Amphibians | 3,599 | 31 | 11.3 % |

That seeds the top ~50 feeder species, but it is thin for warblers, sparrows, juveniles and herps. The pool can be extended with a north-eastern bounding box from the iNaturalist open-data bucket (photos table 21.5 GB) and the LILA camera-trap sets under CDLA-Permissive. CDLA-P §3.4 places no restrictions on "Results" ([CDLA-P 1.0](https://cdla.dev/permissive-1-0/)), and the sets include:
- ENA24 (eastern North America, all images boxed);
- NACTI;
- Caltech Camera Traps;
- Missouri;
- Lindenthal (real RGB-by-day and IR-by-night video).

| Tier | Use | Data |
|---|---|---|
| **A** | Train, ship in the incentive system, redistribute with attribution | Per-photo-filtered CC0/CC-BY iNaturalist, GBIF and EOL; LILA CDLA-P sets; California Small Animals (CC-BY 4.0); Open Images annotations (CC BY 4.0) after spot checks; Biophilia's consented probe data |
| **B** | Needs licensor or counsel answer first | CC-BY-SA photos; CC-BY-NC photos; TreeOfLife NC subsets; Idaho ("may not be sold in any format"); unknown-licence sets (Birdsnap, MammalNet, COCO images) |
| **C** | Benchmark or research only | iNat 2017/18/21 competition sets ("non-commercial research and educational purposes", "will NOT distribute"; [README](https://raw.githubusercontent.com/visipedia/inat_comp/master/2021/README.md)); NABirds; CUB; Macaulay without licence |

### Questions for counsel (not legal advice)

The legal landscape is unsettled. Creative Commons defines NonCommercial as "not primarily intended for or directed towards commercial advantage or monetary compensation". It notes that CC terms apply only where copyright permission is needed, and that a conservative reading means "all stages, from copying the data during training to sharing the trained model, must not be for commercial gain" ([CC AI guidance](https://creativecommons.org/using-cc-licensed-works-for-ai-training-2/)). The case law points in different directions:
- Two district courts found LLM training on lawfully acquired books to be fair use, with caveats ([Skadden summary](https://www.skadden.com/insights/publications/2025/07/fair-use-and-ai-training)).
- The first appellate ruling, Thomson Reuters v. Ross (3d Cir., 29 Sep 2026), rejected fair use for a *non-generative*, competing tool. Its factor-4 reasoning involved harm to "a rapidly developing" market for licensing training data ([Ballard Spahr, secondary](https://www.ballardspahr.com/insights/alerts-and-articles/2026/10/third-circuit-addresses-fair-use-in-ai-training-but-leaves-generative-ai-questions-unresolved)).

A wildlife classifier is non-generative, and wildlife photos have an active licensing market, so relying on fair use is the weakest position.

The questions to put to a mentor, school counsel or an IP clinic:
1. Does an incentive or credit system make model use "commercial" under CC BY-NC?
2. Do NC or ShareAlike terms flow through to trained weights, or to outputs? This includes MIT-licensed BioCLIP weights trained on NC images.
3. Does CC BY-SA attach share-alike to weights?
4. Do dataset terms of use bind as contracts even where fair use might apply?
5. Who signs licences for a minor-led team? This covers the DINOv3 legal-age clause and Macaulay agreements.
6. Do host consent forms need to cover training, redistribution and deletion on request?

**The engineering answer is to make every shipped model re-trainable without any Tier-B/C source.** Concretely:
- per-record provenance (`source`, `licence`, `attribution`, `sha256`, `phash`, `label_source`, `teacher_version`, `consent_id`, `split`, `group_id`);
- an append-only manifest hash per dataset version;
- teacher outputs used as *proposals* that humans verify on Biophilia's own images, which is lower risk than wholesale distillation.

### Annotation and splitting

Annotation is per encounter, not per frame:
1. On-device person filtering before upload.
2. Upload of 1–5 best crops plus one context frame per track, and a random 1 % of empty frames.
3. Server MDv6 (MIT/Apache) boxes, then SpeciesNet with an NJ geofence plus BioCLIP top-k.
4. One verified label per track, at any taxonomic rank, with a tri-state visibility flag per frame. Wellington's sequence labels show why: they "share the same species label (even though the animal may not have been recorded in all three images)" ([LILA](https://lila.science/datasets/wellingtoncameratraps/)).
5. 10 % double-labelled, with expert adjudication.

Active learning reached state of the art with 0.44 % of 3.2M images labelled ([arXiv 1910.09716](https://arxiv.org/abs/1910.09716v1)), and the queue keeps a random 10 % for unbiased estimates.

The dataset script groups by observation, photo ID, pHash and dHash near-duplicates, and same-observer, same-day, same-place merges. It then splits at group level by site and time. On synthetic data it caught all 16 planted re-uploads with zero false merges. On a 400-observation NJ sample it surfaced five label-conflict groups, including a byte-identical photo labelled *Sturnus vulgaris* on one observation and *Zenaida macroura* on another, and showed that **three observers supplied 65 % of photos** [CALC]. Per-observer caps (≤20 per species) are therefore required.

## 9. Sandbox conversions agree across RKNN, TPU-MLIR and ESP-DL: keep graphs conv-only

Every result in this section is **[SANDBOX-SIM]**. The conversions ran on an x86 Linux VM (2 vCPU) with:
- rknn-toolkit2 2.5.0, which installs only on Python ≤3.12;
- TPU-MLIR 1.7 on Python 3.10, with a bundled-glibc workaround;
- esp-ppq 1.3.15.

Calibration used 24 crops of scikit-image sample photos; evaluation used 6 different crops. Cosine is the INT8 simulator against float ONNX, and ESP numbers are esp-ppq output noise-to-signal. **No board was attached; none of this is latency, memory or dataset accuracy.**

| Model (licence) | RV1106 normal / MMSE cos | RV1103, 1103B, 1106B, 1126B build | SG2002 cv181x cos | ESP32-P4 noise | ESP32-S3 noise |
|---|---|---|---|---|---|
| NanoDet-Plus-m 320 (Apache) | **0.978 / 0.993** (3.56 MB) | all OK | 0.946 | 18 % (worst layer) | 32 % |
| YOLOX-nano 416 (Apache) | 0.644 / 0.813 | all OK | 0.596 | 135 % | 366 % |
| PicoDet-S-320 (Apache) | 0.371 / 0.608 | all OK | 0.052 | 270 % | 1,051 % |
| MobileNetV4-Conv-S (Apache) | **0.9998 / 0.9999** (4.11 MB) | all OK | 0.9999 | **3.0 %** | 27.8 % |
| EfficientNet-Lite0 (Apache) | **0.995 / 0.998** (5.20 MB) | all OK | 0.986 | 10.3 % | 50.7 % |
| MobileOne-S0 (Apple weights) | 0.859 / 0.977 | all OK | 0.957 | 46 % | 779 % |
| MobileNetV3-Small (BSD-3) | **0.660** / 0.878 | all OK | 0.725 | 78 % | 88 % |
| RepViT-M0.9 | 0.565 / 0.680 | all OK | **FAIL** (standalone Erf) | 70 % | 201 % |
| MobileViTv2-0.5 | 0.689 / 0.800 | all OK | **FAIL** (GroupNorm) | 93 % | — |
| DeiT-Tiny | 0.944 (needs `disable_rules`) / 0.697 | all OK | 0.89 | 100 % | — |
| Audio CNN 1 × 128 × 384 | **0.989 / 0.993** | all OK | 0.9993 | **0.9 %** | 1.2 % |
| STFT + mel + log probe | builds, cos 0.9995 | builds | — | — | — |

**MobileNetV3's failure is architectural, not a compiler bug.** It gave identical cosine (0.660) for rk3588, rv1106 and rv1126b targets. Per-layer analysis shows each layer alone at ≥0.999, while accumulated error falls to 0.586 at the output.

**DeiT-Tiny compiles but is not viable on RV1106.** It compiles to 25 exNorm and 12 exSDPAttention ops; exNorm is not in the RV1106 NPU list, so LayerNorm will likely run 25 times per inference on the A7.

**Building is not running.** The STFT and Log ops build in the simulator, but the device lists do not contain them.

**The tooling quirks matter in practice:**
- Toolkit 2.5.0 forces `mini_rknn` for rv1106 and switches I/O to int8.
- RV1103/RV1106 support "w16a16i" 16-bit quantization, which suits a precision-sensitive first layer or detection head ([docs](https://github.com/airockchip/rknn-toolkit2/tree/master/doc)).
- Rockchip states these chips cannot report per-layer timing even on device (`perf_debug` unsupported), so fallback costs must be inferred by A/B-timing whole models.

**The co-design rule that follows:**
- Build models only from Conv/DW-Conv, ReLU/ReLU6 (HardSwish or SiLU where tested), BN, Add/Concat/Resize and a global-pool + 1×1-conv head.
- Keep LayerNorm, GroupNorm, standalone Erf-GELU, Gather and STFT out of the graph.
- Use width ≥ height inputs with channels in multiples of 16/32, matching RV1106 alignment (int8 conv input 32, output 16).

The three simulators then become **CI gates**: `accuracy_analysis` in RKNN and `--test_reference` in TPU-MLIR caught the MobileNetV3, RepViT and YOLOX problems before any hardware purchase.

**Memory decides the part.** Model files are only 2–9 MB, but the G2's 128 MB must also hold:
- the kernel and rootfs (~20–30 MB);
- ISP, VPSS and VENC pools (a single 5 MP NV12 frame is ≈7.5 MB);
- the RKNN runtime.

Rockchip calls RV1103/RV1106 memory "extremely tight" and provides `RKNN_FLAG_MEM_ALLOC_OUTSIDE` for sharing internal tensors across sequential models. Luckfox says the 64 MB RV1103 boards cannot run YOLOv5 ([Luckfox MPI wiki](https://wiki.luckfox.com/Luckfox-Pico-Pi/MPI/)). **The probe must use a 256 MB part** (RV1106G3, or RV1103B/RV1106B at 256 MB), running the detector, crop classifier and audio student sequentially with a shared buffer.

**Concurrent camera and inference is plausible but undemonstrated.** The pipeline follows Luckfox's two-channel pattern:
1. VI channel 0 at full resolution to VENC JPEG for stills.
2. VI channel 1 at 416 × 256 to the detector.
3. On motion, RGA crops a native-resolution ROI from the channel-0 DMA buffer directly into a zero-copy RKNN input.

Luckfox's naive YOLOv5 demo runs at ~7 FPS. A community RV1106 project claims 30 FPS with RGA preprocessing ("38ms vs merely 2ms" against OpenCV) [MEAS, self-reported] ([luckfox_UAV_detection](https://github.com/alebal123bal/luckfox_UAV_detection)). **No source shows RKNN + RGA + 4–5 MP JPEG encode running simultaneously, with measured FPS and memory.** That is the first bake-off test.

**Reconciliation (g): every model choice in this report matches the conversion evidence.** The edge classifiers are MobileNetV4-Conv-S (primary) and EfficientNet-Lite0 (known-good fallback); the edge detector is NanoDet-Plus-m (Apache-2.0); MobileNetV3, RepViT and PicoDet are excluded from RV1106 unless quantization-aware training or 16-bit heads restore them in the simulator gate; the acoustic student uses a MobileNetV4-style ReLU backbone with its STFT, mel and PCEN front end on the Cortex-A7; and the probe uses a 256 MB part. Where an earlier recommendation conflicted (EfficientAT's MobileNetV3 audio students, a 128 MB G2 SoM), it is overridden here.

## 10. RV1106G3 is the best-documented low-cost NPU; SG2002 is the strongest measured; ESP32-P4 is the cheapest

| Platform | NPU / RAM | Best on-device evidence | Toolchain openness | Fit for FWP |
|---|---|---|---|---|
| **RV1106G3** (Luckfox Pico Zero, Core1106) | 1 TOPS INT8 (vendor) / 256 MB SiP DDR3L | YOLOv5 ~7 FPS camera-live, demo; 30 FPS claimed with RGA [MEAS]; HDR ISP, −20 to 85 °C ([datasheet](https://atta.szlcsc.com/upload/public/pdf/source/20250728/0F25565987B346BAFAE15AD3F3BED3E9.pdf)) | rknn-toolkit2 on pip, open operator lists | **Lead** |
| RV1103B / RV1106B | 0.5 TOPS INT4/8/16 / up to 256 MB | none found; drops SDPA, LSTM, Pow vs RV1106 ([CNX](https://www.cnx-software.com/2025/04/16/boardcon-em1103b-aiot-sbc-for-video-surveillance-applications-features-pir-sensor-fingerprint-interface-and-dual-camera-support/?amp=1)) | toolkit 2.1.0+ | Second source if 256 MB variants appear |
| RV1126B (Luckfox Aura from $50.99) | 3 TOPS / 1 GB | Zoo inference-only YOLO11n 73.7 FPS, YOLOv8n 83.0 FPS [MEAS] | full zoo, native LayerNorm/SDPA | Over-specified; research rig for ViTs |
| SG2002 (reCamera, LicheeRV Nano) | 1 TOPS / 256 MB | YOLO11n-640 20 FPS, 50 ms end-to-end, 1.5 W whole device, under stress test [MEAS] ([Seeed](https://wiki.seeedstudio.com/recamera_benchmarking/)) | TPU-MLIR on pip (glibc/yanked-dep caveats) | Strong; board price unverified |
| ESP32-P4 | no NPU (SIMD) / 32 MB PSRAM | YOLO11n 320 in 312.5 ms; MobileNetV2-224 in 125 ms [MEAS] ([esp-dl](https://raw.githubusercontent.com/espressif/esp-dl/master/models/coco_detect/README.md)); linear 42 dB ISP, no HDR | ESP-DL/esp-ppq open | Cheapest verified; ~3 FPS detection |
| Allwinner V853 / V861 | 1 TOPS | none public | SDK not publicly found ([CNX](https://www.cnx-software.com/2026/01/04/allwinner-v861-dual-core-64-bit-risc-v-ai-camera-sip-features-128mb-ddr3l-4k-h-265-h-264-video-encoder/?amp=1)) | Schedule risk |
| Ingenic T31/T41 (Wyze) | — | open T41 runtime: 1.75 s per tiny inference | reverse-engineered GPLv3 | Not viable |

TOPS figures do not predict latency. Scaling RV1126B zoo numbers to RV1106G3 by TOPS suggests ~20–25 FPS for YOLOv8n-640 inference-only [EST]. This is speculative, because memory bandwidth, the absence of FP16 and the mini-runtime all differ. The capability inherited from the earlier optics analysis still holds: with the SC3336 and a 6 mm lens, chickadee identification range is ≈4.6 m [CALC], set by the lens, not the SoC.

## 11. Three PCB integration levels, and why the SoM does not pay at 40 units

**A: carrier plus dev board.** A 2-layer carrier sits under a socketed Luckfox Pico Zero (RV1106G3, 256 MB, 8 GB eMMC, Wi-Fi 6/BT). The board's 40-pin header is "compatible with some Raspberry Pi HATs", and it carries an **onboard microphone**, a TF slot and an RTC battery header ([Luckfox](https://www.luckfox.com/Luckfox-Pico-Zero)). Its price is $42.99 → $42.31 at 4+ ([Waveshare](https://www.waveshare.com/luckfox-pico-zero.htm)) [V 29 Nov]. The MIPI run stays on the Pico Zero, so the carrier needs no impedance control. Bring-up risk is near zero, and a dead board swaps in seconds.

**Its weakness is access to audio.** Whether the header exposes I²S0 or the codec mic inputs is not stated, so a 4-mic array cannot be promised on A.

**B: SoM mainboard.** The Luckfox Core1106 is 30 × 30 mm with 112 castellated pads at 1.00 mm pitch. It comes in eight variants (G2/G3, eMMC/NAND, with or without Wi-Fi 6). Luckfox publishes:
- its schematic, KiCad and Altium footprints, a STEP model and a power sheet ([Luckfox wiki](https://wiki.luckfox.com/Core1106/Introduction/));
- interfaces including two differential analog mic inputs, line out, ≤3 I²S, 2 × 2-lane MIPI CSI, USB 2.0 and Ethernet PHY.

Two sources conflict on the operating range: the wiki says −20 to 60 °C, the store −10 to 80 °C ([store](https://www.luckfox.com/Core1106)). A pin-compatible Core1106D with external 256/512 MB DDR3 also exists ([wiki](https://wiki.luckfox.com/Core1106D)).

**C: fully custom.** A bare RV1106G3 QFN128 (12.3 mm, 0.35 mm pitch, 2 Gb DDR3L in package; θJA 27.3 °C/W) costs $23.867 each or $21.14 at 30+, with 942 in stock at LCSC [V 28 Nov]. The board around it needs:
- a 3-rail buck PMIC (EA3036C-class), a 1.8 V rail, 24 MHz and 32.768 kHz crystals;
- SPI NAND or eMMC;
- 100 Ω MIPI and 90 Ω USB routing on four layers;
- a MaskROM path;
- a Buildroot device tree;
- a Wi-Fi solution.

Expect 80–90 % first-pass yield on early runs [E]. The only open custom RV1106 design found, a tscircuit 4-layer board, shows no evidence of fabrication.

### Reconciliation (a): the Core1106 needs 5 V, not 3.3 V

The 3.3 V figure comes from CNX's launch article ([CNX](https://www.cnx-software.com/2025/01/21/solderable-rockchip-rv1106-system-on-module-features-112-castellated-pins-offers-wifi-6-and-bluetooth-5-2-connectivity/)). The primary sources contradict it:
- The module schematic shows an **EA3036C triple buck fed from VCC5V0_SYS** ([schematic](https://wiki.luckfox.com/assets/files/Core1106-75c4bf40ace3640ddb05ede0677ad4ca.pdf)).
- Luckfox's power sheet specifies **4.6–5.2 V input, ~1 A recommended**. It records 467 mA maximum at 5.21 V at 25 °C, with VCC_3V3 and VCC_1V8 able to source 300 mA each to the carrier ([XLSX](https://wiki.luckfox.com/assets/files/Core1106_Power_Consumption_Reference_V1.0-4b57fb511ea9a45fcb02c3b864fd2e5a.xlsx)).
- The store says "Power input: 5V DC".

**The primary sources win: the input is 5 V and CNX is wrong.** The sheet also warns that loads above 300 mA or with large transients must not share the core's supply. The B and C boards therefore carry a **dedicated 12→5 V ≥1.5 A buck for the module**, a separate 12→5 V aux buck for the Env Core, fan and IR, and no 5→3.3 V SoM buck.

### Reconciliation (b): verified Core1106 prices replace the $32 estimate

Waveshare's per-SKU tiers (1 → 4+) [V 29 Nov]:

| SKU | Configuration | Price |
|---|---|---|
| Core11061408 | G3 / Wi-Fi / eMMC | **$44.99 → $44.31** |
| Core110614N256 | G3 / Wi-Fi / NAND | **$36.99 → $36.31** |
| Core110604N256 | G3 / no Wi-Fi / NAND | $32.99 → $32.31 |
| G2 variants | — | $26.99–38.99 |

Source: [Waveshare](https://www.waveshare.com/core1106.htm?sku=26886). Launch prices in January 2025 were $16.34–26.99, so prices have risen 35–70 %. **The G3 + Wi-Fi + eMMC SoM now costs $2 more than the complete Pico Zero dev board.** The cost assembly uses these verified tiers and takes no volume discount beyond 4+ unless asked (the `--volume-discount` flag applies estimated −5 %/−15 % at 100/1,000).

**Competitors at level B:**
- **Waveshare ESP32-P4-Module** ($9.31–10.99; 25 × 25 mm; 1 mm castellations; integrated ESP32-C6 *chip*; [Waveshare](https://www.waveshare.com/esp32-p4-module.htm)) is a quarter of the price but not Linux.
- **Milk-V Duo Module 01** (SG2000, 512 MB SiP, eMMC, Wi-Fi 6/BT 5.4, 88 stamp pins; [Milk-V](https://milkv.io/duo-module-01)) has the most open files but no verified 2026 price. Its own page gives two different sizes.
- **RV1126B boards** cost $50.99+.

## 12. SoM versus fully custom: custom breaks even near 230 units, and the radio decides compliance

**Break-even.** Against A, on cash NRE alone [CALC]:

| Option | Break-even vs A | Notes |
|---|---|---|
| B1 SoM (eMMC) | never | — |
| B2 SoM (NAND) | ≈60 units | — |
| C fully custom | ≈231 units | ~300 engineering hours; saves ~$5–9 per unit only around 1,000 units, before compliance costs |

Development time [E]:

| Level | Time | January 2027? |
|---|---|---|
| A | one carrier spin, 2–3 weeks | Yes |
| B | 1–2 spins plus SoM bring-up, 4–6 weeks | Barely |
| C | 2–3 spins plus BSP, 3–5 months | First useful batch in spring–summer 2027 |

**No public student or hobbyist build of a custom RV1106 or SG2002 board was found**, which is itself a signal. C belongs to a funded, mentored follow-on, if ever.

**FCC (not legal advice).** The home-built exemption covers devices "not marketed, … not constructed from a kit, and … built in quantities of five or less for personal use" ([47 CFR 15.23](https://www.ecfr.gov/current/title-47/chapter-I/subchapter-A/part-15/subpart-A/section-15.23)). A 30–40-unit fleet at volunteers' homes is outside it, and §2.803 defines marketing broadly ([47 CFR 2.803](https://www.ecfr.gov/current/title-47/chapter-I/subchapter-A/part-2/subpart-I/section-2.803)). Hosts of modular transmitters must still meet Part 15B as Class B digital devices under SDoC or certification ([47 CFR 15.101](https://www.ecfr.gov/current/title-47/chapter-I/subchapter-A/part-15/subpart-B/section-15.101)) and use only the certified antennas ([FCC KDB 996369 slides](https://fcc.gov/sites/default/files/32-KDB-996369-Modules-TCB_Oct_2023.pdf)).

The ESP32-C6-MINI-1 has **FCC ID 2AC7Z-ESPC6MINI1** ([Espressif](https://www.espressif.com/sites/default/files/ESP32-C6-MINI-1%20FCC%20Certification.pdf)). No FCC ID was found for the Luckfox Pico Zero, whose radio a community wiki lists as "none specified" ([TechInfoDepot](https://techinfodepot.shoutwiki.com/wiki/Luckfox_Pico_Zero_W)), or for the Core1106. The 15.23 allowance therefore covers the ≤5-unit bake-off, not the fleet.

The design response is an option, B3, priced in §16:
1. Use the no-Wi-Fi Core110604N256.
2. Add a certified ESP32-C6-MINI-1 as an SDIO/SPI Wi-Fi co-processor (ESP-Hosted).
3. Keep the radio under its modular grant.

B3 costs **$236 versus $242 for B1** at 40 units [CALC]. Its risk is software: ESP-Hosted on the Luckfox kernel is unverified.

For the January A fleet, two steps come first:
1. Ask Luckfox and Waveshare for any grant documentation.
2. Take a compliance professional's view on whether free distribution to volunteer households counts as "marketing".

A bare SDIO Wi-Fi chip on a custom board would make the whole probe an intentional radiator needing full certification at thousands of dollars of lab fees. **Avoid that path.**

## 13. Block diagrams and supporting circuitry: the ESN's own board supervises every FWP

### Reconciliation (c): one Env Core PCBA, mounted as a mezzanine

Three topologies were on the table:
1. The earlier report kept a **separate ESN board**.
2. The cost-floor model **folded the ESN sensors and supervisor into one carrier PCB**.
3. The electronics consolidation proposed **the ESN's own ESP32-C6 board as an FWP daughterboard**.

**The strict-subset requirement selects option 3.**

- **A copied circuit (option 2) is not the same hardware.** Every carrier respin silently changes the environmental electronics, and two PCBAs must each be validated as "identical".
- **A separate boxed board (option 1)** adds a second enclosure and supply path for about +$10–15 and no science gain.
- **The mezzanine** costs about **$1–3 more than integration**: a header and socket plus a little fee overhead. In return there is one PCBA SKU, one firmware binary with role detection, one test jig and one calibration path. An Env Core can even move between an ESN and an FWP for co-location.

The rule that protects temperature integrity: **no SHT45 footprint exists on the Env Core or the carrier**, so nobody can "temporarily" populate one beside hot electronics.

**The ATECC608B and RTC stay standard.** The cost-floor model classed both as research-only. They are already on the ESN, so strict subset requires them on the FWP. They cost $1.20 and $1.18 landed [CALC], and they give firmware-independent P-256 identity for both environmental records and media, plus about 3 days of timekeeping on a 0.22 F supercap.

### Standard FWP (architecture A, January fleet)

```mermaid
flowchart LR
  subgraph EXT[Outside main box]
    TIP["SHT45 passive tip: SHT45 + 100 nF + 1 uF only, slotted/flex tab, in continuously aspirated D-35 duct, >=0.3-0.5 m sideways"]
    LH[VEML7700 diffused head]
    FAN["40 mm 5 V tach fan (Sunon MF40100V1), downstream of tip"]
  end
  subgraph BOX[Main IP65 printed housing + dome]
    subgraph ENV[Env Core PCBA - identical SKU to ESN]
      C6[ESP32-C6-MINI-1: env logger, supervisor, motion, signer]
      SE[ATECC608B]
      RTC[PCF85063A + 32k xtal + 0.22 F supercap]
      BMP[BMP390]
    end
    subgraph CAR[2-layer FWP carrier]
      IN["12 V in: PTC 1.5 A, SMBJ15-18A TVS, reverse P-FET, >=100 uF"] --> BS["12->5 V >=1.5 A buck, compute only"] --> LS[2 A load switch] --> PZ
      IN --> BA["12->5 V 2-3 A aux buck"]
      BA --> ENV
      BA --> FANP[fan / IR / heater FETs]
      IN --> DRV["2x TMC2209 STEP/DIR/UART, 12 V motor rail (ULN2003 footprint fallback)"]
      HALL[2x DRV5032 Hall homes]
      TRH[internal box T/RH for dew-point dome heating]
      PZ["Luckfox Pico Zero (socketed): RV1106G3 256 MB, eMMC, Wi-Fi, onboard mic, USB-C MaskROM"]
    end
  end
  CAM["SC3336 + 6 mm M12 lens on pan-tilt (2x 28BYJ-48 bipolar-modded)"] --- PZ
  TIP -- "I2C 100 kHz, <=1 m, CRC + bus recovery" --> C6
  LH -- I2C --> C6
  FAN -- PWM/tach --> C6
  C6 -- "UART: heartbeat, UTC, digests to sign" --> PZ
  C6 -- "EN / RESET / RECOVERY" --> PZ
  C6 -- EN --> LS
  C6 -- "STEP/DIR/EN, Hall in" --> DRV
  DRV --> MOT[pan / tilt motors]
```

### Research-enhanced FWP (architecture B1/B3, 10–12 label stations)

```mermaid
flowchart LR
  subgraph MB[4-layer mainboard]
    SOM["Core1106 G3 SoM (5 V in, EA3036C on module)"]
    WIFI["B3 only: ESP32-C6-MINI-1 Wi-Fi co-processor (SDIO/SPI, FCC modular grant)"]
    MIC0["ICS-40720 differential analog mic -> codec MIC0"]
    USB["USB-C OTG + Recovery/Reset keys + ESD"]
    FPC["CSI FPC, 100 ohm pairs"]
    SD["microSD (NAND variants)"]
    WDT["TPS3431 footprint populated"]
  end
  ARR["Array daughterboard: ES7210 4-ch TDM ADC + 4 analog mics, 6 cm aperture, one SoC clock"] -- "I2S0 TDM RX + I2C" --> SOM
  T2["2nd SHT45 passive channel in P-8 shield (label station)"] -- "I2C port 2" --> ENVC[Env Core mezzanine]
  ENC["MT6701 absolute pan encoder"] --> ENVC
  ENVC -- "UART + EN/RESET" --> SOM
  WIFI --- SOM
```

### ESN (strict subset)

```mermaid
flowchart LR
  USB5[USB 5 V host supply] --> E2[Env Core PCBA, mezzanine header unpopulated]
  TIP2[SHT45 passive tip in P-8 shield] -- I2C --> E2
  L2[VEML7700 head] -- I2C --> E2
  F2[(optional fan: aspirated ESN)] -. PWM/tach .-> E2
  E2 -- "Wi-Fi, signed 1-min records" --> CLOUD[(backend)]
```

### Supporting circuitry, and what each configuration carries

| Function | Implementation | Standard FWP | Research FWP | ESN | Evidence |
|---|---|---|---|---|---|
| Supervisor MCU | Env Core ESP32-C6-MINI-1 (pin budget ≈18 GPIO, tight; CH32V003 $0.17 motion co-processor if pins run out) | ✓ | ✓ | ✓ | LCSC [V 29 Nov]; pin count [E] |
| Secure element | ATECC608B, P-256; SoC hashes media and the C6 gets them signed | ✓ | ✓ | ✓ | $0.887 at 25 Digi-Key [V 28 Nov] |
| RTC | PCF85063A + 32 kHz crystal + 0.22 F supercap (≈3.1 days; 15 days with no leakage); UTC handed to Linux at boot | ✓ | ✓ | ✓ | PCF85063ATL 0 stock (V\*); hold-up [CALC] |
| Watchdog | RV1106 internal WDT fed by a health daemon; ESP32 task/RTC watchdogs; C6 heartbeat → reset → load-switch power-cycle; ESP32 watchdog fed only after a record is written | ✓ | + TPS3431 | ESP32 only | RV1106 datasheet [SPEC] |
| Motor drivers | 2× TMC2209 STEP/DIR + UART, StealthChop, 12 V rail, zero hold current; ULN2003 footprint fallback; DRV8833 rejected (no indexer) | ✓ | ✓ | — | TMC2209 $1.722, **21 in stock** (V\*) |
| Homing | 2× Hall homes + camera fiducial + logged steps; StallGuard unsuitable behind a 64:1 gearbox | ✓ | + MT6701 encoder | — | DRV5032 V\* (43 stock); MT6701 **0 stock** |
| Audio interface | A: Pico Zero onboard mic. B/C: ICS-40720 on MIC0 (RV1106 codec: 2 × 24-bit ADC, no PDM) | ✓ | + ES7210 array | — | RV1106 datasheet [SPEC] |
| Sensor head | SHT45 + 100 nF + 1 µF only; VEML7700 tab; ≤1 m 4-core cable; 2.2–4.7 kΩ pull-ups and ESD at the Env Core | ✓ | + 2nd SHT45 | ✓ | bus 70–100 pF [CALC] |
| Power | 12 V protection; dedicated compute buck; aux buck; 12 V sense on C6 ADC; brown-out below ≈10.5 V suspends motors and IR, then shuts the SoC down gracefully | ✓ | ✓ | USB 5 V | peak 8.5 W [CALC] |
| Recovery | USB-C MaskROM + Recovery key (on Pico Zero for A); UART console; SoC drives C6 EN/BOOT through FETs for signed re-flash; RAUC/SWUpdate A/B (undemonstrated on Luckfox); ESP-IDF signed OTA with rollback; read-only rootfs + journaled data partition | ✓ | ✓ | ESP OTA | [ESP-IDF OTA](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c6/api-reference/system/ota.html) |

**Why an MCU at all.** RV1106 Linux has the peripherals (12 PWM channels with capture, five I²C, two watchdogs), but three requirements need an always-on MCU:
- **Logging continuity.** The environmental record must survive SoC reboots and updates.
- **Power-gating.** Luckfox has "not conducted any relevant tests" of RV1106 low-power modes, which night power-gating needs.
- **Stepping timing.** Userspace stepping on a busy non-RT kernel would jitter by 10–100 % of a 1 ms step period at 100 µs–1 ms of latency [CALC, illustrative jitters] ([LinuxCNC guidance](https://linuxcnc.org/docs/stable/html/motion/tweaking-steppers.html)).

The C6 that the ESN already carries does all three. Its motion role is compiled in and stays inactive on ESNs, and privacy sector limits live in the same MCU that verifies signed configuration.

**Two security rules close the loop.** The SoC may never hold the C6 in reset unconditionally. RV1106 secure boot stays a stretch goal, because Rockchip's U-Boot secure-boot guide does not list RV1106 ([guide](https://yvcherl.github.io/newpdf/Common/SECURITY/Rockchip_Developer_Guide_Secure_Boot_for_UBoot_Next_Dev_CN.pdf)).

## 14. Microphones and environmental sensing share one box but never one thermal path

### Reconciliation (e): the PDM microphone goes, three analog routes replace it

The prior BOM's MMICT5837-class microphone is a PDM part ([TDK T5837](https://www.mouser.com/catalog/specsheets/TDK_DS-000447-T5837-v1.1.pdf)). The RV1106 has **no PDM interface**: I²S0 offers 8-channel TX/RX at up to 192 kHz, and the codec has two 24-bit ADC channels with differential MIC0/MIC1 and MICBIAS ([datasheet](https://atta.szlcsc.com/upload/public/pdf/source/20250728/0F25565987B346BAFAE15AD3F3BED3E9.pdf)). Three replacements cover the configurations:

1. **Single analog mic (standard).** The Pico Zero's onboard microphone on A, or one ICS-40720-class differential analog MEMS on MIC0 for B/C. The ICS-40720 has 70 dB SNR and −40 to +85 °C rating ([JLCPCB listing](https://jlcpcb.com/partdetail/ICS-40720/C3171779)); its price was not found ($2.50 E).
2. **Two-mic stereo on the codec (optional, +$4.9 [E]).** Perfectly synchronous by construction. It gives a 1-D bearing whose front–back ambiguity one pan sweep resolves, the best value per dollar for direction.
3. **4-mic array (research, +$16.6 per unit including assembly fees [CALC]).** An ES7210 4-channel TDM ADC ($0.4776, 25,649 in stock; [LCSC](https://www.lcsc.com/product-detail/C365743.html)) plus four analog mics on a 6 cm daughterboard. It uses I²S0 RX with one SoC clock, satisfying the earlier finding that three samples of inter-channel skew destroy DOA.

The ICS-52000 TDM mic of the earlier array is "no longer manufactured" ([Digi-Key](https://www.digikey.com/en/products/detail/tdk-invensense/ICS-52000/6221214)). A Linux ASoC driver for the ES7210 on the Luckfox kernel is **unverified**; the existing drivers are for ESP32. An analog-mic + ES7210 array also sidesteps the common-clock PDM patent flagged earlier, though freedom to operate still needs review.

**Mounting rules.** Mics sit at the box wall behind a hydrophobic membrane and foam or fur windscreen (15–25 dB wind attenuation). They are isolated from the pan–tilt chassis by a gasket, kept ≥0.3 m from the fan, and the array board mounts in the hood away from the buck inductor.

### Environmental sensing

The temperature target is ±0.1–0.2 °C absolute and 0.05–0.1 °C between probes. The hardware design protects it at five points:

1. **The tip carries nothing that heats.** An SHT4x heater pulse reaches 29 K (200 mW, 0.1 s) on bare FR-4. A slotted or flex tab raises the die's flow sensitivity from ≈0.4 K to ≈8–10 K, which makes the heater pulse a duct-flow diagnostic ([Sensirion creep note](https://sensirion.com/en/media/documents/A88858C9/629626D4/Application_Note_Creep_Mitigation_SHT4x.pdf)). A smart head with its own MCU is rejected for adding heat and firmware at the tip.
2. **The bus is short and checked.** I²C runs at 100 kHz on ≤1 m of cable (70–100 pF, 130–186 ns rise with 2.2 kΩ [CALC]), with the SHT4x per-word CRC and a nine-clock bus recovery. That makes the out-of-stock $3.30 PCA9615 extender unnecessary. A 1 µF capacitor at the tip holds the bus supply up during the 100 mA heater pulse ([SHT4x datasheet](https://sensirion.com/media/documents/33FD6951/6A7C10A0/HT_DS_Datasheet_SHT4x_V7.3.pdf)).
3. **The duct runs continuously with tach monitoring.** It is the D-35 double wall with a foil-lined annulus and a hood, sited ≥0.3–0.5 m sideways from the box, because a 2 W box warms calm air by 1.2 K at 0.5 m directly above it [CALC]. Fan-dead versus intake-blocked logic uses tach, the heater train and the camera fiducial. **The verified Sunon fan is rated only to −10 °C** ([Digi-Key](https://www.digikey.com/en/products/detail/sunon-fans/MF40100V1-1000U-G99/7927772)) and January nights in New Jersey can be colder. A cold-start soak test is therefore mandatory, fan spares are budgeted at 20 %, and records are flagged whenever tach stops.
4. **The dome is heated on demand, not on a schedule.** A low-side FET drives SMD resistors when the outdoor temperature from the tip falls below the internal dew point from a box T/RH sensor. Heater heat stays in the box, away from the duct.
5. **The SoC never touches the temperature path.** Only the Env Core reads the heads, so a Linux crash cannot corrupt a record or the heater schedule.

**Calibration is separate from the hardware.** The 0.05–0.1 °C inter-probe target is reached by per-unit offsets against the reference chain from the earlier instrumentation plan and by co-location, not by sensor selection. Two research items support it:
- The second SHT45 passive channel on 10–12 label stations (+$17.2 per unit with P-8 shield [CALC]) supplies the ESN-correction training data.
- The 72 h co-location acceptance gate (±0.3 K) is a build check, not the science specification.

## 15. PCB manufacturing: fab is cheap, parts and duty dominate, and sponsorship moves little

**JLCPCB's Economic PCBA fees** (updated 22 Oct 2026) are $8.18 setup, $1.53 stencil, $0.0016 per joint and $3.07 per extended-part feeder. Standard PCBA costs $25.56 setup, $8.21 stencil, $14.93 handling and X-ray from $1.64 per component ([JLCPCB](https://jlcpcb.com/help/article/pcb-assembly-price)). JLCPCB ships US individuals DDP at "About 35%~92.5%" in total tariffs ([tariff FAQ](https://jlcpcb.com/help/article/us-tariff-policy-faq)). The legal backdrop for that range:
- the 2018 Section 301 tariffs mostly remain;
- a 12.5 % Section 301 forced-labour tariff on PRC goods began in July 2026;
- IEEPA tariffs ended in February 2026 and Section 122 expired in July 2026 ([CRS IF12990](https://www.everycrsreport.com/files/2026-08-18_IF12990_29f76f9315f5cfdf872abc82c6146a41d26eb79d.html));
- de minimis is suspended for all countries ([FR 2026-12670](https://www.federalregister.gov/documents/2026/06/24/2026-12670/indefinite-suspension-of-the-de-minimis-exemption-for-merchandise-arriving-through-all-modes-other)).

In the generic manufacturing model a 40-kit JLCPCB order splits as [CALC]:

| Line | Share |
|---|---|
| Components | 63 % |
| Duty | 25 % |
| PCBA fees | 8 % |
| Fab | 2 % |

No live 4-layer quote was obtainable, because the quote engines are JavaScript-driven; fab values carry ±35 %.

### Sponsorship terms, verified 29 Nov 2026

**PCBWay Future Innovators Program** (launched 15 Sep 2026; [FIP page](https://www.pcbway.com/project/sponsor/future-innovators-program.html)):
- **Benefit:** 50 % off approved manufacturing charges (PCB, PCBA assembly service, 3D printing, CNC and "specifically approved standard production setup charges").
- **Caps:** **up to USD 200 per approved project** for a verified student; **up to USD 2,000 per approved purchase** for a school, where the purchase "must be made or formally approved by the educational institution".
- **Excluded:** component procurement; shipping, insurance and logistics; duties and taxes; payment fees; third-party purchases, tooling, certification or testing unless approved.
- **Eligibility:** "secondary school student" is a listed applicant role. Teams nominate one primary applicant, with no splitting of a project to avoid the cap.
- **Obligations:** the PCBWay logo or text must appear on the silkscreen. Use is "not available for resale, customer delivery or routine commercial production", at "prototype-scale quantities". Support "should normally be used within 30 days".

**PCBWay general sponsorship** ([sponsor.html](https://www.pcbway.com/sponsor.html)):
- high-school students register with their email and use the school address for shipping;
- PCB coupons arrive by email, and competition PCBs may be free case by case;
- PCBA is "not free" but gets a "big discount";
- shipping is paid by the team, and a 10–15 % discount applies to future orders with proof of prior sponsorship.

**Other programmes:**

| Programme | Terms | Usable by a high-school team? |
|---|---|---|
| NextPCB ([page](https://www.nextpcb.com/educational-project-sponsorship)) | "Any currently enrolled students"; tiers "up to 100% full coverage" including components and PCBA; shipping for approved projects; duties excluded; logo optional | Yes; the only published programme covering components |
| Seeed Fusion ([page](https://www.seeedstudio.com/fusion-pcb-pcba-sponsorship.html)) | Educational coupon "worth 30-100 USD" | Yes |
| JLCPCB free-PCB sponsorship ([page](https://jlcpcb.com/help/article/how-to-apply-for-free-pcb)) | Written for "university student teams" | Likely not |
| JLCPCB public coupons | $7 new-user coupon | Yes |
| Hack Club OnBoard and Blueprint | Both **ended** ([OnBoard](https://github.com/hackclub/OnBoard); [Blueprint](https://blueprint.hackclub.com/)) | No |
| OSH Park 4-layer ([docs](https://docs.oshpark.com/services/four-layer)) | $10 per square inch for three copies | Fab-only fallback up to ~10 boards |

**What sponsorship buys in the consolidated assembly** for architecture A at 40 units [CALC]. Applications are not secured, and hypothetical scenarios are not plans:

| Scenario | Status | $ per installed probe |
|---|---|---|
| Unsubsidized, JLCPCB route | default | **230.28** |
| PCBWay route, unsubsidized | default alternative (PCBWay pricing E) | 242.23 |
| PCBWay FIP individual or school (50 % of the largest order's fab + assembly, ≤$200) | verified terms, not secured | 239.72 |
| JLCPCB $7 coupon / Seeed $30 coupon | verified terms, not secured | 230.04 / 229.27 |
| NextPCB 50 % of PCB + PCBA + components | [HYP-SPONSOR] | 204.73 |
| NextPCB 100 % incl. shipping (duty still due) | [HYP-SPONSOR] | 191.31 |
| Compute boards donated at 50 % | [HYP-SPONSOR] | 200.29 |
| NextPCB 100 % + compute 50 % | [HYP-SPONSOR] | 161.32 (139 on the lean A-cL) |

**The verified FIP is worth about $3–5 per probe.** It is capped at $200, and it discounts only fab and assembly, the smallest slices. In this model the PCBWay route stays dearer than JLCPCB unsubsidized, although PCBWay's per-board pricing is an estimate that a real quote could overturn.

**NextPCB is the highest-leverage application.** It is the only programme that can cover components. The strongest case is an Earth Prize scientific deployment with a block diagram, a preliminary BOM, an open repository and offered logo placement. Budget on 0 % until a coupon arrives.

**DFM and DFT rules:**
- Single-sided SMT, which avoids the $51 double-side setup.
- Traces ≥5 mil, keeping OSH Park as a drop-in fallback.
- Basic LCSC parts wherever possible, since each extended part costs $3.07 per order.
- The camera SoC as a module, which keeps B on Economic PCBA and avoids X-ray.
- Test pads on a 2.54 mm grid with a printed pogo fixture (≈$38 per fixture [E]), and self-test firmware for rails, I²C scan, coils, mic RMS, RSSI and camera capture.

At 6 minutes per kit, testing 46 kits takes about 4.6 team-hours.

## 16. Complete cost models: one assembly, ten architectures, seven quantities

### Reconciliation (d): one assembly replaces four inconsistent totals

Four scripts disagreed because each priced a different slice:

| Script | Total | What it priced |
|---|---|---|
| Cost floor | $166–231 at 40 | Complete probe, with placeholder compute prices for L3/L4 |
| Electronics BOM | $106 | Electronics only, with Core1106 at an estimated $32 and a 3.3 V rail |
| PCB manufacturing model | $45 per kit | PCBAs only, excluding the SoC |
| Compute-integration model | $82.50 for A incl. NRE share | A compute delta plus a generic $9 peripheral block |

The new `fwp_codesign_assembly.py` in the accompanying code package imports their line items and fee schedules into one convention:
- 35 % duty on China-direct goods, applied to JLCPCB DDP invoices and Waveshare goods;
- targeted spares, PCBA 8 %, compute 5 %;
- assembly scrap allowances of 0.99 / 0.95 / 0.85 for A / B / C;
- no discount below a verified break;
- one JLCPCB shipment per fleet order;
- labour and NRE outside the totals.

It replaces placeholders with researched compute prices and removes five double counts:
1. the SHT45 on both the carrier and the tip;
2. the tab cable in both the duct and the head;
3. magnets in both the Hall tab and the pan–tilt mechanics;
4. "PCB share" lines alongside explicit fees;
5. JLCPCB freight counted inside the PCBA unit cost and again per vendor.

**Complete installed FWP, $ per deployed device** (hardware incl. duty, spares and shipping; labour and NRE excluded) [CALC]:

| Arch | Description | 1 | 5 | 10 | 30 | **40** | 100 | 1,000 |
|---|---|---|---|---|---|---|---|---|
| **A** | 2-layer carrier + Pico Zero socketed | 656 | 284 | 251 | 234 | **230** | 208 | 203 |
| A-c | A + China-direct dome, tach fan, printed duct (unverified) | 636 | 263 | 231 | 214 | **211** | 184 | 179 |
| A-cL | A-c + ULN2003 drivers and generic Halls | 586 | 251 | 221 | 205 | **201** | 175 | 170 |
| B1 | 4-layer + Core11061408 (G3/Wi-Fi/eMMC) | 706 | 300 | 266 | 247 | **242** | 218 | 213 |
| B2 | 4-layer + Core110614N256 + microSD | 714 | 299 | 262 | 243 | **237** | 211 | 205 |
| **B3** | 4-layer + no-Wi-Fi Core1106 + microSD + certified C6 Wi-Fi | 740 | 300 | 262 | 242 | **236** | 209 | 204 |
| C | Fully custom RV1106G3 + certified C6 | 957 | 326 | 277 | 249 | **242** | 211 | 202 |
| C-c | C + all China-direct cost-downs | 937 | 304 | 257 | 230 | **222** | 187 | 178 |
| P4 | Carrier + ESP32-P4-WIFI6 + OV5647 IR-cut (no Linux) | 649 | 262 | 228 | 210 | **206** | 186 | 181 |
| ESN | Electronics only (Env Core + heads) | 275 | 60 | 44 | 34 | **32** | 29 | 25 |

Cash NRE is shown separately [E]: A $300, B $600–650, C $1,500–1,700, P4 $300. With NRE spread over 40 units, A is $238, B1 $257 and C $279. The quantity-1 column is mostly the 5-board PCBA minimum and fixed fees. The 1,000-unit figures are upper bounds: verified prices are held at their highest break and no moulding is assumed.

**Where the money goes at 40 units** [CALC]:

| Block | A | B1 | B3 | C | P4 |
|---|---|---|---|---|---|
| Compute + camera (module, SC3336, 6 mm lens; duty, spares, scrap) | 78.84 | 84.98 | 73.31 | 25.10 | 53.30 |
| Env Core PCBA (ESN-identical) | 17.32 | 17.32 | 17.32 | 17.32 | 17.32 |
| Passive heads (SHT45 tip, VEML7700, cables) | 13.41 | 13.41 | 13.41 | 13.41 | 13.41 |
| Carrier / mainboard PCBA | 20.37 | 25.90 | 31.95 | 85.49 | 22.07 |
| Aspirated duct (PVC D-35, Sunon tach fan) | 14.10 | 14.10 | 14.10 | 14.10 | 14.10 |
| Pan–tilt mechanics | 15.58 | 15.58 | 15.58 | 15.58 | 15.58 |
| 12 V listed adapter + 10 m cable | 14.21 | 14.21 | 14.21 | 14.21 | 14.21 |
| Network (dipole + 24.5 % extender share) | 6.86 | 6.86 | 6.86 | 6.86 | 6.86 |
| Enclosure + dome (printed ASA, JMX 5 in acrylic) | 29.76 | 29.76 | 29.76 | 29.76 | 29.76 |
| Weatherproofing, mount, acoustic port, harness | 17.28 | 17.28 | 17.28 | 17.28 | 17.28 |
| Shipping + brokerage | 2.55 | 2.55 | 2.55 | 2.55 | 2.55 |
| **Total** | **230.28** | **241.95** | **236.33** | **241.66** | **206.43** |
| Electronics incl. compute | 111.07 | 122.74 | 117.12 | 122.45 | 71.66 |

At 40 units, **46 % of A's dollars rest on verified prices**, 19 % on V\*, 8.5 % on derived prices and 26 % on estimates. For C only 19 % is verified.

**Traceability for A's PCBAs at 40 units** (orders of 44 boards each, fab and assembly at JLCPCB's verified fees) [CALC]:

| PCBA | Parts per board | Fab | Assembly | Duty |
|---|---|---|---|---|
| Env Core | $10.42 | $12.40 | $42.46 | $179.60 |
| Heads | $8.46 | $8.27 | $16.84 | $139.04 |
| Carrier | $11.76 | $27.35 | $58.71 | $211.25 |

One shipment is $45. Every line, flag and URL is in `bom_lines_at_40.csv` and `electronic_parts_db.csv`.

**Research-enhanced units** add, per unit [CALC]:

| Add-on | Cost |
|---|---|
| Second SHT45 passive channel | $9.43 |
| P-8 shield | $7.75 |
| MT6701 encoder | $2.93 |
| TPS3431 watchdog | $0.81 |
| ES7210 array (B/C only) | $16.58 |
| **Total** | **+$20.93 on A; +$37.51 on B/C** |

That puts a research B3 at **$274** at 40.

**How the new totals relate to the old ones** [CALC]:

| Source | Old figure | This assembly | Difference explained by |
|---|---|---|---|
| Cost floor L2 (integrated carrier) | $216.08 | A $230.28 | +$14: ATECC + RTC kept (ESN identity), TMC2209 + DRV5032, separate head PCBA, duty on sensors placed by JLCPCB, explicit fees |
| Cost floor L3, placeholder → $44.31 SoM | $223.34 | B1 $241.95 | Above, plus 4-layer mainboard, SoM rework scrap, analog mic, USB-C |
| Cost floor L4c, placeholder → $27.19 researched parts | $178.60 | C-c $221.95 | Standard PCBA + X-ray, 0.85 yield on a $44-parts board, certified C6, SD card, dome instead of rotating head |
| Electronics BOM, standard | $106.30 | B1 electronics $122.74 | Verified $44.31 SoM (vs E $32), 5 V rail, explicit fees/duty/shipping, scrap |
| PCB model kit (generic parts, no SoC) | $44.76 | A's three PCBAs $54.47 | Real parts list instead of a $28 lump |
| Compute model A (+NRE) | $82.50 | A compute + all PCBAs $129.94 | Generic $9 peripheral block replaced by Env Core, heads and carrier |

**Duty is the largest single lever.** It moves A from $193 at 0 % to $241 at 45 %, and A-cL from $163 to $212 [CALC]. With non-Chinese sourcing or duty relief at 100 units, A-cL falls to $142.

## 17. Cost–performance Pareto: three efficient designs, and no compliant probe under $150

The Pareto table scores each architecture at 40 units. Ordinal scores are judgements [E], and the recognition tier reflects §9–§10: HDR ISP, a detector at ≥5 Hz, per-crop classification and a concurrent audio student.

| Arch | $ @40 | +NRE | $ @100 | Recognition tier | Audio | Temp class | Reliability | Mfg difficulty | Dev weeks | FCC-certified radio |
|---|---|---|---|---|---|---|---|---|---|---|
| **A** | 230 | 238 | 208 | 4 | 2 (onboard mic) | **A** | 4 | 2 | **6** | no |
| A-c | 211 | 219 | 184 | 4 | 2 | A? | 3 | 2 | 7 | no |
| **A-cL** | **201** | **209** | **175** | 4 | 1 (louder drive) | A? | 3 | 2 | 7 | no |
| B1 | 242 | 257 | 218 | 4 | 3 | A | 4 | 3 | 9 | no |
| B2 | 237 | 252 | 211 | 4 | 3 | A | 3 | 3 | 9 | no |
| **B3** | 236 | 253 | 209 | 4 | 3 (array-ready) | A | 3 | 3 | 12 | **yes** |
| C | 242 | 279 | 211 | 4 | 3 | A | 3 | 5 | 18 | yes |
| C-c | 222 | 264 | 187 | 4 | 3 | A? | 2 | 5 | 20 | yes |
| **P4** | 206 | 214 | 186 | 2 | 3 | A | 3 | 2 | 8 | unverified |

Temperature classes: **A** is the verified duct with an independent Env Core; **A?** is the same design built from unverified China-direct duct or fan parts.

**The efficient set depends on what is valued:**

| Objectives | Efficient designs |
|---|---|
| Cost + NRE vs recognition | A-cL |
| Adding development time and temperature class | A, A-cL, P4 |
| All eight objectives | A, A-c, A-cL, B1, B2, B3, P4 |

C and C-c are dominated everywhere at this scale [CALC]. P4 is the cheapest *verified-heavy* design. It pays with no HDR, ~3 FPS detection and an entering-EOL v1.3 silicon revision, and its board-C6 radio status is unverified.

**Price-point verdicts** (complete installed probe, compliant with the Env Core, continuous aspiration, pan–tilt and local inference) [CALC]:

| Target | At 40 units | At 100 units | Route and binding constraint |
|---|---|---|---|
| **$200** | **Not reached** (A-cL $201, short by $1, inside the ±$25 uncertainty; P4 $206) | **Reached**: A-cL $175, A-c $184, P4 $186, C-c $187 | Verify a China-direct dome and fan, re-pass the printed-duct gate, accept ULN2003 noise. Binding: Env Core $17, pan–tilt $16, enclosure $15, power $14, heads $13 |
| **$150** | No (short by $51) | No (short by $25); only A-cL with 0 % duty reaches $142 | Needs duty relief *and* every unverified cost-down; non-compute floor $99 at 100 |
| **$125** | No (short by $76) | No (short by $50) | Compute + camera would have to cost ≤$3 at 40 or ≤$26 at 100 |
| **$100** | No (short by $101) | No (short by $75) | Non-compute floor alone ($122 at 40) exceeds it |
| **$75 / $50** | No | No | Below the environmental core + duct + enclosure + power floor |
| **>$200 (A $230)** | Justified | — | Verified duct and dome, quiet drivers, no unverified suppliers: the January build |

**The justification for spending above $200 at 40 units** is the integrity premium. The $29 between A and A-cL buys:
- a verified dome instead of an untested China-direct one;
- a tach fan with a datasheet;
- a PVC duct that already passed its simulation gate;
- current-controlled quiet stepping that keeps actuator noise out of the acoustic record.

**Sponsorship cannot close the gap to $150 at 40 except in the most optimistic hypothetical** (NextPCB 100 % plus a 50 % compute donation: $139–161). **The real route to lower prices is volume plus China-direct verification at 100 units.** At 40, the ±$25 uncertainty band is far smaller than the $100+ gap to the stretch targets.

## 18. Compute and training: modest spend covers everything except a foundation model

**GPU prices on specialist clouds, late November 2026:**

| Provider | Prices per GPU-hour | Source |
|---|---|---|
| RunPod (updated 26 Nov 2026) | H100 SXM $4.39 secure / from $2.69 community; A100-80 $2.19; L40S $1.09; RTX 4090 $0.89; RTX A6000 $0.69 | [RunPod](https://www.runpod.io/pricing) |
| Lambda | H100 $4.59 | [Lambda](https://lambda.com/pricing) |
| Modal | H100 $3.95; $30/month free on Starter | [Modal](https://modal.com/pricing) |
| AWS / GCP / Azure | $6.9–12.3 for H100 | [secondary aggregator](https://www.spheron.network/blog/aws-vs-azure-vs-gcp-gpu-pricing-2026-h100-and-b200-compared/) |

**Free and credit programmes mostly need a faculty PI.** NVIDIA's Academic Grant Program is closed and requires faculty ([NVIDIA](https://www.nvidia.com/en-us/industries/higher-education-research/academic-grant-program/)); Modal academic credits target graduate students and labs; NAIRR eligibility for K-12-led teams is unverified. Google's TPU Research Cloud lists no age rules and asks only for shared results ([TRC](https://sites.research.google/trc/about/)), which makes it the best no-PI long shot for JAX/OpenCLIP code. Kaggle's free T4 quota (~30 h/week, commonly reported) and Modal's $30/month cover embedding extraction and linear probes.

**Budgets by ambition** [CALC, central MFU 0.25, ×1.25 overhead, HPO plus three final seeds]:

| Scenario | GPU-hours | Cost (cheapest / median / max) | Tier |
|---|---|---|---|
| Initial regional classifier (300k images; BioCLIP 2 frozen + linear; ConvNeXt-T 30 epochs) | 28 | $27 | Modest |
| BioCLIP 2-L full fine-tune, 1M images × 10 epochs | 150 | $186 / $383 / $486 | Modest |
| Regional acoustic distillation (1.2M 5 s windows, cached Perch embeddings) | 138 | $163 | Modest |
| Multimodal fusion + light contrastive fine-tune | 78 | $204 / $330 / $841 | Modest |
| 3-model ViT-L ensemble, 2M images | 293 | $821 / $1,378 / $3,632 | Moderate |
| Edge distillation, 4 students × 100 epochs (online teacher worst case) | 638 | $764 / $964 / $1,774 | Moderate; caching teacher outputs cuts most teacher hours |
| BioCLIP-2-scale reproduction | 10,080 | $32,923 / $52,075 / $129,691 | Substantial; HPC allocation via a mentor only |

These are calibrated to BioCLIP 2's reported 7,680 H100-hours, which implies ~14 % MFU end-to-end. The pessimistic `--mfu 0.13` run changes no tier except pushing the ensemble above $5k at hyperscaler prices.

**The recommended sequence:**
1. Free tiers plus Modal Starter for embeddings and audio prototypes.
2. **$200–500 of RunPod or Lambda** for the BioCLIP 2 fine-tune and the student sweeps, checkpointing every 15–30 minutes on community capacity.
3. A TRC application.
4. A Princeton or Rutgers faculty mentor for NAIRR, ACCESS or local-cluster access before anything at the moderate tier.

A local RTX 4090/5090 box breaks even against $0.89/h rental only at about 2,000–3,000 GPU-hours [E].

## 19. A preregistered, site-clustered benchmark is the project's most durable asset

**The benchmark has five tiers:**

| Tier | Content | Role |
|---|---|---|
| T0 | Public sets (NABirds, CUB, iNat21-mini, NeWT, Rare Species, LILA location splits, BirdSet SSW/POW) | Comparability only; every result carries a contamination flag |
| T1 | iNaturalist research-grade NJ/NY/PA observations uploaded after each model's data snapshot | Mostly clean, hash-checked |
| T2 | Biophilia development data | Open for tuning |
| **T3** | **Locked test:** ≥20 % of sites chosen at random and sealed *before* deployment, plus the last block of each season at training sites after a 7-day buffer | Headline numbers |
| T4 | End-to-end field trial against human-logged visits | System claim |

The arms are fixed before T3 is unsealed:
- BioCLIP 2.5-H zero-shot with the county list plus "not in list";
- BioCLIP 2 zero-shot;
- BioCLIP 2.5 linear probe and LoRA fine-tune on identical data;
- SpeciesNet with geofence, and DeepFaune-NE for mammals;
- the Biophilia backend;
- edge students at FP32, FP16, INT8-PTQ and INT8-QAT on each NPU;
- multi-frame variants;
- audio-only and fused arms;
- the edge→backend cascade as a system.

**Leakage prevention is procedural and audited:**
1. **Encounters.** Built from >120 s gaps without using labels, and merged across neighbouring probes.
2. **Near-duplicates.** pHash plus embedding checks on animal crops, never full frames, since static feeder backgrounds defeat full-frame hashing. Thresholds are calibrated on ~500 hand-labelled real pairs.
3. **Hold-outs.** Whole sites are held out, with a family owning two probes counting as one site.
4. **Removal.** Duplicates straddling splits are removed from train, never from test.
5. **Ledger.** A test-access ledger records every test evaluation.
6. **Embargo.** T3 images stay off iNaturalist, GBIF and social media until publication, with SHA-256 and pHash recorded at lock.
7. **Contamination checks.** For T0/T1, test GBIF IDs and URLs are joined against TreeOfLife's `catalog.parquet` ([card](https://huggingface.co/datasets/imageomics/TreeOfLife-200M)).

The image-level versus group-level split difference in one distillation study (0.955 vs 0.935) shows the inflation at stake ([arXiv 2607.26238](https://arxiv.org/abs/2607.26238)).

**Metrics and statistics.** The primary metrics are encounter-level top-1 and macro-F1 on T3 held-out sites. The panel adds:
- per-species recall with Wilson CIs, and rare-species recall;
- genus/family rollup;
- AUROC, FPR@95TPR and OSCR on held-out species;
- AURC, E-AURC and risk at coverage;
- equal-width and equal-mass ECE with Brier score, never ECE alone (it misleads in few-class settings; [Zenodo 21900662](https://zenodo.org/records/21900662));
- strata by pixel bin, occlusion, day/dusk/IR, weather and missing modality;
- measured latency, RAM and energy;
- end-to-end success per logged visit.

Comparisons use paired site-cluster bootstrap and clustered McNemar, with Holm correction for ≤10 primary comparisons. The synthetic self-test shows why: nominal 95 % CIs covered only **0.38** with i.i.d. frame bootstrap, 0.58 with encounter clustering and **0.93** with site clustering [SIM]. The decision unit must be preregistered. In the same test, a frame-level McNemar p = 4 × 10⁻⁴ vanished to p = 1.0 at encounter level.

**Sample sizes** [CALC]:

| Goal | Requirement |
|---|---|
| ±0.10 per-species accuracy at p ≈ 0.8 | ~60 effective encounters; with site ICC 0.15 and 10 encounters per site, 141 encounters over ≥15 sites |
| 5-point paired difference (8 % vs 3 % discordance) | 343 independent encounters, before the design effect |
| 3-point paired difference | 609 independent encounters, before the design effect |

Per-species claims are therefore realistic only for the commonest 10–20 species. With ~8 held-out sites, leave-one-site-out ranges must accompany any bootstrap CI. Rare species get an explicitly non-representative challenge set.

**Ablations** each vary one factor on frozen T3 encounters with ≥3 training seeds:
- teacher choice;
- distillation (with a non-inferiority margin of 3 points against the fine-tuned teacher);
- quantization, measuring ΔECE and ΔAURC, not just accuracy;
- resolution;
- aggregation rule, including active re-look at equal frame budget;
- priors;
- acoustic corroboration;
- backend escalation, with a random audit of non-escalated decisions;
- NPU-specific optimisation.

## 20. Original contributions: integration under rigorous evaluation, not new components

Every candidate component has close 2024–2026 prior art, and the report should never say "first" for any of these:

| Component | Prior art |
|---|---|
| BioCLIP distillation | BioCLIP 2 → ConvNeXt-tiny for 101 moth species ([arXiv 2508.20089](https://arxiv.org/abs/2508.20089)) |
| Multi-frame camera-trap fusion | [arXiv 2605.16672](https://arxiv.org/abs/2605.16672) |
| Edge–cloud wildlife cascades with retraining | Scout ([arXiv 2609.22897](https://arxiv.org/abs/2609.22897)) |
| Low-cost audiovisual bird monitors | Zwitscherkasten ([arXiv 2602.13330](https://arxiv.org/html/2602.13330v1)) |
| On-device acoustic classifiers on AudioMoth | WrenNet ([arXiv 2509.20103](https://arxiv.org/abs/2509.20103)) |
| Audio corroboration of pan–tilt camera counts | Patent US 11134221 B1 ([Google Patents](https://patents.google.com/patent/US11134221B1/en)) |

The defensible framing is "**we found no prior example of X evaluated under Y**". It applies to five contributions, ranked by defensibility:

1. **A live edge→backend cascade with a design-based audit of non-escalated decisions** and frozen-test regression tracking across model updates. Existing systems evaluate on replayed or labelled streams.
2. **Active pan–tilt re-acquisition versus passive multi-frame fusion at equal frame budget**, with a correlation-corrected stopping rule inside a protected random sampling stream with logged propensities. Passive gains of 2–5 points are established; the active comparison and the unbiased effort design are not.
3. **INT8 regional students on sub-$50 NPUs, measured for calibration and unknown-species retention**, not just accuracy. Quantization's effect on calibration and OOD AUROC for fine-grained biological classifiers appears unmeasured; it is a cheap gap to fill.
4. **A Perch 2.0 + BirdNET+ V3.0 → NJ student**, evaluated on SSW/POW and site-held-out probe audio for cmAP retention and calibration.
5. **A conditional-independence test of audio and visual errors** on audited joint encounters: fusion gain against the gain independence predicts.

The hardware claim (an ESN-identical, aspirated, pan–tilt probe at ~$200–230) is an integration claim. It needs a reference-instrument comparison on the same visits: 3–5 FWPs co-located with a high-resolution camera or human observer plus a reference recorder.

**NPU-aware co-design** (a measured RV1106 latency lookup table for MobileNetV4 blocks, then a width/depth/resolution search under a ≤5 ms cap compared at equal *measured* latency) is the natural original angle for spring 2027. Its baseline is the hand-picked MNv4-Conv-S.

## 21. Prioritized prototypes and implementation steps

| Rank | Action | Settles | Cost / time | Accept if |
|---|---|---|---|---|
| 1 | **Board bring-up on 2 Pico Zero + SC3336:** `rknn.eval_perf` for MNv4-Conv-S at 96/128/160, EfficientNet-Lite0, NanoDet-Plus-320/416, audio student; RKNN + RGA + JPEG concurrency at 3 MP | The missing RV1106 latency and memory numbers; dual-stream feasibility | ~$110; week of 1 Dec | NanoDet ≥5 FPS camera-live with concurrent stills; classifier ≤10 ms per crop; RAM headroom ≥40 MB |
| 2 | **Env Core rev A + passive SHT45 tip + VEML7700 head** (same SKU for ESN and FWP) | Strict-subset hardware; tip heating; I²C at 1 m | JLCPCB order by ~5 Dec | Bus error-free 72 h at 1 m; tip self-heating below detection; heater-pulse signature visible |
| 3 | **A carrier rev A** (2-layer: buck split, load switch, TMC2209 ×2 with ULN2003 footprint, Halls, FETs, box T/RH, mezzanine socket) | Power, motion, supervision | Same order | 8.5 W peak with <5 % droop; heartbeat → reset → power-cycle works; no lost steps after 200 moves at −20 °C soak |
| 4 | **Duct + Sunon fan cold test**; China-direct dome and fan samples; printed-duct coupon | Fan cold start below −10 °C; whether A-c lines verify | ~$60; by mid-Dec | Tach-verified start at the coldest expected night; duct gate re-passed for any printed variant |
| 5 | **Quantization CI pipeline**: RKNN `accuracy_analysis` + TPU-MLIR `--test_reference` + esp-ppq on every trained model, with probe-crop calibration | Keeps models deployable | Free | Per-class recall drop ≤1 point after INT8, else QAT |
| 6 | **Acoustic teacher labelling**: confirm the Perch Kaggle licence in a browser; run Perch 2.0 + BirdNET+ V3.0.1 on SSW/Powdermill and the first probe audio; train student v0 | Permissive audio path | ~$163 GPU | Student within the 3-point cmAP margin of the teacher ensemble on SSW; noise-only FP rate measured |
| 7 | **Backend v0**: BioCLIP 2-L LoRA + DINOv2-L + kNN gallery, calibrated, with hierarchical abstention | Routine path | $200–500 GPU | Beats BioCLIP 2.5 zero-shot with the NJ list on T2 |
| 8 | **B3 pilot mainboard** (no-Wi-Fi Core1106 + certified C6 via ESP-Hosted + ICS-40720 + ES7210 array port) on 5 research units | FCC-clean radio; analog audio; array driver | ~$600 NRE; Feb–Mar 2027 | ESP-Hosted throughput ≥5 Mbps sustained; ES7210 4-ch capture under Linux |
| 9 | **Fusion fitting**: 300–500 labelled multi-frame encounters from protected and audit streams | ρ, α, prior λ and floor, association model | Labelling time | ECE ≤0.03 on held-out sites |
| 10 | **NextPCB and PCBWay FIP applications** timed to the production Gerber freeze (FIP support must be used within 30 days) | Sponsorship | Free | Treat as upside only |

## 22. Pathway to 30–40 FWPs by the January 2027 Earth Prize period

The calendar is set by the PCBA order and the printers, as before. JLCPCB completes "over 90% of PCB assembly orders … within 24–48 hours" after fabrication ([JLCPCB](https://jlcpcb.com/help/article/smt-service-lead-time-overview)). DHL takes 3–7 days plus customs, and carriers slow around 25 December and 1 January. The plan:

| Date | Step |
|---|---|
| 1–6 Dec | Order bake-off boards (Pico Zero ×2–3, SC3336, lenses, ESP32-P4 board, fans, dome samples); start the board measurements (rank 1); freeze the Env Core and A-carrier schematics; apply to NextPCB; ask Luckfox about FCC grants |
| ~5–8 Dec | Rev-A Gerbers for Env Core, heads and A carrier to JLCPCB (PCBWay logo on silkscreen if FIP is pursued) |
| 8–21 Dec | Print housings, brackets, pan–tilt parts and duct spiders on 2–3 printers; first-article hose and condensation tests |
| ~16–22 Dec | Rev-A PCBAs arrive; bring-up; production Gerber freeze; production order of ~46 sets (40 + spares, at 97 % yield) |
| 21 Dec–4 Jan | First cohort of 10 assembled from rev A; 48 h burn-in and 72 h co-location in batches |
| Early Jan | Production PCBAs arrive; assemble units 11–40 |
| Jan | Install 3–4 per team-day; protected random stream on from day one; T3 held-out sites sealed before the first install |

**The first cohort does not need to wait for production boards.** Rev-A quantities (10–15 sets) can equip cohort 1. Two independences protect the schedule:
- **Env Core.** It is the same PCBA as the ESN, so ESN deployment and FWP environmental data share one supply chain.
- **Compute.** The A carrier takes any Pico Zero, so a Core1106 shortage cannot block January.

**Order quantities** (spares rates are the assembly's targeted values): 46 Env Cores plus the ESN fleet in the same order, 46 head sets, 46 carriers, 42 Pico Zero, 42 SC3336, 48 fans and 44 domes.

## 23. Uncertainties, rejected alternatives, procurement risks and the self-audit

### Rejected alternatives

| Rejected | Reason |
|---|---|
| Training an own biological foundation model | $33k–130k compute; no evidence it would beat continued pretraining (§3, §18) |
| ViT/LayerNorm/attention classifiers on RV1106 | LayerNorm absent from the NPU list; mid-graph A7 fallback; sandbox cosine 0.56–0.69 for RepViT/MobileViT |
| MobileNetV3 and EfficientAT-MobileNetV3 students without QAT | Worst INT8 model on all three toolchains |
| PicoDet and YOLOX-nano without MMSE/QAT; Ultralytics YOLOs | Cosine 0.37–0.64; AGPL |
| INT4 species heads | 1.4–4.2-point ImageNet loss already |
| BirdNET V2.4, AudioProtoPNet, Bird-MAE, AVES2 in production | NC or untagged licences |
| PDM microphones on RV1106 | No PDM interface |
| Fully custom RV1106 board for 2027 | Break-even ~230 units; 3–5 months; no student precedent |
| Bare SDIO Wi-Fi chip on any custom board | Whole-device FCC certification |
| SHT45 on any electronics board; MCU on the sensor tip | Heat at the measurement point |
| Separate boxed ESN beside the FWP | +$10–15 for no science gain |
| PCA9615 differential I²C | Unnecessary at ≤1 m; out of stock |
| Naive product fusion; hard prior filters | ECE 0.24; rare-species recall collapse [SIM] |

### Procurement risks

| Item | Risk | Mitigation |
|---|---|---|
| TMC2209-LA | 21 in stock at LCSC | Order early; ULN2003 footprint variant |
| PCF85063ATL | 0 stock | PCF85063A/PCF8563 alternates |
| MT6701, AS5600 | 0 stock | Research only; Adafruit AS5600 breakout fallback |
| DRV5032 | 43 in stock | Generic Hall with gated supply |
| ICS-40720 | Price not found | Second-source analog MEMS sample |
| ICS-52000 | Obsolete | ES7210 array |
| T5838 (if PDM via ESP32) | 14-week lead | Not needed |
| Sunon fan | 2,933 in stock; 26-week factory lead; −10 °C rating | Order 48 now; cold test |
| Core1106 | Stock and lead time unpublished; single source | A path in January |
| RV1106G3 chip | 942 at LCSC | Irrelevant until C |
| ESP32-P4 v1.3 | Entering EOL; v3.2 not pin-compatible | Only a reference design |
| Waveshare | Duties left to buyer; e-packet 7–15 working days | One consolidated order with brokerage allowance |
| LCSC "starting price" lines | Tier basis ambiguous (C6 $2.84 "starting" vs $4.03 at qty 1 in tiered data) | Tiered prices used; flagged V\* |

### Self-audit

**Licensing.** BioCLIP weights are MIT, but their training data include NC images. DINOv3's licence needs an adult or organisational licensee, and its derivatives inherit its terms. The SpeciesNet and Perch Kaggle weight pages are unverified. MobileOne uses Apple's weight licence. timm weights carry their source licences. EfficientAT's AudioSet pretraining uses YouTube audio, so the clean option is to pretrain on clean audio. The iNat21, NABirds and CUB terms bar products. Every one of these is flagged; none is in the shipped-weights path except BioCLIP and the Apache acoustic teachers as label proposers.

**Benchmark comparability.** The BioCLIP numbers are zero-shot or frozen-probe, while MetaFormer and InternImage are full fine-tunes with metadata. IDLE-OO camera-trap (53.9) and per-site 546-trap (84.3) figures use different class sets. RealBirdID overlap (56.5 %) means public numbers flatter BioCLIP. No cross-protocol comparison is presented as like-for-like.

**Leakage.** All recommended splits are group-, site- and time-level, with audits; image-level splits are rejected.

**Unsupported operators.** Building in the simulator is not running on the device. STFT and Log build but are absent from the device lists. exNorm and Gather fall back to the CPU. RV1106B lacks LSTM, Pow and SDPA. Per-layer timing is unavailable even on the device.

**Quantization degradation.** All cosines come from six out-of-domain crops with ImageNet weights. Fine-grained heads are plausibly more sensitive than ImageNet; post-quantization recalibration is required.

**Memory and concurrency.** The 256 MB part is mandatory. Camera + NPU + JPEG concurrency is undemonstrated and is rank-1 in the prototype plan.

**PCB complexity and hidden circuitry.**
- The SoM needs its own buck, and this is now included.
- The compute-integration model omitted the microSD card ($5 E), now added.
- The custom board's camera rails (2.8/1.8/1.2 V LDOs) sit inside an estimated passives lump and may be under-counted.
- ESD on external connectors (left unpopulated on Luckfox boards) is included.
- The B mainboard needs four layers for the MIPI run.

**Manufacturing costs.** There is no live quote, and fab carries ±35 %. Duty is a scenario value. Sensors placed by JLCPCB are dutiable at Digi-Key prices, which is conservative.

**Availability.** See the procurement table above.

**Sponsorship.** Nothing is secured. FIP works only through PCBWay's own (estimated) pricing. Duty on free goods is assumed payable on full value.

**Temperature integrity.** The passive tip, no on-board SHT45, sideways duct siting, tach monitoring and Env-Core-only reading are in every configuration. The fan's −10 °C rating is a real winter risk. The lean variants are class A? until tested.

**Security and privacy.** ATECC608B signing gives tamper evidence after capture, not prevention. Person filtering happens before upload. The C6 gets Secure Boot v2 and flash encryption after EVT. RV1106 secure boot is undocumented. The BirdNET acceptable-use guidance (no poaching, no covert surveillance) is honoured.

**Scientific validity.** Priors are stored separately. The protected stream and audit stream are kept. Fusion numbers are simulations only.

**Originality.** Prior art is named for every component, and claims are limited to evaluated integrations.

**Cited numbers were re-run.** The fast scripts reproduced their saved outputs exactly: electronics BOM, compute integration, cost floor, acoustic budget, backend budget, training budget, fusion simulation (31.8 s) and benchmark self-test (all 12 checks pass). The edge-model budget re-run matched for MNv4-Conv-S and EfficientNet-Lite0.

### Key uncertainties

Several numbers remain open:
- the absolute accuracy of any model on FWP imagery;
- RV1106 latency;
- the intraclass correlation of frames within tracks (0.6 is assumed);
- per-site encounter rates;
- Luckfox FCC status;
- Core1106 lead times;
- Pico Zero header audio pin exposure;
- the ESP-Hosted driver on the Luckfox kernel;
- the eBird data-use terms for a frequency prior;
- whether the incentive system is "commercial" under CC NC.

The A total could move by roughly ±$25 at 40 units.

## 24. Reproducible artifacts

The accompanying code package (*Wildlife AI and custom PCB codesign code.zip*) holds every script, CSV, log and small artifact behind this report. Its README lists, for each script:
- the result it reproduces;
- dependencies and versions: rknn-toolkit2 2.5.0 (Python ≤3.12; 3.11 used), TPU-MLIR 1.7 (Python 3.10, yanked-dependency and bundled-glibc caveats), esp-ppq 1.3.15, torch 2.15.0+cpu, timm 1.0.31, fvcore 0.1.5, numpy 2.4.6/2.5.3, scipy 1.18.1;
- seeds (fusion and benchmark 20261129; conversion calibration 0; dataset synthetic 7);
- run commands, runtimes and limitations.

| Script | Reproduces | Runtime |
|---|---|---|
| `fwp_codesign_assembly.py` | §15–§17 totals, blocks, sponsorship, Pareto, target feasibility, reconciliation | <1 s |
| `fwp_cost_floor.py`, `electronics_bom.py`, `pcb_mfg_cost_model.py`, `compute_integration_cost.py` | Source line items and earlier totals (§11–§16) | <1 s each |
| `convert_rknn.py`, `convert_tpumlir.py`, `convert_espdl.py`, `make_matrix.py`, `run_all.sh`, `run_followup.sh` | §9 sandbox conversions and matrix | minutes per model |
| `edge_model_budget.py` | §5 params, MACs, memory, roofline estimates | ~10 s per two models |
| `acoustic_compute_budget.py` | §6 compute and duty cycles | <1 s |
| `multiframe_fusion_sim.py` | §7 simulations | ~32 s |
| `benchmark_tools.py` | §19 statistics, leakage audit, sample sizes | ~33 s |
| `backend_compute_and_power.py`, `training_budget.py` | §3–§4 and §18 budgets | <1 s |
| `dataset_prep_template.py` | §8 counts, deduplication and splits | seconds (synthetic) |

Files over 20 MB, all ONNX weights, calibration images and tensors, TPU-MLIR intermediates, ESP-DL debug dumps and compiled binaries other than the RV1106 normal-quantization `.rknn` set are excluded. That is 1,179 files and ≈1.46 GB, each listed with its regeneration command.

## Conclusion

**The deepest lever in this project is the evaluation design, not any model or chip.** Biophilia's advantage over BioCLIP 2.5 comes from a viewpoint BioCLIP has never seen, labels tied to provenance, correlation-aware evidence fusion and a test set nobody else can have trained on, and every one of those is lost the moment test images leak into public archives, frames are counted as independent, or a prior is baked into the data meant to test it. The co-design result is equally sobering on hardware: once a verified Core1106 costs more than a complete dev board, the "custom PCB saves money" premise fails at 40 units. The carrier's real value is reliability, strict ESN identity and a clean upgrade path rather than dollars, and the price floor is set by the outdoor measurement stack, not by silicon.

The highest-value experiments, in order of value per dollar, are a day of `eval_perf` and camera-plus-NPU concurrency testing on two $43 boards (the only missing number that could still change the platform); the Env Core, passive-tip and fan cold-start tests that guard the non-negotiable temperature record; confirming the Perch Kaggle licence and starting teacher labelling, since November's licence changes opened a fully permissive acoustic path for the first time; sealing the held-out sites before the first install, because no later effort can recover an unbiased test set; and an afternoon spent on the NextPCB application, the one sponsorship that could cover components.
