# Python Package Contract

> Defines what every migrated SSIS package must expose: required structure, entrypoints, interfaces, metadata, and configuration.

Related docs:
- `001-repo-structure.md` — where packages live
- `../engineering/001-coding-standards.md` — how to write the code
- `../operations/001-runtime-wrapper-contract.md` — how wrappers invoke packages
- `../architecture/002-runtime-selection-policy.md` — runtime selection

## Core principle

Every migrated SSIS package produces a Python package with a **predictable, contractual interface**. This contract enables:
- ADF and wrapper notebooks to invoke transforms uniformly
- CI/CD to build, test, and publish packages consistently
- AI coding editors to generate conformant code
- Human reviewers to know where to look

## Required package structure

```
packages/<package_name>/
├── pyproject.toml                    # Package metadata, dependencies, build config
├── README.md                         # Package overview, source SSIS package reference
├── src/
│   └── <package_name>/
│       ├── __init__.py               # Package version, public API exports
│       ├── entrypoint.py             # run() function — the primary entry point
│       ├── transforms.py             # Core transformation logic
│       ├── validation.py             # Input/output validation logic
│       ├── contracts.py              # Data contracts (schemas, column definitions)
│       └── sql/                      # SQL files (optional, if transform uses SQL)
│           └── *.sql
├── tests/
│   ├── unit/
│   │   ├── test_transforms.py
│   │   └── test_validation.py
│   ├── integration/
│   │   └── test_entrypoint.py
│   └── reconciliation/
│       └── test_reconciliation.py
└── migration/
    ├── spec.md                       # Migration specification (before implementation)
    ├── decision-log.md               # Runtime, scope, and design decisions
    ├── mapping.md                    # Source-to-target column/logic mapping
    └── reconciliation-plan.md        # Reconciliation approach and queries
```

## Required entrypoint interface

Every package must expose a `run()` function in `entrypoint.py` with the following signature pattern:

### For Polars-based packages

```python
from dataclasses import dataclass
from ssis_framework.config import TransformConfig
from ssis_framework.audit import AuditRecord

@dataclass
class TransformResult:
    """Standard result object returned by every transform."""
    status: str                    # "success" | "failure" | "partial"
    rows_read: int
    rows_written: int
    audit_record: AuditRecord
    errors: list[str]
    warnings: list[str]

def run(config: TransformConfig) -> TransformResult:
    """
    Execute the transform.

    Args:
        config: Fully resolved configuration for this run,
                including environment, run_id, source/target details.

    Returns:
        TransformResult with execution summary.

    Raises:
        No unhandled exceptions should escape. All errors are captured
        in TransformResult.errors and status is set to "failure".
    """
    ...
```

### For PySpark-based packages

```python
from pyspark.sql import SparkSession
from ssis_framework.config import TransformConfig
from ssis_framework.audit import AuditRecord

@dataclass
class TransformResult:
    status: str
    rows_read: int
    rows_written: int
    audit_record: AuditRecord
    errors: list[str]
    warnings: list[str]

def run(spark: SparkSession, config: TransformConfig) -> TransformResult:
    """
    Execute the transform.

    Args:
        spark: Active SparkSession provided by the execution environment.
        config: Fully resolved configuration for this run.

    Returns:
        TransformResult with execution summary.
    """
    ...
```

### Key interface rules

| Rule | Details |
|---|---|
| Function name | `run` — always |
| Location | `<package_name>/entrypoint.py` |
| Config parameter | Always `TransformConfig` from the framework |
| Spark parameter | Only for PySpark packages; passed by the wrapper, not created internally |
| Return type | Always `TransformResult` |
| Exception handling | Catch all exceptions internally; return failure status, never raise |
| Side effects | Only write to configured targets; no hidden side effects |

## Required metadata in `pyproject.toml`

