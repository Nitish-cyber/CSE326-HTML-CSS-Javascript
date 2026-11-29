# Unit IV: JavaScript Fundamentals

[← Prev: Unit III](Unit-03-CSS-Cascading-Style-Sheets.md) · [🏠 Home](README.md) · [📂 Unit IV PPT](CSE326%20PPTs/Unit%20IV.pptx) · [Next: Unit V →](Unit-05-Interactive-Web-Development.md)

> [!NOTE]
> **Comprehensive Student Reading Guide + 30 Practice MCQs**  
> Aligned with `Unit IV.pptx` & `k3p26wj/javascript.js`.

![JavaScript Scope and Hoisting](diagram-js-scope-hoisting.svg)

---

## 1. Introduction to JavaScript & How It Runs
- **JavaScript (JS)** is a high-level programming language that adds behavior, logic, and interactivity to webpages. (Note: **JavaScript is NOT Java** — they are completely different languages!)
- **JS Engine:** Chrome and **Node.js** use the **V8 Engine** to convert JavaScript into fast machine code.
- **Browser JavaScript Security Sandbox:** Browser JS **CANNOT** directly read/write local hard drive files, access OS internals, or directly connect to server databases.
- **Node.js** lets you run JavaScript outside the browser from a terminal (`node filename.js`).
- **3 Ways to Add JS to HTML:** Inline (`onclick="..."` — avoid), Internal (`<script>...</script>`), External (`<script src="script.js"></script>` — best!).
- `console.log()` prints output to the browser DevTools Console or terminal (NOT directly onto the webpage).

```javascript
// Single-line comment
/* Multi-line comment */
console.log("Hello JavaScript!");
```
**Output:** `Hello JavaScript!`

---

## 2. Variables & Constants (`var`, `let`, `const`)
A variable is a named container for storing data.

| Keyword | Scope | Can Reassign? | Can Redeclare? | Hoisting Behavior |
|---|---|---|---|---|
| `var` | Function / Global | Yes | Yes | Hoisted as **`undefined`** |
| `let` | Block `{ }` | Yes | **No** | Hoisted in Temporal Dead Zone (`ReferenceError`) |
| `const` | Block `{ }` | **No** | **No** | Hoisted in Temporal Dead Zone (`ReferenceError`) |

```javascript
const college = "LPU";   // Cannot be reassigned (throws TypeError if changed)
let score = 50;
score = 75;              // Allowed with let
console.log(college, score);
```
**Output:** `LPU 75`

*(Important: `const` must be initialized when declared — `const PI;` causes a `SyntaxError`! Also, properties inside a `const` object like `student.age = 21` CAN still be modified.)*

---

## 3. Scope, Shadowing & Hoisting
### Scope
- **Global Scope:** Declared outside functions/blocks — accessible anywhere.
- **Function Scope (`var`, `let`, `const`):** Declared inside a function — accessible only inside that function.
- **Block Scope (`let`, `const`):** Stay inside `{ ... }` (such as `if` or `for`). Note that `var` **ignores** block scope and leaks outside `{ }`!

### Shadowing
A local variable with the same name hides (shadows) the outer variable inside its scope without changing the outer one:
```javascript
let x = 10;
function demo() {
  let x = 20;
  console.log(x); // 20 (local)
}
demo();
console.log(x);   // 10 (outer unchanged!)
```
**Output:** `20`, then `10`.

### Hoisting
During compilation, declarations move to the top of their scope (initializations do NOT move!):
```javascript
console.log(a); // undefined (var is hoisted with undefined)
var a = 5;

greet();        // "Good morning" (function declarations are fully hoisted!)
function greet() {
  console.log("Good morning");
}
```
*(Accessing `let` or `const` before their declaration line throws `ReferenceError: Cannot access '...' before initialization` — known as the **Temporal Dead Zone**.)*

---

## 4. Data Types, `typeof`, Type Conversion & Truthy/Falsy
- **Primitive Types:** `String` (`"Aman"`), `Number` (`25`, `3.14`), `Boolean` (`true`/`false`), `Undefined` (declared, no value), `Null` (intentional empty value), `BigInt`, `Symbol`.
- **Object Types:** `Object` (`{}`), `Array` (`[]`), `Function`.
- **Dynamic Typing:** A variable can hold a number first (`let x = 10;`) and later hold a string (`x = "Hi";`).
- **`typeof` Quirks:** `typeof 85.4` is `"number"`; `typeof null` is `"object"` (legacy quirk); `typeof [1, 2]` is `"object"` (use `Array.isArray(arr)` to check arrays!).

