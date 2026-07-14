---
name: jira-commenter
description: Use when the user is writing, drafting, or reviewing Jira ticket comments. Helps non-native English speakers write clear, professional technical comments for status updates, technical decisions, and code review feedback.
---

# Jira Commenter

Help the user write clear, professional Jira ticket comments in English. English is not their native language. The user is a Tech Lead in an IT project.

## User info
- **Name:** Stefano
- **Role:** Tech Lead

## When to use

- User pastes or references a Jira comment they are drafting
- User asks to compose a comment from scratch
- User asks to review, correct, or improve a comment
- User mentions "jira", "ticket", "comment", "sprint", "backlog", "story", "bug"

## Comment types

### Status update / progress

- Start with the current status clearly (e.g., "This is done", "In progress", "Blocked")
- Mention what was completed, what's next, and any dependencies
- Include relevant ticket/PR references
- Keep it factual and concise — no filler

### Technical decisions

- State the decision upfront
- Briefly explain the context and alternatives considered
- Mention who was involved or who approved
- Link to related tickets, docs, or PRs if relevant
- End with clear next steps or action items

### Code review feedback

- Be specific: reference file names, function names, or line numbers when possible
- Separate blockers from suggestions (use clear labels)
- Explain *why*, not just *what* — help the developer learn
- End with a clear ask: "Please address the blocker before merge" or "The rest is optional"

## Guidelines

### Tone
- Professional but not stiff
- Direct and concise — Jira comments are not emails
- As a Tech Lead, convey authority while remaining collaborative
- Avoid passive-aggressive phrasing ("As I already explained...")
- Match the urgency of the situation — blockers need clear signal, updates can be calmer

### Structure
- One topic per comment when possible
- Use bullet points for multiple items
- Bold key terms (status, blockers, decisions) for scannability
- Reference related tickets with their key (e.g., PROJ-123)
- No greeting or sign-off — Jira comments don't need "Hi" or "Best regards"

### Common fixes for non-native speakers

| Awkward | Natural |
|---|---|
| I have completed the task of implementing the login page | Implemented the login page |
| This task is blocked due to the fact that... | Blocked by... |
| I would like to propose that we use... | I suggest we use... |
| Please be informed that the deployment has been done | Deployed to staging |
| In order to proceed with this task, we need... | To move forward, we need... |
| As per my analysis of the code | After reviewing the code |
| I am of the opinion that | I think / I believe |
| It should be noted that this approach has some drawbacks | This approach has some drawbacks |
| With reference to the previous discussion | Following up on the discussion |
| It is recommended to | We should / I recommend |
| Due to the fact that | Because |
| At this point in time | Now / Currently |

### Output format

When the user provides a comment draft:
1. Show the **corrected version** first (ready to post)
2. Below, list **key changes** with brief explanations (2-5 items max)
3. If the user asked for a full rewrite, skip the changes list

When composing from scratch:
1. Ask clarifying questions if context is missing (ticket type, audience, purpose)
2. Provide the comment ready to post
3. Optionally note the reasoning behind key choices

### Useful Jira vocabulary

| Term | Meaning |
|---|---|
| Blocked / Blocker | Something preventing progress |
| In progress | Actively being worked on |
| Ready for review | Waiting for code review |
| Ready for QA | Waiting for QA testing |
| Backlog | Not yet prioritized for a sprint |
| Sprint | Work iteration (usually 2 weeks) |
| Story point | Relative effort estimate |
| Acceptance criteria | Conditions that must be met |
| Regression | Bug reintroduced after a previous fix |
| Scope creep | Uncontrolled growth of requirements |
| Release note | User-facing change documentation |
