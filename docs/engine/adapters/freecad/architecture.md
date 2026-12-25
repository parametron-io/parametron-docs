# FreeCAD Adapter Architecture

FreeCAD is the currently implemented Engine CAD adapter. This document
describes FreeCAD's architecture behind the [Engine adapter
boundary](../README.md) at a conceptual level: role, ownership split, runtime
boundary, and capability areas. Detailed lifecycle steps live in
[runtime.md](runtime.md); detailed transport/schema semantics live under
[contracts/](contracts/).

## Role

`parametron-freecad` is the FreeCAD runtime adapter behind Engine-owned
contracts. It opens CAD documents, applies requested mutations, recomputes,
persists the native working document, exports declared artifacts, observes
requested state, and returns raw runtime evidence. Engine normalizes that
evidence into Engine-produced records; see [Record
Contracts](../../reference/record-contracts.md).

## Ownership Boundary

Engine owns input preparation, invocation policy, evidence validation,
expected-versus-observed verification decisions, and normalization. FreeCAD
owns CAD-native execution and raw evidence capture:

| Area | Engine | FreeCAD |
| --- | --- | --- |
| Planning, manifest projection, working-copy preparation | Owns | — |
| Runtime invocation, evidence intake, verification decisions | Owns | — |
| Document lifecycle (open, mutate, recompute, save, close) | — | Owns |
| Native metadata mutation of existing properties and metadata observation | — | Owns |
| Conservative native deletion and its dependent-safety boundary | — | Owns |
| Native shape validity inspection and raw dependency evidence | — | Owns |
| Requested observation and reference discovery | — | Owns |
| Native occurrence inspection and bounded fact observation | — | Owns |
| Pre-mutation baseline and post-save configured-result hashing | — | Owns |
| Artifact export (STEP/CSV/PDF) | — | Owns |
| Normalized engineering records and local packages | Owns | — |

FreeCAD does not own Engine planning, verification decisions, normalization,
higher-level orchestration, or durable product storage and indexing. See the
[Engine Adapter Domain](../README.md) and [Repository
Boundaries](../../../architecture/repo-boundaries.md) for the cross-repository
version of this rule.

## Runtime Boundary

Engine and local callers invoke the installable `parametron-freecad`
executable with explicit working-copy, manifest, and result paths. FreeCAD
validates those paths, performs FreeCAD-specific execution or observation, and
returns raw runtime evidence through deterministic file-based contracts:

The implemented FreeCAD producer contracts use canonical
`schemaVersion: "1.0"`: the export manifest,
verification request, observed result, runtime result, traversal request, and
rich traversal evidence. Engine plans and lowers intent into the runtime
package; FreeCAD executes and captures native evidence; Engine verifies and
normalizes the returned evidence into records. The runtime also implements the
Engine-owned occurrence, bounded-fact, and integrity evidence contracts; see the
[FreeCAD handoff](handoff.md).

```text
Engine / local caller
  -> parametron-freecad (launcher)
      -> FreeCAD host
          -> parametron_freecad.runtime.headless.main
              -> CAD-native execution and observation
```

The launcher forwards arguments as individual `--pass=<argument>` elements
rather than an interpolated shell command, and removes checkout/cwd knowledge
from callers. The full argument contract, host resolution order, and
containment rules are owned by [runtime.md](runtime.md).

## Attempt Identity and Prepared Working Copy

CAD execution can mutate documents, generate outputs, or fail partway through,
so Engine runs every FreeCAD invocation against an isolated attempt working
copy rather than the source document directly. Engine computes a deterministic
attempt identity from contract version, job, product, step, adapter, plan
hash, source path, declared output filenames, and a 1-based attempt index, and
prepares an isolated workspace at `<product-dir>/_working/<attempt-id>/` before
invoking FreeCAD.

