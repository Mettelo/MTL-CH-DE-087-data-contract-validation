# Data dictionary — initial contract

**Grain and source:** Real NYC service request records, plus supplied mutation plan. Restricted fields only, no exact addresses or personal details.

**Expected fields:** unique_key (text ID), created_date, closed_date (nullable), agency, complaint_type, status, borough; actual dates and values confirm from source.

Confirm the actual source columns and types. Complete this table for every required and derived field before implementation.

| Observed field | Meaning / unit | Source type | Working type | Null / unknown rule | Key / join role | Non-sensitive example |
|---|---|---|---|---|---|---|
| | | | | | | |

Profile counts, unique keys, missingness, unexpected types and exclusions. Distinguish source baseline exceptions from injected defects. Test oracle fields are never model inputs. See [metric definitions](../project/ACCEPTANCE_CRITERIA.md).
