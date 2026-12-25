# Target-action and mutation contract

Engine evaluates target actions, resolves semantic targets, checks captured
capabilities, and projects deterministic runtime mutation intent. FreeCAD owns
native lookup, mutation, recompute, native post-mutation/post-delete validity
inspection, raw native dependency evidence, save/reopen persistence,
observation, and native failures. Engine owns expected-versus-observed
comparison, tolerance evaluation, engineering verification decisions, and
record normalization. Engine handoff tests do not prove native mutation
correctness.

Permanent Engine tests now prove the complete Engine-owned runtime contract
package through the normal CLI path. Supported project and DSL target actions
pass through semantic lowering, planning, scheduling, mutation-preserving
executor handoff, isolated attempt preparation with staged source, canonical
schema `1.0` request materialization, actual external `runtimecap` process
invocation, canonical raw evidence intake, Engine verification, outcome
consumption, and normal normalized/raw record-package emission. A
repository-controlled, contract-compliant external runtime supplies the
responses. The proof covers `suppress`, `unsuppress`, `hide`, `unhide`, `delete`,
and combined mutation families, including Part and Assembly destinations.
It does not establish arbitrary native mutation correctness or cover HTTP API
target-mutation submission. Real FreeCAD-native supported-action execution is
established separately by the opt-in complete real-FreeCAD rehearsal through the
normal project-mode CLI path; see
[Complete Real FreeCAD Rehearsal](../adapters/freecad/complete-rehearsal.md).
See [Execution Runtime](../runtime/execution-runtime.md)
for the execution and evidence boundaries.

Canonical schema 1.0 target mutations are integrated into normal
`parametron-freecad execute`. Optional `assemblyMutations` and `partMutations`
sections support suppression, visibility, and conservative deletion. FreeCAD
performs exact native `Name` lookup, mutation, recompute and applicable validity,
conservative deletion safety, persistence, and request-scoped raw target-state
observation. The detailed lifecycle and native semantics are documented in
[FreeCAD Target Mutations](../adapters/freecad/contracts/target-mutations.md).

Engine independently derives expected target state in memory, compares valid
canonical observed evidence, classifies target-state verification failures, and
maps target-state observation and verification material through existing
normalized record families. FreeCAD reports actual raw native state and does
not evaluate checks, compare expected and observed values, or normalize records.
The controlled-runtime Engine proof and real-native FreeCAD proof remain
separate. The opt-in complete real-FreeCAD rehearsal establishes a live
production Engine process invoking real FreeCAD through the normal project-mode
CLI path for supported target actions and metadata, while HTTP API
target-mutation submission remains outside that proof. See
[Complete Real FreeCAD Rehearsal](../adapters/freecad/complete-rehearsal.md).

## Authoring and action evaluation

```dsl
target Pad: action = suppress
target Pocket: action = removeHole ? suppress : unsuppress
target Chamfer: action = table_cell("variants", variant, "chamferAction")
```

Declarations are product-local: `target <semantic-target>: action = <expression>`.
`TargetActionNode` carries `SemanticTarget` and `Action`; ordered declarations
live in `ProductNode.TargetActions`, separately from `ExecutionDeclarationOrder`.
The parser rejects exact duplicate target spellings within a product. Case variants
are distinct; the same name can occur in different products. Kind qualifiers such
as `target feature Pad` are invalid.

`target` and `action` are reserved grammar keywords. The action vocabulary is
exactly `keep`, `suppress`, `unsuppress`, `hide`, `unhide`, `delete`, in that
diagnostic order. These case-sensitive words are contextual literals, not globally
reserved words; in action context they take precedence over same-named bindings.
`ParamTypeAction` is an internal expected type, not an authored parameter type.

