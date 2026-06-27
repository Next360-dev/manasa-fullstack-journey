# PHASE 2 — CSS & Tailwind

**Duration:** 2 weeks
**Goal:** You can style any webpage. You understand the box model. You can use Flexbox. You've used Tailwind.

---

## 📋 WHAT'S IN THIS PHASE

- [Selectors & Colors](#concept-1-selectors--how-css-finds-the-right-elements)
- [The Box Model](#concept-4-the-box-model--the-most-important-css-concept)
- [Flexbox Layout](#concept-6-flexbox--the-modern-way-to-arrange-things)
- [CSS Grid](#concept-8-css-grid--the-other-layout-system)
- [CSS Variables & calc()](#concept-9-css-variables-and-calc--dynamic-values)
- [Animations & Transitions](#concept-10-transitions-and-animations--making-things-move)
- [Tailwind CSS](#tailwind-is-a-css-framework)
- [Media Queries](#concept-7-media-queries--making-things-work-on-phones)
- [Tasks](#-tasks)
- [Checklist](#-before-you-move-on)

---

## 🪝 THE HOOK

You know what your hospital page looks like right now? A black-and-white Word document from 2003. Functional? Yes. Does it look like something anyone would actually use? No.

That's what CSS fixes.

CSS is the difference between a website that looks like it was built in 1998 and one that looks like it was built in 2025. Same HTML underneath. Just dressed up.

By the end of this phase, your hospital homepage will look like a real app — colors, fonts, cards, layout, even working on a phone screen.

---

## 🧠 THE ANALOGY

Your HTML is the skeleton of a house. CSS is everything that makes it look like a home people want to live in.

```
HTML = Walls, floor, roof → the structure
CSS  = Paint colors, furniture, lighting, curtains → how it looks
```

Same house. One looks like a construction site. The other looks like an Airbnb listing.

---

## 🛠️ THE CORE CONCEPTS

### How CSS connects to HTML

You write CSS in a `.css` file, then link it from your HTML:

```html
<!-- In your HTML <head> — this loads style.css and applies it to the page -->
<link rel="stylesheet" href="style.css">
```

`rel="stylesheet"` = "this is a stylesheet." `href="style.css"` = "the file is called style.css."

You can also write CSS directly inside your HTML file (called an "internal stylesheet"), but separate files are cleaner:

```html
<style>
  /* Internal CSS — okay for small pages, but messy for big projects */
  p {
    color: red;
  }
</style>
```

We'll use external `.css` files. That's what real projects do.

---

### Concept 1: Selectors — how CSS finds the right elements

A **selector** tells CSS which HTML elements to style. There are 3 main types:

```css
/* Element selector — styles EVERY element of this type */
p {
  color: blue;
}
/* Every <p> on the page becomes blue */

/* Class selector — styles elements with this class attribute */
.card {
  background-color: lightgray;
}
/* Every element with class="card" gets a light gray background */

/* ID selector — styles the ONE element with this id */
#header {
  font-size: 24px;
}
/* The element with id="header" gets 24px font size */
```

**How to use classes and IDs in HTML:**

```html
<div class="card">
  <!-- class="card" — can be used on MANY elements. This is what you'll use most. -->
  <p id="main-paragraph">Hello</p>
  <!-- id="main-paragraph" — only ONE element per page. Use for unique elements. -->
</div>
```

**Rules of thumb:**
- Use **classes** (`.card`) for styling. They're reusable. Apply them to many things.
- Use **IDs** (`#header`) only for elements that truly exist once on the page.
- Don't overthink this — 80% of the time you'll use classes.

---

### Concept 2: Colors — hex codes, RGB, and named colors

```css
p {
  color: red;              /* Named color — simple but limited options */
  color: #ff0000;          /* Hex code — most common way to write colors */
  color: rgb(255, 0, 0);  /* RGB — red, green, blue values (0-255) */
}
```

**Hex codes explained:**
`#ff0000` = red. `#00ff00` = green. `#0000ff` = blue.
`#ffffff` = white. `#000000` = black.

The pattern: `#RRGGBB` — two hex digits for Red, two for Green, two for Blue.
`00` = none of that color. `ff` = max of that color.

**Where to find good colors:**
- `https://coolors.co` — generates color palettes
- `https://colorhunt.co` — curated color palettes
- Or just Google "color palette generator"

---

### Concept 3: Typography — font-size, font-weight, font-family

```css
p {
  font-size: 16px;         /* Size of the text. 16px is normal paragraph size */
  font-weight: bold;       /* Thickness. normal (400) or bold (700) are most common */
  font-family: Arial, sans-serif;  /* Which font to use. Fallback list */
  text-align: center;      /* left, center, right, justify */
  line-height: 1.5;        /* Space between lines. 1.5 is comfortable for reading */
}
```

**Google Fonts — adding a real font:**

Go to `https://fonts.google.com/`, pick a font, and it gives you two things to add:

```html
<!-- In your HTML <head> — one line to load the font -->
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;700&display=swap" rel="stylesheet">
```

```css
/* Then use it in your CSS */
body {
  font-family: 'Inter', sans-serif;
}
```

**Good font combos for beginners:**
- Headings: `'Poppins', sans-serif` — clean, modern
- Body: `'Inter', sans-serif` — very readable at small sizes
- If you don't want Google Fonts: `Arial, Helvetica, sans-serif` works everywhere

---

### Concept 4: The box model — the most important CSS concept

Every single element on a webpage is a rectangle. No exceptions.

From the inside out, every box has 4 layers:

```
+-----------------------------------+
|           MARGIN (outside)         |
|  +-----------------------------+  |
|  |        BORDER               |  |
|  |  +-----------------------+  |  |
|  |  |    PADDING            |  |  |
|  |  |  +-----------------+  |  |  |
|  |  |  |    CONTENT      |  |  |  |
|  |  |  |  (the actual    |  |  |  |
|  |  |  |  text/image)    |  |  |  |
|  |  |  +-----------------+  |  |  |
|  |  +-----------------------+  |  |
|  +-----------------------------+  |
+-----------------------------------+
```

**What each layer does:**

```css
.box {
  /* CONTENT — the text or image. Controlled by width and height. */
  width: 300px;
  height: 200px;

  /* PADDING — space INSIDE the box, between content and border */
  padding: 20px;           /* 20px on ALL sides */
  padding: 10px 20px;      /* top/bottom: 10px, left/right: 20px */
  padding-top: 10px;
  padding-right: 20px;
  padding-bottom: 10px;
  padding-left: 20px;

  /* BORDER — the edge of the box */
  border: 2px solid black;  /* width, style, color */
  border-radius: 8px;       /* Rounded corners — 8px is subtle, 50% is a circle */

  /* MARGIN — space OUTSIDE the box, between this box and other elements */
  margin: 20px;             /* 20px on ALL sides */
  margin: 10px auto;        /* top/bottom: 10px, left/right: automatic (centers the box) */
  margin-bottom: 30px;      /* Extra space below this box */
}
```

**The gotcha — `box-sizing`:**

By default, if you set `width: 300px` and `padding: 20px`, the box becomes 340px wide (300 + 20 + 20). That's confusing.

The fix — add this to every project:

```css
/* Put this at the top of EVERY CSS file you write */
* {
  box-sizing: border-box;
}
```

Now `width: 300px` means 300px INCLUDING padding and border. Much easier to work with.

---

### Concept 5: Spacing — margin vs padding

This trips EVERYONE up at first. Here's the simple rule:

- **Margin** = space OUTSIDE the box (push other elements away)
- **Padding** = space INSIDE the box (push content away from the edges)

```html
<div class="box" style="border: 2px solid red; padding: 30px; margin: 30px;">
  This text is 30px away from the red border (padding).
  This box is 30px away from other elements (margin).
</div>
```

**When to use which:**
- Use `padding` when you want breathing room INSIDE a card or container
- Use `margin` when you want space BETWEEN two elements
- When in doubt, use `padding` on the container and `margin` on the things inside it

---

## ✅ MINI CHECK-IN

1. What's the difference between a class selector (`.card`) and an element selector (`p`)?
2. What does `padding` do?
3. What does `margin` do?

If you can explain these, keep going.

---

### Concept 6: Flexbox — the modern way to arrange things

Before Flexbox, arranging things side by side was a nightmare. With Flexbox, it's 3 lines of CSS.

**The basic idea:**
- Add `display: flex` to a **parent** element
- The **children** automatically line up side by side

```html
<div class="container">
  <div class="card">Card 1</div>
  <div class="card">Card 2</div>
  <div class="card">Card 3</div>
</div>
```

```css
.container {
  display: flex;           /* Turns on flexbox — children line up horizontally */
  gap: 20px;               /* Space between children — 20px gap */
}
```

That's it. 3 cards in a row. Three lines of CSS.

**Flexbox cheat sheet — the 3 properties you'll use most:**

```css
.container {
  display: flex;

  /* HORIZONTAL alignment — where do items sit on the main axis? */
  justify-content: flex-start;   /* Left (default) */
  justify-content: center;       /* Centered */
  justify-content: flex-end;     /* Right */
  justify-content: space-between; /* First left, last right, equal space between */
  justify-content: space-around;  /* Equal space around each */

  /* VERTICAL alignment — where do items sit on the cross axis? */
  align-items: stretch;     /* Fill the height (default) */
  align-items: flex-start;  /* Top */
  align-items: center;      /* Middle */
  align-items: flex-end;    /* Bottom */

  /* DIRECTION — row or column? */
  flex-direction: row;      /* Horizontal (default) */
  flex-direction: column;   /* Vertical */
}
```

**Real example — 3 doctor cards side by side:**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Doctor Cards</title>
  <style>
    * { box-sizing: border-box; }

    .doctor-grid {
      display: flex;
      gap: 20px;
      justify-content: center;
    }

    .doctor-card {
      width: 250px;
      border: 1px solid #ddd;
      border-radius: 10px;
      padding: 20px;
      text-align: center;
    }

    .doctor-card h3 {
      margin-top: 0;
      color: #2563eb;       /* Blue heading */
    }

    .doctor-card .fee {
      font-weight: bold;
      color: #059669;       /* Green for the fee */
      font-size: 20px;
    }

    .doctor-card button {
      background-color: #2563eb;
      color: white;
      border: none;
      padding: 10px 20px;
      border-radius: 5px;
      cursor: pointer;
    }

    .doctor-card button:hover {
      background-color: #1d4ed8;  /* Darker blue on hover */
    }
  </style>
</head>
<body>
  <div class="doctor-grid">
    <div class="doctor-card">
      <h3>Dr. Priya Sharma</h3>
      <p>Cardiologist</p>
      <p class="fee">₹500</p>
      <button>Book</button>
    </div>
    <div class="doctor-card">
      <h3>Dr. Rahul Verma</h3>
      <p>Neurologist</p>
      <p class="fee">₹800</p>
      <button>Book</button>
    </div>
    <div class="doctor-card">
      <h3>Dr. Ananya Patel</h3>
      <p>Pediatrician</p>
      <p class="fee">₹400</p>
      <button>Book</button>
    </div>
  </div>
</body>
</html>
```

Copy this into a file called `doctor-cards-example.html` and open it in Chrome. See the cards? That's Flexbox doing the layout work.

---

### Concept 7: Media queries — making things work on phones

A **media query** is CSS that only applies when certain conditions are true — like "if the screen is narrower than 600px."

```css
/* Normal styles (desktop first) */
.doctor-grid {
  display: flex;
  gap: 20px;
}

/* This overrides the above when the screen is 600px or narrower */
@media (max-width: 600px) {
  .doctor-grid {
    flex-direction: column;  /* Stack cards vertically instead of side by side */
    align-items: center;     /* Center them */
  }
}
```

**What happens:** On a desktop screen, 3 cards sit side by side. On a phone (less than 600px wide), they stack vertically. One CSS rule makes your entire page mobile-friendly.

**Common breakpoints:**
```css
/* Phone */
@media (max-width: 600px) { ... }

/* Tablet */
@media (min-width: 601px) and (max-width: 1024px) { ... }

/* Desktop */
@media (min-width: 1025px) { ... }
```

---

### Concept 8: CSS Grid — the other layout system

Flexbox handles one-dimensional layouts (a row or a column). **CSS Grid** handles two-dimensional layouts (rows AND columns at the same time).

Think of it this way:
- **Flexbox** = a line of items (flexible, wraps if needed)
- **Grid** = a spreadsheet (rows AND columns, items placed in specific cells)

```css
/* Flexbox: one row of cards that wrap */
.flex-container {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
}

/* Grid: a proper 3-column layout */
.grid-container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);  /* 3 equal columns */
  gap: 20px;
}
/* 1fr = one fraction of the available space. 3 columns of 1fr each = 3 equal columns */
```

**Grid examples you'll actually use:**

```css
/* 3-column grid that collapses to 2 then 1 on smaller screens */
.doctor-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);  /* Desktop: 3 columns */
  gap: 20px;
}

@media (max-width: 768px) {
  .doctor-grid {
    grid-template-columns: repeat(2, 1fr);  /* Tablet: 2 columns */
  }
}

@media (max-width: 480px) {
  .doctor-grid {
    grid-template-columns: 1fr;  /* Phone: 1 column */
  }
}

/* Auto-fit grid — automatically decides how many columns fit */
.auto-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  /* Each card is at least 250px wide, but can grow if space allows.
     The browser figures out how many columns fit. No media query needed! */
  gap: 20px;
}

/* Grid with specific areas */
.hospital-layout {
  display: grid;
  grid-template-areas:
    "header  header  header"
    "sidebar main    main"
    "footer  footer  footer";
  grid-template-columns: 200px 1fr 1fr;
  grid-template-rows: auto 1fr auto;
  min-height: 100vh;
}

header { grid-area: header; }
nav    { grid-area: sidebar; }
main   { grid-area: main; }
footer { grid-area: footer; }
```

**When to use Flexbox vs Grid:**
| Use Flexbox when... | Use Grid when... |
|---------------------|------------------|
| You have a row of items | You have a grid/layout with rows AND columns |
| Items should wrap naturally | You want items in specific positions |
| One-dimensional layout | Two-dimensional layout |
| Simple centering | Full page layout |

---

### Concept 9: CSS Variables and `calc()` — dynamic values

**CSS variables** (officially called "custom properties") let you define a value once and use it everywhere. Change the variable → everything updates.

```css
/* Define variables on :root (the highest element, available everywhere) */
:root {
  --primary-color: #2563eb;      /* Blue */
  --secondary-color: #059669;    /* Green */
  --text-color: #1e293b;         /* Dark slate */
  --border-radius: 8px;
  --spacing: 16px;
  --max-width: 1200px;
}

/* Use them anywhere */
header {
  background-color: var(--primary-color);
  /* = background-color: #2563eb; */
}

.card {
  border-radius: var(--border-radius);
  margin-bottom: var(--spacing);
}

/* You can override variables for specific sections */
dark-mode {
  --text-color: #f1f5f9;  /* Lighter text for dark mode */
}

/* The magic — change one line, update the whole site */
/* Want to change your brand color? Just update --primary-color. Everything changes. */
```

**`calc()` — do math right in your CSS:**
```css
.content {
  width: calc(100% - 40px);         /* Full width minus 40px for padding */
  height: calc(100vh - 80px);       /* Full viewport height minus 80px for header+footer */
  font-size: calc(16px + 0.5vw);    /* Responsive font size (grows with viewport) */
}
```

**Variables + calc = powerful:**
```css
:root {
  --header-height: 60px;
}

main {
  margin-top: var(--header-height);
  min-height: calc(100vh - var(--header-height));
}
```

---

### Concept 10: Transitions and Animations — making things move

**Transitions** — smooth changes from one state to another:
```css
.button {
  background-color: blue;
  color: white;
  padding: 10px 20px;
  transition: all 0.3s ease;
  /* When any property changes, animate the change over 0.3 seconds */
}

.button:hover {
  background-color: darkblue;
  transform: scale(1.05);  /* Grow to 105% size */
}
/* Without transition: instant jump. With transition: smooth 0.3s animation */
```

**Keyframe animations** — more complex, multiple-step animations:
```css
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(10px);  /* Start 10px below final position */
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.card {
  animation: fadeIn 0.5s ease-out;
  /* fadeIn over 0.5s, with a smooth end */
}

/* Multi-step animation */
@keyframes pulse {
  0%   { transform: scale(1); }
  50%  { transform: scale(1.05); }
  100% { transform: scale(1); }
}

.notification-badge {
  animation: pulse 2s infinite;
  /* Keep pulsing forever ("infinite" repeat) */
}
```

**Practical animation properties:**
| Property | What it does |
|----------|-------------|
| `transition: property duration timing` | Smooth state changes |
| `transition: all 0.3s ease` | Smooth ALL property changes |
| `transform: scale(1.1)` | Make bigger/smaller (no layout shift!) |
| `transform: rotate(45deg)` | Rotate an element |
| `transform: translateX(20px)` | Move horizontally |
| `animation: name duration count` | Complex keyframe animations |
| `@keyframes name { ... }` | Define animation steps |

**Performance tip:** `transform` and `opacity` are the smoothest properties to animate because your computer handles them on a separate layer. Animating `width`, `height`, or `margin` is slower because the browser has to recalculate layout every frame.

Tailwind is a CSS framework. Instead of writing custom CSS, you use **pre-made classes** directly in your HTML.

**The old way (custom CSS):**
```css
/* style.css */
.card {
  background-color: white;
  border-radius: 8px;
  padding: 20px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}
```

```html
<!-- index.html -->
<div class="card">Content</div>
```

**The Tailwind way (classes directly in HTML, no separate CSS file):**
```html
<div class="bg-white rounded-lg p-5 shadow-md">
  Content
</div>
```

**How to install Tailwind (CDN method — simplest):**
Add this ONE line to your HTML `<head>`:
```html
<script src="https://cdn.tailwindcss.com"></script>
```

Boom. Now every Tailwind class works anywhere in your HTML file. No build step, no config.

**Most common Tailwind classes (memorize these):**

| What you want | Tailwind class |
|---------------|---------------|
| Background color | `bg-blue-500`, `bg-gray-100`, `bg-white` |
| Text color | `text-blue-500`, `text-gray-700`, `text-white` |
| Padding | `p-4` (16px all sides), `px-4` (left+right), `py-2` (top+bottom) |
| Margin | `m-4`, `mt-4`, `mb-4`, `mx-auto` (centers a block) |
| Font size | `text-sm`, `text-lg`, `text-xl`, `text-2xl` |
| Font weight | `font-bold`, `font-semibold` |
| Rounded corners | `rounded`, `rounded-lg`, `rounded-full` |
| Shadow | `shadow`, `shadow-md`, `shadow-lg` |
| Flexbox | `flex`, `gap-4`, `justify-center`, `items-center` |
| Width | `w-full` (100%), `w-1/2` (50%), `w-64` (fixed) |
| Hover effect | `hover:bg-blue-700` (darkens on hover) |
| Border | `border`, `border-2`, `border-gray-200` |

**Real example — doctor cards with Tailwind:**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Doctor Cards with Tailwind</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-100 p-10">
  <!-- bg-gray-100 = light gray background, p-10 = 40px padding -->

  <div class="flex gap-6 justify-center">
    <!-- flex = display:flex, gap-6 = 24px gap, justify-center = centered -->

    <div class="bg-white rounded-xl p-6 shadow-md text-center w-64">
      <!-- bg-white = white background, rounded-xl = very rounded corners -->
      <!-- p-6 = 24px padding, shadow-md = medium shadow -->
      <!-- w-64 = 256px wide -->
      <h3 class="text-xl font-bold text-blue-600">Dr. Priya Sharma</h3>
      <p class="text-gray-600">Cardiologist</p>
      <p class="text-green-600 font-bold text-lg mt-2">₹500</p>
      <button class="bg-blue-600 text-white px-5 py-2 rounded-lg mt-4 hover:bg-blue-700">
        Book
      </button>
    </div>

    <div class="bg-white rounded-xl p-6 shadow-md text-center w-64">
      <h3 class="text-xl font-bold text-blue-600">Dr. Rahul Verma</h3>
      <p class="text-gray-600">Neurologist</p>
      <p class="text-green-600 font-bold text-lg mt-2">₹800</p>
      <button class="bg-blue-600 text-white px-5 py-2 rounded-lg mt-4 hover:bg-blue-700">
        Book
      </button>
    </div>

    <div class="bg-white rounded-xl p-6 shadow-md text-center w-64">
      <h3 class="text-xl font-bold text-blue-600">Dr. Ananya Patel</h3>
      <p class="text-gray-600">Pediatrician</p>
      <p class="text-green-600 font-bold text-lg mt-2">₹400</p>
      <button class="bg-blue-600 text-white px-5 py-2 rounded-lg mt-4 hover:bg-blue-700">
        Book
      </button>
    </div>
  </div>
</body>
</html>
```

Every single class in that file does one thing. You don't need to imagine what it looks like — the class names tell you: `bg-white` = white background, `text-xl` = extra large text, `rounded-xl` = extra rounded corners.

---

## ✅ MINI CHECK-IN

1. What does `justify-content: center` do in Flexbox?
2. What's the difference between `padding` and `margin`?
3. What's a media query?
4. How is Tailwind different from regular CSS?

If you answered all 4, you're ready to build.

---

## 📋 TASKS

### 🔴 Task 1: Style your profile page

**What to do:** Create `02-css/style.css` and link it to your `my-profile.html` from Phase 1.

**File to create:** `02-css/style.css`

**Starting CSS — this gives you a clean foundation:**

```css
/* ========== RESET & BASE ========== */
/* Every project should start with this */
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: 'Inter', Arial, sans-serif;
  background-color: #f8fafc;  /* Very light gray-blue */
  color: #1e293b;             /* Dark slate — easier to read than pure black */
  line-height: 1.6;
  padding: 20px;
}

/* ========== HEADER ========== */
header {
  background-color: #2563eb;  /* Blue background */
  color: white;                /* White text */
  padding: 30px;
  text-align: center;
  border-radius: 12px;
  margin-bottom: 30px;
}

header h1 {
  font-size: 36px;
  margin-bottom: 5px;
}

/* ========== SECTIONS ========== */
section {
  background-color: white;
  border-radius: 12px;
  padding: 25px;
  margin-bottom: 20px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  /* ↑ subtle shadow — makes sections feel like cards */
}

section h2 {
  color: #2563eb;
  margin-bottom: 15px;
  border-bottom: 2px solid #e2e8f0;
  padding-bottom: 8px;
}

/* ========== ABOUT SECTION ========== */
/* Style the image — make it round and centered */
/* This needs an img inside the about section */
section img {
  display: block;
  margin: 0 auto 15px;
  border-radius: 50%;       /* Makes it a circle */
  border: 4px solid #2563eb;
}

/* ========== SKILLS LIST ========== */
ul {
  list-style-type: none;     /* Removes the bullet points */
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

ul li {
  background-color: #dbeafe;  /* Light blue background */
  color: #1e40af;             /* Dark blue text */
  padding: 8px 16px;
  border-radius: 20px;        /* Pill shape */
  font-size: 14px;
  font-weight: 500;
}

/* ========== TABLE ========== */
table {
  width: 100%;
  border-collapse: collapse;  /* Removes double borders between cells */
}

th, td {
  padding: 12px;
  text-align: left;
  border-bottom: 1px solid #e2e8f0;
}

th {
  background-color: #f1f5f9;
  font-weight: 600;
  color: #475569;
}

/* Alternating row colors — makes the table easier to read */
tr:nth-child(even) {
  background-color: #f8fafc;
}

/* ========== FORM ========== */
form {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

label {
  font-weight: 600;
  color: #334155;
}

input, textarea {
  padding: 10px;
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  font-size: 16px;
  font-family: inherit;
}

button {
  background-color: #2563eb;
  color: white;
  border: none;
  padding: 12px 24px;
  border-radius: 8px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
}

button:hover {
  background-color: #1d4ed8;
}

/* ========== FOOTER ========== */
footer {
  text-align: center;
  color: #64748b;
  padding: 20px;
  font-size: 14px;
}
```

**What to do:**
1. Create the `02-css/` folder in your repo
2. Create `style.css` with the code above
3. Add this line inside the `<head>` of your `my-profile.html`:

```html
<link rel="stylesheet" href="../02-css/style.css">
```

4. Open `my-profile.html` in Chrome — it should look completely different now

**Success condition:** Your profile page has a blue header, white card sections with shadows, pill-shaped skill tags, a clean table with alternating row colors, and a styled form. It looks like a real profile page, not a plain document.

**Stuck? Ask freebuff:**
> "I linked my CSS file to my HTML but nothing changed. The file path is [path]. Here's my HTML head section: [paste head]. What's wrong?"

---

### 🔴 Task 2: Build doctor cards with Flexbox

**What to build:** A page with 3 doctor cards side by side using Flexbox.

**File path:** `02-css/doctor-cards.html`

**What each card needs:**
- Doctor name
- Specialization
- Consultation fee
- "Book" button

**Use the example code from the Flexbox section above as your starting point.** But make it your own — change the colors, the names, the fees. Experiment.

**Success condition:** 3 cards displayed horizontally. Each card has a name, specialization, fee, and button. Cards have equal spacing.

**Stuck? Ask freebuff:**
> "I'm building doctor cards with Flexbox. My cards are stacking vertically instead of horizontally. Here's my code: [paste code]. What am I missing?"

---

### 🔴 Task 3: Style the hospital homepage

**What to do:** Link the same `style.css` to your `hospital-home.html` from Phase 1. But also add some hospital-specific styles.

**File to update:** `hospital-home.html` (add the link to style.css in `<head>`)

**Additional styles to add to `style.css`:**

```css
/* ========== NAVIGATION ========== */
nav {
  display: flex;
  gap: 20px;
  justify-content: center;
  margin-top: 15px;
}

nav a {
  color: white;
  text-decoration: none;      /* Removes the underline from links */
  font-weight: 500;
  padding: 8px 16px;
  border-radius: 8px;
  transition: background-color 0.3s;
  /* ↑ smooth color change when hovering */
}

nav a:hover {
  background-color: rgba(255, 255, 255, 0.2);
  /* ↑ semi-transparent white overlay on hover */
}

/* ========== DOCTORS TABLE (specific to hospital) ========== */
table .book-btn {
  background-color: #059669;   /* Green — for book buttons */
  padding: 6px 14px;
  font-size: 14px;
}

table .book-btn:hover {
  background-color: #047857;
}
```

**Success condition:** The hospital homepage now has a styled header, a horizontal navigation bar, styled sections, clean table, and styled form. Looks like a real hospital website.

---

### 🟡 Task 4: Rebuild doctor cards with Tailwind only

**What to build:** The same 3 doctor cards, but using ONLY Tailwind classes. No separate CSS file.

**File path:** `02-css/doctor-cards-tailwind.html`

**Starting skeleton:**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Doctor Cards — Tailwind</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-100 min-h-screen flex items-center justify-center">
  <!-- 
    min-h-screen = minimum height is the full screen
    flex + items-center + justify-center = center everything both ways
  -->

  <div class="flex gap-6">
    <!-- Your 3 doctor cards go here -->
    <!-- Each card: bg-white rounded-xl p-6 shadow-md text-center w-64 -->
    <!-- Each card has: h3 name, p specialization, p fee, button -->
    <!-- 
      Colors to try:
      - heading: text-blue-600 text-xl font-bold
      - specialization: text-gray-500
      - fee: text-green-600 font-bold text-lg
      - button: bg-blue-600 text-white px-5 py-2 rounded-lg mt-4 hover:bg-blue-700
    -->
  </div>
</body>
</html>
```

**Success condition:** Open in Chrome — 3 cards side by side, styled entirely with Tailwind classes. No `style.css` needed.

**Stuck? Ask freebuff:**
> "I'm trying to use Tailwind classes but they're not working. I added the CDN script tag. Here's my HTML: [paste code]."

---

### 🟡 Task 5: Add a media query for mobile

**What to do:** In your `style.css`, add a media query so the doctor cards stack vertically on phones.

```css
/* Add at the BOTTOM of style.css */
@media (max-width: 600px) {
  nav {
    flex-direction: column;    /* Nav links stack vertically */
    align-items: center;
  }

  /* If your doctor cards are in a flex container called .doctor-grid */
  .doctor-grid {
    flex-direction: column;
    align-items: center;
  }

  section {
    padding: 15px;              /* Less padding on mobile — saves space */
  }

  table {
    font-size: 14px;            /* Smaller text on mobile */
  }
}
```

**Success condition:** Resize your browser to be very narrow (like a phone screen). The nav links stack vertically, doctor cards stack vertically, and everything still looks okay.

---

### 🟢 Task 6: Add hover effects on doctor cards

**What to do:** Add CSS so the doctor cards elevate slightly when you hover over them.

```css
.doctor-card {
  /* Add this to your existing doctor-card styles */
  transition: transform 0.3s, box-shadow 0.3s;
}

.doctor-card:hover {
  transform: translateY(-5px);     /* Moves up by 5px */
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.15);  /* Bigger shadow */
}
```

**For the Tailwind version**, add these classes to each card:
- `transition-transform duration-300 hover:-translate-y-1 hover:shadow-xl`

**Success condition:** When you hover over a doctor card, it smoothly moves up a few pixels and the shadow gets deeper. It feels like the card is "lifting."

---

## ⚠️ COMMON ERRORS & HOW TO FIX THEM

**Error 1: "I linked my CSS file but nothing changed"**
**Fix:** Open Chrome DevTools (F12) → Console tab. Do you see a 404 error for your CSS file? Check the file path in your `<link>` tag. Make sure it's relative to the HTML file location, not absolute. Also check that `style.css` isn't empty.

**Error 2: Flexbox items aren't sitting side by side**
```css
/* This code that SHOULD work, isn't working */
```
**Fix:** Make sure `display: flex` is on the PARENT element, not the children. Flexbox only affects direct children of the flex container. Also check that the children aren't `display: block` which forces them to full width.

**Error 3: "The class doesn't exist in Tailwind"**
**Fix:** Typo! Tailwind classes are case-sensitive. `bg-blue-500` is correct, `bg-Blue-500` is not. If you're using the CDN script, make sure it loaded (check the Network tab in DevTools).

**Error 4: Margin collapsing — margins don't add up**
```css
.box1 { margin-bottom: 30px; }
.box2 { margin-top: 20px; }
/* Expected 50px gap. Actual: 30px gap. */
```
**Fix:** This is normal CSS behavior — when two vertical margins touch, the larger one wins (the smaller collapses into it). To prevent it, use `gap` in flexbox/grid, or add `padding: 1px` to the parent.

**Error 5: My media query isn't working on mobile**
**Fix:** Check that your media query is at the BOTTOM of your CSS file. CSS reads top to bottom, and later rules override earlier ones. If your base styles come AFTER the media query, they'll override it.

---

## 🏥 THE PROJECT — Mini Ayurvena Gets Styled

By the end of Phase 2, your file structure should look like:

```
01-html/
├── my-profile.html           (styled — linked to CSS)
├── hospital-home.html         (styled — linked to CSS)
└── quiz.html                  (bonus)

02-css/
├── style.css                  (your global stylesheet)
├── doctor-cards.html          (Flexbox practice — plain CSS)
├── doctor-cards-tailwind.html (Flexbox practice — Tailwind)
└── (more files as you create them)
```

**The hospital homepage now has:**
- A blue header with the hospital name and horizontal navigation
- White card sections with subtle shadows
- A clean table with alternating row colors
- A styled form with nice inputs
- A footer that's centered and subtle

**This is what a real app looks like.** Not flashy. Just clean, organized, intentional.

---

## 📚 WANT TO GO DEEPER?

- **Flexbox Froggy:** `https://flexboxfroggy.com/` — a game that teaches Flexbox. Play it. It's fun.
- **Tailwind Docs:** `https://tailwindcss.com/docs` — bookmark this. Search any class to see what it does.
- **CSS Tricks Guide to Flexbox:** `https://css-tricks.com/snippets/css/a-guide-to-flexbox/` — THE best Flexbox reference.
- **Google Fonts:** `https://fonts.google.com/` — pick fonts for your projects.

---

## ✅ BEFORE YOU MOVE ON

- [ ] What does `display: flex` do? (Turns a container into a flexbox — children line up horizontally)
- [ ] What does `justify-content: space-between` do? (First item left, last item right, equal space between)
- [ ] What's the difference between `padding` and `margin`? (Padding is INSIDE the box, margin is OUTSIDE)
- [ ] What are the 4 layers of the box model from inside to outside? (Content → Padding → Border → Margin)
- [ ] What does `border-radius: 50%` do? (Makes an element a circle/ellipse)
- [ ] What is a media query? (CSS that only applies at certain screen sizes)
- [ ] What does Tailwind's `bg-blue-500` do? (Sets background color to blue)
- [ ] What does Tailwind's `hover:` prefix do? (Applies the style only when hovering)
- [ ] What's the difference between `.card` (class) and `#header` (ID)? (Class is reusable, ID is unique per page)
- [ ] Why add `box-sizing: border-box` to every project? (So width includes padding and border)

If you got all 10 — you're ready for Phase 3.

---

## 📤 HOW TO SUBMIT

```bash
git add .
git commit -m "phase 2 complete: css styling and tailwind"
git push origin manasa
```

Then send the GitHub link to **Shivaganesh**.

---

## 👀 NEXT PHASE TEASER

**Phase 3: JavaScript.** Right now your pages are beautiful but static — a fancy poster, not an app. JavaScript makes them come alive. Search bars that filter. Forms that do something. Buttons that work. Data from the internet. The next 6 weeks are where you actually become a programmer.

Go to `03-JAVASCRIPT.md` when you're ready.
