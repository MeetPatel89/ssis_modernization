# SSIS Migration Workflow

> End-to-end process for migrating an SSIS package to a Python transform package, from discovery through cutover.

Related docs:
- `002-ssis-to-python-mapping-rules.md` — how to translate SSIS constructs
- `003-behavioral-equivalence-policy.md` — what "same behavior" means
- `../testing/001-test-strategy.md` — testing requirements
- `../testing/002-definition-of-done.md` — completion criteria
- `../templates/package-migration-spec-template.md` — spec template
- `../governance/002-decision-log-template.md` — decision log template

## Workflow overview

```
┌──────────────────────────────────────────────────────────────────────────┐
│  Phase 1: Discovery & Analysis                                          │
│  ┌──────────┐  ┌─────────────────┐  ┌────────────────┐                  │
│  │ Inventory │→│ Package Analysis │→│ Complexity      │                  │
│  │ the SSIS  │  │ (dtsx review)   │  │ Classification  │                  │
│  │ package   │  │                 │  │                 │                  │
│  └──────────┘  └─────────────────┘  └────────────────┘                  │
└──────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────────────┐
│  Phase 2: Specification                                                  │
│  ┌────────────────┐  ┌───────────────┐  ┌──────────────────────┐        │
│  │ Source-Target   │→│ Migration Spec │→│ Decision Log          │        │
│  │ Mapping        │  │               │  │ (runtime, scope, etc.)│        │
│  └────────────────┘  └───────────────┘  └──────────────────────┘        │
└──────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────────────┐
│  Phase 3: Implementation                                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                   │
│  │ Package      │→│ Transform     │→│ Validation &  │                   │
│  │ Skeleton     │  │ Logic        │  │ Tests        │                   │
│  └──────────────┘  └──────────────┘  └──────────────┘                   │
└──────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────────────┐
│  Phase 4: Validation & Reconciliation                                    │
│  ┌──────────────────┐  ┌────────────────┐  ┌──────────────────────┐     │
│  │ Unit + Integration│→│ Reconciliation  │→│ Parallel Run         │     │
│  │ Tests Pass       │  │ Queries Run     │  │ Comparison           │     │
│  └──────────────────┘  └────────────────┘  └──────────────────────┘     │
└──────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────────────┐
│  Phase 5: Cutover                                                        │
│  ┌───────────────┐  ┌───────────────┐  ┌──────────────────┐             │
│  │ Approval &     │→│ ADF Pipeline   │→│ Monitoring &      │             │
│  │ Sign-off      │  │ Switch-over   │  │ Rollback Ready   │             │
│  └───────────────┘  └───────────────┘  └──────────────────┘             │
└──────────────────────────────────────────────────────────────────────────┘
```

## Phase 1: Discovery & analysis

### Step 1.1 — Package inventory

For each SSIS package targeted for migration:

1. **Locate the `.dtsx` file** and any associated configurations
2. **Document the package metadata:**
   - Package name
   - ADF pipeline(s) that invoke it
   - Schedule / trigger frequency
   - Source systems and connections
   - Target systems and connections
   - Estimated data volume (rows, GB)
   - Known dependencies on other packages

### Step 1.2 — Package analysis

Open and analyze the SSIS package (XML/dtsx):

1. **Map the control flow** — identify tasks, containers, precedence constraints
2. **Map each data flow** — identify sources, transformations, destinations
3. **Identify SSIS-specific constructs:**
   - Variables and expressions
   - For/ForEach loops
   - Script tasks and script components
   - Lookup transforms
   - Conditional split logic
   - Derived column expressions
   - Slowly Changing Dimension components
   - Error output handling
   - Event handlers
4. **Identify external dependencies:**
   - Stored procedures called
   - Views or functions referenced
   - File system interactions
   - Email/notification tasks
5. **Note any ambiguities** — logic that is unclear, undocumented, or appears incorrect

### Step 1.3 — Complexity classification

Classify the package:

| Complexity | Criteria | Example |
|---|---|---|
| **Simple** | Single data flow, < 5 transforms, straightforward mapping | CSV-to-table load with column rename |
| **Medium** | Multiple data flows, lookups, conditional logic, 5-15 transforms | Dimension load with SCD Type 2 |
| **Complex** | Script tasks, complex expressions, multiple data flows, error handling, loops | Multi-source fact load with complex business rules |
| **Very complex** | Heavy use of script components, dynamic SQL, cross-package dependencies, undocumented logic | Legacy package with embedded C# scripts and dynamic column generation |

Complexity drives effort estimation and review depth, not the migration process itself. All packages follow the same workflow.

