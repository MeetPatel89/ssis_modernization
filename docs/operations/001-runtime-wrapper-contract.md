# Runtime Wrapper Contract

> Defines how execution environments (Databricks, Synapse, lightweight runtimes) invoke Python transform packages, and what wrappers must do.

Related docs:
- `../architecture/001-system-overview.md` — execution targets
- `../architecture/003-notebook-policy.md` — notebook as wrapper
- `../repository/002-python-package-contract.md` — package `run()` interface
- `../engineering/003-observability-and-audit-policy.md` — run_id propagation

## Core principle

Wrappers are **thin bridge code** that connects the execution environment to the package's `run()` function. They translate environment-specific inputs (Databricks widgets, ADF parameters, Spark session) into the standard `TransformConfig` and invoke the package. They do not contain business logic.

## Wrapper responsibilities

| Responsibility | Details |
|---|---|
| **Receive parameters** | From ADF activity, Databricks widgets, job arguments, or environment variables |
| **Construct `TransformConfig`** | Load environment config, merge runtime parameters, resolve secrets |
| **Set up logging** | Initialize the framework's structured logging |
| **Provide Spark session** (if PySpark) | Pass the existing SparkSession; do not create a new one |
| **Invoke `run()`** | Call the package's entrypoint |
| **Return result** | Return status to the caller (ADF, Databricks notebook exit, process exit code) |
| **Handle wrapper-level errors** | If the wrapper itself fails (bad config, missing parameters), return a clear error |

## What wrappers must NOT do

- Contain transformation logic
- Modify data before or after calling `run()`
- Catch and swallow errors from `run()` (report them)
- Create database tables or schema objects
- Perform orchestration (call other packages, implement retry loops)

## Wrapper patterns by execution target

### Databricks — notebook wrapper

```python
# notebooks/wrappers/customer_dimension.py
# Wrapper for: customer_dimension v1.0.0
# Runtime: polars

from customer_dimension import run
from ssis_framework.config import load_config
from ssis_framework.logging import setup_logging
import json

# Receive parameters from ADF / Databricks job
env = dbutils.widgets.get("env")
run_id = dbutils.widgets.get("run_id")
pipeline_run_id = dbutils.widgets.get("pipeline_run_id")
business_date = dbutils.widgets.get("business_date")

# Load config
config = load_config(
    env=env,
    run_id=run_id,
    pipeline_run_id=pipeline_run_id,
    overrides={"business_date": business_date},
)

# Set up logging
setup_logging(config)

# Execute
result = run(config=config)

# Return result to ADF
dbutils.notebook.exit(json.dumps({
    "status": result.status,
    "rows_read": result.rows_read,
    "rows_written": result.rows_written,
    "errors": result.errors,
}))
```

### Databricks — notebook wrapper (PySpark)

```python
# notebooks/wrappers/order_fact_load.py
# Wrapper for: order_fact_load v1.0.0
# Runtime: pyspark

from order_fact_load import run
from ssis_framework.config import load_config
from ssis_framework.logging import setup_logging
import json

env = dbutils.widgets.get("env")
run_id = dbutils.widgets.get("run_id")
pipeline_run_id = dbutils.widgets.get("pipeline_run_id")
business_date = dbutils.widgets.get("business_date")

config = load_config(
    env=env,
    run_id=run_id,
    pipeline_run_id=pipeline_run_id,
    overrides={"business_date": business_date},
)

setup_logging(config)

# Pass the existing Spark session
result = run(spark=spark, config=config)

dbutils.notebook.exit(json.dumps({
    "status": result.status,
    "rows_read": result.rows_read,
    "rows_written": result.rows_written,
    "errors": result.errors,
}))
```

### Databricks — Python wheel task (no notebook)

For Databricks Python wheel tasks, the entrypoint is invoked directly. Add a `__main__.py` or CLI entrypoint:

```python
# src/customer_dimension/__main__.py

import argparse
import json
import sys

from ssis_framework.config import load_config
from ssis_framework.logging import setup_logging
from . import run

def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--env", required=True)
    parser.add_argument("--run-id", required=True)
    parser.add_argument("--pipeline-run-id", default=None)
    parser.add_argument("--business-date", required=True)
    args = parser.parse_args()

    config = load_config(
        env=args.env,
        run_id=args.run_id,
        pipeline_run_id=args.pipeline_run_id,
        overrides={"business_date": args.business_date},
    )
    setup_logging(config)

    result = run(config=config)

    print(json.dumps({
        "status": result.status,
        "rows_read": result.rows_read,
        "rows_written": result.rows_written,
        "errors": result.errors,
    }))

    sys.exit(0 if result.status == "success" else 1)

if __name__ == "__main__":
    main()
```

### Lightweight runtime (container / VM)

Same as the `__main__.py` pattern above. The container entrypoint calls the package directly.

### ADF integration

ADF invokes wrappers via:
- **Databricks Notebook Activity** — calls the notebook wrapper, passes parameters via widgets
- **Databricks Python Wheel Activity** — calls `__main__.py` directly
- **Synapse Notebook Activity** — similar to Databricks notebook pattern

ADF receives the result from the wrapper and uses it for pipeline control flow (success/failure branching, alerting).

## Run ID propagation

```
ADF Pipeline Run ID ──────────┐
                               ▼
ADF Activity ──> Wrapper ──> TransformConfig.pipeline_run_id
                               │
                               ├──> TransformConfig.run_id (generated or passed)
                               │
                               ├──> Every log message
                               ├──> Every metric
                               └──> Audit record
```

The wrapper is responsible for:
1. Receiving the ADF pipeline run ID (if available)
2. Generating or receiving the transform-level run ID
3. Passing both into `TransformConfig`

## Error handling in wrappers

```python
# Pattern for wrapper-level error handling
try:
    config = load_config(...)
    setup_logging(config)
    result = run(config=config)
    # return result to caller
except Exception as e:
    # Wrapper-level failure (config loading, setup, etc.)
    # This is different from a transform-level failure
    error_output = json.dumps({
        "status": "wrapper_error",
        "errors": [f"Wrapper failed: {e}"],
    })
    # Log to stderr since logging may not be set up
    print(error_output, file=sys.stderr)
    sys.exit(2)  # Distinct from transform failure (exit 1)
```

## Exit code conventions

| Exit code | Meaning |
|---|---|
| `0` | Transform succeeded |
| `1` | Transform failed (business logic, validation, or data error) |
| `2` | Wrapper failed (config loading, setup, environment issue) |
