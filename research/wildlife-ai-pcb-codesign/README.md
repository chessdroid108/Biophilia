# Wildlife AI and custom PCB co-design

[Original wildlife AI and PCB co-design report](01-wildlife-ai-and-pcb-codesign.md) — original `Wildlife AI and custom PCB codesign.md`; SHA-256 `77f769c3105ec905cdb6b9c5c86654cd9886128e948ccf8b6d6e0c368535d2a7`. Preserved byte-for-byte.

## Reliability and decisions

The report contains embedded-model conversion experiments and synthetic evidence fusion, not physical device latency or field recognition accuracy. RV1106G3, NanoDet-Plus and MobileNetV4-Conv-S are candidates, not frozen specifications. Validate site/time-held-out wildlife accuracy, calibration, concurrent workloads, memory, outdoor reliability, radio compliance and model/data licenses. The latest modeled FWP costs of approximately $201–230 at 40 units remain unsatisfactory as a target; the non-compute floor applies to the modeled architecture, not every physically possible design. Separate environmental supervisor boards and identical FWP/ESN firmware or PCBAs are not requirements. The radical cost-reduction investigation should start from functional requirements.

## Computational artifacts

- Original (excluded from public Git; retained privately): `Wildlife AI and custom PCB codesign code.zip` (`wildlife-ai-pcb-codesign-code.zip`, 44,697,816 bytes, SHA-256 `e8200ad839b4d3fbed3e5f883d0e3cc9d343bb34d1d6040bfe99c1afe368041f`).
- Committed approved derivative: [artifacts/wildlife-ai-pcb-codesign-code-approved-no-weights.zip](artifacts/wildlife-ai-pcb-codesign-code-approved-no-weights.zip) (2,293,152 bytes, SHA-256 `8530863296ab9c302f2bc89a5fa70c3ee8a582858abc02086343c2dee59aae66`).
- Exclusions: all 14 compiled `.rknn` model weight files under `scripts_ai_pcb/rknn_out_normal/rv1106/*.rknn` (which bundle third-party pretrained weights including `mobileone_s0` and `mobilevitv2_050` under Apple Sample Code / cvnets licenses and other unverified weight cards). All scripts, logs, per-layer accuracy analysis dumps, ESP-DL quantization parameter JSONs, TPU-MLIR calibration tables, CSVs, and `DERIVATIVE_NOTICE.md` are included; `.rknn` binaries can be regenerated via `scripts_ai_pcb/convert_rknn.py`.

## 30 November implementation checkpoint

[Standalone implementation handoff](implementation-handoff.md) prepared for Claude website Research, with [shared provisional contract](../shared-interoperability-contract-v0.1.md). Develop regional taxonomy, licensed media manifests, group-held-out data splits, visual and independently useful acoustic pipelines, strong adapted baselines, calibration/abstention, association-aware fusion, effort logs and edge export. Reuse existing conversion/benchmark tools. No final trained models or physical benchmarks established. Edge platform remains open; external GPU may be necessary. Report actual execution separately from code written. Approved derivative ZIP committed; see [artifact inventory](../ARTIFACTS.md).
