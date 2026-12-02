# Proposed testing and quality strategy

Status: planning targets only. No solution/test suite or quality scripts exist yet. Task002 establishes these commands, task003 establishes SQL fixtures and task039 automates the same local gates in CI.

## Focused validation

Each task contains exact scenario assertions and test namespace `Txxx`. Run its listed project with `dotnet test <project.csproj> -c Release --filter "FullyQualifiedName~Txxx"`. A successful command with zero tests selected is not passing evidence. Preserve the failing test input and the actual missing behavior before implementation, then verify green after the smallest fix. Research/doc-only work uses source/evidence review rather than contrived tests.

Unit tests cover pure schema/configuration models, artifact serialization/hash/version compatibility, seed reference vectors, exact scalar domains, count resolution, graph/SCC/key planning, expression binding/evaluation and sanitization. FsCheck properties exercise finite domains, uniqueness/composite-FK membership/null semantics, graph order, deterministic batches, strict refusal and privacy composition. Retain failing property seeds and shrunk fixtures.

Integration tests use real isolated SQL Server2022 and2025 with synthetic records and dedicated low-privilege principals. Metadata-account tests have VIEW DEFINITION without application SELECT; profiler accounts have only authorized SELECT. Also prove extraction succeeds with authorized SELECT on an otherwise read-only account without querying application rows; the same source account may complete both build stages. Missing SELECT must fail enabled profiling explicitly while metadata-only/no-profile workflows succeed. Prove effective capabilities and source preservation. Include catalog/module round-trip, native type/collation behavior, bulk options, identity/sequence, constraints/trust, cycles, triggers, temporal dispositions and exact failure/rollback states. No SQL semantic mocks substitute for these assertions.

CLI tests launch the built executable as a child process and capture redacted stdout/stderr/exit code. Verify independent source export and offline generation, default/disabled profiling, review stop, dry-run, direct/script parity, malformed/mismatched artifacts, security refusal, cancellation and ambiguous commit. Execute scripts using only the documented/tested sqlcmd variant/version and exact secure invocation in CONTRACTS, in disposable databases with segment failures. Verify literal `$(NAME)`, multiline Unicode and command-like strings/identifiers cannot cause substitution, command execution or unintended batch splitting. Record disabled variable substitution, unsafe-command/startup controls, nonzero SQL-error exits and TLS/certificate refusal; SSMS is outside v1. Task038 verifies built CLI/library platform behavior only. Package installation, library consumption and installed-tool execution across supported platform cells belong to task041 after task040. Missing package-platform cells block release. Package tests use isolated profiles/tool directories/feed fixtures; no workstation-wide installation or automatic publication.

Security tests seed fabricated canaries into source rows, identity/sequence current values, SQL definitions, credentials and exceptions. Prohibited canaries must be absent from aggregate/config/diagnostic/generated outputs. Detected credential literals prevent schema-bundle publication. Raw native schema may contain other confidential source literals/metadata, so test its confidentiality classification and blocking findings rather than claim it is sanitized. Test SQL-side result channels as well as final JSON, rare/complementary aggregates, repeated metric combinations, hostile identifiers and parser limits. Record source/pre-existing-target hashes before/after, and separately prove writable/owner/EXECUTE-capable source accounts are rejected before queries.

## Local quality gates

Proposed standard sequence after the foundation exists:

```text
dotnet restore SyntheticDb.slnx --locked-mode
dotnet build SyntheticDb.slnx -c Release --no-restore
dotnet format SyntheticDb.slnx --verify-no-changes --no-restore
dotnet test tests/SyntheticDb.Tests/SyntheticDb.Tests.csproj -c Release --no-build
dotnet test tests/SyntheticDb.IntegrationTests/SyntheticDb.IntegrationTests.csproj -c Release
dotnet test tests/SyntheticDb.CliTests/SyntheticDb.CliTests.csproj -c Release
dotnet list SyntheticDb.slnx package --vulnerable --include-transitive
dotnet pack SyntheticDb.slnx -c Release --no-build
```

Task039 verifies current SDK syntax (including newer `dotnet package list` spelling if appropriate) and puts supported commands in local PowerShell/POSIX scripts. Task002 adds projects incrementally; do not run nonexistent test projects in early slices. NuGetAudit is enabled for direct/transitive dependencies and audit-fetch failures are visible gates. Initial restore creates lock files only after dependency approval. Use selected analyzer warnings as errors, centralized .editorconfig, architecture references/package prohibitions, and a selected authorized secret scanner. Do not download/install a missing scanner without help. Baseline comparison/package validation lands with task040/041; no arbitrary coverage percentage or mandatory mutation/signing gate.

## Platform and resource evidence

Capture exact client OS/CPU, SDK/runtime/Runtime Async setting, package-lock graph, SQL engine/edition/compatibility, authentication/TLS and runner/image digest for each result. Missing infrastructure is Blocked/unverified. SQL containers require supported x64 Linux infrastructure; remote authorized x64 SQL fixtures can verify macOS/Arm64 clients. No automatic emulator setup or SQL Edge substitution.

Measure 10k/1m/10m synthetic datasets with skewed/unique/composite/nullable relationships and bounded LOBs. Record managed heap and process peak separately, scratch/index bytes, script output bytes, rows/sec, SQL log/storage growth, time to cancellation acknowledgement and rollback completion. Defaults in CONTRACTS are initial limits, not claims of measured throughput. First run a small scenario; high-volume tests need supplied isolated capacity. Failures and quotas are part of acceptance, not benchmark outliers to omit.

## Evidence and completion

PROGRESS records exact commands, exit/test counts, environment, dates, acceptance outcomes and unresolved issues. Never report missing/empty/skipped SQL tests as passed or infer compatibility from NuGet TFMs alone. A milestone passes only with its complete required acceptance evidence; a task's narrow check alone does not certify v1. Runtime state/report failures remain distinct from development-task progress.
