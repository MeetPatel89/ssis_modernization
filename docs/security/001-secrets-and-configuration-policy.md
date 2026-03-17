# Secrets and Configuration Policy

> Rules for handling secrets, credentials, environment-specific configuration, and sensitive data in the SSIS modernization project.

Related docs:
- `../engineering/001-coding-standards.md` — config handling in code
- `../engineering/002-io-and-data-access-policy.md` — connection configuration
- `../repository/001-repo-structure.md` — where config files live

## Core principle

**No secrets in code. No environment-specific values in code. No exceptions.**

## Secrets management

### Required

- All secrets (passwords, connection strings with credentials, API keys, SAS tokens, certificates) are stored in **Azure Key Vault** or an equivalent secrets management service
- Secrets are resolved at runtime by the execution environment, never embedded in code, config files, or notebooks
- The framework's config loader handles secret resolution transparently

### Secret reference pattern

Config files reference secrets via a placeholder syntax that the config loader resolves at runtime:

```yaml
# config/environments/prod.yaml
source_connections:
  customer_db:
    type: sql_server
    server: "#{keyvault:customer-db-server}"          # Resolved from Key Vault
    database: "CustomerDB"
    auth: "#{keyvault:customer-db-auth-method}"       # "managed_identity" or "sql_auth"
    # If SQL auth: username and password come from Key Vault
    # If managed identity: no credentials needed in config
```

The specific placeholder syntax (`#{keyvault:...}`) is a design choice. The framework config loader must support it. The key principle is that secret values never appear in plaintext in any committed file.

### Forbidden

- Plaintext passwords, connection strings, or API keys in any file in the repository
- Secrets in environment variables baked into Docker images or deployment scripts
- Secrets passed as ADF pipeline parameters in plaintext (use Key Vault-linked services)
- Secrets in notebook cells
- Secrets in `pyproject.toml` or any Python source file
- `.env` files committed to the repository
- Secrets in CI/CD pipeline definitions (use pipeline secret variables or Key Vault integration)

### .gitignore requirements

The `.gitignore` must include:

```
# Secrets and local config
.env
.env.*
*.local.yaml
*.local.json
secrets/
credentials/
*.pem
*.key
*.pfx
```

## Configuration management

### Configuration hierarchy

```
Priority (highest to lowest):
1. Runtime parameters (ADF pipeline parameters, Databricks widgets)
2. Environment variables (set by the execution environment)
3. Environment-specific config files (config/environments/{env}.yaml)
4. Default config values (in framework code)
```

Higher-priority values override lower-priority values.

### Environment-specific config files

Located at `config/environments/{env}.yaml`. These files contain:

- Storage account names (not secrets — account names are identifiers, not credentials)
- Database names and schemas
- File paths and container names
- Feature flags
- Runtime parameters (batch sizes, parallelism settings)
- Logging configuration

These files do NOT contain:
- Passwords or credentials
- SAS tokens
- Connection strings with embedded credentials
- API keys

### Example environment config

```yaml
# config/environments/dev.yaml

environment: dev

source_connections:
  customer_db:
    type: sql_server
    server: "#{keyvault:dev-customer-db-server}"
    database: "CustomerDB_Dev"
    schema: "dbo"

target_connections:
  warehouse:
    type: sql_server
    server: "#{keyvault:dev-warehouse-server}"
    database: "DW_Dev"
    schema: "staging"

storage:
  data_lake:
    account: "devdatalake"
    container: "transforms"
    base_path: "ssis-migration"

logging:
  level: DEBUG
  format: json

runtime:
  default_batch_size: 10000
```

### Required

- Every environment (dev, staging, prod) has its own config file
- Config files are version-controlled
- Config differences between environments are limited to connection targets and operational parameters — not business logic
- The framework config loader validates config against a schema (`config/schemas/config_schema.json`)

### Forbidden

- Business logic that changes based on environment (no `if env == "prod": apply_rule()`)
- Config files that are dynamically generated at deploy time without version control
- Config values scattered across multiple locations without a single loader

## Sensitive data in processing

### Required

- Transforms that process PII (Personally Identifiable Information) must document this in the migration spec
- PII columns must be identified in `contracts.py`
- Log messages must NOT include PII values — log column names and counts, not data values
- Audit records must NOT include raw data values from PII columns

### Recommended

- When logging samples for debugging (e.g., "first 5 rows"), ensure PII columns are excluded or masked
- Use column-level sensitivity classification in contracts where applicable

### Forbidden

- Logging raw data values from sensitive columns
- Writing PII to unencrypted intermediate storage
- Including PII in error messages that are surfaced to monitoring dashboards

## Authentication and authorization

### Required

- Use **managed identity** authentication wherever possible (Databricks, Synapse, ADLS, SQL)
- When managed identity is not possible, credentials come from Key Vault
- Service principals are scoped with least-privilege access
- Access to Key Vault is controlled via Azure RBAC

### Forbidden

- SQL authentication with hardcoded credentials
- Shared service principal credentials across environments
- Using personal credentials in production
- Storing bearer tokens or SAS tokens in code or config files
