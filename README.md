# Automated Data Contract Validation

**MTL-CH-DE-087 · Mettelo Industry Challenge · Data engineering / DevOps · Intermediate · 7–10 days (12–20 hours) · Independent or optional peer review**

## Business problem
Changes in upstream CSV fields, types, nullability and keys can invalidate reporting. Failing data should be identified before being promoted into an approved layer.

**Scenario:** A simulated municipal service analytics platform. **Decision owner:** Data platform owner. Fictional professional assignment, not a live commission.

## Decision
Can a repeatable contract gate reject breaking input changes while allowing explicitly compatible changes?

## Scope
1,000 NYC 311 records with only non-address columns; one source snapshot, deterministic mutated batches, no production ingestion or orchestration infrastructure.

## Start here
- **[Participant checklist — follow in order](project/PARTICIPANT_CHECKLIST.md)**: input validation, work sequence, evidence contract and success gate. 
- [Data download and access guide](data/DOWNLOAD_GUIDE.md) — exact files, direct and alternative routes, local paths, rights and data readiness checks.
- [Getting started](project/GETTING_STARTED.md) — prerequisites, setup and first checkpoint.

**Data ready to use:** [nyc311_sample.csv](data/raw/nyc311_sample.csv). Download the whole repository via **Code → Download ZIP**, extract it, and run `python scripts/check_inputs.py` from the extracted folder. 1,000 distinct NYC 311 service requests for 1 January 2025; seven required columns only; 110,612 bytes. Original `erm2-nwe9.csv` retained unchanged. See [data readiness](data/READINESS_STATUS.md) and [download guide](data/DOWNLOAD_GUIDE.md).

**Data:** Real NYC service request records, plus supplied mutation plan. Restricted fields only, no exact addresses or personal details.

- Publisher fallback: [NYC 311 scoped CSV](https://data.cityofnewyork.us/resource/erm2-nwe9.csv?%24select=unique_key,created_date,closed_date,agency,complaint_type,status,borough&%24where=created_date%20%3E%3D%20%272025-01-01T00%3A00%3A00%27%20and%20created_date%20%3C%20%272025-01-02T00%3A00%3A00%27&%24order=unique_key&%24limit=1000) — [alternative](https://data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2020-to-Present/erm2-nwe9); save as `data/raw/nyc311_sample.csv`.
- [mutation_cases.csv](data/samples/mutation_cases.csv)
- [contract_template.json](data/samples/contract_template.json)

**Prerequisites:** Python/SQL, types, testing, CI concepts.

**Tools:** Python 3.11+, pandas/Pandera or stdlib CSV, pytest, optional GitHub Actions. No paid account.

**First checkpoint:** Inspect unique_key as string, not a number. Compare nullable closed_date with required created_date. Add an optional column to working copy only.

## What to do
1. Acquire confined CSV and record source/hash. Profile columns and data, verify unique_key and parse dates. Establish contract distinguishing observed source quality exceptions from injected defects.
2. Define required fields/types, allowed extra optional columns, nonnull keys, uniqueness and timestamp rules. Use supplied template but fill actual policy; do not hard-code dynamic category list without justification.
3. Generate one controlled modified copy per mutation case (do not mutate raw source). Keep clean control and record expected disposition.
4. Write validator that rejects breaking schema, quarantines invalid rows with reasons and only promotes approved records; additive optional fields pass according to policy. Prevent overwriting approved output on failed batch.
5. Run all 12 fixtures and 3 original, add CI command with local pytest fallback. Reconcile counts and document compatible vs breaking decisions.

Follow [practical walkthrough](project/PRACTICAL_WALKTHROUGH.md) and [requirements](project/REQUIREMENTS.md).

## Deliverables
| ID | Submission path | Required contents |
| --- | --- | --- |
| D1 | config/data_contract.json; data/metadata/SOURCE_MANIFEST.md | Versioned schema, decisions and source profile. |
| D2 | src/; tests/; requirements.txt | Executable validator, quarantine and promotion gate. |
| D3 | outputs/case_results.csv; outputs/quarantine.csv; outputs/reconciliation.csv | 15+ case evidence, expected/actual status, reason counts, no raw addresses. |
| D4 | reports/contract_handover.md | CI/local commands, version policy, failure recovery and sample scope. |

See [detailed handover requirements](project/DELIVERABLES.md) and [exact output fields and blank schemas](templates/OUTPUT_CONTRACT.md). An editable application, code or workbook and actual test evidence are required; screenshots alone do not qualify.

## Success criteria
| ID | Acceptance evidence |
| --- | --- |
| AC1 | 12 supplied + 3 original cases run; all known breaking cases fail or quarantine under documented policy. |
| AC2 | Optional additive column succeeds; clean control retains expected rows after baseline issues separately accounted for. |
| AC3 | Accepted + quarantined = examined rows where structurally readable; unreadable batches separately rejected; invalid batch cannot overwrite accepted output. |
| AC4 | Contract test command reproducible locally, no full raw dataset committed; explain schema drift vs record-level data quality. |


**Metrics:** fixture match rate=expected disposition matches / executed; quarantine row count; accepted+quarantine reconciliation for parseable batch; bad promotion count target 0.

Targets are assessment/pilot criteria, not achieved outcomes. A transparent below-target evaluation can satisfy the challenge if evidence is complete and release is not recommended. See [acceptance criteria](project/ACCEPTANCE_CRITERIA.md) and [rubric](project/ASSESSMENT_RUBRIC.md).

## Suggested schedule
Session 1: open and inspect bundled data; sessions 2–3: implement minimum workflow; sessions 4–5: test/reconcile; final session: recommendation, demo and self-assessment.

## Resources
- [NYC terms](https://data.cityofnewyork.us/stories/s/Terms-of-Use/k9k7-3cje)
- [Socrata API docs](https://dev.socrata.com/docs/queries/)
- [Pandera docs](https://pandera.readthedocs.io/)
- [GitHub Actions docs](https://docs.github.com/en/actions)

## Submission
Use your own delivery repository; preserve this master. Follow [submission template](templates/FINAL_SUBMISSION.md) and [troubleshooting](resources/TROUBLESHOOTING.md). No paid service is required. This is a brief and starter pack, not a completed solution.
