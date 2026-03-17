# Package Migration Spec Template

> Copy this template to `packages/<name>/migration/spec.md` and fill in all sections before starting implementation.

---

```markdown
# Migration Spec: [PACKAGE_NAME]

## Overview

| Field | Value |
|---|---|
| SSIS Package | [SSIS_PACKAGE_NAME.dtsx] |
| Python Package | [python_package_name] |
| Runtime | [Polars / PySpark] |
| Execution Target | [Databricks / Synapse / Lightweight] |
| Complexity | [Simple / Medium / Complex / Very Complex] |
| Migration Lead | [ENGINEER_NAME] |
| Date Created | [DATE] |
| Status | [Spec / In Progress / Testing / Validated / Production] |

## SSIS package summary

[Describe what the SSIS package does in 2-5 sentences. What data does it read?
What transformations does it apply? Where does it write?]

### ADF pipeline context

- Pipeline name: [ADF_PIPELINE_NAME]
- Activity name: [ADF_ACTIVITY_NAME]
- Trigger/schedule: [SCHEDULE_DESCRIPTION]
- Upstream dependencies: [WHAT_RUNS_BEFORE]
- Downstream dependencies: [WHAT_RUNS_AFTER]

## Source systems

### Source 1: [SOURCE_NAME]

| Field | Value |
|---|---|
| System | [SQL Server / ADLS / Flat file / etc.] |
| Connection | [Connection reference from config] |
| Database / Container | [DATABASE_NAME] |
| Schema / Path | [SCHEMA_NAME] |
| Table / File | [TABLE_OR_FILE_NAME] |
| Query | [If using a query, reference the SQL file or describe] |
| Estimated row count | [ROWS] |
| Estimated data size | [SIZE] |
| Refresh frequency | [How often the source changes] |

### Source 2: [SOURCE_NAME] (if multiple sources)

[Same structure as Source 1]

## Target system

| Field | Value |
|---|---|
| System | [SQL Server / ADLS / Delta Lake / etc.] |
| Connection | [Connection reference from config] |
| Database / Container | [DATABASE_NAME] |
| Schema / Path | [SCHEMA_NAME] |
| Table / File | [TABLE_OR_FILE_NAME] |
| Write mode | [Overwrite / Merge / Append / Partition overwrite] |
| Primary key | [KEY_COLUMNS] |
| Partition key | [PARTITION_COLUMNS, if any] |

## Transformation logic

### Step 1: [STEP_NAME]

[Describe the transformation step. What does it do? What SSIS component
does it correspond to?]

- SSIS Component: [Component name and type]
- Input: [What data enters this step]
- Output: [What data exits this step]
- Logic: [Detailed description of the transformation]
- Edge cases: [Any known edge cases or special handling]

### Step 2: [STEP_NAME]

[Same structure]

### Step N: [STEP_NAME]

[Same structure]

## Lookup / reference data

### Lookup 1: [LOOKUP_NAME]

| Field | Value |
|---|---|
| Reference table | [TABLE_NAME] |
| Join keys | [KEY_COLUMNS] |
| Columns retrieved | [COLUMN_LIST] |
| No-match behavior | [Fail / Ignore / Redirect] |
| Cache mode | [Full cache / Partial / No cache (in SSIS terms)] |

## Error handling

[Describe how the SSIS package handles errors:]
- Does it fail on any error?
- Does it redirect error rows to an error table?
- Does it log and continue?
- What error outputs exist in the data flow?

### Python implementation approach

[Describe how the Python transform will handle errors:]
- Which errors are validation failures (fail the transform)?
- Which are data quality warnings (log and continue)?
- Where do rejected rows go?

## SSIS variables and parameters

| Variable/Parameter | SSIS Name | Usage | Python equivalent |
|---|---|---|---|
| [Variable 1] | [SSIS name] | [What it's used for] | [Config field / local variable] |
| [Variable 2] | [SSIS name] | [What it's used for] | [Config field / local variable] |

## SSIS expressions

| Expression | Location | SSIS syntax | Python equivalent |
|---|---|---|---|
| [Expr 1] | [Component/column] | [SSIS expression] | [Python expression] |
| [Expr 2] | [Component/column] | [SSIS expression] | [Python expression] |

## Idempotency strategy

[Which strategy will be used? Why?]
- [ ] Full overwrite
- [ ] Partition overwrite
- [ ] Merge / upsert
- [ ] Append with deduplication

[Details of how idempotency is achieved]

## Configuration requirements

[List all config values this transform needs:]

| Config key | Description | Example value | Environment-specific? |
|---|---|---|---|
| [Key 1] | [Description] | [Example] | [Yes / No] |
| [Key 2] | [Description] | [Example] | [Yes / No] |

## Acceptance criteria

1. [Specific, testable criterion 1]
2. [Specific, testable criterion 2]
3. Row count matches SSIS output within [tolerance]
4. Column values match within defined tolerances
5. All unit and integration tests pass
6. Reconciliation query results are documented

## Open questions

1. [Question about ambiguous logic]
2. [Question about edge case handling]
3. [Question about business rule interpretation]

## Risks and concerns

| Risk | Impact | Mitigation |
|---|---|---|
| [Risk 1] | [Impact] | [Mitigation strategy] |
| [Risk 2] | [Impact] | [Mitigation strategy] |

## Dependencies

- Framework features needed: [List any framework features this package depends on]
- Other packages: [List any packages that must be migrated first, if any]
- Infrastructure: [List any infrastructure prerequisites]
```
