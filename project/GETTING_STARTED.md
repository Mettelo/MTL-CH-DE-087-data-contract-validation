# Getting started

## Setup
Python/SQL, types, testing, CI concepts.

**Recommended tools:** Python 3.11+, pandas/Pandera or stdlib CSV, pytest, optional GitHub Actions. No paid account.

Install [Python](https://www.python.org/downloads/) (3.11 recommended). From repository root run `python -m venv .venv`; activate with `.venv\\Scripts\\Activate.ps1` (Windows PowerShell) or `source .venv/bin/activate` (macOS/Linux). Install chosen dependencies in this environment and record actual versions in requirements.txt.
No paid AI or cloud account is required.

Create your own delivery repository or local copy. Record master commit, tool versions and scope. Do not commit weights, raw restricted data or secrets.

## First session (60–90 minutes excluding downloads/setup)
1. Read [brief](PROJECT_BRIEF.md) and [deliverables](DELIVERABLES.md).
2. Open the bundled inputs using the [download guide](../data/DOWNLOAD_GUIDE.md). Run `python scripts/check_inputs.py` from the repository root; complete the source manifest.
3. Inspect actual fields: unique_key (text ID), created_date, closed_date (nullable), agency, complaint_type, status, borough; actual dates and values confirm from source.
4. **Checkpoint:** Inspect unique_key as string, not a number. Compare nullable closed_date with required created_date. Add an optional column to working copy only.
5. Save a short evidence note with observed source counts and resolved issues; don't start implementation until required files open.

## Recommended sequence
1. Acquire confined CSV and record source/hash. Profile columns and data, verify unique_key and parse dates. Establish contract distinguishing observed source quality exceptions from injected defects.
2. Define required fields/types, allowed extra optional columns, nonnull keys, uniqueness and timestamp rules. Use supplied template but fill actual policy; do not hard-code dynamic category list without justification.
3. Generate one controlled modified copy per mutation case (do not mutate raw source). Keep clean control and record expected disposition.
4. Write validator that rejects breaking schema, quarantines invalid rows with reasons and only promotes approved records; additive optional fields pass according to policy. Prevent overwriting approved output on failed batch.
5. Run all 12 fixtures and 3 original, add CI command with local pytest fallback. Reconcile counts and document compatible vs breaking decisions.

Use [practical walkthrough](PRACTICAL_WALKTHROUGH.md) and keep expected case outcomes separate from model input.
