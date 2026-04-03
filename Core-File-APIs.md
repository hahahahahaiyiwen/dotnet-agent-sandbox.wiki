# Core File APIs

[Back to Home](Home)

This page documents the core file-related APIs on `AgentSandbox.Core.Sandbox`.

## API Surface

| API | Purpose | Notes |
|-----|---------|-------|
| `ReadFileLines(path, startLine?, endLine?)` | Read file content by line range | 1-based indexing, `startLine` inclusive, `endLine` exclusive |
| `WriteFile(path, content)` | Create or overwrite a file with full content | UTF-8 text write; creates parent directories as needed |
| `ApplyPatch(path, patch)` | Apply a unified diff patch to a file | Context-aware line patching with validation |

## `ReadFileLines`

```csharp
var all = sandbox.ReadFileLines("/workspace/src/app.cs");
var range = sandbox.ReadFileLines("/workspace/src/app.cs", startLine: 10, endLine: 21);
```

Behavior:
- Returns a **materialized snapshot** detached from later file mutations.
- Line endings are normalized to LF in returned lines.
- Throws when file is missing or the path is a directory.

## `WriteFile`

```csharp
sandbox.WriteFile("/workspace/config/appsettings.json", """
{
  "Logging": { "LogLevel": { "Default": "Information" } }
}
""");
```

Behavior:
- Replaces the full target file content.
- Creates missing parent directories.
- Validates input path and payload size (`SandboxOptions.MaxWritePayloadBytes`).

## `ApplyPatch`

```csharp
var patch = """
@@ -1,2 +1,2 @@
-Console.WriteLine("Hello");
+Console.WriteLine("Hello, AgentSandbox");
""";

sandbox.ApplyPatch("/workspace/src/Program.cs", patch);
```

Behavior:
- Expects unified diff hunks and applies line-based changes.
- Normalizes file text to LF during patch processing.
- Throws for invalid patch format, missing files, or hunk mismatches.

## Concurrency and Safety

- `ReadFileLines` can run concurrently with other reads.
- `WriteFile` and `ApplyPatch` run in the file write lane and serialize against reads/writes.
- For parallel persistent mutations, prefer multiple sandbox instances managed by `SandboxManager`.

## When to use these APIs vs shell commands

- Use core file APIs for structured, deterministic file editing flows.
- Use `Execute(...)` + shell commands (`cat`, `head`, `tail`, etc.) for command-style workflows and agent shell parity.

## See also

- [Getting Started](Getting-Started)
- [Shell Commands](Shell-Commands)
- [File Importing](File-Importing)
- [API Reference](API-Reference)
