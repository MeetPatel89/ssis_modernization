# Reconciliation Plan Template

> Copy this template to `packages/<name>/migration/reconciliation-plan.md` and fill in all sections before beginning validation testing.

---

```markdown
# Reconciliation Plan: [PACKAGE_NAME]

## Overview

| Field | Value |
|---|---|
| Package | [PACKAGE_NAME] |
| SSIS Package | [SSIS_PACKAGE_NAME.dtsx] |
| Target table/file | [TARGET_IDENTIFIER] |
| Comparison approach | [Full row / Key-based / Aggregate / Sample] |
| Prepared by | [ENGINEER_NAME] |
| Date | [DATE] |

## Checkpoint capture plan

### SSIS baseline

| Item | Details |
|---|---|
| Capture method | [Run SSIS package and export output / Use existing output] |
| Capture date | [DATE or "next scheduled run"] |
| Input data description | [Which data the SSIS package will process] |
| Output location | [Where the SSIS output will be saved for comparison] |
| Format | [Parquet / CSV / SQL table] |

### Python output

| Item | Details |
|---|---|
| Capture method | [Run Python transform on same input] |
| Input data | [Same as SSIS baseline, or describe how equivalence is ensured] |
| Output location | [Where the Python output will be saved for comparison] |
| Format | [Parquet / CSV / SQL table] |

## Comparison queries

### 1. Row count comparison

**Purpose:** Verify total row counts match.
**Expected result:** Exact match.

```sql
-- [Write or reference the row count comparison query]
```

### 2. Key coverage comparison

**Purpose:** Verify all business keys appear in both outputs.
**Expected result:** No orphaned keys in either direction.
**Key column(s):** [KEY_COLUMNS]

```sql
-- [Write or reference the key coverage query]
```

### 3. Critical column value comparison

**Purpose:** Compare values of critical columns for matching keys.
**Columns to compare:** [LIST_OF_CRITICAL_COLUMNS]

| Column | Data type | Tolerance | Notes |
|---|---|---|---|
| [Column 1] | [Type] | [Exact / ±tolerance] | [Any notes] |
| [Column 2] | [Type] | [Exact / ±tolerance] | [Any notes] |

```sql
-- [Write or reference the value comparison query]
```

### 4. Aggregate comparison

**Purpose:** Compare aggregate metrics (sum, count, min, max, avg).
**Columns to aggregate:** [LIST_OF_NUMERIC_COLUMNS]

```sql
-- [Write or reference the aggregate comparison query]
```

### 5. Null distribution comparison

**Purpose:** Verify null counts per column are comparable.
**Columns to check:** [LIST_OF_COLUMNS_WITH_KNOWN_NULLABILITY]

```sql
-- [Write or reference the null distribution query]
```

### 6. Additional checks (package-specific)

[Add any package-specific comparison queries here. For example:]
- SCD effective date chains are consistent
- Surrogate key sequences are valid
- Reference data join results are complete

## Custom tolerances

| Column | Default tolerance | Custom tolerance | Justification |
|---|---|---|---|
| [Column] | [Default] | [Custom] | [Why this column needs different tolerance] |

## Parallel run plan (if applicable)

- [ ] Parallel execution is feasible for this package
- Number of parallel cycles planned: [N]
- Duration: [START_DATE to END_DATE]
- Comparison frequency: [After each run / Daily / etc.]
- Automated comparison: [Yes / No]

If parallel execution is NOT feasible:
- Reason: [Why parallel runs can't be done]
- Alternative approach: [Golden dataset comparison / historical replay]

## Pass/fail criteria

This reconciliation passes if:
- [ ] Row counts match exactly (or within [X]% tolerance)
- [ ] Zero orphaned keys in either direction
- [ ] Critical column values match within defined tolerances
- [ ] Aggregate metrics match within [X]% tolerance
- [ ] Null distributions are comparable
- [ ] All package-specific checks pass

## Results

### Run 1: [DATE]

| Check | Result | Details |
|---|---|---|
| Row count | [Pass/Fail] | SSIS: [N], Python: [N] |
| Key coverage | [Pass/Fail] | Orphaned: [N] |
| Value comparison | [Pass/Fail] | Mismatches: [N] |
| Aggregates | [Pass/Fail] | [Details] |
| Null distribution | [Pass/Fail] | [Details] |

**Overall result:** [Pass / Fail]
**Notes:** [Any observations or explanations]

### Run 2: [DATE] (if parallel)

[Same structure]

### Run 3: [DATE] (if parallel)

[Same structure]

## Sign-off

| Role | Name | Date | Status |
|---|---|---|---|
| Migration lead | [NAME] | [DATE] | [Approved / Pending] |
| Reviewer | [NAME] | [DATE] | [Approved / Pending] |
```
