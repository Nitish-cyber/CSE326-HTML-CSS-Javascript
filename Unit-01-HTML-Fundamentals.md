# Unit I: HTML Fundamentals

[🏠 Home](README.md) · [📂 Unit I PPT](CSE326%20PPTs/UNIT%201%20CSE326%20PPT.pptx) · [Next: Unit II →](Unit-02-Semantic-HTML-and-Forms.md)

> [!NOTE]
> **Comprehensive Student Reading Guide + 30 Practice MCQs**  
> Aligned with `UNIT 1 CSE326 PPT.pptx` & `CSE326_HTML_Logical_Semantic_TAGS UNIT2  pptx.pptx`.

![Client-Server & Web Triad](diagram-web-triad.svg)

---

## 1. The 3 Building Blocks of the Web
Every modern webpage uses three core technologies working together:
- **HTML (Structure)** — *"What is on the page?"* Headings, paragraphs, images, links, forms, tables.
- **CSS (Presentation)** — *"How does it look?"* Colors, fonts, spacing, Flexbox, Grid, animations.
- **JavaScript (Behavior)** — *"What does it do?"* Button clicks, form checks, dynamic updates.

**Classroom Analogies:**
- **House Analogy:** HTML = Building structure | CSS = Wall paint & decor | JavaScript = Electricals & appliances.
- **Car Analogy:** HTML = Car body/skeleton | CSS = Paint & design | JavaScript = Engine & controls.

---

## 2. How Client-Server Architecture Works
When you open a website in Chrome or Firefox:
1. You enter a URL like `https://www.example.com/index.html`.
2. **DNS (Domain Name System)** converts the website name into an IP address.
3. Your **Browser (Client)** sends an **HTTP/HTTPS Request** (`GET`) to the **Web Server**.
4. The **Web Server** sends back an **HTTP Response** containing the HTML, CSS, and JS files (HTTP uses **port 80**; secure encrypted HTTPS uses **port 443**; `404` means file Not Found).
5. The browser renders the visual webpage on your screen.

---

## 3. What is HTML? (Tags, Elements, Nesting & Void Tags)
- **HTML** stands for **HyperText Markup Language**.
- HTML is a **markup language**, NOT a programming language (it structures content; it does not have loops or logic).
- **Tag vs. Element (Sandwich Analogy):**
  - **Tag** = `<p>` or `</p>` (just the bracket marker — like slices of bread).
  - **Element** = `<p>Hello Students</p>` (Opening Tag + Content + Closing Tag — the whole sandwich!).
  - Remember: **Tag ≠ Element**.

```html
<!-- Nested HTML Elements (Parent-Child Hierarchy) -->
<p>Welcome <strong>Students</strong></p>
```
**What happens:** `<p>` is the **parent element** and `<strong>` is the **child element**. Inner tags must always close before outer tags!

### Paired vs. Void (Empty) Elements
- **Paired / Container Elements** wrap content between an opening and closing tag: `<p>...</p>`, `<h1>...</h1>`, `<div>...</div>`, `<section>...</section>`.
- **Void / Empty / Unpaired Elements** have NO content and NO closing tag:
  - `<br>` — Line break
  - `<hr>` — Horizontal divider line
  - `<img>` — Embeds an image
  - `<input>` — Input box
  - `<meta>` — Metadata inside `<head>`
  - `<link>` — Links an external CSS file or favicon

---

## 4. HTML Attributes
Attributes add extra information or settings to an element. They are **always written inside the opening tag** using `name="value"`.

```html
<a href="https://example.com" title="Go to Example" target="_blank">Visit</a>
```

| Attribute | Purpose |
|---|---|
| `id` | Unique name for ONE element on the page |
| `class` | Reusable name shared by multiple elements for styling/JS |
| `style` | Inline CSS styling directly on one element |
| `title` | Tooltip text shown when the mouse hovers over the element |
| `href` | Destination URL for `<a>` links and `<link>` tags |
| `src` | File path/URL for images, audio, video, or scripts |
| `alt` | Alternative text for `<img>` (accessibility + broken image fallback) |
| `width` / `height` | Dimensions in pixels |

---

## 5. Complete HTML5 Document Structure
Every HTML5 webpage follows this standard boilerplate:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Learn HTML, CSS, and JavaScript step by step.">
  <title>CSE326 — Internet Programming</title>
  <link rel="stylesheet" href="style.css">
  <link rel="icon" href="favicon.png">
