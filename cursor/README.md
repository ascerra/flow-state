# Cursor

AI skills for [Cursor](https://cursor.sh/) — the AI-powered code editor.

---

## Quick Install

```bash
# Copy all skills to your project
mkdir -p .cursor/skills
cp -r cursor/skills/* .cursor/skills/
```

Skills appear in **Cursor → Settings → Rules, Skills, Subagents**.

---

## Available Skills

| Skill | Triggers |
|-------|----------|
| `jira-comment-updates` | "update jira", "log my work" |
| `jira-ticket-creation` | "create ticket", "new ticket" |
| `interactive-demo-creation` | "create a demo" |

See [`skills/`](./skills/) for details on each skill.

---

## Setup

### For Jira skills

```bash
# Add to ~/.bashrc or ~/.zshrc
export JIRA_API_TOKEN="your-token"
export JIRA_URL="https://your-instance.atlassian.net"  # your Jira base URL
```

To create a Jira API token, see [Atlassian's guide](https://support.atlassian.com/atlassian-account/docs/manage-api-tokens-for-your-atlassian-account/).

### For interactive-demo-creation

No setup needed — just provide screenshots and describe the workflow.

---

## Using with Other AI Editors

These skills are markdown files that instruct AI behavior. While designed for Cursor's native skill system, they work with any AI-powered editor:

| Editor | How to Use |
|--------|-----------|
| **Cursor** | Copy to `.cursor/skills/` (native) |
| **Windsurf** | Add as project rules |
| **Claude** | Paste as conversation context |
| **GitHub Copilot** | Add as workspace instructions |
