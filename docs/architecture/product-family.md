# Parametron Product Family

## Purpose

This document establishes the minimum naming and product-boundary context
needed to read the rest of this repository without ambiguity. It does not
document product architecture.

## Naming

**Parametron** is the family name. Unqualified "Parametron" refers to the
family, not to any single component.

Individual engineering components are named `parametron-<component>`, for
example `parametron-engine`, `parametron-freecad`, and `parametron-pdm`. See
[Naming Conventions](../conventions/naming.md).

## Product Components and Current Focus

Parametron has one supported product execution path:
`Studio -> PDM -> Runner -> Engine -> CAD adapter`. The
[System Overview](system-overview.md) defines the component responsibilities and
the [Repository Boundaries](repo-boundaries.md) define repository ownership.

The completed public engineering implementation focus is the **Engine + FreeCAD**
deterministic local/headless runtime pipeline:

- **Engine** (`parametron-engine`) owns deterministic engineering validation,
  planning, execution, adapter contracts, and normalized engineering record
  production. It is a one-shot CLI executor, not a service.
- **FreeCAD** (`parametron-freecad`) is one CAD adapter/runtime implementation
  operating behind Engine-owned contracts.
- **PDM** (`parametron-pdm`) is the product orchestrator and API boundary; it
  is in initial implementation. Its design manifest lives in
  [PDM Documentation](../pdm/README.md).
- **Runner** is the persistent job execution service delivered with PDM in the
  initial phases.
- **Studio** is the future desktop client.

## Engine Independence

Engine is deterministic and PDM-independent. It supports standalone
local/headless CLI execution and does not require any other Parametron component
to validate, plan, or execute local projects. Standalone Engine use is a
development, diagnostics, and verification path, not a PDM-free end-user
operating mode.

Engine-produced records and runtime results are consumed by PDM where
applicable. PDM persists and organizes accepted outputs without reinterpreting
raw native evidence or duplicating Engine normalization and verification rules.

## Other Product Lines

The [System Overview](system-overview.md) defines the responsibilities of the
product components without prescribing their implementation status. Detailed
implementation documentation for components that do not have a public
repository yet remains outside this repository.
