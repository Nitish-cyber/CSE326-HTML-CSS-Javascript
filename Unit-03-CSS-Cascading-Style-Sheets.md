# Unit III: Cascading Style Sheets (CSS)

[← Prev: Unit II](Unit-02-Semantic-HTML-and-Forms.md) · [🏠 Home](README.md) · [📂 Unit III PPT](CSE326%20PPTs/UNIT-%203%20CSS%20PROPERTIES.pptx) · [Next: Unit IV →](Unit-04-JavaScript-Fundamentals.md)

> [!NOTE]
> **Comprehensive Student Reading Guide + 30 Practice MCQs**  
> Aligned with `Introduction to CSS.pptx` & `UNIT- 3 CSS PROPERTIES.pptx`.

![CSS Box Model](diagram-css-box-model.svg)

---

## 1. What is CSS & Three Ways to Add CSS
- **CSS** stands for **Cascading Style Sheets**. It describes how HTML elements are displayed (colors, fonts, spacing, layout, animations).
- **3 Ways to Add CSS:**
  1. **External CSS (Best for multi-page sites):** `<link rel="stylesheet" href="style.css">` inside `<head>`.
  2. **Internal CSS (Single page):** `<style>...</style>` inside `<head>`.
  3. **Inline CSS (Single element):** `<h1 style="color: red;">Welcome</h1>`.

```css
/* CSS Rule Syntax: selector { property: value; } */
p {
  color: blue;
  font-size: 16px;
}
```
*(Remember: Always end every CSS declaration with a semicolon `;`, and write comments with `/* ... */`.)*

---

## 2. CSS Selectors & Specificity
Selectors find the HTML elements you want to style:

| Selector | Example | What it selects |
|---|---|---|
| Universal | `* { margin: 0; }` | Every element on the page |
| Element | `p { color: blue; }` | All `<p>` elements |
| Class | `.card { padding: 20px; }` | All elements with `class="card"` |
| ID | `#login { color: green; }` | The one unique element with `id="login"` |
| Grouping | `h1, h2, p { color: navy; }` | All listed elements |
| Descendant | `nav a { color: white; }` | All `<a>` inside `<nav>` (at any depth) |
| Child | `div > p { color: red; }` | Only direct child `<p>` inside `<div>` |
| Attribute | `input[type="text"] { border: 2px solid red; }` | Inputs whose `type` is `"text"` |

### Specificity Rule (Who Wins When Rules Clash?)
- **Lowest → Highest:** Universal (`*`) → Element (`p`) → Class / Pseudo-class / Attribute (`.card`, `:hover`) → ID (`#login`) → Inline `style="..."`.
- If two rules have equal specificity, the **later rule in the CSS file** wins (the Cascade!).

```html
<p id="msg" class="note">Hello</p>
```
```css
p { color: red; }       /* Specificity: 0,0,1 */
.note { color: green; } /* Specificity: 0,1,0 */
#msg { color: blue; }   /* Specificity: 1,0,0 -> WINS! Output: Blue */
```

---

## 3. Colors, Backgrounds & Units
### Colors & Backgrounds
- **4 Color Formats:** Color name (`blue`), HEX (`#2563eb`), RGB (`rgb(37, 99, 235)`), RGBA with transparency (`rgba(0, 0, 255, 0.5)`), HSL (`hsl(217, 83%, 53%)`).
- `color` sets **text color**; `background-color` sets **background fill**.
- `background-image: url("bg.jpg");` or `linear-gradient(blue, red);`.
- `background-repeat: no-repeat;`, `background-size: cover;` (fills box without stretching), `background-position: center;`.

### CSS Units
| Unit | Meaning |
|---|---|
| `px` | Fixed pixels (absolute unit) |
| `%` | Percentage relative to the **parent** element |
| `em` | Relative to the **parent's** `font-size` |
| `rem` | Relative to the root `<html>` `font-size` (`1rem = 16px` by default) |
| `vw` / `vh` | `1%` of browser viewport width / height (`height: 100vh;` = full screen height) |

