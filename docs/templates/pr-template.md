# Pull Request Template

> Use this template for PRs that add or modify migrated transform packages.

---

```markdown
## Summary

**Package:** [package_name]
**SSIS Source:** [SSIS_PACKAGE_NAME.dtsx]
**Type:** [New migration / Bug fix / Enhancement / Framework change]

[Brief description of what this PR does.]

## Checklist

### For new migrations

- [ ] Migration spec (`migration/spec.md`) exists and is reviewed
- [ ] Source-to-target mapping (`migration/mapping.md`) is complete
- [ ] Decision log (`migration/decision-log.md`) is complete
- [ ] Runtime selection is documented with rationale
- [ ] Package structure follows `docs/repository/002-python-package-contract.md`

### Code quality

- [ ] `pyproject.toml` has complete metadata including `[tool.ssis-migration]`
- [ ] All public functions have type annotations
- [ ] Linting passes (`ruff check`, `ruff format --check`)
- [ ] No hardcoded environment values or secrets
- [ ] Structured logging with `run_id` in every log message
- [ ] Error handling follows capture-and-report pattern
- [ ] Input and output validation implemented

### Testing

- [ ] Unit tests for all public functions in `transforms.py`
- [ ] Unit tests for validation logic
- [ ] Integration test for `run()` entrypoint
- [ ] Edge cases tested (empty input, nulls, boundaries)
- [ ] All tests pass in CI

### Migration-specific

- [ ] Behavioral equivalence verified (or reconciliation plan in progress)
- [ ] No accidental changes to business logic
- [ ] Intentional deviations documented and approved in decision log
- [ ] Idempotency strategy documented and tested

## Migration status

- [ ] Spec complete
- [ ] Implementation complete
- [ ] Tests passing
- [ ] Reconciliation complete
- [ ] Ready for parallel run
- [ ] Ready for cutover

## Test results

[Paste or link to test results]

## Reconciliation results (if available)

[Summary of reconciliation comparison, or "Reconciliation pending — will be completed in [TICKET/DATE]"]

## Open questions

[Any questions for reviewers]

## Screenshots / evidence

[If applicable]
```
