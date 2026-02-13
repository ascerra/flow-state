# Cursor Skills

AI-powered workflows you can trigger with natural language.

---

## Quick Install

```bash
# Copy all skills to your project
mkdir -p .cursor/skills
cp -r cursor/skills/* .cursor/skills/

# Or install one skill
cp -r cursor/skills/jira-comment-updates .cursor/skills/
```

After install, skills appear in **Cursor → Settings → Rules, Skills, Subagents**.

---

## Available Skills

| Skill | Triggers | What It Does |
|-------|----------|--------------|
| [jira-comment-updates](./jira-comment-updates/) | "update jira", "log my work" | Post work updates to Jira tickets |
| [jira-ticket-creation](./jira-ticket-creation/) | "create ticket", "new jira" | Create tickets with auto-detected type |
| [interactive-demo-creation](./interactive-demo-creation/) | "create a demo" | Build interactive HTML walkthroughs |

---

## Skill Structure

Every skill follows the same pattern:

```
skill-name/
├── SKILL.md        # Required — Instructions for the AI
├── README.md       # Required — Human documentation
└── *.md            # Optional — Reference files
```

---

## Environment Setup

Jira skills need API access:

```bash
# Add to ~/.bashrc or ~/.zshrc
export JIRA_API_TOKEN="your-token"
export JIRA_URL="https://your-instance.atlassian.net"  # your Jira base URL
```

The interactive-demo-creation skill has no prerequisites — just screenshots.

---

## Creating New Skills

1. Create folder: `mkdir cursor/skills/my-skill`
2. Add `SKILL.md` with frontmatter:
   ```yaml
   ---
   name: my-skill
   description: What it does. Use when user says "trigger phrase".
   ---
   ```
3. Add `README.md` for documentation
4. Keep `SKILL.md` under 500 lines (use reference files for details)
5. See [CONTRIBUTING.md](../../CONTRIBUTING.md) for full guidelines
