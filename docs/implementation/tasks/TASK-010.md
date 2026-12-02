# TASK-010: Complete first safe direct-output vertical slice

Milestone: M1. Relative effort: M; not a calendar estimate. Status: Not Started.

## Objective

Disconnected-source extract -> configure -> validate -> generate creates and validates a new ordinary one-table database with fixed integer/string/bool data.

## Context

This is one increment in the proposed [master plan](../PLAN.md). Read [architecture](../../ARCHITECTURE.md), [contracts](../../CONTRACTS.md), [security](../../SECURITY.md), [support matrix](../../SUPPORT-MATRIX.md) and [research](../../RESEARCH.md) before implementation. Only this task is authorized when selected; the whole v1 scope is not automatically enabled.

## Related requirements

[R03](../../REQUIREMENTS.md), [R04](../../REQUIREMENTS.md), [R22](../../REQUIREMENTS.md), [R24](../../REQUIREMENTS.md), [R25](../../REQUIREMENTS.md), [R26](../../REQUIREMENTS.md), [R27](../../REQUIREMENTS.md), [R28](../../REQUIREMENTS.md), [R37](../../REQUIREMENTS.md), [R41](../../REQUIREMENTS.md), [R42](../../REQUIREMENTS.md). Their full subclauses apply, including security and version1 exclusions.

## Dependencies

[TASK-006](TASK-006.md), [TASK-007](TASK-007.md), [TASK-008](TASK-008.md), [TASK-009](TASK-009.md)

Dependencies must be Completed with evidence. Planning package approval is a prerequisite for all work. Apply [ADR-001](../../adr/ADR-001.md) platform/style resolution, [ADR-007](../../adr/ADR-007.md) contracts, and the feature ADRs indexed in [PLAN](../PLAN.md). Investigation decisions must be accepted before dependent production code; approve the investigation itself without pre-approving its outcome. Unresolved gates are in [RISKS](../../RISKS.md).

## Scope

Implement IGenerationOutput.Execute and sequential RecordGenerator.Generate; SqlBulkCopy with external transaction/KeepNulls and constraint checks, no internal transaction. Create in autocommit; supported DDL/data/final verification commit together.

## Out of scope

No unrelated feature completion, new database provider/UI/AI integration, arbitrary plugin code, replacement/drop/append/resume, or unbounded data buffers. No access to client/production data. Do not silently change mandatory requirements to make tests pass.

## Functional requirements

- Disconnected-source extract -> configure -> validate -> generate creates and validates a new ordinary one-table database with fixed integer/string/bool data.
- The exact scenario assertions under Required tests are the observable contract; failure must be explicit and actionable.
- Preserve the independently executable operation boundaries; no hidden source access during generation.

## Technical requirements

Follow approved net11.0/C#15/Runtime Async settings and existing naming/formatting. Use typed immutable public models, exact numeric domains, ordinal ordering where specified, cancellation for I/O/long work, and finite resource limits. Dependencies remain centrally pinned and audited. New SQL behavior is verified against real isolated supported engines.

### Interfaces

Produces `RecordGenerator.Generate(GenerationPlan, CancellationToken) -> IAsyncEnumerable<TableRow>` and `IGenerationOutput.Execute(GenerationPlan, IAsyncEnumerable<TableRow>, CancellationToken) -> Task<OperationResult<GenerationReport>>`.

## Security considerations

Apply SECURITY threat controls before any risky operation. Synthetic fixtures only; no source rows/keys/credentials in outputs or raw database exception messages. Quote identifiers, parameterize values and reject unknown executable constructs. Online work requires isolated authorized environments and distinct principals; never adopt an existing database or delete an incomplete one. Decline unsafe/unsupported required input before creation where its condition is knowable.

## Implementation guidance

Implement IGenerationOutput.Execute and sequential RecordGenerator.Generate; SqlBulkCopy with external transaction/KeepNulls and constraint checks, no internal transaction. Create in autocommit; supported DDL/data/final verification commit together. No implicit cleanup. Add minimal schema/count/constraint validation now; task033 broadens it. Slice blocks unsupported relationships/features rather than falsely claiming v1.

