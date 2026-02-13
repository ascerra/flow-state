# Jira Comment Updates

Update Jira tickets without leaving your editor.

## Install

```bash
mkdir -p .cursor/skills
cp -r jira-comment-updates .cursor/skills/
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
| "update jira" | Shows tickets + proposed comment |
| "log my work" | Same as above |
| "yes" | Confirms and posts |

## What It Does

```
You: "update jira"
         ↓
📋 Your Open Sprint Tickets:
| # | Ticket    | Summary              | Match |
|---|-----------|----------------------|-------|
| 1 | PROJ-123  | Sync with team       | 🎯 95% |
| 2 | PROJ-456  | Automated Reports    | 35%   |

📝 Proposed Comment:
> Great sync. Agreed on MVP scope. Next: shared channel.

Type "yes" to confirm.
         ↓
You: "yes"
         ↓
✅ Posted to PROJ-123
```

## How It Matches Tickets

The AI analyzes your recent chat context (what you've been working on, files open, conversation history) and scores each open sprint ticket by relevance. The highest-scoring ticket is recommended automatically.

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | Core instructions for the AI |
| `README.md` | This documentation |

## Safety

- **Preview first** — See the comment before it posts
- **No fake links** — Only includes real URLs from context
- **Confirmation required** — Nothing posts without "yes"
- **No data storage** — Nothing is persisted between sessions
