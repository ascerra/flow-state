---
name: jira-ticket-creation
description: Create Jira tickets using templates without leaving your editor. Use when the user says "create ticket", "new ticket", "create a spike/bug/task", "jira ticket for", or "new jira". Also handles batch creation from meeting notes.
---

# Jira Ticket Creation

Create Jira tickets with auto-detected type, component, and templates. Maximum 2 interactions: proposal → confirmation → done.

## Triggers

- "create ticket", "new ticket"
- "create a [type]" (spike, bug, task, story, epic)
- "jira ticket for [description]"
- "new jira"
- "create tickets from meeting notes"

## Prerequisites

```bash
export JIRA_API_TOKEN="your-token"
export JIRA_URL="https://your-instance.atlassian.net"  # your Jira base URL
```

## Workflow

### Step 1: Auto-Detect Everything (No Questions)

1. **Project** - from workspace folder, context mentions, or ask if unclear
2. **Issue type** - from keywords (see Type Detection)
3. **Component** - from keywords (see Component Detection)
4. **Description** - using template for detected type

### Step 2: Show ONE Complete Proposal

```
🎫 **Ticket Proposal**

**Project:** [PROJ](${JIRA_URL}/browse/PROJ)
**Type:** 🔍 Spike _(detected from "research" in your description)_
**Component:** AI

---

**Summary:** Investigate MCP server options for automation

**Description:**
> h3. Questions to Answer 🔍
> # How can MCP servers connect to the API?
>
> h3. Success Criteria ✅
> * [ ] Questions answered with documented findings

🔗 **Issue Links** (detected from context):
- [PROJ-714](url) - relates to (mentioned in context)

---

Type **"yes"** to create, or describe any changes.
```

**Note:** Only show "Issue Links" if real tickets were found in context.

### Step 3: Create After "yes"

```bash
# Create ticket
curl -s -X POST "${JIRA_URL}/rest/api/2/issue" \
  -H "Authorization: Bearer $JIRA_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"fields": {"project": {"key": "PROJECT"}, "issuetype": {"name": "TYPE"}, "summary": "SUMMARY", "description": "DESC", "components": [{"name": "COMPONENT"}]}}'

# Create issue links (if detected)
curl -s -X POST "${JIRA_URL}/rest/api/2/issueLink" \
  -H "Authorization: Bearer $JIRA_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"type":{"name":"Relates"},"inwardIssue":{"key":"NEW-KEY"},"outwardIssue":{"key":"RELATED-KEY"}}'
```

### Step 4: Confirm with Link

```
✅ Created: [PROJ-456](${JIRA_URL}/browse/PROJ-456)

🔍 Spike: Investigate MCP server options for automation
🔗 Linked to: PROJ-714
```

## Type Detection

| Keywords | Type |
|----------|------|
| research, investigate, explore, poc, feasibility, unknown | 🔍 Spike |
| bug, broken, fix, error, not working, defect, regression | 🐛 Bug |
| as a user, feature, capability, user wants, should be able | 📖 Story |
| todo, action item, implement, update, add, remove, task | ✅ Task |
| large effort, multiple sprints, initiative, epic | 🎯 Epic |

**Default:** Task

## Component Detection

Customize these keywords for your team's component taxonomy:

| Keywords | Component |
|----------|-----------|
| ai, ml, llm, cursor, copilot, automation | AI |
| bug, defect, broken | Bug |
| process, workflow, agile, dx, improvement | Continuous Improvement |
| cost, cloud, aws, finops, billing | FinOps |
| urgent, blocker, interrupt, emergency | Interrupt |
| maintenance, ops, operational, compliance | Operations |
| refactor, legacy, techdebt, upgrade, migration | Tech Debt |

**Default:** None (skip if no match)

## Description Templates

For detailed templates by issue type, see [templates.md](templates.md).

**Quick reference:**

- **Spike:** Questions to Answer, Decisions, Success Criteria, Time Box
- **Task:** Description, Acceptance Criteria, Definition of Ready
- **Story:** User Story (As a/I want/So that), Acceptance Criteria
- **Bug:** Summary, Expected vs Actual, Steps to Reproduce
- **Epic:** Summary, Scope, Success Criteria

## Meeting Notes Mode

Trigger: "create tickets from meeting notes"

1. Check `.jira/meeting-notes/` or use notes in context
2. Parse action items (`- [ ]`, `TODO:`, `ACTION:`, `→`, `=>`)
3. Scan for ticket references to link
4. Show batch preview:

```
📋 **Found 4 action items in meeting notes**

| # | Type | Summary | Component | Links To |
|---|------|---------|-----------|----------|
| 1 | 🔍 Spike | Research MCP options | AI | - |
| 2 | 🐛 Bug | Fix pipeline service | Tech Debt | PROJ-711 |

Type **"yes"** to create all, or "1,3" for specific ones.
```

## Link Detection

### What to Detect

- **Ticket references:** `PROJ-123`, "ticket 714"
- **URLs in context:** GitHub, GitLab, Google Docs, Slack

### Rules

- ✅ Only use tickets/URLs explicitly in context
- ❌ NEVER fabricate ticket numbers
- ❌ NEVER guess URLs
- ❌ NEVER assume a ticket exists

## Absolute Rules

- ❌ NEVER ask multiple questions - propose everything in ONE response
- ❌ NEVER create without "yes" confirmation
- ❌ NEVER modify sprint values
- ❌ NEVER fabricate links
- ✅ ALWAYS show clickable link after creating
- ✅ ALWAYS auto-detect type, component, related tickets
- ✅ Maximum 2 interactions: proposal → confirmation → done
