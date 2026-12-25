# PDM Engine Record-Package Ingestion Boundary

## Purpose

This document defines the bounded ingestion and ownership boundary between
`parametron-engine` record packages and `parametron-pdm`. It states what PDM
durably accepts, stores, indexes, and exposes without re-deriving engineering
facts, and what remains Engine-owned. It defines principles only; concrete
database schema, storage technology, API endpoint/JSON schemas, and ingestion
implementation are follow-up work.

Normative inputs:

- [System Overview](../architecture/system-overview.md)
- [Repository Boundaries](../architecture/repo-boundaries.md)
- [PDM Design Manifest](manifest.md)
- [Engine Record Contracts](../engine/reference/record-contracts.md)

## Execution and transport boundary

The product execution path is:

```text
Studio -> PDM -> Runner -> Engine (one-shot CLI) -> CAD adapter
```

- Runner starts a job-scoped Engine CLI process, collects its declared outputs,
  and reports job completion to PDM.
- Engine produces a local record package at `parametron-record-package/` with
  `prm.record-package.json` indexing normalized records, artifact payloads, and
  raw evidence.
- Runner uploads declared outputs/artifacts and submits the package outputs and
  job completion status to PDM through the job-scoped Runner protocol.
- PDM accepts normalized record package outputs only through this job-completion
  boundary. PDM does not invoke Engine directly, does not run Engine as a
  service, and does not require a PDM-to-Engine service API.
- Engine local record packages remain valid standalone outputs when PDM is not
  involved. PDM ingestion adds durable product storage and managed context; it
  does not make local packages dependent on PDM.
- Engine never writes a PDM store; PDM never rewrites, repairs, re-normalizes,
  or regenerates Engine record-package files.

## Record families PDM durably retains

PDM accepts the Engine normalized record families registered for record contract
version `1.0`:

| Family | Engine material | PDM disposition |
| --- | --- | --- |
| `execution` | `records/prm.execution-record.json` | Durable normalized record and index entry; run-level outcome, jobs, steps, timing, and record links are preserved as Engine-normalized payload |
| `artifact` | `records/artifacts/<identityId>/prm.artifact-record.json` (zero, one, or plural) | Durable normalized record per artifact identity and index entry; artifact metadata is associated with PDM artifact payload storage and `(job, repo, commit)` identity |
| `observation` | `records/prm.observation-record.json` and outcome-scoped `records/outcomes/<outcomeKey>/prm.observation-record.json` | Durable normalized record and index entry, including optional typed occurrence summaries and optional bounded engineering fact observations carried inside `observation.facts[]`; PDM stores the payload without reinterpretation |
| `reference` | `records/prm.reference-record.json` and outcome-scoped `records/outcomes/<outcomeKey>/prm.reference-record.json` | Durable normalized reference record and index entry; reference edges, endpoints, resolution, and evidence remain Engine-normalized payload |
| `failure` | `records/prm.failure-record.json` | Durable normalized record and index entry; Engine failure classification, stage, severity, code, location, and retry/timeout/cancellation material are preserved |
| `verification` | `records/prm.verification-record.json` and outcome-scoped `records/outcomes/<outcomeKey>/prm.verification-record.json` | Durable normalized record and index entry; Engine outcome, category results, failure classes, linkage, and evidence are preserved without PDM re-verification |

Rules for the bounded family set:

- There is no separate `fact` record family; fact observations are entries
  inside the `observation` family. PDM does not invent new record families,
  split families, or aggregate records across families.
- Outcome-scoped record layout (`outcomes/<outcomeKey>/...`) is preserved.
  PDM retains outcome identity and keeps records from separate eligible CAD
  outcomes distinct; it never merges or aggregates facts across outcomes.
- `artifact` records are plural and identity-addressed. PDM retains one record
  per artifact identity and links each record to its artifact payload when
  present in `artifacts/files/` and to PDM artifact storage.
