# Target Mutations

"Target mutation" means mutating an existing native metadata property,
suppressing/unsuppressing, changing visibility of, or deleting a named CAD
feature or object, as opposed to the scalar property writes already handled by
`parameterAssignments` (see [manifest.md](manifest.md)).

## Ownership split

Engine owns semantic target-action intent: authoring, semantic-target
resolution, capability validation, lowering to mutation intent, routing to
Part/Assembly destinations, and canonical schema 1.0 manifest projection with
optional target-mutation sections. That ownership is canonical in [Target-Action
Contract](../../../reference/target-action-contract.md).

This document owns the FreeCAD adapter's transport and native-capability
boundary for the same mutations: what the manifest contract declares, what
FreeCAD validates and executes.

## Current implementation status

The contract, validation, native consumers, and production lifecycle are
implemented:

```text
Layer 1 — Contract:                 canonical schema 1.0 mutation sections
Layer 2 — Validation:               strict canonical schema 1.0 validation
Layer 3 — Native execution:         metadata, suppression, visibility,
                                    deletion, validity
Layer 4 — Lifecycle:                integrated into normal execute
Layer 5 — Observation:              raw post-mutation metadata and target-state
                                    evidence
Metadata:                           implemented for existing native properties;
                                    no metadata creation
```

### Layer 1 — Canonical contract

Canonical schema 1.0 defines optional `assemblyMutations` and `partMutations`
sections with closed `metadata`, `suppression`, `visibility`, and `deletion`
families. FreeCAD consumes these sections through the canonical manifest
contract. See [manifest.md](manifest.md).

`metadata[]` entries carry explicit authored metadata mutations:

```json
{"object": "Body01", "property": "material", "value": "S235JR", "valueKind": "string"}
```

Engine resolves semantic targets to exact native owners and property keys,
validates captured writability, observability, type, value kind, and native
identity, and projects only native fields. Semantic metadata IDs and display
labels never enter the runtime manifest.

### Layer 2 — Strict manifest validation

Normal execute strictly validates canonical schema `1.0` mutation manifests:
exact version dispatch, closed mutation collections, strict entry shapes and
JSON-boolean typing, metadata value-kind compatibility, duplicate-target
rejection, within-scope and cross-scope conflict rejection, and deterministic
diagnostic ordering. Unsupported schema versions are rejected at the runtime
boundary.

### Layer 3 — Native execution

#### Metadata mutation (implemented and tested)

FreeCAD mutates existing native metadata properties; it does not create them.
Engine authors exact native owner/property/value/value-kind entries from
semantic metadata intent and retains metadata authoring policy. The runtime
resolves the exact `object` through `document.getObject(object)` and requires
exact `PropertiesList` membership for `property`. It never creates a property,
property group, alias, or fallback property, and it never redirects to a Label
or another property.

The supported `valueKind` / native property type mapping is exactly:

| `valueKind` | Supported native property types |
| --- | --- |
| `string` | `App::PropertyString` |
| `boolean` | `App::PropertyBool` |
| `number` | `App::PropertyFloat`, `App::PropertyFloatConstraint` |
| `integer` | `App::PropertyInteger`, `App::PropertyIntegerConstraint` |

`App::PropertyLength`, `App::PropertyDistance`, `App::PropertyAngle`, and
`App::PropertyQuantity` are not native metadata mutation types in this phase
and fail deterministically.

For each supplied entry, in supplied order, the consumer:

1. resolves the exact native owner and requires the exact native property;
2. requires a supported native type compatible with `valueKind`;
3. validates and normalizes the value (`string`, strict boolean, finite
   `float` for `number`, signed 64-bit integral `int` for `integer`);
4. writes the normalized value directly to the native property; and
5. reads the property back and verifies the stored native value kind and value.

Missing object or property, unsupported native type, value-kind mismatch,
invalid value, read-only property, other native write failure, and post-write
mismatch each produce a typed deterministic metadata failure. Earlier
successful writes remain applied and later entries are not applied. Read-only
properties fail at the metadata stage rather than being skipped or coerced.

No property groups, templates, BOM semantics, metadata deletion, or GUI
authoring are added. FreeCAD does not own metadata authoring semantics or
policy.

#### Suppression and unsuppression (integrated and tested)

The standalone suppression consumer uses entry shapes that correspond to the
`{object, suppressed}` mutation entries projected by Engine's canonical schema
1.0 contract. Engine resolves semantic targets, validates captured capabilities,
selects Part or Assembly routing, establishes canonical order, and projects native
object identities under canonical schema 1.0. The consumer starts at the
downstream native boundary; it does not repeat those Engine decisions. Normal
FreeCAD execute invokes it after parameter assignment. Focused consumer tests
remain useful isolation proof alongside integrated lifecycle coverage.

