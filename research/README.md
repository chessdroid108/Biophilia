# Research index

Status as of 2026-11-29 (New Jersey local date). Preserve original reports unchanged; place corrections and evidence limitations in the workstream README. Reports do not override confirmed project requirements.

| Workstream | Research status | Archive |
| --- | --- | --- |
| Passive cooling and intervention engineering | Initial investigations archived; deferred | [Eight reports and reliability register](passive-cooling/README.md) |
| Environmental sensing and instrumentation | Initial research complete; physical validation pending | [Two reports](environmental-instrumentation/README.md) |
| Low-cost Full Wildlife Probe engineering | Initial research complete; prototype validation pending | [Report](wildlife-probe-engineering/README.md) |
| Wildlife AI and PCB co-design | Report received; model and hardware validation pending | [Report](wildlife-ai-pcb-codesign/README.md) |
| Ecological Intelligence | Initial research complete; original simulation code unavailable; independent validation pending | [Original PDF and reliability register](ecological-intelligence/README.md) |
| Product research and development | Initial Deep Research complete; stakeholder validation and detailed design pending | [Original Markdown export and reliability register](product-development/README.md) |
| Environmental economics, mechanism design and decentralized finance | Research assignment prepared | No final report yet |
| Radical hardware cost reduction | New research assignment prepared | No final report yet |
| Flagship interventions and community deployment | Planning/field validation pending | No final report yet |

## Computational archive inventory

The three original ZIP packages exist as project attachments but could not be transferred through the current repository connector. Their intended repository paths and SHA-256 fingerprints are documented in the workstream READMEs. Add them unmodified with normal Git, subject to redistribution/license checks. Do not mistake a manifest for an uploaded artifact.

The initial environmental sensing report mentions scripts from its original research environment, but no separate original code ZIP for that report is in the available inventory. The Ecological Intelligence report's six original simulations cannot currently be reproduced from retained artifacts. A preliminary Gemini product response was explicitly identified as standard chat without live research and is not archived as a completed investigation.

## Governing decisions

- Every FWP must support high-accuracy outdoor air temperature and autonomous local wildlife detection, tracking and classification, with independently useful acoustic monitoring; backend verification supplements local predictions.
- ESN is a functional subset of FWP, not necessarily identical electronics.
- Aim for 30–40 FWPs initially, subject to physical validation, manufacturing and funding. No deployment or sponsor commitments are implied.
- Cost reduction is open architecture research; earlier BOMs are conditional, not fundamental lower bounds.
- Distinguish monitoring contributions, verified stewardship actions, and scientifically attributable outcomes.
- Do not report modeled benefits or unverified simulation metrics as achieved environmental outcomes.

## Archive convention

Each workstream has a README describing status and evidence limitations, numbered original reports, and an `artifacts/` directory for original computational packages when available. Keep new research separate from production code, and avoid committing private operational records, credentials, or sensitive site data to this public repository.