The complete working-copy directory layout, request materialization files, and
runtime output paths are canonically defined and owned by [Execution Runtime —
Attempt Identity and Layout](../../runtime/execution-runtime.md#attempt-identity-and-layout).
Individual contract file semantics, including traversal request and output files,
are owned by their respective contract documents (such as
[contracts/reference-traversal.md](contracts/reference-traversal.md)).

This preparation and identity computation is Engine-owned, adapter-specific
work. FreeCAD's side of this boundary is validation, not construction: it
treats the supplied `--working-copy` directory as the sole authoritative,
exactly-contained execution-instance root for one invocation, and rejects
paths that resolve outside it, including sibling attempt directories under a
shared parent. See [runtime.md — Working-copy / execution-root
contract](runtime.md#working-copy--execution-root-contract) for FreeCAD's
containment rules.

The original source document is never the mutation target; Engine's isolated
working copy is. Failed runs leave the source document unchanged.

## Capability Areas

FreeCAD's implementation is organized around these conceptual capability
areas. Runtime capabilities use the installable launcher entry point; capture
authoring is a separate GUI-free path.

- **Launcher/CLI**: process bootstrap, host resolution, structured argument
  forwarding, and deterministic exit/stdout/stderr propagation.
- **Execution**: manifest loading and validation, parameter assignment,
  canonical schema 1.0 target mutations including mutation of existing native
  metadata properties, applicable recompute and native validity, persistence,
  and STEP/CSV/PDF export. See
  [contracts/manifest.md](contracts/manifest.md) and
  [contracts/artifacts.md](contracts/artifacts.md).
- **Observation**: requested parameter, exact-native metadata, and
  reference-existence reads from the already-mutated, recomputed, and persisted
  document. See [contracts/observation.md](contracts/observation.md).
- **Reference traversal**: relationship-driven discovery of internal object
  references and Engine-mapped external targets, returned as raw dependency-
  graph evidence. See
  [contracts/reference-traversal.md](contracts/reference-traversal.md).
- **Occurrence evidence**: explicit Assembly Group direct-member inventory,
  member classification, completeness, and raw occurrence evidence. See
  [contracts/occurrence-evidence.md](contracts/occurrence-evidence.md).
- **Bounded fact evidence**: explicitly bound native property observation with
  typed values, explicit unit tokens, and availability. See
  [contracts/fact-evidence.md](contracts/fact-evidence.md).
- **Integrity evidence**: pre-mutation baseline and post-persistence
  configured-result identity against the Engine integrity request. See
  [contracts/integrity-request.md](contracts/integrity-request.md) and
  [contracts/integrity-evidence.md](contracts/integrity-evidence.md).
- **Capture authoring**: GUI-free project-context loading, read-only native
  discovery including technical drawing pages, semantic-name and stable-ID
  policy, `prm.cad.json` generation, versioned semantic-map generation/merge,
  drift detection, deterministic previews, and atomic project-root writes, plus
  a five-tab FreeCAD workbench frontend. See
  [authoring-capture.md](authoring-capture.md).

Engine's canonical FreeCAD runtime manifest contract is schema `1.0`, with
optional `assemblyMutations` and `partMutations` sections for mutation of
existing native metadata properties, suppression, visibility, and conservative
deletion. Normal FreeCAD execute validates and consumes these sections directly.
Native metadata mutation never creates properties. Native mutation and required
validity work are integrated into the normal execution lifecycle, and requested
metadata and target-state observation read the live post-mutation document and
return raw evidence.
Engine constructs requests and expected state, compares evidence, verifies
outcomes, and normalizes records.
See [contracts/target-mutations.md](contracts/target-mutations.md) for the exact
contract, native semantics, and lifecycle, and
[Target-Action Contract](../../reference/target-action-contract.md) for
Engine's semantic ownership of target actions.

## Document Lifecycle

FreeCAD executes one ordered lifecycle per `execute` call: validate requests,
open the prepared document, apply parameter assignments and target mutations,
perform applicable recompute and validity checks, persist the native document,
run exports, optional traversal and optional observation, close the document,
and write a deterministic success result. [runtime.md](runtime.md) owns the
full ordering and failure-stage detail.

## Observation and Reference-Traversal Ownership

FreeCAD gathers native observed facts and raw reference-graph evidence from
the live document; it does not evaluate checks, compare expected-versus-
observed state, or make verification decisions. Engine owns those decisions
and the normalization of accepted evidence into records. Requested reference
*observation* (existence-checking of explicitly named objects) is distinct
from reference *traversal* (relationship-driven dependency-graph discovery);
[contracts/observation.md](contracts/observation.md) and
[contracts/reference-traversal.md](contracts/reference-traversal.md) are the
canonical detailed owners of that distinction and its request/output shapes.

Explicit occurrence evidence is a separate Engine-owned contract. Engine owns
resource/native qualification, parent/context validation, completeness,
duplicates/conflicts, deterministic quantity rollup, normalized records, and raw
provenance. FreeCAD owns native Assembly inspection, member inventory and parent
membership, target resolution, native status/diagnostics, and coverage evidence.
The runtime implements the bounded FreeCAD 1.1.4 direct-member mechanism
(`freecad-1.1.4-assembly-group-individual-link`) on the mutated, recomputed, and
persisted document. It emits the complete native `Group` inventory, one
classified entry per member, explicit completeness, and the raw
`prm.occurrence-evidence.json` sidecar; it never emits normalized quantity. The
supported scope, member classification, and declared-resource binding rules are
owned by [contracts/occurrence-evidence.md](contracts/occurrence-evidence.md).
Nested assemblies, `Assembly::AssemblyLink`, `LinkArray`/`ElementCount` arrays,
non-empty `Assembly::JointGroup`, and non-empty occurrence context remain
unsupported or incomplete. It is not enabled by generic traversal or legacy
component observation. Request/summary `1.0` and evidence `1.0`/`1.1` are
independent of the implemented producer contracts above. See the canonical
[occurrence contract](../../reference/record-contracts.md#explicit-occurrence-observation)
and [runtime propagation](../../runtime/execution-runtime.md#execution-scoped-occurrence-intent).
The mechanism's 1.1.4 qualification does not change separately established
FreeCAD 1.1.1 generic traversal or target-mutation behavior.

Bounded engineering facts use a second Engine-owned sidecar pair. FreeCAD reads
only explicitly bound native properties and emits typed values with explicit
opaque unit tokens and availability. It performs no unit conversion and never
infers material, mass, or unrequested facts. Integrity evidence uses the
Engine-published request channel: FreeCAD hashes every declared materialized
baseline before open and mutation, fails before mutation on a digest mismatch,
and hashes the persisted configured result after a successful save. FreeCAD
never reads, enforces, or rewrites `prm.project-lock.json`, and it never
publishes a resource manifest of its own. See
[contracts/fact-evidence.md](contracts/fact-evidence.md),
[contracts/integrity-request.md](contracts/integrity-request.md), and
[contracts/integrity-evidence.md](contracts/integrity-evidence.md).

## Verified Complete Execution

The opt-in complete real-FreeCAD rehearsal verifies the normal project-mode
Engine → production launcher → FreeCAD 1.1.4 path for canonical lifecycle,
`let`/parameter overrides, target actions, target-scoped metadata mutation and
observation, embedded technical drawing capture semantics, observation/reference
evidence, representative failures, and repeated-run determinism. See
[Complete Real FreeCAD Rehearsal](complete-rehearsal.md) for ownership, verified
surfaces, and non-claims.

## GUI and Capture Boundary

Capture authoring is implemented as a GUI-free core plus an optional FreeCAD
workbench frontend; see [authoring-capture.md](authoring-capture.md). The
workbench provides the five-tab capture panel, but it does not trigger Engine
execution, capture relationships or separate `.FCStd` drawing resources,
automate drawing layout or drawing export, process external linked documents,
or bootstrap a project. Capture reads native state and writes only project-root
capture files. Engine retains semantic validation, planning, verification, and
normalized-record ownership.

## C++ Boundary

There is no active C++ runtime, native extension, or C++ build integration in
the current FreeCAD adapter.

## Related Documents

- [Engine Adapter Domain](../README.md) — generic adapter contract and
  ownership rules.
- [Execution Runtime](../../runtime/execution-runtime.md) — Engine's CAD
  runtime processing pipeline, attempt isolation, and verification.
- [FreeCAD Capture Authoring](authoring-capture.md) — implemented capture
  workflow, files, rules, and v0 limitations.
- [Complete Real FreeCAD Rehearsal](complete-rehearsal.md) — verified normal
  Engine → FreeCAD execution path, ownership, determinism, and non-claims.
- [Record Contracts](../../reference/record-contracts.md) — normalized record
  families and packaging.
- [Target-Action Contract](../../reference/target-action-contract.md) —
  Engine's semantic target-action ownership.
