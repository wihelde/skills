---
name: to-issues-todoist
description: Break a plan, spec, or PRD into independently-grabbable issues todoist-issues using tracer-bullet vertical slices. Use when user wants to convert a plan into issues, create implementation tickets, or break down work into issues.
---

# To Issues

Break a plan into independently-grabbable Todoist-issues using vertical slices (tracer bullets).

To work with Todoist you should use the `Todoist API` skill.

## Process

### 1. Gather context

Work from whatever is already in the conversation context. If the user passes an issue reference (issue number, URL, or path) as an argument, fetch it from the issue tracker and read its full body and comments.

### 2. Explore the codebase (optional)

If you have not already explored the codebase, do so to understand the current state of the code. Issue titles and descriptions should use the project's domain glossary vocabulary, and respect ADRs in the area you're touching.

### 3. Draft vertical slices

Break the plan into **tracer bullet** issues. Each issue is a thin vertical slice that cuts through ALL integration layers end-to-end, NOT a horizontal slice of one layer.

Slices may be 'HITL' or 'AFK'. HITL slices require human interaction, such as an architectural decision or a design review. AFK slices can be implemented and merged without human interaction. Prefer AFK over HITL where possible.

<vertical-slice-rules>
- Each slice delivers a narrow but COMPLETE path through every layer (schema, API, UI, tests)
- A completed slice is demoable or verifiable on its own
- Prefer many thin slices over few thick ones
</vertical-slice-rules>

### 4. Quiz the user

Present the proposed breakdown as a numbered list. For each slice, show:

- **Title**: short descriptive name
- **Type**: HITL / AFK
- **Blocked by**: which other slices (if any) must complete first
- **User stories covered**: which user stories this addresses (if the source material has them)

Ask the user:

- Does the granularity feel right? (too coarse / too fine)
- Are the dependency relationships correct?
- Should any slices be merged or split further?
- Are the correct slices marked as HITL and AFK?

Iterate until the user approves the breakdown.

### 5. Create the Todoist tasks

For each approved slice, create a Todoist task with:
- the slice title as the task title
- the full issue-template content as the task description
- the label `agent-task`
- the correct Todoist project

Do not use `td add` if you need structured task details.
Use `td task add --content ... --description ... --project ... --labels ...`.

Every created task must include a non-empty description based on the template below.

Publish issues in dependency order (blockers at the top) so you can reference real issue identifiers in the task description.

<todoist-task-template>
Parent PRD:
<PRD filename or path>

What to build:
...

Acceptance criteria:
- [ ] ...
- [ ] ...
- [ ] ...

Blocked by:
None
oder
- <task title>

User stories addressed:
- User story X
- User story Y
</todoist-task-template>
