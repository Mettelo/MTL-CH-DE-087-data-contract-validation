# Data dictionary — initial contract

**Grain and source:** Real NYC service request records, plus supplied mutation plan. Restricted fields only, no exact addresses or personal details.

**Expected fields:** unique_key (text ID), created_date, closed_date (nullable), agency, complaint_type, status, borough; actual dates and values confirm from source.

## Field-level reference

unique_key: required unique string; created_date: required timestamp; closed_date: nullable timestamp not earlier than created_date; agency: nonblank; complaint_type/status/borough: source dimensions, preserve nulls with documented policy; source_note: optional added field; mutation fixture expected_disposition: oracle.

Confirm the actual source columns and types. Complete this table for every required and derived field before implementation.

| Observed field | Meaning / unit | Source type | Working type | Null / unknown rule | Key / join role | Non-sensitive example |
|---|---|---|---|---|---|---|
| | | | | | | |

Profile counts, unique keys, missingness, unexpected types and exclusions. Distinguish source baseline exceptions from injected defects. Test oracle fields are never model inputs. See [metric definitions](../project/ACCEPTANCE_CRITERIA.md).
