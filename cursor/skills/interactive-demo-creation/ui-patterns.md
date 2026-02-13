# UI Patterns Reference

CSS and HTML patterns for simulating common interfaces in demos.

## IDE / Code Editor Layout

```
┌─────────────────────────────────────────────────────────┐
│ Menu Bar: File | Edit | View | ...                      │
├──────┬──────────────────────────────┬───────────────────┤
│      │ Tabs: file.js | readme.md   │ Side Panel        │
│ Side │──────────────────────────────│                   │
│ bar  │ Editor Content               │ Chat / Terminal   │
│      │                              │                   │
│ 📁   │──────────────────────────────│                   │
│ 🔍   │ Terminal (bottom split)      │                   │
│ ⚙️   │ > command output             │                   │
├──────┴──────────────────────────────┴───────────────────┤
│ Status Bar                                              │
└─────────────────────────────────────────────────────────┘
```

### IDE CSS

```css
/* Activity bar (left icons) */
.activity-bar {
    width: 48px;
    background: #333333;
    display: flex;
    flex-direction: column;
    align-items: center;
    padding-top: 8px;
}

/* Sidebar (file explorer) */
.sidebar {
    width: 200px;
    background: #252526;
    border-right: 1px solid #3c3c3c;
}

/* Editor area with terminal split */
.editor-content {
    display: flex;
    flex-direction: column;
    flex: 1;
}

.editor-split-top { flex: 1; overflow-y: auto; }
.terminal-panel {
    height: 180px;
    border-top: 1px solid #3c3c3c;
    background: #1e1e1e;
    font-family: 'JetBrains Mono', 'Consolas', monospace;
    font-size: 13px;
    padding: 12px;
}

/* Chat panel (right side) */
.chat-panel {
    width: 450px;
    background: #1e1e1e;
    border-left: 1px solid #3c3c3c;
}

/* Terminal styling */
.terminal-prompt { color: #4ec9b0; }
.terminal-cmd { color: #dcdcaa; }
```

## Web Application (SaaS) Layout

```
┌─────────────────────────────────────────────────────────┐
│ Header: Logo    Search    User Avatar                   │
├────────┬────────────────────────────────────────────────┤
│        │ Page Title                     [Action Button] │
│ Side   │────────────────────────────────────────────────│
│ Nav    │                                                │
│        │ Main Content Area                              │
│ 🏠     │                                                │
│ 📊     │ Cards, Tables, Forms, etc.                     │
│ ⚙️     │                                                │
└────────┴────────────────────────────────────────────────┘
```

### SaaS CSS

```css
.app-header {
    height: 56px;
    background: white;
    border-bottom: 1px solid #e0e0e0;
    display: flex;
    align-items: center;
    padding: 0 24px;
}

.app-sidebar {
    width: 240px;
    background: white;
    border-right: 1px solid #e0e0e0;
    padding: 16px 0;
}

.app-main {
    flex: 1;
    padding: 24px;
    background: #f5f5f5;
}

.app-card {
    background: white;
    border-radius: 8px;
    box-shadow: 0 1px 3px rgba(0,0,0,0.1);
    padding: 24px;
}
```

## Issue Tracker Layout

```
┌─────────────────────────────────────────────────────────┐
│ Header (dark): Search | Create                          │
├──────┬──────────────────────────────┬───────────────────┤
│ Left │ Breadcrumb: Project > ISSUE  │ Right Sidebar     │
│ Nav  │ Title: Issue Summary         │ Details           │
│      │ Action Buttons               │ People            │
│      │                              │ Dates             │
│      │ Activity Section             │                   │
│      │ - Comments with avatars      │                   │
└──────┴──────────────────────────────┴───────────────────┘
```

### Issue Tracker CSS

```css
.tracker-header {
    background: #0d1117;
    height: 56px;
    color: white;
}

.tracker-left-nav {
    width: 64px;
    background: #f4f5f7;
}

.tracker-main {
    flex: 1;
    background: #f4f5f7;
}

.tracker-ticket-card {
    background: white;
    border-radius: 3px;
    box-shadow: 0 1px 2px rgba(0,0,0,0.1);
}

.tracker-sidebar {
    width: 300px;
    background: white;
}
```

## Narration Box CSS

```css
.narration-box {
    position: fixed;
    left: 50%;
    transform: translate(-50%, -50%);
    background: linear-gradient(135deg, #1e293b, #0f172a);
    border: 2px solid #3b82f6;
    border-radius: 16px;
    padding: 28px 36px;
    max-width: 800px;
    z-index: 2000;
    box-shadow: 0 25px 50px rgba(0,0,0,0.5);
}

/* Position classes - use !important */
.narration-box.position-bottom {
    top: auto !important;
    bottom: 60px !important;
    left: 48% !important;
    transform: translateX(-50%) !important;
}

.narration-box.position-center {
    top: 50% !important;
    left: 50% !important;
    transform: translate(-50%, -50%) !important;
}
```

## Dark Theme Variables

```css
:root {
    --bg-primary: #1e1e1e;
    --bg-secondary: #252526;
    --bg-tertiary: #2d2d30;
    --text-primary: #cccccc;
    --text-secondary: #858585;
    --accent-blue: #007acc;
    --accent-green: #4ec9b0;
    --border: #3c3c3c;
}
```

## Action Function Pattern

```javascript
async function runShowTerminal() {
    // 1. Hide all other views
    document.querySelectorAll('.interface-view').forEach(v => {
        v.classList.remove('active');
    });

    // 2. Show this view
    document.getElementById('editorView').classList.add('active');

    // 3. Update content
    document.getElementById('terminalContent').innerHTML = `
        <div><span class="terminal-prompt">&gt;</span></div>
        <div><span class="terminal-cmd">command here</span></div>
    `;
}
```

## Before/After Pattern

```javascript
// Show "Before" state
async function runShowBefore() {
    document.getElementById('newElement').style.display = 'none';
}

// Show "After" state
async function runShowAfter() {
    document.getElementById('newElement').style.display = 'block';
}
```
