# AI Prompting Patterns

> Reusable prompt templates for AI-assisted migration tasks. These templates structure the interaction with AI coding editors for consistency and quality.

Related docs:
- `001-ai-coding-editor-instructions.md` — AI constraints and rules
- `../migration/001-ssis-migration-workflow.md` — migration workflow
- `../repository/002-python-package-contract.md` — package contract

## How to use these templates

1. Copy the relevant template
2. Fill in the bracketed placeholders with package-specific details
3. Include referenced files as context (paste or attach them)
4. Submit to the AI coding editor
5. Review the output against the migration spec and coding standards

## Template 1: Package analysis and spec creation

**Purpose:** Analyze an SSIS package and produce a migration specification.

```
You are analyzing an SSIS package for migration to Python.

Load these constraints:
- docs/ai/001-ai-coding-editor-instructions.md
- docs/migration/002-ssis-to-python-mapping-rules.md
- docs/architecture/002-runtime-selection-policy.md

## SSIS package details

Package name: [PACKAGE_NAME]
Package file: [PATH_TO_DTSX_OR_DESCRIPTION]

[Paste or attach the SSIS package definition, or describe the package's
control flow, data flows, sources, transforms, and destinations in detail.]

## Task

1. Analyze the SSIS package and produce a migration specification following
   the template at docs/templates/package-migration-spec-template.md

2. For each data flow, identify:
   - Source(s) and their schemas
   - Every transformation applied
   - Destination(s) and their schemas
   - Error handling behavior

3. Produce a source-to-target column mapping

4. Recommend a runtime (Polars or PySpark) with rationale

5. List all ambiguities and open questions — do NOT make assumptions
   about unclear business logic

6. Classify the package complexity (simple, medium, complex, very complex)

## Output format

Produce:
- migration/spec.md (full content)
- migration/mapping.md (full content)
- migration/decision-log.md (initial entries)
- A list of questions that need human answers before implementation
```

## Template 2: Package skeleton generation

**Purpose:** Generate the initial package directory and boilerplate files.

```
You are creating a Python package skeleton for a migrated SSIS transform.

Load these constraints:
- docs/ai/001-ai-coding-editor-instructions.md
- docs/repository/002-python-package-contract.md
- docs/engineering/001-coding-standards.md

## Package details

Package name: [PACKAGE_NAME]
SSIS source: [SSIS_PACKAGE_NAME.dtsx]
Runtime: [polars | pyspark]
Description: [ONE_LINE_DESCRIPTION]

## Migration spec

[Paste or reference the migration spec from migration/spec.md]

## Task

Generate the complete package skeleton with ALL required files:

1. pyproject.toml — with full metadata, dependencies, [tool.ssis-migration]
2. src/[PACKAGE_NAME]/__init__.py — with version, exports
3. src/[PACKAGE_NAME]/entrypoint.py — with run() stub and TransformResult
4. src/[PACKAGE_NAME]/transforms.py — with function stubs matching the spec
5. src/[PACKAGE_NAME]/validation.py — with validation stubs
6. src/[PACKAGE_NAME]/contracts.py — with input/output schema definitions
7. tests/unit/test_transforms.py — with test stubs
8. tests/unit/test_validation.py — with test stubs
9. tests/integration/test_entrypoint.py — with test stub
10. README.md

Do NOT implement the transform logic yet. Create stubs with:
- Correct function signatures
- Type annotations
- Docstrings describing what each function should do
- `raise NotImplementedError("TODO: implement")` in function bodies
```

## Template 3: Transform implementation

**Purpose:** Implement the transform logic for a specific package.

```
You are implementing the transform logic for an SSIS-to-Python migration.

Load these constraints:
- docs/ai/001-ai-coding-editor-instructions.md
- docs/engineering/001-coding-standards.md
- docs/engineering/002-io-and-data-access-policy.md
- docs/migration/003-behavioral-equivalence-policy.md

## Package context

[Paste the migration spec: migration/spec.md]
[Paste the source-to-target mapping: migration/mapping.md]
[Paste the decision log: migration/decision-log.md]

## Current package state

[Paste or reference the existing skeleton files: entrypoint.py, contracts.py, etc.]

## Task

Implement the transform logic in transforms.py:

1. Follow the source-to-target mapping exactly
2. Use [Polars | PySpark] APIs as specified in the decision log
3. Implement each transformation step documented in the spec
4. Use framework abstractions for IO (SqlReader, LakeReader, etc.)
5. Include structured logging at each major step
6. Handle null values as specified in the mapping
7. Handle error cases as specified in the spec

## Rules

- Do NOT invent business rules not in the spec
- Do NOT silently change any transformation semantics
- Flag any ambiguities as comments: # TODO: AMBIGUITY - [description]
- Use deterministic patterns (no datetime.now() in logic)
- Follow the coding standards for error handling, logging, types

## Output format

Produce:
- Updated transforms.py with full implementation
- Updated entrypoint.py with complete run() wiring
- Updated validation.py with input/output validation
- List of assumptions made during implementation
- List of open questions (if any)
```