</head>
<body>
  <!-- Visible content goes inside body -->
  <h1>Hello World</h1>
  <p>My first webpage.</p>
</body>
</html>
```

**What each part does:**
- `<!DOCTYPE html>` — Placed on line 1. Tells the browser to use modern **HTML5 standards mode** (prevents legacy *quirks mode*).
- `<html lang="en">` — Root element wrapping the entire document. `lang="en"` helps screen readers and search engines know the language.
- `<head>` — Holds metadata ABOUT the page (not displayed directly on the webpage canvas).
- `<meta charset="UTF-8">` — Universal character encoding supporting all world languages, math symbols, and emojis.
- `<meta name="viewport" content="width=device-width, initial-scale=1.0">` — Matches page width to mobile/tablet screens at `1.0` zoom.
- `<title>` — Text displayed on the **browser tab**, bookmarks, and search engine result headlines.
- `<link rel="stylesheet" href="style.css">` — Connects an external CSS file.
- `<link rel="icon" href="favicon.png">` — Adds the small website icon (favicon) in the browser tab.
- `<body>` — Contains all **visible** webpage content.
- `<!-- Comment -->` — Ignored by the browser display (visible in Page Source, hidden on webpage).

---

## 6. Headings, Paragraphs, Line Breaks & Whitespace
- **Headings:** `<h1>` (largest/primary) down to `<h6>` (smallest). Use **one `<h1>`** per page for the main topic.
- **Paragraph:** `<p>` groups sentences and adds automatic vertical spacing. Multiple spaces/newlines in HTML collapse into **one single space**.
- `<br>` forces a single line break (do NOT use `<br><br>` for page spacing — use CSS!).
- `<hr>` draws a horizontal thematic break line.

```html
<h1>Main Heading</h1>
<h2>Section Heading</h2>
<p>Line 1<br>Line 2</p>
<hr>
<p>Next section starts here.</p>
```

---

## 7. Logical vs. Physical Text Formatting Tags
| Tag | Type | Meaning & Output |
|---|---|---|
| `<strong>` | Logical | Strong importance (**bold**) |
| `<b>` | Physical | Visual **bold** without extra semantic importance |
| `<em>` | Logical | Stress emphasis (*italic*) |
| `<i>` | Physical | Alternate voice/mood (*italic*) |
| `<mark>` | Logical | Highlighted text (yellow background) |
| `<small>` | Logical | Fine print / side comments |
| `<del>` / `<ins>` | Logical | Deleted text (strikethrough) / Inserted text (underlined) |
| `<sub>` / `<sup>` | Logical | Subscript (`H₂O`) / Superscript (`x²`) |
| `<abbr title="...">` | Logical | Abbreviation with full form on hover |
| `<q>` / `<blockquote>` | Logical | Short inline quote / Long block quote |
| `<code>` / `<pre>` | Logical | Inline code / Preformatted text preserving spaces & newlines |
| `<u>` / `<strike>` | Physical | Underlined text / `<strike>` is **obsolete** in HTML5 (use `<del>` or CSS) |

```html
<p>Water is H<sub>2</sub>O and 2<sup>3</sup> = 8.</p>
<p>Price: <del>Rs. 999</del> <mark>Rs. 499</mark></p>
<p><abbr title="HyperText Markup Language">HTML</abbr> is easy!</p>
```

---

## 8. Lists (`<ul>`, `<ol>`, `<dl>`)
1. **Unordered List (`<ul>`):** Bulleted items using `<li>`.
2. **Ordered List (`<ol>`):** Numbered items (`type="A"` or `start="3"` changes numbering).
3. **Description List (`<dl>`):** Term (`<dt>`) and description (`<dd>`).
4. **Nested List:** Always put a nested `<ul>` or `<ol>` **inside** an `<li>` tag!

```html
<ul>
  <li>Frontend
    <ol type="A" start="1">
      <li>HTML</li>
      <li>CSS</li>
    </ol>
  </li>
</ul>

<dl>
  <dt>HTML</dt>
  <dd>Structures the webpage.</dd>
</dl>
```

---

## 9. Hyperlinks (`<a>`) and Images (`<img>`, `<figure>`)
```html
<!-- External link in new tab -->
<a href="https://www.google.com" target="_blank" rel="noopener noreferrer">Open Google</a>

<!-- In-page bookmark link & Email link -->
<a href="#contact">Jump to Contact</a>
<a href="mailto:info@college.edu">Email Us</a>

