# Contributing to Flow State

Thanks for your interest in contributing! Flow State is built by developers, for developers — and every contribution makes the experience better for everyone.

---

## Table of Contents

- [Ways to Contribute](#ways-to-contribute)
- [Getting Started](#getting-started)
- [Building a Skill](#building-a-skill)
- [Skill Design Principles](#skill-design-principles)
- [Submitting Changes](#submitting-changes)
- [Creating Demos](#creating-demos)
- [Code of Conduct](#code-of-conduct)

---

## Ways to Contribute

### Report Issues

Found a bug or have a suggestion? [Open an issue](../../issues) with:

- Steps to reproduce (if applicable)
- Expected vs actual behavior
- Screenshots or terminal output

### Suggest a Skill

Have an idea for a new skill? [Open a feature request](../../issues/new) and include:

- Trigger phrases (what the user would say)
- Expected behavior (what should happen)
- Why it helps developer flow (the context switch it eliminates)

### Build a Skill

Ready to build? Follow the [Building a Skill](#building-a-skill) guide below.

### Improve Documentation

- Fix typos, clarify instructions
- Add examples to existing skills
- Improve this contributing guide

### Share Examples

Created a great interactive demo? Add it to `examples/` and submit a PR.

---

## Getting Started

### 1. Fork and Clone

```bash
# Fork via GitHub UI, then:
git clone https://github.com/YOUR-USERNAME/flow-state.git
cd flow-state
```

### 2. Create a Branch

```bash
git checkout -b feat/your-skill-name
# or: fix/issue-description
# or: docs/improvement-description
```

### 3. Install in Cursor

```bash
mkdir -p .cursor/skills
cp -r cursor/skills/* .cursor/skills/
```

### 4. Make Changes

Edit files, build skills, improve docs.

### 5. Test

See [Testing Your Skill](#testing-your-skill) below.

### 6. Submit a PR

See [Submitting Changes](#submitting-changes) below.

---

## Building a Skill

### Skill Structure

Every skill lives in `cursor/skills/` and follows this pattern:

```
cursor/skills/your-skill/
├── SKILL.md        # Required — AI instructions with frontmatter
├── README.md       # Required — Human documentation
└── *.md            # Optional — Reference files (templates, patterns)
```

### SKILL.md Template

```markdown
---
name: your-skill-name
description: One-line description. Use when the user says "trigger phrase".
---

# Skill Name

Brief description of what this skill does.

## Triggers

- "trigger phrase one"
- "trigger phrase two"

## Prerequisites

Environment variables or tools needed (if any).

## Workflow

### Step 1: [First Action]

What the AI does first.

### Step 2: [Show Preview]

What the user sees before confirming.

### Step 3: [Execute After Confirmation]

What happens after the user says "yes".

## Rules

| Rule | Description |
|------|-------------|
| **No fabrication** | Never make up data |
| **Preview first** | Always show before acting |
| **Wait for yes** | Never act without confirmation |
```

### README.md Template

```markdown
# Skill Name

One-line description.

## Install

\`\`\`bash
mkdir -p .cursor/skills
cp -r your-skill .cursor/skills/
\`\`\`

## Triggers

| Say this | What happens |
|----------|--------------|
| "trigger phrase" | Description of behavior |

## What It Does

Brief walkthrough of the workflow.

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | Core instructions for the AI |
| `README.md` | This documentation |

## Safety

- Key safety properties of this skill
```

### Guidelines

| Guideline | Details |
|-----------|---------|
| **Keep SKILL.md under 500 lines** | Use reference files for large datasets |
| **One skill, one purpose** | Don't combine unrelated workflows |
| **Include frontmatter** | `name` and `description` are required |
| **Test with Cursor** | Verify triggers and output before submitting |

---

## Skill Design Principles

These principles ensure every skill feels consistent and trustworthy:

| Principle | What It Means |
|-----------|---------------|
| **Preview first** | Show what will happen before doing it |
| **No fabrication** | Never make up links, IDs, ticket numbers, or data |
| **Human voice** | Output should sound natural, not robotic |
| **Confirm before acting** | Wait for explicit "yes" on anything that modifies external systems |
| **Minimal triggers** | One word or short phrase to start |
| **Fail gracefully** | Show clear error messages with resolution steps |
| **Respect privacy** | Never log or expose tokens, credentials, or personal data |

---

## Testing Your Skill

### Manual Testing

1. Copy skill to your project:
   ```bash
   cp -r cursor/skills/your-skill .cursor/skills/
   ```
2. Restart Cursor or reload the window (`Cmd/Ctrl + Shift + P` → "Reload Window")
3. Verify skill appears in **Settings → Rules, Skills, Subagents**
4. Test each trigger phrase in the chat
5. Verify:
   - Correct behavior for each trigger
   - Preview displays correctly before action
   - Confirmation is required before external calls
   - Error cases are handled (missing env vars, bad input, etc.)

### Testing Checklist

- [ ] All trigger phrases work
- [ ] Preview/proposal shows correct information
- [ ] Nothing executes without explicit confirmation
- [ ] Error messages are clear and actionable
- [ ] No hardcoded URLs or credentials
- [ ] SKILL.md under 500 lines
- [ ] README.md documents all triggers and behavior

---

## Submitting Changes

### Pull Request Process

1. **Ensure your branch is up to date:**
   ```bash
   git fetch upstream
   git rebase upstream/main
   ```

2. **Push your branch:**
   ```bash
   git push origin feat/your-skill-name
   ```

3. **Open a Pull Request** with:
   - Clear title: `feat: add [skill-name] skill` or `fix: [description]`
   - Description of what the skill does and why
   - How to test it (trigger phrases + expected output)
   - Screenshots if applicable

### Commit Message Format

```
type: short description

Longer explanation if needed.

Types:
  feat:     New skill or feature
  fix:      Bug fix
  docs:     Documentation only
  refactor: Code restructuring
  example:  New example demo
```

### Review Criteria

PRs are reviewed for:

- **Correctness** — Does the skill work as described?
- **Safety** — Does it preview before acting? Require confirmation?
- **No fabrication** — Does it avoid making up data?
- **Documentation** — Is the README clear and complete?
- **Consistency** — Does it follow the skill structure and design principles?

---

## Creating Demos

Flow State includes an `interactive-demo-creation` skill that can help you build demos for your skill.

### Steps

1. Capture screenshots of your skill's workflow
2. Open Cursor chat and say: "create a demo from these screenshots"
3. Iterate on visual details
4. Save the HTML file to `examples/`
5. Include in your PR

### Demo Standards

- Self-contained HTML (no external dependencies except Google Fonts)
- Step-by-step narration with navigation
- Works in all modern browsers
- Mobile-friendly where possible

---

## Code of Conduct

This project follows the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md). By participating, you agree to uphold this code.

---

## Questions?

Open an issue or start a discussion. We're happy to help.

---

Thanks for helping developers stay in flow.
