# Agent Skills

[Back to Home](Home)

AgentSandbox supports [agentskills.io](https://agentskills.io/specification)-style skills discovered from the sandbox filesystem.

## How skill loading works

1. Import skill files into the sandbox using `SandboxOptions.Imports`.
2. Configure discovery root with `SandboxOptions.AgentSkills.BasePath`.
3. During sandbox initialization, each subdirectory under `BasePath` that contains `SKILL.md` is loaded as a skill.
4. Access discovered skills with `sandbox.GetSkills()`.

## Skill package layout

```
/skills/my-skill/
  SKILL.md
  scripts/setup.sh
  references/context.md
```

`SKILL.md` must include YAML frontmatter with required `name` and `description` fields.

## Recommended setup

```csharp
var options = new SandboxOptions
{
    Imports = [
        // Import from host filesystem
        new FileImportOptions
        {
            Path = "/skills/python-dev",
            Source = new FileSystemSource("C:/skills/python-dev")
        },

        // Or construct a skill in memory
        new FileImportOptions
        {
            Path = "/skills/custom",
            Source = new InMemorySource()
                .AddFile("SKILL.md", """
                    ---
                    name: my-skill
                    description: Custom skill for agents
                    ---
                    # Instructions
                    Use this skill when...
                    """)
                .AddFile("scripts/run.sh", "#!/bin/bash\necho 'running'")
        }
    ],
    AgentSkills = new AgentSkillOptions
    {
        BasePath = "/skills"
    }
};

var sandbox = new Sandbox(options: options);

var skills = sandbox.GetSkills();
var promptBlock = sandbox.GetSkillsDescription();
```

## Runtime behavior notes

- `GetSkills()` returns a snapshot of the most recent discovery pass.
- If `AgentSkills.BasePath` is missing/inaccessible, discovery returns empty and clears stale cache entries.
- Invalid skill metadata (missing or malformed frontmatter) throws `InvalidSkillException` during load.
- You can execute imported skill scripts via shell, for example:
  - `sandbox.Execute("sh /skills/python-dev/scripts/setup.sh")`

## Troubleshooting

- **No skills returned:** verify files are imported under `AgentSkills.BasePath` and each skill folder contains `SKILL.md`.
- **Metadata parse failures:** ensure `SKILL.md` frontmatter includes both `name:` and `description:`.
- **Wrong base path:** if using default settings, skills should live under `/.sandbox/skills`.
