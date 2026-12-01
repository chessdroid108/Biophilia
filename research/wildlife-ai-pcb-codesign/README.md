# Wildlife AI and custom PCB co-design

[Original wildlife AI and PCB co-design report](01-wildlife-ai-and-pcb-codesign.md) — original `Wildlife AI and custom PCB codesign.md`; SHA-256 `77f769c3105ec905cdb6b9c5c86654cd9886128e948ccf8b6d6e0c368535d2a7`. Preserved byte-for-byte.

## Reliability and decisions

The report contains embedded-model conversion experiments and synthetic evidence fusion, not physical device latency or field recognition accuracy. RV1106G3, NanoDet-Plus and MobileNetV4-Conv-S are candidates, not frozen specifications. Validate site/time-held-out wildlife accuracy, calibration, concurrent workloads, memory, outdoor reliability, radio compliance and model/data licenses. The latest modeled FWP costs of approximately $201–230 at 40 units remain unsatisfactory as a target; the non-compute floor applies to the modeled architecture, not every physically possible design. Separate environmental supervisor boards and identical FWP/ESN firmware or PCBAs are not requirements. The radical cost-reduction investigation should start from functional requirements.

## Computational artifacts

- Original: `Wildlife AI and custom PCB codesign code.zip` (44,697,816 bytes).
- Intended path: `artifacts/wildlife-ai-pcb-codesign-code.zip`.
- SHA-256: `e8200ad839b4d3fbed3e5f883d0e3cc9d343bb34d1d6040bfe99c1afe368041f`.
- Status: available as a project attachment; **not yet committed**. Inspect bundled model weights and third-party assets for redistribution rights before public upload.

## 30 November implementation checkpoint

[Standalone implementation handoff](implementation-handoff.md) prepared for Claude website Research, with [shared provisional contract](../shared-interoperability-contract-v0.1.md). Develop regional taxonomy, licensed media manifests, group-held-out data splits, visual and independently useful acoustic pipelines, strong adapted baselines, calibration/abstention, association-aware fusion, effort logs and edge export. Reuse existing conversion/benchmark tools. No final trained models or physical benchmarks established. Edge platform remains open; external GPU may be necessary. Report actual execution separately from code written. Original ZIP pending; see [artifact inventory](../ARTIFACTS.md).
