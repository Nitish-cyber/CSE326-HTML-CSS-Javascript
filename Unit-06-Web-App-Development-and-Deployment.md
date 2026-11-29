# Unit VI: Web Application Development & Deployment

[← Prev: Unit V](Unit-05-Interactive-Web-Development.md) · [🏠 Home](README.md) · [📂 Unit VI PPT](CSE326%20PPTs/UNIT%20-%206.pptx)

> [!NOTE]
> **Comprehensive Student Reading Guide + 30 Practice MCQs**  
> Aligned with `UNIT - 6.pptx`.

![Git Workflow & GitHub Pages](diagram-git-github-pages.svg)

---

## 1. Debugging Techniques & 3 Types of Errors
**Debugging** is the systematic process of finding, understanding, and fixing bugs in your code.
1. **Syntax Error:** Breaks language grammar (`let msg = "Hello;` — missing quote/parenthesis). File won't even parse/run.
2. **Runtime Error:** Grammar is valid, but code crashes while running (`ReferenceError`, `TypeError` reading `.name` of `null`, `RangeError`).
3. **Logical Error:** Runs without crashing, yet displays the **wrong result** (`price + qty` instead of `price * qty`).

```javascript
// Useful debugging helpers in Browser Console / JS:
const students = [{ name: "Aarav", marks: 85 }, { name: "Diya", marks: 92 }];
console.table(students); // Prints a neat table in DevTools Console!

function checkTotal(price, qty) {
  debugger; // Pauses execution here automatically when DevTools is open!
  return price * qty;
}
```

**Debugging Workflow:** Observe expected vs actual → Read error type & `file:line` stack trace → Inspect with `console.log()` / `console.table()` or breakpoints → Fix & re-test.

---

## 2. Browser Developer Tools (`F12` or `Ctrl + Shift + I` / Right-click → Inspect)
| DevTools Panel | What You Use It For |
|---|---|
| **Elements** | Inspect/test live HTML DOM, CSS rules (strikethrough = overridden by cascade!), and the **Box Model diagram**. *(Note: Edits here are temporary in memory — refresh resets them!)* |
| **Console** | Read JS errors, stack traces, `console.log()`, `console.error()`, and run JS tests |
| **Sources** | Set **breakpoints** (or use `debugger;` in JS) to pause code and **Step Over** / **Step Into** lines |
| **Network** | Check HTTP requests, `fetch()` payloads, and status codes (`200 OK`, `404 Not Found`, `500`) |
| **Application** | Inspect and clear `localStorage`, `sessionStorage`, and cookies |
| **Device Toolbar** | (`Ctrl + Shift + M`) Test mobile/tablet widths without a physical phone |
| **Performance / Lighthouse** | Measure FPS/rendering speed and audit Performance, Accessibility, Best Practices & SEO |

