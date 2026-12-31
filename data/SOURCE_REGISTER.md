# Source register

## Verified bundled snapshot
1,000 distinct NYC 311 service requests for 1 January 2025; seven required columns only; 110,612 bytes. Original `erm2-nwe9.csv` retained unchanged.

NYC Open Data, 311 Service Requests from 2020 to Present, scoped via Socrata. Attribute NYC Open Data and retain its terms; no address or identifying contact fields in this extract.

[nyc311_sample.csv](raw/nyc311_sample.csv)



## NYC 311 scoped CSV
- [Direct](https://data.cityofnewyork.us/resource/erm2-nwe9.csv?%24select=unique_key,created_date,closed_date,agency,complaint_type,status,borough&%24where=created_date%20%3E%3D%20%272025-01-01T00%3A00%3A00%27%20and%20created_date%20%3C%20%272025-01-02T00%3A00%3A00%27&%24order=unique_key&%24limit=1000)
- [Publisher](https://data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2020-to-Present/erm2-nwe9)
- Rights and attribution: NYC Open Data terms apply; link to publisher, use selected columns, no republishing before rights verified.


## Local fixture inventory
- [mutation_cases.csv](samples/mutation_cases.csv)
- [contract_template.json](samples/contract_template.json)

## Technical references (not data)
- [NYC terms](https://data.cityofnewyork.us/stories/s/Terms-of-Use/k9k7-3cje)
- [Socrata API docs](https://dev.socrata.com/docs/queries/)
- [Pandera docs](https://pandera.readthedocs.io/)
- [GitHub Actions docs](https://docs.github.com/en/actions)

Record actual retrieval date, hash, edition, terms, attribution and redistribution decision in [manifest](metadata/SOURCE_MANIFEST.md). Publisher listings/documented API queries are not proof of actual binary download success. Confirm each file opens; preserve original and keep external data local until rights verified.
