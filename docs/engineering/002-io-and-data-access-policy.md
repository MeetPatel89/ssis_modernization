# IO and Data Access Policy

> Rules for reading from and writing to data stores, schema handling, idempotency, and transactional expectations.

Related docs:
- `001-coding-standards.md` — general coding standards
- `003-observability-and-audit-policy.md` — audit records for IO operations
- `../data/001-schema-and-contract-policy.md` — schema contracts
- `../security/001-secrets-and-configuration-policy.md` — connection security
- `../operations/002-failure-retry-and-idempotency-policy.md` — retry and idempotency

## Core principle

Transforms are **explicit about what they read and write**. All IO is declared, auditable, and deterministic. No hidden data access.

## SQL access rules

### Reading from SQL databases

**Required:**
- SQL queries live in `.sql` files inside the package's `sql/` directory, not inline in Python
- All queries are parameterized — no string interpolation for schema names, table names, or filter values
- Connection details come from `TransformConfig`, never hardcoded
- Use the framework's SQL reader abstraction

**Recommended:**
```python
# Good: SQL in file, parameterized via config
from ssis_framework.io.sql import SqlReader

reader = SqlReader(config.source_connection)
df = reader.read_query(
    query_path="sql/source_query.sql",
    params={
        "schema": config.source_schema,
        "effective_date": config.business_date,
    },
)
```

**Forbidden:**
```python
# Bad: Inline SQL with f-string
query = f"SELECT * FROM {schema}.{table} WHERE date > '{date}'"
df = pd.read_sql(query, connection)
```

### Writing to SQL databases

**Required:**
- Target table and schema come from config
- Write operations use the framework's SQL writer abstraction
- Write mode (append, overwrite, merge) is explicit and documented in the package contract

**Recommended:**
- Prefer staging + swap patterns for full loads (write to staging table, then swap)
- Use database transactions where the target database supports them
- Record row counts before and after writes

## Lake / blob storage access rules

### Reading from ADLS / Blob Storage

**Required:**
- Storage account and container come from config
- File paths are constructed from config parameters, not hardcoded
- File format expectations are documented in the package contract

**Recommended:**
- Use the framework's lake reader abstraction
- Validate file existence before processing
- Log the files/paths being read

### Writing to ADLS / Blob Storage

**Required:**
- Output paths are constructed from config
- File format is explicit (Parquet, Delta, CSV, etc.)
- Partition scheme (if any) is documented in the contract
- Overwrite behavior is explicit

### Delta Lake specifics

**Required (when writing Delta):**
- Use `MERGE` operations where semantically appropriate (upserts, SCD)
- Schema evolution is explicit and controlled — do not allow automatic schema merging without validation
- Partition columns are documented in the contract

## Schema handling

**Required:**
- Input schema expectations are defined in `contracts.py`
- Output schema is defined in `contracts.py`
- Schema validation runs before processing begins (input) and after processing completes (output)
- Schema mismatches produce validation errors, not silent data corruption

**Recommended:**
- Use the framework's validation module for schema checks
- Log the actual schema alongside the expected schema on mismatch
- Include column-level type expectations, not just column names

See: `../data/001-schema-and-contract-policy.md`

## Idempotency

**Required:**
- Every transform must be **safe to re-run** with the same inputs and config
- Re-running a transform must produce the same output, not duplicate data
- The idempotency strategy must be documented in the package's migration spec

### Idempotency strategies

| Strategy | When to use | Implementation |
|---|---|---|
| **Full overwrite** | Small dimension tables, full-refresh loads | Truncate-and-reload or write with overwrite mode |
| **Partition overwrite** | Partitioned fact tables | Overwrite specific partition(s) based on config parameters |
| **Merge/upsert** | SCD tables, incremental loads | MERGE on business key |
| **Append with dedup** | Event/log tables where replay is possible | Insert with dedup check on natural key + timestamp |

### Forbidden

- Transforms that produce duplicate data when re-run
- Transforms that append blindly without any mechanism to prevent duplicates
- Transforms that depend on "this will only run once" as an invariant

## Transactional expectations

**Required where applicable:**
- If a transform writes to multiple tables that must be consistent, the write operations must be atomic or the failure mode must be documented
- If full atomicity is not achievable (e.g., writing to separate systems), the reconciliation plan must account for partial writes

**Recommended:**
- For SQL targets: use explicit transactions where the database supports them
- For Delta targets: rely on Delta's ACID transaction guarantees
- For blob targets: use write-then-rename patterns for atomic file replacement

**Forbidden:**
- Leaving partially written data in target tables on failure without cleanup or documentation
- Assuming ADF will handle data consistency within a transform (ADF orchestrates between transforms, not within)

## Read/write conventions

### Connection naming

Connections are named in config, not inline:

```yaml
# config/environments/prod.yaml
source_connections:
  customer_db:
    type: sql_server
    server: "#{keyvault:customer-db-server}"
    database: "CustomerDB"
    schema: "dbo"

target_connections:
  warehouse:
    type: sql_server
    server: "#{keyvault:warehouse-server}"
    database: "DW"
    schema: "staging"
```

### File format defaults

| Format | Use case | Notes |
|---|---|---|
| **Parquet** | Default for intermediate and output files | Columnar, compressed, schema-preserving |
| **Delta** | Lakehouse targets with ACID requirements | Preferred for targets that need merge/upsert |
| **CSV** | Legacy source files only | Never as an output format unless explicitly required |
| **JSON** | Config files, small reference data | Not for large datasets |

### Encoding

**Required:** UTF-8 for all text files. If a source uses a different encoding, convert at the read boundary and document the source encoding.

## Data quality at the IO boundary

Every read operation should validate:
- Expected columns exist
- Expected data types match (or are coercible)
- Row count is non-zero (unless empty is valid for this source)

Every write operation should validate:
- Row count matches expectation (within tolerance)
- No unexpected nulls in required columns
- Schema of written data matches target contract

Validation failures must be captured in `TransformResult`, not silently ignored.