For each supplied entry, in supplied order, the consumer:

1. resolves the exact `object` name through `document.getObject(object)`;
2. requires an existing native `Suppressed` property;
3. requires `getTypeIdOfProperty("Suppressed") == "App::PropertyBool"`; and
4. writes the requested boolean directly to `target.Suppressed`.

Both `suppressed: true` and `suppressed: false` are supported. Processing
stops at the first failure, retaining any earlier successful writes and not
applying later entries. Missing targets, unsupported native capabilities, and
native lookup, inspection, or write failures produce controlled consumer
failures; underlying native exceptions are preserved where applicable.

Lookup is by exact native object name only. The consumer does not perform
semantic resolution or Label, alias, fuzzy, or case-normalized lookup. It does
not synthesize `Suppressed`, and it does not use or change visibility as a
substitute for suppression.

#### Visibility hide and unhide (integrated and tested)

The standalone visibility consumer uses entry shapes that correspond to the
`{object, visible}` mutation entries projected by Engine's canonical schema 1.0
contract. As with suppression, Engine retains ownership of semantic target
resolution, captured capability validation, routing, ordering, and canonical
schema 1.0 projection. The consumer checks native operation support at the
execution boundary; that check does not replace Engine capability validation,
and normal FreeCAD execute invokes it after parameter assignment. Focused
consumer tests remain useful isolation proof alongside integrated lifecycle
coverage.

For each supplied entry, in supplied order, the consumer:

1. resolves the exact `object` name through `document.getObject(object)`;
2. requires an existing App-level native `Visibility` property;
3. requires `getTypeIdOfProperty("Visibility") == "App::PropertyBool"`; and
4. writes the requested boolean directly to `target.Visibility`.

Both `visible: false` (hide) and `visible: true` (unhide) are supported.
Processing stops at the first failure, retaining any earlier successful writes
and not applying later entries. Missing targets, unsupported native
capabilities, and native lookup, inspection, or write failures produce
controlled consumer failures; underlying native exceptions are preserved
where applicable. Empty visibility collections are accepted, and caller input
is not mutated.

Lookup is by exact native object name only. The consumer does not perform
Label, alias, fuzzy, or case-normalized lookup, and it does not synthesize
`Visibility`. It uses neither `FreeCADGui` nor `ViewObject`. Visibility remains
independent of suppression; the consumer does not use suppression as a
visibility substitute.

#### Conservative native deletion (integrated and tested)

The standalone conservative deletion consumer uses entry shapes that correspond
to the `{object}` mutation entries projected by Engine's canonical schema 1.0
contract. Engine owns semantic policy, target resolution, captured capability
validation, routing, canonical ordering before handoff, and canonical schema 1.0
projection. The consumer starts with the exact native object identity supplied by
its caller and applies conservative FreeCAD-native deletion safety. Normal
FreeCAD execute invokes it as part of the target-mutation lifecycle. Focused
consumer tests remain useful isolation proof alongside integrated lifecycle
coverage.

For each supplied entry, in supplied order, the consumer:

1. resolves the exact `object` name through `document.getObject(object)`;
2. inspects native dependency evidence and rejects deletion when `InList`
   reports surviving dependents;
3. removes the target through `document.removeObject(object)`;
4. confirms through exact lookup that the requested object no longer resolves;
5. recomputes the document; and
6. inspects the supported surviving native `PartDesign::Body` objects for
   post-delete validity.

Required dependency and validity evidence is fail-closed. Missing exact
targets, failed native lookup/inspection/removal, surviving-dependent conflicts,
failed absence verification, failed recompute, unavailable supported Body
evidence, and proven invalid supported Body state produce controlled deletion
failures. Underlying native causes are preserved where applicable. Successful
native removal alone is therefore insufficient for standalone deletion success.

The consumer preserves caller-provided order and does not rewrite the supplied
entries. It stops at the first failure, does not execute later entries, and does
not automatically roll back an earlier completed deletion. Lookup has no Label,
alias, fuzzy, or case-normalized fallback. `OutList` remains raw native
dependency evidence; it does not define cascade or repair behavior. The consumer
provides no force deletion, cascade, recursive deletion, dependency repair, or
general deletion-policy input.

#### Deterministic post-mutation validity and dependency evidence (implemented and tested)

FreeCAD has focused, read-only native inspection infrastructure for a caller
that has already performed any mutation and recompute. It resolves the exact
requested native object through `document.getObject(object)` with no Label,
alias, fuzzy, or case-normalized fallback. Shape-health inspection is bounded
to objects with positive native `PartDesign::Body` type evidence.

