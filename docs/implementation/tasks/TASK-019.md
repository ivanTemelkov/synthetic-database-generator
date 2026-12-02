# TASK-019: Profile counts and null/distinct statistics

Milestone: M3. Relative effort: M; not a calendar estimate. Status: Not Started.

## Objective

profile independently exports only policy-permitted counts/rates with exclusions, coverage and cancellation.

## Context

This is one increment in the proposed [master plan](../PLAN.md). Read [architecture](../../ARCHITECTURE.md), [contracts](../../CONTRACTS.md), [security](../../SECURITY.md), [support matrix](../../SUPPORT-MATRIX.md) and [research](../../RESEARCH.md) before implementation. Only this task is authorized when selected; the whole v1 scope is not automatically enabled.

## Related requirements

[R07](../../REQUIREMENTS.md), [R08](../../REQUIREMENTS.md), [R09](../../REQUIREMENTS.md), [R30](../../REQUIREMENTS.md), [R41](../../REQUIREMENTS.md). Their full subclauses apply, including security and version1 exclusions.

## Dependencies

[TASK-006](TASK-006.md), [TASK-018](TASK-018.md)

Dependencies must be Completed with evidence. Planning package approval is a prerequisite for all work. Apply [ADR-001](../../adr/ADR-001.md) platform/style resolution, [ADR-007](../../adr/ADR-007.md) contracts, and the feature ADRs indexed in [PLAN](../PLAN.md). Investigation decisions must be accepted before dependent production code; approve the investigation itself without pre-approving its outcome. Unresolved gates are in [RISKS](../../RISKS.md).

## Scope

Implement IStatisticalProfiler.Profile; keep profiling SELECT permission requirements separate from extraction; the same read-only account may perform both operations. Controlled query templates, no user SQL.

## Out of scope

No unrelated feature completion, new database provider/UI/AI integration, arbitrary plugin code, replacement/drop/append/resume, or unbounded data buffers. No access to client/production data. Do not silently change mandatory requirements to make tests pass.

## Functional requirements

- profile independently exports only policy-permitted counts/rates with exclusions, coverage and cancellation.
- The exact scenario assertions under Required tests are the observable contract; failure must be explicit and actionable.
- Preserve the independently executable operation boundaries; no hidden source access during generation.

## Technical requirements

Follow approved net11.0/C#15/Runtime Async settings and existing naming/formatting. Use typed immutable public models, exact numeric domains, ordinal ordering where specified, cancellation for I/O/long work, and finite resource limits. Dependencies remain centrally pinned and audited. New SQL behavior is verified against real isolated supported engines.

### Interfaces

Produces `IStatisticalProfiler.Profile(ProfileRequest, CancellationToken) -> Task<OperationResult<ProfileArtifact>>`.

## Security considerations

Apply SECURITY threat controls before any risky operation. Synthetic fixtures only; no source rows/keys/credentials in outputs or raw database exception messages. Quote identifiers, parameterize values and reject unknown executable constructs. Online work requires isolated authorized environments and distinct principals; never adopt an existing database or delete an incomplete one. Decline unsafe/unsupported required input before creation where its condition is knowable.

## Implementation guidance

Implement IStatisticalProfiler.Profile; keep profiling SELECT permission requirements separate from extraction; the same read-only account may perform both operations. Controlled query templates, no user SQL. Do not wrap counts in a source transaction that causes unbounded blocking; document consistency/skew and reject unstable schema hash. Bound query time and metric count; a failed enabled profile command is not silent success.

Use only the deliverable files listed below and narrowly necessary companion immutable models/fixtures. If this becomes more than one independently reviewable feature or requires a new dependency/architectural exception, split/specify it before implementation. No speculative skeletons for subsequent tasks.

## Required tests

- [ ] **T019.AllowedMetrics**: synthetic large cohorts yield permitted counts/rates with schema/policy hashes.
- [ ] **T019.DeniedAndSuppressed**: denied columns/tables, tiny/unique cohorts and timeouts produce distinct states without exporting exact hidden values.
- [ ] **T019.ReadOnlyCanaries**: source before/after hashes identical; no key/text/secret canaries in client outputs/logs.
- [ ] **T019.SourcePermissions**: the shared read-only metadata/authorized-SELECT account succeeds; metadata-only input fails enabled profiling explicitly; writable/EXECUTE/owner/control/impersonation-capable accounts refuse before profiling queries.

Place tests under namespace `SyntheticDb.Tests.T019` (or matching IntegrationTests/CliTests namespace) so the focused command is executable. For properties, retain failing seeds; for SQL semantics, run both engines. Each regression has concrete input and expected output/refusal as stated above.

## Acceptance criteria

- [ ] synthetic large cohorts yield permitted counts/rates with schema/policy hashes; record the observed evidence.
- [ ] denied columns/tables, tiny/unique cohorts and timeouts produce distinct states without exporting exact hidden values; record the observed evidence.
- [ ] source before/after hashes identical; no key/text/secret canaries in client outputs/logs; record the observed evidence.
- [ ] shared read-only metadata/SELECT input succeeds; missing SELECT fails enabled profiling; unsafe source capabilities refuse before queries; record the observed evidence.

## Definition of done

- [ ] All acceptance criteria below and the relevant tests pass; skipped/unavailable prerequisites are recorded as blockers, not passes.
- [ ] Release solution build is warning-clean; format and applicable architecture/security/dependency gates pass.
- [ ] Update contracts/support matrix/ADR when this task's approved boundary changes; preserve original source idea/style/license.
- [ ] Record exact commands, outcomes, environment and limitations in PROGRESS; no unrelated task, install, commit or publication.

### Verification commands

`dotnet test tests/SyntheticDb.IntegrationTests/SyntheticDb.IntegrationTests.csproj -c Release --filter "FullyQualifiedName~T019"`

`dotnet test tests/SyntheticDb.CliTests/SyntheticDb.CliTests.csproj -c Release --filter "FullyQualifiedName~T019"`

Then `dotnet build SyntheticDb.slnx -c Release --no-restore` and `dotnet format SyntheticDb.slnx --verify-no-changes --no-restore`. Task002 first performs an authorized restore to establish lock files; subsequent checks use locked restore. Required SQL engine cases are 2022 and 2025; missing infrastructure is Blocked, never silently skipped.

Expected: every selected test passes with a nonzero executed test count; build succeeds with zero warnings/errors and format exits0. An empty test filter is a failed verification. Run broader existing tests only as needed to validate affected behavior; milestone gates require their full applicable suites.

## Expected deliverables

- Create/modify `src/SyntheticDb.SqlServer/Profiling/SqlServerProfiler.cs`.
- Create/modify `src/SyntheticDb.SqlServer/Profiling/CountQueries.cs`.
- Create/modify `src/SyntheticDb.Cli/Feature/ProfileCommand.cs`.
- Create/modify `tests/SyntheticDb.IntegrationTests/T019/CountPrivacyTests.cs`.
- Create `tests/SyntheticDb.CliTests/T019/ProfileCommandTests.cs` for explicit paths, suppressed/denied states, process exit/report and non-echoed source input assertions; the T019 CLI filter must select these tests.

The listed tests own this task's assertions. Additional single-purpose companion files are permitted only within this scope; report the actual list on completion.

## Progress tracking

Update [PROGRESS](../PROGRESS.md) row TASK-019: Not Started -> In Progress -> Completed only when required evidence passes, otherwise Blocked with the missing tool/decision/infrastructure and next action. Record start/completion dates, verification commands/results, issues, blocker and ADR references. Do not mark planning document creation as completed implementation. Do not create runtime checkpoints or automatically proceed to an unrelated task.

