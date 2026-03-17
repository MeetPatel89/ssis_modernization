# Behavioral Equivalence Policy

> Defines what it means for a migrated Python transform to be "equivalent" to the original SSIS package, what differences are allowed, what is forbidden, and how to handle intentional redesigns.

Related docs:
- `001-ssis-migration-workflow.md` — migration process
- `002-ssis-to-python-mapping-rules.md` — mapping rules
- `../testing/001-test-strategy.md` — testing approach
- `../data/002-checkpoint-and-reconciliation-policy.md` — reconciliation details

## Core principle

The initial migration target is **behavioral equivalence**: given the same inputs, the Python transform must produce the same outputs as the SSIS package, within defined tolerances. This is not a performance equivalence requirement — it is a *data correctness* requirement.

## What "equivalent" means

### Required equivalences

The Python transform must match the SSIS package on:

1. **Output rows** — same set of rows (same count, same records), unless the SSIS package has a known bug that is being intentionally fixed
2. **Output column values** — same values per row per column, within defined tolerances
3. **Output column set** — same columns in the output (names may be standardized, but no columns silently added or removed)
4. **Business logic** — same filters, same join logic, same aggregation rules, same derivation formulas
5. **Error handling behavior** — same rows are rejected/errored under the same conditions

### Allowed differences

The following differences are **acceptable** and do not require special approval:

| Difference | Why it's OK |
|---|---|
| Column name casing standardization | Standardizing to `snake_case` or `UPPER_CASE` is a style choice, not a logic change |
| Column order in output | Relational outputs are unordered by column unless a specific column order is contractually required |
| Row order (unless order is contractual) | Most targets are unordered; if order matters, it must be specified |
| Floating-point precision within tolerance | IEEE 754 differences between runtimes; tolerance must be defined (default: ±1e-9) |
| Timestamp precision differences | Millisecond vs microsecond precision differences, if not business-critical |
| Whitespace trimming normalization | If SSIS produces trailing spaces and the Python version trims them, this is acceptable (document it) |
| Performance characteristics | Faster or slower execution is not a behavioral difference |
| Intermediate storage format | SSIS uses buffers; Python uses DataFrames. Intermediate representations are not contractual |
| Logging and metrics format | Operational differences are expected |

### Forbidden accidental changes

The following must **not** change without explicit approval:

| Change | Why it's forbidden |
|---|---|
| Dropping rows that SSIS kept | Data loss |
| Adding rows that SSIS didn't produce | Data corruption |
| Changing join type (inner → left, etc.) | Logic change |
| Changing filter conditions | Logic change |
| Changing aggregation logic | Calculation change |
| Changing null handling (null → default or vice versa) | Semantic change |
| Changing data type in a way that loses precision | Data loss |
| Changing SCD type (Type 1 → Type 2 or vice versa) | Major semantic change |
| Reordering operations in a way that changes results | Logic change |
| Changing error handling (fail → ignore or vice versa) | Behavior change |

## Intentional redesigns

Sometimes the migration is an opportunity to fix known bugs or improve known-bad patterns. This is allowed but must be **explicitly approved and documented**.

### Approval process for intentional changes

1. **Identify the change** — describe what the SSIS package does and what the Python version will do differently
2. **Justify the change** — explain why this is an improvement (bug fix, performance, correctness)
3. **Document the change** in the package's `migration/decision-log.md`
4. **Get approval** from:
   - The tech lead or designated migration reviewer
   - A domain expert who understands the business impact (if the change affects business logic)
5. **Update the reconciliation plan** to account for the expected difference
6. **Update tests** to verify the new behavior, not the old

### Examples of acceptable intentional changes

| Change | Justification |
|---|---|
| Fix a known rounding bug in SSIS calculations | Corrects a documented defect |
| Replace row-by-row SQL execution with batch operations | Performance improvement, same result |
| Normalize inconsistent null handling across branches | Bug fix: two branches handled nulls differently |
| Add output validation that SSIS lacked | Improvement: catch data quality issues earlier |

### Examples of changes that require careful review

| Change | Risk |
|---|---|
| Changing the SCD merge key | Could produce different dimension rows |
| Changing the effective date logic | Could affect historical data |
| Splitting one SSIS package into multiple Python packages | Could change transaction boundaries |
| Removing a lookup that SSIS used but seems unnecessary | Could change output if the lookup had side effects |

## Reconciliation requirements

Every migration must produce reconciliation evidence. See `../data/002-checkpoint-and-reconciliation-policy.md` for details.

### Minimum reconciliation checks

1. **Row count match** — SSIS output row count vs Python output row count
2. **Key-level match** — every key in SSIS output exists in Python output, and vice versa
3. **Column value spot checks** — sample comparison of column values across both outputs
4. **Aggregate match** — sum/count/min/max of numeric columns match within tolerance
5. **Null distribution match** — null counts per column are comparable

### Reconciliation tolerances

| Data type | Default tolerance |
|---|---|
| Integer | Exact match |
| String | Exact match (after trimming normalization if applicable) |
| Date/datetime | Exact match (within agreed precision) |
| Float/decimal | ±1e-9 relative or ±0.01 absolute, whichever is larger |
| Boolean | Exact match |
| Null/not-null | Exact match |

Tolerances can be overridden per column in the reconciliation plan if justified and documented.

## Evidence requirements

Before cutover, the following evidence must exist:

1. **Reconciliation report** — showing comparison results for at least one representative run
2. **Parallel run report** — if parallel execution was performed, showing comparison across multiple runs
3. **Decision log** — documenting any intentional deviations
4. **Test results** — all tests passing
5. **Reviewer sign-off** — in the PR or decision log
