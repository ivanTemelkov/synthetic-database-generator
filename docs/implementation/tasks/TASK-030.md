# TASK-030: Emit guarded streaming SQL deployment scripts

Milestone: M5. Relative effort: M; not a calendar estimate. Status: Not Started.

## Objective

SQL output streams deterministic schema/data segments plus a guarded single-session runner that validates before commit.

## Context

This is one increment in the proposed [master plan](../PLAN.md). Read [architecture](../../ARCHITECTURE.md), [contracts](../../CONTRACTS.md), [security](../../SECURITY.md), [support matrix](../../SUPPORT-MATRIX.md) and [research](../../RESEARCH.md) before implementation. Only this task is authorized when selected; the whole v1 scope is not automatically enabled.

## Related requirements

[R16](../../REQUIREMENTS.md), [R23](../../REQUIREMENTS.md), [R25](../../REQUIREMENTS.md), [R28](../../REQUIREMENTS.md), [R30](../../REQUIREMENTS.md), [R34](../../REQUIREMENTS.md), [R42](../../REQUIREMENTS.md), [R44](../../REQUIREMENTS.md). Their full subclauses apply, including security and version1 exclusions.

## Dependencies

[TASK-010](TASK-010.md), [TASK-017](TASK-017.md), [TASK-025](TASK-025.md), [TASK-028](TASK-028.md), [TASK-029](TASK-029.md)

Dependencies must be Completed with evidence. Planning package approval is a prerequisite for all work. Apply [ADR-001](../../adr/ADR-001.md) platform/style resolution, [ADR-007](../../adr/ADR-007.md) contracts, and the feature ADRs indexed in [PLAN](../PLAN.md). Investigation decisions must be accepted before dependent production code; approve the investigation itself without pre-approving its outcome. Unresolved gates are in [RISKS](../../RISKS.md).

## Scope

Use only the documented, tested sqlcmd runner from CONTRACTS; SSMS/arbitrary clients are outside v1. Record exact supported variants/versions and invocation flags. The root uses :On Error exit, server/database/create-only guards and XACT_ABORT/TRY-CATCH. Segments have stable ordering/hashes and are not standalone scripts.

## Out of scope

No unrelated feature completion, new database provider/UI/AI integration, arbitrary plugin code, replacement/drop/append/resume, or unbounded data buffers. No access to client/production data. Do not silently change mandatory requirements to make tests pass.

## Functional requirements

- SQL output streams deterministic schema/data segments plus a guarded single-session runner that validates before commit.
- The exact scenario assertions under Required tests are the observable contract; failure must be explicit and actionable.
- Preserve the independently executable operation boundaries; no hidden source access during generation.

## Technical requirements

Follow approved net11.0/C#15/Runtime Async settings and existing naming/formatting. Use typed immutable public models, exact numeric domains, ordinal ordering where specified, cancellation for I/O/long work, and finite resource limits. Dependencies remain centrally pinned and audited. New SQL behavior is verified against real isolated supported engines.

### Interfaces

Implements the same IGenerationOutput.Execute signature as task010; the output options are script paths/segment budget and authorization policy instead of connection input.

## Security considerations

Apply SECURITY threat controls before any risky operation. Synthetic fixtures only; no source rows/keys/credentials in outputs or raw database exception messages. Quote identifiers, parameterize values and reject unknown executable constructs. Online work requires isolated authorized environments and distinct principals; never adopt an existing database or delete an incomplete one. Decline unsafe/unsupported required input before creation where its condition is knowable.

## Implementation guidance

Use only the documented, tested sqlcmd runner from CONTRACTS; SSMS/arbitrary clients are outside v1. Record exact supported variants/versions and invocation flags. The root uses :On Error exit, server/database/create-only guards and XACT_ABORT/TRY-CATCH. Segments have stable ordering/hashes and are not standalone scripts. Stream with size boundary at statement-safe point; never whole dataset in RAM. Atomic output publication and disk quota errors handled. External edits or another invocation void guarantees; require an available authorized runner for tests and stop for missing infrastructure. Disable variable substitution (-x), unsafe commands/startup/environment behavior (-X1), and use nonzero SQL-error exits (-b), encrypted transport and certificate validation with version-appropriate documented options. Only generator-owned include/error-control directives and batch separators are allowed. Serialize multiline strings/identifiers without introducing client commands or GO boundaries; preserve literal substitution tokens. Reject required native SQL that cannot be represented safely without rewriting business logic. Scan every emitted file at both the SQLCMD and T-SQL processing boundaries; quoting alone is insufficient.

