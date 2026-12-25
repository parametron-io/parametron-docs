# Parametron System Overview

## Purpose

This document defines the target product-level architecture and durable
responsibility boundaries of Parametron. It describes the intended system
model, not the implementation status of individual repositories or work items.

Parametron uses one product execution flow for both single-user and
multi-user installations:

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

The components have separate responsibilities, but they do not form separate
end-user operating modes.

## Components and Ownership

### Studio — User Interface

Studio owns the desktop user experience, including project interaction, DSL
authoring, engineering views, and user-initiated operations.

- Studio communicates with PDM through the PDM API (without a local `.git`
  working copy) and maintains a local content-addressed cache to avoid
  redundant binary downloads.
- Studio does not invoke Engine directly or provide an alternative Engine API
  execution path.
- Studio does not own job scheduling, durable engineering storage, or CAD-native
  execution.

There is no separate PDM-free Studio operating mode.

### PDM — Product Orchestrator and API Boundary

PDM is the authoritative product-level orchestration and data-management
component. It owns:

- the product-facing HTTP API consumed by Studio and other authorized clients;
- project and repository management, server-side bare Git and content-addressed
  object storage (with presigned URLs), hard-fork provenance, and global
  online checkout/locking policy;
- durable engineering data, resource and revision history, append-only audit
  events, and retrieval;
- declarative RBAC, workflow, metadata, and native notification policy
  validation and enforcement;
- accepting execution requests, resolving repository/job inputs, scheduling
  jobs, issuing short-lived job-scoped tokens, and selecting eligible runners;
- tracking job state and accepting execution outputs for persistence.

PDM is the single **product-facing API entry point**. Internal communication
between PDM and runners may use a separate job transport/protocol; it does not
constitute a second end-user API.

PDM owns the API contract, which may be described through OpenAPI and exposed
through an interactive Swagger UI. Interactive API documentation does not
bypass normal authentication, authorization, or execution policy.

PDM validates declarative product/workflow policies (`.parametron`), but it
does not perform Engine validation, planning, engineering verification, or
CAD-native operations.

### Runner — Persistent Job Execution Service

Runner is a persistent worker service that accepts PDM-assigned jobs and
executes them on an eligible host. Runner owns:

- worker registration, capability reporting (including OS, tool/adapter
  versions, and CAD `license_slots`), and job acceptance via outbound polling;
- job-scoped workspace materialization (using short-lived job-scoped tokens and
  PDM API / presigned object-storage URLs, without direct bare-Git access) and
  process lifecycle management;
- host capability matching for operating systems and installed tools;
- starting job executables, capturing logs, and collecting declared outputs;
- cancellation, timeouts, execution failures, and reporting to PDM.

Runner is **not Engine-specific**. Its execution abstraction may support
other authorized tools, although Engine is the CAD engineering executable
in the Parametron workflow.

Runner is designed for Linux and Windows hosts. Native CAD requirements,
licensing, session constraints, and runtime compatibility remain explicit
host/adapter concerns; support for one host or CAD runtime does not imply
support for every other combination.

Runner does not interpret engineering DSL semantics, normalize CAD evidence,
or make product-level workflow and persistence decisions.

### Engine — Job-Scoped Engineering Executor

Engine is a deterministic, headless, CLI-invoked engineering executor.

- Runner starts Engine for a specific job; Engine exits after the invocation.
- Engine is **not a persistent daemon**, a system service, or an HTTP server.
- Engine has no product-facing HTTP API.
- Engine owns DSL and table validation, intermediate representation,
  engineering planning, simulation, execution, and verification.
- Engine owns CAD adapter contracts, CAD capability invocation, runtime
  evidence validation and normalization, deterministic failure classification,
  and engineering record/artifact-package production.
- Engine retains its isolated CAD working-copy guarantees and does not mutate
  the authoritative source document in place.

The CLI and machine-readable input/output contracts are the Runner-to-Engine
execution boundary. Engine may also be invoked directly for development,
diagnostics, and automated verification; this is not a supported PDM-free
end-user operating mode or an alternate Studio integration.

Engine does not own product orchestration, durable VCS history, user
authorization, persistent job scheduling, or runner fleet management. It does
not require PDM or Studio logic inside its engineering execution core.

### CAD Adapters — Native CAD Execution

CAD adapters run behind Engine-owned runtime contracts and own:

- CAD runtime bootstrapping and compatibility checks;
- document opening, native observation, and reference traversal;
- native mutation, recomputation, and persistence;
- supported geometry/drawing exports and runtime-specific diagnostics;
- returning raw runtime evidence to Engine.

