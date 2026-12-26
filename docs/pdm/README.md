# Parametron PDM

PDM is Parametron's authoritative product-level orchestrator and API boundary.
It owns the product-facing HTTP API, server-side bare Git and content-addressed
object storage, checkout/locking policy, durable engineering data, policy
enforcement, job scheduling, and runner coordination.

The durable ownership boundary lives in the
[System Overview](../architecture/system-overview.md) and
[Repository Boundaries](../architecture/repo-boundaries.md). This area holds
PDM-specific design documentation.

## Status

`parametron-pdm` is the public PDM implementation repository. The design
manifest is a living document describing the intended PDM model and roadmap;
implementation details, commands, production operations runbook, and
repository-local procedure stay in the `parametron-pdm` repository. PDM's
production-readiness Phase 4 slice is complete, and Studio desktop client
implementation continues in `parametron-studio`.

## Design Manifest

The [PDM Design Manifest](manifest.md) records the target architecture,
storage model, checkout/checkin and global lock semantics, workflow and policy
model, notification engine, data model, API surface, and phased roadmap. It
also records the technical lessons adopted from Gitea and the DB project
pilot: server-side bare Git with object storage, database-backed global locks,
write-ahead check-in intents, outbound runner polling, append-only audit
events, per-branch commit serialization, local file-attribute handling, and
content-cache hardlink safety.

## Record-Package Ingestion Boundary

The bounded ownership and ingestion boundary between Engine record packages and
PDM durable storage/query is defined in
[Engine Record-Package Ingestion Boundary](record-package-ingestion.md). It
covers the retained normalized record families, raw-evidence separation,
managed PDM context associations, acceptance/identity principles, and
principle-level read/query ownership without fixing concrete schema or API
details.

## Related Documentation

- [Engine Record-Package Ingestion Boundary](record-package-ingestion.md) —
  bounded PDM ingestion ownership for Engine normalized record packages.
- [System Overview](../architecture/system-overview.md) — product-level
  component flow and responsibility boundaries.
- [Repository Boundaries](../architecture/repo-boundaries.md) — repository
  ownership rules.
- [Engine Documentation](../engine/README.md) — Engine CLI execution and
  engineering record contracts consumed by PDM.
