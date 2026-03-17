# Decision Log Template

> Template for documenting per-package migration decisions. Each migrated package should have its own decision log at `packages/<name>/migration/decision-log.md`.

Related docs:
- `../migration/001-ssis-migration-workflow.md` — workflow
- `../migration/003-behavioral-equivalence-policy.md` — equivalence policy
- `../testing/002-definition-of-done.md` — completion criteria

## Template

Copy the content below into `packages/<name>/migration/decision-log.md` and fill in the entries.

---

```markdown
# Decision Log: [PACKAGE_NAME]

SSIS Source Package: [SSIS_PACKAGE_NAME.dtsx]
Migration Lead: [ENGINEER_NAME]
Started: [DATE]
Last Updated: [DATE]

## Summary

[One-paragraph description of what this package does and why it's being migrated.]

---

## Decision 1: Runtime selection

**Date:** [DATE]
**Decision:** [Polars | PySpark]
**Decided by:** [NAME]

**Context:**
[Why this decision was needed. What factors were considered.]

**Rationale:**
- Data volume: [estimated size, row count]
- Computation pattern: [description]
- Execution target: [Databricks | Synapse | Lightweight]
- Growth projection: [expected growth]

**Alternatives considered:**
- [Alternative 1 and why it was rejected]

**Status:** Accepted

---

## Decision 2: Scope and boundaries

**Date:** [DATE]
**Decision:** [What is in scope and what is out of scope]
**Decided by:** [NAME]

**In scope:**
- [Data flow 1]
- [Data flow 2]

**Out of scope:**
- [Item deferred to future work]
- [Reason for deferral]

**Dependencies:**
- [Other packages or systems this depends on]
- [Other packages that depend on this]

**Status:** Accepted

---

## Decision 3: [TOPIC]

**Date:** [DATE]
**Decision:** [What was decided]
**Decided by:** [NAME]

**Context:**
[Why this decision was needed.]

**Rationale:**
[Why this option was chosen.]

**Alternatives considered:**
- [Alternative and why rejected]

**Impact:**
- [What this decision affects]

**Status:** [Accepted | Pending review | Superseded by Decision N]

---

## Intentional deviations from SSIS behavior

### Deviation 1: [TITLE]

**SSIS behavior:** [What the SSIS package does]
**Python behavior:** [What the Python transform will do instead]
**Justification:** [Why this change is being made]
**Approved by:** [NAME, DATE]
**Impact on reconciliation:** [How this affects comparison testing]

---

## Known gaps and limitations

| Gap | Description | Impact | Plan |
|---|---|---|---|
| [Gap 1] | [Description] | [Low/Medium/High] | [How it will be addressed] |
| [Gap 2] | [Description] | [Low/Medium/High] | [Deferred to phase 2] |

---

## Validation notes

**Reconciliation approach:** [Full row comparison | Key-based | Aggregate | Sample]
**Golden dataset source:** [Where the comparison data comes from]
**Reconciliation status:** [Not started | In progress | Complete]
**Reconciliation results summary:**
[Brief results: row count match, value match percentage, any discrepancies]

---

## Approval and sign-off

| Role | Name | Date | Status |
|---|---|---|---|
| Migration lead | [NAME] | [DATE] | [Approved | Pending] |
| Tech lead / Reviewer | [NAME] | [DATE] | [Approved | Pending] |
| Domain expert (if applicable) | [NAME] | [DATE] | [Approved | Pending] |

---

## Changelog

| Date | Change | By |
|---|---|---|
| [DATE] | Initial decision log created | [NAME] |
| [DATE] | [Description of update] | [NAME] |
```

---

## Guidance for filling in the decision log

### When to add a decision

Add a new decision entry when:
- Choosing the runtime (Polars/PySpark)
- Defining scope boundaries (what's in, what's out)
- Making any intentional deviation from SSIS behavior
- Choosing between multiple valid approaches for a transform
- Handling an ambiguous SSIS construct
- Deferring work to a future phase
- Changing a previous decision

### What makes a good decision entry

- **Specific:** "We chose Polars because the max data size is 2 GB" not "We chose the best tool"
- **Contextual:** Include the factors that were weighed
- **Traceable:** Include who decided and when
- **Honest:** Include alternatives and why they were rejected
- **Updated:** If a decision changes, update the entry (mark the old one as superseded, add a new one)

### Who should review the decision log

- The migration lead writes it
- The tech lead or designated reviewer approves it
- For business logic deviations, a domain expert should review
- The decision log is part of the PR review process
