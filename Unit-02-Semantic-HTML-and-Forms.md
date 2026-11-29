# Unit II: Semantic HTML and Forms

[← Prev: Unit I](Unit-01-HTML-Fundamentals.md) · [🏠 Home](README.md) · [📂 Unit II PPT](CSE326%20PPTs/Semantic_HTML_Page_Structure_Layout_Accessibility.pptx) · [Next: Unit III →](Unit-03-CSS-Cascading-Style-Sheets.md)

> [!NOTE]
> **Comprehensive Student Reading Guide + 30 Practice MCQs**  
> Aligned with `Semantic_HTML_Page_Structure_Layout_Accessibility.pptx` & `CSE326_HTML_Logical_Semantic_TAGS UNIT2  pptx.pptx`.

![Semantic HTML Layout](diagram-semantic-layout.svg)

---

## 1. What is Semantic HTML?
- **Semantic HTML** uses tags whose names clearly describe the **meaning and role** of the content (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`).
- **Non-semantic tags** like `<div>` (block) and `<span>` (inline) give NO clue about what is inside them.
- **Why use Semantic HTML?** It makes code easier to read, helps **search engines (SEO)**, and lets **screen readers** jump directly to page landmarks.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>College Portal</title>
</head>
<body>
  <header>
    <h1>School of Computing and AI</h1>
    <nav aria-label="Main Navigation">
      <a href="index.html">Home</a>
      <a href="courses.html">Courses</a>
      <a href="contact.html">Contact</a>
    </nav>
  </header>

  <main>
    <section>
      <h2>Latest News</h2>
      <article>
        <h3>AI Workshop</h3>
        <p>Held on <time datetime="2026-11-29">Nov 29, 2026</time>.</p>
      </article>
    </section>

    <aside>
      <h2>Quick Links</h2>
      <a href="#">Admissions</a>
    </aside>
  </main>

  <footer>
    <address>Contact: info@college.edu</address>
    <p>&copy; 2026 My College</p>
  </footer>
</body>
</html>
```

### Semantic Tag Cheat Sheet
| Tag | Purpose |
|---|---|
| `<header>` | Top introductory content (logo, title, menu) inside `<body>` — NOT the same as `<head>`! |
| `<nav>` | Section of major navigation links |
| `<main>` | Dominant, unique central content of the page (use **only ONE** visible `<main>`) |
| `<section>` | Thematic grouping of related content (usually has a heading) |
| `<article>` | Self-contained, independent content (blog post, news card, product card) |
| `<aside>` | Content tangentially related to main content (sidebar, quick links) |
| `<footer>` | Copyright, author, and contact links at the bottom of a page or section |
| `<figure>` & `<figcaption>` | Self-contained illustration/diagram with its caption |
| `<address>` | Contact info for the page or article author |
| `<time datetime="...">` | Machine-readable date/time |
| `<details>` & `<summary>` | Native collapsible accordion widget (works with zero JavaScript!) |

---

## 2. Web Accessibility Fundamentals (WCAG & ARIA)
**Web Accessibility (`a11y`)** means building websites so everyone — including blind users on screen readers and keyboard-only users (`Tab` + `Enter`) — can use them.
- **W3C WCAG 4 Principles (POUR):** **P**erceivable, **O**perable, **U**nderstandable, **R**obust.

**Core Accessibility Rules from Class:**
1. Set `<html lang="en">` so screen readers use the right voice/pronunciation.
2. Follow logical heading levels (`<h1>` → `<h2>` → `<h3>`); never skip levels just to change font size (use CSS for size).
3. Add meaningful `alt` text on informative `<img>` tags; use `alt=""` (empty string) for purely decorative images so screen readers skip them.
4. Connect `<label for="id">` with `<input id="id">`. Never rely on `placeholder` alone because placeholders disappear when typing!
5. Prefer **native HTML controls** (`<button>`, `<input>`, `<select>`) over clickable `<div>` elements (`<button>` already supports `Tab`, `Enter`, and `Space`!).
6. Maintain good text-to-background color contrast and never hide keyboard `:focus` outlines without a visible replacement.
7. Use **`aria-label`** when extra screen-reader description is needed, and **`aria-live="polite"`** for dynamic status updates.

```html
<!-- Accessible Image & Form Control -->
<img src="lab.jpg" alt="Students working in a computer laboratory">

<label for="email">Email Address:</label>
<input type="email" id="email" name="email" placeholder="name@college.edu">
<button type="submit">Register</button>
```

---

## 3. HTML Forms & Form Controls
Forms collect user input inside `<form action="..." method="...">`:
- **`action`**: URL where the form data is sent.
- **`method="get"`**: Appends form data to the URL (good for search forms and bookmarks; NOT for passwords).
- **`method="post"`**: Sends data inside the HTTP request body (used for logins, registration, sensitive or large data).
- **`enctype="multipart/form-data"`**: Required on `POST` forms when uploading files (`<input type="file">`).
- **`name` attribute**: Every input MUST have a `name` attribute for its `name=value` pair to be submitted!

### Common Form Controls & Input Types
```html
<form action="/register" method="post">
  <label for="name">Full Name:</label>
  <input type="text" id="name" name="fullname" required minlength="3" autofocus><br><br>

  <label for="pw">Password:</label>
  <input type="password" id="pw" name="password" required><br><br>

  <label for="dob">Date of Birth:</label>
  <input type="date" id="dob" name="dob"><br><br>

  <label for="age">Age (16–60):</label>
  <input type="number" id="age" name="age" min="16" max="60" step="1"><br><br>

  <!-- Radio Buttons: SAME name="gender" means only ONE can be selected! -->
  <fieldset>
    <legend>Gender</legend>
    <input type="radio" id="male" name="gender" value="male" checked>
    <label for="male">Male</label>
    <input type="radio" id="female" name="gender" value="female">
    <label for="female">Female</label>
  </fieldset><br>

  <!-- Checkboxes: independent multi-select -->
  <input type="checkbox" id="terms" name="terms" required>
  <label for="terms">I agree to terms</label><br><br>

  <!-- Dropdown List -->
  <label for="course">Course:</label>
  <select id="course" name="course">
    <optgroup label="Core">
      <option value="cse326" selected>CSE326 Internet Programming</option>
    </optgroup>
  </select><br><br>

  <!-- Multi-line text -->
  <label for="bio">Comments:</label><br>
  <textarea id="bio" name="bio" rows="3" cols="30"></textarea><br><br>

  <button type="submit">Submit</button>
  <button type="reset">Clear</button>
</form>
```

### Native Accordion (`<details>` + `<summary>`) & Autocomplete (`<datalist>`)
```html
<details>
  <summary>Click to view Exam Instructions</summary>
  <p>Bring your university ID card. No JavaScript needed for this toggle!</p>
</details>

<label for="cityInput">Choose City:</label>
<input id="cityInput" list="cities" name="city" placeholder="Type or select...">
<datalist id="cities">
  <option value="Jalandhar">
  <option value="Delhi">
  <option value="Bengaluru">
</datalist>
```

> [!WARNING]
> **Common Form Traps:**
> - **`readonly` vs `disabled`:** `readonly` values **ARE submitted** with the form; `disabled` values are **NOT submitted**.
> - **Default `<button>` inside `<form>`:** Defaults to `type="submit"`! Always write `type="button"` for non-submit buttons.
> - **Radio buttons:** Must share the **exact same `name`** attribute so only one choice can be selected.

---

## 4. Built-in HTML5 Form Validation
HTML5 validates inputs automatically before submitting:
```html
<form action="/verify" method="post">
  <label for="pin">6-Digit PIN:</label>
  <input type="text" id="pin" name="pin" pattern="[0-9]{6}" title="Enter 6 digits" required>

  <label for="code">Read-only Code:</label>
  <input type="text" id="code" name="code" value="CSE326" readonly>
  <button type="submit">Verify</button>
</form>
```
- **`required`** — Field cannot be left blank.
- **`minlength` / `maxlength`** — Minimum and maximum **text character length**.
- **`min` / `max` / `step`** — Numeric/date bounds and allowed step increments.
- **`pattern="[0-9]{6}"`** — Input must match the Regular Expression (pair with `title="Enter 6 digits"` so browsers show a helpful hint!).
- **`novalidate`** — Placed on `<form>` to skip built-in browser validation when using custom JS validation.

> [!IMPORTANT]
> Client-side HTML5/JS validation improves user experience, but **server-side validation is always required** because client checks can be bypassed!

---

## 5. Tables & Data Representation (`<table>`)
Use `<table>` ONLY for **tabular data** (marks, schedules, prices) — NEVER for webpage layout (use CSS Flexbox/Grid for layout!).

```html
<table border="1">
  <caption>CSE326 Student Marks</caption>
  <thead>
    <tr>
      <th rowspan="2" scope="col">Student Name</th>
      <th colspan="2" scope="colgroup">Marks</th>
    </tr>
    <tr>
      <th scope="col">Mid Term</th>
      <th scope="col">End Term</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Aarav</td>
      <td>44</td>
      <td>48</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <td>Total Students</td>
      <td colspan="2">1</td>
    </tr>
  </tfoot>
</table>
```
**What each part does:**
- `<caption>` — Accessible title placed first inside `<table>`.
- `<thead>`, `<tbody>`, `<tfoot>` — Group header, body, and summary rows.
- `<tr>` = Table Row | `<th>` = Header Cell (bold, centered) | `<td>` = Data Cell.
- **`colspan="2"`** — Merges a cell across 2 **columns** horizontally.
- **`rowspan="2"`** — Merges a cell across 2 **rows** vertically.
- `scope="col"` / `scope="row"` — Tells screen readers whether a `<th>` labels a column or row.

---

## 6. Responsive Content Structuring
HTML sets up clean structure so CSS can adapt it to phones, tablets, and desktops:
```html
<!-- Responsive Art-Direction Image -->
<picture>
  <source media="(min-width: 800px)" srcset="banner-wide.jpg">
  <img src="banner-mobile.jpg" alt="Course Banner">
</picture>

<!-- Scrollable Wrapper for Wide Tables on Mobile -->
<div style="overflow-x: auto;">
  <table><!-- wide data columns --></table>
</div>
```
- Always include `<meta name="viewport" content="width=device-width, initial-scale=1.0">`.
- Keep HTML order logical (`header` → `main` → `aside` → `footer`) so mobile stacked layouts show main content before sidebars.

> [!TIP]
> **Top 5 Unit II Exam Traps:**
> 1. `<header>` is inside `<body>` (visible); `<head>` holds metadata (invisible).
> 2. Decorative images use **`alt=""`**, while meaningful images need descriptive `alt` text.
> 3. `<label for="x">` connects to `<input id="x">` (never rely on `placeholder` alone!).
> 4. File uploads require `method="post"` and **`enctype="multipart/form-data"`**.
> 5. `colspan` merges columns horizontally; `rowspan` merges rows vertically.

---

## Practice MCQs (30 Questions — Based Strictly on This Reading Material)

1. What is the main purpose of Semantic HTML?
   - A. To add colors and borders automatically
   - B. To use tags whose names clearly describe the meaning and role of the content
   - C. To replace JavaScript
   - D. To hide content from search engines

2. Which pair contains ONLY non-semantic generic container tags?
   - A. `<header>` and `<footer>`
   - B. `<div>` and `<span>`
   - C. `<main>` and `<nav>`
   - D. `<article>` and `<section>`

3. How does `<header>` differ from `<head>`?
   - A. `<header>` is visible introductory content inside `<body>`; `<head>` holds page metadata not shown on screen
   - B. `<head>` goes inside `<footer>`
   - C. Both go inside `<head>`
   - D. They are identical

4. How many visible `<main>` elements should a single HTML webpage normally have?
   - A. One per `<p>` tag
   - B. Exactly one visible `<main>`
   - C. At least three
   - D. Zero

5. Which semantic tag is best suited for an independent, self-contained blog post or news card?
   - A. `<aside>`
   - B. `<article>`
   - C. `<span>`
   - D. `<nav>`

6. Which tag is best for a sidebar containing "Quick Links" or related notices?
   - A. `<main>`
   - B. `<aside>`
   - C. `<header>`
   - D. `<caption>`

7. Which pair of HTML5 tags creates a native collapsible accordion without JavaScript?
   - A. `<section>` and `<article>`
   - B. `<details>` and `<summary>`
   - C. `<figure>` and `<figcaption>`
   - D. `<fieldset>` and `<legend>`

8. What are the 4 principles of WCAG represented by POUR?
   - A. Public, Open, Unified, Ready
   - B. Perceivable, Operable, Understandable, Robust
   - C. Private, Organized, Usable, Reliable
   - D. Portable, Output, User, Responsive

9. If an `<img>` is purely decorative and adds no meaning, what should its `alt` attribute be?
   - A. Omit `alt` completely
   - B. `alt=""` (empty string)
   - C. `alt="image.jpg"`
   - D. `alt="photo"`

10. How do you properly connect a `<label>` to an `<input>` for accessibility?
    - A. Match `<label class="...">` with `<input class="...">`
    - B. Match `<label for="id">` with `<input id="id">`
    - C. Use `placeholder` without `<label>`
    - D. Put `<label>` inside `<footer>`

11. Why is `<button>` preferred over `<div onclick="...">` for clickable actions?
    - A. `<div>` cannot hold text
    - B. `<button>` natively supports keyboard `Tab`, `Enter`, and `Space`
    - C. `<button>` removes the need for `<!DOCTYPE html>`
    - D. `<div>` cannot be styled with CSS

12. Why should you NOT rely on `placeholder` alone instead of a `<label>`?
    - A. Placeholders cannot show text
    - B. Placeholders disappear as soon as the user starts typing
    - C. Placeholders block form submission
    - D. Placeholders only work on `type="number"`

13. Which `<form>` method sends data inside the HTTP request body (suitable for passwords) rather than appending it to the URL?
    - A. `method="get"`
    - B. `method="post"`
    - C. `method="url"`
    - D. `method="query"`

14. Which attribute must be present on an `<input>` for its `name=value` data to be included on form submission?
    - A. `placeholder`
    - B. `name`
    - C. `title`
    - D. `class`

15. How do you group radio buttons so the user can select ONLY ONE option at a time?
    - A. Give them all the same `id`
    - B. Give them all the same `name` attribute
    - C. Give them all the same `value`
    - D. Put them in separate `<form>` elements

16. Which `<form>` `enctype` is required when uploading a file using `<input type="file">`?
    - A. `text/plain`
    - B. `multipart/form-data`
    - C. `application/json`
    - D. `file/upload`

17. What is the difference between `readonly` and `disabled` on a form input when the form is submitted?
    - A. Both are submitted
    - B. `readonly` IS submitted; `disabled` is NOT submitted
    - C. `disabled` IS submitted; `readonly` is NOT submitted
    - D. Neither can display text

18. Which attribute pre-selects a checkbox or radio button, vs pre-selecting an `<option>` inside `<select>`?
    - A. `checked` for checkbox/radio; `selected` for `<option>`
    - B. `selected` for checkbox/radio; `checked` for `<option>`
    - C. `default` for both
    - D. `active` for both

19. Inside a `<form>`, what happens when a user clicks `<button>Help</button>` that has NO `type` attribute?
    - A. Nothing happens
    - B. It acts as `type="submit"` by default and submits the form
    - C. It clears all inputs
    - D. It throws a syntax error

20. Which HTML5 element provides autocomplete suggestions for an `<input>` while still allowing custom typing?
    - A. `<select>`
    - B. `<datalist>`
    - C. `<fieldset>`
    - D. `<textarea>`

21. Which pair of attributes limits the number of characters in a text input vs numeric bounds on a number input?
    - A. `min`/`max` for text; `minlength`/`maxlength` for numbers
    - B. `minlength`/`maxlength` for text; `min`/`max` for numbers
    - C. `size`/`limit` for both
    - D. `pattern`/`step` for text

22. Which HTML5 attribute validates an `<input>` against a regular expression (like `[0-9]{6}`)?
    - A. `regex`
    - B. `pattern`
    - C. `validate`
    - D. `match`

23. Which attribute on `<form>` disables built-in browser validation so custom JS validation can run instead?
    - A. `skipcheck`
    - B. `novalidate`
    - C. `disabled`
    - D. `readonly`

24. Why is server-side validation still necessary even when HTML5 validation (`required`, `pattern`) is used?
    - A. HTML5 validation only checks numbers
    - B. Client-side validation can be bypassed, so the server must verify untrusted input
    - C. Browsers ignore `required`
    - D. Server validation makes CSS load faster

25. Which tag should appear first inside `<table>` to give the table an accessible title?
    - A. `<title>`
    - B. `<caption>`
    - C. `<legend>`
    - D. `<summary>`

26. How do `colspan` and `rowspan` differ in an HTML table?
    - A. `colspan` merges columns horizontally; `rowspan` merges rows vertically
    - B. `rowspan` merges columns horizontally; `colspan` merges rows vertically
    - C. Both merge rows vertically
    - D. Both delete empty cells

27. Which attribute on `<th>` tells screen readers whether the header applies to a column or a row?
    - A. `span`
    - B. `scope` (`col` or `row`)
    - C. `for`
    - D. `name`

28. Why should `<table>` NOT be used for overall webpage layout?
    - A. Tables cannot contain text
    - B. Tables are meant only for tabular data; CSS Flexbox/Grid handle layout better for accessibility and responsiveness
    - C. Tables are deprecated in HTML5
    - D. Tables cannot have borders

29. Which HTML5 element serves different image files based on screen size (`<source media="...">`)?
    - A. `<figure>`
    - B. `<picture>`
    - C. `<canvas>`
    - D. `<aside>`

30. How can a wide data table be prevented from breaking mobile page width?
    - A. Remove `<thead>`
    - B. Wrap the table in `<div style="overflow-x: auto;">`
    - C. Replace `<td>` with `<br>`
    - D. Remove `<caption>`

<details>
<summary><strong>Click to View Answer Key &amp; Explanations (Unit II)</strong></summary>

1. **B** — Semantic tags describe the meaning and role of content.
2. **B** — `<div>` and `<span>` are non-semantic generic containers.
3. **A** — `<header>` is visible inside `<body>`; `<head>` holds metadata.
4. **B** — Use only one visible `<main>` per page.
5. **B** — `<article>` represents self-contained, independent content.
6. **B** — `<aside>` holds sidebar or related supplementary content.
7. **B** — `<details>` and `<summary>` create a native accordion without JS.
8. **B** — Perceivable, Operable, Understandable, Robust.
9. **B** — Decorative images use `alt=""` so screen readers skip them.
10. **B** — `<label for="id">` connects to `<input id="id">`.
11. **B** — Native `<button>` includes `Tab`, `Enter`, and `Space` keyboard support.
12. **B** — Placeholders vanish as soon as typing begins.
13. **B** — `POST` sends data in the HTTP request body; `GET` puts it in the URL.
14. **B** — Inputs need a `name` attribute to be submitted.
15. **B** — Sharing the same `name` groups radio buttons so only one can be picked.
16. **B** — File uploads require `enctype="multipart/form-data"`.
17. **B** — `readonly` submits its value; `disabled` does not.
18. **A** — `checked` for checkbox/radio; `selected` for `<option>`.
19. **B** — `<button>` inside `<form>` defaults to `type="submit"`.
20. **B** — `<datalist>` supplies autocomplete options while permitting custom input.
21. **B** — `minlength`/`maxlength` limit character count; `min`/`max` limit numbers/dates.
22. **B** — `pattern` validates input against a regex.
23. **B** — `<form novalidate>` disables built-in browser validation.
24. **B** — Client checks can be bypassed, so server-side validation is essential for security.
25. **B** — `<caption>` gives the table a visible, accessible title.
26. **A** — `colspan` merges horizontally across columns; `rowspan` merges vertically across rows.
27. **B** — `scope="col"` or `scope="row"` links `<th>` headers to data cells.
28. **B** — Tables are for tabular data; CSS Flexbox/Grid handle layout.
29. **B** — `<picture>` + `<source media="...">` handles responsive art direction.
30. **B** — `overflow-x: auto` allows horizontal scrolling inside the table wrapper only.

</details>

---

[← Prev: Unit I](Unit-01-HTML-Fundamentals.md) · [🏠 Home](README.md) · [Next: Unit III →](Unit-03-CSS-Cascading-Style-Sheets.md)
