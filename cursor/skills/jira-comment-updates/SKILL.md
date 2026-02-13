---
name: jira-comment-updates
description: Update Jira tickets with work progress without leaving your editor. Use when the user says "update jira", "log my work", "post to jira", or wants to add a comment to a Jira ticket.
---

# Jira Comment Updates

Post work updates to Jira tickets directly from your editor.

## Triggers

- "update jira"
- "log my work"
- "post to jira"
- "add comment to [ticket]"

## Prerequisites

Environment variables (set in `~/.bashrc` or `~/.zshrc`):

```bash
export JIRA_API_TOKEN="your-token"
export JIRA_URL="https://your-instance.atlassian.net"  # your Jira base URL
```

## Workflow

### Step 1: Get Open Sprint Tickets

```bash
curl -s "${JIRA_URL}/rest/api/2/search" \
  -H "Authorization: Bearer $JIRA_API_TOKEN" -G \
  --data-urlencode "jql=assignee = currentUser() AND sprint in openSprints()" \
  --data-urlencode "fields=key,summary,status"
```

### Step 2: Show Tickets + Proposed Comment

Display in this format:

```
📋 Your Open Sprint Tickets:
| # | Ticket | Summary | Match |
|---|--------|---------|-------|
| 1 | [PROJ-123](URL) | Task description | 🎯 95% ⬅️ RECOMMENDED |
| 2 | [PROJ-456](URL) | Another task | 35% |

📝 Proposed Comment for [PROJ-123](URL):
> Summary of work done. Key outcome and next steps.

Type number to select, or "yes" to confirm recommended + comment.
```

### Step 3: Wait for Confirmation

**NEVER post without explicit "yes" from user.**

### Step 4: Post Comment

```bash
curl -s -X POST "${JIRA_URL}/rest/api/2/issue/TICKET-XXX/comment" \
  -H "Authorization: Bearer $JIRA_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"body": "CONFIRMED_COMMENT"}'
```

### Step 5: Confirm with Link

```
✅ Posted to [TICKET-XXX](${JIRA_URL}/browse/TICKET-XXX)
```

## Rules

| Rule | Description |
|------|-------------|
| **No fabricated links** | Only include URLs explicitly in context |
| **Preview first** | Always show comment before posting |
| **Keep it short** | 3-5 lines + real links only |
| **Sound human** | Natural language, not robotic |
| **Wait for yes** | Never post without confirmation |

## Response Codes

| Code | Meaning |
|------|---------|
| 201 | Success - comment added |
| 401 | Token invalid/expired |
| 403 | No permission to comment |
| 404 | Ticket doesn't exist |
