# Configuration

[Back to Home](Home)

`SandboxOptions` controls limits, execution behavior, extensions, imports, skills discovery, and observability.

## Key options and defaults

| Option | Default | Purpose |
|---|---|---|
| `MaxTotalSize` | `5 * 1024 * 1024` (5 MB) | Total virtual filesystem size limit |
| `MaxFileSize` | `100 * 1024` (100 KB) | Per-file size limit |
| `MaxNodeCount` | `1000` | Max files + directories |
| `CommandTimeout` | `30s` | Timeout for shell command execution |
| `MaxCommandLength` | `8 * 1024` bytes | Max UTF-8 command payload for `Execute` |
| `MaxWritePayloadBytes` | `100 * 1024` bytes | Max UTF-8 payload for `WriteFile` |
| `WorkingDirectory` | `/` | Initial current directory |
| `Environment` | empty dictionary | Initial environment variables |
| `EnableIsolatedParallelCommandExecution` | `false` | Optional isolated parallel `Execute` mode |

## Baseline example

```csharp
var options = new SandboxOptions
{
    WorkingDirectory = "/workspace",
    MaxTotalSize = 5 * 1024 * 1024,
    MaxFileSize = 100 * 1024,
    MaxNodeCount = 1000,
    MaxCommandLength = 8 * 1024,
    MaxWritePayloadBytes = 100 * 1024,
    Environment = new()
    {
        ["PROJECT"] = "MyAgent",
        ["DEBUG"] = "true"
    }
};

var sandbox = new Sandbox("agent-1", options);
```

## Common recipes

| Profile | Suggested settings |
|---|---|
| Strict | Lower `MaxTotalSize`/`MaxFileSize`/`MaxNodeCount`, keep parallel execute disabled |
| Balanced | Defaults + app-specific `Environment` + explicit `WorkingDirectory` |
| Permissive | Higher size/node/write limits, enable capabilities/extensions as needed |

## Advanced configuration surfaces

- `ShellExtensions`: register additional shell commands.
- `Capabilities`: initialize `ISandboxCapability` modules during construction.
- `Services`: host `IServiceProvider` for capability integration.
- `Imports`: preload files into sandbox filesystem at startup.
- `AgentSkills.BasePath`: where skill discovery scans for `SKILL.md` folders (default `/.sandbox/skills`).
- `Telemetry`: opt-in observability configuration.
- `SecretBroker` + `SecretPolicy`: enforce secret resolution and egress policy.
- `Journal`: operation journal retention settings for history/stats projections.

## Important interactions

- Construction order is: apply environment/working dir -> register shell extensions -> initialize capabilities -> apply imports -> discover skills.
- Imports run in declared order; later imports can overwrite previously imported files at the same path.
- `ReadFileLines`, `WriteFile`, and `ApplyPatch` reject `..` traversal segments.
- Isolated parallel execute (`EnableIsolatedParallelCommandExecution = true`) allows overlapping `Execute` calls in isolated command contexts that do not write command-local shell state back to primary context.

## Secret policy example

```csharp
var options = new SandboxOptions
{
    SecretBroker = mySecretBroker,
    SecretPolicy = new SecretResolutionPolicy
    {
        AllowedRefs = new HashSet<string>(StringComparer.Ordinal) { "api-token" },
        MaxSecretAge = TimeSpan.FromMinutes(5),
        EgressHostAllowlistHook = context => context.DestinationUri.Host == "api.example.com"
    }
};
```
