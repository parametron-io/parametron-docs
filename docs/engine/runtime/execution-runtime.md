# Execution Runtime

This document describes the Engine-owned CAD runtime processing pipeline: attempt
isolation, external runtime invocation, evidence validation, verification,
artifact registration, run output generation, normalized record package emission,
and caching.

For scheduler and executor concurrency, job splitting, and handoff mechanics,
see [Execution Model](../architecture/execution-model.md). For normalized record
schema specifications, see [Record Contracts](../reference/record-contracts.md).

## CAD Runtime Processing Pipeline

```text
Execution Plan (StepRunCADRuntime)
              |
              v
     handoff.Package -> Executor (prepareCADRuntimeDispatch)
                                |
                                v
               Deterministic Attempt Layout & Identity
                                |
                                v
              Request Materialization (Manifest, Verification, Traversal)
                                |
                                v
                Pre-Invocation Freshness Checks
                                |
                                v
             External Runtime Invocation (runtimecap)
                                |
                                v
           Raw Result & Evidence Validation (cadruntime)
                                |
                                v
              Engine Verification (verification.Verify)
                                |
                                v
             Outcome Consumption & Retry Decision
                                |
        +-----------------------+-----------------------+
        | Passed                                        | Failed / Non-retryable
        v                                               v
Atomic Batch Registration                    Structured Error Reporting
(prm.result.json, execution & verified)      (no aligned artifacts)
        |                                               |
        +-----------------------+-----------------------+
                                |
                                v
                Run Outputs (prm.report.json, prm.metadata.json)
                                |
                                v
           Local Record Package Emission (recordemit)
     successful eligible CAD outcomes: artifacts / observation / reference /
                 verification / occurrence / fact / integrity / raw evidence
        failed authoritative CAD outcome: native failure when uniquely
                                      correlated, otherwise report fallback
```

## Architectural Composition

Permanent tests exercise this complete Engine-owned path from supported CLI
project input and target-action authoring through planning, scheduler, executor
handoff, attempt preparation, request materialization, the actual external
`runtimecap` process, raw result and observed-evidence intake, Engine
verification, outcome consumption, and normal record-package emission. The
external participant is a repository-controlled, contract-compliant runtime,
not real FreeCAD. It reads canonical schema `1.0` `prm.export-manifest.json` and
`prm.verification.json` and returns canonical `prm.result.json` and
`prm.observed.json`. The proof covers suppression and unsuppression, hide and
unhide, deletion, combined mutation families, Part and Assembly destination
identity, deterministic ordering and materialization, attempt-contained
authoritative paths, and staged source use. It covers the normal CLI path,
not HTTP API target-mutation submission. FreeCAD separately proves real-native
target-mutation execution and requested target-state observation against exact
Engine-production-materialized contracts. This is distinct from Engine's
controlled-runtime orchestration proof; the shared file contract is aligned on
both sides. The opt-in complete real-FreeCAD rehearsal establishes the live
production Engine → production launcher → real FreeCAD 1.1.4 path through the
normal project-mode CLI for canonical lifecycle, supported target actions,
metadata coexistence, embedded drawing capture semantics, evidence, and
representative failures; see
[Complete Real FreeCAD Rehearsal](../adapters/freecad/complete-rehearsal.md).
See [Target-Action Contract](../reference/target-action-contract.md)
for semantic ownership and proof scope.

CAD-runtime execution is composed of four decoupled layers:

1. **CAD adapter:**
   Provides target-specific path templates and native manifest projections.
2. **Engine runtime wrapper:**
   Owns attempt directory management, request materialization, external invocation
   orchestration, raw evidence intake validation, and verification execution.
3. **External capability boundary:**
   Provides executable selection (`ExecutableResolver`) and operating system
   process execution (`Capability`).
4. **Executor:**
   Manages step lifecycle, invocation retries, outcome consumption, and completion
   artifact registration.

## Declared Resources and Attempt Preparation

Project-mode execution carries the finite inventory and explicit selection
defined by [project mapping](../authoring/project-mapping.md):

