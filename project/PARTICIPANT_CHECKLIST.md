# Start here — participant checklist

## 1. Input setup
The mandatory data is already included. Open the repository ZIP or the individual files linked in the [download guide](../data/DOWNLOAD_GUIDE.md). External sources are fallback only.
Clone the repository or use Code → Download ZIP and extract. Open terminal in folder containing README.md. Use the verified publisher snapshot included in the repository. If missing, use the official fallback in the data guide; no unrelated substitutes.

| Required file | Format | Minimum input count/check |
| --- | --- | --- |
| data/raw/nyc311_sample.csv | csv | 1,000 |
| data/samples/mutation_cases.csv | csv | 12 |
| data/samples/contract_template.json | json | 1 |


Optional Python 3.11+ standard-library helper: `python scripts/check_inputs.py`. No packages required for this input check. It opens inputs, checks required fields/counts and prints SHA-256; never overwrites. Non-coding participants can inspect files manually. A failed input check is a blocker; follow [download guide](../data/DOWNLOAD_GUIDE.md). Complete source manifest, including licence and actual counts. 

## 2. Work sequence
Download only seven scoped NYC fields. Freeze raw source, profile duplicates/nulls and establish accepted baseline. Define required fields, types, optional additive fields, unique key and dates. Produce independent modified copies for 12 mutations plus 3 originals. Test rejection/quarantine vs promotion, comparing previous approved hash.

## 3. Deliver evidence
[Detailed deliverables](DELIVERABLES.md), [exact output contract](../templates/OUTPUT_CONTRACT.md), [acceptance criteria](ACCEPTANCE_CRITERIA.md). Submit editable work and actual test results, not just screenshots or empty templates. Record errors, never invent results.

## 4. Completion gate
15+ cases, compatible additive accepted, breaking change rejected/quarantined as expected, zero bad promotions, parseable row counts reconcile; distinguish unreadable batch rejection from row quarantine.

[Assessment rubric](ASSESSMENT_RUBRIC.md). Honest below-pilot outcomes may complete the evaluation; unresolved input, mandatory safety and reproducibility failures cannot count as passes.
