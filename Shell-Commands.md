# Shell Commands

[Back to Home](Home)

AgentSandbox provides a focused Unix-like command surface optimized for agent workflows. Use `help` to list commands, and `-h` with most commands for usage details.

## Built-in Commands

| Command | Description | Example |
|---------|-------------|---------|
| `pwd` | Print working directory | `pwd` |
| `cd` | Change directory | `cd /workspace/src` |
| `ls` | List directory contents | `ls -la /workspace` |
| `cat` | Display file contents | `cat appsettings.json` |
| `head` | Display first lines of file | `head -n 20 Program.cs` |
| `tail` | Display last lines of file | `tail -n 20 Program.cs` |
| `wc` | Count lines/words/bytes | `wc README.md` |
| `mkdir` | Create directories | `mkdir -p /workspace/src/api` |
| `touch` | Create empty file | `touch /workspace/src/new.txt` |
| `cp` | Copy files/directories | `cp src.txt backup.txt` |
| `mv` | Move/rename files/directories | `mv old.txt new.txt` |
| `rm` | Remove files/directories | `rm -rf /workspace/tmp` |
| `echo` | Print text | `echo "hello"` |
| `grep` | Search text patterns | `grep -rn "Sandbox" /workspace` |
| `find` | Find files by pattern | `find /workspace -name "*.cs"` |
| `which` | Locate a command | `which grep` |
| `date` | Print date/time | `date "+%Y-%m-%d"` |
| `env` | Show environment variables | `env` |
| `export` | Set environment variable | `export KEY=value` |
| `clear` | Clear console output | `clear` |
| `sh` | Execute shell script | `sh build.sh arg1 arg2` |
| `help` | Show available commands | `help` |

## Shell Features and Limits

| Feature | Supported | Notes |
|---------|-----------|-------|
| Output redirection (`>`, `>>`) | Yes | Supports overwrite and append |
| Environment variables | Yes | `$VAR`, `$HOME`, `$PWD` |
| Glob patterns | Yes | `*.txt`, `src/**/*.cs` |
| Script execution | Yes | `sh script.sh` or `./script.sh` |
| Command sequencing (`;`, `&&`) | Yes | Left-to-right; `&&` short-circuits on failure |
| Pipelines (`\|`) | No | Use file arguments instead |
| Fallback chaining (`\|\|`) | No | Returns explicit unsupported error |
| Input redirection (`<`, `<<`) | No | Pass files as command arguments |
| Background jobs (`&`) | No | Returns explicit unsupported error |
| Command substitution | No | `` `cmd` `` and `$(cmd)` are unsupported |
| Multi-line interactive commands | No | Use a `.sh` script with `sh` |

## Multi-file Failure Policy

Multi-target command behavior is standardized for deterministic error handling:

| Command group | Commands | Failure strategy | Partial stdout on error | Side effects before failure |
|---|---|---|---|---|
| Read-oriented | `cat`, `head`, `tail`, `wc`, `grep`, `ls` | Fail fast on first failing input | Preserved for already-processed inputs | N/A |
| Mutating copy/move | `cp`, `mv` | Fail fast on first failing input | None | Preserved (no rollback) |
| Mutating delete | `rm` | Fail fast by default; `-f` continues missing paths | None | Preserved (already-applied deletions remain) |

## Script Behavior (`sh`)

- Supports positional params (`$1`..`$9`), `$@`, `$*`, and `$#`
- Skips comments and shebang lines
- Stops on first error (similar to `set -e`)

## Shell Extensions

You can register additional commands through `SandboxOptions.ShellExtensions`:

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