```text
Validated project declarations
  -> Engine declared-resource inventory
  -> Product-specific selected resource
  -> Normal Engine orchestration
  -> Isolated attempt preparation
       +-- selected source document
       +-- additional declared model resources
  -> Validated attempt-relative resource bindings
  -> External CAD runtime invocation
  -> CAD runtime outcome with completed inventory and prepared source coordinate
  -> Raw traversal evidence from the selected verified outcome
  -> Engine resource-qualified reference mapper
  -> Normalized reference record + separately preserved exact raw bytes
```

The inventory includes declared models regardless of product use or reference
edges. Tables and the DSL file are not automatically staged as CAD documents.
Computed/planned inventory can exist without materialization: an empty
materialized coordinate indicates no completed preparation. Prepared attempts
expose completed relative bindings, which downstream outcomes can retain even
on eligible runtime failures after preparation. Successful staging alone proves
neither successful CAD execution nor a verified engineering result.

Engine stages bytes and maintains bindings. The external CAD runtime owns native
document access and interpretation. Additional staging establishes no automatic
opening, recursive dependency discovery, link rebinding, reference completeness,
assembly occurrence completeness, or native relationship normalization. The
independent Engine mapping, emission, and normal-CLI contract establishes resource
qualification of accepted traversal evidence using the completed inventory. This
requires no change to FreeCAD-native behavior or reference traversal.

## Source Lock and Configured-Result Provenance

Integrity provenance describes content identity, separate from generic
reference, occurrence/quantity, fact, and target-state semantics. Engine owns
the source-lock policy, per-resource source identity,
source-to-materialized-baseline verification, validation of runtime-reported
baseline evidence, independent persisted-result validation, normalized
provenance, and deterministic integrity failure classification. The CAD
runtime owns native access to the materialized resource, pre-mutation
baseline observation, mutation/recompute/persistence, post-persistence
result hashing, and raw integrity evidence. Engine never asks the adapter to
decide lock policy, and the adapter never rewrites the lock.

`prm.project-lock.json` (schema version `1.0`, unchanged) is the only project
source/input lock contract: it records the accepted source identities of
declared CAD resources and is not configured-result provenance. When a
project lock is present, the Executor enforces it at the dedicated
`source_lock` dispatch stage, after request validation and before any
orchestration or runtime invocation: every declared resource's actual source
bytes must match its locked source digest, locked digests must be canonical
SHA-256 values, and a declared resource absent from the required lock scope
fails deterministically. Unlocked workflows remain supported: they proceed
normally and record lock verification status `not_performed`, making no
lock-verification claim. Failure selection across multiple invalid resources
is deterministic.

Declared-resource source identity — logical resource ID, canonical
project-source coordinate, the SHA-256 digest of the actual source bytes, and
lock state — is attached to the declared-resource inventory before planning,
through the existing declared-resource identity model. Every declared
resource participates, including unused, zero-reference, and standalone
declarations; a reference edge is not required for integrity addressing. The
identity is content addressed: relocation does not change it, and host
paths, modification times, and filenames alone are not identity material.

### Materialized baseline verification

Source identity and attempt-materialized baseline identity are separate. For
byte-preserving materialization, Engine independently verifies that the
materialized baseline digest equals the accepted source digest before any
runtime invocation: every materialized declared resource is hashed in the
prepared attempt workspace and compared against its captured source content
identity. Tampered or transforming materialization fails deterministically
with the logical resource ID, the expected and actual digests, and the
attempt-relative coordinate — never a host absolute path.

### Persisted configured-result validation

The persisted configured result is validated independently of the
runtime's report: Engine hashes the accessible persisted bytes itself and
requires the runtime-reported result digest to agree. Missing, malformed,
or mismatched result digests and missing or inaccessible persisted files are
distinct deterministic failures. The configured-result digest represents
post-persistence bytes; it is never written into the source lock and never
replaces source identity.

### Bounds