---

## 4. Typography & Text Styling
```css
h1 {
  font-family: 'Courier New', Courier, monospace; /* fallback stack */
  font-size: 35px;
  font-weight: bold;          /* 400 = normal, 700 = bold */
  font-style: italic;         /* normal, italic, oblique */
  text-align: center;         /* left, center, right, justify */
  text-transform: uppercase;  /* uppercase, lowercase, capitalize */
  text-shadow: 2px 2px 3px gray; /* x-offset y-offset blur color */
}
p { line-height: 1.6; }       /* space between lines (unitless scales cleanly) */
a { text-decoration: none; }  /* removes default link underline */
```
*(Note: Font names with spaces like `'Courier New'` should be wrapped in quotes.)*

---

## 5. The CSS Box Model
Every element is a box with 4 layers from inside out: **Content → Padding → Border → Margin**.
- **`padding`**: Space **inside** the border (shows background color).
- **`border`**: Outline around padding (`border: 3px solid navy;` — `border-style` is required or no border appears!).
- **`margin`**: Transparent space **outside** the border (`margin: 20px auto;` centers a fixed-width block horizontally).
- **Clockwise Shorthand:** `margin: 10px 20px 30px 40px;` = Top `10`, Right `20`, Bottom `30`, Left `40`. (2 values = Top/Bottom, Left/Right).
- **`border-radius: 50%;`** turns a square into a circle. **`box-shadow: 3px 3px 7px grey;`** adds shadow to the box.

### `box-sizing: content-box` vs. `border-box`
```css
.box1 { width: 200px; padding: 20px; border: 5px solid black; box-sizing: content-box; }
/* Total rendered width = 200 + 20 + 20 + 5 + 5 = 250px */

.box2 { width: 200px; padding: 20px; border: 5px solid black; box-sizing: border-box; }
/* Total rendered width = 200px (padding & border fit inside!) */
```

---

## 6. Positioning Techniques (`position` & `z-index`)

![CSS Positioning Modes](diagram-css-positioning.svg)

| Value | Behavior |
|---|---|
| `static` | Default normal flow. Ignores `top`, `left`, and `z-index`! |
| `relative` | Offsets from its normal spot while keeping its original space in flow |
| `absolute` | Removed from flow; positions relative to nearest positioned (`relative`/`absolute`/`fixed`) ancestor |
| `fixed` | Removed from flow; pinned to browser viewport (stays visible while scrolling, e.g., "Back to Top") |
| `sticky` | Acts `relative` until scrolled past threshold (e.g., `top: 0`), then sticks like `fixed` |

- **`z-index`**: Controls which overlapping positioned element appears in front (higher number wins; does not work on `static`).

```css
.card { position: relative; }
.badge { position: absolute; top: 0; right: 0; z-index: 2; }
.back-to-top { position: fixed; bottom: 10px; right: 10px; }
```

---

## 7. Flexbox (1D) & CSS Grid (2D)

![CSS Flexbox vs Grid](diagram-flexbox-vs-grid.svg)

### Flexbox (`display: flex`) — Best for 1D rows or columns (navbars, centering)
```css
nav {
  display: flex;
  flex-direction: row;            /* or column */
  justify-content: space-between; /* aligns along MAIN axis (horizontal in row) */
  align-items: center;            /* aligns along CROSS axis (vertical in row) */
  gap: 15px;                      /* space ONLY between items */
}
```
- Use `flex-wrap: wrap;` so items wrap onto new lines on small screens.
- To center anything inside a box: `display: flex; justify-content: center; align-items: center;`.

### CSS Grid (`display: grid`) — Best for 2D rows AND columns
```css
.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr); /* 3 equal fractional columns */
  grid-template-rows: auto;
  gap: 15px;
}
.featured { grid-column: span 2; } /* spans 2 columns */
```
> [!TIP]
> In a `400px` grid with `grid-template-columns: 1fr 3fr;`, the space divides into `1 + 3 = 4` parts → **`100px` and `300px`**.

---

