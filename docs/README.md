# Documentation

Guides, references, and visual resources for Flow State.

---

## Guides

| Document | Description |
|----------|-------------|
| [USAGE.md](./USAGE.md) | Detailed usage guide with tips and troubleshooting |

---

## Interactive Demos

Experience the skills in action — open any HTML file in your browser:

| Demo | Description |
|------|-------------|
| [Settings Configuration](../examples/sample-demo.html) | Example of an AI-generated interactive demo |

---

## Structure

```
docs/
├── README.md               # This file
├── USAGE.md                # Detailed usage guide
└── assets/
    └── flow-state-banner.svg
```

---

## Adding Visuals

- **GIFs**: Keep under 10MB, use [Peek](https://github.com/phw/peek) (Linux) or [Kap](https://getkap.co/) (Mac)
- **Screenshots**: PNG, annotate key areas
- **Diagrams**: Mermaid in markdown when possible
- **Interactive Demos**: Use the `interactive-demo-creation` skill!

### Naming

```
{skill-name}-{description}.{ext}

Examples:
- jira-comment-workflow.gif
- ticket-creation-preview.png
```

---

## Creating New Demos

Use the [interactive-demo-creation](../cursor/skills/interactive-demo-creation/) skill:

1. Capture screenshots of your workflow
2. Say "create a demo" in your AI editor
3. Provide the screenshots and describe the workflow
4. Iterate on positioning and content
5. Add the HTML file to `examples/`
