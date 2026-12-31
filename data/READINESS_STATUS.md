# Data-readiness review — 31 December 2026

**Status: PASS — verified bundled mandatory inputs (3/3).**

1,000 distinct NYC 311 service requests for 1 January 2025; seven required columns only; 110,612 bytes. Original `erm2-nwe9.csv` retained unchanged.

**Start:** [nyc311_sample.csv](raw/nyc311_sample.csv). Open these files directly or download and extract the repository ZIP, then run `python scripts/check_inputs.py`. No separate publisher download needed. The original publisher-named uploads remain available; use the canonical filenames for project work.

```text
OK data/raw/nyc311_sample.csv records: 1000 bytes: 110612 sha256: 663e9b8cd17f1a662a1fa3900be38cb7520ca048f54150f08ec05224b6cbb3a3
OK data/samples/mutation_cases.csv records: 12 bytes: 872 sha256: a2b5c1dbcdf7157f08b088184755930caf95acb1caa20d50cd3cb311e9c74e20
OK data/samples/contract_template.json records: 1 bytes: 787 sha256: 2db220cfbe6ac19b13c6250fec7caee23e13d8d6d3599c9536a3f64411105280
Input checks: 3 of 3 passed; format/fields/count only.
```

Scope and content checks: 1,000 distinct NYC 311 service requests for 1 January 2025; seven required columns only; 110,612 bytes. Original `erm2-nwe9.csv` retained unchanged.

Attribution: NYC Open Data, 311 Service Requests from 2020 to Present, scoped via Socrata. Attribute NYC Open Data and retain its terms; no address or identifying contact fields in this extract.

Verified against the uploaded snapshots, not a fresh live publisher request. Input validation is not proof of participant deliverables, model performance, software installation or unrestricted public redistribution. See [download guide](DOWNLOAD_GUIDE.md) for official fallback routes.
