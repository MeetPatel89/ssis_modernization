# SSIS Modernization — Project Standards & Governance Docs

## Purpose

This document set defines the architecture, policies, workflows, and standards for the SSIS-to-Python modernization initiative. It governs how SSIS package transformation logic is replaced with Python-based implementations while retaining Azure Data Factory (ADF) as the orchestration layer.

These docs serve as the **binding constraints** for all implementation work. They are designed to be consumed by:

- **Human engineers** writing and reviewing migration code
- **AI coding editors** (Claude Code, Cursor, GitHub Copilot) generating or modifying code
- **Tech leads and architects** making runtime, scope, and cutover decisions
- **QA and data engineers** validating behavioral equivalence

## How to use these docs

1. **Before starting any migration work**, read the architecture and migration sections.
2. **Before writing code**, read the engineering and repository sections.
3. **Before using an AI coding editor**, read the AI section and load the relevant docs as context.
4. **Before declaring a package "done"**, use the definition-of-done checklist.
5. **When making a decision** about runtime, scope, or redesign, use the decision log template.

## Audience

| Role | Start here |
|---|---|
| Developer / Engineer | `engineering/001-coding-standards.md`, `repository/002-python-package-contract.md` |
| Data Engineer | `architecture/002-runtime-selection-policy.md`, `data/001-schema-and-contract-policy.md` |
| Tech Lead / Architect | `architecture/001-system-overview.md`, `governance/001-non-goals-and-anti-patterns.md` |
| QA / Validation | `testing/001-test-strategy.md`, `data/002-checkpoint-and-reconciliation-policy.md` |
| AI Coding Editor | `ai/001-ai-coding-editor-instructions.md`, `ai/002-ai-prompting-patterns.md` |
| Anyone doing migration work | `migration/001-ssis-migration-workflow.md` |

## Recommended reading order

1. `architecture/001-system-overview.md` — the target state and boundaries
2. `architecture/002-runtime-selection-policy.md` — when to use Polars vs PySpark
3. `architecture/003-notebook-policy.md` — what notebooks can and cannot do
4. `repository/001-repo-structure.md` — where code lives
5. `repository/002-python-package-contract.md` — what every package must look like
6. `engineering/001-coding-standards.md` — how to write the code
7. `engineering/002-io-and-data-access-policy.md` — data access rules
8. `engineering/003-observability-and-audit-policy.md` — logging, metrics, audit
9. `security/001-secrets-and-configuration-policy.md` — config and secrets handling
10. `data/001-schema-and-contract-policy.md` — schema contracts
11. `data/002-checkpoint-and-reconciliation-policy.md` — checkpoint comparisons
12. `migration/001-ssis-migration-workflow.md` — end-to-end migration process
13. `migration/002-ssis-to-python-mapping-rules.md` — how to translate SSIS constructs
14. `migration/003-behavioral-equivalence-policy.md` — what "same behavior" means
15. `testing/001-test-strategy.md` — test pyramid and strategy
16. `testing/002-definition-of-done.md` — the checklist
17. `operations/001-runtime-wrapper-contract.md` — wrapper and entrypoint contracts
18. `operations/002-failure-retry-and-idempotency-policy.md` — failure handling
19. `ai/001-ai-coding-editor-instructions.md` — rules for AI tools
20. `ai/002-ai-prompting-patterns.md` — prompt templates
21. `governance/001-non-goals-and-anti-patterns.md` — what not to do
22. `governance/002-decision-log-template.md` — recording decisions

## Document conventions

- **Required** = must be followed; violations block PR merge
- **Recommended** = strongly preferred; deviations require rationale in the decision log
- **Forbidden** = must not be done; violations are rejected in review
- Cross-references between docs use relative paths (e.g., `../testing/001-test-strategy.md`)
- All docs use semantic versioning-style headers for change tracking via git history

## Living documents

These docs are versioned alongside the code. Changes follow the same PR and review process as code changes. When a doc is updated, related docs must be checked for consistency.
