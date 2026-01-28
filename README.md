# Claude Code GitHub Issue Workflow

Custom slash commands and skills for Claude Code that streamline GitHub issue workflow - from searching issues to creating pull requests.

## Installation

This project provides two installation methods: **Skills** (recommended) and **Slash Commands** (legacy).

### Skills (Recommended)

Skills are the modern way to extend Claude Code. They support auto-invocation, forked execution, and better integration with Claude's context.

```bash
# Global installation (all projects)
cp -r skills/* ~/.claude/skills/

# Project-specific installation
cp -r skills/* .claude/skills/
```

### Slash Commands (Legacy)

> **Note**: Slash commands have been merged into the skills system as of Claude Code v2.1.3. While they still work, skills are recommended for new installations.

```bash
# Global installation (all projects)
cp -r commands ~/.claude/

# Project-specific installation
cp -r commands .claude/
```

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI installed
- [GitHub CLI (`gh`)](https://cli.github.com/) installed and authenticated

## Available Commands

### `/issue-search`

Search open issues from a GitHub repository.

```
/issue-search owner/repo
/issue-search owner/repo label:bug
/issue-search                      # uses current repo
```

**Skills feature**: Claude can auto-invoke this when you ask about finding issues in natural language.

### `/issue-read`

Read and analyze a specific GitHub issue in detail.

```
/issue-read 123
/issue-read https://github.com/owner/repo/issues/123
/issue-read owner/repo#123
```

**Skills feature**: Claude can auto-invoke this when you mention a specific issue number.

### `/issue-plan`

Create a detailed development plan for an issue, including technical analysis, implementation steps, and testing strategy.

```
/issue-plan 123
/issue-plan                        # uses issue from context
```

**Skills feature**: Runs in a forked Plan agent for isolated, focused analysis.

### `/issue-pr`

Generate a Pull Request description based on your current changes.

```
/issue-pr 123
/issue-pr                          # auto-detect from branch/commits
```

**Skills feature**: User-invocation only (no auto-invoke) to prevent accidental PR generation.

## Skills vs Commands

| Feature | Skills | Commands |
|---------|--------|----------|
| Auto-invocation by Claude | Yes | No |
| Forked agent execution | Yes | No |
| Argument hints in autocomplete | Yes | No |
| Natural language trigger | Yes | No |
| Direct `/command` invocation | Yes | Yes |

## Workflow Example

```
/issue-search owner/repo           # Find an issue to work on
/issue-read 42                     # Read issue details
/issue-plan 42                     # Create implementation plan
# ... implement the feature ...
/issue-pr 42                       # Generate PR description
```

Or with natural language (Skills only):

```
"Find issues with bug label in this repo"
"Analyze issue #42 in detail"
"Create a development plan for this issue"
```

## Project Structure

```
.
├── commands/                # Legacy slash commands
│   ├── issue-search.md
│   ├── issue-read.md
│   ├── issue-plan.md
│   └── issue-pr.md
└── skills/                  # Modern skills
    ├── issue-search/
    │   └── SKILL.md
    ├── issue-read/
    │   └── SKILL.md
    ├── issue-plan/
    │   └── SKILL.md
    └── issue-pr/
        └── SKILL.md
```

## License

MIT
