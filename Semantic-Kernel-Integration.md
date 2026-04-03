# Semantic Kernel Integration

[Back to Home](Home)

AgentSandbox exposes tool functions as `AIFunction` via `AgentSandbox.Extensions`, which can be used with Microsoft.Extensions.AI and Semantic Kernel-compatible tool-calling flows.

## Create sandbox functions

```csharp
using AgentSandbox.Core;
using AgentSandbox.Extensions;

var sandbox = new Sandbox();
var functions = sandbox.GetSandboxFunctions();

// Or retrieve individually
var bashFunction = sandbox.GetBashFunction();
var readFileFunction = sandbox.GetReadFileFunction();
var writeFileFunction = sandbox.GetWriteFileFunction();
var patchFunction = sandbox.GetApplyPatchFunction();
var skillFunction = sandbox.GetSkillFunction();
```

## Tool names and purpose

| API | Tool name | Purpose |
|---|---|---|
| `GetBashFunction()` | `bash_shell` | Execute shell commands |
| `GetReadFileFunction()` | `read_file` | Read files with optional line-range (`startLine` inclusive, `endLine` exclusive) |
| `GetWriteFileFunction()` | `write_file` | Write/create files |
| `GetApplyPatchFunction()` | `edit_file` | Apply unified diff patches |
| `GetSkillFunction()` | `get_skill` | Retrieve loaded skill instructions |

## Use with Microsoft.Extensions.AI

```csharp
using Microsoft.Extensions.AI;

var tools = sandbox.GetSandboxFunctions().ToList();

var response = await chatClient.CompleteAsync(
    messages: new[] { new ChatMessage(ChatRole.User, "Create a project and write README") },
    tools: tools);
```

## Semantic Kernel compatibility

`AIFunction` tools are designed to integrate cleanly with Semantic Kernel tool/function calling pipelines.

The function responses follow a structured payload shape:
- `success` (bool)
- `message` (string)
- `output` (string?, when applicable)

## Practical safety patterns

- Keep tool scope minimal for each agent/session.
- Gate or review high-risk commands before execution (for example destructive `rm` flows).
- Prefer `read_file` / `write_file` / `edit_file` for deterministic file modifications over shell-heavy editing.