## 8. Pseudo-Classes, Pseudo-Elements & Form Styling
- **Pseudo-classes (`:`)** match an element's state or position:
  - `:hover` (mouse over), `:focus` (clicked or Tab-focused), `:active`, `:link`, `:visited` (recommended order: **LVHA**), `:first-child`, `:nth-child(even)`, `:checked`, `:valid`, `:invalid`.
- **Pseudo-elements (`::`)** style part of an element or insert content:
  - `::before` / `::after` (**require `content: "...";`** to appear!), `::first-letter`, `::placeholder`.

```css
input:focus { border-color: blue; outline: 2px solid lightblue; }
button { cursor: pointer; }
p::before { content: "Note: "; font-weight: bold; }
```

---

## 9. CSS Variables, Responsive Web Design, Transitions & Animations
- **CSS Variables:** Declare inside `:root` with `--`, read with `var()`.
```css
:root { --primary: navy; }
h1 { color: var(--primary); }
```
- **Responsive Design (`@media`):** Place media queries AFTER base styles so they override cleanly!
```css
img { max-width: 100%; height: auto; }
@media (max-width: 768px) {
  .grid { grid-template-columns: 1fr; }
}
```
- **Transitions & Transform:** Put `transition` on the base class so hover-in and hover-out are both smooth.
```css
.card { transition: transform 0.3s ease-in-out; }
.card:hover { transform: translateY(-10px) scale(1.03); }
```
- **Animations (`@keyframes`):** Can run automatically on load, loop `infinite`, and have multiple steps.
```css
@keyframes slide {
  from { transform: translateX(0); }
  to { transform: translateX(40px); }
}
.box { animation: slide 1s linear infinite; }
```

> [!IMPORTANT]
> **Top 5 Unit III Exam Traps:**
> 1. **Specificity:** Inline `style` > `#id` > `.class` / `:hover` / `[attr]` > `element` (`p`) > `*`.
> 2. **Box Model:** `content-box` adds padding + border to `width`; **`border-box`** keeps total width equal to `width`.
> 3. **Border:** `border: 2px red;` shows nothing unless `border-style` (e.g., `solid`) is included!
> 4. **Static Positioning:** `top`, `left`, and `z-index` are ignored on `position: static`.
> 5. **`::before` / `::after`:** Must include `content: "...";` to render.

---

## Practice MCQs (30 Questions — Based Strictly on This Reading Material)

1. Which CSS method is best when you want one stylesheet to control the design of an entire multi-page website?
   - A. Inline `style` attribute
   - B. Internal `<style>` in every file
   - C. External `.css` file connected with `<link rel="stylesheet" href="...">`
   - D. `<font>` tags

2. In `p { color: blue; }`, what are `p`, `color`, and `blue` called?
   - A. Element, Tag, String
   - B. Selector, Property, Value
   - C. Class, ID, Attribute
   - D. Variable, Rule, Output

3. Which CSS selector targets every single element on the page?
   - A. `#all`
   - B. `.all`
   - C. `*`
   - D. `body > *`

4. Which CSS rule will win for `<p id="msg" class="note">Hi</p>`?
   - A. `p { color: red; }`
   - B. `.note { color: green; }`
   - C. `#msg { color: blue; }`
   - D. `* { color: black; }`

5. If two CSS rules have the exact same selector and specificity in a stylesheet, which one wins?
   - A. The first one
   - B. The later rule in the file
   - C. Neither applies
   - D. Whichever has a shorter color name

6. Which selector targets ONLY `<input>` elements whose `type` is `"text"`?
   - A. `input.text`
   - B. `input#text`
   - C. `input[type="text"]`
   - D. `input:text`

7. In `rgba(0, 0, 255, 0.5)`, what does `0.5` control?
   - A. Font weight
   - B. Transparency (alpha)
   - C. Blur radius
   - D. Border width

8. How does `rem` differ from `em`?
   - A. `rem` is relative to the root `<html>` font-size; `em` is relative to the parent's font-size
   - B. `em` is fixed pixels; `rem` is percentage
   - C. `rem` is 1% of viewport height
   - D. There is no difference

