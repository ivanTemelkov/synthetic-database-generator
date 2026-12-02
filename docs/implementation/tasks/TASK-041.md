# TASK-041: Verify packages, licenses and private-feed installation

Milestone: M7. Relative effort: M; not a calendar estimate. Status: Not Started.

## Objective

Generated packages install and execute in isolated global/local/private-feed scenarios with audited license/advisory graph.

## Context

This is one increment in the proposed [master plan](../PLAN.md). Read [architecture](../../ARCHITECTURE.md), [contracts](../../CONTRACTS.md), [security](../../SECURITY.md), [support matrix](../../SUPPORT-MATRIX.md) and [research](../../RESEARCH.md) before implementation. Only this task is authorized when selected; the whole v1 scope is not automatically enabled.

## Related requirements

[R02](../../REQUIREMENTS.md), [R38](../../REQUIREMENTS.md), [R39](../../REQUIREMENTS.md), [R42](../../REQUIREMENTS.md), [R45](../../REQUIREMENTS.md), [R46](../../REQUIREMENTS.md), [R51](../../REQUIREMENTS.md). Their full subclauses apply, including security and version1 exclusions.

## Dependencies

[TASK-038](TASK-038.md), [TASK-039](TASK-039.md), [TASK-040](TASK-040.md)

Dependencies must be Completed with evidence. Planning package approval is a prerequisite for all work. Apply [ADR-001](../../adr/ADR-001.md) platform/style resolution, [ADR-007](../../adr/ADR-007.md) contracts, and the feature ADRs indexed in [PLAN](../PLAN.md). Investigation decisions must be accepted before dependent production code; approve the investigation itself without pre-approving its outcome. Unresolved gates are in [RISKS](../../RISKS.md).

## Scope

Pack locally only; no publication/global developer profile changes. After task040, test package installation and execution across the supported OS/CPU and applicable authentication/TLS/SQL cells from task038; missing package-platform evidence blocks release. Test real global installation in a disposable profile/container only when authorized.

## Out of scope

No unrelated feature completion, new database provider/UI/AI integration, arbitrary plugin code, replacement/drop/append/resume, or unbounded data buffers. No access to client/production data. Do not silently change mandatory requirements to make tests pass.

## Functional requirements

- Generated packages install and execute in isolated global/local/private-feed scenarios with audited license/advisory graph.
- The exact scenario assertions under Required tests are the observable contract; failure must be explicit and actionable.
- Preserve the independently executable operation boundaries; no hidden source access during generation.

## Technical requirements

Follow approved net11.0/C#15/Runtime Async settings and existing naming/formatting. Use typed immutable public models, exact numeric domains, ordinal ordering where specified, cancellation for I/O/long work, and finite resource limits. Dependencies remain centrally pinned and audited. New SQL behavior is verified against real isolated supported engines.

### Interfaces

Consumes the immutable models/operation contracts from CONTRACTS and completed dependency tasks; modifies only the named feature's responsibilities. Record any new public signature in CONTRACTS before its first consumer. Do not add an interface solely to wrap a library.

## Security considerations

Apply SECURITY threat controls before any risky operation. Synthetic fixtures only; no source rows/keys/credentials in outputs or raw database exception messages. Quote identifiers, parameterize values and reject unknown executable constructs. Online work requires isolated authorized environments and distinct principals; never adopt an existing database or delete an incomplete one. Decline unsafe/unsupported required input before creation where its condition is knowable.

## Implementation guidance

Pack locally only; no publication/global developer profile changes. After task040, test package installation and execution across the supported OS/CPU and applicable authentication/TLS/SQL cells from task038; missing package-platform evidence blocks release. Test real global installation in a disposable profile/container only when authorized. A directory source is a useful local-feed test but is not proof of authenticated private-feed support. Missing feed/infrastructure/license approval is a release blocker. Re-audit actual package contents including native runtime assets.