FreeCAD is one CAD adapter/runtime implementation. Other CAD runtimes can use
the same Engine-owned adapter boundary without moving native execution or
observation logic into Engine.

CAD adapters do not own Engine planning, normalized engineering records, PDM
workflow policy, or durable product storage.

## Repository-Defined Job Execution

CAD project repositories may declare jobs using YAML. A job definition
expresses execution intent and the required runner capabilities or tools.

```text
versioned project repository
  + job definition (YAML)
  + DSL / tables / CAD resources
      -> PDM resolves the requested revision and job
      -> PDM assigns an eligible Runner
      -> Runner stages the job and invokes Engine CLI
      -> Engine validates, plans, and executes via CAD adapters
      -> Runner collects job outputs and reports completion
      -> PDM applies product policy and persists accepted results
```

The YAML job definition does **not** replace the engineering DSL. Job
orchestration and host selection belong to PDM/Runner; engineering intent,
planning, and verification belong to Engine.

The specific YAML schema, runner wire protocol, and command syntax are owned
by their respective contracts and are not established by this overview.

## Local and Distributed Deployment

Parametron has one logical architecture regardless of deployment topology.

**Single-user installation:** Studio, PDM, Runner, Engine, and an available CAD
runtime may run on the same computer. PDM remains the product API and
orchestrator. The user does not need an external cloud service merely to
execute locally.

**Multi-user installation:** Studio clients may connect to a central PDM;
PDM may coordinate multiple runners on different hosts. Windows runners
can serve Windows-specific CAD runtimes while Linux runners can serve
compatible Linux workloads.

These are deployment arrangements, not separate Local/Managed product modes.
The Studio-to-PDM-to-Runner-to-Engine responsibility chain does not change.

Only PDM and Runner are expected to have persistent service lifecycles in
this chain. Engine is started per job; native CAD processes are controlled
within the execution boundary.

## Working Copy, Resource Identity, and Provenance

PDM owns the authoritative project revision and product-level version-control
lifecycle. Runner owns the job workspace and process lifecycle. Engine owns
the isolation and engineering correctness of CAD execution within the
provided job inputs.

```text
authoritative versioned project resources (PDM / VCS)
  -> job-scoped materialization (Runner)
      -> isolated CAD working copy (Engine)
          -> native CAD operations (adapter)
          -> raw runtime evidence
      -> Engine-normalized records and declared artifacts
  -> PDM-managed result history and policy
```

Logical project resource identity, project-source coordinates, attempt-relative
materialization coordinates, and native CAD object identities remain distinct.
Host-specific absolute paths must not become durable engineering identities.

Engine produces engineering facts and explicit provenance. PDM persists and
organizes accepted outputs and histories; it does not reinterpret raw native
evidence or duplicate Engine normalization and verification rules.

CAD execution must preserve source-document isolation. A failed attempt must
not modify the authoritative source resources in place.

## Determinism and Verification

Determinism is a verified engineering property, not an assumption about
scheduler order or runner placement.

- Engine must provide deterministic validation, planning, verification,
  failure classification, normalized records, stable artifact identities,
  and record packages wherever those guarantees are claimed.
- CAD adapters must expose stable runtime contracts and explicit native
  failures, without allowing unclassified runtime nondeterminism to become
  normalized engineering facts.
- Runner must report execution outcomes and failures explicitly rather
  than silently substitute or reinterpret engineering results.
- PDM must preserve the association between a job, its selected project
  revision and declared inputs, its execution evidence, and its recorded
  outputs.

Engineering determinism is demonstrated through repeatable tests with
explicit expected results. Runner availability and scheduling choices do
not, by themselves, define the identity or correctness of engineering
results.

## Architectural Summary

```text
Studio       = desktop UI/UX; PDM API client
PDM          = single product-facing API, VCS, policy, persistence,
               orchestration, and job scheduling
Runner       = persistent Linux/Windows-capable job execution service
Engine       = one-shot, headless CLI engineering executor and record producer
CAD adapters = runtime-specific native CAD operations behind Engine contracts
FreeCAD      = one CAD adapter/runtime implementation
```

The system has **one supported end-user execution path**:
Studio -> PDM -> Runner -> Engine -> CAD adapter.

Engine is not a service; Studio does not bypass PDM; Runner does not own
engineering semantics; and PDM does not become the engineering execution
engine. The same responsibilities apply to local and distributed deployments.