9. What does `height: 100vh;` set an element's height to?
   - A. 100 pixels
   - B. 100% of the browser viewport height
   - C. 100% of the parent width
   - D. 100 times the font size

10. Why does `font-family: 'Courier New', Courier, monospace;` list three fonts?
    - A. To mix all three fonts at once
    - B. As a fallback stack if the user's device lacks the first font
    - C. To make each word a different font
    - D. Quotes require 3 fonts

11. Which CSS declaration removes the default underline from `<a>` links?
    - A. `text-underline: off;`
    - B. `text-decoration: none;`
    - C. `font-style: normal;`
    - D. `text-transform: lowercase;`

12. In `text-shadow: 2px 2px 3px gray;`, what do the three pixel values represent in order?
    - A. Blur, x-offset, y-offset
    - B. x-offset, y-offset, blur radius
    - C. Top, right, bottom
    - D. Font size, width, height

13. From inside to outside, what are the 4 layers of the CSS Box Model?
    - A. Margin → Border → Padding → Content
    - B. Content → Padding → Border → Margin
    - C. Border → Content → Margin → Padding
    - D. Padding → Content → Margin → Border

14. Why might `border: 2px red;` display NO visible border?
    - A. `2px` is too small
    - B. `border-style` (like `solid`) is required
    - C. `red` is invalid
    - D. `border` needs `margin`

15. In `margin: 10px 20px 30px 40px;`, which side gets `30px`?
    - A. Top
    - B. Right
    - C. Bottom
    - D. Left

16. What is the total rendered width of a `div` with `width: 200px; padding: 20px; border: 5px solid black; box-sizing: content-box;`?
    - A. 200px
    - B. 225px
    - C. 240px
    - D. 250px

17. What is the total rendered width if `box-sizing: border-box;` is used in Question 16 instead?
    - A. 200px
    - B. 225px
    - C. 240px
    - D. 250px

18. Which CSS rule turns a `100px × 100px` square `<div>` into a circle?
    - A. `border-radius: 10px;`
    - B. `border-radius: 50%;`
    - C. `box-shadow: circle;`
    - D. `transform: circle();`

19. Why do `top: 20px;` and `z-index: 10;` have NO effect on an element with default `position: static;`?
    - A. Only `fixed` supports `top`
    - B. `position: static` elements ignore offset properties (`top`/`left`) and `z-index`
    - C. `z-index` must be negative
    - D. `20px` is too small

20. In a card with `.card { position: relative; }` and `.badge { position: absolute; top: 0; right: 0; }`, what is `.badge` positioned relative to?
    - A. The browser window
    - B. `.card` (its nearest positioned ancestor)
    - C. Its own original spot
    - D. `<footer>`

21. Which `position` value keeps a "Back to Top" button pinned in the corner of the screen even when the user scrolls?
    - A. `static`
    - B. `relative`
    - C. `fixed`
    - D. `inline`

22. In a default Flexbox row (`display: flex; flex-direction: row;`), what do `justify-content` and `align-items` control?
    - A. `justify-content` aligns along the horizontal main axis; `align-items` aligns along the vertical cross axis
    - B. `align-items` aligns horizontally; `justify-content` aligns vertically
    - C. Both align vertically only
    - D. Both rotate items

23. What does `grid-template-columns: repeat(3, 1fr);` create inside a `display: grid;` container?
    - A. 3 rows of 1px
    - B. 3 equal-width columns
    - C. 1 column repeated vertically
    - D. 3 fixed 100px columns

24. In a `400px` wide grid (no gap) with `grid-template-columns: 1fr 3fr;`, what are the two column widths?
    - A. 200px and 200px
    - B. 100px and 300px
    - C. 150px and 250px
    - D. 50px and 350px

25. What is the difference between pseudo-classes (`:hover`) and pseudo-elements (`::before`)?
    - A. Pseudo-classes use `:` for element states/positions; pseudo-elements use `::` for parts of an element or inserted content
    - B. Pseudo-elements use `#`
    - C. Pseudo-classes only work on `<p>`
    - D. They are identical

