# JavaScript Fundamentals: Complete Teaching Plan

**Modules covered**
1. Setup, `console.log`, variables (`let`/`const`) and data types
2. Operators, `if/else`, `switch` and the ternary operator
3. Loops (`for`, `while`, `do...while`), `break`/`continue` and patterns


---

## Course Overview

### Learning Outcomes
By the end of this plan, learners will be able to:
- Set up a JavaScript environment and run code in the browser and Node.js
- Print and debug output using `console.log`
- Declare variables correctly with `let` and `const`, and choose the right data type
- Use operators to compute values and compare them
- Control program flow with `if/else`, `switch` and the ternary operator
- Repeat tasks with `for`, `while` and `do...while` loops
- Use `break` and `continue` to control loops
- Print number and star patterns using nested loops

### Prerequisites
- A laptop with internet access
- Basic computer skills (creating folders and files)

### Tools Needed
- Visual Studio Code (editor)
- Node.js (LTS version)
- Google Chrome (DevTools console)
- Optional: Live Server extension for VS Code

### Session Map

| Session | Topic | Duration |
|---|---|---|
| 1 | Setup and `console.log` | 90 min |
| 2 | Variables (`let`/`const`) and data types | 90 min |
| 3 | Operators | 90 min |
| 4 | `if/else`, `switch`, ternary | 90 min |
| 5 | Loops, `break`, `continue` | 90 min |
| 6 | Patterns with nested loops | 90 min |
| 7 | Review, mini project and assessment | 30-60 min |

---

### Objectives
- Explain what JavaScript is and where it runs
- Install tools and run a first program
- Use `console.log` effectively


### Key Concepts

**Two ways to run JavaScript**

1. **Browser:** create `index.html` and `script.js`, link with `<script src="script.js"></script>`, and open the DevTools console (F12).
2. **Node.js:** create `app.js` and run `node app.js` in the terminal.

**`console.log` basics**
```javascript
console.log("Hello, World!");
console.log(42);
console.log(true);
console.log("My age is", 25);          // multiple arguments
console.log(`Sum is ${10 + 5}`);       // template literal
```

**Other useful console methods**
```javascript
console.error("Something went wrong");
console.warn("Be careful");
console.table([{ name: "Asha", age: 20 }, { name: "Ravi", age: 22 }]);
```

**Comments**
```javascript
// Single-line comment
/* Multi-line
   comment */
```

**Semicolons and statements:** each instruction is a statement; semicolons are recommended for consistency.

### Common Mistakes
- Forgetting quotes around text: `console.log(Hello)` causes a ReferenceError
- Typos such as `Console.log` (JavaScript is case-sensitive)
- Mismatched quotes: `"Hello'`

### Practice Exercises
1. Print your name, city and favorite hobby on three separate lines.
2. Print `I am learning JavaScript` using a template literal and a variable-free expression like `${2 + 3}`.
3. Print a small ASCII box using multiple `console.log` calls.

---

## Session 2: Variables (`let`/`const`) and Data Types (90 min)

### Objectives
- Declare and update variables
- Choose between `let` and `const`
- Identify and use the primitive data types
- Check types using `typeof`


### Key Concepts

**Variables are labeled boxes that store values**
```javascript
let age = 20;
age = 21;              // allowed: let can be reassigned

const PI = 3.14159;
// PI = 3;             // TypeError: const cannot be reassigned
```

**Rule of thumb:** use `const` by default; use `let` only when the value must change. Avoid `var` in modern code (mention briefly why: function scope and hoisting surprises).

**Naming rules**
- Can contain letters, digits, `_` and `$`; cannot start with a digit
- Case-sensitive (`age` and `Age` differ)
- Cannot use reserved words (`let`, `if`, `for`...)
- Use camelCase: `studentName`, `totalMarks`

**Primitive data types**

| Type | Example | Notes |
|---|---|---|
| `string` | `"Hello"`, `'Hi'`, `` `Hey` `` | Text |
| `number` | `42`, `3.14`, `-7` | Integers and decimals share one type |
| `boolean` | `true`, `false` | Logical values |
| `undefined` | `let x;` | Declared but no value assigned |
| `null` | `let y = null;` | Intentional "no value" |
| `bigint` | `123n` | Very large integers |
| `symbol` | `Symbol("id")` | Unique identifiers (just mention) |

