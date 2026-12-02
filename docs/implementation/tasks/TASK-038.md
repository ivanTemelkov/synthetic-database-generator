# TASK-038: Validate supported client and database platform cells

Milestone: M6. Relative effort: M; not a calendar estimate. Status: Not Started.

## Objective

Windows/Linux/macOS clients and SQL2022/2025 cells have explicit actual test evidence or an unclaimed status.

## Context

This is one increment in the proposed [master plan](../PLAN.md). Read [architecture](../../ARCHITECTURE.md), [contracts](../../CONTRACTS.md), [security](../../SECURITY.md), [support matrix](../../SUPPORT-MATRIX.md) and [research](../../RESEARCH.md) before implementation. Only this task is authorized when selected; the whole v1 scope is not automatically enabled.

## Related requirements

[R02](../../REQUIREMENTS.md), [R32](../../REQUIREMENTS.md), [R41](../../REQUIREMENTS.md), [R45](../../REQUIREMENTS.md), [R51](../../REQUIREMENTS.md). Their full subclauses apply, including security and version1 exclusions.

## Dependencies

[TASK-001](TASK-001.md), [TASK-033](TASK-033.md), [TASK-035](TASK-035.md), [TASK-036](TASK-036.md)

Dependencies must be Completed with evidence. Planning package approval is a prerequisite for all work. Apply [ADR-001](../../adr/ADR-001.md) platform/style resolution, [ADR-007](../../adr/ADR-007.md) contracts, and the feature ADRs indexed in [PLAN](../PLAN.md). Investigation decisions must be accepted before dependent production code; approve the investigation itself without pre-approving its outcome. Unresolved gates are in [RISKS](../../RISKS.md).

## Scope

No automatic OS/tools/container installs, architecture emulation or SQL Edge substitute. Use operator-provisioned x64 SQL for Arm64 client. Test the built CLI/libraries only; do not require package metadata, installation or package execution from later tasks. Task041 owns distribution-platform checks after task040.

## Out of scope

No unrelated feature completion, new database provider/UI/AI integration, arbitrary plugin code, replacement/drop/append/resume, or unbounded data buffers. No access to client/production data. Do not silently change mandatory requirements to make tests pass.

## Functional requirements

- Windows/Linux/macOS clients and SQL2022/2025 cells have explicit actual test evidence or an unclaimed status.
- The exact scenario assertions under Required tests are the observable contract; failure must be explicit and actionable.
- Preserve the independently executable operation boundaries; no hidden source access during generation.

## Technical requirements

Follow approved net11.0/C#15/Runtime Async settings and existing naming/formatting. Use typed immutable public models, exact numeric domains, ordinal ordering where specified, cancellation for I/O/long work, and finite resource limits. Dependencies remain centrally pinned and audited. New SQL behavior is verified against real isolated supported engines.

### Interfaces

Consumes the immutable models/operation contracts from CONTRACTS and completed dependency tasks; modifies only the named feature's responsibilities. Record any new public signature in CONTRACTS before its first consumer. Do not add an interface solely to wrap a library.

## Security considerations

Apply SECURITY threat controls before any risky operation. Synthetic fixtures only; no source rows/keys/credentials in outputs or raw database exception messages. Quote identifiers, parameterize values and reject unknown executable constructs. Online work requires isolated authorized environments and distinct principals; never adopt an existing database or delete an incomplete one. Decline unsafe/unsupported required input before creation where its condition is knowable.

## Implementation guidance

No automatic OS/tools/container installs, architecture emulation or SQL Edge substitute. Use operator-provisioned x64 SQL for Arm64 client. Test the built CLI/libraries only; do not require package metadata, installation or package execution from later tasks. Task041 owns distribution-platform checks after task040. Track vendor-supported .NET OS versions, SQL editions and native dependencies. Unsupported or untested required platform blocks release claim until owner resolves scope or supplies environment.

Use only the deliverable files listed below and narrowly necessary companion immutable models/fixtures. If this becomes more than one independently reviewable feature or requires a new dependency/architectural exception, split/specify it before implementation. No speculative skeletons for subsequent tasks.

## Required tests

- [ ] **T038.EngineCells**: supported SQL2022/2025 and compatibility160/170 combinations execute same integrity suite.
- [ ] **T038.ClientCells**: the built CLI and reusable libraries work across target OS/CPU/auth/TLS/SMO/RuntimeAsync cells under pinned dependencies; package installation/execution belongs to task041 after task040.
- [ ] **T038.MissingInfrastructure**: unavailable macOS/Linux/remote x64/auth cells remain unverified and prevent broad support claim.

Place tests under namespace `SyntheticDb.Tests.T038` (or matching IntegrationTests/CliTests namespace) so the focused command is executable. For properties, retain failing seeds; for SQL semantics, run both engines. Each regression has concrete input and expected output/refusal as stated above.

## Acceptance criteria

- [ ] supported SQL2022/2025 and compatibility160/170 combinations execute same integrity suite; record the observed evidence.
- [ ] the built CLI and reusable libraries work across target OS/CPU/auth/TLS/SMO/RuntimeAsync cells under pinned dependencies; package installation/execution belongs to task041 after task040; record the observed evidence.
- [ ] unavailable macOS/Linux/remote x64/auth cells remain unverified and prevent broad support claim; record the observed evidence.

## Definition of done

- [ ] All acceptance criteria below and the relevant tests pass; skipped/unavailable prerequisites are recorded as blockers, not passes.
- [ ] Release solution build is warning-clean; format and applicable architecture/security/dependency gates pass.
- [ ] Update contracts/support matrix/ADR when this task's approved boundary changes; preserve original source idea/style/license.
- [ ] Record exact commands, outcomes, environment and limitations in PROGRESS; no unrelated task, install, commit or publication.

### Verification commands

`dotnet test tests/SyntheticDb.IntegrationTests/SyntheticDb.IntegrationTests.csproj -c Release --filter "FullyQualifiedName~T038"`

Then `dotnet build SyntheticDb.slnx -c Release --no-restore` and `dotnet format SyntheticDb.slnx --verify-no-changes --no-restore`. Task002 first performs an authorized restore to establish lock files; subsequent checks use locked restore. Required SQL engine cases are 2022 and 2025; missing infrastructure is Blocked, never silently skipped.

Expected: every selected test passes with a nonzero executed test count; build succeeds with zero warnings/errors and format exits0. An empty test filter is a failed verification. Run broader existing tests only as needed to validate affected behavior; milestone gates require their full applicable suites.

## Expected deliverables

- Create/modify `tests/SyntheticDb.IntegrationTests/T038/PlatformCompatibilityTests.cs`.
- Update/create `docs/implementation/evidence/TASK-038.md`.
- Update/create `docs/SUPPORT-MATRIX.md`.

The listed tests own this task's assertions. Additional single-purpose companion files are permitted only within this scope; report the actual list on completion.

## Progress tracking

Update [PROGRESS](../PROGRESS.md) row TASK-038: Not Started -> In Progress -> Completed only when required evidence passes, otherwise Blocked with the missing tool/decision/infrastructure and next action. Record start/completion dates, verification commands/results, issues, blocker and ADR references. Do not mark planning document creation as completed implementation. Do not create runtime checkpoints or automatically proceed to an unrelated task.