Digest validity never establishes reference resolution, occurrence
completeness, or fact availability, and a configured-result digest is never
a semantic entity ID. Automatic recursive native dependency discovery does
not exist, and a dependency encountered at execution is never silently added
to the source lock. Real FreeCAD integrity execution is implemented in
`parametron-freecad` for the declared resource inventory: every materialized
baseline is hashed before mutation, and the persisted configured result is
hashed after save. Permanent Engine verification also retains controlled-runtime
and stub coverage; the real FreeCAD participant is exercised through that
repository's real-FreeCAD tests and the cross-repository evidence proof, built
on the [integrity request](../adapters/freecad/contracts/integrity-request.md)
and [integrity evidence](../adapters/freecad/contracts/integrity-evidence.md)
contracts. The committed Engine
[test matrix](https://github.com/parametron-io/parametron-engine/blob/76b70c02e8165650a1126d7c1f0157e456d4b2fd/docs/test-matrix.md#source-lock-and-configured-result-provenance-contract-coverage)
identifies the permanent test responsibilities.

## Execution-scoped occurrence intent

Engine's executor API accepts explicit occurrence intent through:

```go
func (e *Executor) ExecutePackageWithOptions(ctx context.Context, pkg *handoff.Package, options PackageExecutionOptions) error
func (e *Executor) ExecutePackage(ctx context.Context, pkg *handoff.Package) error
```

`PackageExecutionOptions.OccurrenceObservation` is a
`*recordcontract.OccurrenceRequest`. It requests one scope with requirement
`optional` or `complete`. `ExecutePackage` delegates with empty options and
preserves ordinary execution. Public CLI flags, DSL, and HTTP submission do not
author this intent; generic traversal never fabricates it. The canonical
[occurrence contract](../reference/record-contracts.md#explicit-occurrence-observation)
owns evidence shape, identity, native eligibility, completeness, and rollup.

Intent is execution-scoped rather than executor configuration or serialized
handoff/planner data. Engine snapshots request-owned data at API entry, copies
it through dispatch initialization and per-attempt orchestration requests, and
clears it on return. Retries preserve accepted intent in fresh attempts; caller
or adapter mutation cannot change later attempts, and successive default
executions do not inherit prior intent. This establishes sequential isolation,
not concurrent use of one executor.

After preparation, Engine materializes `prm.occurrence-request.json` at the
attempt root. It adds no process argument and implies no new FreeCAD capability.
Only `<OutputDir>/prm.occurrence-evidence.json` is read, through confined regular
file checks. Alternate locations and escaping symlinks cannot supply evidence.
Occurrence output freshness checks apply when intent is present; stale request
sidecars are removed even on the no-request path.

Intake correlates evidence to explicit intent, completed resource inventory,
and the prepared source coordinate before acceptance. Optional omitted evidence
becomes unavailable; valid incomplete/unsupported evidence retains unavailable
quantity. Required-complete noncomplete evidence fails with
`ErrOccurrenceCompletenessRequired`; malformed evidence fails even when optional.
These errors are wrapped by `FreeCADRuntimeVerificationError` at
`occurrence_validation`, separate from ordinary requested-state comparison.
No intent preserves ordinary behavior and does not load occurrence evidence.

Outcomes retain a copy of the typed request and exact raw bytes with the
completed inventory/source coordinate. Every terminal correlated, explicitly
verified CAD outcome with canonical job/product/step linkage retains its own
occurrence material in record projection. Zero eligible outcomes add nothing.
Multiple eligible outcomes each emit an outcome-scoped observation summary;
quantity remains scoped to each outcome's complete occurrence scope and is never
aggregated across outcomes. Optional omitted evidence on an eligible requested
outcome can emit an unavailable summary without a raw file. Emission validates
again and adds the optional summary to that outcome's observation family,
preserving ordinary facts and separate generic reference evidence. Original
bytes and their SHA-256 provenance are retained at
`raw/runtime/prm.occurrence-evidence.json` for single-outcome packages and under
`raw/outcomes/<outcomeKey>/runtime/prm.occurrence-evidence.json` for
multi-outcome packages.

Permanent tests cover API-to-attempt propagation, defensive copying, retries,
successive executions, canonical intake, outcome retention, and bounded
projection. The continuous controlled execution test invokes
`ExecutePackageWithOptions`, materializes the sidecar, supplies controlled
occurrence evidence alongside ordinary controlled external-runtime outputs,
and follows normal intake, verification, projection, and package emission.
It verifies quantity groups, noncomplete/required failures, raw provenance,
and generic-reference independence. It proves neither public CLI authoring nor
actual FreeCAD-native occurrence production. Production native discovery is
implemented in `parametron-freecad` for the bounded FreeCAD 1.1.4 direct-member
mechanism and is exercised by that repository's real-FreeCAD coverage and the
cross-repository evidence proof. This Engine integration establishes no FreeCAD
1.1.1 occurrence compatibility, recursive/array quantity, or general
multi-outcome aggregation.

## Attempt Identity and Layout

Every CAD runtime invocation executes inside an isolated attempt workspace:

- **Attempt Identity**: Derived deterministically from contract version, `JobID`,
  `ProductKey`, `StepID`, adapter name, `PlanHash`, source model path, declared
  output filenames, and attempt index (1-based: `1`, `2`, `3`).
- **Workspace Isolation**: Located at `<productDir>/_working/<attemptID>/`.
  - `source/<basename>`: Contains the selected primary document, copied
    atomically per file; native manifest `sourceDocument` retains this placement.
  - `resources/`: Contains additional declared models at distinct deterministic
    resource-specific coordinates that distinguish logical IDs and source
    coordinates, including aliases and equal basenames.
  - `outputs/`: Dedicated directory for external runtime outputs.
  - `prm.export-manifest.json`: Materialized native manifest.
  - `prm.verification.json`: Materialized verification request contract.
  - `prm.reference-traversal-request.json`: Reference traversal configuration.
  - `prm.occurrence-request.json`: Optional explicit occurrence request.

Attempts are completely isolated: retries use distinct attempt IDs and directories,
preventing cross-attempt contamination.

All materialized coordinates are canonical slash-separated paths relative to
`WorkingCopyDir`, the attempt root above. They are not relative to the project,
run root, source directory, or absolute checkout location. Engine validates
containment and destination uniqueness. Callers consume returned bindings;
the internal resource-directory encoding is not an authoring contract. The
native manifest still selects one `sourceDocument`; additional staging does not
introduce a multi-document manifest schema.

Before source staging, Engine preflights the finite intended source/destination
set. It rejects missing/nonregular or filesystem-escaping sources, destination
collisions and ancestor conflicts, reserved manifest/result/output conflicts,
symlink destinations or ancestors, incompatible destination types, and writes
that would overwrite declared sources, including existing hardlinks. Contained
source symlinks are permitted. Tested unsafe cases fail before primary staging
or runtime invocation; original project sources remain unchanged.

Attempt preparation reports these failures at `source_preparation`; normal
runtime orchestration maps preparation failures to `request_materialization`.
An unsafe working-copy root can fail earlier at `output_preparation`. A selected
resource inconsistent with the manifest source fails request validation.
Preparation is atomic per file, not a transaction across the inventory. These
checks do not guarantee protection against concurrent adversarial filesystem
mutation.

Equivalent relocated project trees preserve logical resource bindings and
canonical relative coordinates for equivalent selection and preparation. This
is narrower than operational determinism: absolute source paths still
participate in attempt identity and resolved planner/job payloads. Captured
combined model signatures include resolved paths; raw metadata and some
normalized provenance inputs also retain operational paths. Plan, job, cache,
attempt, and record identities are not generally relocation-independent.
Resource context does not change their existing algorithms. Integrity content
identity is separate from these operational identities: it is path free and
relocation invariant, as described under
[Source Lock and Configured-Result Provenance](#source-lock-and-configured-result-provenance).

## Request Materialization and Freshness

Before invoking the external CAD runtime:

1. **Native Manifest**: The execution manifest is projected into the format
   required by the runtime and written to `prm.export-manifest.json`.
2. **Verification Contract**: Engine derives expected metadata, parameter,
   reference, and target-state material from the manifest intent and prepared
   source model. For target state, suppression and visibility expectations are
   the canonical mutation booleans, while deletion expects post-execution
   absence. Engine retains those expectations in its in-memory verification
   model. The schema `1.0` target-state requests written to
   `prm.verification.json` contain only the exact `(destination, object)`
   identities to observe; they do not serialize expected values. Parsing that
   request therefore cannot reconstruct or fabricate expected target state.
   Current `parametron-freecad` normal `execute` supports these target-state
   request fields and produces corresponding raw native evidence.
3. **Reference Traversal Request**: If reference traversal is configured,
   `prm.reference-traversal-request.json` is materialized.
4. **Occurrence Request**: Explicit execution intent materializes the optional
   sidecar described above; it is separate from requested-state observation.
5. **Pre-Invocation Freshness**: Stale contract-owned outputs (`prm.result.json`,
   `prm.observed.json`, `prm.reference-traversal.json`, and all
   declared artifact paths, plus `prm.occurrence-evidence.json` when requested
   and `prm.integrity-evidence.json`)
   are checked. Regular files from prior runs are
   removed; symlinks or non-regular files cause preflight rejection.

## External Runtime Invocation

The external CAD runtime executable (e.g. `parametron-freecad`) is invoked
directly via `runtimecap.Capability`:

```bash
<runtime-binary> execute \
  --working-copy <WorkingCopyDir> \
  --manifest <ManifestPath> \
  --result <ResultPath> \
  --output-dir <OutputDir> \
  --observation-request <ObservationRequestPath> \
  --reference-traversal-request <ReferenceTraversalRequestPath>
```

- Invoked directly without an intermediate shell.
- Process environment is filtered; timeouts and context cancellations propagate
  directly to the subprocess.
- When the orchestrator supplies an integrity root for an attempt with
  materialized declared resources, Engine authors the byte-deterministic
  [integrity request](../adapters/freecad/contracts/integrity-request.md)
  `prm.integrity-request.json` and publishes it under
  `<runRoot>/integrity/<attemptID>/`. Its location is delivered only through
  the `PARAMETRON_RUNTIME_INTEGRITY_REQUEST` environment variable. The
  channel is Engine-owned: an inherited value for that variable is stripped
  when Engine publishes no request, and the runtime argv is unchanged.
- Process exit code, stdout, and stderr are captured.

## Raw Result and Evidence Intake Validation

Upon subprocess completion, Engine validates raw runtime evidence:

1. **`prm.result.json` Validation**:
   - For exit code 0: `prm.result.json` must exist with `status: "succeeded"` and
     valid artifact declarations.
   - For non-zero exit: `prm.result.json` is inspected for structured failure details.
2. **Artifact Declaration Correlation**:
   - Result artifact declarations must match manifest output declarations exactly
     in count, declaration order, ID, format (`step`, `csv`, `pdf`), and path.
   - Each artifact path must be a regular file strictly contained within
     `OutputDir`.
3. **Observed CAD State Intake**:
   - `<OutputDir>/prm.observed.json` is loaded and structurally validated.
     Engine's observed contract can structurally accept and validate
     target-state evidence (`suppression`, `visibility`, `existence`), and
     `parametron-freecad` normal `execute` produces that native target-state
     evidence when requested.
   - Observed working copy path and SHA-256 are verified against the prepared
     source model.
4. **Raw Traversal Evidence Intake**:
   - Raw traversal evidence at
     `<OutputDir>/prm.reference-traversal.json` is captured if present, retaining
     exact bytes. At record mapping, Engine validates native evidence and correlates
     its `sourceDocument` with the selected prepared source-document coordinate;
     staging alone does not establish that correlation.
5. **Runtime Integrity Evidence Intake**:
   - When the attempt carries verified materialized declared-resource baselines,
     `<OutputDir>/prm.integrity-evidence.json` is loaded; a missing file is
     absent evidence, not a failure. Engine validates the evidence strictly
     against its own request through the
     [integrity evidence contract](../adapters/freecad/contracts/integrity-evidence.md):
     malformed digests, duplicate or unordered resources, evidence for
     unrequested coordinates, and non-observed primary resources are rejected,
     while non-observed statuses are accepted for secondary resources.
   - Engine then independently hashes the accessible persisted configured-result
     bytes and requires the runtime-reported result digest to agree, as
     described under
     [Source Lock and Configured-Result Provenance](#source-lock-and-configured-result-provenance).
     A runtime baseline mismatch remains distinct from source-lock,
     materialization, and result-content failures.

## Engine-Owned Verification

After raw output validation succeeds, Engine performs an in-memory verification
comparison (`verification.Verify`):

- **Contract vs Observed**: Compares expected values against actual observed
  values across `parameters`, `metadata`, `references`, `components`, and target
  state. Target-state matching uses the exact `(destination, object)` identity.
  For suppression and visibility, `status: "observed"` passes only when its
  boolean equals the Engine-owned expectation. For deletion/existence,
  `status: "absent"` passes and `status: "exists"` is a mismatch. Requested
  mutation values establish expected state; they never substitute for observed
  native values.
- **Validation Before Comparison**: Malformed or structurally invalid observed
  evidence is rejected before semantic target-state comparison. Valid but
  omitted required evidence is different from explicit `target_missing`, native
  evidence reported as `unavailable`, and a valid observed-state mismatch.
- **Decision Authority**: The verification decision belongs entirely to Engine.
  The external runtime cannot approve or verify its own output.
- **Deterministic Classification**: Verification produces typed failure classes:
  - `verification_contract_invalid`
  - `observed_artifact_invalid`
  - `component_mismatch`
  - `metadata_mismatch`
  - `reference_mismatch`
  - `parameter_mismatch`
  - `required_observation_missing`
  - `target_state_mismatch`
  - `target_missing`
  - `native_evidence_unavailable`
  - `internal_verification_error`

  For target state, an observed boolean that differs from expectation or an
  existence result of `exists` produces `target_state_mismatch`; explicit
  `target_missing` produces `target_missing`; `unavailable` produces
  `native_evidence_unavailable`; and an omitted required entry produces
  `required_observation_missing`. Explicit deletion evidence of `absent` is a
  successful observation, not missing evidence. A CAD-native runtime failure is
  separate and short-circuits semantic verification. Semantic first-failure
  precedence is components, parameters, metadata, references, then target state;
  this is distinct from normalized verification-record sorting.

The controlled-runtime normal-CLI proof checks successful suppression and
visibility evidence and deletion success through confirmed `absent` evidence.
It also checks mismatches, omitted required evidence, explicit native evidence
unavailability, and missing targets. Malformed evidence is rejected at intake
before semantic verification; a runtime-native failure remains a distinct
outcome. The controlled process supplies observations independently of the
requested mutations, so identical intent can yield different Engine decisions.

## Outcome Consumption and Retries

The Executor correlates the attempt outcome against the active job request:

- **Success**: Succeeded runtime status + passed Engine verification.
- **Verification Failure**: Succeeded runtime status + failed verification.
  Treated as a terminal failure (not retried).
- **Integrity Failure**: Engine-owned resource integrity violation carrying
  class/stage `integrity`, raised at the `source_lock` dispatch stage or
  during materialized-baseline, runtime-baseline, or persisted-result
  validation. Terminal (not retried).
- **Runtime Failure**: Subprocess failure or runtime-reported error.
  Eligible for retry if within max retry limit.
- **Retry Ownership**: The Executor is the sole retry authority. Retries
  advance the attempt counter and execute in a fresh attempt workspace.

Completed CAD outcomes retain the completed resource inventory, prepared
attempt-relative source-document coordinate, raw reference traversal evidence,
and existing job/product/step linkage. The selected verified outcome forwards
these inputs to the Engine-owned reference mapper; FreeCAD supplies native
evidence rather than logical resource identities.

## Completion Artifacts and Atomic Registration

When execution succeeds with a passed verification outcome:

1. `prm.result.json` is registered under class `execution_output` (`type: json`).
2. Declared output files (`step`, `csv`, `pdf`) are registered under class
   `execution_output`.
3. Those same declared output files are additionally promoted to class
   `verified_artifact`.
4. Batch registration is atomic: all records are accepted together or none become
   visible.

Raw runtime evidence (native manifests, verification requests, observed JSON,
prepared source files) is excluded from registered artifact listings.

## Run-Level Outputs

A completed execution writes up to four run-level output files:

| File | Purpose |
|------|---------|
| `prm.report.json` | Run outcome, step timing, artifact summary, and structured errors. |
| `prm.metadata.json` | Toolchain versions, profile settings, product summaries, and table fingerprints. |
| `prm.artifact-store-manifest.json` | Deterministic artifact inventory from the artifact store. |
| `prm.export-manifest.json` | Active per-product adapter manifest. |

## Normalized Record Package Emission

At the conclusion of a normal run, `recordemit.EmitRunPackage` builds a local
record package (`<runRoot>/parametron-record-package/`):

### Record Emission vs Mapper Availability

| Record Family | Contract Defined | Mapper Implemented | Emitted on Normal Run |
|---------------|:----------------:|:------------------:|:---------------------:|
| Execution | Yes | Yes (`recordmap.MapReport`) | Yes |
| Failure | Yes | Yes (`recordmap.MapReport`, `recordmap.MapCADRuntimeFailure`) | One on failed runs: uniquely correlated runtime-native failure takes precedence; otherwise report-derived fallback |
| Reference | Yes | Yes (`recordmap.MapReferenceTraversal`) | For accepted traversal evidence from every eligible verified CAD outcome, including valid zero-edge scope; outcome-scoped when multiple outcomes emit |
| Artifact | Yes | Yes (`recordmap.MapArtifactStoreRecords`, `recordmap.MapArtifactStoreManifest`) | Yes, one record per applicable artifact |
| Observation | Yes | Yes (`recordmap.MapObserved`, including target state), plus optional typed occurrence and fact summary | Yes, for typed observed evidence from every eligible verified CAD outcome; outcome-scoped when multiple outcomes emit |
| Verification | Yes | Yes (`recordmap.MapVerification`, including target state) | Yes, for the Engine-owned verification result from every eligible verified CAD outcome; outcome-scoped when multiple outcomes emit |

The former single-eligible-outcome boundary is removed for these
engineering-observation families. Record cardinality follows eligible outcomes:
one outcome keeps the established singular paths, while multiple outcomes emit
separate outcome-scoped groups. Execution and failure record cardinality are
unchanged.

Target-state material uses the existing observation and verification families;
there is no separate target-state record family. FreeCAD supplies raw native
target-state evidence after canonical mutations through normal `execute`, while
Engine owns comparison, verification, and record normalization.

For runs that address declared CAD resources, shared record provenance carries
the separate integrity identity chain — accepted source digest with lock state,
materialized baseline digest with materialization status, runtime-reported
baseline digest with its status, and persisted-result digest with its
validation status — one entry per declared resource, ordered by declared
logical resource identity. This is normalized provenance material, not a new
record family, and record bytes are unchanged for runs without integrity
material. See
[record contracts — integrity provenance](../reference/record-contracts.md#integrity-provenance).

Applicable successful controlled-runtime proof runs observe normal package
emission of execution, artifact, observation, reference, verification,
occurrence, fact, and integrity records, rather than calling record mappers in
isolation. They also preserve the raw runtime result, verification request, and
observed evidence at `raw/runtime/prm.result.json`,
`raw/verification/prm.verification.json`, and `raw/observed/prm.observed.json`.
Multi-outcome proof runs preserve the same attempt-scoped evidence under
`raw/outcomes/<outcomeKey>/` and prove that each eligible product retains its own
outcome-scoped records. Normalized records are Engine interpretations, not
mirrors of raw runtime vocabulary.

Traversal candidate selection is plural and bounded: zero eligible verified
outcomes add nothing; each eligible outcome supplies its own raw evidence and
normalized reference record. Candidates require terminal correlated outcomes,
an explicit verification pass, traversal bytes, and canonical job/product/step
linkage. When more than one outcome emits, records use
`records/outcomes/<outcomeKey>/` and raw traversal bytes use
`raw/outcomes/<outcomeKey>/runtime/`; no outcome is selected arbitrarily and no
eligible outcome is silently dropped. Normal execution does not aggregate CAD
outcomes or automatically populate all external target mappings. A valid
zero-edge traversal retains source qualification, status, and completeness;
pure mapper acceptance of failed traversal scope does not enable traversal
emission for that outcome.

### Raw Evidence Preservation

The executor retains authoritative paths from each CAD attempt. Record-package
projection uses guarded reads of those paths and supplies the resulting bytes to
record emission; `recordemit` does not infer the attempt layout from the run root.
The emitted package preserves available evidence, including traversal evidence
when eligible, at `raw/runtime/prm.reference-traversal.json`, independently
requested occurrence evidence at `raw/runtime/prm.occurrence-evidence.json`,
and runtime integrity evidence, when the attempt validated it, verbatim at
`raw/runtime/prm.integrity-evidence.json`. For multi-outcome packages these
attempt-scoped files are preserved under `raw/outcomes/<outcomeKey>/` with their
family-relative paths; run-level report, metadata, and artifact-store evidence
keep their established canonical paths, and a selected failure keeps canonical
raw failure paths.
Each evidence SHA-256 is computed over the original bytes, which are preserved without reserialization.
Normalized reference relationships retain stable keys and canonical order for
equivalent supported evidence. The containing reference record retains the
existing evidence-sensitive identity derivation: different exact raw evidence
bytes can change record identity despite identical relationship keys and order.
Generic observed-reference endpoint paths and runtime-reported working-copy
digests remain in the normalized payload and raw evidence but do not participate
in reference identity; native traversal identity keeps its accepted
contract-relative fallback coordinates. Multiple eligible outcomes keep distinct
reference records and raw traversal files; equivalent relationships are not
merged across outcomes merely because their coordinates are equal. Successful
outcomes remain eligible observation evidence even when the overall run fails.
For a failed run, exact native result bytes are preserved when a valid uniquely
correlated runtime-native failure is selected. If native evidence is absent,
invalid, ambiguous, or does not correlate with the authoritative terminal
failure, the existing report-derived failure record remains authoritative.
See [Engine-produced record contracts](../reference/record-contracts.md) for the
canonical package layout, allowlisted raw evidence paths, cardinality rules, and
byte-preservation semantics.

Equivalent proof runs establish stable Engine-owned plan/hash, job, and attempt
identities, canonical runtime manifests, observation-request semantics and bytes,
semantic verification results, normalized records, and package entry ordering and
identities within their tested equivalent input and execution-location boundaries.
For reference records, byte stability also depends on exact raw evidence provenance;
relationship-key stability is a narrower guarantee. Runtime-produced raw material
can contain operational paths or other run-specific data. Plan, job, cache,
attempt, and unrelated record identities are not generally relocation-independent;
the shared identity algorithm is unchanged.

## Layered Cache

The cache consists of three independent layers stored in `.cache/`:

1. **Geometry Layer (`.cache/geometry/<key>.done`)**:
   Skips CAD execution when the plan hash, model hash, and table fingerprints match.
2. **Artifact Layer (`.cache/artifact/<key>.done`)**:
   Enables content-addressed artifact reuse via SHA-256 checksums.
3. **Metadata Layer (`.cache/metadata/<key>.done`)**:
   Tracks run metadata recording.

Cache keys incorporate `PlanHash`, model resource hashes, profile overrides, and
semantic table fingerprints.

## Error Taxonomy

| Error Type | Package | Description |
|------------|---------|-------------|
| `CADRuntimeDispatchError` | `executor` | Preflight, resolver, or orchestration failure before process start. |
| `FreeCADRuntimeRunError` | `cadruntime` | Subprocess invocation, output preparation, or raw result intake failure. |
| `*integrity.Failure` | `integrity` | Engine-owned resource integrity violation carrying a stable, path-free code, logical resource ID, attempt-relative coordinate, and digests; normalized failure records use class/stage `integrity` with the specific code preserved. |
| `FreeCADRuntimeVerificationError` | `cadruntime` | In-memory verification mismatch or result inconsistency. |
| `CADRuntimeConsumptionError` | `executor` | Outcome validation or correlation error during Executor intake. |
| `ExecutionError` | `executor` | Step-level execution failure wrapper containing retry and timeout state. |

## Related Documents

- [Adapter Architecture](../adapters/README.md) — Adapter contracts and working copy boundaries.
- [Execution Model](../architecture/execution-model.md) — Scheduler, executor, and worker pool.
- [Reporting](reporting.md) — `prm.report.json` schema and contract.
- [Record Contracts](../reference/record-contracts.md) — Normalized record models and packaging rules.
- [Complete Real FreeCAD Rehearsal](../adapters/freecad/complete-rehearsal.md) — Verified normal Engine → FreeCAD execution path and non-claims.
