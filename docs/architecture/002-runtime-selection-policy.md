# Runtime Selection Policy

> Defines when to use Polars, PySpark, or other runtimes for transform execution, and the decision criteria for each.

Related docs:
- `001-system-overview.md` — overall architecture
- `../operations/001-runtime-wrapper-contract.md` — wrapper/entrypoint patterns per runtime
- `../repository/002-python-package-contract.md` — package structure per runtime

## Core principle

Runtime selection is an **explicit, documented decision** made per transform package during migration planning. It is not implicit, not deferred, and not left to the developer's mood. The decision must be recorded in the package's migration decision log.

## Runtime options

### Polars (single-node)

Use Polars when:
- The dataset fits comfortably in memory on a single node (general guideline: < 10 GB in-memory after load)
- The transform is row-level, column-level, or involves modest aggregations
- There is no need for distributed shuffle operations
- Execution speed on a single node is sufficient
- The transform will run on a lightweight runtime (container, VM, small Databricks single-node cluster)
- Simpler dependency footprint is preferred

### PySpark (distributed)

Use PySpark when:
- The dataset is large (> 10 GB in-memory, or unknown/variable size that may exceed single-node capacity)
- The transform requires distributed joins, large aggregations, or heavy shuffles
- The data lives in a lakehouse (Delta Lake) and benefits from native Spark integration
- The execution target is Databricks or Synapse Spark
- There are existing Spark-native dependencies (Delta merge, Spark SQL UDFs, etc.)
- Horizontal scalability is needed for SLA compliance

### Lightweight runtime (optional)

For transforms that are:
- Very small (< 100 MB data)
- Simple mappings, lookups, or validations
- Latency-insensitive
- Suitable for container-based or serverless execution

Azure Functions may serve as a thin invocation wrapper for lightweight tasks, but **must not** be used as the default ETL execution runtime. Functions have memory limits, timeout constraints, and cold-start characteristics that make them unsuitable for non-trivial data transforms.

## Decision criteria

| Factor | Polars | PySpark |
|---|---|---|
| Data volume (in-memory) | < 10 GB | > 10 GB or unpredictable |
| Computation pattern | Single-node friendly | Distributed / shuffle-heavy |
| Data location | Blob, SQL, flat files | Delta Lake, lakehouse |
| Execution target | Container, VM, small cluster | Databricks, Synapse Spark |
| Dependency complexity | Minimal | Spark ecosystem available |
| Performance SLA | Single-node sufficient | Needs horizontal scale |
| Team expertise | Python-comfortable | Spark-comfortable |

The 10 GB threshold is a guideline, not a hard rule. Consider peak data volumes, not just average. If a dataset is 8 GB today but growing 20% quarterly, choose PySpark.

## Decision process

1. **Analyze the SSIS package** — determine input data volumes, computation patterns, and output targets
2. **Check data growth projections** — will the data exceed single-node capacity within 12 months?
3. **Identify execution target constraints** — does the target environment already mandate Spark?
4. **Document the decision** in the package migration decision log (see `../governance/002-decision-log-template.md`)
5. **Review the decision** during migration spec review

## Required

- Every transform package must have an explicit runtime selection documented in its migration spec
- The runtime selection must include rationale
- Data volume estimates or measurements must support the decision
- If both Polars and PySpark implementations exist for the same transform, both must be tested and the primary path must be designated

## Recommended

- Default to Polars unless there is a clear reason to use PySpark
- Use Polars for development and testing even when the production path is PySpark, when feasible (this speeds up local iteration)
- When a package could reasonably use either runtime, prefer Polars for simplicity unless the execution target is already a Spark cluster

## Forbidden

- Choosing a runtime without documenting the rationale
- Assuming all transforms need PySpark "just in case"
- Assuming all transforms can use Polars without checking data volumes
- Using Azure Functions for transforms processing more than 500 MB of data
- Building a least-common-denominator abstraction that forces both runtimes through an identical interface at the cost of performance or readability
- Changing runtime selection after implementation without updating tests and reconciliation

## Anti-patterns

### "Universal DataFrame" abstraction

Do NOT build a wrapper that makes Polars and PySpark DataFrames interchangeable through a common interface. This leads to:
- Loss of runtime-specific optimizations
- Complex adapter code that nobody wants to maintain
- Bugs from semantic differences (null handling, type coercion, sort stability)

Instead: share **contracts** (schemas, configs, validation rules) and allow **implementations** to use native APIs.

### "PySpark everywhere because it's safer"

PySpark has overhead: cluster spin-up time, serialization costs, driver/executor coordination. For a 50 MB CSV-to-table transform, Polars will be 10x faster and simpler. Don't pay distributed computing costs for single-node workloads.

### "Polars everywhere because it's simpler"

Some workloads genuinely need distributed processing. A 200 GB join across three Delta tables is not a Polars workload. Respect the scale boundaries.

## Example runtime decisions

### Example 1: Daily customer dimension update
- Input: 2 million rows, ~500 MB
- Pattern: Lookup, merge, SCD Type 2 logic
- Decision: **Polars** — fits in memory, single-node friendly
- Target: Lightweight runtime or small Databricks single-node cluster

### Example 2: Hourly transaction aggregation
- Input: 80 million rows/hour, ~15 GB
- Pattern: Group-by aggregation, window functions, join with reference data
- Decision: **PySpark** — exceeds single-node memory, benefits from distributed execution
- Target: Databricks job cluster

### Example 3: Config file validation
- Input: 200 KB JSON file
- Pattern: Schema validation, simple transformation
- Decision: **Polars** (or plain Python) — trivially small
- Target: Lightweight runtime

### Example 4: Full historical reload
- Input: 500 GB Delta table
- Pattern: Full scan, complex transformations, output to another Delta table
- Decision: **PySpark** — large-scale, Delta-native
- Target: Databricks job cluster with autoscaling
