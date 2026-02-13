# Interactive Demo Creation

Create pixel-perfect interactive HTML demos from screenshots.

## Install

```bash
mkdir -p .cursor/skills
cp -r interactive-demo-creation .cursor/skills/
```

## Triggers

| Say this | What happens |
|----------|--------------|
| "create a demo" | Start building an interactive demo |
| "make a guided walkthrough" | Same as above |
| "simulate this UI" | Create UI simulation from screenshots |

## What It Does

Give your AI assistant screenshots of any workflow, and it generates a self-contained interactive HTML demo with:

- **Pixel-perfect interfaces** recreated from your screenshots
- **Step-by-step narration** guiding users through the experience
- **Navigation controls** to explore forward and back
- **No dependencies** — single HTML file works anywhere

## Workflow

```
You: "create a demo from these screenshots"
→ Attach screenshots of your workflow
→ AI generates interactive HTML with narration
→ Iterate on visual details
→ Save and share
```

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | Core instructions for the AI |
| `ui-patterns.md` | CSS/HTML patterns for common interfaces |
| `README.md` | This documentation |

## Example Output

```
┌─────────────────────────────────────────┐
│ INTERACTIVE DEMO                        │
├─────────────────────────────────────────┤
│                                         │
│  [Simulated Interface]                  │
│                                         │
├─────────────────────────────────────────┤
│ Step 2 of 8                             │
│ ⚙️ Configure Settings                   │
│ Click the gear icon to open settings... │
│ [← Back]              [Continue →]      │
└─────────────────────────────────────────┘
```

## Use Cases

- **Feature announcements** — Interactive walkthrough instead of a meeting
- **Onboarding guides** — Self-paced exploration for new team members
- **Documentation** — Replace static screenshots with clickable demos
- **Design reviews** — Stakeholders click through proposed UX flows
- **Bug reports** — Reproduce an issue as an interactive demo

## Tips

- Provide screenshots for every step — visual accuracy depends on them
- Be specific about colors, fonts, and spacing when iterating
- Describe the narrative arc (start → action → outcome)
- Test every step by clicking through before sharing