<!-- Clickable Image inside Figure with Caption -->
<figure>
  <a href="home.html">
    <img src="./images/campus.jpg" alt="University Campus Building" width="320" loading="lazy">
  </a>
  <figcaption>Main Campus Block</figcaption>
</figure>
```
**Key Notes:**
- `target="_blank"` opens the link in a new tab; `rel="noopener noreferrer"` improves security.
- `#contact` jumps to the element with `id="contact"` on the same page.
- `loading="lazy"` delays loading off-screen images until the user scrolls near them.
- If an image fails to load, the browser shows the **`alt`** text.

---

## 10. SVG Graphics & Multimedia (`<audio>`, `<video>`, `<iframe>`)
- **SVG (Scalable Vector Graphics):** XML-based vector graphics that stay razor-sharp at any zoom level (unlike PNG/JPEG raster images).
  - `<svg width="260" height="120">` — Drawing area
  - `<circle cx="60" cy="60" r="40" fill="skyblue" />` — Circle (`cx`, `cy`, radius `r`)
  - `<rect x="120" y="20" width="80" height="50" fill="coral" />` — Rectangle
  - `<line x1="10" y1="105" x2="250" y2="105" stroke="navy" stroke-width="3" />` — Line (needs `stroke` to be visible!)
- **Audio & Video:**
  - Use **`controls`** to display play/pause buttons.
  - Use multiple **`<source>`** tags so the browser picks the first format it supports.
  - Use **`muted`** with `autoplay` on `<video>` (modern browsers block unmuted autoplay), and **`poster="thumb.jpg"`** for a thumbnail image.
- **Iframe (`<iframe>`):** Embeds another webpage inside your page. Always add **`title="..."`** for screen readers; use **`sandbox`** to restrict untrusted embeds.

```html
<video width="320" controls poster="thumb.jpg" muted>
  <source src="lesson.mp4" type="video/mp4">
  Your browser does not support video.
</video>

<iframe src="https://example.com" title="Reference Page" width="400" height="200"></iframe>
```

---

## 11. SEO Fundamentals & HTML Best Practices
- **SEO (Search Engine Optimization)** helps search engines understand and rank your page:
  - Write a clear `<title>` and `<meta name="description" content="...">` (shown in search snippets).
  - Use **one `<h1>`** and logical heading levels (`h1` → `h2` → `h3`).
  - Add descriptive **`alt`** text on meaningful images and descriptive link text (avoid `"Click here"`).
- **Best Practices:** Write lowercase tags, close paired tags properly (`<h6>...</h6>`), quote attribute values, avoid obsolete tags (`<font>`, `<center>`, `<strike>`), and separate HTML, CSS, and JS into their own files.

> [!IMPORTANT]
> **Top 5 Unit I Exam Traps:**
> 1. **Tag ≠ Element:** `<p>` is a tag; `<p>Hello</p>` is the full element.
> 2. **Void tags have NO closing tag:** `<br>`, `<hr>`, `<img>`, `<input>`, `<meta>`, `<link>`.
> 3. **Attributes go in the opening tag** (`<html lang="en">`), never the closing tag.
> 4. **`id` is unique** to one element; **`class`** can be reused on many elements.
> 5. **SVG `<line>` needs `stroke`** to be visible, and `<video autoplay>` usually needs **`muted`**.

---

## Practice MCQs (30 Questions — Based Strictly on This Reading Material)

1. Which three technologies form the building blocks of the web?
   - A. Python, SQL, and Java
   - B. HTML, CSS, and JavaScript
   - C. HTTP, DNS, and FTP
   - D. C, C++, and HTML

2. In the classroom car analogy, if HTML is the skeleton/body and CSS is the paint/design, what is JavaScript?
   - A. The garage
   - B. The engine and controls
   - C. The road
   - D. The license plate

3. Which system translates a human-readable domain name into an IP address when you enter a URL?
   - A. HTML Parser
   - B. DNS
   - C. CSS Engine
   - D. `<meta>` tag

4. Which default port numbers are used by HTTP and HTTPS respectively?
   - A. 21 and 22
   - B. 80 and 443
   - C. 25 and 110
   - D. 3000 and 8080

5. Why is HTML called a markup language rather than a programming language?
   - A. It cannot run in Chrome
   - B. It structures content with tags rather than expressing loops and logic
   - C. It only displays images
   - D. It compiles to C++

