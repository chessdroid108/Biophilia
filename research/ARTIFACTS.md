# Binary artifact inventory — 1 December 2026

All listed original files exist in the project attachment inventory, with local SHA-256 verification. Following redistribution/rights inspection on 1 December 2026, **four approved files are committed unmodified** and **two clearly labeled approved derivatives** are committed in place of original archives containing third-party model weights or raw supplier HTML. The two excluded original archives (`wildlife-ai-pcb-codesign-code.zip` and `oem-fwp-artifacts.zip`) remain retained privately with their original SHA-256 hashes preserved below. The EI PDF already in Git is not outstanding. The product Markdown export is already archived, and its native PDF export is now committed alongside it.

## Committed artifacts

| Committed repository path | Status | Bytes | SHA-256 |
| --- | --- | ---: | --- |
| environmental-instrumentation/artifacts/low-cost-instrumentation-code.zip | Committed unmodified (includes public NASA POWER, US EIA, and JRC PVGIS-ERA5 inputs for 40.5 N, 74.45 W) | 8010993 | c77fb955f106337880844ecccab7cdc65a752732dc2e50c3dabb656df2d75a74 |
| wildlife-probe-engineering/artifacts/low-cost-fwp-code.zip | Committed unmodified (includes public NASA POWER inputs for 40.5 N, 74.45 W) | 1832160 | 8fe0e023cff944089f79110ff35fa2d24c7ddb1b2eb41e64cf1b09ac1c87750d |
| wildlife-ai-pcb-codesign/artifacts/wildlife-ai-pcb-codesign-code-approved-no-weights.zip | Committed approved derivative (excludes 14 compiled `.rknn` model weight files; adds `DERIVATIVE_NOTICE.md`) | 2293152 | 8530863296ab9c302f2bc89a5fa70c3ee8a582858abc02086343c2dee59aae66 |
| hardware-cost-reduction/artifacts/oem-fwp-artifacts-approved-no-raw-html.zip | Committed approved derivative (excludes 58 raw supplier HTML/JS/challenge snapshots; adds `DERIVATIVE_NOTICE.md`) | 699458 | bd03f085a98ad139bd6fcde03b302a8c6ec95f1608ed2f3af7037799f80829bc |
| environmental-finance/artifacts/environmental-finance-code.zip | Committed unmodified | 14995165 | e2f3635a83ccad043f0b320423b6c9ef05be094205887ca5ce876b693bc63d52 |
| product-development/Biophilia Product Differentiation Strategy.pdf | Committed unmodified | 4045625 | e21830ba0aa2b20a8b0c25d467fc31d5731e39de7420f22c3500294c4e03747b |

## Privately retained originals excluded from public Git

| Original attachment / intended path | Original bytes | Original SHA-256 | Exclusion reason |
| --- | ---: | --- | --- |
| wildlife-ai-pcb-codesign/artifacts/wildlife-ai-pcb-codesign-code.zip | 44697816 | e8200ad839b4d3fbed3e5f883d0e3cc9d343bb34d1d6040bfe99c1afe368041f | Bundles 14 compiled `scripts_ai_pcb/rknn_out_normal/rv1106/*.rknn` binaries containing third-party pretrained model weights (including `mobileone_s0` and `mobilevitv2_050` under Apple Sample Code / cvnets licenses and other unverified weight cards); regenerable via `convert_rknn.py`. |
| hardware-cost-reduction/artifacts/oem-fwp-artifacts.zip | 2401064 | 4991334f55c1096b93470031e52d4f6ad3a818f0ae9c186441e9ed0194469472 | Bundles 58 raw third-party commercial supplier web snapshots (`artifacts/cost_model/raw_price_checks/*`: 37 `.html`, 2 `.js`, 5 Cloudflare HTML `.json`; `artifacts/environmental_peripheral/raw/lcsc/*.html`: 14 `.html`). Extracted price CSVs and scripts are retained in the approved derivative. |

Paths relative to research/. Original EI six experiments code/raw outputs unavailable; no initial sensing separate archive. Direct GPT report code excerpt incomplete. Generated context/ZIP bundles are derived distribution copies, not new research. Do not force push; keep original hashes unaltered.