### Type Coercion & Parsing
```javascript
console.log(5 + "5");          // "55" (+ joins as string!)
console.log(5 - "2");          // 3    (-, *, / convert strings to numbers)
console.log(Number("Hello"));  // NaN  (Not-a-Number; typeof NaN is "number")
console.log(parseInt("45px", 10)); // 45
console.log(parseFloat("3.14kg")); // 3.14
```
- **6 Falsy Values:** `false`, `0`, `""`, `null`, `undefined`, `NaN`. Everything else (including `[]`, `{}`, `"0"`, `"false"`) is **truthy**!

---

## 5. Operators & Expressions
- **Arithmetic:** `+`, `-`, `*`, `/`, `%` (remainder: `17 % 5` = `2`), `**` (power: `2 ** 4` = `16`).
- **Equality (`==` vs `===`):**
  - `5 == "5"` → `true` (loose equality converts types).
  - `5 === "5"` → `false` (strict equality checks BOTH value and type — always prefer `===` and `!==`!).
- **Logical:** `&&` (AND), `||` (OR), `!` (NOT).
- **Assignment:** `+=`, `-=`, `*=`, `/=`.
- **Ternary Operator:** `let res = marks >= 40 ? "Pass" : "Fail";`.

```javascript
let x = 5;
console.log(x == "5");  // true
console.log(x === "5"); // false
console.log(x++);       // prints 5, then x becomes 6 (post-increment)
```

---

## 6. Strings & String Methods
Strings are **immutable** (methods return a new string without changing the original).
```javascript
const name = "  JavaScript  ";
console.log(name.length);             // 14 (property, NO parentheses!)
console.log(name.trim().toUpperCase()); // "JAVASCRIPT"
console.log("JavaScript".slice(0, 4));  // "Java"
console.log("CSE326".includes("326"));  // true
console.log("HTML,CSS,JS".split(","));  // ["HTML", "CSS", "JS"]
console.log(`Course: ${10 + 20}`);      // "Course: 30" (Template literal with backticks)
```

---

## 7. Conditional Statements (`if / else if / else` & `switch`)
```javascript
let marks = 85;
if (marks >= 90) {
  console.log("Grade A+");
} else if (marks >= 75) {
  console.log("Grade A");
} else {
  console.log("Pass");
}
```
**Output:** `Grade A`

- **`switch`:** Compares cases using strict equality **`===`**. Always include **`break;`** to stop fall-through into the next `case`!
- **`break` vs `continue`:** `break` exits a loop or `switch` immediately; `continue` skips just the current loop iteration.

---

## 8. Functions (Declaration, Expression & Arrow)
1. **Function Declaration (Hoisted):** `function add(a, b) { return a + b; }`
2. **Function Expression:** `const multiply = function(a, b) { return a * b; };`
3. **Arrow Function (Shorter ES6 syntax):** `const subtract = (a, b) => a - b;`
   - Single parameter can omit `()`: `const sq = n => n * n;` (`sq(6)` → `36`).
   - If you use `{}` in an arrow function, you **must** write `return` (otherwise it returns `undefined`!).
   - Functions with no `return` statement return **`undefined`**.

---

## 9. Arrays & Array Operations
Arrays are zero-indexed ordered lists (`arr[0]` is first; `arr[arr.length - 1]` is last).
```javascript
const fruits = ["apple", "banana", "orange"];
fruits.push("kiwi");    // adds to END
fruits.pop();           // removes from END
fruits.unshift("mango");// adds to START
fruits.shift();         // removes from START
console.log(fruits.indexOf("missing")); // -1 if not found

// slice() copies without changing original; splice() modifies original!
const part = fruits.slice(0, 2);
fruits.splice(1, 1, "pear"); // at index 1, removes 1 item, inserts "pear"
```
- `forEach()` runs a function on each item and returns `undefined`.
- `map()` transforms each item and returns a **new array**.
- `filter()` selects matching items and returns a **new array**.

---

## 10. Objects & Object Manipulation
Objects store **`key: value`** pairs (data properties and method functions).
```javascript
const car = {
  make: "Toyota",
  year: 2022,
  start() {
    return "Engine started: " + this.make;
  }
};
console.log(car.make);          // Dot notation -> "Toyota"
const key = "year";
console.log(car[key]);          // Bracket notation for dynamic keys -> 2022
console.log(car.start());       // "Engine started: Toyota"
console.log(Object.keys(car));  // ["make", "year", "start"]
```
- **Object Constructor:** `function Book(title) { this.title = title; }` → `let b1 = new Book("Web Dev");` using **`new`**.
- **Reference Behavior:** `const b = a;` makes both variables point to the **same** object in memory! Use `{ ...a }` to make a shallow copy.

