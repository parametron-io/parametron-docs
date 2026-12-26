# Parametron Product Family

## Purpose

This document establishes the minimum naming and product-boundary context
needed to read the rest of this repository without ambiguity. It does not
document product architecture.

## Naming

**Parametron** is the family name. Unqualified "Parametron" refers to the
family, not to any single component.

Individual engineering components are named `parametron-<component>`, for
example `parametron-engine`, `parametron-freecad`, `parametron-pdm`, and
`parametron-studio`. See [Naming Conventions](../conventions/naming.md).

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
- **PDM** (`parametron-pdm`) is the product orchestrator and API boundary; its
  design manifest lives in [PDM Documentation](../pdm/README.md) and its
  production operations/runbooks live in the PDM repository.
- **Runner** is the persistent job execution service delivered with PDM.
- **Studio** (`parametron-studio`) is the desktop client repository; its
  implementation-local stack, commands, and Phase tracking live there.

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
implementation documentation, stack decisions, commands, and Phase tracking
remain in each component's owning repository (`parametron-engine`,
`parametron-freecad`, `parametron-pdm`, and `parametron-studio`).