Non-primitive: objects, arrays and functions (introduced later).

**`typeof`**
```javascript
console.log(typeof "Hi");        // "string"
console.log(typeof 10);          // "number"
console.log(typeof true);        // "boolean"
console.log(typeof undefined);   // "undefined"
console.log(typeof null);        // "object"  (famous historical quirk!)
```

**Special number values:** `NaN` (not a number), `Infinity`.
```javascript
console.log("abc" * 2);   // NaN
console.log(1 / 0);       // Infinity
```

**Type conversion**
```javascript
Number("42");        // 42
Number("abc");       // NaN
String(100);         // "100"
Boolean(0);          // false
parseInt("15px");    // 15
parseFloat("3.5kg"); // 3.5
```

**Type coercion gotchas**
```javascript
console.log("5" + 2);   // "52" (string concatenation)
console.log("5" - 2);   // 3   (numeric subtraction)
console.log(true + 1);  // 2
```

**Truthy and falsy values:** falsy are `false`, `0`, `""`, `null`, `undefined`, `NaN`. Everything else is truthy.

### Common Mistakes
- Using `const` and then reassigning
- Declaring the same `let` variable twice in the same scope
- Confusing `null` and `undefined`
- Expecting `"5" + 2` to equal `7`

### Practice Exercises
1. Create variables for `name`, `age`, `height`, `isStudent`, and print each with its `typeof`.
2. Swap the values of two variables using a temporary third variable.
3. Predict the output (then verify): `"10" + 5`, `"10" - 5`, `"3" * "4"`, `Number("")`.
4. Convert the string `"250.75"` to a number and print its integer part.

---


### Objectives
- Apply arithmetic, assignment, comparison and logical operators
- Understand `==` vs `===`
- Know operator precedence


### Key Concepts

**Arithmetic:** `+ - * / % **` and `++ --`
```javascript
console.log(10 % 3);    // 1 (remainder)
console.log(2 ** 3);    // 8 (power)
let count = 5;
count++;                // 6
```

**Assignment:** `= += -= *= /= %= **=`
```javascript
let total = 10;
total += 5;   // 15
```

**Comparison:** `> < >= <=` and equality
```javascript
console.log(5 == "5");    // true  (loose, with coercion)
console.log(5 === "5");   // false (strict, recommended)
console.log(5 !== "5");   // true
```
**Teaching tip:** always teach `===` and `!==` as the default.

**Logical operators:** `&&` (AND), `||` (OR), `!` (NOT)

| A | B | A && B | A \|\| B |
|---|---|---|---|
| true | true | true | true |
| true | false | false | true |
| false | true | false | true |
| false | false | false | false |

```javascript
let age = 20, hasId = true;
console.log(age >= 18 && hasId);   // true
console.log(!hasId);               // false
```

**Short-circuit and default values**
```javascript
const username = "" || "Guest";    // "Guest"
const score = 0 ?? 100;            // 0 (?? only replaces null/undefined)
```

**Operator precedence:** parentheses, then `**`, then `* / %`, then `+ -`, then comparison, then `&&`, then `||`. Encourage parentheses for clarity.

**Other helpful operators (brief):** string concatenation with `+`, unary `+` and `-`, `typeof`.

### Common Mistakes
- Using `=` instead of `===` in comparisons
- Forgetting that `%` returns the remainder
- Chained comparisons like `1 < x < 10` (use `x > 1 && x < 10`)
- Floating point surprise: `0.1 + 0.2 !== 0.3`

### Practice Exercises
1. Compute the area and perimeter of a rectangle from two variables.
2. Check if a number is even using `%`.
3. Convert 98.6 degrees Fahrenheit to Celsius: `(F - 32) * 5 / 9`.
4. Predict outputs: `5 > 3 && 2 > 4`, `!(10 === "10")`, `null ?? "x"`.

---

## Session 4: `if/else`, `switch` and the Ternary Operator (90 min)

