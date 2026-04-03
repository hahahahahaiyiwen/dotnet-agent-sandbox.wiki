# API Reference

[Back to Home](Home)

This page is a quick index of the main public APIs across core and extension packages.

## Core sandbox APIs (`AgentSandbox.Core`)

| API | Description |
|---|---|
| `Execute(command)` | Run shell command in sandbox context |
| `ReadFileLines(path, startLine?, endLine?)` | Read file lines (1-based; end exclusive) |
| `WriteFile(path, content)` | Write/create full file contents |
| `ApplyPatch(path, patch)` | Apply unified diff patch |
| `CreateSnapshot()` / `RestoreSnapshot(snapshot)` | Save/restore sandbox state |
| `GetHistory()` / `GetStats()` | Read operation history/statistics projections |
| `Subscribe(observer)` | Subscribe to sandbox events |
| `GetSkills()` / `GetSkillsDescription()` | Retrieve discovered skills and formatted descriptions |
| `GetCapability<T>()` / `TryGetCapability<T>(...)` | Resolve registered capability services |

## Manager APIs (`AgentSandbox.Core`)

| API | Description |
|---|---|
| `SandboxManager.Get(options?)` | Create/register a sandbox instance |
| `SaveSnapshot(sandboxId)` | Persist snapshot for active sandbox |
| `RestoreSnapshot(snapshotId, options?)` | Restore persisted snapshot into new sandbox |
| `GetSnapshotMetadata(snapshotId)` | Retrieve persisted snapshot metadata |
| `Release(sandboxId)` | Persist snapshot then dispose/remove sandbox |

## AI function adapters (`AgentSandbox.Extensions`)

| API | Tool name |
|---|---|
| `GetBashFunction()` | `bash_shell` |
| `GetReadFileFunction()` | `read_file` |
| `GetWriteFileFunction()` | `write_file` |
| `GetApplyPatchFunction()` | `edit_file` |
| `GetSkillFunction()` | `get_skill` |
| `GetSandboxFunctions()` | returns all tool functions above |

## Observability helpers (`AgentSandbox.Extensions.Observability`)

| API | Description |
|---|---|
| `AddApplicationInsights(...)` | Subscribe Application Insights observer |
| `AddLogging(...)` | Subscribe `ILogger` observer |
| `AddSandboxInstrumentation()` | Register sandbox source/meter with OpenTelemetry builders |

## Capability contracts

- `ISandboxCapability` — capability lifecycle (`Name`, `Initialize(ISandboxContext)`).
- `ISandboxContext` — runtime context for capabilities (`FileSystem`, `Shell`, `EventEmitter`, `Services`, capability resolution).

## Related pages

- [Getting Started](Getting-Started)
- [Core File APIs](Core-File-APIs)
- [Capability Extensions](Capability-Extensions)
- [Semantic Kernel Integration](Semantic-Kernel-Integration)
- [Observability](Observability)