6. According to the sandwich analogy, what is the difference between an HTML tag and an HTML element?
   - A. They are identical
   - B. A tag is just `<p>` or `</p>`; an element is opening tag + content + closing tag
   - C. A tag goes in CSS; an element goes in JS
   - D. An element cannot have content

7. Which of the following is a void (unpaired/empty) HTML element that has NO closing tag?
   - A. `<p>`
   - B. `<div>`
   - C. `<br>`
   - D. `<h1>`

8. Where are HTML attributes always written?
   - A. Inside the closing tag
   - B. Inside the opening tag as `name="value"`
   - C. Inside `<title>`
   - D. After `</html>`

9. Which attribute uniquely identifies a SINGLE element on an HTML page, while which attribute can be shared by multiple elements?
   - A. `class` is unique; `id` is shared
   - B. `id` is unique; `class` is shared
   - C. `title` is unique; `href` is shared
   - D. `src` is unique; `alt` is shared

10. What does the global `title` attribute do when added to an HTML element?
    - A. Changes the browser tab name
    - B. Shows tooltip text when hovering with the mouse
    - C. Makes text bold
    - D. Creates a hyperlink

11. Why is `<!DOCTYPE html>` placed on the very first line of an HTML5 file?
    - A. To link external CSS
    - B. To trigger modern HTML5 standards mode and prevent legacy quirks mode
    - C. To display a favicon
    - D. To set UTF-8 encoding

12. Which element is the root container that wraps the entire HTML document?
    - A. `<head>`
    - B. `<body>`
    - C. `<html>`
    - D. `<main>`

13. Where is the text inside `<title>...</title>` displayed?
    - A. As a large `<h1>` inside `<body>`
    - B. On the browser tab, bookmarks, and search result headlines
    - C. Inside the page footer
    - D. Only in the Console

14. Which meta tag ensures the webpage adapts properly to mobile and tablet screen widths?
    - A. `<meta charset="UTF-8">`
    - B. `<meta name="viewport" content="width=device-width, initial-scale=1.0">`
    - C. `<meta name="description" content="mobile">`
    - D. `<link rel="icon" href="mobile.png">`

15. Which `<head>` tag correctly connects an external CSS file named `style.css`?
    - A. `<style src="style.css">`
    - B. `<link rel="stylesheet" href="style.css">`
    - C. `<css href="style.css">`
    - D. `<script src="style.css">`

16. Which tag adds a small website icon (favicon) beside the page title in the browser tab?
    - A. `<meta name="icon">`
    - B. `<link rel="icon" href="favicon.png">`
    - C. `<img src="favicon.png">`
    - D. `<title icon="favicon.png">`

17. How do browsers treat HTML comments (`<!-- comment -->`)?
    - A. Visible in Page Source, NOT rendered on the webpage
    - B. Rendered in red on the webpage
    - C. Hidden from Page Source too
    - D. Executed as JavaScript

18. If you write `<p>Hello     World</p>` with 5 spaces in HTML, how does the browser display it?
    - A. With 5 spaces
    - B. Collapsed into 1 single space (`Hello World`)
    - C. On 5 separate lines
    - D. As an error

19. What is the difference between `<strong>` and `<b>`?
    - A. `<strong>` conveys logical strong importance; `<b>` is purely physical/visual bold
    - B. `<b>` makes text italic
    - C. `<strong>` is obsolete in HTML5
    - D. `<b>` creates a line break

20. Which pair of tags displays `H₂O` (subscript) and `x²` (superscript) respectively?
    - A. `<sup>` and `<sub>`
    - B. `<sub>` and `<sup>`
    - C. `<small>` and `<mark>`
    - D. `<del>` and `<ins>`

21. Which tag preserves spaces and line breaks exactly as written in the HTML source?
    - A. `<p>`
    - B. `<pre>`
    - C. `<em>`
    - D. `<hr>`

22. Which tags create a description list with terms and descriptions?
    - A. `<ul>`, `<li>`
    - B. `<ol>`, `<li>`
    - C. `<dl>`, `<dt>`, `<dd>`
    - D. `<list>`, `<term>`

23. When nesting a list inside another `<ul>`, where should the inner list be placed?
    - A. Outside `</ul>`
    - B. Inside an `<li>` of the outer list
    - C. Inside `<head>`
    - D. Directly inside `<ul>` without an `<li>`

24. Which `href` value jumps to an element with `id="contact"` on the same webpage?
    - A. `href="contact"`
    - B. `href="#contact"`
    - C. `href=".contact"`
    - D. `href="mailto:contact"`

