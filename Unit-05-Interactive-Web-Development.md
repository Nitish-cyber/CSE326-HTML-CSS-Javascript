# Unit V: Interactive Web Development

[← Prev: Unit IV](Unit-04-JavaScript-Fundamentals.md) · [🏠 Home](README.md) · [📂 Unit V PPT](CSE326%20PPTs/UNIT%20V%20CSE326.pptx) · [Next: Unit VI →](Unit-06-Web-App-Development-and-Deployment.md)

> [!NOTE]
> **Comprehensive Student Reading Guide + 30 Practice MCQs**  
> Aligned with `UNIT V CSE326.pptx`, `UNIT V- JS_Browser_APIs.pptx`, & Practicals 17–25.

![DOM Tree & Interactive Loop](diagram-dom-and-apis.svg)

---

## 1. Loops & Iterative Programming
Loops repeat code until a condition is satisfied:

| Loop | Best Used For |
|---|---|
| `for` | Repeating a known number of times (`for (let i = 1; i <= 5; i++)`) |
| `while` | Repeating while a condition is `true` (remember to update the loop variable!) |
| `do...while` | Runs the body **at least once** BEFORE checking the condition |
| `for...of` | Looping directly over **values** of an array or string (`for (const m of marks)`) |
| `for...in` | Looping over property **keys** of an object |

```javascript
const marks = [80, 90, 70];
let total = 0;
for (const m of marks) {
  total += m;
}
console.log("Total:", total); // Total: 240
```
*(Remember: `break` stops the loop early; `continue` skips just the current step. Also use `i < arr.length`, NOT `<=`, to avoid `undefined` off-by-one errors!)*

---

## 2. Callbacks, Higher-Order Functions & Closures
- **Callback Function:** A function passed as an argument into another function.
- **Higher-Order Function (HOF):** A function that accepts a function as an argument or returns a function.
- **Closure:** An inner function that remembers variables from its outer scope even after the outer function has finished running!

```javascript
// HOF Chaining: filter() + map() + reduce()
const numbers = [1, 2, 3, 4, 5];
const evenDoubled = numbers
  .filter(n => n % 2 === 0) // keeps [2, 4]
  .map(n => n * 10);        // transforms -> [20, 40]

const sum = numbers.reduce((acc, cur) => acc + cur, 0); // 15

// Closure Counter
function makeCounter() {
  let count = 0;
  return () => ++count; // remembers 'count'!
}
const c = makeCounter();
console.log(c(), c()); // 1, 2
```
*(Remember: `.filter()` selects items, `.map()` transforms every item into a new array, `.reduce()` combines into one value, `.find()` returns the first matching item.)*

---

## 3. DOM Selection, Manipulation & Events
The **DOM (Document Object Model)** represents HTML as a tree of nodes starting at `document`.

### Selecting & Updating Elements
| Method / Property | What it does |
|---|---|
| `document.getElementById("id")` | Selects one element by ID (NO `#`!) |
| `document.querySelector(".card")` | Selects the **first** element matching a CSS selector |
| `document.querySelectorAll(".card")` | Selects **all** matching elements (static `NodeList`) |
| `el.textContent = "Hi"` | Updates plain text safely (does NOT parse HTML tags — prevents XSS!) |
| `el.innerHTML = "<b>Hi</b>"` | Parses HTML tags inside the string |
| `input.value` | Reads/sets the current value typed into `<input>`, `<select>`, `<textarea>` |
| `el.style.backgroundColor = "gold"` | Sets inline CSS using camelCase |
| `el.classList.toggle("dark")` | Adds class if missing, removes if present |
| `document.createElement("li")` + `ul.appendChild(li)` | Creates and adds a new element dynamically |

### Event Handling (`addEventListener`)
`addEventListener` is preferred over inline `onclick` because it keeps JS separate from HTML and allows multiple listeners on one element.

