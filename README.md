# To-Do App — Minimal Task Manager `doit.`

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-green)

A single-file, zero-dependency **To-Do App** with a dark, modern aesthetic (`doit.`). Tasks are stored in `localStorage`, so they persist across page reloads without any backend. Features priority levels, filters, progress tracking, and smooth animations — all in one `todo_app.html` file.

**Run:** Double-click `todo_app.html` → it works offline in any modern browser.

---

## ✨ Features

### Core
- **Add Task:** Modal with textarea + priority selector (Low / Medium / High) — saved to `localStorage` under `doit_tasks`
- **Toggle Done:** Click the circular checkbox → task marked done with strikethrough and opacity change
- **Delete Task:** Click the `×` icon to remove
- **Persistence:** All tasks survive refresh via `localStorage` (`JSON.parse` / `JSON.stringify`)

### Filters & Progress
- **Filters:** `All` / `Active` / `Done` / `🔴 High` / `🟡 Med` / `🟢 Low` — instant filtering via `currentFilter` state
- **Progress Bar:** Shows `done / total` percentage with gradient fill (`#c8f135` → `#f1c835`)
- **Task Count:** `X tasks remaining` label updates live
- **Empty State:** Friendly `📋 No tasks here` when filtered list is empty

### UI / UX
- **Design:** Dark theme (`#0d0d0d` bg, `#c8f135` accent), `Syne` + `DM Mono` fonts, noise texture overlay, glass blur header
- **Animations:** Slide-in for new tasks, scale + translate for modal, hover lifts
- **Responsive:** Collapses header padding and main margins on `480px`
- **Keyboard:** `Escape` to close modal, `Enter` to save (when modal open), auto-focus on input
- **Accessibility:** Semantic HTML, `escHtml` sanitization to prevent XSS

### Priority System
| Priority | Value | Color | Style |
|----------|-------|-------|-------|
| **High** | `high` | `#ff4d4d` on `rgba(255,77,77,0.15)` | `priority-high` |
| **Medium** | `med` | `#f1c835` on `rgba(241,200,53,0.15)` | `priority-med` |
| **Low** | `low` | `#c8f135` on `rgba(200,241,53,0.12)` | `priority-low` |

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|------------|
| **Markup** | HTML5 — semantic, single file |
| **Styling** | CSS3 — variables, flex, grid, backdrop-filter, keyframes, gradients |
| **Fonts** | Google Fonts: `Syne` (400/600/700/800), `DM Mono` (300/400/500) |
| **Logic** | Vanilla JavaScript (ES6) — no frameworks, no build step |
| **Storage** | `localStorage` (`doit_tasks` key) |

---

## 📁 Project Structure

```
to-do-app/
├── todo_app.html           # Entire app — HTML + CSS + JS in one file (16KB)
├── TodoApp.apk             # Optional Android build (if present in GIT folder)
└── README.md
```

> The app is intentionally **single-file** for portability. Open `todo_app.html` anywhere and it runs.

---

## 🚀 Getting Started

### Option 1: Open Directly (Recommended)
```bash
# No installation required
# Just double-click todo_app.html
# Or drag it into Chrome / Edge / Firefox
```

### Option 2: Local Server (for file:// restrictions)
```bash
# Python
python -m http.server 8000
# Then visit http://localhost:8000/todo_app.html

# Node
npx http-server -p 8000
```

### Option 3: VS Code Live Server
1. Install `Live Server` extension
2. Right-click `todo_app.html` → `Open with Live Server`

---

## 📸 Usage

1. Click **+ Add Task** (top-right) → modal opens
2. Type task description (e.g., `Review firewall logs`)
3. Select priority: `🟢 Low` / `🟡 Medium` / `🔴 High`
4. Click **Save Task** → task appears at top of list
5. **Toggle:** Click circle to mark done / undone
6. **Delete:** Click `×` on the right
7. **Filter:** Use tabs `All` / `Active` / `Done` / priority filters to narrow view
8. **Progress:** Watch bar fill as you complete tasks

### Data Persistence

Tasks are saved automatically:
```js
// Save
localStorage.setItem('doit_tasks', JSON.stringify(tasks));
// Load
let tasks = JSON.parse(localStorage.getItem('doit_tasks') || '[]');
```

To clear all tasks: Open DevTools → Console → `localStorage.clear()` → Refresh.

---

## 🎨 Customization

### Change Accent Color
Edit `:root` in `<style>`:
```css
:root {
  --accent: #c8f135;  /* lime — change to #00ff88, #ff4d4d, etc. */
  --accent2: #f1c835;
}
```

### Change App Title
Edit header and page title:
```html
<div class="logo">do<span>it.</span></div>
<h1 class="page-title">Your <span class="highlight">Tasks</span></h1>
```

### Add Categories
Extend the `select` and `getFiltered()` switch:
```html
<option value="work">💼 Work</option>
```
```js
case 'work': return tasks.filter(t => t.category === 'work');
```

---

## 🌐 Deployment

### GitHub Pages
1. Push `todo_app.html` to `to-do-app` repo (already done)
2. Go to **Settings → Pages** → Source: `main` → `/ (root)` → Save
3. Access at `https://kalai-alagan.github.io/to-do-app/todo_app.html`

### Netlify / Vercel
- Drag and drop `todo_app.html` → instant URL
- Or connect GitHub repo → deploy automatically on push

### Android (APK)
- The `TodoApp.apk` in `Downloads/GIT/` can be built via WebView wrapper (e.g., Capacitor / Cordova) wrapping `todo_app.html`

---

## 🔒 Security Notes

- User input is sanitized via `escHtml()` to prevent XSS:
  ```js
  function escHtml(s) {
    return s.replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;');
  }
  ```
- No backend, so no auth required — data stays in user's browser only.
- For multi-user sync, add a backend (Firebase / Supabase) and replace `localStorage`.

---

## 🤝 Contributing

1. Fork the repo
2. Branch: `git checkout -b feature/due-date`
3. Commit: `git commit -m "feat: add due date picker"`
4. Push and open a PR

---

## 📄 License

MIT License

---

## 👤 Author

**Kalai Alagan**
- GitHub: [@kalai-alagan](https://github.com/kalai-alagan)
- Email: kalaialagan174@gmail.com

---

> `doit.` — Minimal, fast, and stays out of your way.
