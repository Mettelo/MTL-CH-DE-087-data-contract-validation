# Exact submission output contract

Minimum required output fields and grain. CSV UTF-8 headers, JSONL one JSON object per line; rates 0–1 unless labelled percent; missing values blank/null with reason. These templates are not answers. Populate actual results. Other D1–D4 files in [deliverables](../project/DELIVERABLES.md) remain required.

| Output path | Required keys/columns | Grain |
| --- | --- | --- |
| outputs/case_results.csv | case_id,mutation,expected_disposition,actual_disposition,pass,input_rows,accepted_rows,quarantined_rows,rejected_batch,approved_hash_before,approved_hash_after,reason | 15+ rows; N/A for unreadable batches |
| outputs/quarantine.csv | case_id,source_row_id,unique_key,reason_code,reason_detail | one row per quarantined row/reason; no addresses |
| outputs/reconciliation.csv | case_id,parseable,input_rows,accepted_rows,quarantined_rows,count_difference,promotion_status | distinct quarantined rows; counts reconcile |


## Review
15+ cases, compatible additive accepted, breaking change rejected/quarantined as expected, zero bad promotions, parseable row counts reconcile; distinguish unreadable batch rejection from row quarantine.

Report scope, data and licence, methodology, measured results, failed checks, limitations and evidence-backed recommendation. Record actual tool version and rerun command. For source-restricted derived files provide reproducible build plus small approved evidence rather than republishing.