The expression parser accepts structurally valid expressions; validation enforces
the action domain. Literals and nested ternaries with boolean conditions and
action-valued branches are supported. Strings, numbers, booleans, interpolated
strings, ordinary parameter/enum/constant bindings, numeric functions, arithmetic,
and logical operators do not coerce to actions. Action-valued `let` and
`param …: action` are unsupported. Invalid action values report the product,
target, supplied value and ordered allowed domain before semantic target lookup.

`table_cell` accepts an ordinary string column in action context. Numeric and
boolean columns fail type validation; the table schema has no action-specific
column type. Only the selected cell is checked against the exact action vocabulary,
without trimming, case folding or aliases. Unselected non-action strings remain
valid table data. Lookup follows parameter/let evaluation and `--set` overrides;
dynamic keys are not frozen at default values. Invalid selected-cell diagnostics
identify target, table, row, column, value and allowed actions. This contextual
lookup does not allow general string-to-action coercion.

Parameter names such as `suppress_Pad` and `unsuppress_Pad` are ordinary names.
They never trigger target lookup, lifecycle actions, or metadata mutations. The
retired implicit parameter-to-property path is not available; metadata mutations
are authored explicitly with `metadata <key> = <expression>`. Prefix-shaped names
have no compatibility alias or flag.

## Resolution and capability validation

Semantic-model planning searches one equal-priority pool of Features and
Components by exact case-sensitive semantic `Name`. Parameters, parameter groups,
metadata, relationships and outputs are excluded. There is no DisplayName, label,
semantic-ID, nativeRef/native-name, alias, fuzzy-matching, whitespace-trimming or
case-folding fallback. Native identity is not an alternate DSL addressing key.

Zero candidates fails as not found; one resolves; multiple candidates fail as
ambiguous, including cross-kind matches. Ambiguity descriptors sort by semantic
entity kind then semantic ID, independently of model enumeration. Resolved state
carries semantic entity kind, target entity kind, semantic ID, scope, and captured
`Targetability` without rewriting them. Every action, including `keep`, requires
target existence.

Captured per-target `Targetability` is the sole capability authority:

| Action | Requirement | Lowered `OperationKind` | Runtime family entry |
| --- | --- | --- | --- |
| keep | Existence only | No intent | No entry |
| suppress | `Suppress` | `suppress` | suppression: `{object, suppressed: true}` |
| unsuppress | `Unsuppress` | `unsuppress` | suppression: `{object, suppressed: false}` |
| hide | `Hide` | `hide` | visibility: `{object, visible: false}` |
| unhide | `Unhide` | `unhide` | visibility: `{object, visible: true}` |
| delete | `Delete` | `delete` | deletion: `{object}` |

Capability bits are independent. No inverse action, other axis, entity kind, or
scope grants a missing bit. A zero-valued capability struct permits only `keep`.
One immutable validation gate handles Features and Components; it neither consults
semantic-map `OperationCapabilities` nor infers capabilities from native CAD types
or properties. Denials identify action, required captured field and semantic kind/ID,
with product/target context from the planner.

Evaluation precedes resolution, which precedes capability validation. Invalid
actions therefore take precedence over missing targets, and resolution failures
precede capability failures. Target checks retain authored order and fail fast.
`CreatePlanWithTablesAndSemanticModel` runs the semantic stages when a model is
supplied. Model-free `CreatePlan`/`CreatePlanWithTables` do not fabricate target
resolution, capability checks or mutation intents. No target-action IR v1 form exists.

## Lowering, routing, and family projection

`semantic.LowerTargetActionMutationIntent` returns no intent for `keep` and exactly
one existing `MutationIntent` for each other action. It copies target kind, semantic
ID and scope; `TargetField` is empty. `ValueSource.Kind = "target_action"` is
provenance only: parameter names/IDs and scalar fields are zero and `BooleanState`
is nil. Action meaning resides in the distinct `OperationKind`, never an inverse
action encoded as a boolean. Lowering does not repeat resolution or capability
checks. Existing `set_parameter` lowering and the explicit target-metadata
lowering path remain separate.

