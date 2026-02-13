# Detailed Usage Guide

## Quick Reference

| Step | Action | Notes |
|------|--------|-------|
| 1 | Install skills | Copy to `.cursor/skills/` |
| 2 | Set environment variables | For Jira skills only |
| 3 | Use trigger phrases | "update jira", "create ticket", "create a demo" |
| 4 | Review proposal | Preview what will happen |
| 5 | Confirm with "yes" | Nothing executes without approval |

---

## Installation Methods

### Option 1: Copy Skills Directly (Recommended)

```bash
# Clone the repo
git clone https://github.com/ascerra/flow-state.git

# Copy all skills to your project
mkdir -p .cursor/skills
cp -r flow-state/cursor/skills/* .cursor/skills/
```

### Option 2: Install One Skill

```bash
cp -r flow-state/cursor/skills/interactive-demo-creation .cursor/skills/
```

### Option 3: Use with Other AI Tools

The skills are markdown files. Copy the content of any `SKILL.md` and add it to your AI assistant's system prompt, project rules, or conversation context.

---

## Environment Setup (Jira Skills)

### Create a Jira API Token

1. Go to [Atlassian Account Settings](https://id.atlassian.com/manage-profile/security/api-tokens)
2. Click **Create API token**
3. Give it a descriptive label (e.g., "Cursor IDE")
4. Copy the token

### Set Environment Variables

```bash
# Add to ~/.bashrc or ~/.zshrc
export JIRA_API_TOKEN="your-token-here"
export JIRA_URL="https://your-instance.atlassian.net"
```

Restart your terminal or run `source ~/.bashrc` to apply.

### Verify Setup

In Cursor chat, say "update jira". If configured correctly, you'll see your open sprint tickets. If not, you'll get a clear error message about what's missing.

---

## Using the Interactive Demo Creation Skill

### Capturing Screenshots

**Best Practices:**

1. **Consistent sizing** — Use the same window dimensions for all screenshots
2. **High resolution** — Capture at 2x for retina displays
3. **Clean content** — Hide sensitive data, use placeholder names
4. **Include all states** — Before/after, hover states, loading states

**Recommended Tools:**

| OS | Tool | Notes |
|----|------|-------|
| macOS | `Cmd + Shift + 4` | Built-in, select area |
| Windows | `Win + Shift + S` | Snipping Tool |
| Linux | Flameshot | Feature-rich |
| Browser | Chrome DevTools | Consistent device frames |

**Screenshot Naming Convention:**

```
01-dashboard-view.png
02-click-settings.png
03-settings-panel.png
04-change-value.png
05-save-confirmation.png
```

### Writing Effective Prompts

**Basic Prompt:**

```
Create an interactive HTML demo from these screenshots.
The demo should walk users through the settings configuration workflow.
```

**Detailed Prompt (Better Results):**

```
Create an interactive HTML demo from these 5 screenshots.

Context:
- This is a settings configuration workflow in a SaaS application
- Target audience: New users learning the product
- The interface uses a dark theme

Requirements:
- Match the screenshots EXACTLY (colors, spacing, typography)
- Include step-by-step narration explaining each screen
- Position the narration box so it doesn't cover important UI elements
- Add a purple gradient banner at the top saying "INTERACTIVE DEMO"

Step descriptions:
1. Dashboard view - starting point
2. User clicks Settings in the nav
3. Settings panel shows profile options
4. User changes their display name
5. Save button shows success message
```

**Iteration Prompts:**

```
The sidebar is too wide. It should be exactly 200px.

The blue accent color is wrong. Use #3b82f6 instead.

Move the narration box to the bottom-right corner on step 3.

Add a pulse animation to highlight the Save button on step 4.
```

---

## Demo Structure Explained

### HTML Sections

```html
<!-- 1. Demo Banner (top of page) -->
<div class="demo-banner">INTERACTIVE DEMO</div>

<!-- 2. Interface Views (one per screenshot) -->
<div class="interface-view" id="view1">...</div>
<div class="interface-view" id="view2">...</div>

<!-- 3. Narration Box (floating overlay) -->
<div class="narration-box">
    <div class="step-indicator">● ● ○ ○</div>
    <h4>Step Title</h4>
    <p>Description text...</p>
    <button>Continue →</button>
</div>
```

### CSS Variables

Customize the look by modifying these variables:

```css
:root {
    --bg-primary: #1e1e1e;
    --bg-secondary: #252526;
    --text-primary: #cccccc;
    --text-muted: #858585;
    --accent-blue: #007acc;
    --accent-green: #22c55e;
    --border-color: #3c3c3c;
}
```

### JavaScript Structure

```javascript
const demoSteps = [
    {
        title: "Welcome",
        text: "Introduction...",
        buttonText: "Start Demo",
        action: "showView1",
        position: "center"
    },
    // ... more steps
];

function nextStep() { currentStep++; updateNarration(); }
function prevStep() { currentStep--; updateNarration(); }
```

---

## Hosting Demos

### GitHub Pages (Free)

This repository includes a GitHub Actions workflow that deploys the `examples/` directory to GitHub Pages automatically.

1. Push your demo HTML file to `examples/`
2. GitHub Actions deploys it
3. Access at `https://yourusername.github.io/flow-state/demo-name.html`

### Direct Sharing

The HTML files are self-contained. You can:

- Attach to email
- Upload to Slack or Teams
- Host on any web server
- Share via Google Drive or Dropbox

### Embedding

```html
<iframe
    src="your-demo.html"
    width="100%"
    height="700"
    frameborder="0">
</iframe>
```

---

## Troubleshooting

### Jira Skills

| Problem | Solution |
|---------|----------|
| "401 Unauthorized" | Token expired — create a new one |
| "403 Forbidden" | No permission for that project |
| "404 Not Found" | Ticket doesn't exist or wrong project key |
| No tickets found | Check JQL — you may not have open sprint tickets |
| Wrong Jira URL | Verify `JIRA_URL` is set correctly |

### Demo Creation

| Problem | Solution |
|---------|----------|
| Demo doesn't look like screenshot | Be more specific about colors, sizes, fonts |
| Narration box overlaps content | Specify position: "bottom-right", "bottom", etc. |
| Views not changing between steps | Check action functions toggle `active` class |
| Fonts not loading | Verify Google Fonts link in `<head>` |

---

## Examples

See the [`examples/`](../examples/) directory for sample demos.

Want to contribute an example? See [CONTRIBUTING.md](../CONTRIBUTING.md).
