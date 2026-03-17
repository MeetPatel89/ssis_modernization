# Test Strategy

> Test pyramid, test categories, environment strategy, golden datasets, checkpoint comparisons, and reconciliation testing for migrated transform packages.

Related docs:
- `002-definition-of-done.md` — what must be true before completion
- `../migration/003-behavioral-equivalence-policy.md` — equivalence requirements
- `../data/002-checkpoint-and-reconciliation-policy.md` — reconciliation details
- `../repository/002-python-package-contract.md` — package structure

## Test pyramid

```
                    ┌───────────────────┐
                    │   Reconciliation   │   Compare SSIS vs Python output
                    │   Tests            │   (manual + automated)
                    ├───────────────────┤
                    │   Integration      │   run() with real-ish data
                    │   Tests            │   and framework components
                    ├───────────────────┤
                    │                   │
                    │   Unit Tests       │   Pure function tests
                    │                   │   for transform logic
                    │                   │
                    └───────────────────┘
```

| Layer | Volume | Speed | Scope | Required |
|---|---|---|---|---|
| **Unit** | High | Fast | Individual functions in `transforms.py`, `validation.py` | Yes |
| **Integration** | Medium | Medium | `run()` entrypoint with framework wiring | Yes |
| **Reconciliation** | Low | Slow | Compare full outputs between SSIS and Python | Yes (at least once before cutover) |

## Unit tests

### Purpose

Test individual transformation functions in isolation. Each function in `transforms.py` and `validation.py` should have corresponding unit tests.

### Requirements

- Use `pytest` as the test framework
- Test with small, synthetic datasets (construct DataFrames inline or from small fixtures)
- Cover the happy path and edge cases:
  - Empty input
  - Null values in key columns
  - Boundary values (min/max dates, zero-length strings, max integer values)
  - Duplicate keys (if relevant)
  - Type coercion edge cases
- Test validation logic separately (valid input, invalid input, boundary cases)
- No external dependencies (no database, no storage, no network)

### Example

```python
# tests/unit/test_transforms.py

import polars as pl
import pytest
from customer_dimension.transforms import apply_scd_type_2

def test_apply_scd_type_2_new_record():
    """New customer record should be inserted with is_current=True."""
    existing = pl.DataFrame({
        "customer_key": [1],
        "customer_id": [100],
        "customer_name": ["Alice"],
        "is_current": [True],
        "effective_from": [date(2025, 1, 1)],
        "effective_to": [None],
    })
    incoming = pl.DataFrame({
        "customer_id": [200],
        "customer_name": ["Bob"],
    })
    result = apply_scd_type_2(existing, incoming, business_date=date(2026, 3, 17))
    new_rows = result.filter(pl.col("customer_id") == 200)
    assert len(new_rows) == 1
    assert new_rows["is_current"][0] is True

def test_apply_scd_type_2_empty_incoming():
    """Empty incoming data should produce no changes."""
    existing = pl.DataFrame({...})
    incoming = pl.DataFrame(schema=incoming_schema)  # empty
    result = apply_scd_type_2(existing, incoming, business_date=date(2026, 3, 17))
    assert result.frame_equal(existing)

def test_apply_scd_type_2_null_name():
    """Null customer_name in incoming should still be processed."""
    # ...
```

## Integration tests

### Purpose

Test the full `run()` entrypoint with realistic (but controlled) data, exercising the framework's config, IO, validation, logging, and audit components.

### Requirements

- Test `run()` with a `TransformConfig` object pointing to test data sources
- Use local files, in-memory databases (SQLite), or test containers as data sources
- Verify:
  - `TransformResult.status` is `"success"` for valid inputs
  - `TransformResult.rows_read` and `rows_written` are correct
  - `TransformResult.audit_record` is populated
  - Output data matches expectations
  - Validation catches bad inputs and sets status to `"failure"`

### Environment strategy

| Environment | Data sources | Purpose |
|---|---|---|
| **Local / CI** | Fixture files, SQLite, in-memory | Fast feedback loop for unit + integration tests |
| **Dev** | Dev databases, dev storage | Full integration with real infrastructure |
| **Staging** | Staging databases, staging storage | Pre-production validation |
| **Prod** | Production databases, production storage | Production execution only |

Integration tests in CI use local/mock data sources. Full environment integration tests run as part of deployment validation.

## Reconciliation tests

### Purpose

Compare the output of the Python transform against the output of the SSIS package to verify behavioral equivalence.

