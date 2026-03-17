# System Overview

> Defines the target architecture, component responsibilities, and system boundaries for the SSIS modernization initiative.

## Context

We have completed the lift-and-shift of SSIS packages into Azure Data Factory (ADF). ADF is operational as the orchestration layer. The current initiative replaces the **transformation business logic** that was embedded in SSIS packages with Python-based implementations, delivered as versioned wheel packages.

## Target architecture

```
┌─────────────────────────────────────────────────────────────┐
│                   Azure Data Factory                        │
│                                                             │
│  ┌──────────┐  ┌──────────────┐  ┌───────────────────────┐  │
│  │ Pipeline  │  │ Copy Activity│  │ Orchestration Logic   │  │
│  │ Triggers  │  │ (bulk moves) │  │ (sequencing, retries, │  │
│  │ Schedules │  │              │  │  branching, alerts)   │  │
│  └──────────┘  └──────────────┘  └──────────┬────────────┘  │
│                                              │               │
│         Invokes Python transform tasks       │               │
└──────────────────────────────────────────────┼───────────────┘
                                               │
                    ┌──────────────────────────┼──────────────────────┐
                    │                          ▼                      │
                    │    Python Transform Packages (wheel files)      │
                    │                                                 │
                    │  ┌────────────────┐  ┌────────────────────────┐ │
                    │  │ Polars path    │  │ PySpark path           │ │
                    │  │ (single-node)  │  │ (distributed/cluster)  │ │
                    │  └────────────────┘  └────────────────────────┘ │
                    │                                                 │
                    │  ┌────────────────────────────────────────────┐ │
                    │  │ Shared: contracts, validation, IO, config, │ │
                    │  │         logging, metrics, audit             │ │
                    │  └────────────────────────────────────────────┘ │
                    └─────────────────────────────────────────────────┘
                                               │
                    ┌──────────────────────────┼──────────────────────┐
                    │       Execution Targets   ▼                     │
                    │                                                 │
                    │  ┌──────────────┐  ┌───────────────────┐        │
                    │  │ Databricks   │  │ Synapse Spark     │        │
                    │  │ Jobs / Wheel │  │ Notebooks / Jobs  │        │
                    │  │ Tasks        │  │                   │        │
                    │  └──────────────┘  └───────────────────┘        │
                    │                                                 │
                    │  ┌──────────────────────────────────┐           │
                    │  │ Lightweight runtime (optional)   │           │
                    │  │ (small tasks, thin wrappers)     │           │
                    │  └──────────────────────────────────┘           │
                    └─────────────────────────────────────────────────┘
                                               │
                    ┌──────────────────────────┼──────────────────────┐
                    │        Data Layer         ▼                     │
                    │                                                 │
                    │  ┌────────────┐  ┌─────────────┐  ┌──────────┐ │
                    │  │ Azure SQL  │  │ ADLS / Blob │  │ Delta /  │ │
                    │  │ Databases  │  │ Storage     │  │ Lakehouse│ │
                    │  └────────────┘  └─────────────┘  └──────────┘ │
                    └─────────────────────────────────────────────────┘
```

## Component responsibilities

### Azure Data Factory (ADF)

| Responsibility | Details |
|---|---|
| Pipeline orchestration | Sequencing, branching, looping, fan-out/fan-in |
| Scheduling and triggering | Cron, event-based, tumbling window triggers |
| Data movement (Copy Activity) | Bulk data movement between stores |
| Retry and error handling at pipeline level | ADF-native retry policies |
| Alerting and monitoring at pipeline level | ADF monitoring, Azure Monitor integration |
| Parameter passing | Runtime parameters to downstream activities |
| Environment routing | Dev/staging/prod configuration |

**ADF does NOT contain transformation business logic.** It invokes Python packages that encapsulate that logic.

### Python transform packages

| Responsibility | Details |
|---|---|
| Transformation business logic | All rules, calculations, mappings, lookups, aggregations |
| Data validation | Input/output schema validation, data quality checks |
| Logging and metrics | Structured logging, row counts, timing, quality metrics |
| Audit trail | Audit records for each transform execution |
| Error signaling | Structured error output for upstream consumption |

### Execution targets

| Target | When to use |
|---|---|
| **Databricks jobs / wheel tasks** | PySpark workloads; large-scale distributed transforms |
| **Synapse Spark notebooks / jobs** | PySpark workloads within Synapse-native environments |
| **Lightweight runtime** | Small Polars-based transforms that don't require a cluster. Could be a container instance, a simple VM-based runner, or similar. Azure Functions may be suitable for very thin wrappers but is NOT the default for ETL workloads. |

## Packaging model

- Python transforms are built and delivered as **versioned wheel files** (`.whl`)
- Each migrated SSIS package becomes one or more Python packages
- Packages are versioned using semantic versioning
- Packages are published to a private package index (e.g., Azure Artifacts, Databricks workspace, or a private PyPI)
- The framework/shared libraries are also distributed as wheel packages

See: `../repository/002-python-package-contract.md`

## Runtime model

The framework supports two execution paths:

1. **Polars path** — for single-node, memory-manageable workloads
2. **PySpark path** — for distributed, large-scale, or lakehouse-native workloads

These are **not** forced into a single backend-agnostic abstraction. Shared contracts for metadata, validation, configuration, and IO are encouraged. Backend-specific implementations are permitted and expected where performance or API differences demand it.

See: `002-runtime-selection-policy.md`

## Boundaries

### Orchestration boundary

ADF owns orchestration. Python packages do not recreate pipeline sequencing, retry orchestration, or scheduling. Exception: local composability for testing (e.g., running a chain of transforms in a test harness) is permitted but must not become a production orchestration path.

### Packaging boundary

Production business logic lives in testable Python modules inside versioned packages. It does not live in:
- ADF pipeline expressions
- Notebook cells (as primary source of truth)
- SQL stored procedures (unless explicitly retained as legacy with a plan to migrate)

See: `003-notebook-policy.md`

### Configuration boundary

All environment-specific values (connection strings, storage accounts, database names, schema names, feature flags) are externalized. No secrets in code. No hardcoded environment-specific identifiers.

See: `../security/001-secrets-and-configuration-policy.md`

### Validation boundary

Every migrated package must demonstrate behavioral equivalence to the original SSIS logic. Validation is not optional. Cutover requires evidence from comparison runs.

See: `../migration/003-behavioral-equivalence-policy.md`, `../testing/002-definition-of-done.md`

### Operational boundary

All transforms produce structured logs, metrics, audit records, and error signals in a standard format. Observability is a first-class requirement, not an afterthought.

See: `../engineering/003-observability-and-audit-policy.md`

## Assumptions

1. ADF pipelines already exist and are operational from the lift-and-shift phase.
2. Source and target data stores are accessible from the execution targets.
3. A private package index is available or will be established.
4. CI/CD pipelines for building and publishing wheel files will be created.
5. Databricks and/or Synapse workspaces are provisioned.
6. Network connectivity between ADF, execution targets, and data stores is established.
7. The team has access to SSIS package definitions (XML/dtsx) for analysis.
