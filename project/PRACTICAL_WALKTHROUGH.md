# Practical implementation walkthrough

This is step-by-step guidance, not completed solution code. 1,000 NYC 311 records with only non-address columns; one source snapshot, deterministic mutated batches, no production ingestion or orchestration infrastructure.

## Phase 0 — make inputs ready
Inspect unique_key as string, not a number. Compare nullable closed_date with required created_date. Add an optional column to working copy only. Complete [source manifest](../data/metadata/SOURCE_MANIFEST.md); record file hashes, field mapping and baseline counts before selecting evaluation examples.

### First practical check: confirm column contract
After acquisition, run:

```sh
python -c "import csv; r=csv.DictReader(open('data/raw/nyc311_sample.csv',encoding='utf-8-sig')); print(r.fieldnames); print(next(r))"
```

If alternative portal export has human-readable titles, map only seven required source fields and record names; discard address and other fields before use. Verify expected header list in contract_template.json, then inspect missing closed_date (allowed). Start with C01, C02 and C04: baseline, missing required field, additive optional field. Copy raw to working area; mutate copies and never overwrite accepted output from a rejected batch.

## Phase 1 — Prepare

Acquire confined CSV and record source/hash. Profile columns and data, verify unique_key and parse dates. Establish contract distinguishing observed source quality exceptions from injected defects.

**Checkpoint:** Inspect unique_key as string, not a number. Compare nullable closed_date with required created_date. Add an optional column to working copy only.

## Phase 2 — Design

Define required fields/types, allowed extra optional columns, nonnull keys, uniqueness and timestamp rules. Use supplied template but fill actual policy; do not hard-code dynamic category list without justification.

**Checkpoint:** Save decisions and working artefact; verify one example independently.

## Phase 3 — Build and execute

Generate one controlled modified copy per mutation case (do not mutate raw source). Keep clean control and record expected disposition.

**Checkpoint:** Record commands, settings and raw evidence before scoring.

## Phase 4 — Validate and compare

Write validator that rejects breaking schema, quarantines invalid rows with reasons and only promotes approved records; additive optional fields pass according to policy. Prevent overwriting approved output on failed batch.

**Checkpoint:** Reconcile actual vs expected including failures; retain denominators.

## Phase 5 — Review and hand over

Run all 12 fixtures and 3 original, add CI command with local pytest fallback. Reconcile counts and document compatible vs breaking decisions.

**Checkpoint:** Link to evidence and write honest stakeholder decision with limitations.


## Metrics
fixture match rate=expected disposition matches / executed; quarantine row count; accepted+quarantine reconciliation for parseable batch; bad promotion count target 0.

| ID | Acceptance evidence |
| --- | --- |
| AC1 | 12 supplied + 3 original cases run; all known breaking cases fail or quarantine under documented policy. |
| AC2 | Optional additive column succeeds; clean control retains expected rows after baseline issues separately accounted for. |
| AC3 | Accepted + quarantined = examined rows where structurally readable; unreadable batches separately rejected; invalid batch cannot overwrite accepted output. |
| AC4 | Contract test command reproducible locally, no full raw dataset committed; explain schema drift vs record-level data quality. |


Save clean rerun instructions. If criterion unmet, report gap rather than claim readiness.