- Record contract version `1.0` is the accepted registered version. Missing,
  malformed, or unsupported versions fail deterministically at the ingestion
  acceptance boundary rather than being repaired or partially interpreted.

### Raw evidence is not a normalized record

PDM preserves the explicit separation between raw runtime evidence and
normalized records:

- Raw evidence under the Engine layout allowlist (`raw/prm.report.json`,
  `raw/prm.metadata.json`, `raw/artifact-store/prm.artifact-store-manifest.json`,
  `raw/handoff/...`, and the allowlisted `raw/runtime/...`, `raw/observed/...`,
  `raw/verification/...`, `raw/fact/...` files, including their safe
  `raw/outcomes/<outcomeKey>/...` forms) may be durably retained, indexed, and
  retrieved as opaque evidence with integrity metadata.
- PDM never treats raw evidence as a normalized record, uses raw evidence to
  manufacture engineering facts, or re-runs Engine normalization/verification
  over it.
- Normalized records are never rewritten into raw evidence and raw evidence is
  never substituted for a missing normalized record.
- Package manifest `prm.record-package.json` is the ingest index for the
  package: PDM validates the declared package key, layout version, record
  entries, artifact entries, and raw evidence entries while preserving the
  Engine-owned package layout and deterministic ordering.

## Managed context association

PDM adds managed product context around accepted records without changing their
payload or Engine identity. Every accepted normalized record is associated with:

- **Project and repository:** `project_id` and `repo_id` of the producing
  repository, with the normal RBAC and visibility ceiling applied to reads.
- **Revision:** the selected repository `commit_sha` and declared inputs from
  the job context, preserving the link between the record, the revision, and
  the job that produced it.
- **Job identity:** PDM job identity, runner identity, and job-scoped execution
  correlation. The record package remains the authoritative Engine identity
  surface inside that job.
- **Provenance:** shared Engine provenance carried by the record (source
  revision, inputs, plan, linkage, evidence, runtime, and optional integrity
  chain) is preserved verbatim as provenance material; PDM does not fabricate
  or rewrite provenance fields.
- **Artifacts:** normalized artifact record identities are linked to PDM
  artifact storage rows keyed by `(job, repo, commit)` when artifacts are
  uploaded; missing artifact payloads are represented according to the
  acceptance failure policy without inventing record payload data.
- **Raw evidence:** normalized records remain linked to preserved raw evidence
  references and integrity metadata through the package index and provenance,
  while remaining distinct record types.
- **Package identity:** package key, schema/layout version, and canonical
  package manifest identity are retained as package material so replay and
  package-level reads are deterministic.

PDM may use its own internal row identifiers alongside these associations, but
it must preserve Engine record identity (`sha256-canonical-json-v1` over the
normalized family, version, required caller record key, provenance, and
deterministic identity parts) and does not invent a second record hash or
recompute identities from PDM-specific paths. PDM does not replace record
payloads with its own normalized representation.

## Ownership matrix

| Concern | Engine | Runner | PDM | CAD adapter |
| --- | --- | --- | --- | --- |
| Engineering semantics, validation, planning, verification | Owner | — | Does not perform or duplicate | Raw evidence only |
| Normalized record contracts, family registry, version, identity, normalization, failure classification | Owner | Does not interpret or normalize | Stores and indexes accepted normalized payloads; does not re-normalize | Does not own normalized contracts |
| Local record-package layout, writer, manifest, raw evidence allowlist | Owner | Collects outputs and reports completion | Accepts package outputs at the job boundary; does not rewrite package files | — |
| Job-scoped execution and output transport | CLI invoked per job | Owner | Schedules/coordinates jobs and accepts completion outputs | Runtime execution only |
| Durable storage, managed revision/job associations, artifact storage, retention | — | No durable product authority | Owner | — |
| Deterministic read/query API for accepted records | — | — | Owner: the product-facing API boundary | — |
| CAD-native document operations and observation | Adapter contract owner | — | Does not inspect CAD files | Owner behind Engine contracts |

