# Parametron Docs

Public engineering documentation for Parametron, an early-stage project for
deterministic engineering automation and CAD runtime integration.

Parametron is early-stage. Parametron uses one product execution flow for both
single-user and multi-user installations: `Studio -> PDM -> Runner -> Engine ->
CAD adapter`. PDM (`parametron-pdm`) is in initial implementation; the
completed public engineering implementation focus remains **Engine + FreeCAD**.

- `parametron-engine` — deterministic engineering validation, planning,
  execution, adapter contracts, and normalized engineering record production.
- `parametron-freecad` — FreeCAD runtime operations behind Engine-owned
  contracts.
- `parametron-pdm` — initial implementation of the product-facing PDM API,
  storage, locking, and job orchestration; see the
  [PDM Design Manifest](docs/pdm/manifest.md).

## Scope of This Repository

This repository owns the **public cross-repository engineering architecture,
conventions, and workflow documentation** for the Parametron product components.

- Implementation-local documentation stays in the repository that owns the
  behavior.
- Other Parametron product names and product lines (such as Studio) exist, but
  their architecture and plans are outside the scope of this repository.
- A reference here does not imply that a component is available or
  production-ready.

## Where to Start

| Guide | Purpose |
| --- | --- |
| [Product Family](docs/architecture/product-family.md) | Minimum naming and product-boundary context |
| [System Overview](docs/architecture/system-overview.md) | Product-level component flow and responsibility boundaries |
| [Repository Boundaries](docs/architecture/repo-boundaries.md) | Ownership boundaries for Studio, PDM, Runner, Engine, and CAD adapters |
| [Engine Documentation](docs/engine/README.md) | Canonical current Engine engineering documentation |
| [PDM Documentation](docs/pdm/README.md) | PDM design manifest, roadmap, and adopted engineering lessons |
| [Development Workflow](docs/development/workflow.md) | GitHub-native work state and cross-repository coordination |
| [Phase System](docs/conventions/phases.md) | Phase definitions and characteristics |
| [Naming Conventions](docs/conventions/naming.md) | Shared terminology and naming rules |
| [Commit Messages](docs/conventions/commit-messages.md) | Commit format and issue references |
| [Verification Standard](docs/development/verification-standard.md) | Validation and completion evidence |

For the documentation inventory, see [Project Structure](project-structure.md).

Live engineering work is tracked in GitHub Issues and coordinated in the public
organization GitHub Project **Parametron Engineering**, not in this repository.

## Contributing

Documentation corrections, clarifications, and focused proposals are welcome.
Read [Contributing](CONTRIBUTING.md) before preparing a change.

## License

Documentation in this repository is licensed under the
[Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/).