```html
<form id="myForm">
  <input id="nameInput" type="text">
  <button id="btn" type="submit">Save</button>
</form>
<p id="msg" aria-live="polite"></p>

<script>
  const form = document.getElementById("myForm");
  const input = document.getElementById("nameInput");
  const msg = document.getElementById("msg");

  form.addEventListener("submit", (event) => {
    event.preventDefault(); // Stops page reload!
    msg.textContent = "Saved: " + input.value.trim();
  });
</script>
```
- **`event.target`**: The element where the event happened.
- **`event.preventDefault()`**: Stops the browser's default action (like form submit reload).
- **`input` vs `change`**: `input` fires on every keystroke; `change` fires after editing finishes/loses focus.
- **Tip:** Pass `handleClick` **without `()`** (`btn.addEventListener("click", handleClick)`), otherwise it runs immediately on load!
- **JS Accessibility:** Update `aria-expanded` on toggle buttons, use `aria-live="polite"` on dynamic status messages, and move keyboard focus with `el.focus()`.

---

## 4. Form Validation & Regular Expressions (RegExp)
A **Regular Expression** is a pattern written between `/.../` and tested with `.test(str)` (returns `true` or `false`).

| Symbol | Meaning |
|---|---|
| `^` / `$` | Start of string / End of string |
| `\d` / `\w` / `\s` | Digit (`0–9`) / Word char / Whitespace |
| `+` / `*` / `?` | 1 or more / 0 or more / 0 or 1 |
| `{n}` | Exactly `n` repetitions |
| `i` / `g` flags | Case-insensitive (`i`) / Global all matches (`g`) |

