# Shared Biophilia interoperability contract — provisional v0.1

Two independent Claude Research sessions are implementing Wildlife AI and Ecological Intelligence concurrently. Use this identical initial interface in both. Document extensions and migration needs rather than silently changing definitions. Supply machine-readable schemas and example fixtures. Use UTF-8 JSON or JSON Lines for interchange and Parquet for bulk analytical storage where appropriate.

## Common conventions
- Every record carries `schema_version`, a stable opaque identifier, provenance and creation timestamp.
- Timestamps use ISO 8601 UTC; preserve relevant local timezone metadata separately.
- Coordinates use WGS84 / EPSG:4326 for interchange, explicitly longitude–latitude. Use an appropriate projected CRS with documented units for spatial calculations.
- Exact residential coordinates, identities and sensitive wildlife locations are private by default. Public geography is appropriately aggregated or obscured; aggregation alone does not guarantee anonymity.
- Missing values are null with explicit quality or missingness information, never fabricated zeros.
- Taxa use a namespaced authority identifier, taxonomy version, scientific name and rank.
- Predictions identify model version, source evidence, uncertainty and calibration status.
- Numeric measurements carry explicit units; distinguish simulated, measured, remotely estimated and manually entered values.

## Core record families
- **Site:** `site_id`, restricted location reference, habitat/context metadata, privacy classification, consent reference, applicable validity dates.
- **Device:** `device_id`, `site_id`, device type, hardware version, firmware version, calibration references, active intervals.
- **Survey effort:** `effort_id`, `site_id`, `device_id`, modality, start/end timestamps, sampling policy, trigger reason, known inclusion probability where applicable, camera pose/FOV where applicable, observed duration, usable duration, quality flags.
- **Wildlife encounter:** `encounter_id`, `site_id`, `device_id`, related effort identifiers, observation interval, modality, evidence references, taxonomic candidates, confidence or probability representation, abstention status, model version, quality flags. Preserve visual and acoustic evidence independently; encounter association is an inference, not automatically a fact.
- **Environmental measurement:** `measurement_id`, `site_id`, `device_id`, timestamp or interval, variable, value, unit, calibration identifier, measurement uncertainty where justified, quality flags, observation conditions and provenance. Use explicit SI-compatible units (degrees Celsius, pascals, lux, percentage relative humidity).
- **Property profile:** `profile_id`, `site_id`, profile version, environmental features, source datasets, observation dates, uncertainty, constraints, missingness and privacy classification.
- **Intervention assessment:** `assessment_id`, profile reference, intervention identifier/version, eligibility, predicted outcomes with units, assumptions, uncertainty, cost estimates, evidence level, contraindications and verification requirements.
- **Verified intervention record:** `intervention_event_id`, relevant assessment and site references, action type, implementation date, verification evidence, persistence status, funding reference and evidence classification.

Raw detection counts must not be exposed as population estimates. Predicted intervention benefits must not be represented as measured outcomes. Prepare a small shared fixture set and documented schema evolution strategy.

Wildlife AI owns the Site, Device, Survey Effort, Wildlife Encounter and wildlife prediction interfaces for this assignment. Ecological Intelligence owns the Environmental Measurement, Property Profile, Intervention Assessment and Verified Intervention interfaces and consumes wildlife/effort records. Implement minimal adapters for the other record families. These ownership assignments are provisional, not permanent architectural decisions.
