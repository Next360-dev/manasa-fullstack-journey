# PHASE 3 — JavaScript

**Duration:** 6 weeks (3 blocks of 2 weeks each)
**Goal:** You understand programming logic. You can make a webpage interactive. You can fetch data from an API.

---

## 📋 WHAT'S IN THIS PHASE

**Block 1: Fundamentals (Weeks 1-2)**
- [Variables & Data Types](#concept-1-variables--labeled-boxes-for-data)
- [Functions & Arrays](#concept-4-functions--reusable-blocks-of-code)
- [Objects & Conditions](#concept-6-objects--things-with-properties)
- [Loops & Array Methods](#concept-8-loops--doing-things-repeatedly)

**Block 2: DOM (Weeks 3-4)**
- [DOM Manipulation](#concept-9-what-is-the-dom)
- [Events & Event Listeners](#concept-12-events--responding-to-user-actions)
- [Closures & Event Delegation](#-deep-dive-closures--javascripts-most-confusing-superpower)
- [Debounce & Throttle](#-deep-dive-debounce-and-throttle--dont-fire-too-often)

**Block 3: Fetch (Weeks 5-6)**
- [APIs & Fetch](#concept-14-what-is-an-api)
- [Async/Await & Promises](#concept-16-asyncawait--waiting-for-data)
- [Error Handling](#concept-17-trycatch--handling-errors)
- [ES6 Modules](#-deep-dive-es6-modules--organizing-your-code)

**Also:** [Tasks](#-tasks) · [Common Errors](#-common-errors--how-to-fix-them) · [Checklist](#-before-you-move-on)

---

## 🪝 THE HOOK

Every time you type in a search bar and the page updates without refreshing — that's JavaScript.
Every notification, every button that does something, every countdown timer — JavaScript.
It's the reason websites feel alive instead of being fancy PDFs.

HTML and CSS build a beautiful, static car. JavaScript is the engine that makes it move.

---

## 🧠 THE ANALOGY

```
HTML = the skeleton (structure)
CSS  = the skin (looks)
JavaScript = the brain and muscles (behavior)
```

Without JavaScript, your hospital page is a brochure. With JavaScript, it's an actual app — search filters work, forms submit data, buttons do things, data loads from the internet.

---

## 🛠️ THE CORE CONCEPTS

### BLOCK 1 — Programming Fundamentals (Weeks 1-2)

---

### Concept 1: Variables — labeled boxes for data

A **variable** is a box with a label. You put something in it, give it a name, and grab it later.

```javascript
// let — a variable that can change later
let name = "Manasa";
// Create a box called "name", put "Manasa" in it

name = "Priya";
// Change the value — now name is "Priya"

// const — a variable that CANNOT change (use this by default)
const age = 25;
// Create a box called "age", put 25 in it. This box is locked.

// If you try to change a const, JavaScript will yell at you:
// age = 26;  → ERROR! "Assignment to constant variable"

// var — old way. Don't use it. Seriously. Use let and const.
```

**When to use what:**
- `const` by default — until JavaScript tells you it needs to change
- `let` when you KNOW the value will change (counters, toggles, accumulators)
- `var` — never. Pretend it doesn't exist.

---

### Concept 2: Data types — what kind of thing is it?

```javascript
const name = "Manasa";        // String — text. Always in quotes.
const age = 25;                // Number — no quotes needed
const isStudent = true;         // Boolean — true or false
const children = null;          // Null — intentionally empty
let something;                  // Undefined — not set yet (JavaScript's "I don't know")

// Check the type of anything:
console.log(typeof name);       // "string"
console.log(typeof age);        // "number"
console.log(typeof isStudent);  // "boolean"
```

---

### Concept 3: Operators — making calculations and comparisons

```javascript
// MATH operators
const sum = 10 + 5;        // 15 — addition
const diff = 10 - 5;       // 5 — subtraction
const product = 10 * 5;    // 50 — multiplication
const quotient = 10 / 5;   // 2 — division
const remainder = 10 % 3;  // 1 — modulo (remainder after division)

// COMPARISON operators — always return true or false
10 === 10    // true — "is exactly equal to" (use this, not ==)
10 !== 5     // true — "is not equal to"
10 > 5       // true — greater than
10 < 5       // false — less than
10 >= 10     // true — greater than or equal

// WARNING: Use === not ==
// == is broken JavaScript. It does weird type conversions.
// === is strict comparison. Always use ===.

// LOGICAL operators — combining conditions
true && true    // true — AND (both must be true)
true || false   // true — OR (at least one must be true)
!true           // false — NOT (flips true to false, false to true)

// Real example:
const age = 20;
const hasID = true;

if (age >= 18 && hasID) {
  console.log("You can enter");
}
// Both conditions must be true
```

---

### Concept 4: Functions — reusable blocks of code

A **function** is a recipe. You write the steps once, then call it whenever you need it.

```javascript
// Declare a function — write the recipe
function greet(name) {
  // name = parameter (a variable the function receives)
  return "Hello, " + name + "!";
  // return = the output of the function
}

// Call the function — use the recipe
const message = greet("Manasa");
console.log(message);   // "Hello, Manasa!"

// Function with multiple parameters
function add(a, b) {
  return a + b;
}

console.log(add(5, 3));   // 8

// Arrow function — modern shorter syntax (you'll see this a LOT)
const multiply = (a, b) => {
  return a * b;
};

// Even shorter — if it's just one line, you can skip the return keyword and braces:
const square = (x) => x * x;
// This does the same as: function square(x) { return x * x; }

console.log(square(4));   // 16
```

---

### Concept 5: Arrays — lists of things

An **array** is a list. Multiple items in one variable.

```javascript
// Create an array
const fruits = ["apple", "banana", "orange"];

// Read from an array — index starts at 0!
console.log(fruits[0]);   // "apple"  (first item = index 0)
console.log(fruits[1]);   // "banana" (second item = index 1)
console.log(fruits[2]);   // "orange"

// Array properties and methods
fruits.length;              // 3 — how many items?
fruits.push("grape");       // Add to the END — fruits is now ["apple", "banana", "orange", "grape"]
fruits.pop();               // Remove from the END — returns "grape"
fruits.indexOf("banana");   // 1 — find the index of an item

// .filter() — create a NEW array with only items that pass a test
const numbers = [1, 2, 3, 4, 5, 6];
const evenNumbers = numbers.filter((num) => num % 2 === 0);
// evenNumbers = [2, 4, 6]

// .map() — create a NEW array by transforming every item
const doubled = numbers.map((num) => num * 2);
// doubled = [2, 4, 6, 8, 10, 12]

// .find() — find the FIRST item that matches
const firstEven = numbers.find((num) => num % 2 === 0);
// firstEven = 2

// .forEach() — do something for each item (no new array created)
numbers.forEach((num) => {
  console.log(num);
});
// Prints 1, 2, 3, 4, 5, 6
```

---

### Concept 6: Objects — things with properties

An **object** is a thing that has properties. Each property is a key-value pair.

```javascript
// Create an object
const patient = {
  name: "Priya Sharma",     // key: "name", value: "Priya Sharma"
  age: 25,
  bloodGroup: "A+",
  isActive: true
};

// Read properties — two ways:
console.log(patient.name);          // "Priya Sharma" — dot notation (preferred)
console.log(patient["name"]);       // "Priya Sharma" — bracket notation (rarely needed)

// Update properties
patient.age = 26;                   // Now age is 26
patient.phone = "9876543210";       // Add a new property

// Array of objects — very common pattern
const patients = [
  { name: "Priya", age: 25, bloodGroup: "A+" },
  { name: "Rahul", age: 32, bloodGroup: "B+" },
  { name: "Ananya", age: 28, bloodGroup: "O+" }
];

// Find a patient by property
const found = patients.find((p) => p.name === "Rahul");
// found = { name: "Rahul", age: 32, bloodGroup: "B+" }

// Filter patients by condition
const matches = patients.filter((p) => p.bloodGroup === "A+");
// matches = [{ name: "Priya", age: 25, bloodGroup: "A+" }]
```

---

### Concept 7: Conditions — if this, then that

```javascript
const age = 20;

if (age >= 18) {
  console.log("You are an adult");
} else {
  console.log("You are a minor");
}
// Prints: "You are an adult"

// Multiple conditions
const score = 85;

if (score >= 90) {
  console.log("Grade: A");
} else if (score >= 75) {
  console.log("Grade: B");
} else if (score >= 60) {
  console.log("Grade: C");
} else {
  console.log("Grade: F");
}
// Prints: "Grade: B"

// Ternary operator — shorthand for simple if/else
const message = age >= 18 ? "Adult" : "Minor";
// Same as: if (age >= 18) { message = "Adult" } else { message = "Minor" }
```

---

### Concept 8: Loops — doing things repeatedly

```javascript
// for loop — run a block of code a specific number of times
for (let i = 0; i < 5; i++) {
  // Start with i=0. Run while i < 5. Add 1 to i after each run.
  console.log("Count:", i);
}
// Prints: Count: 0, Count: 1, Count: 2, Count: 3, Count: 4

// for...of — loop through an array (cleaner, use this)
const fruits = ["apple", "banana", "orange"];
for (const fruit of fruits) {
  console.log(fruit);
}

// .forEach() — another way to loop through an array
fruits.forEach((fruit) => {
  console.log(fruit);
});

// .forEach() with index
fruits.forEach((fruit, index) => {
  console.log(index + ": " + fruit);
});
// Prints: 0: apple, 1: banana, 2: orange
```

---

## ✅ MINI CHECK-IN (Block 1)

1. What's the difference between `let` and `const`?
2. What does `.filter()` do?
3. What does `return` do inside a function?
4. How do you read a property from an object?

If you got these, move to Block 2.

---

### BLOCK 2 — The DOM: Making Pages Interactive (Weeks 3-4)

---

### Concept 9: What is the DOM?

The **DOM** (Document Object Model) is the browser's JavaScript version of your HTML.

When the browser loads your HTML, it creates a tree of objects. Every element on your page becomes an object you can read, change, or delete with JavaScript.

**Analogy:** Your HTML file is the blueprint. The DOM is the actual house built from that blueprint. JavaScript is your hand that can reach into the house and change things — move furniture, repaint walls, add new rooms.

---

### Concept 10: Finding elements on the page

```javascript
// Find ONE element (first match)
const header = document.querySelector("h1");
// Find the first <h1> on the page

const button = document.querySelector("#submit-btn");
// Find the element with id="submit-btn"

const card = document.querySelector(".doctor-card");
// Find the first element with class="doctor-card"

// Find MULTIPLE elements (all matches)
const allCards = document.querySelectorAll(".doctor-card");
// Returns a NodeList (like an array) of ALL elements with class="doctor-card"

// You can loop through a NodeList:
allCards.forEach((card) => {
  console.log(card.textContent);
});
```

---

### Concept 11: Reading and changing content

```javascript
const heading = document.querySelector("h1");

// Read content
console.log(heading.textContent);    // Just the text, no HTML tags
console.log(heading.innerHTML);      // Text INCLUDING any HTML tags inside

// Change content
heading.textContent = "Welcome to Mini Ayurvena";
// The <h1> text changes instantly on the page!

// Change styles
heading.style.color = "blue";
heading.style.fontSize = "32px";
// CSS property names use camelCase (backgroundColor, not background-color)

// Add or remove classes
heading.classList.add("highlight");
heading.classList.remove("highlight");
heading.classList.toggle("active");
// toggle = if the class exists, remove it. If it doesn't, add it. Great for dark mode toggles.
```

---

### Concept 12: Events — responding to user actions

Events are how JavaScript knows something happened — a click, a keypress, a form submission.

```javascript
// Listen for a click
const button = document.querySelector("button");

button.addEventListener("click", () => {
  console.log("Button was clicked!");
  // This function runs EVERY TIME the button is clicked
});

// Listen for input changes
const searchInput = document.querySelector("#search");

searchInput.addEventListener("input", (event) => {
  // event = an object with information about what happened
  console.log("User typed:", event.target.value);
  // event.target = the element that triggered the event
  // event.target.value = the current value of the input
});

// Listen for form submission
const form = document.querySelector("form");

form.addEventListener("submit", (event) => {
  event.preventDefault();
  // STOP the page from refreshing (default form behavior)
  // Without this, the page reloads and you lose everything

  console.log("Form submitted!");
  // Now you can read form values and do something with them
});
```

---

### Concept 13: Complete working example — a live search filter

This is what your hospital patient search will look like:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Patient Search</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-100 p-10">
  <div class="max-w-2xl mx-auto">
    <input
      type="text"
      id="searchInput"
      placeholder="Search patients by name..."
      class="w-full p-3 rounded-lg border border-gray-300 mb-6"
    >

    <div id="patientList">
      <!-- Patient cards will be generated by JavaScript -->
    </div>
  </div>

  <script>
    // Our patient data
    const patients = [
      { name: "Priya Sharma", age: 25, bloodGroup: "A+" },
      { name: "Rahul Verma", age: 32, bloodGroup: "B+" },
      { name: "Ananya Patel", age: 28, bloodGroup: "O+" },
      { name: "Vikram Singh", age: 45, bloodGroup: "A-" },
      { name: "Kavita Reddy", age: 35, bloodGroup: "AB+" }
    ];

    // Function to display patients on the page
    function displayPatients(patientArray) {
      const container = document.querySelector("#patientList");
      container.innerHTML = "";
      // Clear the container — remove all existing patient cards

      patientArray.forEach((patient) => {
        // Create a new <div> for each patient
        const card = document.createElement("div");
        // <div></div>

        card.classList.add("bg-white", "p-4", "rounded-lg", "shadow", "mb-3");
        // <div class="bg-white p-4 rounded-lg shadow mb-3"></div>

        card.innerHTML = `
          <h3 class="font-bold text-lg">${patient.name}</h3>
          <p class="text-gray-600">Age: ${patient.age}</p>
          <p class="text-gray-600">Blood Group: ${patient.bloodGroup}</p>
        `;
        // <div>...has this content inside</div>

        container.appendChild(card);
        // Add the card to the page
      });
    }

    // Show all patients when the page loads
    displayPatients(patients);

    // Listen for search input
    const searchInput = document.querySelector("#searchInput");

    searchInput.addEventListener("input", (event) => {
      const searchTerm = event.target.value.toLowerCase();
      // Convert to lowercase so "PRIYA" still matches "priya"

      const filtered = patients.filter((patient) =>
        patient.name.toLowerCase().includes(searchTerm)
      );
      // .includes() checks if searchTerm exists anywhere in the name

      displayPatients(filtered);
      // Re-render with only matching patients
    });
  </script>
</body>
</html>
```

Copy this into `03-javascript/patient-filter/patient-search-example.html` and open in Chrome.
Type in the search box. Watch the cards filter in real time.

**That's real searching. On your page. Working.**

---

## ✅ MINI CHECK-IN (Block 2)

1. What does `document.querySelector(".card")` return?
2. What does `addEventListener("click", fn)` do?
3. What does `event.preventDefault()` do and why do you need it?
4. What does `element.textContent` do?

Got these? Block 3 is where it gets really cool.

---

### 🧠 Deep Dive: Closures — JavaScript's Most Confusing Superpower

A **closure** is a function that remembers the variables from where it was created, even after that scope is gone.

```javascript
function createCounter() {
  let count = 0;  // This variable is "closed over" — captured by the inner function

  return function() {
    count++;  // This inner function REMEMBERS count even after createCounter finishes
    return count;
  };
}

const counter = createCounter();
console.log(counter());  // 1
console.log(counter());  // 2
console.log(counter());  // 3
// count is NOT accessible here — it's trapped inside the closure
// console.log(count);  // ERROR: count is not defined
```

**Why this matters for Mini Ayurvena:**
```javascript
function createPatientManager() {
  const patients = [];  // Private! Nobody can access this directly

  return {
    addPatient(name, age) {
      patients.push({ name, age, id: patients.length + 1 });
    },
    getPatients() {
      return [...patients];  // Return a COPY so the original can't be modified
    },
    getPatientCount() {
      return patients.length;
    }
  };
}

const manager = createPatientManager();
manager.addPatient("Priya", 25);
console.log(manager.getPatientCount());  // 1
// patients is PRIVATE — no one can mess with it from outside
```

**Every time a function is created inside another function, a closure is created.** React's `useState`, `useEffect` — they all rely on closures internally.

---

### 🧠 Deep Dive: Event Delegation — One Handler to Rule Them All

Instead of adding an event listener to EVERY element, add ONE to a parent and let events "bubble" up.

```html
<ul id="patientList">
  <li data-id="1">Priya Sharma</li>
  <li data-id="2">Rahul Verma</li>
  <li data-id="3">Ananya Patel</li>
</ul>
```

```javascript
// BAD — adding an event listener to EACH <li>. If you add new items, they won't have listeners.
document.querySelectorAll("#patientList li").forEach((item) => {
  item.addEventListener("click", () => console.log("clicked"));
});

// GOOD — event delegation. One listener on the parent. Works for ALL items, even future ones.
document.querySelector("#patientList").addEventListener("click", (event) => {
  const li = event.target.closest("li");  // Find the nearest <li> that was clicked
  if (!li) return;  // Clicked something that isn't an <li>

  const patientId = li.dataset.id;
  console.log("Clicked patient:", patientId);
});
```

**The key insight: events BUBBLE UP from child to parent.** Click a button → the button's click fires → then its parent's click fires → then the grandparent's. You catch them at the highest convenient level.

**When to use event delegation:**
- Lists that change (todo items, patient list, search results)
- Tables with many rows
- Any time you're adding event listeners in a loop

---

### 🧠 Deep Dive: Debounce and Throttle — Don't Fire Too Often

When the user types in a search box, do you fetch from the API on EVERY keystroke?

Typing "priya" fires 5 events: `p`, `pr`, `pri`, `priy`, `priya`. That's 5 API calls. 4 of them were useless.

**Debounce** — wait until the user STOPS typing, then fire once:
```javascript
function debounce(func, delay) {
  let timeoutId;

  return function(...args) {
    clearTimeout(timeoutId);  // Cancel the previous timer
    timeoutId = setTimeout(() => {
      func.apply(this, args);  // After delay with no new calls, run the function
    }, delay);
  };
}

// Usage:
const searchAPI = debounce(async (query) => {
  const response = await fetch(`/api/patients?name=${query}`);
  const data = await response.json();
  renderResults(data);
}, 300);  // Wait 300ms after user stops typing

searchInput.addEventListener("input", (e) => {
  searchAPI(e.target.value);  // Only calls the API once the user pauses
});
```

**Throttle** — fire at most once every N milliseconds, no matter how often the event fires:
```javascript
function throttle(func, limit) {
  let inThrottle = false;

  return function(...args) {
    if (!inThrottle) {
      func.apply(this, args);
      inThrottle = true;
      setTimeout(() => (inThrottle = false), limit);
    }
  };
}

// Usage — limit scroll handler to once every 100ms:
window.addEventListener("scroll", throttle(() => {
  console.log("Scroll position:", window.scrollY);
}, 100));
```

**Debounce vs Throttle — when to use which:**
| Situation | Use | Why |
|-----------|-----|-----|
| Search as user types | Debounce | Wait for pause, then search |
| Window resize | Throttle | Handle at regular intervals |
| Button to prevent double-click | Debounce | Fire once after last click |
| Infinite scroll | Throttle | Check position periodically |
| Saving a form draft | Debounce | Save after user stops typing |

---

### 🧠 Deep Dive: Promises — The Full Picture

You've used `async/await`. But what's actually happening under the hood?

A **Promise** is an object that represents a value that might be available now, later, or never.

```javascript
// A Promise has 3 states:
// 1. Pending — waiting for the data
// 2. Fulfilled — got the data successfully
// 3. Rejected — something went wrong

const myPromise = new Promise((resolve, reject) => {
  // resolve = call this when successful
  // reject = call this when something fails

  const success = true;

  if (success) {
    resolve("Data loaded!");  // Promise becomes FULFILLED
  } else {
    reject("Something broke");  // Promise becomes REJECTED
  }
});

// Handle the result:
myPromise
  .then((result) => console.log(result))  // "Data loaded!"
  .catch((error) => console.error(error));  // "Something broke"

// Same thing with async/await:
async function handlePromise() {
  try {
    const result = await myPromise;
    console.log(result);
  } catch (error) {
    console.error(error);
  }
}
```

**Promise.all — run multiple requests in parallel:**
```javascript
// Fetch patients AND doctors AT THE SAME TIME (not one after the other)
async function loadDashboard() {
  try {
    const [patients, doctors] = await Promise.all([
      fetch("/api/patients").then(r => r.json()),
      fetch("/api/doctors").then(r => r.json())
    ]);
    // Both requests run simultaneously. Total time = slowest request, not sum of both.

    console.log(`Loaded ${patients.length} patients and ${doctors.length} doctors`);
  } catch (error) {
    console.error("Failed to load dashboard data:", error);
  }
}
```

**Promise.allSettled — run all, even if some fail:**
```javascript
const results = await Promise.allSettled([
  fetch("/api/patients").then(r => r.json()),
  fetch("/api/will-fail").then(r => r.json()),  // This one will fail
]);

results.forEach((result) => {
  if (result.status === "fulfilled") {
    console.log("Success:", result.value);
  } else {
    console.log("Failed:", result.reason);
  }
});
// Promise.all would reject entirely if ONE fails.
// Promise.allSettled waits for ALL to finish, then tells you which passed/failed.
```

---

### 🧠 Deep Dive: ES6 Modules — Organizing Your Code

Instead of putting ALL your code in one file, split it into modules and import what you need.

**File: `patients.js`**
```javascript
// Export — make these available to other files

export const patients = [
  { id: 1, name: "Priya", age: 25 },
  { id: 2, name: "Rahul", age: 32 },
];

export function findByName(name) {
  return patients.filter(p =>
    p.name.toLowerCase().includes(name.toLowerCase())
  );
}

export default function getPatientCount() {
  return patients.length;
}
// default export = the "main" thing this file exports
```

**File: `app.js`**
```javascript
// Import — use what other files exported

import getPatientCount, { patients, findByName } from "./patients.js";
// import defaultExport, { namedExport1, namedExport2 } from "./path.js"

console.log(patients);           // The array
console.log(findByName("pri"));  // Filtered array
console.log(getPatientCount());  // 2
```

**Rules of modules:**
- Use `type="module"` in your HTML script tag: `<script type="module" src="app.js"></script>`
- A file can have ONE default export and MANY named exports
- Everything in a module is PRIVATE by default. Only what you `export` is visible outside.
- This is how React, Next.js, and every framework organizes code

---

### BLOCK 3 — Fetching Data from the Internet (Weeks 5-6)

---

### Concept 14: What is an API?

An **API** is a waiter. You ask it for something, it goes to the kitchen (the server), and brings back your food (data).

```
Your Code  ──── request ────→  API  ────→  Server
            ←── response ────  Server's data ────→
```

Real example: You want the weather for Delhi. You send a request to a weather API. It sends back the temperature, wind speed, humidity. Your job is to display it on your page.

---

### Concept 15: Fetch — getting data from an API

```javascript
// fetch() is built into every browser. No install needed.
// It goes to a URL and brings back whatever the server sends.

fetch("https://api.open-meteo.com/v1/forecast?latitude=28.61&longitude=77.21&current_weather=true")
// This sends a GET request to the Open-Meteo API for Delhi's weather
```

But `fetch()` doesn't give you the data immediately. It returns a **Promise** — a promise to give you the data later.

---

### Concept 16: Async/Await — waiting for data

```javascript
// async = marks a function as asynchronous (it will wait for things)
// await = pauses the function until the data arrives

async function getWeather() {
  // "Hey JavaScript, this function might need to wait for stuff"

  const response = await fetch(
    "https://api.open-meteo.com/v1/forecast?latitude=28.61&longitude=77.21&current_weather=true"
  );
  // "Wait here until the fetch completes"
  // response = the HTTP response object (has headers, status code, etc.)

  const data = await response.json();
  // response.json() = read the body of the response as JSON
  // JSON = JavaScript Object Notation — looks exactly like a JavaScript object
  // "Wait here until the JSON is parsed"

  console.log(data);
  // Now you can use the data!
  // data.current_weather.temperature = the current temperature
  // data.current_weather.windspeed = the wind speed
}

getWeather();
// Call the function to make it run
```

---

### Concept 17: Try/Catch — handling errors

What if the API is down? What if there's no internet? What if the URL is wrong?

Your code would crash. `try/catch` prevents that:

```javascript
async function getWeather() {
  try {
    // TRY this code first
    const response = await fetch("https://api.open-meteo.com/v1/forecast?latitude=28.61&longitude=77.21&current_weather=true");
    const data = await response.json();

    console.log("Temperature:", data.current_weather.temperature);
    // Display the temperature on the page
    document.querySelector("#temp").textContent = data.current_weather.temperature + "°C";

  } catch (error) {
    // If ANYTHING in the try block fails, run this instead
    console.log("Something went wrong:", error);
    document.querySelector("#temp").textContent = "Could not load weather data";
    // Show a user-friendly message instead of crashing
  }
}
```

**Always use try/catch with fetch.** APIs can fail for a million reasons. Your code should handle all of them gracefully.

---

### Concept 18: Complete working example — weather app

Copy this entire file and save it as `03-javascript/weather-app/weather.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Weather at Mini Ayurvena</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gradient-to-br from-blue-400 to-blue-600 min-h-screen flex items-center justify-center">
  <div class="bg-white rounded-2xl p-8 shadow-xl text-center max-w-md w-full">
    <h1 class="text-2xl font-bold text-gray-800 mb-6">🌤️ Delhi Weather</h1>

    <!-- These elements will be filled by JavaScript -->
    <div id="weatherDisplay" class="space-y-4">
      <p id="loading" class="text-gray-500">Loading weather data...</p>

      <div id="weatherData" class="hidden">
        <!-- hidden by default — shown when data loads -->
        <p class="text-5xl font-bold text-blue-600" id="temperature">--°C</p>
        <p class="text-gray-500 text-lg" id="windSpeed">Wind: -- km/h</p>
      </div>

      <p id="error" class="text-red-500 hidden">Failed to load weather data.</p>
    </div>
  </div>

  <script>
    async function getWeather() {
      try {
        const response = await fetch(
          "https://api.open-meteo.com/v1/forecast?latitude=28.61&longitude=77.21&current_weather=true"
        );
        const data = await response.json();

        // Hide loading, show data
        document.querySelector("#loading").classList.add("hidden");
        document.querySelector("#weatherData").classList.remove("hidden");

        // Display the values
        document.querySelector("#temperature").textContent =
          data.current_weather.temperature + "°C";
        document.querySelector("#windSpeed").textContent =
          "Wind: " + data.current_weather.windspeed + " km/h";

      } catch (error) {
        // Hide loading, show error
        document.querySelector("#loading").classList.add("hidden");
        document.querySelector("#error").classList.remove("hidden");
        console.log("Error fetching weather:", error);
      }
    }

    // Run the function when the page loads
    getWeather();
  </script>
</body>
</html>
```

Open this in Chrome. You should see the current temperature for Delhi, fetched from a real API. No API key needed. No backend of your own. Just JavaScript and the internet.

---

## ✅ MINI CHECK-IN (Block 3)

1. What does `fetch()` do?
2. What does `async` do before a function?
3. What does `await` do?
4. Why do you need `try/catch` when fetching data?

---

## 📋 TASKS

### WEEK 1-2: Programming Fundamentals

---

### 🔴 Task 1: Build a calculator

**What to build:** A JavaScript file with 4 math functions.

**File path:** `03-javascript/calculator.js`

```javascript
// Write 4 functions. Each takes 2 numbers and returns the result.

function add(a, b) {
  // Your code here — return a + b
}

function subtract(a, b) {
  // Your code here — return a - b
}

function multiply(a, b) {
  // Your code here — return a * b
}

function divide(a, b) {
  // Your code here — return a / b
  // Bonus: what if b is 0? Return "Cannot divide by zero"
}

// Test your functions — uncomment these lines and run with Node.js:
// console.log(add(10, 5));        // → 15
// console.log(subtract(10, 5));   // → 5
// console.log(multiply(10, 5));   // → 50
// console.log(divide(10, 5));     // → 2
// console.log(divide(10, 0));     // → "Cannot divide by zero"
```

**How to test:** Open a terminal, navigate to your repo, and run:
```bash
node 03-javascript/calculator.js
```

**Success condition:** The output shows correct math results for all 4 operations.

**Stuck? Ask freebuff:**
> "I wrote the calculator functions but when I run `node calculator.js` I get [error message]. What's wrong?"

---

### 🔴 Task 2: Patient search functions

**What to build:** A file with an array of patients and search/analysis functions.

**File path:** `03-javascript/patient-search.js`

```javascript
// Array of 5 patient objects
const patients = [
  { name: "Priya Sharma", age: 25, bloodGroup: "A+" },
  { name: "Rahul Verma", age: 32, bloodGroup: "B+" },
  { name: "Ananya Patel", age: 28, bloodGroup: "O+" },
  { name: "Vikram Singh", age: 45, bloodGroup: "A-" },
  { name: "Kavita Reddy", age: 35, bloodGroup: "AB+" }
];

// 1. Search patients by name (case-insensitive, partial match)
function searchByName(name) {
  // .toLowerCase() both the name and search term so casing doesn't matter
  // .includes() checks if the search term is part of the name
  // Return the filtered array
}

// 2. Filter patients by blood group
function filterByBloodGroup(group) {
  // Return only patients whose bloodGroup matches
}

// 3. Sort patients by age (youngest to oldest)
function sortByAge() {
  // .sort((a, b) => a.age - b.age)
  // Return the sorted array (make a copy first with .slice() so you don't modify the original)
}

// Test your functions:
// console.log(searchByName("priya"));   // → [Priya Sharma's object]
// console.log(filterByBloodGroup("B+")); // → [Rahul Verma's object]
// console.log(sortByAge());
// → [Priya (25), Ananya (28), Rahul (32), Kavita (35), Vikram (45)]
```

**Success condition:** Running `node 03-javascript/patient-search.js` shows correct search, filter, and sort results.

**Stuck? Ask freebuff:**
> "My searchByName function isn't working. When I search for 'priya' it returns an empty array. Here's my code: [paste code]"

---

### 🟡 Task 3: Grade checker

**What to build:** A function that takes a score (0-100) and returns a grade and pass/fail.

**File path:** `03-javascript/grade-checker.js`

```javascript
function getGrade(score) {
  // Return "A" for 90-100
  // Return "B" for 75-89
  // Return "C" for 60-74
  // Return "D" for 50-59
  // Return "F" for below 50
  // Return "Invalid score" if score is less than 0 or greater than 100
  // Also return whether they passed or failed (50 and above = pass)
}

// Test:
// console.log(getGrade(85));  // → "B - Pass"
// console.log(getGrade(42));  // → "F - Fail"
// console.log(getGrade(-5));  // → "Invalid score"
```

**Success condition:** Running the file shows correct grades for all test cases including edge cases (invalid scores).

---

### WEEK 3-4: DOM Manipulation

---

### 🔴 Task 4: Todo app

**What to build:** A working todo app — add tasks, mark complete (strikethrough), delete tasks.

**File path:** `03-javascript/todo-app/index.html` + `todo-app/script.js`

**Starting HTML (index.html):**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Todo App</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-100 p-10">
  <div class="max-w-md mx-auto bg-white rounded-xl p-6 shadow-lg">
    <h1 class="text-2xl font-bold mb-4">📋 My Tasks</h1>

    <div class="flex gap-2 mb-4">
      <input
        type="text"
        id="taskInput"
        placeholder="Add a new task..."
        class="flex-1 p-2 border rounded-lg"
      >
      <button id="addButton" class="bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700">
        Add
      </button>
    </div>

    <ul id="taskList" class="space-y-2">
      <!-- Tasks will be added here by JavaScript -->
    </ul>
  </div>

  <script src="script.js"></script>
</body>
</html>
```

**Starting JavaScript (script.js) — you fill in the functions:**

```javascript
const taskInput = document.querySelector("#taskInput");
const addButton = document.querySelector("#addButton");
const taskList = document.querySelector("#taskList");

// Array to store tasks
let tasks = [];

// Function to render tasks on the page
function renderTasks() {
  taskList.innerHTML = "";
  // Clear the list

  tasks.forEach((task, index) => {
    const li = document.createElement("li");
    // <li></li>

    li.className = "flex items-center justify-between p-2 bg-gray-50 rounded";

    // Task text — with strikethrough if completed
    const span = document.createElement("span");
    span.textContent = task.text;
    if (task.completed) {
      span.classList.add("line-through", "text-gray-400");
    }
    // line-through = CSS strikethrough

    // Complete button
    const completeBtn = document.createElement("button");
    completeBtn.textContent = task.completed ? "Undo" : "Done";
    completeBtn.className = "text-green-600 text-sm mx-2";
    completeBtn.addEventListener("click", () => {
      // Toggle completed status
      task.completed = !task.completed;
      renderTasks(); // Re-render the list
    });

    // Delete button
    const deleteBtn = document.createElement("button");
    deleteBtn.textContent = "🗑️";
    deleteBtn.className = "text-red-500";
    deleteBtn.addEventListener("click", () => {
      // Remove this task from the array
      tasks.splice(index, 1);   // Remove 1 item at position 'index'
      renderTasks();            // Re-render the list
    });

    li.appendChild(span);
    li.appendChild(completeBtn);
    li.appendChild(deleteBtn);
    taskList.appendChild(li);
  });
}

// Add a new task
function addTask() {
  const text = taskInput.value.trim();
  // .trim() removes extra spaces at the start and end

  if (text === "") return;  // Don't add empty tasks

  tasks.push({ text: text, completed: false });
  taskInput.value = "";     // Clear the input
  renderTasks();            // Update the page
}

// Event listeners
addButton.addEventListener("click", addTask);

taskInput.addEventListener("keypress", (event) => {
  if (event.key === "Enter") {
    addTask();
  }
});

// Initial render
renderTasks();
```

**Success condition:** You can type a task → click Add → it appears in the list. Click "Done" → it gets struck through. Click "🗑️" → it disappears. Fresh page load → starts empty.

**Stuck? Ask freebuff:**
> "My todo app's add button doesn't work. When I click Add, nothing happens. Here's my code: [paste code]"

---

### 🔴 Task 5: Patient filter page (DOM version)

**What to build:** A page with patient cards and a live search filter — no fetch, just DOM manipulation from a static array.

**File path:** `03-javascript/patient-filter/index.html`

**What it needs:**
- A search input at the top
- 5 patient cards (hardcoded in HTML or JavaScript)
- As she types, cards hide/show based on name match

**Starting skeleton:**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Patient Directory</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-50 p-10">
  <div class="max-w-3xl mx-auto">
    <h1 class="text-3xl font-bold mb-2">🏥 Patient Directory</h1>
    <p class="text-gray-500 mb-6">Search patients by name</p>

    <input
      type="text"
      id="searchInput"
      placeholder="Type a name to filter..."
      class="w-full p-3 rounded-lg border border-gray-300 mb-6"
    >

    <div id="patientGrid" class="grid grid-cols-1 md:grid-cols-2 gap-4">
      <!-- Cards generated by JavaScript -->
    </div>
  </div>

  <script>
    const patients = [
      { name: "Priya Sharma", age: 25, bloodGroup: "A+", disease: "Cardiology" },
      { name: "Rahul Verma", age: 32, bloodGroup: "B+", disease: "Neurology" },
      { name: "Ananya Patel", age: 28, bloodGroup: "O+", disease: "Pediatrics" },
      { name: "Vikram Singh", age: 45, bloodGroup: "A-", disease: "Orthopedics" },
      { name: "Kavita Reddy", age: 35, bloodGroup: "AB+", disease: "Cardiology" }
    ];

    const grid = document.querySelector("#patientGrid");
    const searchInput = document.querySelector("#searchInput");

    function renderPatients(patientArray) {
      grid.innerHTML = "";
      patientArray.forEach((patient) => {
        const card = document.createElement("div");
        card.className = "bg-white rounded-xl p-5 shadow-md border border-gray-100";
        card.innerHTML = `
          <h3 class="font-bold text-lg text-blue-600">${patient.name}</h3>
          <p class="text-gray-600">Age: ${patient.age}</p>
          <p class="text-gray-600">Blood Group: ${patient.bloodGroup}</p>
        `;
        grid.appendChild(card);
      });
    }

    // Show all patients initially
    renderPatients(patients);

    // Add the search filter logic here
    // Hint: listen for "input" event on searchInput
    // filter patients by name (case insensitive)
    // call renderPatients with the filtered array
  </script>
</body>
</html>
```

**Success condition:** Open the page. You see 5 patient cards in a grid. Type in the search box. Cards filter in real time as you type.

**Stuck? Ask freebuff:**
> "I'm working on the patient filter page. The cards display but the search doesn't filter anything. Here's my code: [paste code]"

---

### 🟡 Task 6: Counter app

**What to build:** A page with a number, + button, - button, and reset button. Number changes in real time.

**File path:** `03-javascript/counter/index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Counter</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-100 min-h-screen flex items-center justify-center">
  <div class="bg-white rounded-2xl p-10 shadow-lg text-center">
    <h2 class="text-gray-500 uppercase text-sm tracking-wider mb-2">Counter</h2>
    <p id="countDisplay" class="text-6xl font-bold text-blue-600 mb-8">0</p>

    <div class="flex gap-4 justify-center">
      <button id="decrementBtn" class="bg-red-500 text-white px-6 py-3 rounded-xl text-xl hover:bg-red-600">
        −
      </button>
      <button id="resetBtn" class="bg-gray-500 text-white px-6 py-3 rounded-xl text-xl hover:bg-gray-600">
        Reset
      </button>
      <button id="incrementBtn" class="bg-green-500 text-white px-6 py-3 rounded-xl text-xl hover:bg-green-600">
        +
      </button>
    </div>
  </div>

  <script>
    // Your JavaScript here:
    // 1. Get references to all the elements
    // 2. Create a count variable (let — because it changes!)
    // 3. Function to update the display
    // 4. Event listeners for each button
  </script>
</body>
</html>
```

**Success condition:** The number starts at 0. Click + → goes up by 1. Click − → goes down by 1. Click Reset → back to 0. The display updates instantly.

---

### WEEK 5-6: Fetching Data

---

### 🔴 Task 7: Weather app

**What to build:** A page that fetches real weather data from the Open-Meteo API and displays it.

**File path:** `03-javascript/weather-app/index.html`

**Use the complete example from the fetch section above.** But make these changes:
1. Change the city — pick a different latitude/longitude (Google "coordinates of [your city]")
2. Add the weather condition code description (hint: `data.current_weather.weathercode`)
3. Display a simple weather icon based on the code

**Weather code reference:**
- 0 = Clear sky → ☀️
- 1-3 = Mostly clear → 🌤️
- 45-48 = Foggy → 🌫️
- 51-57 = Drizzle → 🌦️
- 61-67 = Rain → 🌧️
- 71-77 = Snow → ❄️
- 80-82 = Rain showers → 🌦️
- 95-99 = Thunderstorm → ⛈️

**Success condition:** Open the page. It shows the current temperature, wind speed, and weather icon for your chosen city. If there's an error (no internet), it shows "Could not load weather data" instead of crashing.

**Stuck? Ask freebuff:**
> "I'm fetching weather data but the temperature shows as 'undefined'. Here's my code: [paste code]. The API URL I'm using is: [paste URL]"

---

### 🔴 Task 8: Appointment booking app

**What to build:** A booking page where you pick a patient, doctor, and date, and it adds an appointment card to the page.

**File path:** `03-javascript/appointment-app/index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Book Appointment</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-50 p-10">
  <div class="max-w-4xl mx-auto">
    <h1 class="text-3xl font-bold mb-6">📅 Book an Appointment</h1>

    <!-- Booking Form -->
    <div class="bg-white rounded-xl p-6 shadow-md mb-8">
      <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
        <div>
          <label class="block text-sm font-bold mb-2">Patient</label>
          <select id="patientSelect" class="w-full p-2 border rounded-lg">
            <option value="">Select a patient...</option>
            <option value="Priya Sharma">Priya Sharma</option>
            <option value="Rahul Verma">Rahul Verma</option>
            <option value="Ananya Patel">Ananya Patel</option>
          </select>
        </div>
        <div>
          <label class="block text-sm font-bold mb-2">Doctor</label>
          <select id="doctorSelect" class="w-full p-2 border rounded-lg">
            <option value="">Select a doctor...</option>
            <option value="Dr. Sharma (Cardiologist)">Dr. Sharma (Cardiologist)</option>
            <option value="Dr. Verma (Neurologist)">Dr. Verma (Neurologist)</option>
            <option value="Dr. Patel (Pediatrician)">Dr. Patel (Pediatrician)</option>
          </select>
        </div>
        <div>
          <label class="block text-sm font-bold mb-2">Date</label>
          <input type="date" id="dateInput" class="w-full p-2 border rounded-lg">
        </div>
        <div>
          <label class="block text-sm font-bold mb-2">Time</label>
          <input type="time" id="timeInput" class="w-full p-2 border rounded-lg">
        </div>
      </div>
      <button id="bookBtn" class="bg-blue-600 text-white px-6 py-2 rounded-lg mt-4 hover:bg-blue-700">
        Book Appointment
      </button>
    </div>

    <!-- Appointments List -->
    <h2 class="text-xl font-bold mb-4">Today's Appointments</h2>
    <div id="appointmentsList" class="space-y-3">
      <!-- Appointments will appear here -->
    </div>
  </div>

  <script>
    // Array to store appointments
    let appointments = [];

    function bookAppointment() {
      // 1. Read values from the form (patientSelect.value, doctorSelect.value, etc.)
      // 2. Validate — make sure all fields are filled
      // 3. Create an appointment object: { id, patient, doctor, date, time }
      // 4. Add it to the appointments array
      // 5. Call renderAppointments()
    }

    function renderAppointments() {
      // 1. Get the container
      // 2. Clear it
      // 3. Loop through appointments
      // 4. Create HTML for each appointment
      // 5. Append to the container
    }

    // Add event listener to the book button
    document.querySelector("#bookBtn").addEventListener("click", bookAppointment);
  </script>
</body>
</html>
```

**Success condition:** Pick a patient, doctor, date, and time → click Book → a new appointment card appears below. Each appointment shows the patient name, doctor name, date, and time.

**Stuck? Ask freebuff:**
> "I'm building the appointment app. When I click Book, nothing happens. I filled in the form functions. Here's my code: [paste code]"

---

### 🟡 Task 9: Add localStorage to the todo app

**What to do:** Make the todo app remember tasks even after you refresh the page.

**File path:** Same as Task 4 — `03-javascript/todo-app/script.js`

**You need to add 3 things:**

```javascript
// 1. Load tasks from localStorage when the page starts
const savedTasks = localStorage.getItem("tasks");
// localStorage.getItem() — read data saved from a previous session
if (savedTasks) {
  tasks = JSON.parse(savedTasks);
  // JSON.parse converts the string back to an array
}

// 2. Save tasks to localStorage whenever they change
function saveTasks() {
  localStorage.setItem("tasks", JSON.stringify(tasks));
  // JSON.stringify converts the array to a string (localStorage can only store strings)
  // localStorage.setItem() — save data for the next session
}

// 3. Call saveTasks() inside renderTasks() — after every render, save
function renderTasks() {
  // ... existing code ...
  saveTasks();  // Add this at the end
}
```

**Success condition:** Add a few tasks → refresh the page → tasks are still there. Delete a task → refresh → it's gone. The data persists.

**Stuck? Ask freebuff:**
> "I added localStorage to my todo app but tasks don't survive a refresh. Here's my code: [paste code]"

---

### 🟢 Task 10: Quiz app

**What to build:** 5 questions, 4 choices each. Show score at the end.

**File path:** `03-javascript/quiz-app/index.html`

**What it needs:**
- 5 multiple-choice questions (hardcoded in a JavaScript array)
- User selects one answer per question
- Click "Submit" → show score (e.g., "You got 4/5 correct!")
- Highlight correct answers in green, wrong ones in red

```javascript
// Questions data structure
const questions = [
  {
    question: "What does HTML stand for?",
    options: ["Hyper Text Markup Language", "High Tech Modern Language", "Home Tool Markup Language", "Hyper Transfer Markup Language"],
    correct: 0  // Index of the correct answer
  },
  {
    question: "Which CSS property makes elements flexible?",
    options: ["flexbox", "display: flex", "layout: flex", "position: flex"],
    correct: 1
  },
  // Add 3 more questions yourself
];
```

**Success condition:** Questions show up. User selects answers. Click Submit → see the score. Correct answers highlighted green, wrong ones red.

---

## ⚠️ COMMON ERRORS & HOW TO FIX THEM

**Error 1: "Cannot read property of undefined"**
```
TypeError: Cannot read property 'name' of undefined
```
**Fix:** You're trying to access a property on something that doesn't exist. Most common cause: you forgot to `await` a fetch response. Check that your async functions have `await` before the fetch call.

**Error 2: "X is not a function"**
```
TypeError: patients.filter is not a function
```
**Fix:** `filter` works on arrays. If `patients` isn't an array, this fails. Add `console.log(patients)` right before the error — see what type it actually is. Common cause: you set `const patients = []` but then tried to reassign it (`const` can't be reassigned).

**Error 3: Form refreshes the page**
**Fix:** You forgot `event.preventDefault()` in the form submit handler. Without it, the browser submits the form traditionally (refreshing the page). Always add it as the first line in your submit handler.

**Error 4: fetch never completes / hangs forever**
```
// Nothing happens. No error. Just waiting...
```
**Fix:** You probably forgot to `await` the fetch. If you write `fetch(url)` without `await`, it starts the request but doesn't wait for the response. Add `await` and wrap in an `async` function.

**Error 5: "Unexpected token < in JSON at position 0"**
```
SyntaxError: Unexpected token < in JSON at position 0
```
**Fix:** The response is NOT JSON — it's HTML. Your URL is probably wrong (maybe it's returning an HTML error page). Check the URL in the fetch call. Try visiting it in the browser first to see what it actually returns.

---

## 🏥 THE PROJECT — Mini Ayurvena Gets Interactive

By the end of Phase 3, your file structure should look like:

```
03-javascript/
├── calculator.js
├── patient-search.js
├── grade-checker.js
├── todo-app/
│   ├── index.html
│   └── script.js
├── patient-filter/
│   └── index.html
├── counter/
│   └── index.html
├── weather-app/
│   └── index.html
├── appointment-app/
│   └── index.html
└── quiz-app/
    └── index.html
```

**You now know how to:**
- Use variables, functions, arrays, objects
- Manipulate the DOM — change content, styles, add/remove elements
- Handle events — clicks, inputs, form submissions
- Fetch data from a real API
- Store data with localStorage

You're a JavaScript developer now.

---

## 📚 WANT TO GO DEEPER?

- **freeCodeCamp JavaScript Course:** `https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/` (Do the Basic JavaScript and ES6 sections)
- **JavaScript.info:** `https://javascript.info/` — THE best written JavaScript tutorial. Complete, modern, clear.
- **MDN JavaScript Guide:** `https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide` — reference when something doesn't work
- **Open-Meteo API Docs:** `https://open-meteo.com/en/docs` — free weather API, no key needed

---

## ✅ BEFORE YOU MOVE ON

- [ ] What's the difference between `let` and `const`? (let can change, const cannot)
- [ ] What does `.filter()` do? (Creates a new array with items that pass a test)
- [ ] What does `.map()` do? (Creates a new array by transforming every item)
- [ ] What does `return` do in a function? (Sends a value back to where the function was called)
- [ ] What does `document.querySelector()` do? (Finds an element on the page)
- [ ] What does `addEventListener()` do? (Listens for an event and runs code when it happens)
- [ ] What does `event.preventDefault()` do? (Prevents the browser's default behavior — stops form from refreshing)
- [ ] What does `fetch()` do? (Fetches data from a URL)
- [ ] Why use `async/await`? (To wait for async operations like fetch)
- [ ] Why use `try/catch` with fetch? (To handle errors without crashing)
- [ ] What does `JSON.parse()` do? (Converts a string to an object/array)
- [ ] What does `JSON.stringify()` do? (Converts an object/array to a string)

If you got all 12 — you're ready for Phase 4.

---

## 📤 HOW TO SUBMIT

```bash
git add .
git commit -m "phase 3 complete: javascript, dom, and fetch api"
git push origin manasa
```

Then send the GitHub link to **Shivaganesh**.

---

## 👀 NEXT PHASE TEASER

**Phase 4: TypeScript.** You know how JavaScript lets you put a number in a variable, then a string, then an object — and it never complains? That's not a feature, it's a bug. TypeScript fixes that. It's like JavaScript with training wheels that become superpowers. By the end, your code will catch errors BEFORE it runs.

Go to `04-TYPESCRIPT.md` when you're ready.