### Objectives
- Make decisions using `if`, `else if`, `else`
- Use `switch` for multi-way branching
- Write concise conditions with the ternary operator
- Choose the right tool for each situation


### Key Concepts

**`if / else if / else`**
```javascript
const marks = 82;

if (marks >= 90) {
  console.log("Grade A+");
} else if (marks >= 75) {
  console.log("Grade A");
} else if (marks >= 60) {
  console.log("Grade B");
} else {
  console.log("Needs improvement");
}
```

**Nested conditions**
```javascript
const age = 20, hasLicense = true;
if (age >= 18) {
  if (hasLicense) {
    console.log("You can drive");
  } else {
    console.log("Get a license first");
  }
}
```
Show the cleaner equivalent: `if (age >= 18 && hasLicense)`.

**`switch`**
```javascript
const day = 3;
switch (day) {
  case 1:
    console.log("Monday");
    break;
  case 2:
    console.log("Tuesday");
    break;
  case 3:
    console.log("Wednesday");
    break;
  default:
    console.log("Another day");
}
```

**Fall-through (grouping cases)**
```javascript
const month = 2;
switch (month) {
  case 12:
  case 1:
  case 2:
    console.log("Winter");
    break;
  case 6:
  case 7:
  case 8:
    console.log("Summer");
    break;
  default:
    console.log("Other season");
}
```
Demonstrate what happens when `break` is forgotten.

**Ternary operator:** `condition ? valueIfTrue : valueIfFalse`
```javascript
const age = 17;
const status = age >= 18 ? "Adult" : "Minor";
console.log(status);   // "Minor"

// Nested (use sparingly)
const n = 0;
const sign = n > 0 ? "positive" : n < 0 ? "negative" : "zero";
```

**When to use which**

| Situation | Best choice |
|---|---|
| Ranges or complex conditions | `if / else if` |
| One variable compared against exact values | `switch` |
| Simple two-way value assignment | Ternary |

### Common Mistakes
- Missing `break` in `switch`
- Using `=` instead of `===` inside `if`
- `switch` uses strict comparison (`"1"` does not match `1`)
- Overusing nested ternaries, which hurts readability

### Practice Exercises
1. Check whether a number is positive, negative or zero.
2. Find the largest of three numbers.
3. Leap year checker: divisible by 4 and not by 100, or divisible by 400.
4. Build a simple calculator with `switch` on operators `+ - * /`.
5. Print "Pass" or "Fail" using a ternary, with pass mark 40.
6. Day-of-week name from a number (1 to 7) using `switch`, with a `default` for invalid input.

---


### Objectives
- Explain why loops exist (avoid repetition)
- Write `for`, `while` and `do...while` loops
- Control loops with `break` and `continue`
- Avoid infinite loops



### Key Concepts

**`for` loop anatomy:** `for (initialization; condition; update) { body }`
```javascript
for (let i = 1; i <= 5; i++) {
  console.log(i);
}
```
Trace the execution on the board in a table of `i`, condition result and output.

**Common `for` examples**
```javascript
// Counting down
for (let i = 5; i >= 1; i--) console.log(i);

// Step of 2
for (let i = 0; i <= 10; i += 2) console.log(i);

// Sum of 1 to 100
let sum = 0;
for (let i = 1; i <= 100; i++) sum += i;
console.log(sum);   // 5050
```

**`while` loop** (use when the number of iterations is not known in advance)
```javascript
let n = 1;
while (n <= 5) {
  console.log(n);
  n++;
}

// Digit counting
let num = 12345, digits = 0;
while (num > 0) {
  num = Math.floor(num / 10);
  digits++;
}
console.log(digits);   // 5
```

**`do...while` loop** (runs the body at least once)
```javascript
let x = 10;
do {
  console.log("Runs once even though condition is false");
  x++;
} while (x < 5);
```

**Choosing a loop**

| Loop | Best for |
|---|---|
| `for` | Known number of iterations |
| `while` | Repeat until a condition changes |
| `do...while` | Must run at least once (menus, input validation) |

