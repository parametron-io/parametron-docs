# CAD Capture Contract

`prm.cad.json` describes a captured CAD automation surface. Engine owns
the input schema and its interpretation: document identity, captured entities,
ownership, hierarchy, values, and capabilities available to authoring. Capture
production and CAD-native operations belong to the CAD integration.

This page is the schema reference. The
[target-action contract](../reference/target-action-contract.md) owns the complete
action, mutation, and runtime-handoff specification.

## Top-level object

The supported `schemaVersion` is exactly `"1.0"`. All fields below are required.
Unknown fields are rejected at every schema object level.

| Field | Shape and meaning |
| --- | --- |
| `schemaVersion` | Exact version string. |
| `captureId` | Nonempty capture identifier without leading/trailing whitespace. Engine consumes this identifier; it does not derive it from the contents. |
| `adapter` | Object with required `name` and `version` strings. |
| `cadSystem` | Object with required `name` and `version` strings. |
| `sourceDocument` | Object with required nonempty strings `logicalId`, `path`, and `fingerprint`. |
| `rootProduct` | Object with `id` referring to a captured component. |
| `annotations` | Required `description`, `comment`, and `purpose` strings; empty strings are valid. |
| `entities` | Seven required entity arrays described below. |
| `structure` | Required `rootComponentId` and `nodes` describing component hierarchy. |

Adapter and CAD-system names must be nonblank. Their versions may be empty, but
whitespace-only versions are invalid. The source path and fingerprint are
descriptive input strings; the schema validator does not impose a checksum
algorithm or verify the source file's bytes.

`entities` requires `components`, `features`, `relationships`,
`parameterGroups`, `parameters`, `metadata`, and `drawings` arrays. Empty arrays
are accepted structurally, but a valid complete document needs an assembly
component for the root. `structure.nodes` must be nonempty. Required arrays
cannot be omitted or replaced with `null`; zero drawings serialize as
`"drawings": []`.

## Entity fields

All fields listed as required must be present, including booleans whose value
is false. Every entity has a nonblank `id`. The component, feature, relationship,
parameter-group, parameter, and metadata registries also have a nonblank
`cadType` and a required `annotations` object with the same three string fields
as root annotations; drawings and drawing sheets do not. IDs are unique across
all seven registries and across every nested drawing sheet ID, not just within
each array.

### Components

Required fields: `id`, `kind`, `name`, `displayName`, `cadType`,
`quantity`, `material`, `targetability`, and `annotations`.

- `kind` is `"assembly"` or `"part"`.
- `name` is nonblank; `displayName` and `material` may be empty.
- `quantity` is a positive integer.
- Optional `sourceFile` is an object containing a required nonblank `path`.
- Optional `identitySource` and `stabilityClass` describe capture identity.

### Features

Required fields: `id`, `componentId`, `name`, `displayName`, `cadType`,
`targetability`, and `annotations`.

`componentId` must resolve to a component. `name` is nonblank and
`displayName` may be empty. `identitySource` and `stabilityClass` are optional.

### Relationships

Required fields: `id`, `kind`, `componentId`, `name`, `cadType`,
`endpoints`, `targetability`, and `annotations`.

`kind` is `"mate"` or `"relationship"`. The owning `componentId` must
resolve. `endpoints` is a nonempty array of unique component or feature IDs.
Endpoint order is preserved by canonical serialization. `identitySource` and
`stabilityClass` are optional. Relationships have no `displayName` field.

### Parameter groups

Required fields: `id`, `ownerComponentId`, `name`, `displayName`,
`groupKind`, `cadType`, `observable`, `writable`, and `annotations`.

`ownerComponentId` must resolve to a component. `groupKind` is `"varset"`,
`"design_table"`, or `"cad_native_group"`. `name` is nonblank;
`displayName` may be empty. `observable` and `writable` are booleans.
`identitySource` and `stabilityClass` are optional.

### Parameters

Required fields: `id`, `ownerKind`, `ownerId`, `componentId`, `name`,
`displayName`, `cadType`, `valueType`, `observable`, `writable`, and
`annotations`.

`ownerKind` is `"group"`, `"component"`, or `"feature"`; `ownerId` must
resolve to that entity kind. `componentId` must match the owner's component,
or equal `ownerId` for component ownership. `name` is nonblank;
`displayName` may be empty.

`valueType` is `"number"`, `"string"`, or `"boolean"`. Optional
`currentValue` must be a JSON scalar of the declared type; `null`, arrays,
and objects are invalid. Optional `unit` is a string that may be empty but not
whitespace-only. `identitySource` and `stabilityClass` are optional.

