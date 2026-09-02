---
name: to-spec-gitlab
description: Turn the current conversation into a spec and publish it as a GitLab work item in the current project using the glab CLI. No interview, just synthesis of what you've already discussed.
disable-model-invocation: true
---

This skill takes the current conversation context and codebase understanding, produces a spec and file it in GitLab (you may know this document as a PRD). Do NOT interview the user; just synthesize what you already know.

## Process

1. Explore the repo to understand the current state of the codebase, if you haven't already. Use the project's domain glossary vocabulary throughout the PRD, and respect any ADRs in the area you're touching.

2. Sketch out the seams at which you're going to test the feature. Existing seams should be preferred to new ones. Use the highest seam possible. If new seams are needed, propose them at the highest point you can. The fewer seams across the codebase, the better - the ideal number is one.

Check with the user that these seams match their expectations.

3. Write the spec using the template below, then submitt the PRD as a GitLab work item in the current project using `glab`.

Before creating the work item, verify `glab` is authenticated and pointed at the intended GitLab project:

```sh
glab auth status
glab repo view
```

Create the work item in the `Backlog` status, not the default `To do` status. The `glab work-items create` command does not currently expose a status flag, so prefer the GraphQL `createIssue` mutation and pass the `Backlog` status ID explicitly.

```sh
PROJECT_PATH="$(glab repo view -F json | jq -r '.fullPath // .full_path // .path_with_namespace')"

BACKLOG_STATUS_ID="$(
  glab api graphql \
    -f query='
      query($fullPath: ID!, $name: IssueType) {
        workspace: namespace(fullPath: $fullPath) {
          workItemTypes(name: $name) {
            nodes {
              widgetDefinitions {
                type
                ... on WorkItemWidgetDefinitionStatus {
                  allowedStatuses {
                    id
                    name
                  }
                }
              }
            }
          }
        }
      }
    ' \
    -F fullPath="$PROJECT_PATH" \
    -F name=ISSUE |
    jq -r '
      .data.workspace.workItemTypes.nodes[0].widgetDefinitions[]
      | select(.type == "STATUS")
      | .allowedStatuses[]
      | select((.name | ascii_downcase) == "backlog")
      | .id
    '
)"

test -n "$BACKLOG_STATUS_ID"

glab api graphql \
  -f query='
    mutation($projectPath: ID!, $title: String!, $description: String!, $statusId: WorkItemsStatusesStatusID!) {
      createIssue(input: {
        projectPath: $projectPath,
        title: $title,
        description: $description,
        type: ISSUE,
        statusId: $statusId
      }) {
        issue {
          webUrl
        }
        errors
      }
    }
  ' \
  -F projectPath="$PROJECT_PATH" \
  -F title="<PRD title>" \
  -F description="$(cat /tmp/prd.md)" \
  -F statusId="$BACKLOG_STATUS_ID"
```

Pass `<group/project>` to `glab repo view` if the current directory is not the intended project, then set `PROJECT_PATH` to that full path before running the GraphQL calls. If the project does not expose a `Backlog` status, stop and tell the user instead of creating the PRD in `To do`.

<spec-template>

## Problem Statement

The problem that the user is facing, from the user's perspective.

## Solution

The solution to the problem, from the user's perspective.

## User Stories

A LONG, numbered list of user stories. Each user story should be in the format of:

1. As an <actor>, I want a <feature>, so that <benefit>

<user-story-example>
1. As a mobile bank customer, I want to see balance on my accounts, so that I can make better informed decisions about my spending
</user-story-example>

This list of user stories should be extremely extensive and cover all aspects of the feature.

## Implementation Decisions

A list of implementation decisions that were made. This can include:

- The modules that will be built/modified
- The interfaces of those modules that will be modified
- Technical clarifications from the developer
- Architectural decisions
- Schema changes
- API contracts
- Specific interactions

Do NOT include specific file paths or code snippets. They may end up being outdated very quickly.

Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it within the relevant decision and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.

## Testing Decisions

A list of testing decisions that were made. Include:

- A description of what makes a good test (only test external behavior, not implementation details)
- Which modules will be tested
- Prior art for the tests (i.e. similar types of tests in the codebase)

## Out of Scope

A description of the things that are out of scope for this spec.

## Further Notes

Any further notes about the feature.

</spec-template>
