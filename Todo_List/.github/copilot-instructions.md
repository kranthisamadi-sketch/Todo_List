# Copilot instructions — Todo_List (small static project)

These notes help an AI coding agent be immediately productive in this workspace.
Keep edits small, focused and testable in the browser.

Key facts
- This repository is a small static front-end app (no build tooling):
  - HTML entry: `Todo_List/Todo_List.html`
  - Optional JS file: `Todo_List/Todo_List_JS.js` (same logic duplicated in the HTML)
  - Styles: `Todo_List/Todo_List_CSS.css`
- Persistence uses browser LocalStorage under the key `todoList`.
- Todo object shape used across the code: { text: string, uniqueNo: number }
- The UI relies on specific element ids: `todoItemsContainer`, `todoUserInput`, `addTodoButton`, `saveTodoButton`.

What to look for and preserve
- LocalStorage handling: guard against null/corrupt values before calling `JSON.parse`.
  - Example pattern in this repo: check `localStorage.getItem('todoList') === null` before parse and catch parse errors.
- When modifying DOM elements by id, be defensive: elements may be missing when code runs — check for null before using.
  - Example: `let el = document.getElementById('label1'); if (el) el.classList.toggle('checked');`
- Keep in-memory `todoList` and the DOM in sync. If you remove or modify a DOM item, also update the `todoList` array so Save writes expected data.

Developer workflows (how to run & test)
- No build step. To test quickly:
  - Open `Todo_List/Todo_List.html` directly in a browser (double-click) or serve the folder and open http://localhost:8000/Todo_List.html.
  - To serve locally (optional) using Python (PowerShell example):

```powershell
# from c:\JS_Projects\Todo_List
python -m http.server 8000
# then open http://localhost:8000/Todo_List.html in your browser
```

- Console debugging: open DevTools (F12) and check for parse errors or missing-element errors.

Conventions and patterns in this project
- Minimal, imperative DOM manipulation using vanilla JS (no frameworks). Modifications should follow the existing function-based approach:
  - createAndAppendTodo(todo) — creates DOM nodes and wires handlers
  - onAddTodo(), onDeleteTodo(id), onTodoStatusChange(checkboxId,labelId)
- IDs are generated using `uniqueNo` (e.g., `todo1`, `checkbox1`, `label1`). Maintain this naming when adding features.
- Persistence is explicit: `saveTodoButton` writes the in-memory array to localStorage. Changes to the array must be deliberate and consistent with DOM updates.

When editing
- Prefer small, defensive changes: add null checks, try/catch around JSON.parse, and keep `todoList` updated when items are removed.
- If you consolidate duplicated code (move inline script to `Todo_List_JS.js` or vice-versa), update both locations and keep the HTML script ordering so DOM elements exist before the script runs.
- Add unit tests only if a test harness is introduced — currently there is none; prefer manual browser checks.

Files to inspect for any change
- `Todo_List/Todo_List.html` — main entry and inline script (primary source of truth right now)
- `Todo_List/Todo_List_JS.js` — same logic duplicated; keep in sync or consolidate
- `Todo_List/Todo_List_CSS.css` — styling; safe to change without functional impact

If unsure
- Run the page in a browser and reproduce the issue before making changes.
- When changing persistence or data shape, update all code paths that build, read or write the `todoList` array.

If you make a change, add a one-line note in `CHANGELOG.md` (create the file if needed) describing the change.

End of instructions.