Lowered intents are private planner state, not direct plan JSON, IR or runtime
payloads, and are not appended to `ProductIntent.Mutations`. Their final projection
participates in normal identity. Private lowering filters `keep` in place and
preserves encounter order without sorting, merging or deduplicating.

`semanticmap.RouteTargetMutations` requires a model, identity linkage, the
`target_action` provenance kind, and one of the five mutation operations. Routing
uses the shared destination policy: explicit target kind `part`/`assembly` takes
precedence; otherwise scope `part`/`assembly` supplies the destination. Missing
destination fails. Features use scope fallback; Components route by target kind.

Engine owns the shared semantic-to-native addressing boundary:

```text
DSL semantic Name -> exact semantic entity lookup -> stable semantic ID
  -> captured identitySource.nativeRef -> concrete runtime Object
```

Semantic Name is the authoring lookup key; stable semantic ID identifies semantic
intent and provenance after resolution; DisplayName is descriptive. `nativeRef`
provides capture-backed native addressing evidence retained internally on
Features and Components. Components also require existing capture/semantic
identity linkage; that linkage does not supply the native selector.

These values may all differ: semantic Name `mounting_bracket`, semantic ID
`fea.mountingBracket`, nativeRef `Body01`, and DisplayName `Mounting Bracket`.

```dsl
target mounting_bracket: action = suppress
```

This projects `{"object": "Body01", "suppressed": true}`. There is no Name,
semantic-ID, or DisplayName fallback. Equal semantic and native names are an
explicit mapping whose values happen to match.

A selected Feature or Component for any of the five executable actions must
have a usable concrete native mapping. Missing, empty, or whitespace-only
mappings fail deterministically as missing native target mappings; surrounding
whitespace or NUL fails as an invalid native target mapping. Missing entities or
required linkage also fail before runtime dispatch. Accepted selectors are
preserved exactly; these checks are not a universal CAD-adapter selector syntax
specification. `keep` is an explicit no-op requiring no native projection or mapping.

Native routing follows semantic resolution, captured capability validation, and
semantic mutation lowering. FreeCAD does not decide semantic capabilities.
Destination and Object remain independent: `destination = part | assembly`
selects the existing bucket; Object is the exact native target. Feature
owner/scope-derived and Component kind-derived destinations remain unchanged.
Routed entries contain only `OperationKind` and `Object`, partitioned into Part
and Assembly, preserving relative order within each bucket.

`ProjectTargetMutationRouting` maps those entries to the three families in the
table above, preserving native objects and destinations without further lookup,
capability checks or rerouting. It rejects `keep` and unrelated scalar operations.
Suppression and visibility are independent axes; same-object entries in different
families coexist. Deletion has only `Object`, without force/cascade/recursive or
dependency policy. Private projection preserves encounter order and duplicates.

The broader internal mutation collection retains Parameters, Metadata,
Suppression, Visibility and Deletion, including through reduction and defensive
handoff cloning. `Metadata` is the explicit target-metadata family; the retired
`Properties` family and its `set_property` operation are not part of the active
contract. Visibility mappings require `targetField = object`, `valueField =
visible`, and a boolean value, and forbid `propertyField`. Deletion mappings
require `targetField = object` and forbid value/property fields. The operation
registry includes suppress, unsuppress, hide, unhide, delete, write_parameter and
write_metadata. Destination routing does not derive policy from that registry or
semantic-map family capability metadata.

## Aligned runtime manifest

The canonical active filename is `prm.export-manifest.json` across all
Engine-authored FreeCAD manifests. All Engine-authored FreeCAD runtime manifests
select canonical schema `1.0`, whether mutation-free or mutation-bearing.
Mutation-less, keep-only, scalar-assignment-only, and internal
Parameters/Metadata-only plans emit schema `1.0`. Any Suppression, Visibility,
Deletion, or metadata mutation in either Part or Assembly destination also emits
schema `1.0`.