## Template 4: Test generation

**Purpose:** Generate tests for an implemented transform.

```
You are generating tests for a migrated SSIS transform package.

Load these constraints:
- docs/ai/001-ai-coding-editor-instructions.md
- docs/testing/001-test-strategy.md

## Package context

[Paste the migration spec: migration/spec.md]
[Paste the source-to-target mapping: migration/mapping.md]
[Paste the implementation: transforms.py, validation.py, entrypoint.py, contracts.py]

## Task

Generate comprehensive tests:

### Unit tests (tests/unit/test_transforms.py)
For each public function in transforms.py:
- Happy path with representative data
- Empty input DataFrame
- Null values in key columns
- Boundary values (dates, numeric extremes)
- Duplicate keys (if applicable to the function)

### Unit tests (tests/unit/test_validation.py)
- Valid input passes validation
- Missing required columns fails validation
- Wrong data types fail validation
- Null values in required columns fail validation

### Integration tests (tests/integration/test_entrypoint.py)
- run() with valid config and data returns status="success"
- run() with invalid input returns status="failure" with error details
- run() produces a populated audit record
- run() is idempotent (re-run produces same output)

## Rules

- Construct test data inline (small synthetic DataFrames)
- Do NOT use mocks for the framework's core types (TransformConfig, TransformResult)
- Use pytest fixtures for shared setup
- Include descriptive test names and docstrings
- Test the edge cases described in the migration spec
- Do NOT include production data
```

## Template 5: Reconciliation query generation

**Purpose:** Generate reconciliation SQL queries for comparing SSIS and Python outputs.

```
You are generating reconciliation queries to compare SSIS output against
Python transform output for validation.

## Package context

Package name: [PACKAGE_NAME]
Target table/file: [TARGET_IDENTIFIER]
Primary/business key: [KEY_COLUMNS]
Critical value columns: [COLUMNS_TO_COMPARE]
Data types of critical columns: [DATA_TYPES]

[Paste the source-to-target mapping: migration/mapping.md]

## Task

Generate SQL reconciliation queries:

1. **Row count comparison** — total rows in SSIS output vs Python output
2. **Key coverage comparison** — keys in SSIS-only, Python-only, and both
3. **Column value comparison** — for each critical column, compare values
   where keys match
4. **Aggregate comparison** — sum/count/min/max/avg for numeric columns
5. **Null distribution comparison** — null counts per column in both outputs
6. **Data type validation** — verify column types match expectations

## Rules

- Use standard SQL (ANSI) where possible
- Parameterize schema/table references (use placeholders like {{ssis_schema}})
- Include tolerance for float/decimal comparisons
- Include comments explaining each query
- Follow the tolerance definitions in
  docs/migration/003-behavioral-equivalence-policy.md

## Output format

Produce each query as a separate .sql file suitable for
tests/reconciliation/ or sql/reconciliation/
```

## Template 6: Migrated package review

**Purpose:** Review a completed migration for correctness, completeness, and standards compliance.

```
You are reviewing a migrated SSIS-to-Python transform package for
correctness, completeness, and standards compliance.

Load these constraints:
- docs/ai/001-ai-coding-editor-instructions.md
- docs/repository/002-python-package-contract.md
- docs/engineering/001-coding-standards.md
- docs/migration/003-behavioral-equivalence-policy.md
- docs/testing/002-definition-of-done.md

## Package under review

[Paste or reference ALL package files:
 - pyproject.toml
 - src/<name>/__init__.py
 - src/<name>/entrypoint.py
 - src/<name>/transforms.py
 - src/<name>/validation.py
 - src/<name>/contracts.py
 - src/<name>/sql/*.sql (if any)
 - tests/**/*.py
 - migration/spec.md
 - migration/mapping.md
 - migration/decision-log.md
]

## Task

Review the package against:

1. **Package contract compliance** — does the structure match the contract?
2. **Coding standards** — types, logging, error handling, naming, config handling
3. **Behavioral equivalence** — does the implementation match the spec and mapping?
4. **Test coverage** — are all public functions tested? Are edge cases covered?
5. **Validation** — does the package validate inputs and outputs?
6. **Observability** — structured logging, audit record, metrics
7. **Security** — no hardcoded secrets, no hardcoded environment values
8. **Definition of done** — run through the checklist

## Output format

Produce:
- A pass/fail assessment for each review category
- Specific issues found (with file and line references)
- Required fixes (blocking)
- Recommended improvements (non-blocking)
- Overall assessment: ready for reconciliation testing (yes/no)
```
