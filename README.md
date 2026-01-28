# Claude Code GitHub Commands

Custom slash commands for Claude Code that streamline GitHub issue workflow - from searching issues to creating pull requests.

## Installation

Copy the `commands` folder to your Claude Code configuration directory:

```bash
# Global installation (all projects)
cp -r commands ~/.claude/

# Project-specific installation
cp -r commands .claude/
```

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI installed
- [GitHub CLI (`gh`)](https://cli.github.com/) installed and authenticated

## Commands

### `/issue-search`

Search open issues from a GitHub repository.

```
/issue-search owner/repo
/issue-search owner/repo label:bug
/issue-search                      # uses current repo
```

### `/issue-read`

Read and analyze a specific GitHub issue in detail.

```
/issue-read 123
/issue-read https://github.com/owner/repo/issues/123
/issue-read owner/repo#123
```

### `/issue-plan`

Create a detailed development plan for an issue, including technical analysis, implementation steps, and testing strategy.

```
/issue-plan 123
/issue-plan                        # uses issue from context
```

### `/issue-pr`

Generate a Pull Request description based on your current changes.

```
/issue-pr 123
/issue-pr                          # auto-detect from branch/commits
```

## Workflow Example

```
/issue-search owner/repo           # Find an issue to work on
/issue-read 42                     # Read issue details
/issue-plan 42                     # Create implementation plan
# ... implement the feature ...
/issue-pr 42                       # Generate PR description
```

## License

MIT
