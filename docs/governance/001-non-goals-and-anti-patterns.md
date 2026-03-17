# Non-Goals and Anti-Patterns

> What this project is explicitly NOT doing, and patterns that must be avoided.

Related docs:
- `../architecture/001-system-overview.md` — what the project IS doing
- `../architecture/002-runtime-selection-policy.md` — runtime decisions
- `../architecture/003-notebook-policy.md` — notebook constraints

## Non-goals

### This project is NOT:

1. **Building a general-purpose ETL framework.** We are building enough framework to migrate SSIS packages. Do not over-engineer abstractions for hypothetical future use cases.

2. **Replacing ADF as the orchestrator.** ADF remains the orchestration layer. We are not building a competing orchestration engine in Python, not adopting Airflow/Dagster/Prefect, and not embedding scheduling logic in packages.

3. **Re-architecting the data warehouse.** The target schemas remain as-is unless an explicit redesign is approved per-package. We are replacing the *transform engine*, not the *data model*.

4. **Migrating stored procedures.** If a stored procedure is called by SSIS and contains business logic, it may be a candidate for future migration, but it is not in scope for the initial SSIS package migration unless explicitly included.

5. **Building a real-time streaming platform.** SSIS workloads are batch. The Python replacements are batch. Do not introduce streaming patterns (Kafka, Event Hubs, Structured Streaming) without an explicit initiative.

6. **Adopting a new data lakehouse architecture.** If the target is already SQL Server / Azure SQL, the migration target stays there. If there is a separate lakehouse initiative, it is coordinated but separate.

7. **Performance optimization of existing logic.** The goal is behavioral equivalence, not performance improvement. If a transform is slow in SSIS and slow in Python, that's acceptable for migration. Performance optimization is a follow-up activity.

8. **Eliminating all SQL.** SQL queries that are called from Python transforms are fine. Not everything needs to be expressed as DataFrame operations. Complex analytical SQL can stay as SQL files invoked by Python.

9. **Building a test data generation platform.** Test data is created manually or captured from golden datasets. Do not invest in synthetic data generation tools beyond what's needed for testing.

10. **Creating a UI or self-service tool for migrations.** The migration process is engineer-driven, guided by docs and AI tools. There is no migration portal.

## Anti-patterns

### Architecture anti-patterns

#### "The Universal Adapter"

**Pattern:** Building a single abstraction layer that makes Polars and PySpark DataFrames interchangeable through a common API.

**Why it's bad:** Polars and PySpark have fundamentally different execution models, null semantics, type systems, and optimization strategies. A common adapter either limits both to their lowest common denominator or introduces a complex translation layer that creates bugs and performance issues.

**Instead:** Share contracts (schemas, config, validation rules). Allow backend-specific implementations.

#### "Orchestration in Python"

**Pattern:** Building retry logic, scheduling, dependency management, or pipeline sequencing inside Python transform packages.

**Why it's bad:** ADF already handles this. Duplicating orchestration creates two sources of truth, makes debugging harder, and means changes to execution order require code deploys instead of pipeline config changes.

**Instead:** Keep Python packages as single-invocation transforms. Let ADF handle everything else.

#### "The God Package"

**Pattern:** Putting multiple SSIS packages' logic into a single Python package because they share some tables or have related business domains.

**Why it's bad:** Defeats independent testing, independent deployment, independent migration, and independent rollback. If one package has a bug, the entire God Package is affected.

**Instead:** One SSIS package = one Python package. Shared logic goes in the framework.

#### "Notebook as codebase"

**Pattern:** Developing and deploying transform logic directly in Databricks/Synapse notebooks with no corresponding Python package.

**Why it's bad:** Notebooks are hard to test, hard to version, hard to review, and hard to deploy consistently. Cell execution order is fragile. No import/export contract.

**Instead:** Notebooks are thin wrappers that call package entrypoints.

### Coding anti-patterns

#### "Config by convention"

**Pattern:** Assuming environment details based on naming conventions instead of explicit configuration. E.g., `if "prod" in hostname: use_prod_db()`.

**Why it's bad:** Fragile, untestable, surprising behavior. What happens on a host named "prod-backup-test"?

**Instead:** All environment details come from explicit configuration passed via `TransformConfig`.

#### "The Silent Fix"

**Pattern:** Encountering a data quality issue and silently fixing it (e.g., replacing nulls with defaults) without logging, validation, or documentation.

**Why it's bad:** Makes behavioral equivalence impossible to verify. Downstream consumers may depend on the current behavior (even if it looks wrong).

**Instead:** Log all data quality interventions. Record them in metrics. Document them in the spec if they represent intentional changes.

#### "Fire and Forget IO"

**Pattern:** Writing data without verifying the write succeeded, without counting output rows, without checking schema compliance.

**Why it's bad:** Silent data corruption. Transform reports success, but target table has wrong data or missing rows.

**Instead:** Validate after writing. Count rows. Compare schemas. Include in `TransformResult`.

#### "The Implicit Contract"

**Pattern:** Functions that accept raw dictionaries, untyped DataFrames, or `**kwargs` instead of defined types and contracts.

**Why it's bad:** Nobody (human or AI) knows what the function expects. Errors are discovered at runtime, not at review time.

**Instead:** Use typed parameters, defined dataclasses, and explicit schemas in `contracts.py`.

#### "Test-Free Migration"

**Pattern:** Migrating a package, confirming it "works" by running it once in dev, and calling it done.

**Why it's bad:** No regression protection. No behavioral equivalence evidence. No edge case coverage. If it breaks in production, there's no way to quickly diagnose what went wrong.

**Instead:** Follow the test strategy. Unit tests, integration tests, reconciliation. Evidence before cutover.

#### "Datetime.now() in business logic"

**Pattern:** Using `datetime.now()` or `datetime.utcnow()` inside transform functions that compute business dates, effective dates, or audit timestamps.

**Why it's bad:** Non-deterministic. Can't reproduce results. Can't test reliably. Different results on re-run.

**Instead:** Pass all timestamps via `TransformConfig`. The execution wrapper sets the time; the transform uses the value it's given.

### Migration anti-patterns

#### "Big bang migration"

**Pattern:** Migrating all SSIS packages simultaneously, hoping to cut over everything at once.

**Why it's bad:** All-or-nothing risk. No fallback if one package has issues. Impossible to debug when everything changes at once.

**Instead:** Migrate one package at a time. Run in parallel. Cut over individually.

#### "Migrate and delete"

**Pattern:** Deleting the SSIS package immediately after the Python version is deployed.

**Why it's bad:** No rollback path. If the Python version has a subtle bug that manifests after 2 weeks, there's no way to revert.

**Instead:** Archive the SSIS path. Keep it available for rollback during the monitoring period (at least 5 production execution cycles).

#### "Spec-free migration"

**Pattern:** Jumping directly to implementation without writing a migration spec, mapping, or decision log.

**Why it's bad:** No shared understanding of what the transform should do. No basis for reconciliation. No record of decisions. AI coding editors operate without constraints.

**Instead:** Spec first, code second. Always.

#### "Copy the bugs"

**Pattern:** Faithfully replicating known SSIS bugs in the Python version without questioning them.

**Why it's bad:** Migration is an opportunity to fix known issues, if done with explicit approval.

**Instead:** Document known bugs in the spec. Decide whether to replicate or fix. If fixing, follow the intentional redesign approval process.