### Approach

1. **Capture SSIS output** — run the SSIS package (or use a known historical output) and save the result as a golden dataset
2. **Run Python transform** — execute on the same input data
3. **Compare outputs** — using reconciliation queries

### Golden datasets

A golden dataset is a captured, versioned snapshot of SSIS output for a known set of inputs. Golden datasets:

- Are stored in `tests/reconciliation/fixtures/` or a shared test data location
- Are version-controlled (if small enough) or referenced by path
- Include metadata: SSIS package version, execution date, input data description
- Are refreshed when the SSIS package is known to have changed

### Comparison methods

| Method | Use when |
|---|---|
| **Full row-level comparison** | Dataset is small enough (< 100k rows) to compare every row |
| **Key-based comparison** | Dataset has a primary key; compare values for each key |
| **Aggregate comparison** | Dataset is large; compare sums, counts, min/max, distinct counts |
| **Sample comparison** | Very large dataset; compare a random or stratified sample |

### Reconciliation queries

Reconciliation queries should be stored in `tests/reconciliation/` or `sql/reconciliation/`:

```sql
-- reconciliation/row_count_comparison.sql
-- Compare row counts between SSIS and Python output

SELECT
    'ssis' AS source,
    COUNT(*) AS row_count
FROM ssis_output.customer_dimension
UNION ALL
SELECT
    'python' AS source,
    COUNT(*) AS row_count
FROM python_output.customer_dimension;
```

```sql
-- reconciliation/key_level_comparison.sql
-- Find keys in SSIS output but not in Python output (and vice versa)

SELECT customer_id, 'in_ssis_only' AS status
FROM ssis_output.customer_dimension
WHERE customer_id NOT IN (SELECT customer_id FROM python_output.customer_dimension)
UNION ALL
SELECT customer_id, 'in_python_only' AS status
FROM python_output.customer_dimension
WHERE customer_id NOT IN (SELECT customer_id FROM ssis_output.customer_dimension);
```

```sql
-- reconciliation/aggregate_comparison.sql
-- Compare aggregate metrics

SELECT
    'ssis' AS source,
    COUNT(*) AS total_rows,
    COUNT(DISTINCT customer_id) AS distinct_customers,
    SUM(CASE WHEN is_current = 1 THEN 1 ELSE 0 END) AS current_records,
    MIN(effective_from) AS min_effective_from,
    MAX(effective_from) AS max_effective_from
FROM ssis_output.customer_dimension
UNION ALL
SELECT
    'python' AS source,
    COUNT(*) AS total_rows,
    COUNT(DISTINCT customer_id) AS distinct_customers,
    SUM(CASE WHEN is_current = 1 THEN 1 ELSE 0 END) AS current_records,
    MIN(effective_from) AS min_effective_from,
    MAX(effective_from) AS max_effective_from
FROM python_output.customer_dimension;
```

## Checkpoint comparisons

For packages where parallel execution is feasible:

1. Run SSIS and Python transforms on the same schedule
2. After each execution, capture checkpoint data:
   - Row counts
   - Key-level checksums
   - Aggregate metrics
3. Compare checkpoints automatically
4. Alert on divergence beyond tolerance

See: `../data/002-checkpoint-and-reconciliation-policy.md`

## Test data management

### Required

- Unit test data is small, synthetic, and inline (constructed in the test)
- Integration test data is small, realistic, and stored as fixtures
- Reconciliation test data is captured from real SSIS outputs (golden datasets)
- No production data in the repository (use anonymized or synthetic data for committed fixtures)

### Recommended

- Use `pytest` fixtures for reusable test data setup
- Use `conftest.py` for shared test configuration
- Tag slow tests (integration, reconciliation) so they can be run selectively

## CI/CD test execution

| Test category | Runs in CI on every PR | Runs in deployment pipeline | Runs manually |
|---|---|---|---|
| Unit | Yes | Yes | Yes |
| Integration (local) | Yes | Yes | Yes |
| Integration (dev env) | No | Yes | Yes |
| Reconciliation | No | No (requires SSIS output) | Yes |

## Test coverage expectations

**Required:**
- Every public function in `transforms.py` has at least one unit test
- The `run()` entrypoint has at least one integration test with valid input and one with invalid input
- At least one reconciliation comparison is performed before cutover

**Recommended:**
- Aim for > 80% line coverage on `transforms.py` and `validation.py`
- Cover all branches in conditional logic
- Cover null handling paths
