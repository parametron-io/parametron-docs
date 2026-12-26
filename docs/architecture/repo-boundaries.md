# Parametron Repository Boundaries

This document defines the ownership boundaries for the Parametron product
components: **Studio**, **PDM**, **Runner**, **Engine**, and **CAD adapters**
(with **FreeCAD** as the first adapter implementation).

The goal is to prevent responsibility drift: no repository grows into another
repository's role.

## Current Product Model

```text
Studio
  -> PDM
      -> Runner
          -> Engine (one job-scoped CLI process)
              -> CAD adapter
                  -> FreeCAD or another configured CAD runtime
          <- Engine results, records, and artifacts
      <- job status and execution outputs
  <- project, job, and engineering results
```

This is the single supported end-user execution path for both single-user and
multi-user deployments. The components have separate responsibilities, but they
do not form separate operating modes. See the
[System Overview](system-overview.md) for the durable product-level
responsibility definitions.

Engine runs standalone, locally and headlessly, and does not require any
external service to validate, plan, or execute local projects. Standalone
Engine use is a development, diagnostics, and automated-verification path; it
is not a PDM-free end-user operating mode and does not replace the product
execution flow.

## Studio

Studio (`parametron-studio`) owns:

- the desktop user experience, project interaction, DSL authoring, engineering
  views, and user-initiated operations;
- PDM API client behavior and the local content-addressed cache used to avoid
  redundant binary downloads.

Implementation-local desktop architecture, stack decisions, commands, and
Phase tracking live in `parametron-studio` (current Phase:
[Studio desktop client foundation](https://github.com/parametron-io/parametron-studio/issues/1)).
This document owns only the cross-repository Studio boundary.

Studio does not own:

- direct Engine invocation or an alternative Engine execution path;
- job scheduling, durable engineering storage, or CAD-native execution;
- engineering dependency/reference resolution (including checkout-time
  dependency expansion).

## PDM

PDM (`parametron-pdm`) is the authoritative product-level orchestrator and API
boundary. It owns:

- the single product-facing HTTP API consumed by Studio and other authorized
  clients;
- project and repository management, server-side bare Git, content-addressed
  object storage with presigned URLs, hard-fork provenance, and global online
  checkout/locking policy;
- durable engineering data, resource and revision history, append-only audit
  events, and retrieval;
- declarative RBAC, workflow, metadata, and native notification policy
  validation and enforcement;
- accepting execution requests, resolving repository/job inputs, scheduling
  jobs, issuing short-lived job-scoped tokens, selecting eligible runners,
  tracking job state, and accepting execution outputs for persistence.

PDM does not own:

- Engine validation, planning, engineering verification, or CAD-native
  operations;
- normalized engineering record semantics or raw CAD evidence interpretation.

The PDM living design manifest is maintained in
[PDM Documentation](../pdm/README.md).

## Runner

Runner (`parametron-runner`, delivered with PDM in the initial phases) owns:

- worker registration, capability reporting (OS, tool/adapter versions, and CAD
  `license_slots`), and job acceptance via outbound polling;
- job-scoped workspace materialization using short-lived job-scoped tokens and
  PDM API / presigned object-storage URLs, without direct bare-Git access;
- host capability matching, starting job executables, capturing logs, and
  collecting declared outputs;
- cancellation, timeouts, execution failures, and reporting to PDM.

Runner is not Engine-specific and does not own:

- engineering DSL semantics, normalized CAD evidence, or product-level
  workflow and persistence decisions.

## Engine

Engine (`parametron-engine`) is a deterministic, headless, CLI-invoked
engineering executor. Runner starts Engine for a specific job and Engine exits
after the invocation.

Engine owns:

- DSL and table validation;
- intermediate representation and deterministic planning;
- simulation and deterministic engineering execution;
- adapter contracts and CAD capability invocation (observation, mutation,
  export, reference graph);
- normalization of CAD runtime results;
- normalized engineering record production and deterministic failure
  classification;
- local record/artifact package production for standalone use.

Engine does not own:

- product orchestration, durable VCS history, user authorization, persistent
  job scheduling, or runner fleet management;
- runtime-specific CAD execution, product workflow and policy, or durable
  product storage;
- a persistent service lifecycle or a product-facing HTTP API.

## CAD Adapters

CAD adapters are runtime-specific execution layers behind Engine-owned
contracts. `parametron-freecad` is one adapter/runtime implementation; other
adapters may exist in the future.

CAD adapters own:

- CAD runtime bootstrapping and compatibility checks
- document opening, observation, and reference traversal through runtime APIs
- document mutation and recompute
- geometry and drawing export
- runtime-specific error capture
- returning raw evidence to Engine

CAD adapters do not own:

- Engine planning
- workflow or policy
- durable product storage
- normalized durable record contracts beyond runtime result contracts

CAD adapters return raw evidence to Engine. Engine normalizes that evidence
into engineering records.

## FreeCAD

FreeCAD is one CAD adapter/runtime implementation. It executes CAD-native
operations behind Engine-owned contracts and returns raw evidence.
Engine + FreeCAD are the immediate public engineering implementation focus.

## Normalized Records

Engine is the producer of engineering facts: execution, artifact, observation,
parameter, reference graph, BOM/component, failure, and verification records.

In standalone use, Engine writes a local record/artifact package. Engine-produced
records may be consumed by PDM and associated with revisions; PDM persists and
organizes accepted outputs without reinterpreting raw native evidence or
duplicating Engine normalization and verification rules. The bounded ingestion
boundary for retained families, raw-evidence separation, managed-context
association, and principle-level query ownership is defined in
[PDM Engine Record-Package Ingestion Boundary](../pdm/record-package-ingestion.md).

## Determinism Boundaries

Determinism is a tested property, not a descriptive claim.

- Engine must ensure deterministic validation, planning, execution records,
  failure classification, normalized adapter outputs, stable artifact identity,
  explicit provenance, and deterministic local record/artifact packages where
  claimed.
- CAD adapters must ensure stable runtime result contracts where possible,
  explicit runtime errors, no hidden direct writes outside the Engine contract,
  and no unclassified nondeterministic output leaking into normalized records.
- Runner must report execution outcomes and failures explicitly rather than
  silently substitute or reinterpret engineering results.
- PDM must preserve the association between a job, its selected project
  revision and declared inputs, its execution evidence, and its recorded
  outputs.

## Cross-Repository Dependencies

Cross-repository dependencies are explicit. The issue lives in the repository
that owns the work, linked through GitHub's native blocked-by / blocking issue
relationships and marked with the `external` label on the dependent issue.

Do not create a placeholder issue in a repository that does not own the work,
and do not implement another repository's responsibility locally to unblock a
phase. Use fixtures, mocks, or documented contracts instead.

See [Development Workflow](../development/workflow.md) for the full coordination
rules.

## Summary

```text
Studio       = desktop UI/UX; PDM API client
PDM          = single product-facing API, VCS, policy, persistence,
               orchestration, and job scheduling
Runner       = persistent Linux/Windows-capable job execution service
Engine       = one-shot, headless CLI engineering executor and record producer
CAD adapters = runtime-specific CAD operations behind Engine contracts
FreeCAD      = one CAD adapter/runtime implementation
```

The system has one supported end-user execution path:
Studio -> PDM -> Runner -> Engine -> CAD adapter.
