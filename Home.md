# AgentSandbox Wiki

Welcome to the AgentSandbox documentation. This wiki provides comprehensive guides for using and extending AgentSandbox.

## Table of Contents

- [Home](#home)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Shell Commands](#shell-commands)
- [Agent Skills](#agent-skills)
- [Semantic Kernel Integration](#semantic-kernel-integration)
- [Observability](#observability)
- [API Reference](#api-reference)

---

## Home

AgentSandbox is an in-memory virtual filesystem and shell for AI agents. It provides a safe, isolated environment for agents to execute commands and manage files without touching the real filesystem.

### Key Features

| Feature | Description |
|---------|-------------|
| **Virtual Filesystem** | POSIX-like in-memory filesystem |
| **Shell Emulator** | 20+ Unix-style commands |
| **Agent Skills** | Load [agentskills.io](https://agentskills.io) skill packages |
| **Self-Discovery** | `help` and `-h` flags for agent exploration |
| **Snapshots** | Save and restore sandbox state |
| **Extensible** | Add custom shell commands |

---

## Getting Started

### Installation

```bash
# Core library
dotnet add package AgentSandbox.Core

# Extensions (Semantic Kernel, DI, Observability)
dotnet add package AgentSandbox.Extensions
```

### Basic Usage

```csharp
using AgentSandbox.Core;

var sandbox = new Sandbox();

// Execute commands
sandbox.Execute("mkdir -p /workspace/src");
sandbox.Execute("echo 'Hello' > /workspace/hello.txt");

var result = sandbox.Execute("cat /workspace/hello.txt");
Console.WriteLine(result.Stdout); // Hello
```

---

## Configuration

```csharp
var options = new SandboxOptions
{
    WorkingDirectory = "/workspace",
    MaxTotalSize = 1024 * 1024,      // 1MB
    MaxFileSize = 64 * 1024,          // 64KB
    MaxNodeCount = 5000,
    Environment = new() { ["HOME"] = "/home/agent" }
};

var sandbox = new Sandbox("agent-1", options);
```

---

## Shell Commands

### Built-in Commands

| Command | Description | Help |
|---------|-------------|------|
| `pwd` | Print working directory | `pwd -h` |
| `cd` | Change directory | `cd -h` |
| `ls` | List directory | `ls -h` |
| `cat` | Display file | `cat -h` |
| `mkdir` | Create directory | `mkdir -h` |
| `rm` | Remove files | `rm -h` |
| `cp` | Copy files | `cp -h` |
| `mv` | Move files | `mv -h` |
| `echo` | Print text | `echo -h` |
| `grep` | Search patterns | `grep -h` |
| `find` | Find files | `find -h` |
| `head` | First N lines | `head -h` |
| `tail` | Last N lines | `tail -h` |
| `wc` | Word count | `wc -h` |
| `touch` | Create file | `touch -h` |
| `env` | Environment vars | `env -h` |
| `export` | Set env var | `export -h` |
| `sh` | Run script | `sh -h` |
| `clear` | Clear screen | `clear -h` |
| `help` | List commands | - |

### Shell Extensions

Register extensions via `SandboxOptions.ShellExtensions`:

```csharp
var options = new SandboxOptions
{
    ShellExtensions = [
        new CurlCommand(),  // HTTP client
        new JqCommand(),    // JSON processing
        new GitCommand()    // Version control
    ]
};
```

---

## Agent Skills

Load skill packages following the [agentskills.io specification](https://agentskills.io/specification):

```csharp
var options = new SandboxOptions
{
    AgentSkills = new AgentSkillOptions
    {
        Skills = [
            AgentSkill.FromPath("C:/skills/python-dev"),
            AgentSkill.FromFiles(new Dictionary<string, string>
            {
                ["SKILL.md"] = """
                    ---
                    name: my-skill
                    description: Custom skill for agents
                    ---
                    # Instructions
                    Use this skill when...
                    """
            })
        ]
    }
};
```

Skills are loaded at `/.sandbox/skills/{name}/` and can be accessed via:
- `sandbox.GetLoadedSkills()` - List loaded skills
- `sandbox.Execute("cat /.sandbox/skills/my-skill/SKILL.md")` - Read skill files
- `sandbox.Execute("sh /.sandbox/skills/my-skill/scripts/run.sh")` - Run skill scripts

---

## File Importing

Import external files into the sandbox at initialization:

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

---

## Semantic Kernel Integration

### Create AI Functions

```csharp
using AgentSandbox.Extensions.SemanticKernel;

var sandbox = new Sandbox();
var executeFunction = KernelExtensions.CreateSandboxFunction(sandbox);
var skillFunction = KernelExtensions.CreateGetSkillFunction(sandbox);

// Register with kernel
kernel.Plugins.AddFromFunctions("Sandbox", [executeFunction, skillFunction]);
```

### With Microsoft.Extensions.AI

```csharp
var options = new ChatOptions
{
    Tools = [
        KernelExtensions.CreateSandboxFunction(sandbox),
        KernelExtensions.CreateGetSkillFunction(sandbox)
    ]
};
```

---

## Snapshots

```csharp
// Save state
var snapshot = sandbox.CreateSnapshot();

// Make changes
sandbox.Execute("rm -rf /workspace/*");

// Restore
sandbox.RestoreSnapshot(snapshot);
```

---

## Multi-Sandbox Management

```csharp
var manager = new SandboxManager();

// Create sandboxes
var sandbox1 = manager.Create("agent-1");
var sandbox2 = manager.Create("agent-2");

// Get or create (idempotent)
var sandbox = manager.GetOrCreate("agent-3");

// Cleanup inactive (default: 1 hour)
manager.CleanupInactive();

// Destroy
manager.Destroy("agent-1");
```

---

## Observability

### OpenTelemetry

```csharp
services.AddOpenTelemetry()
    .WithTracing(b => b.AddSandboxInstrumentation())
    .WithMetrics(b => b.AddSandboxInstrumentation());
```

### Application Insights

```csharp
sandbox.AddApplicationInsights(telemetryClient);
```

### Logging

```csharp
sandbox.AddLogging(logger);
```

---

## API Reference

REST API endpoints for remote sandbox management:

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/sandbox` | Create sandbox |
| GET | `/api/sandbox/{id}` | Get sandbox info |
| DELETE | `/api/sandbox/{id}` | Destroy sandbox |
| POST | `/api/sandbox/{id}/exec` | Execute command |
| GET | `/api/sandbox/{id}/fs` | Read file |
| PUT | `/api/sandbox/{id}/fs` | Write file |
| GET | `/api/sandbox/{id}/ls` | List directory |
| POST | `/api/sandbox/{id}/snapshot` | Create snapshot |
| POST | `/api/sandbox/{id}/restore` | Restore snapshot |
| GET | `/api/sandbox/{id}/stats` | Get statistics |

---

## Additional Resources

- [Filesystem Design](../FILESYSTEM_DESIGN.md)
- [Sandbox Design](../SANDBOX_DESIGN.md)
- [Shell Extensions](../SHELL_EXTENSIONS.md)
- [Agent Skills](../AGENT_SKILLS.md)
- [Observability](../OBSERVABILITY.md)
- [agentskills.io Specification](https://agentskills.io/specification)
