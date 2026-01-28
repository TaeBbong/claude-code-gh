---
name: issue-plan
description: Create a detailed development plan for a GitHub issue. Use when user wants to plan implementation, understand scope, or break down an issue into tasks.
argument-hint: [issue-number]
context: fork
agent: Plan
allowed-tools:
  - "Bash(gh *)"
---

# Issue Plan

Create a detailed development plan for a GitHub issue.

## Response Language

Always respond in the user's language. Detect the language from the conversation context and use it for all explanations, plans, and analysis.

## Arguments

$ARGUMENTS - Issue number, URL, or empty (uses issue from conversation context)

## Instructions

1. Identify the target issue:
   - If arguments provided, fetch the issue details
   - If no arguments, use the issue from the current conversation context
   - If no context available, ask the user to specify an issue

2. Fetch issue details if needed:

   ```
   gh issue view <number> --repo <owner/repo> --json number,title,body,labels,comments
   ```

3. Analyze the current codebase:
   - Explore the project structure to understand the architecture
   - Identify files and modules that are likely relevant to this issue
   - Check for existing patterns, conventions, and related code

4. Create a comprehensive development plan:

   ### Understanding
   - Summarize what needs to be done
   - Identify acceptance criteria from the issue

   ### Technical Analysis
   - List affected files/modules
   - Identify dependencies and potential side effects
   - Note any breaking changes or migrations needed

   ### Implementation Steps
   - Break down into specific, actionable tasks
   - Order tasks by dependency (what must be done first)
   - Estimate complexity for each step (simple/moderate/complex)

   ### Testing Strategy
   - What tests need to be added or modified?
   - Manual testing scenarios
   - Edge cases to consider

   ### Risks and Considerations
   - Potential blockers
   - Questions that need clarification
   - Alternative approaches if applicable

5. Use TodoWrite to create a trackable task list for implementation.

## Example Usage

- `/issue-plan` (uses issue from context)
- `/issue-plan 123`
- `/issue-plan https://github.com/owner/repo/issues/456`

## Output Format

```
# Development Plan: Issue #123 - [Title]

## Summary
[1-2 sentence summary of what needs to be implemented]

## Affected Areas
- `src/components/Feature.tsx` - Main component to modify
- `src/utils/helpers.ts` - Utility functions needed
- `tests/Feature.test.ts` - Tests to update

## Implementation Steps

### Phase 1: Setup
- [ ] Task 1 (simple)
- [ ] Task 2 (moderate)

### Phase 2: Core Implementation
- [ ] Task 3 (complex)
- [ ] Task 4 (moderate)

### Phase 3: Testing & Polish
- [ ] Task 5 (simple)
- [ ] Task 6 (simple)

## Testing Plan
- Unit tests for [specific functions]
- Integration tests for [specific flows]
- Manual testing: [scenarios]

## Open Questions
- [Any clarifications needed from the issue author]

## Notes
- [Any additional context or warnings]
```

After presenting the plan, ask if the user wants to proceed with implementation.
