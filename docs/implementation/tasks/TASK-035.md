# TASK-035: Finalize independent CLI workflows and stable diagnostics

Milestone: M6. Relative effort: M; not a calendar estimate. Status: Not Started.

## Objective

All documented commands are thin, source-decoupled, noninteractive and support stable reports/exit codes.

## Context

This is one increment in the proposed [master plan](../PLAN.md). Read [architecture](../../ARCHITECTURE.md), [contracts](../../CONTRACTS.md), [security](../../SECURITY.md), [support matrix](../../SUPPORT-MATRIX.md) and [research](../../RESEARCH.md) before implementation. Only this task is authorized when selected; the whole v1 scope is not automatically enabled.

## Related requirements

[R04](../../REQUIREMENTS.md), [R07](../../REQUIREMENTS.md), [R23](../../REQUIREMENTS.md), [R26](../../REQUIREMENTS.md), [R30](../../REQUIREMENTS.md), [R36](../../REQUIREMENTS.md), [R37](../../REQUIREMENTS.md), [R42](../../REQUIREMENTS.md), [R47](../../REQUIREMENTS.md). Their full subclauses apply, including security and version1 exclusions.

## Dependencies

[TASK-019](TASK-019.md), [TASK-021](TASK-021.md), [TASK-024](TASK-024.md), [TASK-030](TASK-030.md), [TASK-033](TASK-033.md), [TASK-034](TASK-034.md)

Dependencies must be Completed with evidence. Planning package approval is a prerequisite for all work. Apply [ADR-001](../../adr/ADR-001.md) platform/style resolution, [ADR-007](../../adr/ADR-007.md) contracts, and the feature ADRs indexed in [PLAN](../PLAN.md). Investigation decisions must be accepted before dependent production code; approve the investigation itself without pre-approving its outcome. Unresolved gates are in [RISKS](../../RISKS.md).

## Scope

Wire existing reusable operations rather than duplicate logic. Default-enabled failed profiling is a visible error, no hidden fixed-count fallback.

## Out of scope

No unrelated feature completion, new database provider/UI/AI integration, arbitrary plugin code, replacement/drop/append/resume, or unbounded data buffers. No access to client/production data. Do not silently change mandatory requirements to make tests pass.

## Functional requirements

- All documented commands are thin, source-decoupled, noninteractive and support stable reports/exit codes.
- The exact scenario assertions under Required tests are the observable contract; failure must be explicit and actionable.
- Preserve the independently executable operation boundaries; no hidden source access during generation.

## Technical requirements

Follow approved net11.0/C#15/Runtime Async settings and existing naming/formatting. Use typed immutable public models, exact numeric domains, ordinal ordering where specified, cancellation for I/O/long work, and finite resource limits. Dependencies remain centrally pinned and audited. New SQL behavior is verified against real isolated supported engines.

### Interfaces

Consumes the immutable models/operation contracts from CONTRACTS and completed dependency tasks; modifies only the named feature's responsibilities. Record any new public signature in CONTRACTS before its first consumer. Do not add an interface solely to wrap a library.

## Security considerations

Apply SECURITY threat controls before any risky operation. Synthetic fixtures only; no source rows/keys/credentials in outputs or raw database exception messages. Quote identifiers, parameterize values and reject unknown executable constructs. Online work requires isolated authorized environments and distinct principals; never adopt an existing database or delete an incomplete one. Decline unsafe/unsupported required input before creation where its condition is knowable.

## Implementation guidance

Wire existing reusable operations rather than duplicate logic. Default-enabled failed profiling is a visible error, no hidden fixed-count fallback. build accepts one read-only source connection for extraction and profiling; extraction remains metadata-only even when SELECT is granted. build --no-profile and standalone extract work without application SELECT; denied enabled profiling still fails explicitly. Reject write/EXECUTE/ownership/impersonation/control source capabilities. generate never accepts source credentials. inspect-database reads only. validate can add online nonmutating checks; offline plan never authorizes a stale destination. Add versioned report schemas where missing.

