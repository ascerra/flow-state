---
name: interactive-demo-creation
description: Create pixel-perfect interactive HTML demos from screenshots. Use when the user wants to create a demo, build an interactive walkthrough, simulate a UI, or asks about guided demos.
---

# Interactive Demo Creation

Create interactive HTML guided demos that simulate real application interfaces (IDE, SaaS apps, terminals, etc.) with step-by-step narration.

## Triggers

- "create a demo"
- "build an interactive walkthrough"
- "make a guided demo"
- "simulate this UI"

## Core Principles

### Visual Accuracy is NON-NEGOTIABLE

- Screenshots are the SOURCE OF TRUTH - replicate them EXACTLY
- Match colors, spacing, fonts, borders, shadows pixel-for-pixel
- If user says "it doesn't look like the screenshot," fix it immediately
- Never approximate - every detail matters

### Self-Contained Output

- Generate a SINGLE HTML file with embedded CSS and JavaScript
- No external dependencies (except Google Fonts)
- File should work when opened directly in any browser

## Demo Structure

```
┌─────────────────────────────────────────┐
│ Step 0: Intro/Welcome (demoStep index 0)│
├─────────────────────────────────────────┤
│ Steps 1a, 1b: Setup/Installation        │
├─────────────────────────────────────────┤
│ Steps 2-N: Main Workflow                │
├─────────────────────────────────────────┤
│ Bonus Info: Additional features         │
├─────────────────────────────────────────┤
│ Final: Call to Action                   │
└─────────────────────────────────────────┘
```

## HTML Template

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>[Demo Name] - Interactive Demo</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-primary: #1e1e1e;
            --bg-secondary: #252526;
            --text-primary: #cccccc;
            --accent-blue: #007acc;
        }
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            font-family: 'Inter', -apple-system, sans-serif;
            background: var(--bg-primary);
            color: var(--text-primary);
            overflow: hidden;
        }
    </style>
</head>
<body>
    <div class="demo-banner">
        <span class="demo-badge">INTERACTIVE DEMO</span>
    </div>
    <div class="demo-container"><!-- Views --></div>
    <div class="narration-box" id="narrationBox">
        <div class="step-indicator"></div>
        <h4 id="narrationTitle"></h4>
        <p id="narrationText"></p>
        <div class="narration-buttons">
            <button onclick="prevStep()">← Back</button>
            <button onclick="nextStep()">Continue →</button>
        </div>
    </div>
    <script>
        let demoStep = 0;
        const demoSteps = [/* steps */];
        function nextStep() { /* ... */ }
        function prevStep() { /* ... */ }
    </script>
</body>
</html>
```

## Step Definition Array

```javascript
const demoSteps = [
    {
        title: "🎬 [Demo Name]",
        text: "Welcome message...",
        buttonText: "▶️ Start Demo",
        action: null,
        position: "center"
    },
    {
        title: "⚙️ Step 1: [Setup]",
        text: "Instructions with <code>code</code>...",
        buttonText: "Continue →",
        action: "showSetupView",
        position: "bottom-right"
    },
    // ... more steps
    {
        title: "🚀 Ready to Try?",
        text: "Call to action...",
        buttonText: "🔄 Restart"
    }
];
```

## Narration Position System

**CRITICAL:** Use CSS classes with `!important` for each step type:

```css
.narration-box.position-bottom {
    top: auto !important;
    bottom: 60px !important;
    left: 50% !important;
    transform: translateX(-50%) !important;
}

.narration-box.position-center {
    top: 50% !important;
    left: 50% !important;
    transform: translate(-50%, -50%) !important;
}

.narration-box.position-bottom-right {
    bottom: 60px !important;
    right: 40px !important;
    left: auto !important;
    top: auto !important;
    transform: none !important;
}
```

```javascript
function updateNarrationPosition(step) {
    const box = document.getElementById('narrationBox');
    box.className = 'narration-box';
    box.classList.add(`position-${step.position || 'center'}`);
}
```

## Interface Patterns

For detailed CSS/HTML patterns for IDE, SaaS, and terminal interfaces, see [ui-patterns.md](ui-patterns.md).

## Workflow

1. **Collect Screenshots** - Get ALL screenshots of the workflow
2. **Analyze Structure** - Identify distinct steps and views
3. **Create Base HTML** - Container, banner, narration box
4. **Build Each View** - HTML/CSS for each interface
5. **Define Steps** - Create demoSteps array
6. **Wire Actions** - Create action functions
7. **Position Narration** - Add position classes
8. **Test Thoroughly** - Click through every step

## Testing Checklist

- [ ] Every screenshot accurately represented
- [ ] Narration box doesn't overlap content
- [ ] Back/Continue buttons work
- [ ] Step indicators update
- [ ] Views show/hide correctly
- [ ] Colors match exactly
- [ ] Final step loops back

## Common Fixes

| Problem | Fix |
|---------|-----|
| Position classes ignored | Add `!important` to all properties |
| Wrong step position | Check array index (starts at 0) |
| Multiple views visible | Hide ALL views at start of each action |
| Terminal looks wrong | Use split-view layout with border-top |
| Fonts not loading | Add Google Fonts link in `<head>` |
| Z-index issues | Narration: 2000, Banner: 3000 |