For a supported Body, validity inspection observes native `Shape.isNull()`,
then `Shape.isValid()`, then the number of native `Shape.Solids`. A positively
proven null shape is classified as invalid before later validity or solid-count
evidence is required. A non-null shape for which `isValid()` is false is also
classified as invalid before solid-count evidence is required. Solid count is
reported as native evidence; no particular count is a universal acceptance
rule.

The controlled failure boundary distinguishes unavailable required native
evidence, failure while invoking native inspection, and native CAD state
positively proven invalid. Diagnostics are deterministic, and underlying
native causes are preserved where applicable.

Dependency inspection reports raw native relationships: `InList` objects are
dependents and `OutList` objects are dependencies. Related objects must expose
stable native `Name` values; duplicate names are removed and the results are
ordered lexically. This evidence makes no deletion-safety or general dependency
policy decision by itself. The deletion consumer composes that raw evidence into
its conservative surviving-dependent rejection.

Document-level composition through
`inspect_document_post_mutation_validity(document)` deterministically discovers
the surviving supported native `PartDesign::Body` objects, orders them lexically
by stable native `Name`, and applies the same bounded shape-health inspection to
each Body. Discovery does not depend on incidental `document.Objects`
enumeration order. The absence of any supported Body evidence fails closed at
this standalone boundary.

All inspection APIs are import-safe and read-only. They do not mutate objects,
recompute, save, export, close, or delete. Mutation and recompute are owned by
the caller. The deletion consumer composes removal and recompute with these
helpers; normal execute also applies the required final recompute and validity
pass when later mutation state requires it.

#### Production execute lifecycle

Normal execute validates and consumes canonical schema 1.0 mutation sections
directly. Mutation ordering is deterministic: parameter assignments first, then
Assembly before Part; within each section `metadata`, `suppression`,
`visibility`, and `deletion` run in that order. Entries in each supplied
collection preserve caller order, and a metadata write therefore precedes a
deletion of the same object. FreeCAD performs exact native `Name` lookup.

Metadata, suppression, and visibility mutation state receives the required
final recompute and supported post-mutation Body validity inspection. Each deletion performs native
removal, exact absence verification, recompute, and supported surviving-Body
validity inspection. A deletion followed by later mutation state receives the
required final recompute/validity pass; when deletion is the final effective
mutation work, the runtime adds no redundant pass. Mutation-free execution
retains its established recompute behavior without the target-mutation validity
requirement. Required-stage failures stop later success-dependent work, and
earlier completed operations are not generally rolled back.

After successful mutation processing and applicable recompute/validity, normal
execute saves the native working document, runs exports, optional reference
traversal, and optional observation, closes the document, then writes success.
Requested target-state observation reads the same live post-mutation document
after persistence and traversal when traversal is requested. It emits raw
evidence; Engine owns comparison and verification. Focused standalone consumer
tests remain useful isolation evidence alongside integrated lifecycle proof.
See [Observation Contract](observation.md) and
[Result and Failure Contracts](result-and-failure.md).

Engine's controlled-runtime normal-CLI proof and FreeCAD's real-native proof are
complementary: the former proves Engine orchestration through a controlled
runtime, while the latter exercises real FreeCAD against exact Engine-produced
request contracts. They do not establish one live Engine process launching
real FreeCAD end to end.

## Native structure precedent

A permanent real-FreeCAD fixture demonstrates stable starting structure and
preconditions: a dependency chain of features with native suppression state,
an app-level visibility flag, a safe-delete candidate with no dependents, and
a dependency-sensitive unsafe-delete candidate still referenced elsewhere in
the document. Fixture prerequisite tests also establish a healthy
`MutationBody` and its shape-health preconditions. They prove starting
structure only; they do not perform mutations or exercise the standalone
consumers or inspections.

Separate permanent real-FreeCAD tests invoke the production suppression
consumer against temporary copies of that fixture. They demonstrate an
initially suppressed terminal feature becoming unsuppressed and initially
unsuppressed intermediate features becoming suppressed. They also demonstrate
that `Suppressed` is an `App::PropertyBool`, relevant visibility state remains
unchanged, unsupported native targets are rejected without synthetic
properties, and the committed fixture remains unchanged. This is evidence for
the standalone suppression consumer.

Permanent real-FreeCAD tests separately invoke the production visibility
consumer against temporary fixture copies. They demonstrate hiding the
initially visible `MutationBody` and unhiding the initially hidden
`BaseSketch`, with App-level `Visibility` exposed as `App::PropertyBool`. They
also demonstrate that suppression remains unchanged, missing exact native
targets fail through the controlled consumer, and the committed fixture
remains byte-identical.

