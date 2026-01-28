---
name: issue-pr
description: Generate a Pull Request description for the current work. Use when user has completed changes and wants to create a PR.
argument-hint: [issue-number]
disable-model-invocation: true
allowed-tools:
  - "Bash(gh *)"
  - "Bash(git diff*)"
  - "Bash(git status*)"
  - "Bash(git log*)"
---

# Issue PR

Generate a Pull Request description for the current work.

## Response Language

Respond in the user's language for all explanations, summaries, and guidance. However, the **PR description content itself must be written in English** since PRs are typically reviewed by international contributors.

## Arguments

$ARGUMENTS - Issue number to reference, or empty (uses context)

## Instructions

1. Gather information about the changes:
   - Run `git diff --staged` and `git diff` to see all changes
   - Run `git status` to see modified/added/deleted files
   - Run `git log origin/main..HEAD` (or appropriate base branch) to see commits

2. Identify the related issue:
   - From arguments if provided
   - From conversation context
   - From commit messages (look for #123 patterns)
   - From branch name (e.g., `feature/123-add-feature`)

3. Analyze the changes:
   - What files were modified and why?
   - What is the main purpose of these changes?
   - Are there any breaking changes?
   - What testing was done?

4. Generate a PR description in English with the following structure:

   ```markdown
   ## Summary

   [Brief description of what this PR does]

   ## Related Issue

   Closes #[issue-number]

   <!-- or -->

   Related to #[issue-number]

   ## Changes

   - [Bullet point list of main changes]
   - [Be specific about what was added/modified/removed]

   ## Type of Change

   - [ ] Bug fix (non-breaking change that fixes an issue)
   - [ ] New feature (non-breaking change that adds functionality)
   - [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
   - [ ] Documentation update
   - [ ] Refactoring (no functional changes)

   ## Testing

   - [ ] Unit tests added/updated
   - [ ] Manual testing performed
   - [Describe how the changes were tested]

   ## Screenshots (if applicable)

   [Add screenshots for UI changes]

   ## Checklist

   - [ ] My code follows the project's style guidelines
   - [ ] I have performed a self-review of my code
   - [ ] I have commented my code where necessary
   - [ ] I have updated the documentation accordingly
   - [ ] My changes generate no new warnings
   - [ ] New and existing tests pass locally
   ```

5. Present the PR description in a code block so the user can easily copy it.

6. Provide the description in a format ready for clipboard copy.

## Example Usage

- `/issue-pr` (auto-detect from context/branch)
- `/issue-pr 123`
- `/issue-pr #456`

## Output Format

First show a summary of detected changes, then present the full PR template:

```
## Detected Changes

- Modified: 3 files
- Added: 1 file
- Deleted: 0 files
- Related Issue: #123 (from branch name)

---

## PR Description (copy below)
```

Then output the markdown PR template in a fenced code block.

After presenting, remind the user they can:

- Copy the content and create a PR manually
- Or use `gh pr create` with the generated content