Additional ownership rules:

- PDM may store source-asset facts and reference indexes only as accepted
  Engine-normalized record material; it does not open CAD files, inspect
  native documents, or interpret CAD evidence.
- PDM does not re-run Engine verification, reclassify failures, alter
  observation facts, or infer engineering relationships from raw evidence.
- Engine remains independently usable; PDM never becomes a prerequisite for
  standalone Engine execution or local record-package validity.

## Acceptance, identity, and ordering principles

These principles bind the future implementation without fixing its schema:

- **Package-level acceptance:** PDM accepts or rejects a package against the
  Engine package manifest. A rejected package does not publish partial
  normalized records as accepted facts; diagnostic audit evidence may record
  the rejection reason. PDM never repairs invalid records to make them
  acceptable.
- **Deterministic validation failures:** unsupported schema/layout version,
  malformed JSON, missing required manifest/record files, duplicate record
  identities, duplicate family/outcome scopes, unsafe/unknown layout paths, and
  conflicting artifact identities fail deterministically with stable
  classification.
- **Idempotent replay:** re-ingesting the same package for the same job context
  with identical content is idempotent and produces no duplicate accepted
  records; reusing an identity for different content conflicts deterministically.
- **Deterministic identity and order:** Engine record identities, family
  ordering, outcome ordering, artifact identity ordering, and package manifest
  ordering are preserved through persistence and query results. PDM must not
  introduce map-iteration or filesystem-discovery ordering into accepted record
  reads.
- **Raw/normalized separation:** accepted normalized records and preserved raw
  evidence remain independently addressable and distinguishable in storage,
  provenance, and queries.

## Read and query boundary (principle level)

PDM is the headless durable authority and the first-class read/query API owner
for accepted records:

- Authorized PDM clients (Studio and other authorized API consumers) read and
  query durable records through the product-facing PDM API; there is no direct
  PDM-to-Engine service call and no Engine HTTP API as a query path.
- Principle-level query dimensions include managed context (project,
  repository, revision, job), record family, record identity, outcome key,
  artifact identity, provenance/input/plan identity, and verification/failure
  relationships, with deterministic ordering and pagination.
- Accepted normalized records remain retrievable with their preserved
  provenance and links to artifact payloads and raw evidence; PDM may expose
  metadata-only queries and evidence/artifact retrieval without manufacturing
  engineering conclusions.
- All record reads remain subject to PDM authentication, authorization, and the
  visibility ceiling/workflow narrowing rules; hidden or unauthorized
  repositories expose no record content or metadata.
- Concrete endpoint paths, request/response schemas, pagination parameters,
  and database tables are intentionally outside this boundary document and
  belong to the implementation task.

## Out of scope

This boundary does not define or implement:

- PDM implementation, database/storage technology, concrete schema or table
  design, or package storage layout changes;
- concrete API endpoint or JSON schema design;
- Studio UI or client UX;
- Runner protocol, worker scheduling, or Engine process lifecycle changes;
- Engine record-package layout, payload contracts, family registry, version, or
  identity algorithm changes;
- external notification/webhook delivery or collaboration features except for
  managed-context associations required by record ownership.

## Current implementation status

The current `parametron-pdm` implementation retains a job's Engine normalized
record manifest alongside job completion and stores artifact metadata/objects
associated with `(job, repo, commit)`. Per-family durable normalized record
ingestion, indexing, and record query APIs are follow-up implementation work
beyond this boundary definition; they must follow this page and must not
reinterpret or duplicate Engine semantics.

## Related documentation

- [PDM Documentation](README.md)
- [PDM Design Manifest](manifest.md)
- [System Overview](../architecture/system-overview.md)
- [Repository Boundaries](../architecture/repo-boundaries.md)
- [Engine Documentation](../engine/README.md)
- [Engine Record Contracts](../engine/reference/record-contracts.md)