> [!IMPORTANT]
> **Top 5 Unit IV Exam Traps:**
> 1. **`typeof null` is `"object"`**, and **`typeof [1, 2]` is `"object"`** (use `Array.isArray(arr)`).
> 2. **`var` leaks out of `{}` blocks** and hoists as `undefined`; `let`/`const` throw `ReferenceError` in the Temporal Dead Zone.
> 3. **Arrow `{}` needs `return`:** `(a, b) => { a + b }` returns `undefined`!
> 4. **6 Falsy Values:** `false`, `0`, `""`, `null`, `undefined`, `NaN` (`[]` and `{}` are truthy!).
> 5. **`slice()` vs `splice()`:** `slice()` copies without changing the array; `splice()` modifies the original array.

---

## Practice MCQs (30 Questions — Based Strictly on This Reading Material)

1. Which JavaScript engine converts JS into machine code inside Chrome and Node.js?
   - A. JVM
   - B. V8
   - C. SpiderMonkey
   - D. Chakra

2. For security, what can JavaScript running inside a web browser NOT do directly?
   - A. Update HTML content
   - B. Read or write arbitrary files on the user's hard drive
   - C. Log values with `console.log()`
   - D. Perform arithmetic

3. Which terminal command runs `app.js` using Node.js?
   - A. `run app.js`
   - B. `node app.js`
   - C. `compile app.js`
   - D. `js app.js`

4. What happens when you reassign a `const` variable (`const age = 20; age = 21;`)?
   - A. `age` becomes `21`
   - B. Throws a `TypeError`
   - C. `age` becomes `undefined`
   - D. Ignored silently

5. What happens if you write `const PI;` without assigning an initial value?
   - A. `PI` is `undefined`
   - B. `PI` is `0`
   - C. Throws a `SyntaxError`
   - D. `PI` is `null`

6. What happens when you access a `var` variable BEFORE its declaration line (`console.log(a); var a = 5;`)?
   - A. Prints `5`
   - B. Prints `undefined`
   - C. Throws `ReferenceError`
   - D. Prints `null`

7. What happens when you access a `let` variable BEFORE its declaration line (Temporal Dead Zone)?
   - A. Prints `undefined`
   - B. Throws a `ReferenceError`
   - C. Prints `0`
   - D. Prints `null`

8. What is the output of this scope & shadowing code?
   ```javascript
   let x = 10;
   function demo() {
     let x = 20;
     console.log(x);
   }
   demo();
   console.log(x);
   ```
   - A. `10, 10`
   - B. `20, 20`
   - C. `20, 10`
   - D. `ReferenceError`

9. Which declaration keyword leaks outside an `if (true) { ... }` block because it is NOT block-scoped?
   - A. `let`
   - B. `const`
   - C. `var`
   - D. None of them

10. Why can a `function greet() { ... }` declaration be called on line 1 BEFORE it is written on line 5?
    - A. Function declarations are fully hoisted
    - B. Functions ignore scope
    - C. JavaScript runs bottom-to-top
    - D. `console.log` hoists functions

11. What does `typeof 85.4` return in JavaScript?
    - A. `"float"`
    - B. `"decimal"`
    - C. `"number"`
    - D. `"int"`

12. What does `typeof null` return in JavaScript (due to a legacy quirk)?
    - A. `"null"`
    - B. `"undefined"`
    - C. `"object"`
    - D. `"boolean"`

13. How should you reliably check whether a variable `arr` is an Array?
    - A. `typeof arr === "array"`
    - B. `Array.isArray(arr)`
    - C. `arr.isArray()`
    - D. `typeof arr === "list"`

14. What is the output of `console.log(5 + "5", 5 - "2");`?
    - A. `10, 3`
    - B. `"55", 3`
    - C. `"55", "52"`
    - D. `NaN, 3`

15. What do `Number("Hello")` and `parseInt("45px", 10)` return respectively?
    - A. `0` and `NaN`
    - B. `NaN` and `45`
    - C. `null` and `45`
    - D. `NaN` and `"45"`

16. Which list contains ONLY falsy values in JavaScript?
    - A. `0`, `""`, `null`, `undefined`, `NaN`, `false`
    - B. `[]`, `{}`, `"0"`, `false`
    - C. `0`, `"false"`, `null`, `[]`
    - D. `1`, `""`, `undefined`, `NaN`

17. What is the output of `console.log(5 == "5", 5 === "5");`?
    - A. `true, true`
    - B. `true, false`
    - C. `false, true`
    - D. `false, false`

18. What are the outputs of `17 % 5` and `2 ** 4`?
    - A. `3` and `8`
    - B. `2` and `16`
    - C. `2` and `8`
    - D. `3` and `16`

19. What is the output of `let x = 5; console.log(x++);`?
    - A. `6`
    - B. `5`
    - C. `undefined`
    - D. `4`

20. What does `"  hello  ".trim().toUpperCase()` return?
    - A. `"  HELLO  "`
    - B. `"HELLO"`
    - C. `"hello"`
    - D. `"HELLO  "`

