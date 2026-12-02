# TASK-003: Prove schema tooling and transaction feasibility

Milestone: M0. Relative effort: M; not a calendar estimate. Status: Not Started.

## Objective

Choose SMO or DacFx using a synthetic object corpus on SQL 2022/2025, with evidence for metadata-only extraction, completeness, security exclusions and deployment phases.

## Context

This is one increment in the proposed [master plan](../PLAN.md). Read [architecture](../../ARCHITECTURE.md), [contracts](../../CONTRACTS.md), [security](../../SECURITY.md), [support matrix](../../SUPPORT-MATRIX.md) and [research](../../RESEARCH.md) before implementation. Only this task is authorized when selected; the whole v1 scope is not automatically enabled.

## Related requirements

[R05](../../REQUIREMENTS.md), [R06](../../REQUIREMENTS.md), [R27](../../REQUIREMENTS.md), [R34](../../REQUIREMENTS.md), [R38](../../REQUIREMENTS.md), [R41](../../REQUIREMENTS.md), [R51](../../REQUIREMENTS.md), [R52](../../REQUIREMENTS.md). Their full subclauses apply, including security and version1 exclusions.

## Dependencies

[TASK-002](TASK-002.md)

Dependencies must be Completed with evidence. Planning package approval is a prerequisite for all work. Apply [ADR-001](../../adr/ADR-001.md) platform/style resolution, [ADR-007](../../adr/ADR-007.md) contracts, and the feature ADRs indexed in [PLAN](../PLAN.md). Investigation decisions must be accepted before dependent production code; approve the investigation itself without pre-approving its outcome. Unresolved gates are in [RISKS](../../RISKS.md).

## Scope

Authorized isolated test environments only. Compare one pinned release of each candidate; record exact options, platform restrictions, license terms and timings without declaring general performance.

## Out of scope

No unrelated feature completion, new database provider/UI/AI integration, arbitrary plugin code, replacement/drop/append/resume, or unbounded data buffers. No access to client/production data. Do not silently change mandatory requirements to make tests pass.

## Functional requirements

- Choose SMO or DacFx using a synthetic object corpus on SQL 2022/2025, with evidence for metadata-only extraction, completeness, security exclusions and deployment phases.
- The exact scenario assertions under Required tests are the observable contract; failure must be explicit and actionable.
- Preserve the independently executable operation boundaries; no hidden source access during generation.

## Technical requirements

Follow approved net11.0/C#15/Runtime Async settings and existing naming/formatting. Use typed immutable public models, exact numeric domains, ordinal ordering where specified, cancellation for I/O/long work, and finite resource limits. Dependencies remain centrally pinned and audited. New SQL behavior is verified against real isolated supported engines.

### Interfaces

Consumes the immutable models/operation contracts from CONTRACTS and completed dependency tasks; modifies only the named feature's responsibilities. Record any new public signature in CONTRACTS before its first consumer. Do not add an interface solely to wrap a library.

## Security considerations

Apply SECURITY threat controls before any risky operation. Synthetic fixtures only; no source rows/keys/credentials in outputs or raw database exception messages. Quote identifiers, parameterize values and reject unknown executable constructs. Online work requires isolated authorized environments and distinct principals; never adopt an existing database or delete an incomplete one. Decline unsafe/unsupported required input before creation where its condition is knowable.

## Implementation guidance

Authorized isolated test environments only. Compare one pinned release of each candidate; record exact options, platform restrictions, license terms and timings without declaring general performance. Decide supported DDL phases, parser version and cancellation API limits. Do not ship two extraction stacks. If infrastructure is missing, record Blocked and ask.

Use only the deliverable files listed below and narrowly necessary companion immutable models/fixtures. If this becomes more than one independently reviewable feature or requires a new dependency/architectural exception, split/specify it before implementation. No speculative skeletons for subsequent tasks.

## Required tests

- [ ] **T003.MetadataOnly**: export succeeds with VIEW DEFINITION and no application SELECT; denied definition refuses completeness.
- [ ] **T003.CoverageComparison**: every fixture object is preserved, explicitly excluded or blocked with reason; no raw row/counter canary leaks.
- [ ] **T003.TransactionBoundary**: CREATE DATABASE rejects transaction while selected native DDL/data rollback under explicit transaction is demonstrated.

Place tests under namespace `SyntheticDb.Tests.T003` (or matching IntegrationTests/CliTests namespace) so the focused command is executable. For properties, retain failing seeds; for SQL semantics, run both engines. Each regression has concrete input and expected output/refusal as stated above.

## Acceptance criteria

- [ ] export succeeds with VIEW DEFINITION and no application SELECT; denied definition refuses completeness; record the observed evidence.
- [ ] every fixture object is preserved, explicitly excluded or blocked with reason; no raw row/counter canary leaks; record the observed evidence.
- [ ] CREATE DATABASE rejects transaction while selected native DDL/data rollback under explicit transaction is demonstrated; record the observed evidence.

## Definition of done

- [ ] All acceptance criteria below and the relevant tests pass; skipped/unavailable prerequisites are recorded as blockers, not passes.
- [ ] Release solution build is warning-clean; format and applicable architecture/security/dependency gates pass.
- [ ] Update contracts/support matrix/ADR when this task's approved boundary changes; preserve original source idea/style/license.
- [ ] Record exact commands, outcomes, environment and limitations in PROGRESS; no unrelated task, install, commit or publication.

### Verification commands

`dotnet test tests/SyntheticDb.IntegrationTests/SyntheticDb.IntegrationTests.csproj -c Release --filter "FullyQualifiedName~T003"`

Then `dotnet build SyntheticDb.slnx -c Release --no-restore` and `dotnet format SyntheticDb.slnx --verify-no-changes --no-restore`. Task002 first performs an authorized restore to establish lock files; subsequent checks use locked restore. Required SQL engine cases are 2022 and 2025; missing infrastructure is Blocked, never silently skipped.

Expected: every selected test passes with a nonzero executed test count; build succeeds with zero warnings/errors and format exits0. An empty test filter is a failed verification. Run broader existing tests only as needed to validate affected behavior; milestone gates require their full applicable suites.

## Expected deliverables

- Create/modify `tests/SyntheticDb.IntegrationTests/SyntheticDb.IntegrationTests.csproj`.
- Create/modify `tests/SyntheticDb.IntegrationTests/T003/SchemaToolingTests.cs`.
- Create/modify `tests/SyntheticDb.IntegrationTests/Fixtures/SchemaCoverage.sql`.
- Update/create `docs/implementation/evidence/TASK-003.md`.
- Update/create `docs/adr/ADR-002.md`.

The listed tests own this task's assertions. Additional single-purpose companion files are permitted only within this scope; report the actual list on completion.

## Progress tracking

Update [PROGRESS](../PROGRESS.md) row TASK-003: Not Started -> In Progress -> Completed only when required evidence passes, otherwise Blocked with the missing tool/decision/infrastructure and next action. Record start/completion dates, verification commands/results, issues, blocker and ADR references. Do not mark planning document creation as completed implementation. Do not create runtime checkpoints or automatically proceed to an unrelated task.

