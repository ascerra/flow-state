# Jira Ticket Creation

Create Jira tickets with smart defaults without leaving your editor.

## Install

```bash
mkdir -p .cursor/skills
cp -r jira-ticket-creation .cursor/skills/
```

## Setup

```bash
# Add to ~/.bashrc or ~/.zshrc
export JIRA_API_TOKEN="your-token"
export JIRA_URL="https://your-instance.atlassian.net"  # your Jira base URL
```

To create a Jira API token, see [Atlassian's guide](https://support.atlassian.com/atlassian-account/docs/manage-api-tokens-for-your-atlassian-account/).

## Triggers

| Say this | What happens |
|----------|--------------|
| "create ticket" | Shows proposal with auto-detected type |
| "new ticket for [description]" | Same as above |
| "create a spike/bug/task" | Auto-selects issue type |
| "create tickets from meeting notes" | Batch creation |

## What It Does

```
You: "create ticket for researching MCP options"
         ↓
🎫 Ticket Proposal

Project: PROJ
Type: 🔍 Spike (detected from "researching")
Component: AI

Summary: Research MCP options

Description:
> h3. Questions to Answer
> # How can MCP servers connect to the API?
>
> h3. Success Criteria
> * [ ] Questions answered with findings

Type "yes" to create.
         ↓
You: "yes"
         ↓
✅ Created: PROJ-456
```

## Auto-Detection

The AI analyzes your input and automatically determines:

**Issue Types:**

| Keywords | Type |
|----------|------|
| research, investigate, explore | 🔍 Spike |
| bug, broken, fix, error | 🐛 Bug |
| as a user, feature, capability | 📖 Story |
| todo, implement, update | ✅ Task |

**Components:**

| Keywords | Component |
|----------|-----------|
| ai, ml, cursor | AI |
| cost, cloud, aws | FinOps |
| refactor, techdebt | Tech Debt |

These keyword-to-component mappings are customizable in `SKILL.md`.

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | Core instructions for the AI |
| `templates.md` | Description templates by issue type |
| `README.md` | This documentation |

## Safety

- **Never asks multiple questions** — One proposal, one confirmation
- **Never creates without "yes"** — Always previews first
- **Never fabricates links** — Only uses tickets/URLs found in context
- **Never modifies sprints** — Only creates, never changes existing data
