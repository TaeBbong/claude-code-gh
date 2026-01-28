---
name: issue-search
description: Search open issues from a GitHub repository. Use when user wants to find issues, explore bugs, or list open tickets.
argument-hint: [owner/repo] [label:filter]
allowed-tools:
  - "Bash(gh *)"
  - "Bash(git remote*)"
---

# Issue Search

Search open issues from a GitHub repository.

## Response Language

Always respond in the user's language. Detect the language from the conversation context and use it for all explanations, summaries, and guidance.

## Arguments

$ARGUMENTS - Repository name (owner/repo), repository URL, or label filter

## Instructions

1. Parse the arguments to identify:
   - Repository: `owner/repo` format or GitHub URL
   - Optional label filter (if provided with `label:` prefix or as additional argument)

2. If no repository is provided, check if the current directory is a git repository and extract the remote origin.

3. Use `gh` CLI to search issues:

   ```
   gh issue list --repo <owner/repo> --state open [--label <label>] --limit 20
   ```

4. For each issue found, provide:
   - **Issue number** (e.g., #123)
   - **URL** (clickable link)
   - **Title**
   - **Labels** (if any)
   - **Brief summary** (first 1-2 sentences of the body, or generate from title if body is empty)

5. Present the results in a clean, scannable table or list format.

## Example Usage

- `/issue-search microsoft/vscode`
- `/issue-search https://github.com/facebook/react`
- `/issue-search owner/repo label:bug`
- `/issue-search label:enhancement` (uses current repo)

## Output Format

| #           | Title       | Labels               | Summary              |
| ----------- | ----------- | -------------------- | -------------------- |
| [#123](url) | Issue title | `bug`, `help wanted` | Brief description... |

After displaying results, remind the user they can use `/issue-read <number>` to read a specific issue in detail.
