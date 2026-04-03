# Capability Extensions

[Back to Home](Home)

Capabilities let you extend sandbox behavior at construction time through `ISandboxCapability`.

## Out-of-box capabilities

The repository currently includes these reusable capabilities:

| Capability | Package/Project | Purpose |
|---|---|---|
| `ShellCommandsCapability` | `AgentSandbox.Extensions` | Registers a set of shell commands as a capability module |
| `SqlSandboxCapability` (`ISqlCapability`) | `AgentSandbox.Capabilities.SQL` | Read-only SQLite query capability with guardrails and telemetry |

### SQL capability example (`AgentSandbox.Capabilities.SQL`)

```csharp
using AgentSandbox.Capabilities.SQL;
using AgentSandbox.Core;

var sqlCapability = new SqlSandboxCapability(new SqlCapabilityOptions
{
    ConnectionString = "Data Source=my.db",
    MaxRowsPerPage = 200,
    MaxResponseBytes = 256 * 1024,
    MaxConcurrentQueries = 2
});

var sandbox = new Sandbox(options: new SandboxOptions
{
    Capabilities = [sqlCapability]
});

var db = sandbox.GetCapability<ISqlCapability>();
var result = db.ExecuteSql("SELECT id, name FROM users", new SqlQueryOptions
{
    Limit = 100,
    Offset = 0,
    Principal = "agent-session-1",
    Resource = "sqlite.users"
});
```

`SqlSandboxCapability` enforces a read-only policy (`SELECT`/`WITH`/read-only `EXPLAIN`/`PRAGMA`), blocks multi-statement execution, and applies timeout/response/concurrency guardrails.

## When to use capabilities

Use capabilities when you want to package reusable sandbox setup logic, such as:
- registering shell commands
- wiring shared services/dependencies
- exposing typed capability APIs to other capabilities

## Configure capabilities

```csharp
using AgentSandbox.Core;
using AgentSandbox.Extensions;
using AgentSandbox.Core.Shell.Extensions;

var options = new SandboxOptions
{
    Capabilities =
    [
        new ShellCommandsCapability([
            new CurlCommand(),
            new JqCommand(),
            new GitCommand()
        ])
    ]
};

var sandbox = new Sandbox(options: options);
```

## Implement a custom capability

```csharp
public interface IFeatureFlagCapability
{
    bool IsEnabled(string key);
}

public sealed class FeatureFlagCapability : ISandboxCapability, IFeatureFlagCapability
{
    private readonly Dictionary<string, bool> _flags = new();
    public string Name => "feature-flags";

    public void Initialize(ISandboxContext context)
    {
        _flags["beta"] = true;
    }

    public bool IsEnabled(string key) => _flags.TryGetValue(key, out var enabled) && enabled;
}
```

You can later resolve it by interface from the sandbox:

```csharp
var flags = sandbox.GetCapability<IFeatureFlagCapability>();
```

## `ISandboxContext` provided to capabilities

| Context member | Purpose |
|---|---|
| `SandboxId` | Current sandbox identifier |
| `Options` | Effective `SandboxOptions` |
| `FileSystem` | Virtual filesystem access |
| `Shell` | Shell host for command registration |
| `EventEmitter` | Emit sandbox events from capability logic |
| `Services` | Optional host `IServiceProvider` |
| `GetCapability<T>()` / `TryGetCapability<T>()` | Resolve already-registered capabilities |

## Lifecycle and safety semantics

- Capabilities initialize during sandbox construction.
- Registration order matters; capabilities are initialized in the order listed in `SandboxOptions.Capabilities`.
- Initialization is fail-fast: if one capability throws, sandbox construction fails.
- Already-initialized capabilities are disposed in reverse order on rollback.
- Capability interface collisions fail fast (two capabilities cannot register the same capability interface).

## Construction order (relevant for capabilities)

1. apply environment + initial working directory
2. register shell extensions
3. initialize capabilities
4. apply file imports
5. discover agent skills
