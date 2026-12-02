# TASK-006: Deliver metadata-only extraction command

Milestone: M1. Relative effort: M; not a calendar estimate. Status: Not Started.

## Objective

extract writes ordinary table/schema/type/key artifacts and complete object inventory without application SELECT.

## Context

This is one increment in the proposed [master plan](../PLAN.md). Read [architecture](../../ARCHITECTURE.md), [contracts](../../CONTRACTS.md), [security](../../SECURITY.md), [support matrix](../../SUPPORT-MATRIX.md) and [research](../../RESEARCH.md) before implementation. Only this task is authorized when selected; the whole v1 scope is not automatically enabled.

## Related requirements

[R03](../../REQUIREMENTS.md), [R04](../../REQUIREMENTS.md), [R05](../../REQUIREMENTS.md), [R06](../../REQUIREMENTS.md), [R41](../../REQUIREMENTS.md). Their full subclauses apply, including security and version1 exclusions.

## Dependencies

[TASK-003](TASK-003.md), [TASK-004](TASK-004.md), [TASK-005](TASK-005.md)

Dependencies must be Completed with evidence. Planning package approval is a prerequisite for all work. Apply [ADR-001](../../adr/ADR-001.md) platform/style resolution, [ADR-007](../../adr/ADR-007.md) contracts, and the feature ADRs indexed in [PLAN](../PLAN.md). Investigation decisions must be accepted before dependent production code; approve the investigation itself without pre-approving its outcome. Unresolved gates are in [RISKS](../../RISKS.md).

## Scope

Implement ISchemaExtractor.Extract per CONTRACTS with catalog queries via Dapper and pinned scripting tool. Initially block every unimplemented object family using full inventory, not filtering it out.

## Out of scope

No unrelated feature completion, new database provider/UI/AI integration, arbitrary plugin code, replacement/drop/append/resume, or unbounded data buffers. No access to client/production data. Do not silently change mandatory requirements to make tests pass.

## Functional requirements

- extract writes ordinary table/schema/type/key artifacts and complete object inventory without application SELECT.
- The exact scenario assertions under Required tests are the observable contract; failure must be explicit and actionable.
- Preserve the independently executable operation boundaries; no hidden source access during generation.

## Technical requirements

Follow approved net11.0/C#15/Runtime Async settings and existing naming/formatting. Use typed immutable public models, exact numeric domains, ordinal ordering where specified, cancellation for I/O/long work, and finite resource limits. Dependencies remain centrally pinned and audited. New SQL behavior is verified against real isolated supported engines.

### Interfaces

Produces `ISchemaExtractor.Extract(ExtractionRequest, CancellationToken) -> Task<OperationResult<SchemaBundle>>`.

## Security considerations

Apply SECURITY threat controls before any risky operation. Synthetic fixtures only; no source rows/keys/credentials in outputs or raw database exception messages. Quote identifiers, parameterize values and reject unknown executable constructs. Online work requires isolated authorized environments and distinct principals; never adopt an existing database or delete an incomplete one. Decline unsafe/unsupported required input before creation where its condition is knowable.

## Implementation guidance

Implement ISchemaExtractor.Extract per CONTRACTS with catalog queries via Dapper and pinned scripting tool. Initially block every unimplemented object family using full inventory, not filtering it out. In this first slice, block executable defaults/computed/modules before native publication; task007 supplies credential/security analysis before those objects can be exported. Persist schema/native/report through task005 and expose thin CLI. Keep extraction/profiling permission requirements separate; a shared read-only source account is allowed. Extraction still needs no application SELECT and issues no application-row query. Query timeout/cancellation handled by task004.

Use only the deliverable files listed below and narrowly necessary companion immutable models/fixtures. If this becomes more than one independently reviewable feature or requires a new dependency/architectural exception, split/specify it before implementation. No speculative skeletons for subsequent tasks.

## Required tests

