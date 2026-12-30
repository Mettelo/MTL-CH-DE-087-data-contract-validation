# Requirements

Can a repeatable contract gate reject breaking input changes while allowing explicitly compatible changes?

## Functional
- FR1: Acquire confined CSV and record source/hash. Profile columns and data, verify unique_key and parse dates. Establish contract distinguishing observed source quality exceptions from injected defects.
- FR2: Define required fields/types, allowed extra optional columns, nonnull keys, uniqueness and timestamp rules. Use supplied template but fill actual policy; do not hard-code dynamic category list without justification.
- FR3: Generate one controlled modified copy per mutation case (do not mutate raw source). Keep clean control and record expected disposition.
- FR4: Write validator that rejects breaking schema, quarantines invalid rows with reasons and only promotes approved records; additive optional fields pass according to policy. Prevent overwriting approved output on failed batch.
- FR5: Run all 12 fixtures and 3 original, add CI command with local pytest fallback. Reconcile counts and document compatible vs breaking decisions.

## Non-functional
- Free/local tooling; versioned source/config and repeatable execution.
- Immutable inputs; source lineage, counts, rights, scope and unknowns recorded.
- Appropriate privacy, security and safety boundary in brief; no secrets or production access.
- Editable implementation and stakeholder-friendly outputs with dates/units; no screenshots-only submission.
- Do not fabricate results, remove failed tests or conflate release targets with actual results.

## Acceptance
| ID | Acceptance evidence |
| --- | --- |
| AC1 | 12 supplied + 3 original cases run; all known breaking cases fail or quarantine under documented policy. |
| AC2 | Optional additive column succeeds; clean control retains expected rows after baseline issues separately accounted for. |
| AC3 | Accepted + quarantined = examined rows where structurally readable; unreadable batches separately rejected; invalid batch cannot overwrite accepted output. |
| AC4 | Contract test command reproducible locally, no full raw dataset committed; explain schema drift vs record-level data quality. |