Core top-level fields under schema `1.0` are `schemaVersion`, `sourceDocument`,
`parameterAssignments`, and `outputs`. When target mutations are present, the
manifest additionally carries optional `assemblyMutations` and/or
`partMutations`. Absent or empty mutation sections and families are omitted.
Runtime mutation entries have closed key sets: `metadata[]` uses `{object,
property, value, valueKind}`, `suppression[]` uses `{object, suppressed}`,
`visibility[]` uses `{object, visible}`, and `deletion[]` uses `{object}`.
Booleans, including false, are explicit.

Nested Parameters are filtered from runtime mutation sections. Target metadata is
projected into the runtime `metadata` family; top-level `parameterAssignments`
remains the sole executable scalar-write surface for parameters. Internal
parameter metadata still supports resolving `Object.Property` targets. Runtime
entries exclude semantic IDs, target kinds, scope, force, cascade, recursive, and
dependency policy. Native object names and Part/Assembly
destinations are preserved. FreeCAD receives concrete native selectors for exact
lookup and CAD operations; it does not resolve semantic Names or IDs or use
DisplayName as a fallback.

Native routing reuses existing capture and runtime fields. No version change is
required for CAD capture, semantic-map, planner/export manifest, FreeCAD runtime
manifest, verification, or observed-evidence contracts. Retained native addressing
is internal semantic-model state, not a new public JSON field.

The projector validates schemas strictly: Engine rejects schema `2.0` as
unsupported, along with any other unsupported schema version or empty schema
string. Attempt-local materialization reports typed `manifest_validation`
errors before writing files.

Product-level and attempt-local emission share
`ProjectFreeCADRuntimeExportManifest` and `MarshalFreeCADRuntimeExportManifestJSON`
in the Engine-owned FreeCAD contract projection. They preserve scalar
assignments, canonical schema `1.0`, mutation families, and outputs; only
`sourceDocument` is adjusted to the prepared working-copy relative path. Root
`--json-plan` exposes the same normal planner `WriteExportManifestPayload`, not
private lowered intents or a separate serializer.

## Target-scoped metadata mutations

Target metadata is a dedicated runtime mutation family for exact native property
values. It is independent of target actions, ordinary parameter assignments, and
the retired implicit parameter-to-property path.

Authoring and evaluation:

- A `target <name>:` block may carry one optional action and multiple metadata
  entries: `metadata <key> = <expression>`.
- The target is resolved by exact, case-sensitive semantic Feature/Component
  Name. The key is resolved only among captured metadata owned by that exact
  target; there is no cross-target, native-name, DisplayName, alias, or case
  fallback.
- Values are evaluated with normal scalar expression semantics after binding and
  override resolution: `let`, `param`, constants, `table_cell`, typed ternaries,
  and literals.
- Omitted and empty metadata settings blocks are equivalent. Non-empty settings
  blocks are rejected under DSL version `1.0`.

Resolution and validation:

- Captured metadata must be writable and observable.
- Captured `valueType` must be `string`, `boolean`, or `number`. The semantic map
  maps the captured native `cadType` through `nativeValueKinds` to the runtime
  value kind: `string`, `boolean`, `number`, or `integer`.
- Integer kind requires an exact integral finite number. Number kind requires a
  finite number.
- The runtime owner selector is the resolved target's captured
  `identitySource.nativeRef`; the runtime property is the captured metadata
  `key`.
- Missing, empty, whitespace-surrounded, or NUL-containing native selectors fail
  deterministically. There is no semantic Name, stable ID, or DisplayName
  fallback.
- Duplicate declarations that resolve to the same semantic target and metadata
  key, or to the same native owner and property, are rejected. There is no
  last-write-wins behavior.

Lowering and runtime projection:

- Lowered metadata intent retains semantic provenance (semantic target and
  metadata ID) plus the exact native object, native property, typed value, and
  value kind.
