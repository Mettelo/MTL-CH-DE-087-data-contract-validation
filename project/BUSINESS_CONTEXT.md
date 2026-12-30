# Business context

## Business problem
Changes in upstream CSV fields, types, nullability and keys can invalidate reporting. Failing data should be identified before being promoted into an approved layer.

**Scenario:** A simulated municipal service analytics platform. **Decision owner:** Data platform owner. Fictional professional assignment, not a live commission.

## Decision
Can a repeatable contract gate reject breaking input changes while allowing explicitly compatible changes?

## Scope
1,000 NYC 311 records with only non-address columns; one source snapshot, deterministic mutated batches, no production ingestion or orchestration infrastructure.

## Current and future state
Current manual or inconsistent processes are a fictional baseline to investigate, not a claim of real company performance. The target is a reproducible bounded workflow with auditable source inputs, controls, measured results and a recommendation the decision owner can inspect. No live client access or real deployment. Record assumptions, stakeholder needs, data rights and limitations; do not overclaim business impact.