21. What is the output of `"JavaScript".slice(0, 4)`?
    - A. `"JavaS"`
    - B. `"Java"`
    - C. `"avaS"`
    - D. `"Script"`

22. Why does `"hello".length()` cause an error?
    - A. Strings have no length
    - B. `.length` is a property, not a function — remove the `()`
    - C. `"hello"` is immutable
    - D. Use `.size()` instead

23. In a `switch` statement, what happens if you omit `break;` at the end of a `case`?
    - A. SyntaxError
    - B. Execution falls through into the next `case`
    - C. The loop restarts
    - D. Nothing runs

24. What does `const add = (a, b) => { a + b }; console.log(add(2, 3));` print?
    - A. `5`
    - B. `undefined`
    - C. `23`
    - D. `SyntaxError`

25. What does a function return if it has no `return` statement?
    - A. `0`
    - B. `null`
    - C. `undefined`
    - D. `false`

26. Which array method removes the FIRST element of an array, vs adding an element to the END?
    - A. `pop()` removes first; `unshift()` adds to end
    - B. `shift()` removes first; `push()` adds to end
    - C. `splice()` removes first; `slice()` adds to end
    - D. `push()` removes first; `pop()` adds to end

27. What does `fruits.indexOf("missing")` return when `"missing"` is not in `fruits`?
    - A. `null`
    - B. `undefined`
    - C. `-1`
    - D. `0`

28. How does `arr.slice()` differ from `arr.splice()`?
    - A. `slice()` copies without changing the original array; `splice()` modifies the original array
    - B. `splice()` copies without changing; `slice()` mutates
    - C. Both delete the array
    - D. `slice()` returns `undefined`

29. When `const key = "year";`, how do you access the `year` property of `car` dynamically?
    - A. `car.key`
    - B. `car[key]`
    - C. `car->key`
    - D. `Object.get(car, key)`

30. If `const a = { score: 10 }; const b = a; b.score = 50;`, what is `a.score`?
    - A. `10`
    - B. `50`
    - C. `undefined`
    - D. `TypeError`

<details>
<summary><strong>Click to View Answer Key &amp; Explanations (Unit IV)</strong></summary>

1. **B** — Chrome and Node.js use Google's V8 JavaScript engine.
2. **B** — Browser JS is sandboxed and cannot read/write local hard drive files directly.
3. **B** — `node filename.js` executes JS files in Node.js.
4. **B** — Reassigning a `const` variable throws a `TypeError`.
5. **C** — `const` must be initialized at declaration time (`SyntaxError` otherwise).
6. **B** — `var` declarations are hoisted and initialized to `undefined`.
7. **B** — Accessing `let`/`const` in the Temporal Dead Zone throws `ReferenceError`.
8. **C** — Local `x` logs `20`; outer `x` stays `10`.
9. **C** — `var` is function/global-scoped and leaks out of `{}` blocks.
10. **A** — Function declarations are hoisted completely to the top of their scope.
11. **C** — JS uses `"number"` for both integers and decimals.
12. **C** — `typeof null` returns `"object"` due to a legacy JS quirk.
13. **B** — `Array.isArray(arr)` reliably detects arrays.
14. **B** — `+` concatenates into `"55"`, while `-` coerces `"2"` to `2` (`5 - 2 = 3`).
15. **B** — `Number("Hello")` is `NaN`; `parseInt("45px", 10)` parses `45`.
16. **A** — The 6 falsy values are `false`, `0`, `""`, `null`, `undefined`, `NaN`.
17. **B** — `==` coerces (`true`); `===` checks value + type (`false`).
18. **B** — `17 % 5 = 2` (remainder) and `2 ** 4 = 16`.
19. **B** — Post-increment `x++` returns `5` first, then increments `x` to `6`.
20. **B** — `.trim()` removes outer spaces and `.toUpperCase()` converts to `"HELLO"`.
21. **B** — `slice(0, 4)` extracts indices `0, 1, 2, 3` → `"Java"`.
22. **B** — `.length` is a property, not a method.
23. **B** — Without `break;`, execution falls through into subsequent `case` blocks.
24. **B** — Using `{}` in an arrow function requires an explicit `return`; otherwise it returns `undefined`.
25. **C** — Functions without `return` return `undefined`.
26. **B** — `shift()` removes from the start; `push()` adds to the end.
27. **C** — `indexOf()` returns `-1` when an element is not found.
28. **A** — `slice()` is non-mutating; `splice()` mutates the original array.
29. **B** — Use bracket notation `car[key]` when the property name is in a variable.
30. **B** — `b = a` copies the reference, so `b.score = 50` updates `a.score` too.

</details>

---

[← Prev: Unit III](Unit-03-CSS-Cascading-Style-Sheets.md) · [🏠 Home](README.md) · [Next: Unit V →](Unit-05-Interactive-Web-Development.md)
