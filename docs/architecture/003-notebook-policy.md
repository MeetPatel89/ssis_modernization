# Notebook Policy

> Defines the permitted and prohibited uses of notebooks (Databricks, Synapse, Jupyter) in the modernization initiative.

Related docs:
- `001-system-overview.md` — packaging boundary
- `../repository/002-python-package-contract.md` — where production logic lives
- `../operations/001-runtime-wrapper-contract.md` — wrapper patterns

## Core principle

**Notebooks are not the system of record for business logic.** Production transformation logic lives in versioned, testable Python packages (wheel files). Notebooks serve supporting roles only.

## Permitted uses

### Thin execution wrappers

Notebooks may serve as the execution entry point that ADF or a scheduler invokes, provided they:
- Import and call the package entrypoint
- Pass configuration/parameters from the execution environment
- Do not contain transformation logic beyond what is needed to bridge the runtime environment to the package API

Example of an acceptable wrapper notebook:

```python
# Databricks notebook - wrapper for customer_dimension transform
# This notebook is a thin wrapper. Business logic lives in the package.

from ssis_transforms.customer_dimension import run
from ssis_framework.config import load_config
from ssis_framework.logging import setup_logging

# Load config from Databricks widgets or job parameters
config = load_config(
    env=dbutils.widgets.get("env"),
    run_id=dbutils.widgets.get("run_id"),
)

setup_logging(config)
result = run(spark=spark, config=config)

# Signal result back to ADF via notebook exit value
dbutils.notebook.exit(result.to_json())
```

### Exploration and prototyping

Notebooks may be used for:
- Exploring source data during migration analysis
- Prototyping transform logic before packaging
- Ad-hoc data quality investigations
- One-time data fixes (with audit trail)

Exploration notebooks must be clearly separated from production wrappers (see repo structure).

### Diagnostics and debugging

Notebooks may be used to:
- Inspect intermediate outputs during development
- Run reconciliation queries manually
- Debug transform failures in a live environment

## Prohibited uses

### Business logic as notebook cells

**Forbidden.** Do not implement transformation business logic directly in notebook cells that are then executed as production code. This includes:
- Data transformations written directly in cells
- Business rules encoded in cell-local functions
- SQL queries embedded in cells that are the only place the logic exists

### Notebook-only deployment

**Forbidden.** A transform that exists only as a notebook, with no corresponding Python package, is not a valid migration output. Notebooks are not versionable, testable, or packageable in the same way as Python modules.

### Notebook-as-orchestrator

**Forbidden.** Do not use `dbutils.notebook.run()` chains or `%run` magic to build orchestration flows inside notebooks. Orchestration belongs in ADF.

### Hardcoded configuration in notebooks

**Forbidden.** Notebooks must not contain hardcoded connection strings, storage paths, database names, or credentials. All configuration passes through the config system.

## Source-of-truth rule

For any given transform:
- The **Python package** is the source of truth for business logic
- The **notebook** (if used) is a deployment artifact that invokes the package
- The **ADF pipeline** is the source of truth for orchestration

If the notebook and the package disagree, the package is correct and the notebook must be updated.

## Wrapper pattern expectations

When notebooks serve as wrappers, they must:

1. Be minimal — under 30 lines of substantive code (excluding comments and boilerplate)
2. Import from the package, not re-implement logic
3. Handle only environment bridging (loading widgets, setting up Spark session references, returning exit values)
4. Include a header comment identifying the package and version they wrap
5. Be stored in a designated directory in the repository (see `../repository/001-repo-structure.md`)

## Versioning

- Wrapper notebooks are version-controlled in the repository alongside the packages they wrap
- Exploration notebooks may be version-controlled but are not required to be
- Notebooks deployed to Databricks/Synapse workspaces must be synced from the repository, not edited in-place in the workspace
