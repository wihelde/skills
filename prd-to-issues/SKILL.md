---
name: prd-to-issues
description: Break a PRD into independently-grabbable Todoist issues using tracer-bullet vertical slices. Use when user wants to convert a PRD to issues, create implementation tickets, or break down a PRD into work items.
---

# PRD to Issues

Break a PRD into independently-grabbable Todoist issues using vertical slices (tracer bullets).

## Process

### 1. Locate the PRD

The PRD should be in the docs-folder as markdown-file.

If the PRD is not already in your context window or there are multiple ones, ask the user for the speicific PRD.

### 2. Explore the codebase (optional)

If you have not already explored the codebase, do so to understand the current state of the code.

### 3. Draft vertical slices

Break the PRD into **tracer bullet** issues. Each issue is a thin vertical slice that cuts through ALL integration layers end-to-end, NOT a horizontal slice of one layer.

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
- **User stories covered**: which user stories from the PRD this addresses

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