**`break`:** exit the loop immediately
```javascript
for (let i = 1; i <= 10; i++) {
  if (i === 6) break;
  console.log(i);          // 1 2 3 4 5
}
```

**`continue`:** skip the current iteration
```javascript
for (let i = 1; i <= 10; i++) {
  if (i % 2 === 0) continue;
  console.log(i);          // 1 3 5 7 9
}
```

**Infinite loops:** forgetting the update step. Show a safe demo and how to stop it (`Ctrl + C` in the terminal).
```javascript
// DON'T run: i never changes
// let i = 1;
// while (i <= 5) { console.log(i); }
```

**Bonus (optional preview):** `for...of` for strings and arrays.

### Common Mistakes
- Off-by-one errors (`<` vs `<=`)
- Forgetting the update step, causing an infinite loop
- Placing `continue` before the increment in a `while` loop, which skips the increment and loops forever
- Using `;` right after `for (...)`

### Practice Exercises
1. Print numbers 1 to 20, then 20 to 1.
2. Print the multiplication table of a given number.
3. Sum of the first `n` natural numbers and the factorial of `n`.
4. Count the digits and compute the digit sum of a number.
5. Print all even numbers from 1 to 50 using `continue`.
6. Find the first number between 1 and 100 divisible by both 7 and 9 using `break`.
7. Reverse a number (e.g., 1234 becomes 4321) using `while`.
8. Check if a number is prime.

---

## Session 6: Patterns with Nested Loops (90 min)

### Objectives
- Understand nested loops (outer loop = rows, inner loop = columns)
- Build a repeatable method for solving any pattern
- Print star, number and alphabet patterns



### The 4-Step Pattern Method 
1. **Count the rows.** This decides the outer loop.
2. **For each row, count the columns** (stars, numbers, spaces) and find how they relate to the row number.
3. **Write the inner loop(s)** for spaces and symbols.
4. **Print a newline** after each row.

> Because `console.log` always adds a newline, build each row as a string and print once per row.

### Pattern 1: Rectangle (4 rows, 5 columns)
```
*****
*****
*****
*****
```
```javascript
for (let i = 1; i <= 4; i++) {
  let row = "";
  for (let j = 1; j <= 5; j++) {
    row += "*";
  }
  console.log(row);
}
```

### Pattern 2: Right triangle
```
*
**
***
****
*****
```
```javascript
const n = 5;
for (let i = 1; i <= n; i++) {
  let row = "";
  for (let j = 1; j <= i; j++) row += "*";
  console.log(row);
}
```
**Relation:** stars in row `i` = `i`.

### Pattern 3: Inverted right triangle
```
*****
****
***
**
*
```
```javascript
for (let i = n; i >= 1; i--) {
  let row = "";
  for (let j = 1; j <= i; j++) row += "*";
  console.log(row);
}
```

### Pattern 4: Pyramid
```
    *
   ***
  *****
 *******
*********
```
```javascript
const n = 5;
for (let i = 1; i <= n; i++) {
  let row = "";
  for (let s = 1; s <= n - i; s++) row += " ";        // spaces
  for (let k = 1; k <= 2 * i - 1; k++) row += "*";    // stars
  console.log(row);
}
```
**Relations:** spaces = `n - i`, stars = `2i - 1`.

### Pattern 5: Number triangle
```
1
12
123
1234
12345
```
```javascript
for (let i = 1; i <= 5; i++) {
  let row = "";
  for (let j = 1; j <= i; j++) row += j;
  console.log(row);
}
```

### Pattern 6: Repeated row number
```
1
22
333
4444
55555
```
```javascript
for (let i = 1; i <= 5; i++) {
  let row = "";
  for (let j = 1; j <= i; j++) row += i;
  console.log(row);
}
```

### Pattern 7: Floyd's triangle
```
1
2 3
4 5 6
7 8 9 10
```
```javascript
let num = 1;
for (let i = 1; i <= 4; i++) {
  let row = "";
  for (let j = 1; j <= i; j++) row += num++ + " ";
  console.log(row.trim());
}
```

