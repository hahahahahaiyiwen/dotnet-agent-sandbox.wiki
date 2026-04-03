# File Importing

[Back to Home](Home)

Use `SandboxOptions.Imports` to preload files into the sandbox filesystem during initialization.

## Basic example

```csharp
var options = new SandboxOptions
{
    Imports = [
        new FileImportOptions
        {
            Path = "/data",
            Source = new FileSystemSource("C:/my-data")
        },
        new FileImportOptions
        {
            Path = "/config",
            Source = new InMemorySource()
                .AddFile("app.json", """{"debug": true}""")
        }
    ]
};
```

## Source types

| Source | Best for | Notes |
|---|---|---|
| `FileSystemSource` | Importing local folders | Reads recursively from host directory; throws if directory does not exist |
| `InMemorySource` | Tests or generated content | Fluent `AddFile(...)`; normalizes to forward-slash relative paths |
| `EmbeddedSource` | Shipping templates/resources in assemblies | Loads embedded resources by prefix; handles common compound extensions (e.g., `.tar.gz`, `.d.ts.map`) |

## Import semantics

- Destination path is normalized to sandbox absolute path (leading `/` is ensured).
- Parent directories are created automatically.
- Relative paths from the source are preserved under the destination path.
- Imports run in declaration order; if multiple imports target the same file path, the **last write wins**.

## Collision example

```csharp
var options = new SandboxOptions
{
    Imports = [
        new FileImportOptions
        {
            Path = "/config",
            Source = new InMemorySource().AddFile("app.json", """{"env":"dev"}""")
        },
        new FileImportOptions
        {
            Path = "/config",
            Source = new InMemorySource().AddFile("app.json", """{"env":"prod"}""")
        }
    ]
};

// /config/app.json => {"env":"prod"}
```

## Limits and large-import guidance

- Imported files are written through the same virtual filesystem limits (`MaxTotalSize`, `MaxFileSize`, `MaxNodeCount`).
- If imports exceed configured limits, sandbox creation/import fails.
- For large datasets, increase limits intentionally or split data across specialized sandboxes.

## Skills integration

Skills are regular imports plus discovery:

1. Import skill folders (for example under `/skills` or `/.sandbox/skills`).
2. Set `AgentSkills.BasePath` to the import root.
3. Call `sandbox.GetSkills()` after construction.

## See also

- [Configuration](Configuration)
- [Agent Skills](Agent-Skills)
- [Core File APIs](Core-File-APIs)
