# Project brief

## Business problem
Changes in upstream CSV fields, types, nullability and keys can invalidate reporting. Failing data should be identified before being promoted into an approved layer.

**Scenario:** A simulated municipal service analytics platform. **Decision owner:** Data platform owner. Fictional professional assignment, not a live commission.

## Decision
Can a repeatable contract gate reject breaking input changes while allowing explicitly compatible changes?

## Scope
1,000 NYC 311 records with only non-address columns; one source snapshot, deterministic mutated batches, no production ingestion or orchestration infrastructure.

**Delivery window:** 7–10 days (12–20 hours)

## Work packages
1. Acquire confined CSV and record source/hash. Profile columns and data, verify unique_key and parse dates. Establish contract distinguishing observed source quality exceptions from injected defects.
2. Define required fields/types, allowed extra optional columns, nonnull keys, uniqueness and timestamp rules. Use supplied template but fill actual policy; do not hard-code dynamic category list without justification.
3. Generate one controlled modified copy per mutation case (do not mutate raw source). Keep clean control and record expected disposition.
4. Write validator that rejects breaking schema, quarantines invalid rows with reasons and only promotes approved records; additive optional fields pass according to policy. Prevent overwriting approved output on failed batch.
5. Run all 12 fixtures and 3 original, add CI command with local pytest fallback. Reconcile counts and document compatible vs breaking decisions.

## Outputs
| ID | Submission path | Required contents |
| --- | --- | --- |
| D1 | config/data_contract.json; data/metadata/SOURCE_MANIFEST.md | Versioned schema, decisions and source profile. |
| D2 | src/; tests/; requirements.txt | Executable validator, quarantine and promotion gate. |
| D3 | outputs/case_results.csv; outputs/quarantine.csv; outputs/reconciliation.csv | 15+ case evidence, expected/actual status, reason counts, no raw addresses. |
| D4 | reports/contract_handover.md | CI/local commands, version policy, failure recovery and sample scope. |


Out of scope: production deployment, unrelated analysis, paid services, real confidential or personal data, unsupported claims. See [acceptance](ACCEPTANCE_CRITERIA.md). A negative result is valid if honestly evidenced and release is deferred where required.
