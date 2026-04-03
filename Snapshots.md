# Snapshots

[Back to Home](Home)

Snapshots capture sandbox state for rollback and cross-session persistence workflows.

## In-sandbox checkpoint and restore

```csharp
// Save state
var snapshot = sandbox.CreateSnapshot();

// Make changes
sandbox.Execute("rm -rf /workspace/*");

// Restore
sandbox.RestoreSnapshot(snapshot);
```

## What a snapshot contains

`SandboxSnapshot` includes:
- filesystem snapshot payload (`FileSystemData`)
- current directory (`CurrentDirectory`)
- environment dictionary (`Environment`)
- creation timestamp (`CreatedAt`)
- schema-versioned metadata (`Metadata`)

`SnapshotMetadata` includes:
- `SchemaVersion`
- `SnapshotSizeBytes`
- `FileCount`
- `CreatedAt`
- `SourceSandboxId`
- `SourceSessionId`

## Manager-level persistence

```csharp
var manager = new SandboxManager(
    defaultOptions: null,
    managerOptions: new SandboxManagerOptions
    {
        SnapshotStore = new InMemorySnapshotStore()
    });

var sandbox = manager.Get();
var snapshotId = manager.SaveSnapshot(sandbox.Id);
var metadata = manager.GetSnapshotMetadata(snapshotId);
var restoredSandbox = manager.RestoreSnapshot(snapshotId); // new sandbox ID

// Persist + release active sandbox
var releasedSnapshotId = manager.Release(restoredSandbox.Id);
```

## Restore behavior and caveats

- `RestoreSnapshot` is an exclusive operation (serialized against command execution/file writes).
- Filesystem and current directory are restored from snapshot data.
- Environment restore is additive: snapshot variables are exported back into shell context.
- Snapshot lifecycle telemetry emits both `SnapshotCreated` and `SnapshotRestored`.
