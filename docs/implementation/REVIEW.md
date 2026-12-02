# Planning package review

Date: 2026-12-02. Scope: documentation only, from idea.md sections1–43. This review is not implementation evidence and completes no implementation task.

## Repository inspection

Initial repository contained tracked .gitignore/LICENSE and untracked idea.md, CODING-STYLE.md and .agents skills. No application solution/project existed. Existing sources, license, ignore file and skill files were preserved. Local SDK inventory includes11.0.100; no SDK/package/tool was installed and no database connection was opened.

## Requirements and task consistency

- 53 stable requirement groups cover all43 source sections and retain their listed subclauses.
- 42 detailed tasks across eight milestones; each includes all15 requested sections.
- Every requirement maps to existing tasks; task-owned requirements match the requirements table. Future capabilities remain in ROADMAP rather than implementation scope.
- 116 dependency edges point to existing earlier-numbered tasks. Strictly increasing task order provides an acyclic topological execution order.
- All42 progress rows remain Not Started, without fabricated start/completion/test results.
- Early extraction/security/destination controls precede direct deployment; disclosure policy precedes live profiling; evaluator investigation precedes expression execution.

The automated planning audit verifies document structure, relative links, requirement/task mapping, task order and nonempty-suite deliverables. It cannot prove that the proposed algorithms are secure/correct, the task effort is accurate, or every future implementation will satisfy a requirement. Those claims require the tasks' tests and owner decisions.

Initial planning audit result: **PASS** (exit0): 64 Markdown documents, 42 task files, 53 requirement groups, 1,228 local links checked, 116 dependency edges, 42 Not Started rows, zero detected structural/traceability/link/whitespace issues. Tracked .gitignore/LICENSE are unchanged; no src, tests or global.json was created.

## Independent builder check

A fresh reviewer inspected the planning package without implementing. It found a forward ProfileArtifact contract dependency, missing CLI test-project creation, a nonexistent-solution build gate on research task001, a raw-schema credential ambiguity, an unowned integration test filter and missing writable-source-account regression. All were corrected:

- Minimal profile/metric/count contracts now land in005; privacy enforcement and profile JSON Schema remain018.
- CLI test project creation is explicit in006; test suite deliverables are also explicit for010/019/030.
- Task001 uses documentation/SDK evidence, not a fictitious build result.
- Detected embedded credentials block publication of a usable native/schema bundle; findings are redacted and business logic is never rewritten. Other confidential literals remain subject to review and unknown-secret detection is a residual risk.
- Task006 now includes real SQL refusal tests for writable/owner/control/impersonation/write-capable source principals; source-preservation hashes are a separate assertion.

The reviewer performed a bounded recheck of all six corrections and confirmed consistency, with no remaining material contradictions found in those changed passages. This is a planning builder check, not implementation/security certification.

## Checks performed

Planning audit: relative Markdown links, all15 task section headings, requirement mappings, dependency references/topological order, progress initialization and declared test-file ownership for focused test commands. The first pass found only the review document's not-yet-created links, then this document was added for the final audit. Git whitespace check applies to tracked changes; an additional explicit scan covers newly created untracked Markdown files, since git diff alone would miss them.

No application build/unit/integration/E2E/privacy/security/performance/package test was run: the implementation does not exist. Exact dependency restore graph, vulnerability clearance, license clearance, SQL/platform compatibility and resource behavior remain gated investigations. Public Microsoft and library documentation research is recorded separately in RESEARCH; package listings are not test results.

## Decisions remaining with the owner

At the initial audit all eight ADRs were Proposed. The follow-up decisions below now partially accept ADR001/004/008. Remaining review includes the four-project/tooling recommendation, deterministic-GUID policy, existing MIT intent, retention of failed new databases, profiling disclosure/count rules and native-feature/trigger boundaries; exact platform/dependency/runner compatibility still requires evidence. Temporal/advanced features, expression parser safety and dependency/platform evidence may block dependent implementation; no automatic relaxation is authorized.

## Owner-approved review resolutions

Date: 2026-12-02. During a one-question-at-a-time follow-up, the owner selected A for the script runner, B for source credentials, and explicitly approved the verification split and platform baseline. These decisions authorize planning-document updates only; they do not approve the entire package, mark an implementation task Completed, authorize implementation, or establish tested compatibility.

| Review issue | Owner decision | Contract and task consequences |
|---|---|---|
| P1: SQL script client processing | Require a documented, tested sqlcmd runner only; SSMS/arbitrary clients are outside v1 | CONTRACTS/ADR008 define substitution and unsafe-command/startup controls, validated TLS, failure exits and command-safe serialization. Task030 records exact variants/versions/invocation and tests literal/multiline/client-command parity and refusals before claiming support |
| P1: build credentials | Permit one read-only source account with metadata visibility and authorized SELECT for extraction/profile stages | Extraction still queries metadata only and works without application SELECT; SELECT alone is not a refusal. Separate permission requirements and source/destination credentials remain mandatory. Tasks006/019/035 test the shared account, metadata-only paths and unsafe privilege refusal |
| P2: package verification ordering | Task038 verifies built CLI/library platform compatibility; task041 verifies package installation/consumption/execution after task040 | Both platform evidence sets remain mandatory before release; existing dependency edges stay unchanged, avoiding an implicit forward dependency |
| P2: coding-guide baseline | Pin net11.0, SDK 11.0.100 and C# 15 explicitly | Update CODING-STYLE/ADR001 and remove stale .NET10 baseline claims. Runtime Async remains required; the deterministic synthetic-GUID exception remains explicit, with its detailed policy and license confirmation still separately gated |

## Follow-up documentation verification

Follow-up audit result: **PASS** (PowerShell audit, exit 0): 65 Markdown documents including CODING-STYLE, 1,240 local links, all 630 required headings across 42 tasks, 53 requirement groups with matching task/PLAN mappings, 116 valid topological dependency edges with matching PLAN/PROGRESS entries, and 42 unchanged Not Started rows. Strict UTF-8 decoding, CRLF/final-newline checks and `git diff --check` passed. `git diff --exit-code -- idea.md LICENSE .gitignore .editorconfig .gitattributes` confirmed those inputs/settings unchanged. Owner-decision wording was reviewed separately against the four answers. It is documentation evidence only. No application build, SQL/privacy/security/platform/package test is claimed; task030 runner details and task038/041 platform compatibility remain untested.

Recommended next action: review the revised package and remaining decisions, then separately authorize TASK-001 when ready. Do not automatically scaffold or execute it from this review.
