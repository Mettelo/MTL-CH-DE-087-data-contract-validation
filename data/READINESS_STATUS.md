# Data-readiness review — 30 December 2026

**Status:** Local fixtures verified; external source acquisition pending on participant machine.

```text
BLOCKED data/raw/nyc311_sample.csv : missing/empty
OK data/samples/mutation_cases.csv records: 12
OK data/samples/contract_template.json records: 1
Input checks: 2 of 3 passed; format/fields/count only.
```


The official API responses could not be retrieved by the review tool; this does not establish that the source is unavailable to participants. Use the [download guide](DOWNLOAD_GUIDE.md) direct or publisher fallback and rerun the readiness check. Do not begin without opening all mandatory inputs.

This verifies source format, expected fields and counts only, not the participant's implementation, model performance, production fitness or all software installs. Record your own hashes and scope in the source manifest.
