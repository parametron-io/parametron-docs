# Complete Real FreeCAD Rehearsal

This page describes the verified end-to-end Engine → FreeCAD execution path and
the ownership boundaries established by the opt-in complete real-FreeCAD
rehearsal. Detailed repository-local commands, fixture digests, scenario facts,
and the failure-matrix mapping remain owned by the Engine repository's
[Complete Real FreeCAD Rehearsal](https://github.com/parametron-io/parametron-engine/blob/main/docs/development/complete-rehearsal.md)
document.

The rehearsal is reproducible and environment-gated. It uses the production
`parametron-freecad` launcher and real FreeCAD 1.1.4; it never substitutes a
controlled in-process runtime, and ordinary default test suites remain free of
real FreeCAD requirements.

## Verified execution path

The normal project-mode path is:

1. Engine validates project mapping, DSL input, and capture-backed semantic
   intent.
2. Engine resolves semantic targets and captured metadata against the semantic
   model and semantic map, produces a deterministic plan, and authors canonical
   contract files.
3. Engine prepares an isolated attempt working copy, materializing the selected
   source at its canonical attempt coordinate without modifying the project
   source.
4. The production `parametron-freecad` launcher invokes FreeCAD 1.1.4 on the
   working copy. FreeCAD applies parameter assignments and target mutations to
   existing native objects, recomputes/validates, persists the working document,
   runs requested observation/traversal, and emits raw evidence/result files.
5. Engine strictly consumes those raw files, verifies expected versus observed
   values, normalizes accepted evidence into records, and emits the local record
   package with raw evidence preserved separately.

The rehearsal proves this path for canonical lifecycle execution with `let`
overrides and all supported target actions, semantic/native target identity
separation, target-scoped metadata mutation/observation/verification, embedded
technical drawing capture semantics, observation/reference/integrity evidence,
and representative real failures.

## Ownership boundaries

| Concern | Engine | FreeCAD |
| --- | --- | --- |
| DSL, project mapping, semantic model, captured metadata/drawing semantics | Owns | — |
| Planning, runtime contract authoring, canonical filenames and identities | Owns | — |
| Working-copy preparation, source preservation, attempt isolation | Owns | — |
| Native document open, mutation, recompute/validity, save/export | — | Owns |
| Native parameter/metadata/target/reference observation and raw evidence | — | Owns |
| Expected-versus-observed verification, failure interpretation, normalized records/packages | Owns | — |
| Capture authoring and capture fixture generation | Semantic validation/planning contract | Native discovery, `prm.cad.json`/`prm.semantic-map.json` generation |

FreeCAD never transforms metadata into a new property, never decides Engine
verification outcomes, and never writes normalized Engine records. Engine never
implements FreeCAD document mutation, recompute, save, export, or native
observation.

## Contract and ownership highlights

- **Working copy and source protection:** source documents are never mutation
  targets. Successful execution persists only the isolated attempt copy; failed
  attempts preserve source and attempt bytes and report typed failures without
  emitting observation or verification records.
- **Parameters and `let` overrides:** Engine-side `let`/parameter expressions
  resolve to runtime parameter assignments and expected observations. Exported
  let surfaces and runtime parameter manifests keep their distinct contract
  meanings; overrides affect exported values without becoming native runtime
  parameters.
- **Semantic versus native target ownership:** semantic target names and stable
  IDs remain Engine-owned. Runtime manifests carry exact native objects/properties
  only. Semantic/native separation is preserved through planning, mutation,
  observation, verification, and normalized records.
- **Metadata ownership:** target metadata maps to existing supported native
  properties only (`String`, `Bool`, `Float`, `FloatConstraint`, `Integer`,
  `IntegerConstraint`). Missing, unsupported, non-writable, non-observable,
  value-kind-mismatched, and duplicate native-root cases fail deterministically;
  FreeCAD creates no metadata, property groups, aliases, or fallback properties.
  See [Target Mutations](contracts/target-mutations.md) and
  [Observation](contracts/observation.md).
- **Capture ownership:** FreeCAD capture performs read-only native discovery and
  writes contract-shaped `prm.cad.json`/`prm.semantic-map.json`; Engine owns
  semantic validation, planning, and execution contracts. See
  [Capture Authoring](authoring-capture.md) and
  [CAD Capture Contract](../../authoring/cad-contract.md).
- **Technical drawing ownership:** FreeCAD capture represents discovered
  `TechDraw::DrawPage` sheets as Engine-sanctioned drawing/sheet entities with
  semantic `drw.*`/`sht.*` IDs, ordered sheets, captured component linkage, and
  internal native page selectors. Engine semantic projection keeps semantic IDs
  distinct from native selectors and excludes native selectors from semantic
  JSON. Drawing semantics remain distinct from reference, integrity, and
  record-package relationships. Supported v1.0 capture is the `embedded`
  drawing-resource topology.
- **Observation, reference, and integrity evidence ownership:** FreeCAD returns
  raw facts and raw evidence; Engine performs strict intake, expected-versus-
  observed comparison, failure classification, and normalized record/package
  emission. Raw native reference traversal may mention native TechDraw objects,
  but semantic drawing/sheet identities are not leaked into runtime contracts,
  reference records, integrity evidence, or record packages.

## Reproducible command summary

From a sibling `parametron-engine` checkout, with Nix available, FreeCAD 1.1.4,
and fetched `parametron-freecad` Git LFS fixtures:

```bash
nix develop --command python3 scripts/cad_runtime_integration_proof.py \
  --mode complete-real \
  --freecad-repo ../parametron-freecad \
  --workspace /tmp/parametron-complete-rehearsal \
  --report /tmp/parametron-complete-rehearsal/proof-report.json
```

The wrapper builds the production launcher, verifies the `freecadcmd`/FreeCAD
1.1.4 smoke payload, invokes the complete Go rehearsal harness, removes stale
reports, validates the structured report (schema/status, provenance, required
scenario order, determinism assertions, metadata/drawing coverage, and failure
matrix), and embeds it under `realCompleteRehearsal`. Missing prerequisites,
build/smoke failures, Go test failures, missing/malformed/failed reports, and
determinism or provenance mismatches fail with diagnostics. Exact commands,
fixture provenance, scenario facts, and opt-in test coverage are owned by the
Engine repository document linked above.

## Determinism guarantees

For equivalent inputs, the rehearsal establishes stable Engine-owned surfaces:
plan and job identities, runtime and product manifests, CSV bytes, verification
requests, observed semantics, normalized records, and record-package layout and
identities. Repeated runs must agree on these surfaces.

Persisted `.FCStd` archive bytes, operational timestamps, and raw attempt paths
are not claimed byte-identical across runs. Persisted-result digests are checked
against each run's actual persisted attempt source instead.

## Failure matrix summary

The complete rehearsal maps eight failure boundaries to permanent tests or
rehearsal cases: invalid authoring/semantic input, malformed runtime contracts,
unresolved/invalid targets, unsafe target mutation, metadata key/type/capability
and native metadata failures, document open/recompute/persistence failure,
observation/reference evidence failure, and runtime result/evidence consumption
failure. Every row asserts source protection and no false success.

Representative real-FreeCAD failure rehearsals prove:

- metadata failures at stage `metadata` with no property creation;
- unsafe Sketch deletion with live dependents at stage `deletion`, failure
  record class/stage `runtime`;
- corrupt document open at stage `document_open`, failure record
  class/stage `adapter`;
- unchanged source/attempt bytes, no observation/verification/reference output,
  typed failure records, and exact raw report/result provenance.

## Non-claims and unsupported behavior

- Persisted `.FCStd` archive byte identity is not guaranteed.
- FreeCAD v1.0 capture proves the embedded drawing-resource topology only.
  Separate `.FCStd` drawing resources, drawing layout automation, and
  PDF/SVG/PNG or STEP/derived export semantics remain unsupported or outside the
  rehearsal.
- Malformed runtime contracts and malformed observation/reference evidence are
  proven at focused Engine/adapter boundaries rather than as real FreeCAD
  failures.
- Representative real failures do not establish exhaustive native failure
  conformance.
- The documented FreeCAD executor external-link layout limitation remains a
  separate cross-repository limitation; see the Engine evidence proof document.
- No implementation claim is made beyond what the rehearsal and repository-local
  tests verify; source repositories remain authoritative for implementation,
  schemas, tests, and local commands.
