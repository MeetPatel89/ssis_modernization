# AI Coding Editor Instructions

> Rules and constraints for AI coding tools (Claude Code, Cursor, GitHub Copilot, etc.) when generating or modifying code in this project. This document is intended to be loaded as context for AI tools.

Related docs:
- `002-ai-prompting-patterns.md` — prompt templates
- `../repository/002-python-package-contract.md` — package contract
- `../engineering/001-coding-standards.md` — coding standards
- `../migration/001-ssis-migration-workflow.md` — migration workflow
- `../migration/003-behavioral-equivalence-policy.md` — equivalence policy

## Prime directive

**Analyze first, code second.** Never generate implementation code until you have:
1. Read and understood the migration spec
2. Read and understood the source-to-target mapping
3. Identified all ambiguities and open questions
4. Confirmed the runtime selection (Polars or PySpark)
5. Understood the expected inputs and outputs

## What AI must do

### Before generating code

1. **Read the migration spec** (`migration/spec.md`) for the target package
2. **Read the source-to-target mapping** (`migration/mapping.md`)
3. **Read the decision log** (`migration/decision-log.md`)
4. **Read the package contract** (`docs/repository/002-python-package-contract.md`)
5. **Read the coding standards** (`docs/engineering/001-coding-standards.md`)
6. **Identify ambiguities** — any transform logic that is unclear, underspecified, or could be interpreted multiple ways
7. **Surface ambiguities explicitly** — list them as questions before proceeding
8. **State assumptions** — list any assumptions you are making about the data, the logic, or the behavior

### When generating code

1. **Follow the package structure** exactly as defined in the package contract
2. **Use the correct runtime** (Polars or PySpark) as specified in the decision log
3. **Use framework abstractions** for IO, config, logging, audit, and validation
4. **Generate type annotations** for all public functions
5. **Generate tests alongside implementation** — at minimum, one unit test per public function
6. **Include structured logging** with `run_id` in every log message
7. **Include error handling** that captures exceptions and returns `TransformResult` with failure status
8. **Include validation** for input and output schemas
9. **Use deterministic patterns** — no `datetime.now()` in business logic, no implicit sort order
10. **Externalize all configuration** — no hardcoded paths, servers, schemas, or secrets

### When proposing changes

1. **Explain what you are changing and why** before showing code
2. **Prefer incremental diffs** over broad rewrites
3. **Show the specific files** being created or modified
4. **Flag any assumptions** or decisions you are making
5. **Flag any changes to business logic** — even small ones
6. **Cross-reference the migration spec** to justify the implementation

### After generating code

1. **List any remaining open questions**
2. **List any deviations** from the spec or mapping
3. **Suggest reconciliation checks** specific to this transform
4. **Identify edge cases** that should have additional tests

## What AI must NOT do

### Forbidden behaviors

1. **Do not invent business rules.** If the spec doesn't define a rule, do not create one. Ask.
2. **Do not silently change semantics.** If the SSIS package does X and you implement Y, that must be flagged, not hidden.
3. **Do not ignore the migration spec.** The spec is the authority. If the spec is wrong, flag it — do not override it.
4. **Do not generate code without tests.** Tests are mandatory, not optional.
5. **Do not hardcode configuration values.** No connection strings, storage accounts, schema names, or credentials.
6. **Do not use `print()` for logging.** Use the framework's structured logging.
7. **Do not create orchestration logic.** No scheduling, no pipeline sequencing, no retry orchestration. That belongs in ADF.
8. **Do not add features not in the spec.** Migrate what is specified, nothing more.
9. **Do not refactor beyond the scope of the migration.** Do not reorganize unrelated code.
10. **Do not generate notebooks as the primary artifact.** The primary artifact is the Python package.
11. **Do not guess at data types or schemas.** Use the contracts defined in the spec/mapping.
12. **Do not suppress or ignore errors.** Every error must be captured and reported.
13. **Do not use `Any` type annotations** on public interfaces.
14. **Do not import from other transform packages.** Packages are independent.

## How AI should handle ambiguity

When you encounter ambiguity:

1. **Stop and list the ambiguity clearly.** Example:
   ```
   AMBIGUITY: The mapping says "derive effective_date from source" but doesn't
   specify what happens when source.effective_date is null. Possible behaviors:
   a) Use current business_date as default
   b) Reject the row
   c) Pass null through to target

   The SSIS package appears to do (a) based on the expression in the Derived
   Column component, but this is not explicitly documented. Please confirm.
   ```

2. **Do not pick an option silently.** Wait for confirmation.

3. **If proceeding is requested despite ambiguity**, implement the most conservative option and add a `# TODO: AMBIGUITY` comment with the question.

## Output expectations

### For a new package implementation

The AI should produce:
1. `pyproject.toml` — complete with metadata and `[tool.ssis-migration]`
2. `src/<name>/__init__.py` — with version and exports
3. `src/<name>/entrypoint.py` — with `run()` function
4. `src/<name>/transforms.py` — with transformation functions
5. `src/<name>/validation.py` — with schema validation
6. `src/<name>/contracts.py` — with input/output schemas
7. `src/<name>/sql/*.sql` — SQL queries if applicable
8. `tests/unit/test_transforms.py` — unit tests for transform functions
9. `tests/unit/test_validation.py` — unit tests for validation
10. `tests/integration/test_entrypoint.py` — integration test for `run()`
11. A summary of assumptions and open questions

### For modifying existing code

The AI should produce:
1. Clear description of what is being changed and why
2. Minimal diff — only change what needs to change
3. Updated tests for changed code
4. Updated documentation if the change affects the spec or mapping
5. List of potential impacts on reconciliation

## Context loading

When starting work on a package migration, load these docs as context:
1. This file (`ai/001-ai-coding-editor-instructions.md`)
2. The package's `migration/spec.md`
3. The package's `migration/mapping.md`
4. The package's `migration/decision-log.md`
5. `repository/002-python-package-contract.md`
6. `engineering/001-coding-standards.md`
7. `architecture/002-runtime-selection-policy.md` (if runtime is in question)

For the first package migration in a session, also load:
8. `architecture/001-system-overview.md`
9. `engineering/002-io-and-data-access-policy.md`
10. `engineering/003-observability-and-audit-policy.md`
