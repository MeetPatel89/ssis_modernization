# Definition of Done

> What must be true before a migrated SSIS package is considered complete and ready for production cutover.

Related docs:
- `001-test-strategy.md` — test requirements
- `../migration/001-ssis-migration-workflow.md` — migration workflow
- `../migration/003-behavioral-equivalence-policy.md` — equivalence policy
- `../governance/002-decision-log-template.md` — decision log

## Checklist

A migrated package is **done** when ALL of the following are true:

### Specification & documentation

- [ ] **Migration spec** (`migration/spec.md`) is complete and reviewed
- [ ] **Source-to-target mapping** (`migration/mapping.md`) is complete and covers every column
- [ ] **Decision log** (`migration/decision-log.md`) is complete, including runtime selection rationale
- [ ] **Reconciliation plan** (`migration/reconciliation-plan.md`) is documented
- [ ] **Package README** (`README.md`) describes the transform, its source SSIS package, inputs, and outputs
- [ ] **Any intentional deviations** from SSIS behavior are documented and approved in the decision log

### Code quality

- [ ] **Package structure** conforms to `../repository/002-python-package-contract.md`
- [ ] **`pyproject.toml`** has complete metadata including `[tool.ssis-migration]` section
- [ ] **`entrypoint.py`** exposes `run()` with the standard signature and `TransformResult` return type
- [ ] **`contracts.py`** defines input and output schemas explicitly
- [ ] **`validation.py`** validates input and output schemas
- [ ] **Type annotations** are present on all public functions
- [ ] **Linting passes** (`ruff check`, `ruff format --check`)
- [ ] **No hardcoded environment values** — all config externalized
- [ ] **No secrets in code**
- [ ] **Error handling** follows the capture-and-report pattern (no unhandled exceptions from `run()`)
- [ ] **Logging** uses structured format with `run_id` in every message
- [ ] **Audit record** is produced on every execution

### Testing

- [ ] **Unit tests** exist for all public functions in `transforms.py` and `validation.py`
- [ ] **Integration test** exercises `run()` with valid and invalid inputs
- [ ] **All tests pass** in CI
- [ ] **Edge cases** are tested: empty input, null values, boundary values, duplicates
- [ ] **Reconciliation** has been performed at least once:
  - Row count comparison documented
  - Key-level comparison documented (or aggregate comparison for large datasets)
  - Differences are within defined tolerances or explained in the decision log

### Validation & equivalence

- [ ] **SSIS and Python outputs compared** on at least one representative dataset
- [ ] **Row counts match** (within tolerance if applicable)
- [ ] **Business key coverage matches** — no keys in SSIS output missing from Python output (or vice versa) unless documented
- [ ] **Column value spot checks pass** for critical columns
- [ ] **Aggregate metrics match** (sums, counts, min/max for numeric columns)
- [ ] **Null distributions comparable**
- [ ] **Reconciliation report** is saved as an artifact

### Parallel run (if applicable)

- [ ] **Parallel run executed** for at least 3 execution cycles
- [ ] **Comparison results documented** for each cycle
- [ ] **No regressions observed** (or regressions documented and resolved)

### Operational readiness

- [ ] **Idempotency verified** — re-running the transform produces the same output
- [ ] **Wrapper notebook** (if applicable) is created and tested
- [ ] **ADF pipeline integration** is tested in a non-production environment
- [ ] **Failure behavior is tested** — what happens when the transform fails mid-execution
- [ ] **Monitoring/alerting** is configured (ADF-level or equivalent)

### Review & approval

- [ ] **Code reviewed** by at least one other engineer
- [ ] **Migration spec reviewed** by tech lead or designated reviewer
- [ ] **Reconciliation results reviewed** and accepted
- [ ] **Decision log reviewed** (especially any intentional deviations)
- [ ] **Cutover plan** documented (see below)
- [ ] **Rollback plan** documented (see below)

### Cutover readiness

- [ ] **ADF pipeline updated** to invoke Python transform (in staging/dev)
- [ ] **Staging deployment tested** end-to-end
- [ ] **Rollback procedure documented** — how to revert to SSIS if issues arise
- [ ] **Monitoring plan** for post-cutover period (at least 5 execution cycles)
- [ ] **Sign-off obtained** from tech lead

## Migration status update

Once all items are checked, update `pyproject.toml`:

```toml
[tool.ssis-migration]
migration-status = "validated"  # or "production" after cutover
```

## What "done" does NOT mean

- "Done" does not mean the old SSIS path is immediately deleted. It is archived and available for rollback during the monitoring period.
- "Done" does not mean performance is identical. Performance differences are acceptable as long as SLAs are met.
- "Done" does not mean the code is final forever. The package may evolve, but the migration itself is considered complete.

## Exceptions

If any checklist item genuinely does not apply to a specific package (e.g., no SQL sources, so SQL-related checks are N/A), document the exception in the decision log. Do not simply skip items without recording why.