Use only the deliverable files listed below and narrowly necessary companion immutable models/fixtures. If this becomes more than one independently reviewable feature or requires a new dependency/architectural exception, split/specify it before implementation. No speculative skeletons for subsequent tasks.

## Required tests

- [ ] **T030.OutputParity**: direct and executed-script results match canonical logical values for same frozen plan.
- [ ] **T030.LiteralSafety**: Unicode quotes/binary/decimal38/datetime/NULL/hostile identifiers serialize without injection or precision loss.
- [ ] **T030.RunnerFailure**: existing target/wrong identity/missing segment/data failure stops without success; retained incomplete state reported.
- [ ] **T030.ClientProcessing**: literal `$(NAME)`, Unicode/multiline values and hostile identifiers retain exact direct/script parity; command-like data cannot execute `:!!`, `:connect`, `:r` or GO, and unsafe native payload directives refuse before publication.
- [ ] **T030.InvocationPolicy**: supported variant/version and exact flags are recorded; substitution/unsafe-command/startup controls, SQL-error exit status, TLS/certificate refusal and retained failure state are proved under that invocation.

Place tests under namespace `SyntheticDb.Tests.T030` (or matching IntegrationTests/CliTests namespace) so the focused command is executable. For properties, retain failing seeds; for SQL semantics, run both engines. Each regression has concrete input and expected output/refusal as stated above.

## Acceptance criteria

- [ ] direct and executed-script results match canonical logical values for same frozen plan; record the observed evidence.
- [ ] Unicode quotes/binary/decimal38/datetime/NULL/hostile identifiers serialize without injection or precision loss; record the observed evidence.
- [ ] existing target/wrong identity/missing segment/data failure stops without success; retained incomplete state reported; record the observed evidence.
- [ ] substitution tokens and multiline/command-like data preserve exact values without client command execution; unsafe native payload directives refuse before publication.
- [ ] document tested sqlcmd variants/versions and invocation per client platform; demonstrate required client controls, SQL-error exit status and TLS/certificate validation.

## Definition of done

- [ ] All acceptance criteria below and the relevant tests pass; skipped/unavailable prerequisites are recorded as blockers, not passes.
- [ ] Release solution build is warning-clean; format and applicable architecture/security/dependency gates pass.
- [ ] Update contracts/support matrix/ADR when this task's approved boundary changes; preserve original source idea/style/license.
- [ ] Record exact commands, outcomes, environment and limitations in PROGRESS; no unrelated task, install, commit or publication.

### Verification commands

`dotnet test tests/SyntheticDb.IntegrationTests/SyntheticDb.IntegrationTests.csproj -c Release --filter "FullyQualifiedName~T030"`

`dotnet test tests/SyntheticDb.CliTests/SyntheticDb.CliTests.csproj -c Release --filter "FullyQualifiedName~T030"`

Then `dotnet build SyntheticDb.slnx -c Release --no-restore` and `dotnet format SyntheticDb.slnx --verify-no-changes --no-restore`. Task002 first performs an authorized restore to establish lock files; subsequent checks use locked restore. Required SQL engine cases are 2022 and 2025; missing infrastructure is Blocked, never silently skipped.

Expected: every selected test passes with a nonzero executed test count; build succeeds with zero warnings/errors and format exits0. An empty test filter is a failed verification. Run broader existing tests only as needed to validate affected behavior; milestone gates require their full applicable suites.

## Expected deliverables

- Create/modify `src/SyntheticDb.SqlServer/Output/SqlScriptOutput.cs`.
- Create/modify `src/SyntheticDb.SqlServer/Output/SqlLiteralWriter.cs`.
- Update `docs/CONTRACTS.md`, `docs/TESTING.md` and `docs/SUPPORT-MATRIX.md` with tested sqlcmd variants/versions, exact secure invocation and script support cells.
- Create/modify `tests/SyntheticDb.CliTests/T030/ScriptWorkflowTests.cs`.
- Create `tests/SyntheticDb.IntegrationTests/T030/ScriptParityTests.cs` for typed-literal, direct/script parity and guarded-runner failure assertions on SQL2022/2025; this ensures the listed integration test filter executes tests.

The listed tests own this task's assertions. Additional single-purpose companion files are permitted only within this scope; report the actual list on completion.

## Progress tracking

Update [PROGRESS](../PROGRESS.md) row TASK-030: Not Started -> In Progress -> Completed only when required evidence passes, otherwise Blocked with the missing tool/decision/infrastructure and next action. Record start/completion dates, verification commands/results, issues, blocker and ADR references. Do not mark planning document creation as completed implementation. Do not create runtime checkpoints or automatically proceed to an unrelated task.

