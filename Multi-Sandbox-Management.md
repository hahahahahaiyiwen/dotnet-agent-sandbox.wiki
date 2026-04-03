# Multi-Sandbox Management

[Back to Home](Home)

Use `SandboxManager` to coordinate multiple isolated sandbox instances in server or multi-tenant scenarios.

## Core manager APIs

| API | Purpose |
|---|---|
| `Get(options?)` | Create and register a new sandbox instance |
| `SaveSnapshot(sandboxId)` | Persist snapshot for an active sandbox (requires `SnapshotStore`) |
| `RestoreSnapshot(snapshotId, options?)` | Create a new sandbox and restore from persisted snapshot |
| `GetSnapshotMetadata(snapshotId)` | Read persisted snapshot metadata |
| `Release(sandboxId)` | Save snapshot + dispose/remove sandbox in one call |

## Basic usage

```csharp
var manager = new SandboxManager(
    defaultOptions: new SandboxOptions { WorkingDirectory = "/workspace" },
    managerOptions: new SandboxManagerOptions
    {
        MaxActiveSandboxes = 200,
        InactivityTimeout = TimeSpan.FromHours(1),
        CleanupInterval = TimeSpan.FromMinutes(5),
        SnapshotStore = new InMemorySnapshotStore()
    });

var sandbox1 = manager.Get();
var sandbox2 = manager.Get(new SandboxOptions { WorkingDirectory = "/tmp" });

// Explicit sandbox disposal is supported and unregisters from manager
sandbox1.Dispose();

// Persist + release in one call
var snapshotId = manager.Release(sandbox2.Id);

// Restore into a fresh sandbox instance (new sandbox ID)
var restored = manager.RestoreSnapshot(snapshotId);
```

## Lifecycle and cleanup behavior

- `CleanupInterval` enables automatic timer-based cleanup of inactive sandboxes.
- `InactivityTimeout` controls when a sandbox becomes cleanup-eligible.
- `MaxActiveSandboxes` enforces capacity limits with fail-fast errors.
- Disposing a sandbox directly removes it from the manager registry.

## Concurrency and isolation guidance

- Treat each sandbox instance as one execution lane.
- For persistent parallel work, use multiple sandbox instances (one per task/session/tenant).
- Keep `EnableIsolatedParallelCommandExecution` for advanced overlap within a single sandbox when isolation semantics are acceptable.
