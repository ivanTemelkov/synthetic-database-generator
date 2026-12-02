# Risks, conflicts and decisions

Status: Proposed assessment, 2026-12-02. Impact and uncertainty are qualitative planning judgments, not measured likelihoods. Every mitigation needs its task's evidence. Approval means agreeing to the proposed behavior; mandatory security requirements are not waivable through a finding-severity option.

| ID / tension | Impact; likelihood or uncertainty | Proposed mitigation / investigation | Residual risk | Requirements; approval |
|---|---|---|---|---|
| K01 Application-ready vs exclusions | High; common principal/external dependencies | Inventory every object; dependency closure; block unsafe dependency, never silently omit application behavior; 003/007/028 | Some databases cannot be reproduced safely | R05,R33–35; approve support boundary |
| K02 Privacy vs usefulness | High; aggregate combinations can disclose | SQL-side k and complementary suppression/fixed bins, confidential artifacts; 018–020 | Repeated exports and auxiliary knowledge; not anonymity | R07–09; approve policy defaults |
| K03 Full-scale vs rollback log | High; environment-dependent storage | One explicit population transaction, finite budgets/space estimates, large synthetic tests; 003/037 | Log exhaustion and lengthy rollback still possible | R22,R27–28; approve resource policy |
| K04 Bounded RAM vs key/uniqueness | High; arbitrary strings/collations difficult | Injective ordinal domains and quota-limited external index; 014/017/026 | Spill disk/IO and finite-domain rejection | R18,R28; approve scratch policy |
| K05 Create-only vs failed cleanup | High; creation cannot roll back | Keep/report new incomplete DB; no adoption/retry/drop; 010/034 | Manual cleanup consumes names/storage; crash outcomes unknown | R24–27; approve retained-db behavior |
| K06 Cycles vs SQL constraints | High; nondeferrable FKs | SCCs, tuple preallocation and deferred FK creation WITH CHECK; 016/017 | Shared-key/CHECK/trigger infeasibility blocks | R18–21; approve deferred-FK design |
| K07 Determinism vs generated values | Medium/high; defaults/triggers/temporal clocks | Freeze reference time, preallocate keys; separate logical values from server state; 011/029/031 | Physical/server timestamps are not reproducible | R21,R29; approve guarantee boundary |
| K08 Scripts vs safety | High; caller controls execution | Owner-approved sqlcmd-only runner; substitution/unsafe-command controls, command-safe serialization, guarded root, single transaction, segment hashes; 030 | External edits, tooling/permission changes defeat controls | R23–25; sqlcmd-only boundary approved; exact runner evidence pending |
| K09 Static SQL vs indirect/dynamic behavior | High; complete proof infeasible | Parse all modules, trace local dependencies, block unknown dynamic/external paths; 007/028 | Parser and threat signatures miss novel risks | R34–35; approve fail-closed policy |
| K10 Generic provider vs native features | Medium; abstractions can grow | Structured engine model plus opaque native artifact/capabilities; 005/006 | Future providers may require contract evolution | R03,R06; approve project boundaries |
| K11 Restricted expressions vs business flexibility | High; third-party default evaluator unsafe | AST-only typed allowlist, quotas, no arbitrary delegates; NCalc spike 022 | Some rules cannot be expressed | R13–14; approve grammar/library after spike |
| K12 Strictness vs partial support | High; real SQL schemas heterogeneous | Explicit matrix; unsupported required feature refuses before CREATE; 003/032 | Reduced addressable databases, no universal SQL support | R05,R20–21; approve matrix |
| K13 Trigger/computed semantics vs load | High; hidden side effects | Load-safe classification, insert semantics, generated-value validation; 025/031 | Unknown required trigger/computed behavior blocks | R21–22,R29; approve bounded trigger policy |
| K14 Cross-platform vs dependencies | High; package/native/auth differences | Windows/Linux/macOS client tests, remote x64 SQL where needed; 001/038 | No claim for untested OS/CPU/auth cells | R02,R32,R41; approve supported cells |
| K15 Runtime Async vs compatibility | Medium/high; feature remains preview | SDK 11.0.100/C#15 documented, opt-in and cancellation/driver tests; 001 | Dependency/debugger behavior still requires evidence | R02,R38; approve preview adoption already mandated by idea |
| K16 Strings vs credential exposure | High; shells/processes inspect args | stdin/no-echo, redaction, human-run source acquisition; 004 | Privileged host/dumps remain outside app guarantees | R31–33; approve input contract |
| K17 OSS vs dependency licenses | High; repository license != package terms | Preserve LICENSE; transitive package-license/SBOM/notice gate 001/041 | License interpretation and changes need owner review | R38–39; confirm MIT intent |
| K18 Default profile vs permissions/workload | High; large aggregates costly | Separate permission requirements; one read-only build source account approved; default on build, explicit --no-profile; exclusion/query budgets; 018–020/035 | Read-only queries still lock/consume production resources | R07,R27; approve no-silent-fallback behavior |

## Owner decisions before implementation

The package remains under review. The [owner decision record](implementation/REVIEW.md) accepts the platform pin, single read-only build source account, sqlcmd-only runner boundary and task 038/041 verification split. These scoped approvals do not accept the whole package or authorize implementation. Remaining acceptance should record:

1. Minimal four-project architecture; SMO preferred subject to comparison spike, ScriptDom parser, SqlClient/Dapper for provider I/O, NCalc AST candidate, optional Bogus.
2. The owner approved net11.0, SDK 11.0.100 and explicit C# 15 pinning; the coding guide already targeted .NET 11 and now replaces `latest` with that pin. Preview Runtime Async stays enabled as required. The deterministic synthetic-GUID exception remains explicit and requires its own policy disposition.
3. Existing MIT license intent, or an owner-directed future license change; no edit is made here.
4. Failed newly created databases remain incomplete for manual cleanup; no automatic destructive exception.
5. Profiling k/suppression defaults, unavailable-count behavior, source operational isolation and safe credential input. A single read-only build account is already approved; it does not waive source privilege checks.
6. Bounded SQL feature/trigger/temporal scope and the remaining detailed SQLCMD script execution contract. A spike may conclude a required feature must block; changing the agreed support target needs review.

No answers are needed to finish this planning package. Affected future tasks are gated until the relevant proposal is approved. Selecting a dependency package version or test infrastructure does not authorize installing software or accessing an external database.

## Uncertainties carried to tasks

Exact NuGet dependency graph and vulnerability status: 001/041. SMO capture completeness, metadata permissions, DDL transaction membership: 003. Native SQL collation key equality and disk spill: 017/026. NCalc syntax/type/precision/step-budget feasibility: 022. Trigger side effects and temporal/native features: 031/032. SQL 2025 image/platform authentication: 038. No timing, throughput, compatibility, license clearance or security-test result is claimed without those tasks.
