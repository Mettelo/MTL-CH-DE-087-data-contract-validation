# Source manifest — complete locally before analysis

| Source / fixture | Official URL or local path | Edition / commit | Retrieved UTC | Actual filename | Bytes | SHA-256 | Licence / attribution | Observed rows | Fields and units | Redistribution decision |
|---|---|---|---|---|---:|---|---|---:|---|---|
| | | | | | | | | | | |

- [ ] Every required file opens correctly.
- [ ] At least five source or fixture records inspected.
- [ ] Actual counts, fields, missingness and scope recorded.
- [ ] Rights, attribution, versions and hash recorded.
- [ ] First checkpoint: Inspect unique_key as string, not a number. Compare nullable closed_date with required created_date. Add an optional column to working copy only.
- [ ] Any unresolved download blocker reported with exact route and error.

## Mettelo verified baseline (31 December 2026)
1,000 distinct NYC 311 service requests for 1 January 2025; seven required columns only; 110,612 bytes. Original `erm2-nwe9.csv` retained unchanged.

NYC Open Data, 311 Service Requests from 2020 to Present, scoped via Socrata. Attribute NYC Open Data and retain its terms; no address or identifying contact fields in this extract.

See [readiness report](../READINESS_STATUS.md) for exact SHA-256, byte counts and verification results. Participant should record actual acquisition date and local hash; publisher metadata remains in original archive where supplied.
