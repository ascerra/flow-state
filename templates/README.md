# Templates

Templates for Jira tickets and other standardized content.

---

## Current Templates

Templates are embedded in skills for direct AI access. See:

- [jira-ticket-creation/templates.md](../cursor/skills/jira-ticket-creation/templates.md) — Spike, Bug, Story, Task, Epic formats

---

## How Templates Work

Skills reference templates when creating content. Templates use Jira wiki markup format:

```
h3. Section Title
* Bullet point
# Numbered item
{code}code block{code}
```

---

## Contributing

1. Add template to relevant skill folder (e.g., `cursor/skills/your-skill/templates.md`)
2. Use Jira wiki markup for formatting
3. Document the template structure in the skill's README
4. Keep templates focused — one type per file
