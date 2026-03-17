# SSIS-to-Python Mapping Rules

> How to think about SSIS tasks, data flow components, and constructs when translating them to Python. What must be captured from a package before coding, and how to handle ambiguous or unsupported constructs.

Related docs:
- `001-ssis-migration-workflow.md` — migration workflow
- `003-behavioral-equivalence-policy.md` — equivalence requirements
- `../engineering/001-coding-standards.md` — coding standards

## Mapping philosophy

SSIS packages are visual, drag-and-drop data flow pipelines. They encode business logic in:
- Data flow component configurations (XML)
- Expression language snippets
- Script tasks (C#/VB.NET)
- Stored procedure calls
- Precedence constraints and container logic

The goal is to **extract the business logic** from these containers and re-express it in clean, testable Python. We are not replicating the SSIS runtime or its component model. We are extracting the *intent* and implementing it idiomatically.

### Rules

1. **Understand before translating.** Do not mechanically convert SSIS XML to Python. Understand what the package *does*, then implement that behavior.
2. **Separate orchestration from transformation.** Anything that is pure sequencing/scheduling stays in ADF. Anything that transforms data moves to Python.
3. **Capture everything before coding.** The source-to-target mapping must be complete before implementation begins.
4. **Flag ambiguity.** If the SSIS logic is unclear, flag it in the spec. Do not guess.

## SSIS control flow → Python / ADF mapping

| SSIS construct | Maps to | Notes |
|---|---|---|
| **Execute SQL Task** | Python transform or ADF activity | If it transforms data → Python. If it's DDL or truncation → ADF or separate utility |
| **Data Flow Task** | Python transform (`transforms.py`) | This is the core migration target |
| **For Loop Container** | ADF ForEach or Python loop in `run()` | If orchestration → ADF. If data-internal → Python |
| **ForEach Loop Container** | ADF ForEach activity | Usually stays in ADF |
| **Sequence Container** | ADF pipeline grouping | Orchestration, stays in ADF |
| **Script Task** | Python function | Extract the logic from C#/VB.NET, implement in Python |
| **Execute Package Task** | ADF Execute Pipeline activity | Orchestration, stays in ADF |
| **Send Mail Task** | ADF alert / Azure Monitor | Notification, stays in ADF |
| **File System Task** | ADF activity or Python utility | Depends on context |
| **Precedence Constraints** | ADF pipeline dependencies | Stays in ADF |
| **Event Handlers** | ADF error handling / Python error capture | Split: ADF handles pipeline-level events, Python handles transform-level errors |
| **Variables** | Config parameters or local variables | SSIS variables that control flow → config. Data-internal variables → local Python |
| **Expressions** | Python expressions | Translate expression language to Python |
| **Connection Managers** | Config-driven connections | All connections externalized |

## SSIS data flow components → Python mapping

### Sources

| SSIS component | Python equivalent |
|---|---|
| OLE DB Source | `SqlReader.read_query()` or `spark.read.jdbc()` |
| Flat File Source | `polars.read_csv()` / `spark.read.csv()` |
| Excel Source | `polars.read_excel()` / dedicated reader |
| ADO.NET Source | `SqlReader.read_query()` |
| XML Source | `polars.read_xml()` or custom parser |
| Raw File Source | Binary reader (rare, document case) |

### Transforms

| SSIS component | Python equivalent | Notes |
|---|---|---|
| **Derived Column** | `.with_columns()` (Polars) / `.withColumn()` (Spark) | Direct column-level expression mapping |
| **Conditional Split** | `.filter()` with multiple conditions | Create separate DataFrames per branch, or use `when/otherwise` |
| **Lookup** | `.join()` | Left join with reference data; handle no-match behavior (fail, ignore, redirect) |
| **Merge Join** | `.join()` | Sorted merge join → standard join in Polars/Spark |
| **Union All** | `polars.concat()` / `df.union()` | Schema must match |
| **Sort** | `.sort()` | Only include if order affects downstream logic |
| **Aggregate** | `.group_by().agg()` | Map SSIS aggregation functions to Polars/Spark equivalents |
| **Multicast** | Multiple references to same DataFrame | No actual component needed |
| **Data Conversion** | `.cast()` | Type conversion |
| **Character Map** | `.str` operations | Upper/lower/trim |
| **Row Count** | `len(df)` / `df.count()` | Capture in metrics |
| **Script Component (Source)** | Custom reader function | Extract C# logic, implement in Python |
| **Script Component (Transform)** | Custom function | Extract row-level or batch logic |
| **Script Component (Destination)** | Custom writer function | Extract write logic |
| **OLE DB Command** | Row-level SQL execution | Often replaceable with batch operations |
| **Slowly Changing Dimension** | SCD logic in `transforms.py` | Implement SCD Type 1/2/3 explicitly |
| **Fuzzy Lookup** | Approximate matching library | Rare; document approach in spec |
| **Pivot / Unpivot** | `.pivot()` / `.unpivot()` / `.melt()` | Direct mapping |
| **Term Lookup / Extraction** | NLP library or custom logic | Rare; document if encountered |

### Destinations

| SSIS component | Python equivalent |
|---|---|
| OLE DB Destination | `SqlWriter.write()` or `df.write.jdbc()` |
| Flat File Destination | `df.write_csv()` / `df.write.csv()` |
| ADO.NET Destination | `SqlWriter.write()` |
| Raw File Destination | Binary writer (rare) |

## What must be captured before coding

For every SSIS package, the following must be documented in the migration spec before implementation:

### 1. Data flow inventory

For each Data Flow Task:
- All source components and their configurations (queries, file paths, connection refs)
- All transformation components in order
- All destination components and their configurations
- Error output routing (where do error rows go?)

### 2. Column-level mapping

For every output column:
- Source column(s)
- Transformation applied (expression, lookup, derived, cast)
- Data type in SSIS and target data type in Python
- Null handling behavior

### 3. Expression translation

For every SSIS expression:
- Original SSIS expression syntax
- Equivalent Python expression
- Edge cases (null handling, type coercion, date arithmetic)

Common SSIS expression patterns and their Python equivalents:

| SSIS expression | Python (Polars) | Notes |
|---|---|---|
| `(DT_STR, 10, 1252) Column1` | `col("Column1").cast(pl.Utf8)` | String conversion |
| `ISNULL(Col) ? "default" : Col` | `col("Col").fill_null("default")` | Null coalescing |
| `UPPER(Col)` | `col("Col").str.to_uppercase()` | Case conversion |
| `TRIM(Col)` | `col("Col").str.strip_chars()` | Whitespace trimming |
| `SUBSTRING(Col, 1, 5)` | `col("Col").str.slice(0, 5)` | Note: SSIS is 1-indexed |
| `DATEADD("dd", -1, GETDATE())` | `config.business_date - timedelta(days=1)` | Date arithmetic (deterministic) |
| `REPLACE(Col, "old", "new")` | `col("Col").str.replace("old", "new")` | String replacement |
| `(DT_I4) Col` | `col("Col").cast(pl.Int32)` | Integer cast |
| `Col1 + " " + Col2` | `pl.concat_str(["Col1", "Col2"], separator=" ")` | String concatenation |
| `DATEDIFF("dd", Col1, Col2)` | `(col("Col2") - col("Col1")).dt.total_days()` | Date difference |

### 4. Lookup behavior

For every Lookup transform:
- Reference table/query
- Join keys
- Columns returned
- **No-match behavior** (this is critical):
  - SSIS "Fail component" → validation error in Python
  - SSIS "Ignore failure" → left join, nulls for missing
  - SSIS "Redirect rows" → separate error output

### 5. Error handling behavior

- What does the SSIS package do with error rows?
- Are they redirected to an error table?
- Are they counted and logged?
- Does the package fail on any error?

### 6. Variables and parameters

- All SSIS package variables and their usage
- All SSIS package parameters
- Which ones are environment-specific (→ config)
- Which ones are internal computation variables (→ local Python variables)

## Handling unsupported or ambiguous constructs

### Unsupported constructs

Some SSIS constructs have no direct equivalent and require explicit design decisions:

| Construct | Approach |
|---|---|
| **C#/VB.NET Script Components** | Extract the business logic, rewrite in Python. Include the original script in the spec for reference. |
| **Custom SSIS Components** (third-party) | Identify the behavior, implement equivalent logic in Python. Document the original component. |
| **Buffer-based processing** | SSIS processes data in buffers/batches. Python processes DataFrames. Note any batch-size-dependent behavior. |
| **Raw File format** | Proprietary binary format. If used as intermediate storage, replace with Parquet. |
| **Checkpoint files** | SSIS restart mechanism. Replace with idempotent design. |

### Ambiguous constructs

When the SSIS logic is ambiguous (undocumented, inconsistent, or unclear):

1. **Document the ambiguity** in the migration spec
2. **Investigate** — run the SSIS package with test data, inspect outputs, check with domain experts
3. **Do NOT guess** — if the behavior cannot be determined, escalate
4. **Record the resolution** in the decision log with who approved it

### Constructs that may indicate redesign opportunity

| Pattern | Risk | Recommended action |
|---|---|---|
| Row-by-row SQL execution (`OLE DB Command`) | Performance | Replace with batch operation, note in decision log |
| Complex nested loops | Complexity | Evaluate if the loop can be replaced with set-based operations |
| Multiple script components with shared state | Fragility | Redesign as explicit, stateless functions |
| Temporary table chains | Opacity | Replace with explicit DataFrame transformations |

Any redesign must follow the approval process in `003-behavioral-equivalence-policy.md`.
