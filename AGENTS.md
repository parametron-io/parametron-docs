# Parametron Docs Agent Guide

Cross-repository working rules live in the `parametron-ecosystem` skill. This
repository owns the canonical cross-repository engineering documentation; read
the linked canonical files below instead of duplicating their rules here.

## Repository scope

`parametron-docs` owns public cross-repository architecture, adapter contracts,
conventions, phases, verification standards, and workflow documentation for the
Parametron product components (Studio, PDM, Runner, Engine, CAD adapters), with
implementation-local work owned by `parametron-engine`, `parametron-freecad`,
`parametron-pdm`, and `parametron-studio`.

Implementation code, runtime behavior, tests, stack decisions, commands, and
implementation-local documentation stay in the repository that owns the
behavior. Do not document unsupported behavior or make this repository a
private development journal or status store.

## Canonical navigation

- [README](README.md) and [Project Structure](project-structure.md) — repository entry points and document index
- [Contributing](CONTRIBUTING.md) — contribution scope and validation expectations
- [Repository Boundaries](docs/architecture/repo-boundaries.md) and [System Overview](docs/architecture/system-overview.md) — product-level ownership, component flow, and durable responsibility boundaries
- [Engine Documentation](docs/engine/README.md) — canonical Engine architecture, authoring, runtime, CLI, adapter, and record contracts
- [PDM Documentation](docs/pdm/README.md) — PDM design manifest, roadmap, and adopted engineering lessons
- [Development Workflow](docs/development/workflow.md) and [Verification Standard](docs/development/verification-standard.md) — cross-repository work and completion evidence
- [Phase System](docs/conventions/phases.md), [Naming Conventions](docs/conventions/naming.md), and [Commit Messages](docs/conventions/commit-messages.md) — canonical process and naming rules

## Editing rules

- Describe the current implemented behavior; preserve the distinction between
  current implementation, future design, and historical material.
- Keep cross-repository contracts synchronized with the owning source
  repositories. If source, tests, and documentation disagree, investigate the
  discrepancy instead of choosing whichever version is convenient.
- Follow the canonical naming conventions, including lowercase hyphenated names
  for multi-word documentation files.
- Use relative Markdown links for repository-local files and verify they resolve.
- Preserve the canonical `raw evidence` versus normalized `record` terminology
  and other terminology defined in the naming conventions.

## Validation

This repository has no code or runtime test suite. For documentation changes:

- verify repository-relative Markdown links resolve and code fences are balanced
- confirm examples and contract statements agree with the owning repository's
  source, tests, and permanent documentation
- run `git diff --check` and review the complete diff for unintended changes
- keep behavior changes and their test validation in the owning repository;
  update this repository only after the owning repository behavior is established
