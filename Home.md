# AgentSandbox Wiki

Welcome to the AgentSandbox documentation. This wiki provides guides for using and extending AgentSandbox.

## Overview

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

## Current Implementation Highlights

- **4 core agent APIs**: `Execute`, `ReadFileLines`, `WriteFile`, `ApplyPatch`
- **Single-owner sandbox model** with controlled multi-thread access at integration boundaries
- **Optional isolated parallel execution** via `SandboxOptions.EnableIsolatedParallelCommandExecution`
- **Snapshot-based state transition** (`CreateSnapshot` / `RestoreSnapshot`) and manager-level persistence support
- **Capabilities + skills** model for extensibility (`ISandboxCapability`, skills discovery/import)
- **Metadata + observability** with telemetry hooks and a centralized operation journal behind history/stats projections

## Documentation Scope

This wiki is organized by topic and is being actively restructured from a previous single-page format. Some details may lag behind the latest code; treat the repository docs and tests as source of truth when in doubt.

## Wiki Pages

- [Getting Started](Getting-Started)
- [Configuration](Configuration)
- [Capability Extensions](Capability-Extensions)
- [Shell Commands](Shell-Commands)
- [Agent Skills](Agent-Skills)
- [File Importing](File-Importing)
- [Core File APIs](Core-File-APIs)
- [Semantic Kernel Integration](Semantic-Kernel-Integration)
- [Snapshots](Snapshots)
- [Multi-Sandbox Management](Multi-Sandbox-Management)
- [Observability](Observability)
- [API Reference](API-Reference)
