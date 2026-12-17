---
name: setherion-ship
description: Ship Jira tickets with Setherion through the Setherion Ship MCP server (the Forge app "Setherion AI Architect"). Use when someone asks to build a Jira ticket into their app, check a ticket's build, publish it, link a Jira space to a Setherion app, or break a ticket into sub-tasks.
license: MIT
---

# Setherion Ship

The Setherion AI Architect Forge app exposes seven tools through Atlassian's MCP server. They turn a Jira ticket into a live change in a Setherion app: read the ticket and its context, build it, publish it, and move the ticket to Done. They also plan a ticket into sub-tasks.

## Connect

Endpoint: `https://mcp.atlassian.com/forge/41ecbd2f-8073-4523-bef9-3b8ea88f9168`

- Claude Code: `claude mcp add --transport http setherion-ship https://mcp.atlassian.com/forge/41ecbd2f-8073-4523-bef9-3b8ea88f9168`, then `/mcp` and Authenticate with your Atlassian account.
- The app must be installed on your Jira site, and a site admin must turn on "Expose tools to MCP-compatible apps" for it (Atlassian Administration, Connected apps, the app, Tools).

## Tools

| Tool | What it does | Changes anything? |
|---|---|---|
| `get-build-status` | Where the ticket's latest build is: not built, building, built (with the files changed), failed, publishing or live (with its link), and the possible next steps. | No |
| `list-setherion-apps` | The apps on the connected Setherion account, with live links, and which app the ticket's Jira space builds into. | No |
| `plan-ticket` | A plan for the ticket: overview, sub-tasks with story points, acceptance criteria and risks. | No |
| `link-setherion-app` | Links the ticket's Jira space to one Setherion app (`app` = the name `list-setherion-apps` shows). | Yes |
| `build-ticket` | Starts a build: Setherion changes the app's code from the ticket's summary, description, parent, linked tickets and latest comments. Uses Setherion credits; takes a few minutes. | Yes |
| `publish-build` | Publishes the finished build, posts the live link on the ticket and moves it to Done (`moveToDone: false` to keep its status). | Yes, live site |
| `create-plan-subtasks` | Creates the plan's sub-tasks in Jira, skipping any that already exist. | Yes |

## Rules

1. **Always pass `issueKey`** (for example `SAL-1`). Outside Jira there is no "open ticket" to fall back on.
2. **Start with `get-build-status`.** It says what is possible next; follow it instead of guessing.
3. **Ask before every tool that changes something.** Say what it will do in one sentence and wait for a yes:
   - `build-ticket` spends credits and edits the app's code;
   - `publish-build` puts the change on the live site and moves the ticket to Done;
   - `create-plan-subtasks` creates Jira issues; show the plan from `plan-ticket` first.
4. **Builds take minutes.** After `build-ticket`, tell the person it is running and check again with `get-build-status` when they ask; do not loop on it.
5. **If no app is linked**, call `list-setherion-apps`, let the person choose, then `link-setherion-app`.
6. **Report what the tools say**, including refusals (no credits, daily build limit, an app the installation does not allow). Do not retry a refusal.

## Example

> **User:** What's the status of SAL-1, and can you ship it?
>
> 1. `get-build-status { issueKey: "SAL-1" }` → built, 5 files changed, not live yet.
> 2. "SAL-1 is built (5 files changed) but not live. Publishing puts it on the live site and moves SAL-1 to Done. Publish now?"
> 3. After "yes": `publish-build { issueKey: "SAL-1" }` → live, with the link; tell the person.
