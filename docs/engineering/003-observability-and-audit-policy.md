# Observability and Audit Policy

> Requirements for logging, metrics, run identifiers, audit records, warnings, errors, and lineage tracking.

Related docs:
- `001-coding-standards.md` — logging standards
- `../repository/002-python-package-contract.md` — `TransformResult` contract
- `../operations/001-runtime-wrapper-contract.md` — how wrappers propagate context

## Core principle

Every transform execution must be **observable, auditable, and traceable**. If something goes wrong, an engineer must be able to reconstruct what happened from logs, metrics, and audit records alone — without re-running the transform or guessing.

## Run identifiers

### Required

- Every transform execution has a **unique `run_id`** assigned by the orchestration layer (ADF) or the wrapper
- The `run_id` is included in every log message, every metric, and every audit record
- The `run_id` is passed to the transform via `TransformConfig.run_id`
- The `run_id` is a string, typically a UUID v4 or a composite identifier

### Recommended format

```
{adf_pipeline_run_id}_{activity_name}_{timestamp}
```

Or simply a UUID v4 if ADF run IDs are not available (e.g., local testing).

### Correlation

- If ADF provides a pipeline run ID, it should be propagated as `config.pipeline_run_id`
- The transform's `run_id` and the ADF `pipeline_run_id` together provide end-to-end traceability

## Structured logging

### Required fields

Every log message must include:

| Field | Description | Example |
|---|---|---|
| `run_id` | Unique execution identifier | `"abc123-..."` |
| `package_name` | Transform package name | `"customer_dimension"` |
| `level` | Log level | `"INFO"` |
| `message` | Human-readable message | `"Read complete"` |
| `timestamp` | ISO 8601 timestamp | `"2026-03-17T14:30:00Z"` |

### Recommended additional fields

| Field | Description |
|---|---|
| `pipeline_run_id` | ADF pipeline run ID (if available) |
| `environment` | `dev` / `staging` / `prod` |
| `row_count` | For data-related messages |
| `duration_ms` | For performance-related messages |
| `source` | Source system/table for IO messages |
| `target` | Target system/table for IO messages |

### Log format

Use JSON-structured logging for machine parseability:

```json
{
  "timestamp": "2026-03-17T14:30:00.123Z",
  "level": "INFO",
  "message": "Read complete",
  "run_id": "abc123-def456",
  "package_name": "customer_dimension",
  "row_count": 245000,
  "duration_ms": 3420,
  "source": "customer_db.dbo.customers"
}
```

### Log level guidelines

| Level | Use for |
|---|---|
| `DEBUG` | Detailed tracing (column-level operations, intermediate steps) |
| `INFO` | Milestones: transform started, read complete, write complete, transform finished |
| `WARNING` | Data quality issues that don't block processing, deprecated patterns detected |
| `ERROR` | Failures that stop the transform |

### Required log points

Every transform must log at minimum:

1. **Transform started** — with config summary (no secrets)
2. **Source read complete** — with row count and duration
3. **Validation results** — pass or fail with details
4. **Transform processing complete** — with output row count
5. **Target write complete** — with row count and duration
6. **Transform finished** — with final status (success/failure) and total duration

## Metrics

### Required metrics per execution

| Metric | Type | Description |
|---|---|---|
| `rows_read` | counter | Total rows read from source |
| `rows_written` | counter | Total rows written to target |
| `rows_rejected` | counter | Rows that failed validation |
| `execution_duration_ms` | gauge | Total wall-clock duration |
| `read_duration_ms` | gauge | Time spent reading |
| `write_duration_ms` | gauge | Time spent writing |
| `transform_duration_ms` | gauge | Time spent on transform logic |
| `status` | label | `success`, `failure`, `partial` |

### Recommended metrics

| Metric | Type | Description |
|---|---|---|
| `null_count_{column}` | counter | Null counts for key columns |
| `distinct_count_{column}` | counter | Distinct value counts for key columns |
| `memory_peak_mb` | gauge | Peak memory usage (Polars path) |

### Metrics output

Metrics are captured in the `TransformResult` object and written to the audit record. Optionally, metrics may also be emitted to Azure Monitor, Application Insights, or a metrics store.

## Audit records

### Required

Every transform execution produces an **audit record** persisted to a central audit store.

### Audit record schema

```python
@dataclass
class AuditRecord:
    run_id: str
    pipeline_run_id: str | None
    package_name: str
    package_version: str
    runtime: str                       # "polars" | "pyspark"
    environment: str                   # "dev" | "staging" | "prod"
    status: str                        # "success" | "failure" | "partial"
    started_at: datetime
    finished_at: datetime
    duration_ms: int
    rows_read: int
    rows_written: int
    rows_rejected: int
    source_identifier: str             # Table/file/path that was read
    target_identifier: str             # Table/file/path that was written
    config_hash: str                   # Hash of the config (for reproducibility)
    error_summary: str | None          # First error message (if any)
    warnings: list[str]
    hostname: str                      # Execution host/cluster
    python_version: str
```

### Audit record persistence

**Required:**
- Audit records are written to a designated audit table/store after every execution
- The audit store is separate from the transform's target data
- Audit writes must not fail silently — if the audit record cannot be written, the transform should log an error (but the transform itself should not fail solely because audit persistence failed)

**Recommended:**
- Use a central audit database or Delta table
- Retain audit records for at least 90 days
- Make audit records queryable by `run_id`, `package_name`, `status`, and date range

## Warning and error conventions

### Warnings

- Warnings indicate issues that do not prevent the transform from completing
- Examples: unexpected null values in non-critical columns, data type coercions, source row counts outside historical norms
- Warnings are collected in `TransformResult.warnings`
- Warnings are logged at `WARNING` level
- Warnings are included in the audit record

### Errors

- Errors indicate issues that prevent the transform from producing correct output
- The transform should capture the error, set status to `"failure"`, and return
- Errors are collected in `TransformResult.errors`
- Errors are logged at `ERROR` level with stack traces
- The first error is summarized in the audit record's `error_summary`

### Forbidden

- Swallowing errors silently
- Logging errors as INFO or DEBUG
- Continuing processing after a critical validation failure without marking the result as partial or failed

## Lineage expectations

### Required

- Every audit record includes `source_identifier` and `target_identifier`
- These identifiers are specific enough to trace which data was read and where output was written

### Recommended

- Include column-level lineage in the migration spec (`mapping.md`)
- If the framework evolves to support automated lineage capture, use it
- Consider integration with Azure Purview or similar catalog for lineage registration

### Not required (yet)

- Automated column-level lineage capture in runtime — this is aspirational
- Real-time lineage graph updates — batch/periodic registration is sufficient
