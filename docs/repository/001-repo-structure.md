# Repository Structure

> Defines the expected project layout, directory conventions, and where each type of artifact lives.

Related docs:
- `002-python-package-contract.md` — package internals
- `../architecture/001-system-overview.md` — system overview
- `../architecture/003-notebook-policy.md` — notebook placement

## Project skeleton

```
ssis-modernization/
│
├── docs/                              # This documentation set
│   ├── README.md
│   ├── architecture/
│   ├── repository/
│   ├── engineering/
│   ├── migration/
│   ├── testing/
│   ├── ai/
│   ├── governance/
│   ├── security/
│   ├── data/
│   ├── operations/
│   └── templates/
│
├── framework/                         # Shared framework package
│   ├── pyproject.toml
│   ├── src/
│   │   └── ssis_framework/
│   │       ├── __init__.py
│   │       ├── config/               # Configuration loading, validation
│   │       │   ├── __init__.py
│   │       │   ├── loader.py
│   │       │   └── models.py
│   │       ├── contracts/            # Shared data contracts, schemas
│   │       │   ├── __init__.py
│   │       │   ├── base.py
│   │       │   └── types.py
│   │       ├── io/                   # IO abstractions (readers, writers)
│   │       │   ├── __init__.py
│   │       │   ├── sql.py
│   │       │   ├── lake.py
│   │       │   └── file.py
│   │       ├── logging/             # Structured logging setup
│   │       │   ├── __init__.py
│   │       │   └── setup.py
│   │       ├── metrics/             # Metrics collection
│   │       │   ├── __init__.py
│   │       │   └── collector.py
│   │       ├── audit/               # Audit record generation
│   │       │   ├── __init__.py
│   │       │   └── recorder.py
│   │       ├── validation/          # Input/output validation
│   │       │   ├── __init__.py
│   │       │   └── validators.py
│   │       └── testing/             # Test utilities, fixtures
│   │           ├── __init__.py
│   │           └── helpers.py
│   └── tests/
│       ├── unit/
│       └── integration/
│
├── packages/                          # Migrated transform packages
│   ├── customer_dimension/           # One package per SSIS migration unit
│   │   ├── pyproject.toml
│   │   ├── src/
│   │   │   └── customer_dimension/
│   │   │       ├── __init__.py
│   │   │       ├── entrypoint.py    # Main entry point (run function)
│   │   │       ├── transforms.py    # Core transform logic
│   │   │       ├── validation.py    # Input/output validation
│   │   │       ├── contracts.py     # Data contracts / schemas
│   │   │       └── sql/             # SQL queries (if applicable)
│   │   │           └── source_query.sql
│   │   ├── tests/
│   │   │   ├── unit/
│   │   │   ├── integration/
│   │   │   └── reconciliation/
│   │   ├── migration/               # Migration artifacts
│   │   │   ├── spec.md              # Migration specification
│   │   │   ├── decision-log.md      # Decision log
│   │   │   ├── mapping.md           # Source-to-target mapping
│   │   │   └── reconciliation-plan.md
│   │   └── README.md
│   │
│   ├── order_fact_load/              # Another migrated package
│   │   ├── ...                       # Same structure
│   │   └── ...
│   │
│   └── ...                            # More packages
│
├── notebooks/                         # Notebook artifacts
│   ├── wrappers/                     # Production wrapper notebooks
│   │   ├── customer_dimension.py     # Thin wrapper for customer_dimension
│   │   ├── order_fact_load.py
│   │   └── ...
│   └── exploration/                  # Non-production exploration notebooks
│       └── ...
│
├── sql/                               # Shared SQL artifacts
│   ├── reconciliation/               # Reconciliation queries
│   └── reference/                    # Reference data queries
│
├── config/                            # Configuration files
│   ├── environments/                 # Per-environment config
│   │   ├── dev.yaml
│   │   ├── staging.yaml
│   │   └── prod.yaml
│   └── schemas/                      # Config schema definitions
│       └── config_schema.json
│
├── ci/                                # CI/CD pipeline definitions
│   ├── build.yaml
│   ├── test.yaml
│   └── publish.yaml
│
├── scripts/                           # Utility scripts
│   ├── build_all.sh
│   ├── run_reconciliation.sh
│   └── validate_package.sh
│
├── pyproject.toml                     # Root project config (workspace)
├── .pre-commit-config.yaml
├── .gitignore
└── CLAUDE.md                          # AI coding editor instructions (symlink or copy of docs/ai/)
```

## Directory responsibilities

### `framework/`

The shared framework package (`ssis_framework`). Contains:
- Configuration loading and validation
- IO abstractions for common data sources
- Structured logging setup
- Metrics collection
- Audit record generation
- Data validation utilities
- Shared type definitions and contracts
- Test utilities

This is published as its own wheel. All transform packages depend on it.

### `packages/`

Each subdirectory is one migrated SSIS package (or logical migration unit). Each is an independent Python package with its own `pyproject.toml`, source code, tests, and migration artifacts.

**Required:** Every package follows the structure defined in `002-python-package-contract.md`.

### `notebooks/`

Separated into `wrappers/` (production) and `exploration/` (non-production). See `../architecture/003-notebook-policy.md`.

### `sql/`

Shared SQL artifacts. Package-specific SQL lives inside the package directory (`packages/<name>/src/<name>/sql/`).

### `config/`

Environment-specific configuration. No secrets. Secrets are resolved at runtime from Azure Key Vault or equivalent.

### `ci/`

CI/CD definitions. Build, test, and publish pipelines.

### `docs/`

This documentation set. Lives alongside the code, versioned together.

## Naming conventions

| Item | Convention | Example |
|---|---|---|
| Package directory | `snake_case`, matches SSIS package logical name | `customer_dimension` |
| Python module | `snake_case` | `transforms.py` |
| Test files | `test_<module>.py` | `test_transforms.py` |
| Migration spec | `spec.md` | `packages/customer_dimension/migration/spec.md` |
| Decision log | `decision-log.md` | `packages/customer_dimension/migration/decision-log.md` |
| Wrapper notebook | `<package_name>.py` | `notebooks/wrappers/customer_dimension.py` |
| Config files | `<env>.yaml` | `config/environments/dev.yaml` |

## Rules

### Required

- Every transform package has its own directory under `packages/`
- Every package has a `pyproject.toml`, `src/`, `tests/`, and `migration/` directory
- Every package has a `migration/spec.md` before implementation begins
- The framework package is a separate, independently versioned package
- Wrapper notebooks live in `notebooks/wrappers/`

### Recommended

- Use a monorepo layout (as shown above) for cohesion during the migration phase
- Consider splitting into separate repos per package only after migration is complete and stable
- Keep exploration notebooks in `notebooks/exploration/` and do not deploy them

### Forbidden

- Placing production transform logic directly in `notebooks/`
- Creating packages outside of `packages/` directory
- Mixing framework code with package-specific transform code
- Storing secrets or credentials anywhere in the repository
- Placing environment-specific values in code files (use `config/environments/`)