- Part and Assembly destinations follow the resolved semantic target scope.
- Runtime manifest entries are exactly:

```json
{"object": "Body01", "property": "material", "value": "S235JR", "valueKind": "string"}
```

- `object` is the exact native owner selector; `property` is the exact native
  property key; `value` is the typed resolved value; `valueKind` is `string`,
  `boolean`, `number`, or `integer`.
- Semantic target names, semantic metadata IDs, display labels, and mutation
  policy never reach the runtime manifest.
- Engine sorts metadata entries by native object, native property, and value kind.
  Adapter, job, handoff, and record emission preserve that order without
  independently sorting.

Verification and observed evidence:

- Engine derives expected metadata in `prm.verification.json` from the same
  lowered mutation identity:

```json
{"id": "meta.bracket.material", "key": "material", "ownerId": "Body01", "value": "S235JR", "valueKind": "string"}
```

- `id` is the semantic metadata ID, while `key` and `ownerId` are the exact
  native property and owner selector used by the mutation. The typed `value` is
  a canonical JSON scalar.
- The working-copy digest expectation remains a separate string-valued
  `expected.metadata[]` entry with `key: "working_copy_sha256"` and no `id`.
- Observed metadata is correlated by semantic ID plus exact native
  owner/property, value kind, and typed value. Missing observation, value
  mismatch, value-kind mismatch, owner/key mismatch, and kind-inconsistent values
  are verification failures.
- Normalized observation records retain the semantic metadata ID in
  `subject.id`, the native owner in `subject.ownerId`, the native property in
  `subject.name`/`key`, and the typed observed value. Raw `prm.observed.json`
  remains the authoritative evidence; the normalized record is not a second
  metadata store.

No metadata creation is defined. Native FreeCAD metadata mutation and
observation are implemented by the FreeCAD adapter; this contract defines the
Engine-authored request and evidence shapes.

## Canonical ordering and identity

The planner composes mature base mutations first and target-action entries second,
then `canonicalizeRuntimeTargetMutationOrdering` sorts the final composed
collection before mapping validation, draft hashing for `file_pattern`, final
plan hashing, job derivation, handoff and runtime projection.

Part and Assembly sort independently using Go lexical order on final projected
runtime Objects:

| Family | Sort key |
| --- | --- |
| Suppression | Object, then Suppressed (`false` before `true`) |
| Visibility | Object, then Visible (`false` before `true`) |
| Deletion | Object |

Sorting does not merge, deduplicate, reject conflicts, apply first/last-write-wins,
flatten families or move entries between destinations. Parameters and target
metadata are ordered by their own planner rules; target-action canonicalization
does not touch them. Upstream private stages preserve encounter order; adapter,
job, handoff and record emission preserve final planner order without
independently sorting.

For otherwise equivalent inputs, explicit `keep` and omission produce identical
plan JSON/hash, job and handoff identity, runtime manifest bytes, and record package
key `engine-run:<planHash>`. Each mutation action, opposite state and family changes
normal serialized identity material without a special hash salt. Equivalent target
declaration permutations converge, including draft hashes and resolved file-pattern
filenames. Repeated table-selected actions are deterministic; changed selected
actions change identity through their payloads. Consolidating to canonical schema
`1.0` preserves this normal serialized identity behavior without introducing a new
hashing algorithm or hash salt.

Equivalent semantic/native mappings yield equivalent resolved plan JSON and
hashes. Changing a used nativeRef changes the projected runtime Object and
serialized resolved intent, and therefore plan identity/hash. DisplayName-only
changes do not retarget or change applicable plan identity; unused native mapping
changes do not create artificial identity changes. Raw capture mapping data is
not a separate unconditional hash input.

Nil collections remain nil; empty collections need no allocation; nil target-family
slices remain nil. Empty families are semantically empty, but individual non-nil
empty slice allocations need not survive copying alongside populated families.
No artificial mutation section or identity is created for empty or keep-only input.

