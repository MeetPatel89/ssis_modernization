# Schema and Contract Policy

> Rules for defining, validating, and evolving data schemas and contracts for transform inputs and outputs.

Related docs:
- `../repository/002-python-package-contract.md` — `contracts.py` requirements
- `../engineering/002-io-and-data-access-policy.md` — IO validation
- `../migration/003-behavioral-equivalence-policy.md` — equivalence

## Core principle

Every transform has **explicit, reviewable data contracts** that define exactly what it reads and what it writes. Schema ambiguity is a bug.

## What a contract must define

For every input and output of a transform:

| Element | Required | Example |
|---|---|---|
| Column names | Yes | `customer_id`, `effective_date` |
| Column data types | Yes | `Int64`, `Utf8`, `Date`, `Float64` |
| Nullability | Yes | `required` (not null) or `optional` (nullable) |
| Primary/business key | Yes (for outputs) | `[customer_id, effective_from]` |
| Column descriptions | Recommended | "Source customer identifier from CRM" |
| Valid value ranges | Recommended (where known) | "effective_date >= 2020-01-01" |
| Sensitivity classification | Recommended | "PII", "Internal", "Public" |

## Where contracts live

Each package defines its contracts in `src/<package_name>/contracts.py`. The framework may provide base types or utilities for defining contracts, but each package owns its specific schemas.

## Contract format

The initial format uses frozen dataclasses with type annotations in comments. This is the minimum viable approach. The team may evolve to Pydantic, Pandera, or a custom schema DSL, but every package must have at least this:

```python
"""Data contracts for the order_fact_load transform."""

from dataclasses import dataclass

@dataclass(frozen=True)
class OrderSourceSchema:
    """Schema for the orders source table."""
    # Column name constants
    ORDER_ID: str = "order_id"                 # Int64, required, PK
    CUSTOMER_ID: str = "customer_id"           # Int64, required, FK
    ORDER_DATE: str = "order_date"             # Date, required
    TOTAL_AMOUNT: str = "total_amount"         # Float64, required, >= 0
    STATUS: str = "status"                     # Utf8, required, enum: [open, closed, cancelled]
    NOTES: str = "notes"                       # Utf8, optional

    REQUIRED_COLUMNS: tuple[str, ...] = (
        "order_id", "customer_id", "order_date", "total_amount", "status"
    )

    PRIMARY_KEY: tuple[str, ...] = ("order_id",)


@dataclass(frozen=True)
class OrderTargetSchema:
    """Schema for the order fact target table."""
    ORDER_KEY: str = "order_key"               # Int64, required, surrogate PK
    ORDER_ID: str = "order_id"                 # Int64, required, business key
    CUSTOMER_KEY: str = "customer_key"         # Int64, required, FK to dim
    ORDER_DATE_KEY: str = "order_date_key"     # Int32, required, FK to date dim
    TOTAL_AMOUNT: str = "total_amount"         # Float64, required
    STATUS: str = "status"                     # Utf8, required
    ETL_LOAD_DATE: str = "etl_load_date"       # Datetime, required
    ETL_RUN_ID: str = "etl_run_id"             # Utf8, required

    REQUIRED_COLUMNS: tuple[str, ...] = (
        "order_key", "order_id", "customer_key", "order_date_key",
        "total_amount", "status", "etl_load_date", "etl_run_id"
    )

    PRIMARY_KEY: tuple[str, ...] = ("order_key",)
    BUSINESS_KEY: tuple[str, ...] = ("order_id",)
```

## Schema validation at runtime

### Required

Every transform must validate:

1. **Input schema on read** — before processing begins
   - All required columns exist
   - Column data types match expectations (or are safely coercible)
   - Primary/business key columns are present

2. **Output schema before write** — after processing, before persisting
   - All required output columns exist
   - Data types are correct
   - No unexpected columns (unless explicitly allowed)
   - Primary/business key uniqueness (where applicable)

### Validation implementation

```python
# validation.py

import polars as pl
from .contracts import OrderSourceSchema, OrderTargetSchema

def validate_source(df: pl.DataFrame) -> list[str]:
    """Validate source DataFrame against OrderSourceSchema."""
    errors = []
    schema = OrderSourceSchema()

    # Check required columns
    for col in schema.REQUIRED_COLUMNS:
        if col not in df.columns:
            errors.append(f"Missing required column: {col}")

    # Check for nulls in required columns
    for col in schema.REQUIRED_COLUMNS:
        if col in df.columns:
            null_count = df[col].null_count()
            if null_count > 0:
                errors.append(f"Column {col} has {null_count} null values")

    # Check primary key uniqueness
    if all(col in df.columns for col in schema.PRIMARY_KEY):
        pk_cols = list(schema.PRIMARY_KEY)
        if df.select(pk_cols).is_duplicated().any():
            errors.append(f"Primary key {pk_cols} has duplicate values")

    return errors
```

### What to do on validation failure

| Scenario | Action |
|---|---|
| Missing required column | Fail the transform, return error in `TransformResult` |
| Unexpected nulls in required column | Fail the transform, log null count per column |
| Wrong data type (safely coercible) | Coerce and log a warning |
| Wrong data type (not safely coercible) | Fail the transform |
| Extra columns in input | Ignore (select only expected columns), log info |
| Primary key violation in output | Fail the transform — this is a logic bug |

## Schema evolution

### When schemas change

If a source schema changes (new columns, type changes, column renames):

1. **Update `contracts.py`** with the new schema
2. **Update `validation.py`** to validate against the new schema
3. **Update `transforms.py`** if the transform logic needs to change
4. **Update `mapping.md`** to reflect the new mapping
5. **Update tests** to cover the new schema
6. **Record the change** in the decision log

### Backward compatibility

- Adding a new optional column to the source schema should not break the transform
- Removing a required column from the source schema will break the transform (by design — the validation catches it)
- Type changes require explicit handling

### Forbidden

- Silently ignoring schema changes
- Auto-adapting to unknown columns without validation
- Allowing schema drift without logging or alerting