```javascript
const phonePattern = /^[6-9]\d{9}$/;
console.log(phonePattern.test("9876543210")); // true
console.log(phonePattern.test("12345"));      // false
```
*(Remember: Use `.trim()` on input values so `"   "` spaces don't pass as non-empty!)*

---

## 5. Date & Time + Audio/Video Events
```javascript
const now = new Date();
console.log(now.getFullYear());         // e.g., 2026
console.log(now.getMonth());            // 0 = January, 11 = December!
console.log(now.toLocaleTimeString());  // e.g., "11:45:00 PM"

// Update a live clock every 1 second (1000 ms)
const timerId = setInterval(() => { /* update clock */ }, 1000);
// clearInterval(timerId) stops it; setTimeout(fn, 1000) runs once.
```
- **`getDate()`** = day of month (`1–31`); **`getDay()`** = day of week (`0` Sunday – `6` Saturday).
- **Audio & Video (`<audio>`, `<video>`):** Control with `.play()` and `.pause()`. Key events: `play`, `pause`, `ended` (finished), `timeupdate` (progress bar updates), `loadedmetadata` (duration ready), `volumechange`.

---

## 6. Web Storage API (`localStorage` & `sessionStorage`)

![Fetch API and Web Storage](diagram-fetch-and-storage.svg)

| Feature | `localStorage` | `sessionStorage` |
|---|---|---|
| Lifetime | Persists even after browser restarts | Cleared when the browser tab/session closes |
| Storage format | Strings only (key-value) | Strings only (key-value) |
| Missing key | `getItem()` returns **`null`** | `getItem()` returns **`null`** |

```javascript
// Always use JSON.stringify() and JSON.parse() for objects/arrays!
const user = { name: "Rahul", theme: "dark" };
localStorage.setItem("user", JSON.stringify(user));

const saved = JSON.parse(localStorage.getItem("user"));
console.log(saved.theme); // "dark"

localStorage.removeItem("user"); // deletes one key
localStorage.clear();            // deletes ALL keys for this site
```

> [!WARNING]
> Never store passwords or private API keys in `localStorage` because any JavaScript running on the page can read it!

---

## 7. Fetch API & JSON Processing
- **JSON (JavaScript Object Notation)** requires **double quotes** around all keys and strings (no trailing commas, no functions/undefined).
- `JSON.stringify(obj)` → JS object to JSON string | `JSON.parse(str)` → JSON string to JS object.
- `fetch(url)` returns a **Promise**. Note that `fetch()` does NOT reject on `404`/`500` HTTP errors — always check `if (!res.ok)`!

```javascript
async function getUsers() {
  try {
    const res = await fetch("https://jsonplaceholder.typicode.com/users");
    if (!res.ok) throw new Error("HTTP Error: " + res.status);
    const data = await res.json();
    console.log(data);
  } catch (err) {
    console.error("Failed:", err.message);
  }
}
```
*(For `POST` requests with JSON, pass `method: "POST"`, `headers: { "Content-Type": "application/json" }`, and `body: JSON.stringify(payload)`.)*

---

## 8. Geolocation API & Drag-and-Drop API
### Geolocation API (Requires User Permission + HTTPS/`localhost`)
```javascript
navigator.geolocation.getCurrentPosition(
  pos => console.log(pos.coords.latitude, pos.coords.longitude),
  err => console.log("Error:", err.message) // e.g. PERMISSION_DENIED
);
```
- `getCurrentPosition()` fetches location once; `watchPosition()` tracks continuous movement.

### Drag and Drop API
```html
<div id="card" draggable="true">Task 1</div>
<div id="zone">Drop Here</div>
```
```javascript
card.addEventListener("dragstart", e => e.dataTransfer.setData("text/plain", e.target.id));
zone.addEventListener("dragover", e => e.preventDefault()); // REQUIRED so drop can fire!
zone.addEventListener("drop", e => {
  e.preventDefault();
  const id = e.dataTransfer.getData("text/plain");
  zone.appendChild(document.getElementById(id));
});
```

> [!IMPORTANT]
> **Top 5 Unit V Exam Traps:**
> 1. **`getMonth()` is 0-indexed:** January = `0`, December = `11`!
> 2. **`addEventListener("click", fn)`:** Pass `fn` **without `()`** so it waits for the click.
> 3. **`localStorage` stores strings only:** Use `JSON.stringify()` and `JSON.parse()` for objects/arrays; missing keys return `null`.
> 4. **`fetch()` on 404/500:** Does NOT throw automatically — check `if (!res.ok)`.
> 5. **Drag & Drop:** Calling `e.preventDefault()` in **`dragover`** is mandatory for `drop` to fire (and always add keyboard button alternatives!).

---

## Practice MCQs (30 Questions — Based Strictly on This Reading Material)

1. Which JavaScript loop is guaranteed to execute its body AT LEAST ONCE even if the condition is initially false?
   - A. `for`
   - B. `while`
   - C. `do...while`
   - D. `for...of`

2. Which loop is best for iterating directly over the values of an array `marks = [80, 90, 70]`?
   - A. `for...in`
   - B. `for...of`
   - C. `do...while`
   - D. `switch`

3. What is a Callback Function?
   - A. A function passed as an argument to another function
   - B. A function with no `return`
   - C. A loop inside `try...catch`
   - D. A CSS animation

4. What is the output of `[1, 2, 3, 4].filter(n => n > 2).map(n => n * 10)`?
   - A. `[10, 20]`
   - B. `[30, 40]`
   - C. `[3, 4]`
   - D. `70`

5. Which array method combines all elements of an array into a single accumulated value (such as a sum)?
   - A. `map()`
   - B. `filter()`
   - C. `reduce()`
   - D. `find()`

6. What does a Closure allow an inner function to do?
   - A. Skip syntax checking
   - B. Remember variables from its outer scope even after the outer function has returned
   - C. Bypass `localStorage` limits
   - D. Convert HTML into JSON

7. Which DOM selector method selects ALL elements matching a CSS selector?
   - A. `document.getElementById()`
   - B. `document.querySelector()`
   - C. `document.querySelectorAll()`
   - D. `document.selectOne()`

8. Why should `document.getElementById("msg")` NOT include a `#` before `"msg"`?
   - A. `getElementById` expects the ID string directly without `#` (only `querySelector` uses `#`)
   - B. `#` is for classes
   - C. `#` causes a `SyntaxError`
   - D. IDs cannot be selected in JS

9. How does `el.textContent` differ from `el.innerHTML`?
   - A. `textContent` inserts safe plain text; `innerHTML` parses HTML tags inside the string
   - B. `innerHTML` is safer against XSS
   - C. `textContent` deletes the element
   - D. They are identical

10. Which property reads what a user typed into `<input id="nameInput">`?
    - A. `nameInput.textContent`
    - B. `nameInput.innerHTML`
    - C. `nameInput.value`
    - D. `nameInput.placeholder`

11. How do you set CSS `background-color` via JavaScript `element.style`?
    - A. `el.style.background-color = "gold";`
    - B. `el.style.backgroundColor = "gold";`
    - C. `el.css.background = "gold";`
    - D. `el.backgroundColor = "gold";`

12. Which `classList` method adds a class if absent and removes it if already present?
    - A. `classList.switch()`
    - B. `classList.toggle()`
    - C. `classList.flip()`
    - D. `classList.change()`

13. Why is `btn.addEventListener("click", handleClick())` (with parentheses `()`) a bug?
    - A. `addEventListener` cannot run functions
    - B. Adding `()` invokes `handleClick` immediately on page load instead of waiting for a click
    - C. `"click"` must be uppercase
    - D. It deletes the button

14. What does `event.preventDefault()` do inside a form's `submit` event listener?
    - A. Clears all inputs
    - B. Stops the browser's default page reload on form submit
    - C. Disables JavaScript
    - D. Submits the form twice

15. What is the difference between the `input` and `change` events on a text box?
    - A. `input` fires on every keystroke; `change` fires after editing finishes/focus leaves
    - B. `change` fires on every keystroke
    - C. `input` only fires on submit
    - D. They are identical

16. Which ARIA attribute should JavaScript update on a dynamic status paragraph so screen readers announce updates automatically?
    - A. `aria-hidden`
    - B. `aria-live="polite"`
    - C. `aria-disabled`
    - D. `aria-placeholder`

17. What does `/^[6-9]\d{9}$/.test("9876543210")` return?
    - A. `"9876543210"`
    - B. `true`
    - C. `false`
    - D. `10`

18. Why is `.trim()` called on `input.value` before checking if a field is empty?
    - A. To convert it to uppercase
    - B. To remove leading/trailing spaces so `"   "` doesn't pass as valid non-empty text
    - C. To encrypt the text
    - D. To turn strings into numbers

19. What does `new Date("2026-01-15").getMonth()` return in JavaScript?
    - A. `1`
    - B. `0` (because months are 0-indexed: 0 = Jan, 11 = Dec)
    - C. `15`
    - D. `"January"`

20. Which timer function runs repeatedly every 1000 ms (used for a live digital clock), and which stops it?
    - A. `setTimeout` and `stopTimeout`
    - B. `setInterval` and `clearInterval`
    - C. `repeat` and `break`
    - D. `watchPosition` and `clearWatch`

21. Which `<video>` event fires continuously during playback so you can update a progress bar, vs when playback finishes?
    - A. `play` and `pause`
    - B. `timeupdate` and `ended`
    - C. `error` and `volumechange`
    - D. `loadedmetadata` and `play`

22. What is the main difference between `localStorage` and `sessionStorage`?
    - A. `localStorage` persists after browser restarts; `sessionStorage` clears when the tab closes
    - B. `sessionStorage` persists permanently; `localStorage` clears on refresh
    - C. `localStorage` stores objects without JSON
    - D. They are identical

23. What does `localStorage.getItem("missingKey")` return?
    - A. `undefined`
    - B. `null`
    - C. `false`
    - D. `""`

24. Why must you use `JSON.stringify()` before saving an object or array to `localStorage`?
    - A. `localStorage` only stores strings
    - B. `JSON.stringify()` encrypts passwords
    - C. `localStorage` only accepts arrays
    - D. Otherwise `getItem()` returns `0`

25. Which JSON rule must be followed for valid JSON text?
    - A. Keys can be unquoted
    - B. Keys and string values must use double quotes, with no trailing commas
    - C. Single quotes `'...'` are required
    - D. Functions are allowed inside JSON

26. Why should `fetch()` code check `if (!res.ok)` before calling `res.json()`?
    - A. `fetch()` does not reject on HTTP `404` or `500` errors — it resolves with `res.ok === false`
    - B. `res.ok` parses JSON automatically
    - C. Otherwise `fetch()` sends a POST request
    - D. `res.ok` removes `localStorage`

27. Which browser object provides `getCurrentPosition()` and `watchPosition()`?
    - A. `window.location`
    - B. `navigator.geolocation`
    - C. `document.coords`
    - D. `localStorage.geo`

28. Inside the Geolocation success callback `pos => { ... }`, how do you read latitude and longitude?
    - A. `pos.lat` and `pos.lng`
    - B. `pos.coords.latitude` and `pos.coords.longitude`
    - C. `pos.location.x` and `pos.location.y`
    - D. `pos.gps[0]` and `pos.gps[1]`

29. In the Drag and Drop API, what MUST you call inside the `dragover` listener on the drop target so the `drop` event can fire?
    - A. `e.stopPropagation()`
    - B. `e.preventDefault()`
    - C. `e.dataTransfer.clear()`
    - D. `e.target.remove()`

30. Which property on Drag events carries the dragged item's ID or text between `dragstart` and `drop`?
    - A. `e.clipboard`
    - B. `e.dataTransfer`
    - C. `e.storage`
    - D. `e.dataset`

<details>
<summary><strong>Click to View Answer Key &amp; Explanations (Unit V)</strong></summary>

1. **C** — `do...while` runs once before checking the condition.
2. **B** — `for...of` loops directly over array/iterable values.
3. **A** — A callback is a function passed as an argument to another function.
4. **B** — `filter` keeps `[3, 4]`, then `map` multiplies each by `10` → `[30, 40]`.
5. **C** — `reduce()` combines array elements into a single accumulated result.
6. **B** — Closures retain access to outer lexical variables after the outer function finishes.
7. **C** — `document.querySelectorAll()` returns a `NodeList` of all matches.
8. **A** — `getElementById("msg")` takes the plain ID without `#`.
9. **A** — `textContent` is plain text (safe); `innerHTML` parses HTML markup.
10. **C** — Form controls store typed/selected data in `.value`.
11. **B** — Multi-word CSS properties use camelCase on `element.style`.
12. **B** — `classList.toggle()` adds/removes a class cleanly.
13. **B** — Adding `()` calls the function immediately during setup instead of on click.
14. **B** — `event.preventDefault()` stops the browser's default submit reload.
15. **A** — `input` fires immediately on every keystroke; `change` fires on commit/blur.
16. **B** — `aria-live="polite"` causes screen readers to announce dynamic updates.
17. **B** — `"9876543210"` starts with `6–9` followed by 9 digits → `true`.
18. **B** — `.trim()` strips whitespace so space-only entries are caught.
19. **B** — `getMonth()` is 0-indexed (`0` = January).
20. **B** — `setInterval(fn, 1000)` repeats every second; `clearInterval()` stops it.
21. **B** — `timeupdate` fires during playback; `ended` fires when playback finishes.
22. **A** — `localStorage` persists across browser restarts; `sessionStorage` clears on tab close.
23. **B** — Missing keys in Web Storage return `null`.
24. **A** — Web Storage only stores strings, so objects/arrays need `JSON.stringify()`.
25. **B** — JSON requires double quotes on keys/strings and forbids trailing commas.
26. **A** — `fetch()` resolves even on 404/500 statuses, setting `res.ok = false`.
27. **B** — `navigator.geolocation` provides `getCurrentPosition()` and `watchPosition()`.
28. **B** — Coordinates live on `pos.coords.latitude` and `pos.coords.longitude`.
29. **B** — Calling `e.preventDefault()` in `dragover` allows dropping.
30. **B** — `e.dataTransfer.setData()` / `getData()` passes dragged data.

</details>

---

[← Prev: Unit IV](Unit-04-JavaScript-Fundamentals.md) · [🏠 Home](README.md) · [Next: Unit VI →](Unit-06-Web-App-Development-and-Deployment.md)