Native-only `outputs = ["none"]` retains aligned execution with runtime
`outputs: []`, observation, traversal, verification and result handling. The sentinel
is not an export format or native artifact declaration. See
[DSL semantics](../authoring/dsl-semantics.md) for authoring intent and
[execution runtime](../runtime/execution-runtime.md) for zero-artifact acceptance.

Aligned handoffs accept an empty `Manifest.Outputs` when `CADRuntime` is present
and preserve the non-nil empty output array through cloning and JSON round trips.
`ExpectedArtifacts()` lists CSV, manifest and runtime result filenames, with no
derived filenames for native-only execution. The native working document is not
included. Empty-output non-CADRuntime packages retain `ErrManifestOutputsEmpty`.
Native-only plan/hash/cache/job identity is stable and distinct from derived-output
runs; parameter and mutation intent survives unchanged.

## Target-state observation request bridge

Canonical target mutation intent bridges deterministically to Engine-owned
target-state observation requests in `prm.verification.json`:

```text
suppression mutation -> suppression observation request
visibility mutation  -> visibility observation request
deletion mutation    -> existence observation request
```

### Observation identity model

Observation requests reuse the established native target boundary rather than
introducing a competing identity system.

In `prm.export-manifest.json`, mutations are partitioned by destination into
`partMutations` and `assemblyMutations`, with entries containing `{object,
suppressed}`, `{object, visible}`, or `{object}`.

In contrast, target-state observation requests in `prm.verification.json`
represent destination explicitly within each target identity:

```json
{
  "destination": "part",
  "object": "Pad"
}
```

- `destination`: closed vocabulary of `"assembly"` or `"part"`.
- `object`: exact native CAD object name (non-blank, case-sensitive, matching
  the routed native entity).

This structure reuses the concrete native selector already resolved for mutation
from `identitySource.nativeRef`, together with its destination. Mutation,
observation requests, returned native evidence, and Engine expected-state
verification correlate by the same `(destination, object)` identity. Observation
and verification do not independently resolve semantic target Names. Semantic
provenance remains Engine-owned.

### Raw evidence independence and limitations

The observation request specifies which native facts to inspect post-execution;
it does not copy requested mutation booleans as observed values:

```text
requested mutation != observed native state
```

For example, a requested mutation of `visible: false` leads to a visibility
observation request for that object, but does not dictate whether the raw
evidence will report `status: "observed"` with `value: true` or `value: false`,
`status: "target_missing"`, or `status: "unavailable"`.
The raw result contract faithfully records live native state.

The permanent normal-CLI proof demonstrates this independence across the actual
runtime boundary: the controlled external process supplies its own canonical
`prm.observed.json`, and Engine consumes that returned evidence. Different
observations for the same requested mutation produce different Engine
verification outcomes. This establishes the Engine evidence and comparison
boundary, not FreeCAD-native target-state observation.

For complete schema details, status vocabularies, and canonical ordering
rules, see the canonical
[Observation Contract](../adapters/freecad/contracts/observation.md).

Current implementation boundaries remain clearly separated:

1. **Engine observation contract**: Canonical schema `1.0` target-state
   request and result contracts are defined.
2. **FreeCAD runtime observation**: Normal `parametron-freecad execute`
   supports canonical schema 1.0 target mutations and emits raw native
   target-state evidence when requested.
3. **Engine verification and normalization**: Engine derives suppression and
   visibility expectations from canonical mutation booleans and derives an
   `absent` expectation from deletion. Those values remain in the in-memory
   verification model; the serialized schema `1.0` observation request stays
   identity-only. Engine validates canonical evidence before comparing the exact
   `(destination, object)` target, classifies target-state outcomes, and maps
   accepted observation and verification material through the existing record
   families. Normal execution emits those mappings through the existing
   observation and verification record families when valid canonical evidence
   is supplied.