Permanent standalone validity/dependency tests separately invoke the production
read-only inspections. On temporary copies of the committed fixture they prove
healthy, non-null, valid `MutationBody` evidence and the fixture-specific fact
that its shape contains one solid. They prove `SafeDeleteMarker` has no native
relationships and cover a representative chain in which `BaseSketch` reports
`IntermediatePad` as a dependent, while `IntermediatePad` reports
`IntermediatePocket` as a dependent and `BaseSketch` as a dependency.

The invalid case uses a fresh, test-owned empty `PartDesign::Body` with a
genuinely null native shape. Real FreeCAD raises if `isValid()` is queried on
that null shape; the production inspection proves nullity first and therefore
deterministically raises `InvalidNativeCadStateError`. Separate FreeCAD
processes produce equal normalized healthy evidence, relationship ordering,
and invalid diagnostics. Before/after snapshots prove read-only behavior, and
the committed fixture remains byte-identical.

Permanent real-FreeCAD deletion tests separately invoke the production deletion
consumer against temporary fixture copies. They prove supported removal of
`SafeDeleteMarker`; conservative rejection of `BaseSketch` because native
`InList` evidence includes the surviving dependent `IntermediatePad`; controlled
failure for a missing exact target; and failure when a genuine invalid
post-delete Body state is produced. Independent FreeCAD processes produce
identical safe, unsafe, and invalid-state outcomes and diagnostics, and the
committed fixture remains byte-identical. These object names are representative
fixture evidence, not general semantic rules.

These consumer tests are native execution proof for the standalone suppression,
visibility, and deletion consumers. The validity/dependency tests are standalone
native inspection proof. The fixture prerequisite tests establish only starting
structure and preconditions. None of these forms of proof establishes canonical
schema 1.0 execute alignment, final lifecycle orchestration, target-state
observation, or persistence through normal execute.

Separate integrated lifecycle tests establish canonical schema 1.0 routing,
operation order, recompute and validity stages, persistence, observation, and
failure handling through normal execute. Permanent gated real-FreeCAD proof also
runs canonical schema 1.0 manifests and observation requests through the
production `execute` boundary against temporary native documents. It proves
suppression and unsuppression, hide and unhide, conservative safe deletion,
unsafe-delete rejection, required recompute and supported Body validity,
controlled native validity failure, working-copy persistence and independent
reopen, and requested raw suppression, visibility, and existence evidence.
Representative failures propagate through the runtime result without false
success or observation, and document closure is checked. Repeated runs agree on
native state, validity, result, observation, and output names; the source
fixture remains unchanged.

Permanent real-FreeCAD metadata tests exercise the same production execute
boundary with the committed `tests/fixtures/metadata_mutation/` bundle. Engine
authored `prm.export-manifest.json` and `prm.verification.json`; the bundle
contains the metadata source fixture, a derived coexistence fixture that adds
native metadata, a `VarSet` parameter, a suppression target, a visibility
target, and a deletion marker. Real FreeCAD proves existing-property metadata
writes across all four value kinds coexisting with parameter assignment,
suppression, visibility, and conservative deletion; persistence and independent
reopen; raw post-mutation metadata observation of actual native values and
value kinds; and deterministic missing-property, unsupported-type, read-only,
and value-kind-mismatch failures with no metadata creation. The opt-in Engine
acceptance proof runs Engine's normal CLI against the same bundle and accepts
the raw evidence through Engine-owned verification and normalized records; it
is skipped unless `PARAMETRON_RUN_METADATA_ENGINE_ACCEPTANCE_PROOF=1` is set.

The production-execute proof establishes the supported native capability
boundary beyond the focused tests above. It does not establish arbitrary-object
deletion, a broader deletion policy, or byte-identical `.FCStd` serialization.
The opt-in complete real-FreeCAD rehearsal exercises the normal Engine → real
FreeCAD project-mode path for supported target actions (including unsafe Sketch
deletion rejection at stage `deletion`) and metadata coexistence; see
[Complete Real FreeCAD Rehearsal](../complete-rehearsal.md). FreeCAD's observed
state is raw native evidence; Engine retains expected-state comparison,
verification, and normalization.

## Ownership

FreeCAD owns exact native object lookup, mutation of existing native metadata
properties without creating metadata, native CAD mutation including
conservative deletion, native dependent safety at the deletion boundary,
post-delete supported Body validity inspection, raw native dependency evidence,
and native runtime failures at the boundary described above. FreeCAD also owns
its CAD lifecycle operations around target mutations in normal execute.
Engine owns semantic intent, semantic target resolution, captured capability
validation, lowering, routing, canonical ordering, canonical schema 1.0
projection with optional target-mutation sections, expected-versus-observed
comparison, tolerance evaluation, engineering verification decisions, and
normalized durable records — see [Target-Action
Contract](../../../reference/target-action-contract.md).