Use only the deliverable files listed below and narrowly necessary companion immutable models/fixtures. If this becomes more than one independently reviewable feature or requires a new dependency/architectural exception, split/specify it before implementation. No speculative skeletons for subsequent tasks.

## Required tests

- [ ] **T035.PipelineContracts**: build profiles by default, --no-profile skips explicitly; standalone extract never profiles; build stops at config review.
- [ ] **T035.SharedSourceAccount**: one stdin-supplied read-only metadata/authorized-SELECT account completes build without a second credential input; extraction issues no application-row query. Metadata-only input succeeds with --no-profile and fails enabled profiling explicitly; unsafe source privileges and credential leakage refuse.
- [ ] **T035.MachineInterface**: --json stdout stable, stderr progress, codes0/2/3/4/5/6/7/130 correct and no secrets.
- [ ] **T035.Options**: explicit input/output paths, dryrun/help/cancellation work; no --force/--resume/append/replacement paths.

Place tests under namespace `SyntheticDb.Tests.T035` (or matching IntegrationTests/CliTests namespace) so the focused command is executable. For properties, retain failing seeds; for SQL semantics, run both engines. Each regression has concrete input and expected output/refusal as stated above.

## Acceptance criteria

- [ ] build profiles by default, --no-profile skips explicitly; standalone extract never profiles; build stops at config review; record the observed evidence.
- [ ] one read-only source account completes both stages; metadata-only/no-profile and denied/unsafe privilege cases match T035.SharedSourceAccount, with no row queries during extraction or credential leakage.
- [ ] --json stdout stable, stderr progress, codes0/2/3/4/5/6/7/130 correct and no secrets; record the observed evidence.
- [ ] explicit input/output paths, dryrun/help/cancellation work; no --force/--resume/append/replacement paths; record the observed evidence.

## Definition of done

- [ ] All acceptance criteria below and the relevant tests pass; skipped/unavailable prerequisites are recorded as blockers, not passes.
- [ ] Release solution build is warning-clean; format and applicable architecture/security/dependency gates pass.
- [ ] Update contracts/support matrix/ADR when this task's approved boundary changes; preserve original source idea/style/license.
- [ ] Record exact commands, outcomes, environment and limitations in PROGRESS; no unrelated task, install, commit or publication.

### Verification commands

`dotnet test tests/SyntheticDb.CliTests/SyntheticDb.CliTests.csproj -c Release --filter "FullyQualifiedName~T035"`

Then `dotnet build SyntheticDb.slnx -c Release --no-restore` and `dotnet format SyntheticDb.slnx --verify-no-changes --no-restore`. Task002 first performs an authorized restore to establish lock files; subsequent checks use locked restore. Required SQL engine cases are 2022 and 2025; missing infrastructure is Blocked, never silently skipped.

Expected: every selected test passes with a nonzero executed test count; build succeeds with zero warnings/errors and format exits0. An empty test filter is a failed verification. Run broader existing tests only as needed to validate affected behavior; milestone gates require their full applicable suites.

## Expected deliverables

- Create/modify `src/SyntheticDb.Cli/Feature/BuildCommand.cs`.
- Create/modify `src/SyntheticDb.Cli/Feature/InspectCommand.cs`.
- Create/modify `src/SyntheticDb.Cli/Feature/CommandRegistration.cs`.
- Create/modify `tests/SyntheticDb.CliTests/T035/CommandContractTests.cs`.

The listed tests own this task's assertions. Additional single-purpose companion files are permitted only within this scope; report the actual list on completion.

## Progress tracking

Update [PROGRESS](../PROGRESS.md) row TASK-035: Not Started -> In Progress -> Completed only when required evidence passes, otherwise Blocked with the missing tool/decision/infrastructure and next action. Record start/completion dates, verification commands/results, issues, blocker and ADR references. Do not mark planning document creation as completed implementation. Do not create runtime checkpoints or automatically proceed to an unrelated task.

