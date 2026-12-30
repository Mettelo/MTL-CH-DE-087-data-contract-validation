# Download and access guide

Start here before implementation. Source links are publisher-listed or constructed from official documented API queries. Not every binary/API endpoint has been end-to-end downloaded by Mettelo; open and check actual inputs before commencing.

## Recommended acquisition and readiness

[Latest data-readiness review](READINESS_STATUS.md) — verified checks and outstanding external transfer status.


Live publisher dataset is required; if request fails use alternative in data guide. No unrelated substitutes. Run `python scripts/check_inputs.py --download` from repository root. The optional helper checks format, field names, minimum record counts and hashes without overwriting. --download attempts only the listed official endpoints and does not certify availability. --prepare copies/builds local publisher inputs. See [participant checklist](../project/PARTICIPANT_CHECKLIST.md). When actual source cannot open, stop and use documented publisher alternatives.

## Required inputs
Real NYC service request records, plus supplied mutation plan. Restricted fields only, no exact addresses or personal details.

### Included starter files (no third-party data download needed for these)
- [mutation_cases.csv](samples/mutation_cases.csv)
- [contract_template.json](samples/contract_template.json)

Click a file → Download raw file or clone/download ZIP of repository. Keep originals read-only; expected results are evaluation oracles, never model inputs. The fictional fixtures are not actual company data.

### NYC 311 scoped CSV

[Direct download or API](https://data.cityofnewyork.us/resource/erm2-nwe9.csv?%24select=unique_key,created_date,closed_date,agency,complaint_type,status,borough&%24where=created_date%20%3E%3D%20%272025-01-01T00%3A00%3A00%27%20and%20created_date%20%3C%20%272025-01-02T00%3A00%3A00%27&%24order=unique_key&%24limit=1000) · [Alternative official route](https://data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2020-to-Present/erm2-nwe9)

Portal → View Data → filter Created Date to 1 January 2025; select Unique Key, Created Date, Closed Date, Agency, Complaint Type, Status, Borough; export CSV only after reducing data. If portal export offers all columns, use API route or immediately remove all other fields locally; do not publish full rows. Record count and sort.

Save to `data/raw/nyc311_sample.csv`. Browser text response: save actual file, not a web page. In repository root run:

```sh
curl -L --fail --retry 3 "https://data.cityofnewyork.us/resource/erm2-nwe9.csv?%24select=unique_key,created_date,closed_date,agency,complaint_type,status,borough&%24where=created_date%20%3E%3D%20%272025-01-01T00%3A00%3A00%27%20and%20created_date%20%3C%20%272025-01-02T00%3A00%3A00%27&%24order=unique_key&%24limit=1000" -o "data/raw/nyc311_sample.csv"
```

On Windows use `curl.exe`. Rights: NYC Open Data terms apply; link to publisher, use selected columns, no republishing before rights verified.


## Where to go and what to do
1. Create `data/raw/` and `data/processed/` locally if missing. Download each required file using the exact route above; do not download an entire national dataset or repository unnecessarily. If an official ZIP is offered, extract it locally before opening files.
2. Check content: CSV → spreadsheet or Python csv reader; JSON → JSON parser, JSONL → one JSON object per line; SQLite → DB Browser or Python sqlite3, confirm schema. If file contains HTML or login/error screen, retry the alternative publisher route. For GitHub text files select Download raw file.
3. If the direct URL fails use the indicated publisher route with the same release, date, fields and scope; never silently substitute unrelated or differently dated data. Verify byte size, actual extension and first five records (or fixture entries).
4. Record source URL, acquisition date, exact source edition, filename, bytes, SHA-256, rights, observed counts and baseline anomalies in [source manifest](metadata/SOURCE_MANIFEST.md). Windows: `Get-FileHash path -Algorithm SHA256`; macOS/Linux: `shasum -a 256 path`.
5. **First successful checkpoint:** Inspect unique_key as string, not a number. Compare nullable closed_date with required created_date. Add an optional column to working copy only.

**Fields to inspect:** unique_key (text ID), created_date, closed_date (nullable), agency, complaint_type, status, borough; actual dates and values confirm from source.

If all official routes fail, stop and report exact source/filename, URL, error, date and attempts to Mettelo. Do not invent data or claim success. See [troubleshooting](../resources/TROUBLESHOOTING.md).

## Reuse and attribution
- NYC 311 scoped CSV: NYC Open Data terms apply; link to publisher, use selected columns, no republishing before rights verified.
Do not publish full external raw datasets or model weights without verified licence and approval. Keep synthetic data clearly identified. Model/tool licensing is separate from data rights. See [source register](SOURCE_REGISTER.md).
