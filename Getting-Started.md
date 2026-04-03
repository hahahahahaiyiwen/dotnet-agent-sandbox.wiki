# Getting Started

[Back to Home](Home)

## Prerequisites

- .NET SDK **8.0+** (packages target `net8.0`)
- Any host OS supported by .NET (sandbox paths are virtual Unix-style paths like `/workspace/app.js`)

## Install Packages

```bash
# Core library
dotnet add package AgentSandbox.Core

# Optional extensions (DI, AI tool adapters, observability integrations)
dotnet add package AgentSandbox.Extensions
```

## Quick Start (Library Usage)

```csharp
using AgentSandbox.Core;

var sandbox = new Sandbox(new SandboxOptions
{
    WorkingDirectory = "/workspace"
});

// Shell execution
sandbox.Execute("mkdir -p /workspace/src");
sandbox.Execute("echo 'console.log(\"Hello\")' > /workspace/src/app.js");

// Dedicated file APIs
var content = string.Join("\n", sandbox.ReadFileLines("/workspace/src/app.js"));
sandbox.WriteFile("/workspace/config.json", "{ \"enabled\": true }");
sandbox.ApplyPatch("/workspace/src/app.js", """
@@ -1,1 +1,1 @@
-console.log("Hello")
+console.log("Hello, AgentSandbox")
""");

// Snapshot checkpoint + restore
var snapshot = sandbox.CreateSnapshot();
var result = sandbox.Execute("cat /workspace/src/app.js");
Console.WriteLine(result.Stdout);
sandbox.RestoreSnapshot(snapshot);
```

## Concurrency Model (Important)

- A sandbox instance is a **single-owner execution lane**.
- `Execute(...)` is exclusive by default.
- `EnableIsolatedParallelCommandExecution = true` allows overlapping executes in isolated command contexts.
- Isolated parallel command mutations are **not** written back to the primary sandbox state.
- For persistent parallel work, use multiple sandbox instances via `SandboxManager`.

## Local Verification Flow

If you're working in this repository, validate setup with:

```bash
dotnet restore
dotnet build
dotnet test
```

## Common Setup Notes

- Use sandbox virtual paths (`/workspace/...`) instead of host-native paths.
- Check `ShellResult.Success` and `ShellResult.Stderr` for command failures.
- `ReadFileLines(path, startLine, endLine)` uses **1-based line indexes** (`startLine` inclusive, `endLine` exclusive).
