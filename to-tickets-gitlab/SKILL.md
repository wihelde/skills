---
name: to-tickets-gitlab
description: Break a plan, spec, or the current conversation into a set of independently-grabbable GitLab work items, each declaring its blocking edges, published to the configured tracker (edges as text in a local file, or native blocking links on a real tracker).
disable-model-invocation: true
---

# To tickets

Break a plan, spec, or conversation into a set of **tickets**: tracer-bullet vertical slices and the `tdd`-skill if available, each declaring the tickets that **block** it.

## Process

### 1. Locate the spec

Ask the user for the spec GitLab work item ID, issue ID, or URL.

If the spec is not already in your context window, fetch it with `glab`. Prefer work item commands when available:

```sh
glab auth status
glab repo view
glab work-items view <id>
```

If the installed `glab` version does not support `work-items view`, use the closest issue equivalent:

```sh
glab issue view <iid> --comments
```

Use `--repo <group/project>` if the current directory is not the intended GitLab project.


### 2. Explore the codebase (optional)

If you have not already explored the codebase, do so to understand the current state of the code. Ticket titles and descriptions should use the project's domain glossary vocabulary, and respect ADRs in the area you're touching.

Look for opportunities to prefactor the code to make the implementation easier. "Make the change easy, then make the easy change."

### 3. Draft vertical slices

Break the plan into **tracer bullet** issues. Each issue is a thin vertical slice that cuts through ALL integration layers end-to-end, NOT a horizontal slice of one layer.

<vertical-slice-rules>
- Each slice cuts a narrow but COMPLETE path through every layer (schema, API, UI, tests): vertical, NOT a horizontal slice of one layer
- A completed slice is demoable or verifiable on its own
- Each slice is sized to fit in a single fresh context window
- Any prefactoring should be done first
</vertical-slice-rules>

Slices may be 'HITL' or 'AFK'. HITL slices require human interaction, such as an architectural decision or a design review. AFK slices can be implemented and merged without human interaction. Prefer AFK over HITL where possible.

Give each ticket its **blocking edges**: the other tickets that must complete before it can start. A ticket with no blockers can start immediately.

**Wide refactors are the exception to vertical slicing.** A **wide refactor** is one mechanical change (rename a column, retype a shared symbol) whose **blast radius** fans across the whole codebase, so a single edit breaks thousands of call sites at once and no vertical slice can land green. Don't force it into a tracer bullet; sequence it as **expand–contract**. First expand: add the new form beside the old so nothing breaks. Then migrate the call sites over in batches sized by blast radius (per package, per directory), each batch its own ticket blocked by the expand, keeping CI green batch to batch because the old form still exists. Finally contract: delete the old form once no caller remains, in a ticket blocked by every migrate batch. When even the batches can't stay green alone, keep the sequence but let them share an integration branch that all block a final integrate-and-verify ticket; green is promised only there.

### 4. Quiz the user

Present the proposed breakdown as a numbered list. For each slice, show:

- **Title**: short descriptive name
- **Type**: HITL / AFK
- **Blocked by**: which other slices (if any) must complete first
- **User stories covered**: which user stories this addresses (if the source material has them)
- **What it delivers**: the end-to-end behaviour this ticket makes work

Ask the user:

- Does the granularity feel right? (too coarse / too fine)
- Are the dependency relationships correct?
- Are the blocking edges correct: does each ticket only depend on tickets that genuinely gate it?
- Should any slices be merged or split further?
- Are the correct slices marked as HITL and AFK?

Iterate until the user approves the breakdown.

### 5. Create the GitLab work items

Publish one issue per ticket in dependency order (blockers first) so each ticket's blocking edges can reference real identifiers. Use the platform's native blocking / sub-issue relationship where it has one; otherwise set each ticket's "Blocked by" to the blocking issues. Apply the `agent-task` triage label unless instructed otherwise; the tickets are agent-grabbable by construction.

Before creating work items, verify `glab` is authenticated and pointed at the intended GitLab project:

```sh
glab auth status
glab repo view
```

Prefer `glab work-items create` when available:

```sh
glab work-items create --type issue --title "<slice title>" --description "$(cat /tmp/slice.md)" --label agent-task
```

Use `--repo <group/project>` if the current directory is not the intended project. If the installed `glab` version does not support `work-items create`, use `glab issue create --title "<slice title>" --description "$(cat /tmp/slice.md)" --label agent-task --yes` as the closest current-project work item equivalent, and tell the user that their `glab` version lacks the experimental work item create command.

Create work items in dependency order (blockers first) so you can reference real work item or issue numbers in the "Blocked by" field.

If GitLab supports setting a parent relationship for the project, link each created work item to the spec parent. If no supported `glab` command is available, keep the explicit "Parent spec" section in the body and do not block creation on parent-link automation.

<issue-template>
# Parent

A reference to the parent issue (if the source was an existing issue, otherwise omit this section).

#<spec-work-item-or-issue-number>

## What to build

The end-to-end behaviour this ticket makes work, from the user's perspective, not layer-by-layer implementation.

## Acceptance criteria

- [ ] Criterion 1
- [ ] Criterion 2
- [ ] Criterion 3

## Blocked by

- A reference, e.g Blocked by #<work-item-or-issue-number>, to each blocking ticket, or "None (can start immediately)".

Or "None - can start immediately" if no blockers.

## User stories addressed

Reference by number from the parent spec:

- User story 3
- User story 7

</issue-template>

Do NOT close or otherwise modify the parent spec work item. Only add an `in-progress` label when you created all the tasks.

In either form, avoid specific file paths or code snippets: they go stale fast. Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.