# Checkpoint and Reconciliation Policy

> How to capture checkpoints, compare SSIS and Python outputs, define tolerances, and manage reconciliation evidence.

Related docs:
- `../testing/001-test-strategy.md` — test strategy
- `../migration/003-behavioral-equivalence-policy.md` — equivalence policy
- `../testing/002-definition-of-done.md` — completion criteria
- `../templates/reconciliation-plan-template.md` — reconciliation plan template

## Core principle

**No cutover without evidence.** Every migration must produce reconciliation evidence demonstrating that the Python transform produces equivalent results to the SSIS package. The burden of proof is on the migration, not on the reviewer.

## Checkpoint strategy

### What is a checkpoint?

A checkpoint is a captured snapshot of transform output at a specific point in time, for a specific set of inputs, used for comparison between the SSIS and Python execution paths.

### When to capture checkpoints

| Phase | SSIS checkpoint | Python checkpoint | Purpose |
|---|---|---|---|
| Before implementation | Capture from current SSIS execution | N/A | Establish golden baseline |
| During testing | N/A | Capture from Python test execution | Compare against baseline |
| Parallel run | Capture per execution | Capture per execution | Ongoing comparison |

### What to capture in a checkpoint

| Item | Description | Format |
|---|---|---|
| Output data snapshot | Full output or representative sample | Parquet or CSV |
| Row count | Total rows in output | Integer |
| Aggregate metrics | Sum/count/min/max/avg for numeric columns | JSON or CSV |
| Null distribution | Null count per column | JSON or CSV |
| Key distribution | Distinct count of business keys | Integer |
| Execution metadata | Timestamp, run_id, config hash, input description | JSON |

### Checkpoint storage

Checkpoints are stored in a designated location:

```
checkpoints/
├── customer_dimension/
│   ├── ssis/
│   │   ├── 2026-03-15_full_output.parquet    # Golden baseline
│   │   ├── 2026-03-15_metrics.json
│   │   └── 2026-03-15_metadata.json
│   └── python/
│       ├── 2026-03-16_test_output.parquet
│       ├── 2026-03-16_metrics.json
│       └── 2026-03-16_metadata.json
```

For large datasets, checkpoints may be stored in ADLS/blob storage rather than the repository.

## Reconciliation process

### Step 1: Plan

Before testing begins, create a reconciliation plan (`migration/reconciliation-plan.md`):
- Which comparison method(s) will be used
- Which columns are critical for comparison
- What tolerances apply
- Where checkpoints will be stored
- Who will review the results

### Step 2: Capture SSIS baseline

Run the SSIS package (or use a known recent output) and capture:
- Full output (or a representative partition)
- Aggregate metrics
- Row counts

### Step 3: Execute Python transform

Run the Python transform on the **same input data** (or as close to the same as possible):
- Use the same config parameters (dates, filters, etc.)
- Capture the same checkpoint metrics

### Step 4: Compare

Run reconciliation queries comparing SSIS and Python outputs:

#### Row count comparison
```sql
SELECT 'ssis' AS source, COUNT(*) AS row_count FROM ssis_output.target_table
UNION ALL
SELECT 'python' AS source, COUNT(*) AS row_count FROM python_output.target_table;
```

Expected: counts match exactly (or within documented tolerance).

#### Key coverage comparison
```sql
-- Keys in SSIS but not Python
SELECT business_key, 'ssis_only' AS status
FROM ssis_output.target_table s
WHERE NOT EXISTS (
    SELECT 1 FROM python_output.target_table p
    WHERE p.business_key = s.business_key
);

-- Keys in Python but not SSIS
SELECT business_key, 'python_only' AS status
FROM python_output.target_table p
WHERE NOT EXISTS (
    SELECT 1 FROM ssis_output.target_table s
    WHERE s.business_key = p.business_key
);
```

Expected: no orphaned keys in either direction.

#### Value comparison (for matching keys)
```sql
SELECT
    s.business_key,
    s.column_a AS ssis_column_a,
    p.column_a AS python_column_a,
    s.column_b AS ssis_column_b,
    p.column_b AS python_column_b
FROM ssis_output.target_table s
JOIN python_output.target_table p ON s.business_key = p.business_key
WHERE s.column_a != p.column_a
   OR s.column_b != p.column_b;
```

Expected: no mismatches (or mismatches within tolerance).

#### Aggregate comparison
```sql
SELECT
    'ssis' AS source,
    SUM(amount) AS total_amount,
    AVG(amount) AS avg_amount,
    COUNT(DISTINCT customer_id) AS distinct_customers
FROM ssis_output.target_table
UNION ALL
SELECT
    'python' AS source,
    SUM(amount) AS total_amount,
    AVG(amount) AS avg_amount,
    COUNT(DISTINCT customer_id) AS distinct_customers
FROM python_output.target_table;
```

Expected: aggregates match within tolerance.

### Step 5: Document results

Create a reconciliation report documenting:
- Date of comparison
- Input data description
- Each comparison performed and its result
- Any discrepancies and their explanation
- Overall pass/fail assessment

## Tolerance definitions

### Default tolerances

| Data type | Tolerance | Notes |
|---|---|---|
| Integer | Exact match | No tolerance |
| String | Exact match after trim | Trailing whitespace normalized |
| Date | Exact match | Same calendar date |
| Datetime | ±1 second | Accounts for execution timing differences |
| Float/Decimal | ±1e-9 relative or ±0.01 absolute | Whichever is larger |
| Boolean | Exact match | No tolerance |
| Null/Not-null | Exact match | A null becoming non-null (or vice versa) is a mismatch |

### Overriding tolerances

Tolerances may be overridden per column in the reconciliation plan. Overrides must include justification:

```markdown
## Custom tolerances

| Column | Default tolerance | Custom tolerance | Justification |
|---|---|---|---|
| tax_amount | ±0.01 | ±0.05 | SSIS rounds at 2 decimal places, Python uses banker's rounding |
| updated_timestamp | ±1s | ±60s | SSIS writes timestamp at write time, Python uses run start time |
```

## Parallel run requirements

For packages where parallel execution is feasible (both SSIS and Python produce output to separate targets):

### Required

- Run both paths for at least **3 execution cycles** (e.g., 3 daily runs)
- Compare checkpoints for each cycle
- Document comparison results for each cycle
- Investigate any discrepancies before approving cutover

### Recommended

- Automate the comparison (scheduled reconciliation queries)
- Alert on divergence beyond tolerance
- Continue parallel runs for 2 additional cycles after cutover (writing to a shadow target)

### When parallel runs are not feasible

If parallel execution is not possible (e.g., both paths write to the same target, or the SSIS path is no longer available):

1. Use golden datasets captured before the SSIS path was decommissioned
2. Run the Python transform on historical inputs and compare against captured baselines
3. Document why parallel runs were not feasible in the decision log

## Reconciliation artifacts

Before cutover, these artifacts must exist:

| Artifact | Location | Purpose |
|---|---|---|
| Reconciliation plan | `migration/reconciliation-plan.md` | Defines comparison approach |
| SSIS checkpoint(s) | `checkpoints/<package>/ssis/` or ADLS | Baseline data |
| Python checkpoint(s) | `checkpoints/<package>/python/` or ADLS | Comparison data |
| Reconciliation queries | `tests/reconciliation/*.sql` or `sql/reconciliation/` | Comparison logic |
| Reconciliation report | `migration/reconciliation-report.md` or equivalent | Results documentation |