Use only the deliverable files listed below and narrowly necessary companion immutable models/fixtures. If this becomes more than one independently reviewable feature or requires a new dependency/architectural exception, split/specify it before implementation. No speculative skeletons for subsequent tasks.

## Required tests

- [ ] **T041.PackageInstall**: local manifest and isolated tool-path global-equivalent installation run --help/version/offline workflow.
- [ ] **T041.PrivateFeed**: authenticated operator-provisioned private feed or isolated NuGet service verifies restore/install without persisting secrets.
- [ ] **T041.PackagePlatformCells**: after task040, library consumers and installed CLI packages execute representative workflows across supported Windows/Linux/macOS OS/CPU cells and applicable authentication/TLS/SQL combinations established in task038. Record exact per-cell evidence; no inference from built-binary tests or package TFMs.
- [ ] **T041.DistributionGate**: exact direct/transitive licenses/notices/SBOM/advisory results and package validation pass before release recommendation.

Place tests under namespace `SyntheticDb.Tests.T041` (or matching IntegrationTests/CliTests namespace) so the focused command is executable. For properties, retain failing seeds; for SQL semantics, run both engines. Each regression has concrete input and expected output/refusal as stated above.

## Acceptance criteria

- [ ] local manifest and isolated tool-path global-equivalent installation run --help/version/offline workflow; record the observed evidence.
- [ ] authenticated operator-provisioned private feed or isolated NuGet service verifies restore/install without persisting secrets; record the observed evidence.
- [ ] supported package-platform cells have actual installation/consumer/execution evidence after task040; missing cells block release and remain unclaimed.
- [ ] exact direct/transitive licenses/notices/SBOM/advisory results and package validation pass before release recommendation; record the observed evidence.

## Definition of done

- [ ] All acceptance criteria below and the relevant tests pass; skipped/unavailable prerequisites are recorded as blockers, not passes.
- [ ] Release solution build is warning-clean; format and applicable architecture/security/dependency gates pass.
- [ ] Update contracts/support matrix/ADR when this task's approved boundary changes; preserve original source idea/style/license.
- [ ] Record exact commands, outcomes, environment and limitations in PROGRESS; no unrelated task, install, commit or publication.

### Verification commands

`dotnet test tests/SyntheticDb.CliTests/SyntheticDb.CliTests.csproj -c Release --filter "FullyQualifiedName~T041"`

Then `dotnet build SyntheticDb.slnx -c Release --no-restore` and `dotnet format SyntheticDb.slnx --verify-no-changes --no-restore`. Task002 first performs an authorized restore to establish lock files; subsequent checks use locked restore. Required SQL engine cases are 2022 and 2025; missing infrastructure is Blocked, never silently skipped.

Expected: every selected test passes with a nonzero executed test count; build succeeds with zero warnings/errors and format exits0. An empty test filter is a failed verification. Run broader existing tests only as needed to validate affected behavior; milestone gates require their full applicable suites.

## Expected deliverables

- Create/modify `tests/SyntheticDb.CliTests/T041/PackageSmokeTests.cs`.
- Update/create `docs/DEPENDENCIES.md`.
- Update `docs/SUPPORT-MATRIX.md` with package installation/execution evidence separately from task038's built-application results.
- Update/create `docs/implementation/evidence/TASK-041.md`.
- Create/modify `src/SyntheticDb.Cli/SyntheticDb.Cli.csproj`.

The listed tests own this task's assertions. Additional single-purpose companion files are permitted only within this scope; report the actual list on completion.

## Progress tracking

Update [PROGRESS](../PROGRESS.md) row TASK-041: Not Started -> In Progress -> Completed only when required evidence passes, otherwise Blocked with the missing tool/decision/infrastructure and next action. Record start/completion dates, verification commands/results, issues, blocker and ADR references. Do not mark planning document creation as completed implementation. Do not create runtime checkpoints or automatically proceed to an unrelated task.

