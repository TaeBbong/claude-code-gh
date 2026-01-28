---
name: issue-read
description: Read and analyze a specific GitHub issue in detail. Use when user wants to understand an issue, see its comments, or get insights about it.
argument-hint: <issue-number>
allowed-tools:
  - "Bash(gh *)"
  - "Bash(git remote*)"
---

# Issue Read

Read and analyze a specific GitHub issue in detail.

## Response Language

Always respond in the user's language. Detect the language from the conversation context and use it for all explanations, summaries, and guidance. The original issue content should be preserved as-is.

## Arguments

$ARGUMENTS - Issue number, issue URL, or reference from previous search

## Instructions

1. Parse the arguments to identify the issue:
   - Issue number only (e.g., `123` or `#123`) - use repository from conversation context or current git remote
   - Full URL (e.g., `https://github.com/owner/repo/issues/123`)
   - Repository + number (e.g., `owner/repo#123`)

2. Fetch the issue details using `gh` CLI:

   ```
   gh issue view <number> --repo <owner/repo> --json number,title,body,labels,author,createdAt,comments,state
   ```

3. Present the issue with:
   - **Title and number**
   - **Author and creation date**
   - **Labels**
   - **Full body content** (properly formatted markdown)
   - **Comments summary** (if any, show count and key discussion points)

4. Provide **insights and analysis**:
   - What type of issue is this? (bug, feature request, question, etc.)
   - What is the core problem or request?
   - Are there any reproduction steps or requirements mentioned?
   - What technical areas might this touch?
   - Any blockers or dependencies mentioned?

5. If the conversation has context about the local codebase, suggest which files or areas might be relevant.

## Example Usage

- `/issue-read 123`
- `/issue-read #456`
- `/issue-read https://github.com/owner/repo/issues/789`
- `/issue-read owner/repo#123`

## Output Format

```
## Issue #123: [Title]

**Author:** @username | **Created:** 2024-01-15 | **Labels:** `bug`, `priority:high`

---

[Full issue body in markdown]

---

### Comments (3)
- @user1: Summary of comment...
- @user2: Summary of comment...

---

## Insights

- **Type:** Bug report
- **Core Problem:** [Brief description]
- **Affected Areas:** [Technical components]
- **Key Requirements:** [What needs to be done]
```

After analysis, suggest the user can use `/issue-plan` to create a development plan for this issue.
