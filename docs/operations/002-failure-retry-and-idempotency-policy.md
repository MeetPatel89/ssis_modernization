# Failure, Retry, and Idempotency Policy

> How transforms handle failures, how retries work, and what idempotency guarantees must be provided.

Related docs:
- `001-runtime-wrapper-contract.md` — wrapper error handling
- `../engineering/001-coding-standards.md` — error handling patterns
- `../engineering/002-io-and-data-access-policy.md` — idempotency strategies
- `../engineering/003-observability-and-audit-policy.md` — error logging

## Failure semantics

### Transform-level failures

A transform fails when it cannot produce correct output. Failure is signaled via `TransformResult.status = "failure"` and a non-zero exit code from the wrapper.

### Categories of failure

| Category | Examples | Transform behavior | Retry strategy |
|---|---|---|---|
| **Input validation failure** | Missing columns, wrong types, unexpected nulls | Fail immediately, report what's wrong | Do NOT retry (same input = same failure) |
| **Data quality failure** | Business key violations, referential integrity issues | Fail immediately, report details | Do NOT retry unless input data is fixed |
| **Infrastructure failure** | Database connection timeout, storage unavailable, OOM | Fail, report the error | Retry via ADF (transient) |
| **Logic error (bug)** | Unhandled exception, division by zero, index out of range | Fail, log stack trace | Do NOT retry (fix the code) |
| **Partial failure** | Some rows processed, some failed | Set status to `"partial"`, report counts | Depends on idempotency strategy |

### Required failure behavior

1. **Never produce incorrect output silently.** If the transform cannot guarantee correctness, it must fail.
2. **Never leave partial writes without documentation.** If a failure occurs mid-write, the idempotency strategy must handle it.
3. **Always return a `TransformResult`** — even on failure. The result captures errors, row counts, and audit data.
4. **Always log the failure** with structured logging including run_id and error details.
5. **Always produce an audit record** — even for failed runs. The audit record shows that the run was attempted and failed.

### Forbidden failure behaviors

- Swallowing exceptions and returning `status = "success"`
- Retrying internally within the transform (let ADF handle retries)
- Writing partial results to the production target without flagging the run as `"partial"`
- Exiting the process without returning a result (crash without reporting)

## Retry policy

### Principle

**Transforms do not retry internally. ADF handles retries.**

Retries are the responsibility of the orchestration layer (ADF). The transform is designed to be re-invoked safely.

### ADF retry configuration

ADF pipeline activities should be configured with:
- **Retry count:** 1-3 retries for infrastructure failures
- **Retry interval:** Start at 30 seconds, use exponential backoff
- **Retry on:** Activity failure (non-zero exit code)
- **Do not retry on:** Specific error patterns that indicate non-transient failures (validation errors, data quality issues)

### What makes a transform safely retryable

A transform is safely retryable if:
1. It is **idempotent** — re-running produces the same result, not duplicate data
2. It does not have **non-reversible side effects** — re-running does not send duplicate notifications, create duplicate records in external systems, etc.
3. It **reads consistent input** — if the source data changes between retries, the transform handles this gracefully

### Required

- Every transform must be idempotent (see below)
- The idempotency strategy must be documented in the migration spec
- If a transform has side effects that make it non-idempotent, this must be explicitly documented and an alternative strategy defined

## Idempotency

### Definition

A transform is idempotent if running it N times with the same input and configuration produces the same result as running it once. Specifically:
- The target data is identical after 1 run and after N runs
- No duplicate rows are created
- No audit records are duplicated (each run produces a new audit record, which is expected)

### Idempotency strategies

#### Full overwrite

**How it works:** Truncate the target (or overwrite the partition) and reload completely.

**When to use:**
- Small tables (< 1M rows)
- Full-refresh loads
- Reference data tables

**Example:**
```python
# Full overwrite - always safe to re-run
df.write_database(
    table=config.target_table,
    connection=config.target_connection,
    if_table_exists="replace",
)
```

**Trade-offs:** Simple, always idempotent. May be too expensive for large tables.

#### Partition overwrite

**How it works:** Overwrite a specific partition (e.g., by date, by batch) without touching other partitions.

**When to use:**
- Partitioned fact tables
- Time-series data
- Any load where the batch is identifiable by a partition key

**Example:**
```python
# Partition overwrite - only affects the target partition
df.write.mode("overwrite") \
    .partitionBy("load_date") \
    .parquet(f"{config.target_path}/load_date={config.business_date}")
```

**Trade-offs:** Efficient for large tables. Requires clean partition boundaries.

#### Merge / upsert

**How it works:** Match on business key, update existing rows, insert new rows.

**When to use:**
- SCD Type 1 updates
- Incremental loads where rows may be updated
- Tables with a clear business key

**Example (Delta Lake):**
```python
from delta.tables import DeltaTable

target = DeltaTable.forPath(spark, config.target_path)
target.alias("t").merge(
    df.alias("s"),
    "t.business_key = s.business_key"
).whenMatchedUpdateAll() \
 .whenNotMatchedInsertAll() \
 .execute()
```

**Trade-offs:** Handles updates correctly. More complex. Requires business key definition.

#### Append with deduplication

**How it works:** Append new rows, but check for duplicates before inserting.

**When to use:**
- Event/log tables
- Append-only targets where replay is possible

**Example:**
```python
# Check for existing records by natural key + timestamp
existing_keys = read_existing_keys(config)
new_records = df.filter(~pl.col("event_id").is_in(existing_keys))
write_append(new_records, config)
```

**Trade-offs:** Handles replay safely. Requires a deduplication key.

### Required

- Every transform must implement one of the idempotency strategies above
- The strategy must be documented in the migration spec
- The strategy must be tested (run the transform twice, verify no duplicates)

### Forbidden

- Blind append without deduplication (unless the target is explicitly append-only and duplicates are acceptable)
- Relying on "this will only run once" as an invariant
- Using database auto-increment IDs as the sole deduplication mechanism (these change across runs)

## Cleanup on failure

### Required

- If a transform fails mid-write and the idempotency strategy is full overwrite, the partial write will be overwritten on retry — no cleanup needed
- If a transform fails mid-write and the idempotency strategy is merge/upsert, the merge semantics handle re-application — no cleanup needed
- If a transform fails mid-write and the idempotency strategy is append, partial writes must be identifiable and removable (e.g., tagged with run_id)

### Recommended

- Tag all written rows with the `run_id` so that partial writes from a failed run can be identified
- For Delta Lake targets, rely on transaction rollback (writes within a single Delta transaction are atomic)
- For SQL targets, use explicit transactions where possible

### Forbidden

- Leaving orphaned partial data in targets without any way to identify or clean it up
- Writing cleanup logic into the transform that runs before every execution (this is fragile — prefer idempotent write strategies)