### Metadata

Required fields: `id`, `ownerKind`, `ownerId`, `componentId`, `key`,
`displayName`, `cadType`, `valueType`, `observable`, `writable`, and
`annotations`.

`ownerKind` is `"component"`, `"feature"`, or `"relationship"`.
`ownerId` must resolve, and `componentId` must agree with that owner.
`key` is nonblank and is the exact native property key used for authored
metadata mutations and observation; `displayName` may be empty. The scalar type
and optional `currentValue` rules match parameters. Metadata has no `unit` or
`name` field. `identitySource` and `stabilityClass` are optional.

Authored target metadata uses the semantic-map metadata mapping's
`nativeValueKinds` table to map each captured `cadType` to a runtime value kind:
`string`, `boolean`, `number`, or `integer`. The captured `valueType` must be
compatible with that value kind (`string` with string, `boolean` with boolean,
`number` with number or integer). Authored metadata must be both observable and
writable.

The runtime owner selector comes from the semantic target's captured
`identitySource.nativeRef`. The runtime property key is the captured metadata
`key`. Semantic metadata `id`, semantic Name, and DisplayName are not runtime
addresses. The `key` and native owner selector are shared by the runtime manifest
metadata mutation, the verification request's expected metadata, and observed
metadata correlation.

### Drawings

Required fields: `id`, `name`, `displayName`, `componentIds`, `resource`, and
`sheets`. Drawing-level `identitySource` is optional.

A drawing is a CAD-neutral logical relationship, not a native object. It has no
`cadType`, `targetability`, `stabilityClass`, or `annotations` field. Capture may
declare zero, one, or multiple drawings per part/assembly; zero drawings
serialize as `"drawings": []`.

- `name` is nonblank and unique across drawings; `displayName` may be empty.
- `componentIds` is a nonempty array of unique nonblank captured component IDs.
  Every ID must resolve to a component. Features are not accepted here; capture
  resolves a feature target to its owning captured component. The array is the
  deterministic union of component associations across the drawing's sheets.
- `sheets` is nonempty and carries the native page bindings.

Each sheet requires `id`, `name`, `displayName`, `order`, `cadType`, and
`identitySource`:

- `name` is nonblank and unique within its drawing; `displayName` may be empty.
  The same sheet name may appear in different drawings.
- `order` is a positive integer and is unique within its drawing.
- `cadType` is the captured native page type, for example
  `TechDraw::DrawPage`.
- `identitySource.kind` must be exactly `"native_ref"` and `nativeRef` must be
  nonblank. This is the required capture-backed page selector; there is no ID,
  Name, or DisplayName fallback.

Sheet IDs participate in global ID uniqueness across all seven registries and
across drawings. v1.0 does not require cross-drawing `nativeRef` uniqueness.

`resource` is CAD-neutral and describes where the drawing is stored:

| `topology` | Meaning |
| --- | --- |
| `"embedded"` | The drawing lives in the captured document. `path` must be absent or empty and is omitted from canonical JSON. |
| `"separate"` | The drawing lives in a separate project-relative document. `path` is required and must be a canonical project-relative coordinate. |

`resource.path` is project-root-relative. It is not a declared resource in
v1.0 and does not enter the declared-resource inventory, reference records, or
integrity records. Absolute paths, backslashes, NUL, `.`, `..`, `../` prefixes,
Windows drive forms, and non-`path.Clean`-stable coordinates are rejected.
FreeCAD v1.0 capture emits `embedded` drawings because it promotes
active-document pages only; the `separate` contract is validated by Engine
fixtures.

Drawing-level `identitySource` is optional for CAD systems that have a native
drawing object. When present, `kind` is required and nonblank; when `kind` is
`"native_ref"`, `nativeRef` is required and nonblank. It is not a substitute
for the required sheet-level binding.

Drawings are semantic capture relationships only. They are not DSL action
targets, planner inputs, export semantics, or `ReferenceKindDrawing` reference
edges. Engine adds no `captureToSemantic.drawings` mapping and no drawing
operation-capability target in v1.0. Drawing layout automation and export
behavior remain deferred to `parametron-io/parametron-strategy#7` and `#8`.

## Identity and names

`id` is the captured stable reference retained as semantic identity. For Feature
and Component targets, `name` provides the semantic Name used for exact,
case-sensitive DSL lookup; `displayName` is descriptive text. Engine does not
regenerate IDs from names or use display labels as an identity fallback. Capture
references use exact, case-sensitive IDs. Semantic Name, stable ID, display label,
and native CAD identity may all differ.