Use only the deliverable files listed below and narrowly necessary companion immutable models/fixtures. If this becomes more than one independently reviewable feature or requires a new dependency/architectural exception, split/specify it before implementation. No speculative skeletons for subsequent tasks.

## Required tests

- [ ] **T010.FirstWorkflow**: 100 rows match plan and source connection is unavailable after export.
- [ ] **T010.RollbackWorkflow**: failure after batch two rolls back all transactional data and reports retained incomplete database.
- [ ] **T010.CreateOnlyWorkflow**: existing destination and unsafe native bytes refuse; zero success status for incomplete output.

Place tests under namespace `SyntheticDb.Tests.T010` (or matching IntegrationTests/CliTests namespace) so the focused command is executable. For properties, retain failing seeds; for SQL semantics, run both engines. Each regression has concrete input and expected output/refusal as stated above.

## Acceptance criteria

- [ ] 100 rows match plan and source connection is unavailable after export; record the observed evidence.
- [ ] failure after batch two rolls back all transactional data and reports retained incomplete database; record the observed evidence.
- [ ] existing destination and unsafe native bytes refuse; zero success status for incomplete output; record the observed evidence.

## Definition of done

- [ ] All acceptance criteria below and the relevant tests pass; skipped/unavailable prerequisites are recorded as blockers, not passes.
- [ ] Release solution build is warning-clean; format and applicable architecture/security/dependency gates pass.
- [ ] Update contracts/support matrix/ADR when this task's approved boundary changes; preserve original source idea/style/license.
- [ ] Record exact commands, outcomes, environment and limitations in PROGRESS; no unrelated task, install, commit or publication.

### Verification commands

`dotnet test tests/SyntheticDb.IntegrationTests/SyntheticDb.IntegrationTests.csproj -c Release --filter "FullyQualifiedName~T010"`

`dotnet test tests/SyntheticDb.CliTests/SyntheticDb.CliTests.csproj -c Release --filter "FullyQualifiedName~T010"`

Then `dotnet build SyntheticDb.slnx -c Release --no-restore` and `dotnet format SyntheticDb.slnx --verify-no-changes --no-restore`. Task002 first performs an authorized restore to establish lock files; subsequent checks use locked restore. Required SQL engine cases are 2022 and 2025; missing infrastructure is Blocked, never silently skipped.

Expected: every selected test passes with a nonzero executed test count; build succeeds with zero warnings/errors and format exits0. An empty test filter is a failed verification. Run broader existing tests only as needed to validate affected behavior; milestone gates require their full applicable suites.

## Expected deliverables

- Create/modify `src/SyntheticDb.Engine/Generation/RecordGenerator.cs`.
- Create/modify `src/SyntheticDb.SqlServer/Output/SqlServerOutput.cs`.
- Create/modify `src/SyntheticDb.SqlServer/Output/StreamingRowReader.cs`.
- Create/modify `src/SyntheticDb.SqlServer/Deployment/DeploymentSession.cs`.
- Create/modify `src/SyntheticDb.Cli/Feature/GenerateCommand.cs`.
- Create/modify `tests/SyntheticDb.CliTests/T010/FirstSliceTests.cs`.
- Create `tests/SyntheticDb.IntegrationTests/T010/DirectSliceTests.cs` for transaction/streaming/schema validation assertions independently of the CLI; the T010 integration filter must select these tests.

The listed tests own this task's assertions. Additional single-purpose companion files are permitted only within this scope; report the actual list on completion.

## Progress tracking

Update [PROGRESS](../PROGRESS.md) row TASK-010: Not Started -> In Progress -> Completed only when required evidence passes, otherwise Blocked with the missing tool/decision/infrastructure and next action. Record start/completion dates, verification commands/results, issues, blocker and ADR references. Do not mark planning document creation as completed implementation. Do not create runtime checkpoints or automatically proceed to an unrelated task.

