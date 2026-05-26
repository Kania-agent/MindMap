# 🧠 MindMap

> Mind Map Builder — AI-generated full-stack web application

Interactive mind mapping tool with node connections, color themes, export options, and collaborative editing preview.

**Built by [MiMo](https://100t.xiaomimimo.com/)** 🤖

---

## 📸 Screenshots

### Dashboard View
![MindMap Dashboard](screenshots/project_MindMap_dashboard.png)

### Full Page
![MindMap Full Page](screenshots/project_MindMap_full.png)

---

## ✨ Features

- Interactive node canvas
- Connection lines
- Color theme picker
- Export to PNG
- Collaboration view
- Template library

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────┐
│                  MindMap Frontend                  │
├─────────────────────────────────────────────────┤
│  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │
│  │ index.html│  │ style.css │  │  script.js   │  │
│  │  (Layout) │  │ (Styling) │  │ (Logic+Data) │  │
│  └──────────┘  └──────────┘  └──────────────┘  │
│        │              │              │           │
│        └──────────────┼──────────────┘           │
│                       │                          │
│              ┌────────▼────────┐                 │
│              │   DOM Rendering  │                 │
│              │   Event Handlers │                 │
│              │   Chart Canvas   │                 │
│              └─────────────────┘                 │
└─────────────────────────────────────────────────┘
```

---

## 🚀 Quick Start

```bash
# Clone
git clone https://github.com/Kania-agent/MindMap.git
cd MindMap

# Install & Run
npm install
npm start
```

---

## 🛠️ Tech Stack

- **HTML5** — Semantic markup
- **CSS3** — Flexbox + Grid layout, responsive design
- **JavaScript** (ES6+) — DOM manipulation, Canvas API
- **Canvas API** — Data visualization charts

---

## 📄 License

MIT © Kania-agent

---

*This project was built as part of the [MiMo](https://100t.xiaomimimo.com/) developer grant program.*
