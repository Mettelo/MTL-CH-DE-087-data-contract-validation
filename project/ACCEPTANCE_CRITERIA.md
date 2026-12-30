# Acceptance criteria

| ID | Acceptance evidence |
| --- | --- |
| AC1 | 12 supplied + 3 original cases run; all known breaking cases fail or quarantine under documented policy. |
| AC2 | Optional additive column succeeds; clean control retains expected rows after baseline issues separately accounted for. |
| AC3 | Accepted + quarantined = examined rows where structurally readable; unreadable batches separately rejected; invalid batch cannot overwrite accepted output. |
| AC4 | Contract test command reproducible locally, no full raw dataset committed; explain schema drift vs record-level data quality. |


## Metric contract
fixture match rate=expected disposition matches / executed; quarantine row count; accepted+quarantine reconciliation for parseable batch; bad promotion count target 0.

## Procedure
1. Freeze scope and expected results before scoring. Do not feed reference answers to model/validator.
2. Execute every required case, record failure/time-out and keep full denominator.
3. Independently inspect at least five applicable source/fixture checks. For a workbook trace evidence to original input.
4. Save actual vs expected, pass/fail, evidence path and reason using [test template](../templates/TEST_RESULTS.md).
5. Clean rerun representative cases; report actual command, date and outcome. No fabricated pass.

A below-threshold model can be an honest completed evaluation; do not recommend release if target fails. Mandatory safety/source/reproducibility failures are incomplete until resolved.

## Participant completion gate

15+ cases, compatible additive accepted, breaking change rejected/quarantined as expected, zero bad promotions, parseable row counts reconcile; distinguish unreadable batch rejection from row quarantine.

Validate the [output contract](../templates/OUTPUT_CONTRACT.md). Pilot targets are decision rules, not achieved results. Retain full failure denominators.