- [ ] **T006.TableRoundTrip**: lengths precision nullability collation ordered keys and native definitions match fixture.
- [ ] **T006.InsufficientVisibility**: hidden/encrypted/uninspectable required definition produces blocking incomplete report.
- [ ] **T006.NoRowTransfer**: synthetic row and identity/sequence last-value canaries absent; source schema/data unchanged.
- [ ] **T006.SourcePrivilegeRefusal**: real SQL metadata-only principal and otherwise read-only principal with authorized SELECT both succeed without application-row queries; source principals with DML, schema ownership, CONTROL, impersonation or executable write paths are rejected before extraction queries. Profiler SELECT allowance is exercised in T019; the shared-account build pipeline is exercised in T035.

Place tests under namespace `SyntheticDb.Tests.T006` (or matching IntegrationTests/CliTests namespace) so the focused command is executable. For properties, retain failing seeds; for SQL semantics, run both engines. Each regression has concrete input and expected output/refusal as stated above.

## Acceptance criteria

- [ ] lengths precision nullability collation ordered keys and native definitions match fixture; record the observed evidence.
- [ ] hidden/encrypted/uninspectable required definition produces blocking incomplete report; record the observed evidence.
- [ ] synthetic row and identity/sequence last-value canaries absent; source schema/data unchanged; record the observed evidence.
- [ ] Source privilege refusal/pass cases above are demonstrated on both supported engines, with no extraction artifact from rejected accounts.

## Definition of done

- [ ] All acceptance criteria below and the relevant tests pass; skipped/unavailable prerequisites are recorded as blockers, not passes.
- [ ] Release solution build is warning-clean; format and applicable architecture/security/dependency gates pass.
- [ ] Update contracts/support matrix/ADR when this task's approved boundary changes; preserve original source idea/style/license.
- [ ] Record exact commands, outcomes, environment and limitations in PROGRESS; no unrelated task, install, commit or publication.

### Verification commands

`dotnet test tests/SyntheticDb.IntegrationTests/SyntheticDb.IntegrationTests.csproj -c Release --filter "FullyQualifiedName~T006"`

`dotnet test tests/SyntheticDb.CliTests/SyntheticDb.CliTests.csproj -c Release --filter "FullyQualifiedName~T006"`

Then `dotnet build SyntheticDb.slnx -c Release --no-restore` and `dotnet format SyntheticDb.slnx --verify-no-changes --no-restore`. Task002 first performs an authorized restore to establish lock files; subsequent checks use locked restore. Required SQL engine cases are 2022 and 2025; missing infrastructure is Blocked, never silently skipped.

Expected: every selected test passes with a nonzero executed test count; build succeeds with zero warnings/errors and format exits0. An empty test filter is a failed verification. Run broader existing tests only as needed to validate affected behavior; milestone gates require their full applicable suites.

## Expected deliverables

- Create/modify `src/SyntheticDb.SqlServer/Extraction/SqlServerSchemaExtractor.cs`.
- Create/modify `src/SyntheticDb.SqlServer/Extraction/CatalogQueries.cs`.
- Create/modify `src/SyntheticDb.Cli/Feature/ExtractCommand.cs`.
- Create/modify `tests/SyntheticDb.IntegrationTests/T006/ExtractionTests.cs`.
- Create/modify `tests/SyntheticDb.CliTests/T006/ExtractTests.cs`.
- Create `tests/SyntheticDb.CliTests/SyntheticDb.CliTests.csproj` with the approved test runner, CLI process fixture and explicit centralized test dependencies; this is the first CLI test slice.

The listed tests own this task's assertions. Additional single-purpose companion files are permitted only within this scope; report the actual list on completion.

## Progress tracking

Update [PROGRESS](../PROGRESS.md) row TASK-006: Not Started -> In Progress -> Completed only when required evidence passes, otherwise Blocked with the missing tool/decision/infrastructure and next action. Record start/completion dates, verification commands/results, issues, blocker and ADR references. Do not mark planning document creation as completed implementation. Do not create runtime checkpoints or automatically proceed to an unrelated task.

