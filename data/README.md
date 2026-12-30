# Data acquisition

**Start with [Download and access guide](DOWNLOAD_GUIDE.md)** for file-specific steps, alternative routes and checks.

Real NYC service request records, plus supplied mutation plan. Restricted fields only, no exact addresses or personal details.

- [NYC 311 scoped CSV](https://data.cityofnewyork.us/resource/erm2-nwe9.csv?%24select=unique_key,created_date,closed_date,agency,complaint_type,status,borough&%24where=created_date%20%3E%3D%20%272025-01-01T00%3A00%3A00%27%20and%20created_date%20%3C%20%272025-01-02T00%3A00%3A00%27&%24order=unique_key&%24limit=1000) — [alternative](https://data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2020-to-Present/erm2-nwe9); filename data/raw/nyc311_sample.csv.

- [mutation_cases.csv](samples/mutation_cases.csv)
- [contract_template.json](samples/contract_template.json)

**Required fields:** unique_key (text ID), created_date, closed_date (nullable), agency, complaint_type, status, borough; actual dates and values confirm from source.

Keep originals under raw/ and working results under processed/. See [dictionary](DATA_DICTIONARY.md), [source register](SOURCE_REGISTER.md) and [manifest](metadata/SOURCE_MANIFEST.md). Use supplied fixture labels only for evaluation. No real client information. External files not bundled unless listed.