26. Why might `p::before { color: red; }` show nothing on screen?
    - A. `::before` requires the `content` property (e.g., `content: "Note: ";`) to render
    - B. `::before` only works on `<div>`
    - C. Single colon `:` must be used
    - D. `color: red` is invalid

27. Where are CSS custom properties (variables) normally declared and how are they read?
    - A. Declared in `:root` with `--name`, read with `var(--name)`
    - B. Declared in `body` with `$name`, read with `$name`
    - C. Declared in `*` with `@name`, read with `get(@name)`
    - D. Declared in `<head>` with `#name`

28. Why should `@media (max-width: 768px)` rules be placed AFTER base desktop CSS rules?
    - A. Browsers reject `@media` at the top of a file
    - B. Media queries add no specificity, so placing them later lets source order override base styles
    - C. `@media` only runs once
    - D. `max-width` only works at the bottom

29. Why should `transition: transform 0.3s;` be placed on `.card` instead of only on `.card:hover`?
    - A. So both hover-in and hover-out animate smoothly
    - B. Otherwise `:hover` throws a syntax error
    - C. `transition` is ignored inside `:hover`
    - D. To make it run infinitely

30. Which CSS feature lets an animation run automatically on page load, loop `infinite`, and define multiple steps?
    - A. `transition`
    - B. `@keyframes` + `animation`
    - C. `box-sizing`
    - D. `text-shadow`

<details>
<summary><strong>Click to View Answer Key &amp; Explanations (Unit III)</strong></summary>

1. **C** — External `.css` files style multiple HTML pages from one place.
2. **B** — Selector (`p`), Property (`color`), Value (`blue`).
3. **C** — `*` is the universal selector.
4. **C** — `#msg` (ID) beats `.note` (class) and `p` (element).
5. **B** — Equal specificity falls back to source order: later rule wins.
6. **C** — `[type="text"]` is an attribute selector.
7. **B** — The 4th number in `rgba()` is alpha transparency (0 to 1).
8. **A** — `rem` references `<html>`; `em` references the parent element.
9. **B** — `100vh` = 100% of the viewport height.
10. **B** — Font stacks provide fallbacks if the first font isn't installed.
11. **B** — `text-decoration: none;` removes link underlines.
12. **B** — `text-shadow: x-offset y-offset blur color;`.
13. **B** — Content → Padding → Border → Margin.
14. **B** — `border-style` (e.g., `solid`) must be specified for a border to appear.
15. **C** — Clockwise order: Top (10), Right (20), Bottom (30), Left (40).
16. **D** — `200 + 20 + 20 + 5 + 5 = 250px`.
17. **A** — `border-box` keeps total width at `200px`.
18. **B** — `border-radius: 50%;` turns a square into a circle.
19. **B** — `static` ignores `top`, `left`, and `z-index`.
20. **B** — `absolute` positions relative to its nearest positioned ancestor (`.card`).
21. **C** — `position: fixed` pins elements to the browser viewport.
22. **A** — In `row`, `justify-content` is horizontal (main axis) and `align-items` is vertical (cross axis).
23. **B** — `repeat(3, 1fr)` makes 3 equal columns.
24. **B** — `1+3 = 4` parts: `100px` and `300px`.
25. **A** — `:` for pseudo-classes (state); `::` for pseudo-elements (sub-parts/generated content).
26. **A** — `::before` and `::after` require the `content` property to render.
27. **A** — `:root { --var: val; }` and `var(--var)`.
28. **B** — Source order lets `@media` rules placed later override base rules.
29. **A** — Putting `transition` on the base selector animates both entering and leaving hover.
30. **B** — `@keyframes` + `animation` support automatic start, multi-step timelines, and `infinite` loops.

</details>

---

[← Prev: Unit II](Unit-02-Semantic-HTML-and-Forms.md) · [🏠 Home](README.md) · [Next: Unit IV →](Unit-04-JavaScript-Fundamentals.md)