Optional `identitySource` contains a required nonblank `kind` and optional
string fields `path`, `ownerScopedKey`, `groupScopedKey`, and `nativeRef`.
When supplied, it has these entity-specific requirements:

| Entity | Required identity-source content |
| --- | --- |
| Component | `kind: "parent_scoped_path"` and nonblank `path`. |
| Feature, parameter group, metadata | `kind: "owner_scoped_key"` and nonblank `ownerScopedKey`. |
| Component- or feature-owned parameter | `kind: "owner_scoped_key"` and nonblank `ownerScopedKey`. |
| Group-owned parameter | `kind: "owner_scoped_key"`, nonblank `ownerScopedKey`, and nonblank `groupScopedKey`. |
| Relationship | Nonblank `kind`; the validator imposes no additional entity-specific key requirement. |

Duplicate component identity-source paths are rejected. Feature keys are checked
within their component scope, and group keys within their owner-component scope.
Parameter and metadata owner keys share a uniqueness check by owner kind and ID.
These checks validate supplied identity evidence; they do not compute an ID or
prove identity stability across separate captures.

Identity-source `kind`, `path`, and scoped keys describe identity provenance;
those path/key values are not necessarily runtime object selectors. The existing
`identitySource.nativeRef` provides capture-backed native addressing evidence.
After semantic resolution and captured capability validation, Engine routes an
executable Feature/Component target through its stable semantic ID to retained
nativeRef and projects that exact selector as runtime `Object`.

For example, `name: "mounting_bracket"`, `id: "fea.mountingBracket"`,
`displayName: "Mounting Bracket"`, and `identitySource.nativeRef: "Body01"`
allow `target mounting_bracket: action = suppress` to address runtime object
`Body01`. nativeRef is not a semantic lookup alias.

nativeRef is not globally mandatory for captured entities. A Feature or Component
selected for an executable native target action must have a usable mapping;
`keep` requires no native projection. Missing, empty, whitespace-only,
surrounding-whitespace, or NUL-containing selected mappings fail before runtime
dispatch. There is no Name, ID, or DisplayName fallback, and accepted selectors
are preserved exactly. These target-routing checks are not a universal selector
syntax specification for every CAD adapter. Capture schema `"1.0"` is unchanged;
native addressing is retained internally without a new public semantic-model
JSON field.

Optional `stabilityClass` accepts `"stable"`, `"conditionally_stable"`,
`"unstable"`, or an empty string.

## Captured targetability

Components, features, and relationships require a `targetability` object with
all five boolean fields: `suppress`, `unsuppress`, `hide`, `unhide`, and
`delete`. These are captured capabilities, not inferred policies based on
`cadType`. Capturing this object on an entity does not by itself make that
entity kind a supported DSL action target.

Engine semantic validation consumes captured capability information for accepted
target actions. Full target resolution, capability gating, mutation mapping, and
handoff rules belong to the
[target-action contract](../reference/target-action-contract.md).

## Product structure

`structure.rootComponentId` must equal `rootProduct.id` and resolve to an
assembly. Every component needs exactly one node entry. Each node requires
`componentId`, `parentComponentId`, and a `children` array, which may be empty.

Exactly one node has an empty parent ID, and it must identify the root.
Nonempty parent IDs and child IDs must resolve to components. Duplicate nodes,
duplicate children, self-parent/self-child references, conflicting declared
parents, and children without node entries are rejected. The validator checks
cycles reachable from the declared root through child links.

## Validation and canonical JSON

`cad.Parse`, `Read`, and `Load` enforce JSON shape and semantic validation.
Errors distinguish I/O, decoding, and contract validation. Unknown fields,
missing required fields, invalid scalar types, duplicate IDs, and dangling
references are rejected. The validator reports problems rather than repairing
the capture.

`cad.CanonicalJSON` validates and copies the contract, sorts all seven entity
registries by ID, sorts each drawing's `componentIds` lexicographically and its
`sheets` by `order` then `id`, sorts structure nodes by component ID, and sorts
each child list lexicographically. It preserves relationship endpoint order and
does not modify the input contract. Repeated equivalent serialization is covered
by canonicalization tests.

For project ingestion and model resource resolution, see
[project mapping](project-mapping.md). Authoring-time value semantics belong to
[DSL semantics](dsl-semantics.md); plans belong to
[IR and planning](ir-and-planning.md). The opt-in complete real-FreeCAD
rehearsal validates capture-backed semantic metadata identity separation from
native owner/property identity and embedded technical drawing semantic
projection/native selector separation through normal Engine → real FreeCAD
execution; see
[Complete Real FreeCAD Rehearsal](../adapters/freecad/complete-rehearsal.md).
