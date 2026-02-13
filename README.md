<p align="center">
  <img src="docs/assets/flow-state-banner.svg" alt="Flow State" width="600">
</p>

<h1 align="center">Flow State</h1>

<p align="center">
  <strong>AI skills that keep developers in the zone.</strong><br>
  Automate the work around the work — without leaving your editor.
</p>

<p align="center">
  <a href="#-quick-start">Quick Start</a> &bull;
  <a href="#-available-skills">Skills</a> &bull;
  <a href="#-how-it-works">How It Works</a> &bull;
  <a href="#-interactive-demos">Demos</a> &bull;
  <a href="CONTRIBUTING.md">Contribute</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Cursor_IDE-blue?style=flat-square" alt="Platform">
  <img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="License">
  <img src="https://img.shields.io/badge/skills-3-purple?style=flat-square" alt="Skills">
  <img src="https://img.shields.io/badge/status-active-brightgreen?style=flat-square" alt="Status">
</p>

---

## The Problem

Context switching is the silent killer of developer productivity.

Every time you leave your editor to update a ticket, create an issue, or build a demo, you lose an average of **23 minutes** of deep focus. Multiply that across a team, across a sprint, and the cost is staggering.

## The Solution

**Flow State** is a collection of AI-powered skills for [Cursor IDE](https://cursor.sh) that bring your workflows into the editor. No tab switching. No context loss. Just natural language and done.

```
You: "update jira"                    → Comment posted to your sprint ticket
You: "create ticket for auth bug"     → Jira ticket created with smart defaults
You: "create a demo from these screenshots" → Interactive HTML walkthrough generated
```

---

## Available Skills

| Skill | Trigger Phrases | What It Does |
|-------|----------------|--------------|
| [**jira-comment-updates**](cursor/skills/jira-comment-updates/) | "update jira", "log my work" | Post work updates to Jira tickets without leaving your editor |
| [**jira-ticket-creation**](cursor/skills/jira-ticket-creation/) | "create ticket", "new jira" | Create tickets with auto-detected type, component, and templates |
| [**interactive-demo-creation**](cursor/skills/interactive-demo-creation/) | "create a demo" | Build pixel-perfect interactive HTML demos from screenshots |

---

## Quick Start

### Prerequisites

- [Cursor IDE](https://cursor.sh) (or any AI editor that supports agent skills)
- For Jira skills: a Jira API token ([how to create one](https://support.atlassian.com/atlassian-account/docs/manage-api-tokens-for-your-atlassian-account/))

### Install

```bash
# Clone the repo
git clone https://github.com/ascerra/flow-state.git

# Copy all skills into your project
mkdir -p .cursor/skills
cp -r flow-state/cursor/skills/* .cursor/skills/
```

Or install a single skill:

```bash
cp -r flow-state/cursor/skills/interactive-demo-creation .cursor/skills/
```

### Configure (Jira skills only)

```bash
# Add to ~/.bashrc or ~/.zshrc
export JIRA_API_TOKEN="your-token"
export JIRA_URL="https://your-instance.atlassian.net"  # your Jira base URL
```

### Verify

Open Cursor and check **Settings → Rules, Skills, Subagents**. Your installed skills should appear in the list.

---

## How It Works

Flow State skills follow a **preview-first, confirm-before-acting** pattern. Nothing happens without your explicit approval.

```
You: "update jira"
         ↓
┌─────────────────────────────────────────┐
│  Your Open Sprint Tickets:              │
│  1. PROJ-123 - Sync with team   🎯 95% │
│                                         │
│  Proposed Comment:                      │
│  > Great sync. Agreed on MVP scope.     │
│                                         │
│  Type "yes" to confirm                  │
└─────────────────────────────────────────┘
         ↓
You: "yes"
         ↓
✅ Posted to PROJ-123
```

### Design Principles

| Principle | Description |
|-----------|-------------|
| **Preview first** | See exactly what will happen before it does |
| **No fabrication** | Never makes up links, IDs, or data |
| **Human voice** | Output sounds natural, not robotic |
| **Confirm before acting** | Nothing posts or creates without your "yes" |
| **Minimal friction** | One phrase to start any workflow |

---

## Interactive Demos

Experience the skills in action — no setup required. Open any demo HTML file in your browser:

| Demo | Description |
|------|-------------|
| [Settings Configuration](examples/sample-demo.html) | Example of a generated interactive demo |

Want to see what the demo creation skill can produce? Check the `examples/` directory, or build your own:

```
You: "create a demo from these screenshots"
→ Attach screenshots
→ Get a self-contained HTML walkthrough
```

---

## Repository Structure

```
flow-state/
├── cursor/
│   ├── README.md                        # Setup guide
│   └── skills/
│       ├── README.md                    # Skills index
│       ├── interactive-demo-creation/   # Build HTML demos from screenshots
│       │   ├── SKILL.md
│       │   ├── README.md
│       │   └── ui-patterns.md
│       ├── jira-comment-updates/        # Post updates to Jira tickets
│       │   ├── SKILL.md
│       │   └── README.md
│       └── jira-ticket-creation/        # Create Jira tickets with templates
│           ├── SKILL.md
│           ├── README.md
│           └── templates.md
├── docs/
│   ├── README.md                        # Documentation index
│   ├── USAGE.md                         # Detailed usage guide
│   └── assets/
│       └── flow-state-banner.svg
├── examples/
│   └── sample-demo.html                 # Example interactive demo
├── templates/
│   └── README.md                        # Template reference
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── LICENSE
└── README.md                            # ← You are here
```

---

## Skill Anatomy

Every Flow State skill follows the same structure:

```
skill-name/
├── SKILL.md        # Required — Instructions the AI follows
├── README.md       # Required — Human documentation
└── *.md            # Optional — Reference files (templates, patterns)
```

`SKILL.md` is the core file. It defines triggers, workflows, rules, and output formats. The AI reads this file and follows it when you say a trigger phrase.

---

## Works With

Flow State skills are designed for **Cursor IDE**, but the underlying pattern — markdown instructions that shape AI behavior — works with any AI-powered editor or assistant:

| Editor/Tool | How to Use |
|-------------|-----------|
| **Cursor** | Copy to `.cursor/skills/` (native support) |
| **Windsurf** | Add as project rules or system prompt |
| **Claude** | Paste SKILL.md content as context |
| **GitHub Copilot Chat** | Include as workspace instructions |

---

## Contributing

We welcome contributions from everyone. Whether it's a new skill, a bug fix, better docs, or an example demo — we'd love your help.

See [**CONTRIBUTING.md**](CONTRIBUTING.md) for the full guide, or jump straight in:

1. Fork the repo
2. Create a skill in `cursor/skills/your-skill/`
3. Add `SKILL.md` (required) and `README.md`
4. Submit a Pull Request

---

## License

[MIT](LICENSE) — use it however you want.

---

## Acknowledgments

- Built with [Cursor](https://cursor.sh) and [Claude](https://claude.ai)
- Inspired by the belief that developers should spend time creating, not context-switching
- Typography: [JetBrains Mono](https://www.jetbrains.com/lp/mono/) and [Inter](https://rsms.me/inter/)

---

<p align="center">
  <strong>Stay in flow. Ship more.</strong>
</p>
