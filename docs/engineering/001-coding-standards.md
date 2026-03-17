# Coding Standards

> Python coding standards, typing policy, error handling, logging, configuration, determinism, and side-effect control for all transform packages.

Related docs:
- `002-io-and-data-access-policy.md` — data access patterns
- `003-observability-and-audit-policy.md` — logging and metrics
- `../repository/002-python-package-contract.md` — package structure
- `../security/001-secrets-and-configuration-policy.md` — config and secrets

## Python version

**Required:** Python 3.11 or later. Use modern Python features (type unions with `|`, `match` statements, `dataclasses`, etc.).

## Code formatting and linting

**Required:**
- Formatter: `ruff format` (Black-compatible)
- Linter: `ruff check` with a project-wide config
- Import sorting: handled by ruff (`isort`-compatible rules)
- Pre-commit hooks enforce formatting and linting before commit

**Recommended ruff configuration** (in `pyproject.toml`):

```toml
[tool.ruff]
target-version = "py311"
line-length = 100

[tool.ruff.lint]
select = [
    "E",    # pycodestyle errors
    "W",    # pycodestyle warnings
    "F",    # pyflakes
    "I",    # isort
    "N",    # pep8-naming
    "UP",   # pyupgrade
    "B",    # flake8-bugbear
    "SIM",  # flake8-simplify
    "TCH",  # flake8-type-checking
    "RUF",  # ruff-specific rules
]
```

## Typing policy

**Required:**
- All public functions must have complete type annotations (parameters and return types)
- All dataclass fields must be typed
- The `run()` entrypoint must be fully typed

**Recommended:**
- Use `from __future__ import annotations` for forward references
- Use `typing.Protocol` for structural typing where it improves clarity
- Use `TypeAlias` for complex type expressions
- Internal/private functions should be typed but this is not enforced

**Forbidden:**
- `Any` as a type annotation in public interfaces (use specific types or generics)
- Untyped public functions in the framework package

## Error handling

### Philosophy

Transforms should **capture and report errors**, not crash. The `run()` function must never raise an unhandled exception. All errors are recorded in `TransformResult`.

### Required patterns

```python
# Good: Catch, log, and report
def run(config: TransformConfig) -> TransformResult:
    try:
        # ... transform logic ...
        return TransformResult(status="success", ...)
    except ValidationError as e:
        logger.error("Validation failed", exc_info=True, extra={"run_id": config.run_id})
        return TransformResult(status="failure", errors=[str(e)], ...)
    except Exception as e:
        logger.error("Unexpected error", exc_info=True, extra={"run_id": config.run_id})
        return TransformResult(status="failure", errors=[f"Unexpected: {e}"], ...)
```

### Forbidden patterns

```python
# Bad: Bare except with pass
try:
    transform()
except:
    pass

# Bad: Swallowing specific errors without recording them
try:
    validate(df)
except ValidationError:
    pass  # "it's probably fine"

# Bad: Raising raw exceptions from run()
def run(config):
    df = read_data(config)  # if this fails, run() raises — BAD
    return process(df)
```

### Error classification

| Category | Behavior |
|---|---|
| **Validation error** | Fail the transform, report which validations failed |
| **Data quality warning** | Continue processing, record warning in result |
| **Infrastructure error** (connectivity, permissions) | Fail the transform, report the infrastructure issue |
| **Logic error** (bug) | Fail the transform, include stack trace in logs |

## Logging

**Required:**
- Use Python's `logging` module via the framework's logging setup
- Every log message must include the `run_id`
- Use structured logging (key-value extra fields), not string interpolation in messages
- Log at appropriate levels: DEBUG for detailed tracing, INFO for milestones, WARNING for recoverable issues, ERROR for failures

**Recommended:**

```python
import logging

logger = logging.getLogger(__name__)

# Good
logger.info(
    "Transform started",
    extra={"run_id": config.run_id, "source": config.source_name}
)

logger.info(
    "Read complete",
    extra={"run_id": config.run_id, "row_count": len(df)}
)
```

**Forbidden:**

```python
# Bad: No run_id
logger.info("Transform started")

# Bad: f-string message (defeats structured logging)
logger.info(f"Read {len(df)} rows from {config.source_name}")

# Bad: print statements
print("Starting transform...")
```

See: `003-observability-and-audit-policy.md`

## Configuration handling

**Required:**
- All environment-specific values come from `TransformConfig`, never from hardcoded strings
- Config is loaded once at the entrypoint and passed through, not re-read in inner functions
- Config objects are immutable (frozen dataclass or equivalent)

**Forbidden:**
- Hardcoded storage account names, database servers, schema names, or file paths
- Reading environment variables directly inside transform logic (use the config loader)
- Mutable global configuration state

See: `../security/001-secrets-and-configuration-policy.md`

## Determinism

**Required:**
- Given the same input data and configuration, a transform must produce the same output
- No dependence on wall-clock time for business logic (pass timestamps via config)
- No dependence on random number generators without fixed seeds
- Sort order must be explicit when order matters

**Recommended:**
- When the SSIS package used `GETDATE()` or similar, the equivalent timestamp should be a config parameter (e.g., `config.business_date` or `config.run_timestamp`), making the transform deterministic and testable

**Forbidden:**
- Using `datetime.now()` inside transform logic for business calculations
- Relying on implicit DataFrame sort order
- Non-deterministic operations without explicit justification in the decision log

## Side-effect control

**Required:**
- Transforms only write to targets specified in their config
- No hidden writes to other tables, files, queues, or APIs
- All outputs are declared in the package contract
- Read-only access to sources (transforms do not modify their inputs)

**Forbidden:**
- Sending emails, Slack messages, or other notifications from within transforms (ADF handles alerting)
- Writing temp files to uncontrolled locations
- Modifying source tables or files
- Creating database objects (tables, views) as a side effect — schema management is a separate concern

## Naming conventions

| Item | Convention | Example |
|---|---|---|
| Package name | `snake_case` | `customer_dimension` |
| Module name | `snake_case` | `transforms.py` |
| Function name | `snake_case` | `apply_scd_type_2` |
| Class name | `PascalCase` | `TransformResult` |
| Constant | `UPPER_SNAKE_CASE` | `MAX_RETRY_COUNT` |
| Column name references | `UPPER_SNAKE_CASE` constants in contracts | `SourceSchema.CUSTOMER_ID` |
| Config fields | `snake_case` | `config.source_connection` |

## Code organization within a package

| File | Contains | Does not contain |
|---|---|---|
| `entrypoint.py` | `run()` function, `TransformResult` | Business logic details |
| `transforms.py` | Core transformation functions | IO operations, config loading |
| `validation.py` | Schema validation, data quality checks | Business transformations |
| `contracts.py` | Schema definitions, column constants | Logic of any kind |
| `sql/*.sql` | SQL queries used by the transform | Python code |

If a package is complex enough to need more modules, additional files are allowed, but the above files must exist and serve their designated purpose.

## Dependencies

**Required:**
- Use the framework's abstractions for IO, logging, config, and audit
- Declare all dependencies in `pyproject.toml`
- Pin major versions

**Forbidden:**
- Importing from other transform packages (packages are independent)
- Using `subprocess` to call external programs
- Using `eval()` or `exec()`
- Dynamic imports based on runtime conditions (unless part of the runtime selection pattern in the framework)