*(Tip: Enable **Preserve log** in Console/Network so logs don't vanish when a form reloads the page!)*

---

## 3. Error Handling (`try...catch...finally` & `throw`)
Error handling stops runtime crashes and displays friendly messages to users.

```javascript
function divide(a, b) {
  try {
    if (b === 0) {
      throw new Error("Cannot divide by zero"); // custom error
    }
    return a / b;
  } catch (err) {
    console.error(err.name, err.message); // Error Cannot divide by zero
    return null;
  } finally {
    console.log("Always runs!"); // runs whether error happened or not
  }
}
```
- **`err.name`** gives the error type (`ReferenceError`, `TypeError`, `SyntaxError`, `RangeError`); **`err.message`** gives the description.
- **`finally`** ALWAYS runs — ideal for hiding loading spinners.
- **Note:** `try...catch` catches runtime exceptions (like invalid `JSON.parse("{bad}")`), NOT parse-time `SyntaxError`s in the same script. Also, in `fetch()`, check `if (!res.ok) throw new Error(res.status);`.

---

## 4. Interactive UI, Client-Side Design & Code Organization
- **Event-Driven UI:** User acts (`click`, `input`, `submit`) → listener runs → updates state → re-renders DOM cleanly.
- **Live Search & Double-Submit Protection:**
```javascript
// 1. Live Search on 'input' event
searchInput.addEventListener("input", () => {
  const q = searchInput.value.trim().toLowerCase();
  const filtered = items.filter(item => item.toLowerCase().includes(q));
  listEl.textContent = filtered.length ? filtered.join(", ") : "No matching items found.";
});

// 2. Prevent double-click submits while fetch() runs
submitBtn.disabled = true;
try { await fetch("/api/order", { method: "POST" }); }
finally { submitBtn.disabled = false; }
```
- **Separation of Concerns & Folder Structure:** Keep HTML (`index.html`), CSS (`css/styles.css`), JS (`js/app.js`), and images (`assets/`) organized separately.
- **DRY (Don't Repeat Yourself):** Extract repeated code into small, single-purpose `camelCase` functions.
- **ES Modules (`export` / `import`):** Requires a local HTTP server (`localhost`) because browsers block modules over `file://` due to CORS.
```html
<!-- index.html -->
<script type="module" src="./js/app.js"></script>
```
```javascript
// utils.js -> app.js
export function formatName(name) { return name.trim(); }
import { formatName } from "./utils.js";
```

---

## 5. Website Performance & Best Practices
```html
<!-- Reserve space to prevent layout jump (CLS) + lazy-load off-screen images -->
<img src="./assets/banner.webp" width="800" height="400" loading="lazy" alt="Banner">

<!-- defer downloads in parallel and executes in order AFTER HTML parsing finishes -->
<script defer src="./js/app.js"></script>
```
- **Optimize Images:** Compress large photos, prefer modern **WebP** format, add `loading="lazy"`, and set `width`/`height` attributes (**CLS** prevention).
- **Minify & Defer vs Async:** Minifying removes extra whitespace/comments. `defer` waits for HTML parsing in order; `async` runs immediately when downloaded (out of order).
- **Avoid DOM Thrashing:** Never do `ul.innerHTML += ...` 500 times inside a loop — build once and insert after the loop.
- **Security & Quality:** Use `.textContent` for untrusted user/API text (prevents **XSS**), validate on the server too, serve over **HTTPS**, and test across browsers/viewports.

---

## 6. GitHub Repository Management & GitHub Pages
- **Git vs. GitHub:** **Git** is the local version-control tool installed on your computer; **GitHub** is the cloud website hosting Git repos for backup & collaboration.

```bash
git init                         # Start tracking folder with Git
git status                       # Check modified / untracked files
git add .                        # Stage all changes
git commit -m "Initial site"     # Save a snapshot commit
git push -u origin main          # Upload commits to GitHub
```
- `git clone` downloads a repo for the first time; `git pull` updates an existing local clone.
- **`.gitignore`** lists files/folders (like `node_modules/`, `.env`) that Git should NOT track.
- **Branches & Pull Requests (PR):** Build features on a separate branch and review via PR before merging into `main`.

### Hosting Live with GitHub Pages
- **GitHub Pages** hosts static **HTML, CSS, and client-side JS** sites for free over **HTTPS** (`Settings → Pages → select branch & folder`).
```html
<!-- WORKS on GitHub Pages project sites (relative path + matching lowercase!) -->
<link rel="stylesheet" href="./css/style.css">
<img src="./assets/logo.png" alt="Logo">

<!-- FAILS on project sites (leading / misses /repo-name/, uppercase mismatch 404s on Linux!) -->
<link rel="stylesheet" href="/css/style.css">
<img src="Assets/Logo.PNG" alt="Logo">
```

---

## 7. Improving Web Applications with GitHub Copilot
- **GitHub Copilot** is an AI coding assistant in VS Code that suggests completions (press **`Tab`** to accept, **`Esc`** to dismiss), explains errors, refactors messy code, and writes test cases.
- **Effective Prompting:** Give clear context, goal, and constraints (e.g., exact error message + surrounding HTML/JS).
- **Developer Responsibility:** AI suggestions can be wrong, outdated, or insecure — **always read, understand, and test** every line in the browser/Node.js, and **never** share passwords or private API keys in prompts or client code!

> [!IMPORTANT]
> **Top 5 Unit VI Exam Traps:**
> 1. **Elements edits are temporary:** Refreshing the browser discards CSS/DOM tweaks made in DevTools.
> 2. **Logical vs Syntax error:** Logical errors run without crashing but give wrong math/output.
> 3. **`finally` always runs:** Ideal for cleanup like hiding loading spinners or re-enabling submit buttons.
> 4. **`git clone` vs `git pull`:** `clone` downloads the first time; `pull` updates an existing local repo.
> 5. **GitHub Pages 404s:** Need `index.html` at root, **relative paths** (`./css/style.css`), and **exact case** filenames!

---

## Practice MCQs (30 Questions — Based Strictly on This Reading Material)

1. A shopping cart calculates `price + qty` instead of `price * qty`. The page does not crash, but shows the wrong total. What type of error is this?
   - A. Syntax error
   - B. Runtime error
   - C. Logical error
   - D. Network error

2. Which error type prevents a JavaScript file from even parsing or starting execution?
   - A. Logical error
   - B. Syntax error
   - C. Network 404
   - D. CSS cascade error

3. Which keyboard shortcut opens Browser Developer Tools on Windows?
   - A. `Ctrl + S`
   - B. `F12` (or `Ctrl + Shift + I`)
   - C. `Alt + Tab`
   - D. `Ctrl + P`

4. If you edit a CSS color in the DevTools **Elements** panel and then refresh the page, what happens?
   - A. The edit is saved permanently to your `.css` file
   - B. The edit disappears because DevTools edits only modify the browser's temporary in-memory copy
   - C. GitHub commits the change
   - D. The browser crashes

5. In the DevTools Elements Styles pane, what does a CSS property with a strikethrough line mean?
   - A. It was overridden by another rule with higher specificity or later source order
   - B. It is a syntax error
   - C. It is a JavaScript variable
   - D. It is deprecated HTML

6. Which DevTools panel lets you set **breakpoints** and step through JavaScript line by line?
   - A. Elements
   - B. Network
   - C. Sources
   - D. Application

7. A `fetch()` request or image fails with `404 Not Found`. Which DevTools panel shows every HTTP request and status code?
   - A. Console
   - B. Network
   - C. Elements
   - D. Performance

8. Which DevTools panel lets you inspect and clear `localStorage` and `sessionStorage`?
   - A. Sources
   - B. Application
   - C. Elements
   - D. Lighthouse

9. Which DevTools setting keeps Console and Network logs visible even when a form submission reloads the page?
   - A. Offline mode
   - B. Preserve log
   - C. Device Toolbar
   - D. Minify

10. Which DevTools tool scores a webpage on Performance, Accessibility, Best Practices, and SEO?
    - A. Lighthouse
    - B. Elements
    - C. Application
    - D. Breakpoints

11. In `try { ... } catch (err) { ... } finally { ... }`, when does the `finally` block run?
    - A. Only if an error occurred
    - B. Only if no error occurred
    - C. ALWAYS, whether an error occurred or not
    - D. Never

12. Which two properties of an `Error` object `err` store its error type and message?
    - A. `err.type` and `err.text`
    - B. `err.name` and `err.message`
    - C. `err.code` and `err.desc`
    - D. `err.id` and `err.body`

13. Which statement creates and throws a custom validation error when `b === 0`?
    - A. `raise new Error("Zero");`
    - B. `throw new Error("Zero");`
    - C. `catch new Error("Zero");`
    - D. `return Error("Zero");`

14. Which event should a Live Search `<input>` listen to so results update as the user types each letter?
    - A. `submit`
    - B. `input`
    - C. `load`
    - D. `ended`

15. How can you prevent accidental double form submissions while an async `fetch()` request is running?
    - A. Disable the submit button (`btn.disabled = true`) until `finally` re-enables it
    - B. Hide `<body>`
    - C. Reload the page immediately
    - D. Delete `<form>`

16. What does the **DRY** principle stand for in code organization?
    - A. Debug Repeatedly Yearly
    - B. Don't Repeat Yourself
    - C. Deploy Ready Yesterday
    - D. Data Returns Yield

17. Which `<script>` attribute enables ES Modules (`import` / `export`) in the browser?
    - A. `mode="module"`
    - B. `type="module"`
    - C. `import="true"`
    - D. `defer="module"`

18. Why might `<script type="module">` fail when opening an HTML file directly via `file:///...`?
    - A. Browsers block ES module imports over `file://` due to CORS; use a local server (`localhost`)
    - B. `type="module"` only works on Linux
    - C. HTML5 forbids `<script>` in `<body>`
    - D. Modules require `var`

19. How does `<script defer src="app.js"></script>` differ from `<script async src="app.js"></script>`?
    - A. `defer` runs in order AFTER HTML parsing finishes; `async` runs immediately upon download (out of order)
    - B. `async` waits for HTML parsing; `defer` blocks parsing
    - C. Both block HTML parsing
    - D. They are identical

20. Why is updating `ul.innerHTML += ...` 500 times inside a loop bad for performance?
    - A. It causes 500 repeated DOM re-parses and reflows; build once and insert after the loop
    - B. `innerHTML` only supports 10 items
    - C. Loops cannot modify `<ul>`
    - D. It disables HTTPS

21. Why is specifying `width` and `height` on `<img>` tags recommended for performance/UX?
    - A. It shrinks file size
    - B. It reserves space before the image loads, preventing layout jumping (CLS)
    - C. It converts JPEG to SVG
    - D. It disables `alt` text

22. What is the difference between **Git** and **GitHub**?
    - A. They are the exact same program
    - B. Git is the local version-control tool; GitHub is the cloud platform hosting Git repositories
    - C. GitHub runs locally offline; Git is only a website
    - D. Git is only for CSS

23. Which two Git commands stage all changes and save a snapshot commit?
    - A. `git save` and `git push`
    - B. `git add .` and `git commit -m "message"`
    - C. `git init` and `git status`
    - D. `git clone` and `git pull`

24. What is the difference between `git clone` and `git pull`?
    - A. `git clone` downloads a repo for the first time; `git pull` updates an existing local repo
    - B. `git pull` creates a new empty repo
    - C. `git clone` uploads commits to GitHub
    - D. They are identical

25. Which file tells Git which files or folders (like `node_modules/` or `.env`) NOT to track?
    - A. `README.md`
    - B. `.gitignore`
    - C. `.gitexclude`
    - D. `index.html`

26. What types of websites can be hosted for free on **GitHub Pages**?
    - A. Static HTML, CSS, and client-side JavaScript websites
    - B. PHP and MySQL backends
    - C. Python Django servers
    - D. Java Spring Boot databases

27. Why did a student's GitHub Pages site work locally at `localhost` but show a `404` for `<img src="Images/Logo.PNG">` online?
    - A. GitHub Pages blocks PNG files
    - B. GitHub Pages runs on case-sensitive Linux servers (`Images/Logo.PNG` ≠ `images/logo.png`)
    - C. Images cannot be placed in folders
    - D. `alt` text was missing

28. Why should you use relative paths (`./css/style.css`) instead of root-absolute paths (`/css/style.css`) on GitHub Pages project sites?
    - A. Project sites live under `/repo-name/`, so `/css/style.css` misses the repo subfolder
    - B. Slashes are invalid in HTML
    - C. GitHub Pages forbids `.css` files
    - D. Relative paths run JavaScript faster

29. In VS Code, which key accepts an inline suggestion from **GitHub Copilot**, and which dismisses it?
    - A. `Enter` accepts; `Space` dismisses
    - B. `Tab` accepts; `Esc` dismisses
    - C. `Ctrl + C` accepts; `F12` dismisses
    - D. `Shift` accepts; `Alt` dismisses

30. Who is responsible for reviewing, testing, and verifying code generated by GitHub Copilot?
    - A. GitHub automatically guarantees 0 bugs
    - B. The human developer — always read, test, and never share passwords/API keys
    - C. The browser compiler
    - D. Nobody

<details>
<summary><strong>Click to View Answer Key &amp; Explanations (Unit VI)</strong></summary>

1. **C** — Code runs without crashing but computes the wrong formula → Logical error.
2. **B** — Syntax errors prevent the script from parsing/starting.
3. **B** — `F12` or `Ctrl + Shift + I` opens Browser DevTools on Windows.
4. **B** — DevTools Elements edits are temporary in-memory changes.
5. **A** — Strikethrough shows a valid CSS rule overridden by higher specificity or later source order.
6. **C** — The **Sources** panel lets you set breakpoints and step through JS.
7. **B** — The **Network** panel records all HTTP requests, status codes, and payloads.
8. **B** — The **Application** panel inspects `localStorage`, `sessionStorage`, and cookies.
9. **B** — **Preserve log** keeps Console/Network entries across page reloads.
10. **A** — **Lighthouse** audits Performance, Accessibility, Best Practices, and SEO.
11. **C** — `finally` always runs after `try`/`catch`.
12. **B** — `err.name` and `err.message`.
13. **B** — `throw new Error("...")` throws a custom error.
14. **B** — The `input` event fires on every keystroke.
15. **A** — Disabling the submit button prevents duplicate clicks while `fetch()` runs.
16. **B** — **DRY** = Don't Repeat Yourself.
17. **B** — `<script type="module" src="...">` enables ES Modules.
18. **A** — ES Modules require HTTP/HTTPS (`localhost`) due to `file://` CORS restrictions.
19. **A** — `defer` preserves order and executes after HTML parsing; `async` runs immediately when downloaded.
20. **A** — Repeated `innerHTML +=` inside a loop forces repeated DOM re-parsing/reflows.
21. **B** — Setting `width`/`height` reserves image space and prevents Cumulative Layout Shift (CLS).
22. **B** — Git is local version control; GitHub is the online hosting platform.
23. **B** — `git add .` stages changes and `git commit -m "..."` saves the snapshot.
24. **A** — `clone` copies a repo initially; `pull` updates an existing local clone.
25. **B** — `.gitignore` excludes specified files/folders from Git tracking.
26. **A** — GitHub Pages hosts static HTML, CSS, and client-side JS sites over HTTPS.
27. **B** — Linux servers (used by GitHub Pages) are strictly case-sensitive.
28. **A** — Leading `/` skips the `/repo-name/` subpath on GitHub Pages project sites.
29. **B** — `Tab` accepts Copilot inline suggestions; `Esc` dismisses them.
30. **B** — Developers must always review, test, and verify AI-generated code and protect secrets.

</details>

---

[← Prev: Unit V](Unit-05-Interactive-Web-Development.md) · [🏠 Home](README.md)
