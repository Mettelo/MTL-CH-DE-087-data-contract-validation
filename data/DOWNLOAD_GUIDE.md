# Download and access guide

**Recommended — use the verified snapshot already included.** Open [nyc311_sample.csv](raw/nyc311_sample.csv), then choose **Download raw file**, or use **Code → Download ZIP** on the repository and extract it. No external download is needed for the mandatory data. From the extracted repository root, run `python scripts/check_inputs.py` (Python 3.11+; no additional packages). 1,000 distinct NYC 311 service requests for 1 January 2025; seven required columns only; 110,612 bytes. Original `erm2-nwe9.csv` retained unchanged. The publisher links below remain available as fallback.

## Recommended acquisition and readiness

[Latest data-readiness review](READINESS_STATUS.md) — verified checks, row counts and fingerprints.


Use the verified publisher snapshot included in the repository. If missing, use the official fallback in the data guide; no unrelated substitutes. Run `python scripts/check_inputs.py` from repository root. The helper validates the supplied snapshot without overwriting. If a canonical file is missing, use the publisher fallback below; `--download` attempts the listed official API endpoints only. See [participant checklist](../project/PARTICIPANT_CHECKLIST.md). When actual source cannot open, stop and use documented publisher alternatives.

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
1. Download and extract the repository ZIP; the canonical inputs are in `data/raw/`. Open those files first. Only if they are missing, use the official publisher fallback above; never download an entire national dataset unnecessarily.
2. Check content: CSV → spreadsheet or Python csv reader; JSON → JSON parser, JSONL → one JSON object per line; SQLite → DB Browser or Python sqlite3, confirm schema. If file contains HTML or login/error screen, retry the alternative publisher route. For GitHub text files select Download raw file.
3. If the direct URL fails use the indicated publisher route with the same release, date, fields and scope; never silently substitute unrelated or differently dated data. Verify byte size, actual extension and first five records (or fixture entries).
4. Record source URL, acquisition date, exact source edition, filename, bytes, SHA-256, rights, observed counts and baseline anomalies in [source manifest](metadata/SOURCE_MANIFEST.md). Windows: `Get-FileHash path -Algorithm SHA256`; macOS/Linux: `shasum -a 256 path`.
5. **First successful checkpoint:** Inspect unique_key as string, not a number. Compare nullable closed_date with required created_date. Add an optional column to working copy only.

**Fields to inspect:** unique_key (text ID), created_date, closed_date (nullable), agency, complaint_type, status, borough; actual dates and values confirm from source.

If all official routes fail, stop and report exact source/filename, URL, error, date and attempts to Mettelo. Do not invent data or claim success. See [troubleshooting](../resources/TROUBLESHOOTING.md).

## Snapshot provenance

1,000 distinct NYC 311 service requests for 1 January 2025; seven required columns only; 110,612 bytes. Original `erm2-nwe9.csv` retained unchanged.

NYC Open Data, 311 Service Requests from 2020 to Present, scoped via Socrata. Attribute NYC Open Data and retain its terms; no address or identifying contact fields in this extract.

## Reuse and attribution
- NYC 311 scoped CSV: NYC Open Data terms apply; link to publisher, use selected columns, no republishing before rights verified.
Do not publish full external raw datasets or model weights without verified licence and approval. Keep synthetic data clearly identified. Model/tool licensing is separate from data rights. See [source register](SOURCE_REGISTER.md).