25. Why should `rel="noopener noreferrer"` be added when using `target="_blank"` on an external link?
    - A. To make the font larger
    - B. To improve security when opening a new tab
    - C. To lazy-load images
    - D. To convert the link to an email link

26. In `<svg>`, which attributes define the center and radius of a `<circle>`?
    - A. `x`, `y`, `width`
    - B. `cx`, `cy`, `r`
    - C. `x1`, `y1`, `x2`
    - D. `src`, `alt`, `controls`

27. Why might `<line x1="10" y1="20" x2="100" y2="20">` inside `<svg>` not be visible?
    - A. `<line>` requires a `stroke` color to be visible
    - B. `<line>` needs a `</line>` closing text
    - C. `<line>` only works in `<head>`
    - D. SVG blurs lines

28. Why do modern browsers often block `<video autoplay>` unless another attribute is also present?
    - A. `<video>` requires `muted` to allow autoplay in most modern browsers
    - B. `<video>` requires `<iframe>`
    - C. `<video>` only plays inside `<head>`
    - D. `<video>` cannot use `<source>`

29. Which attribute should be added to every `<iframe>` for screen readers, and which attribute restricts untrusted embedded pages?
    - A. `alt` and `disabled`
    - B. `title` and `sandbox`
    - C. `href` and `target`
    - D. `poster` and `muted`

30. Which `<meta>` tag provides the summary snippet that search engines often display under the page title in search results?
    - A. `<meta charset="UTF-8">`
    - B. `<meta name="description" content="...">`
    - C. `<meta name="viewport" content="...">`
    - D. `<link rel="icon">`

<details>
<summary><strong>Click to View Answer Key &amp; Explanations (Unit I)</strong></summary>

1. **B** — HTML (structure), CSS (presentation), JavaScript (behavior).
2. **B** — HTML = body/skeleton, CSS = paint/design, JS = engine/controls.
3. **B** — DNS translates domain names into IP addresses.
4. **B** — HTTP uses port 80; HTTPS uses port 443.
5. **B** — HTML uses tags to structure content; it does not have loops or programming logic.
6. **B** — Tags are `<p>` / `</p>`; an element is the full opening tag + content + closing tag.
7. **C** — `<br>` (along with `<hr>`, `<img>`, `<input>`, `<meta>`, `<link>`) is a void element.
8. **B** — Attributes always go inside the opening tag as `name="value"`.
9. **B** — `id` is unique to one element; `class` is reusable across many elements.
10. **B** — The global `title` attribute displays tooltip text on mouse hover.
11. **B** — `<!DOCTYPE html>` activates HTML5 standards mode and prevents quirks mode.
12. **C** — `<html>` is the root container wrapping `<head>` and `<body>`.
13. **B** — `<title>` appears on browser tabs, bookmarks, and search results.
14. **B** — The viewport meta tag sets `width=device-width, initial-scale=1.0`.
15. **B** — `<link rel="stylesheet" href="style.css">` attaches an external stylesheet.
16. **B** — `<link rel="icon" href="favicon.png">` adds the browser tab favicon.
17. **A** — Comments appear in Page Source but are ignored when rendering the page.
18. **B** — HTML collapses consecutive whitespace into one single space.
19. **A** — `<strong>` adds semantic importance; `<b>` is purely visual bold.
20. **B** — `<sub>` creates subscript (`H₂O`) and `<sup>` creates superscript (`x²`).
21. **B** — `<pre>` preserves whitespace and line breaks as written.
22. **C** — `<dl>` (description list), `<dt>` (term), `<dd>` (description).
23. **B** — Nested lists must be placed inside an `<li>` of the parent list.
24. **B** — `#id` links to an element with matching `id` on the same page.
25. **B** — `rel="noopener noreferrer"` improves security for `target="_blank"` links.
26. **B** — `<circle>` uses `cx`, `cy`, and radius `r`.
27. **A** — SVG `<line>` needs a `stroke` color attribute to be visible.
28. **A** — Adding `muted` lets `<video autoplay>` work in modern browsers.
29. **B** — `title` describes the iframe for screen readers; `sandbox` adds security restrictions.
30. **B** — Search engines use `<meta name="description">` for search result snippets.

</details>

---

[🏠 Home](README.md) · [Next: Unit II →](Unit-02-Semantic-HTML-and-Forms.md)