## Phase 2: Specification

### Step 2.1 — Source-to-target mapping

Create `packages/<name>/migration/mapping.md`:

- Map every source column to its target column
- Document every transformation applied to each column
- Document joins, lookups, and their keys
- Document filters and their conditions
- Document aggregations
- Flag columns/logic that is ambiguous

### Step 2.2 — Migration spec

Create `packages/<name>/migration/spec.md` using the template at `../templates/package-migration-spec-template.md`:

- Summarize the SSIS package behavior
- Define the Python transform's inputs, outputs, and logic
- Specify the runtime (Polars / PySpark) with rationale
- Specify the execution target
- Identify edge cases, error handling, and known quirks
- Define acceptance criteria

**Required:** The migration spec must be reviewed and approved before implementation begins.

### Step 2.3 — Decision log

Create `packages/<name>/migration/decision-log.md`:

- Runtime selection and rationale
- Scope decisions (what is in / out of scope for this migration)
- Known gaps or deferred items
- Any intentional deviations from SSIS behavior (with approval)

## Phase 3: Implementation

### Step 3.1 — Package skeleton

Create the package directory structure per `../repository/002-python-package-contract.md`:

- `pyproject.toml` with metadata
- `src/<name>/` with required modules
- `tests/` with test directory structure
- `migration/` with the spec and decision log from Phase 2

### Step 3.2 — Transform logic

Implement the transformation:

1. Define data contracts in `contracts.py`
2. Implement validation in `validation.py`
3. Implement core transform logic in `transforms.py`
4. Wire everything together in `entrypoint.py`
5. Implement SQL queries in `sql/` if applicable

If using an AI coding editor:
- Provide the migration spec, mapping, and package contract as context
- Follow the AI workflow in `../ai/001-ai-coding-editor-instructions.md`
- Review all generated code before committing

### Step 3.3 — Tests

Write tests alongside implementation:

1. **Unit tests** for transform functions
2. **Integration tests** for the `run()` entrypoint
3. **Reconciliation tests** that compare output to expected results

See: `../testing/001-test-strategy.md`

## Phase 4: Validation & reconciliation

### Step 4.1 — Automated tests

All tests pass in CI:
- Unit tests
- Integration tests
- Linting and type checking

### Step 4.2 — Reconciliation

Execute the reconciliation plan:

1. Run the SSIS package (old path) and capture output
2. Run the Python transform (new path) on the same input
3. Compare outputs using reconciliation queries
4. Document results: row count match, column value match, edge case behavior

See: `../data/002-checkpoint-and-reconciliation-policy.md`

### Step 4.3 — Parallel run

If feasible:
1. Run old and new pipelines in parallel in a staging environment
2. Capture outputs from both
3. Compare outputs at defined checkpoints
4. Run for a sufficient period to capture edge cases (at least 3 execution cycles)

## Phase 5: Cutover

### Step 5.1 — Approval and sign-off

Before cutover:
- [ ] All tests pass
- [ ] Reconciliation results documented and reviewed
- [ ] Parallel run comparison shows acceptable equivalence
- [ ] Decision log is complete
- [ ] Definition of done checklist is satisfied (see `../testing/002-definition-of-done.md`)
- [ ] Tech lead or designated reviewer has approved
- [ ] Rollback plan is documented

### Step 5.2 — ADF pipeline switch-over

1. Update ADF pipeline to invoke the Python transform instead of the SSIS package
2. Deploy in staging first
3. Run and verify
4. Deploy to production

### Step 5.3 — Post-cutover monitoring

After cutover:
- Monitor the new transform for at least 5 execution cycles in production
- Compare output metrics (row counts, execution times) with historical baselines
- Keep the old SSIS path available for rollback during the monitoring period
- After the monitoring period, decommission the old SSIS path (do not delete — archive)

## Migration order guidance

**Recommended migration order:**
1. Start with **simple** packages to establish team muscle memory and validate the framework
2. Progress to **medium** packages
3. Tackle **complex** packages once the framework is proven and the team is confident
4. Save **very complex** packages for last, or consider whether they need redesign rather than migration

## AI-assisted migration

When using AI coding editors for migration:
1. Complete Phase 1 and Phase 2 manually (or with AI analysis assistance)
2. Use AI for Phase 3 (skeleton generation, transform implementation, test generation)
3. Human review all AI-generated code
4. Phase 4 and Phase 5 require human judgment and approval

See: `../ai/001-ai-coding-editor-instructions.md`, `../ai/002-ai-prompting-patterns.md`