### Pattern 8: Alphabet triangle
```
A
AB
ABC
ABCD
```
```javascript
for (let i = 1; i <= 4; i++) {
  let row = "";
  for (let j = 0; j < i; j++) row += String.fromCharCode(65 + j);
  console.log(row);
}
```

### Pattern 9: Hollow square
```
*****
*   *
*   *
*   *
*****
```
```javascript
const n = 5;
for (let i = 1; i <= n; i++) {
  let row = "";
  for (let j = 1; j <= n; j++) {
    row += (i === 1 || i === n || j === 1 || j === n) ? "*" : " ";
  }
  console.log(row);
}
```
This pattern reinforces the ternary operator and logical operators from Module 2.

### Pattern 10: Diamond (challenge)
Combine the pyramid and the inverted pyramid. Ask learners to derive the spaces and stars relations themselves.

### Practice Exercises
**Level 1 (Easy):** square, right triangle, inverted triangle, number triangle
**Level 2 (Medium):** pyramid, repeated number triangle, alphabet triangle, Floyd's triangle
**Level 3 (Challenge):** hollow square, hollow pyramid, diamond, Pascal's triangle

### Common Mistakes
- Using the wrong loop bounds for spaces vs stars
- Forgetting to reset the `row` string for each new row
- Printing inside the inner loop instead of after it

---

# Session 7: Review, Mini Project and Assessment 

## Review Activities
- Rapid-fire quiz (10 questions across all three modules)
- "Spot the bug" debugging round using the broken snippets below
- Peer code review in pairs

### Spot the Bug Samples
```javascript
// 1
const total = 10;
total = total + 5;

// 2
let age = 18;
if (age = 18) { console.log("Adult"); }

// 3
for (let i = 1; i <= 5; i++); {
  console.log(i);
}

// 4
switch (2) {
  case 1: console.log("One");
  case 2: console.log("Two");
  case 3: console.log("Three");
}
```
*Expected findings:* (1) reassigning `const`; (2) `=` instead of `===`; (3) stray semicolon after `for`; (4) missing `break`, causing fall-through.

## Mini Project Options (choose one)

1. **Student Grade Report:** store marks in variables, compute total and percentage, assign a grade with `if/else`, print the result.
2. **Number Guessing Logic (no input):** use a fixed secret number and a loop with `break` to find it from 1 to 100.
3. **Pattern Studio:** print a pyramid, a number triangle and a hollow square, with the size stored in a `const`.
4. **FizzBuzz and Friends:** FizzBuzz 1 to 50, prime numbers up to 100, and multiplication tables for 1 to 10.

### FizzBuzz Reference
```javascript
for (let i = 1; i <= 50; i++) {
  if (i % 15 === 0) console.log("FizzBuzz");
  else if (i % 3 === 0) console.log("Fizz");
  else if (i % 5 === 0) console.log("Buzz");
  else console.log(i);
}
```

---

# Assessment

## Quiz (sample questions)

1. Which keyword declares a variable that cannot be reassigned?
   a) `let`  b) `const`  c) `var`  d) `static` → **b**
2. What does `typeof null` return? → **"object"**
3. Output of `"5" + 3`? → **"53"**
4. Output of `"5" - 3`? → **2**
5. Which equality operator checks type and value? → **`===`**
6. Which loop always runs at least once? → **`do...while`**
7. What does `continue` do? → **Skips the current iteration**
8. What is the value of `10 % 4`? → **2**
9. In a `switch`, what happens if `break` is missing? → **Execution falls through to the next case**
10. Rewrite using a ternary: `if (x > 0) { r = "yes"; } else { r = "no"; }` → **`const r = x > 0 ? "yes" : "no";`**





# Quick Reference Cheat Sheet

```javascript
// Variables
const PI = 3.14;
let count = 0;

// Types
typeof "text"; typeof 5; typeof true; typeof undefined;

// Operators
+  -  *  /  %  **
=== !== > < >= <=
&& || !  ??

// Conditions
if (a) { } else if (b) { } else { }
switch (x) { case 1: break; default: }
const result = cond ? yes : no;

// Loops
for (let i = 0; i < n; i++) { }
while (cond) { }
do { } while (cond);
break;     // exit loop
continue;  // skip iteration
```