```toml
[project]
name = "customer-dimension"
version = "1.0.0"
description = "Migrated transform: Customer Dimension SCD Type 2 load"
requires-python = ">=3.11"
dependencies = [
    "ssis-framework>=1.0.0",
    "polars>=1.0.0",       # or pyspark>=3.5.0
]

[project.optional-dependencies]
dev = [
    "pytest>=8.0",
    "pytest-cov>=5.0",
]

[tool.ssis-migration]
source-ssis-package = "CustomerDimension.dtsx"
runtime = "polars"              # or "pyspark"
migration-status = "in-progress"  # "spec" | "in-progress" | "testing" | "validated" | "production"
migrated-by = "engineer-name"
migration-date = "2026-03-17"

[build-system]
requires = ["setuptools>=75.0", "wheel"]
build-backend = "setuptools.build_meta"
```

The `[tool.ssis-migration]` section is **required** and provides machine-readable migration metadata.

### Migration status values

| Status | Meaning |
|---|---|
| `spec` | Migration spec written, implementation not started |
| `in-progress` | Implementation underway |
| `testing` | Implementation complete, testing/reconciliation in progress |
| `validated` | Tests pass, reconciliation confirms equivalence |
| `production` | Cutover complete, running in production |

## Required `__init__.py` exports

```python
"""Customer Dimension transform package."""

__version__ = "1.0.0"
__ssis_source__ = "CustomerDimension.dtsx"

from .entrypoint import run, TransformResult

__all__ = ["run", "TransformResult"]
```

## Required contracts (`contracts.py`)

Every package must define its input and output schemas explicitly:

```python
"""Data contracts for the Customer Dimension transform."""

from dataclasses import dataclass

@dataclass(frozen=True)
class SourceSchema:
    """Expected columns and types from the source."""
    CUSTOMER_ID: str = "customer_id"           # int64
    CUSTOMER_NAME: str = "customer_name"       # string
    ADDRESS: str = "address"                   # string
    EFFECTIVE_DATE: str = "effective_date"     # date
    # ... all columns with type annotations in comments

@dataclass(frozen=True)
class TargetSchema:
    """Expected columns and types in the output."""
    CUSTOMER_KEY: str = "customer_key"         # int64
    CUSTOMER_ID: str = "customer_id"           # int64
    CUSTOMER_NAME: str = "customer_name"       # string
    ADDRESS: str = "address"                   # string
    EFFECTIVE_FROM: str = "effective_from"     # date
    EFFECTIVE_TO: str = "effective_to"         # date | null
    IS_CURRENT: str = "is_current"            # boolean
    # ... all columns
```

The format may evolve (e.g., to use Pydantic models or Pandera schemas), but every package must have **explicit, reviewable** schema definitions.

## Required validation (`validation.py`)

Every package must validate:

1. **Input schema** — columns exist and types match expectations
2. **Output schema** — output conforms to the target contract
3. **Row count sanity** — output row count is within expected bounds relative to input
4. **Null checks** — required columns do not contain unexpected nulls
5. **Key uniqueness** — primary/business keys are unique where expected

Validation failures must be captured in `TransformResult.errors`, not silently ignored.

## Required migration artifacts

Before implementation begins, the `migration/` directory must contain:

| File | Content | Required before |
|---|---|---|
| `spec.md` | Full migration specification | Implementation |
| `decision-log.md` | Runtime, scope, design decisions | Implementation |
| `mapping.md` | Source-to-target column and logic mapping | Implementation |
| `reconciliation-plan.md` | How equivalence will be verified | Testing |

See:
- `../templates/package-migration-spec-template.md`
- `../governance/002-decision-log-template.md`
- `../templates/reconciliation-plan-template.md`

## Package dependencies

### Required dependency

Every transform package must depend on `ssis-framework`.

### Forbidden dependencies

- No direct dependencies on Azure SDK for auth (use framework abstractions)
- No direct imports of `dbutils` or `spark` globals (receive them via parameters)
- No dependencies on other transform packages (transforms are independent units)

### Recommended dependencies

- Use `polars` or `pyspark` — not both in the same package unless explicitly justified
- Pin major versions in `pyproject.toml`
- Use the framework's IO, config, and logging modules rather than rolling your own
