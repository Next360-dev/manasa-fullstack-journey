# PHASE 1 — HTML

**Duration:** 2 weeks
**Goal:** You can build any webpage structure from scratch. No help needed.

---

## 📋 WHAT'S IN THIS PHASE

- [What is a Tag?](#concept-1-what-is-a-tag)
- [HTML Skeleton](#concept-2-the-skeleton--every-html-page-needs-this)
- [Essential Tags](#concept-3-the-tags-youll-use-every-single-day)
- [Attributes & Forms](#concept-5-attributes--extra-info-on-tags)
- [Block vs Inline](#concept-6-block-vs-inline--the-two-types-of-everything)
- [Semantic HTML](#concept-7-semantic-html--the-right-way-to-build)
- [Forms & Validation](#concept-8-forms--getting-input-from-users)
- [Deep Dives: SEO, Open Graph, Accessibility](#-deep-dive-seo-meta-tags--making-google-love-your-page)
- [Tasks](#-tasks)
- [Common Errors](#-common-errors--how-to-fix-them)

---

## 🪝 THE HOOK

Every single website you've ever visited — Google, Instagram, Twitter, Amazon, that one blog you read once — they all start with the same thing:

HTML.

Not JavaScript. Not CSS. Not React. **HTML.**

HTML is the skeleton. The bones. The structure that holds everything else together.

By the end of this week, you'll open a file in Chrome and see a full hospital website that you built from nothing. And you'll understand every single character of it.

---

## 🧠 THE ANALOGY

HTML is the skeleton of a webpage.

Imagine a house:
- **HTML** = the walls, floors, rooms, doors. The structure.
- **CSS** (next phase) = the paint, furniture, lighting. How it looks.
- **JavaScript** (Phase 3) = the electricity, plumbing, appliances. What it does.

Right now, we're building the structure. Nothing else matters until the structure is right.

---

## 🛠️ THE CORE CONCEPTS

### Concept 1: What is a tag?

HTML is made of **tags**. A tag is a label that tells the browser "this thing is a heading" or "this thing is a paragraph" or "this thing is an image."

The pattern is always the same:

```html
<opening-tag>content</closing-tag>
```

**Example:**
```html
<p>This is a paragraph.</p>
<!-- <p> = opening tag, "This is a paragraph." = content, </p> = closing tag -->
```

Some tags don't have closing tags because they're self-contained:

```html
<img src="photo.jpg">   <!-- Image — src tells the browser where the image is -->
<br>                     <!-- Line break — forces a new line -->
<hr>                     <!-- Horizontal rule — a line across the page -->
```

These are called **self-closing tags** or **void elements**. They don't wrap anything — they just do one thing and stop.

### Concept 2: The skeleton — every HTML page needs this

Open VS Code. Create a new file called `test.html`. Type this EXACTLY:

```html
<!DOCTYPE html>
<!-- Tells the browser: "Hey, this is an HTML5 page" -->

<html lang="en">
<!-- Everything goes inside here. lang="en" means "this page is in English" -->

  <head>
    <!-- Stuff the browser needs to know (not visible to users) -->
    <meta charset="UTF-8">
    <!-- "Use UTF-8 character encoding" — lets you use emojis and special chars -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <!-- "Make this page look right on phones too" -->
    <title>My First Page</title>
    <!-- This shows up in the browser tab — not on the page itself -->
  </head>

  <body>
    <!-- Everything VISIBLE on the page goes here -->
    <h1>Hello, world!</h1>
    <p>This is my first HTML page. It works.</p>
  </body>

</html>
```

Now open it in Chrome: Right-click the file in VS Code → "Open with Live Server" (if you installed it) or just double-click the file in File Explorer.

What you see: A heading that says "Hello, world!" and a paragraph below it.

**That's it. You made a webpage.**

### Concept 3: The tags you'll use every single day

Here are the tags you'll use 90% of the time. Learn these and you can build any page:

```html
<!-- HEADINGS — 6 levels, h1 is the most important, h6 is the least -->
<h1>Main Title</h1>    <!-- Use ONCE per page. The page title. -->
<h2>Section Title</h2>  <!-- Can use multiple times. Sections within the page. -->
<h3>Sub-section</h3>
<h4>Sub-sub-section</h4>
<h5>Minor heading</h5>
<h6>Smallest heading</h6>

<!-- PARAGRAPH -->
<p>This is a paragraph of text. Browsers automatically add space above and below paragraphs.</p>

<!-- LINK -->
<a href="https://google.com">Click here to visit Google</a>
<!-- href = where the link goes. The text between <a> and </a> is what users click. -->

<!-- Link that opens in a new tab -->
<a href="https://google.com" target="_blank">Open Google in new tab</a>
<!-- target="_blank" = open in a new browser tab instead of the current one -->

<!-- IMAGE -->
<img src="photo.jpg" alt="A description of the photo for blind users">
<!-- src = the file path or URL of the image. alt = what to show if image doesn't load. -->

<!-- IMAGE with size control -->
<img src="logo.png" alt="Company Logo" width="200" height="100">
<!-- width and height = size in pixels. Not required, but useful for layout. -->

<!-- UNORDERED LIST (bullets) -->
<ul>
  <li>Item one</li>
  <li>Item two</li>
  <li>Item three</li>
</ul>
<!-- Each <li> is one list item. <ul> makes bullets (unordered). -->

<!-- ORDERED LIST (numbers) -->
<ol>
  <li>First step</li>
  <li>Second step</li>
  <li>Third step</li>
</ol>
<!-- <ol> makes numbered lists instead of bullets (ordered). -->

<!-- NESTED LIST (list inside a list) -->
<ul>
  <li>Fruits
    <ul>
      <li>Apple</li>
      <li>Banana</li>
      <li>Orange</li>
    </ul>
  </li>
  <li>Vegetables
    <ul>
      <li>Carrot</li>
      <li>Broccoli</li>
    </ul>
  </li>
</ul>
<!-- This creates a hierarchy. Fruits and Vegetables are top-level,
     with sub-items indented under them. -->

<!-- DIVISION (div) — a generic box/container -->
<div>
  <p>You can put anything inside a div.</p>
  <p>It's just a box.</p>
</div>
<!-- div doesn't do anything visible by itself. It's a container to group things together. -->

<!-- SPAN — an inline container -->
<p>This is <span>highlighted</span> text.</p>
<!-- span is like div but INSIDE a line of text, not as a separate block. -->

<!-- TEXT FORMATTING -->
<strong>Bold text</strong>      <!-- <strong> = important text (shows as bold) -->
<em>Italic text</em>            <!-- <em> = emphasized text (shows as italic) -->
<u>Underlined text</u>          <!-- <u> = underlined -->
<s>Strikethrough text</s>       <!-- <s> = crossed out -->

<br>                            <!-- Line break (new line without a new paragraph) -->
<hr>                            <!-- Horizontal line across the page -->
```

---

### Concept 4: More helpful tags

```html
<!-- DETAILS / SUMMARY — collapsible section (click to expand) -->
<details>
  <summary>Click to see more information</summary>
  <p>This content is hidden by default. Click the summary to expand it.</p>
  <p>Great for FAQs, explanations, and hiding extra content.</p>
</details>

<!-- FIGURE / FIGCAPTION — an image with a caption -->
<figure>
  <img src="hospital.jpg" alt="Photo of the hospital building">
  <figcaption>Mini Ayurvena — Main Entrance</figcaption>
  <!-- figcaption = the caption for the image. Stays with the image. -->
</figure>

<!-- CODE / PRE — showing code in a webpage -->
<p>Use the <code>add()</code> function to add two numbers.</p>
<!-- <code> = inline code (monospace font) -->

<pre>
function hello() {
  console.log("Hello!");
}
</pre>
<!-- <pre> = preformatted text. Spaces and line breaks are preserved exactly as written. -->

<!-- BLOCKQUOTE — a quoted block of text -->
<blockquote cite="https://source.com">
  <p>"The best way to predict the future is to create it."</p>
  <footer>— Peter Drucker</footer>
</blockquote>
<!-- cite attribute = where the quote came from (optional but good for credit) -->

<!-- TIME — a date or time -->
<p>The appointment is on <time datetime="2026-07-10">July 10th</time>.</p>
<!-- The datetime attribute is machine-readable (helps search engines and calendars).
     The text between tags is what humans see. -->

<!-- MARK — highlighted text -->
<p>The patient's <mark>blood pressure</mark> is elevated.</p>
<!-- Shows with a yellow background by default — like a highlighter pen -->
```

---

### Concept 5: Attributes — extra info on tags

An **attribute** is extra information you put inside the opening tag:

```html
<a href="https://google.com" target="_blank">Open Google in a new tab</a>
<!-- href = where to go. target = how to open. Both are attributes. -->

<img src="logo.png" alt="Company Logo" width="200" height="100">
<!-- src, alt, width, height — all attributes. Most tags have their own set of attributes. -->

<input type="text" placeholder="Enter your name" required>
<!-- type = what kind of input. placeholder = hint text inside. required = must fill this. -->
```

**Pattern:** `<tag attribute1="value1" attribute2="value2">content</tag>`

**Common attributes you'll use:**
| Attribute | Used on | What it does |
|-----------|---------|-------------|
| `id` | Any element | A unique identifier. Only ONE element per page can have a given id. |
| `class` | Any element | A reusable identifier. MANY elements can share the same class. |
| `href` | `<a>` | Where the link goes (a URL) |
| `src` | `<img>`, `<video>`, `<audio>` | Source file path or URL |
| `alt` | `<img>` | Alternative text for accessibility (required by law in many places) |
| `target` | `<a>` | How to open: `_blank` = new tab, `_self` = same tab |
| `title` | Any element | Tooltip text that appears on hover |
| `disabled` | `<button>`, `<input>` | Makes the element unclickable |
| `readonly` | `<input>` | The value can be seen but not changed |

---

### Concept 6: Block vs Inline — the two types of everything

Every HTML element is either **block** or **inline**.

| Block elements | Inline elements |
|---------------|-----------------|
| Take the FULL WIDTH of the page | Take only as much width as needed |
| Start on a NEW LINE | Sit NEXT to each other on the same line |
| `<h1>`, `<p>`, `<div>`, `<ul>`, `<li>`, `<section>`, `<header>` | `<span>`, `<a>`, `<img>`, `<strong>`, `<em>`, `<code>` |

**See the difference:**

```html
<!-- These are block elements — each on its own line -->
<p>First paragraph</p>
<p>Second paragraph</p>

<!-- These are inline elements — they sit next to each other -->
<a href="#">Link 1</a>
<a href="#">Link 2</a>
<a href="#">Link 3</a>
```

**Why this matters:** When you're styling things later, block vs inline determines a lot of how things line up. Remember: block = whole line, inline = sits in line with others.

---

## ✅ MINI CHECK-IN

Answer these in your own words:

1. What's the difference between `<h1>` and `<h2>`?
2. What does the `href` attribute do on an `<a>` tag?
3. What's the difference between `<div>` and `<span>`?
4. What does `alt` do on an `<img>` tag?
5. What's the difference between `<ul>` and `<ol>`?

Got them? Keep going.

---

### Concept 7: Semantic HTML — the "right" way to build

Semantic HTML means using tags that DESCRIBE what the content is, not just how it looks.

**The wrong way:**
```html
<!-- This is just a bunch of divs. The browser has no idea what any of it means. -->
<div class="header">Logo and navigation</div>
<div class="main">Main content here</div>
<div class="footer">Copyright 2025</div>
```

**The right way:**
```html
<header>Logo and navigation</header>
<main>Main content here</main>
<footer>Copyright 2025</footer>
```

Both look identical in the browser. But the second one tells search engines ("Google, this is the main content") and screen readers ("Blind user, this is the header section").

**Why it matters:**
1. **Google ranks you higher** — semantic pages get better SEO
2. **Accessibility** — blind users rely on screen readers that navigate by these tags
3. **Readability** — you can look at the HTML and understand the structure

**The semantic tags you'll use:**

```html
<header>    <!-- Top of the page — logo, navigation, title -->
<nav>       <!-- Navigation links (inside or outside header) -->
<main>      <!-- The MAIN content of the page. One per page. -->
<section>   <!-- A group of related content -->
<article>   <!-- A self-contained piece of content (blog post, news article) -->
<aside>     <!-- Sidebar — related but not main content -->
<footer>    <!-- Bottom of the page — copyright, links, credits -->
```

**Real example — a page using all of them:**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Hospital</title>
</head>
<body>

  <header>
    <h1>City Hospital</h1>
    <nav>
      <a href="index.html">Home</a>
      <a href="doctors.html">Doctors</a>
      <a href="contact.html">Contact</a>
    </nav>
  </header>

  <main>
    <section>
      <h2>Welcome to City Hospital</h2>
      <p>We've been serving the community for 25 years.</p>
    </section>

    <section>
      <h2>Our Departments</h2>
      <ul>
        <li>Cardiology</li>
        <li>Neurology</li>
        <li>Pediatrics</li>
      </ul>
    </section>
  </main>

  <footer>
    <p>&copy; 2025 City Hospital. All rights reserved.</p>
  </footer>

</body>
</html>
```

---

### Concept 8: Forms — getting input from users

Forms are how users send data to you. Search bars, sign-up forms, appointment booking — all forms.

```html
<form>
  <!-- Every form starts with <form>. Everything inside is part of the form. -->

  <label for="name">Full Name:</label>
  <!-- Labels tell the user what to type. The for="name" connects to input id="name". -->
  <input type="text" id="name" placeholder="Enter your full name" required>
  <!-- type="text" = a regular text box. required = can't submit without filling this. -->

  <label for="email">Email:</label>
  <input type="email" id="email" placeholder="you@example.com" required>
  <!-- type="email" = browser checks if it looks like an email address -->

  <label for="age">Age:</label>
  <input type="number" id="age" min="0" max="150">
  <!-- type="number" = only numbers allowed, with up/down arrows -->

  <label for="password">Password:</label>
  <input type="password" id="password" placeholder="At least 8 characters" minlength="8" required>
  <!-- type="password" = dots instead of characters -->

  <label for="message">Message:</label>
  <textarea id="message" rows="4" placeholder="Write your message here..."></textarea>
  <!-- textarea = a big text box for longer messages. rows = how tall it is. -->

  <!-- SELECT DROPDOWN — pick one option from a list -->
  <label for="doctor">Select Doctor:</label>
  <select id="doctor">
    <option value="">-- Choose a doctor --</option>
    <option value="1">Dr. Sharma (Cardiologist)</option>
    <option value="2">Dr. Verma (Neurologist)</option>
    <option value="3">Dr. Patel (Pediatrician)</option>
  </select>

  <!-- Radio buttons — pick ONE -->
  <fieldset>
    <legend>Gender</legend>
    <!-- fieldset groups related inputs. legend is the label for the group. -->

    <input type="radio" id="male" name="gender" value="male">
    <label for="male">Male</label>

    <input type="radio" id="female" name="gender" value="female">
    <label for="female">Female</label>

    <input type="radio" id="other" name="gender" value="other">
    <label for="other">Other</label>
  </fieldset>
  <!-- Same name="gender" means only ONE can be selected at a time -->

  <!-- Checkboxes — pick MULTIPLE -->
  <fieldset>
    <legend>Services interested in:</legend>

    <input type="checkbox" id="consultation" name="services" value="consultation">
    <label for="consultation">Consultation</label>

    <input type="checkbox" id="surgery" name="services" value="surgery">
    <label for="surgery">Surgery</label>

    <input type="checkbox" id="lab" name="services" value="lab">
    <label for="lab">Lab Tests</label>
  </fieldset>

  <!-- FILE UPLOAD -->
  <label for="documents">Upload Documents:</label>
  <input type="file" id="documents" accept=".pdf,.jpg,.png" multiple>
  <!-- accept = which file types are allowed. multiple = allow more than one file. -->

  <!-- DATE PICKER -->
  <label for="appointment-date">Preferred Date:</label>
  <input type="date" id="appointment-date">

  <!-- HIDDEN FIELD (not visible to users, but submitted with the form) -->
  <input type="hidden" name="userId" value="123">

  <button type="submit">Submit</button>
  <!-- A button. type="submit" means clicking it submits the form. -->
  <button type="reset">Reset</button>
  <!-- type="reset" clears all form fields -->
</form>
```

**Input types cheat sheet:**

| Type | What it shows | When to use |
|------|---------------|-------------|
| `text` | Regular text box | Names, short text |
| `email` | Text box + keyboard with @ on phones | Email addresses |
| `number` | Text box with up/down arrows | Ages, quantities |
| `password` | Dots instead of characters | Passwords |
| `date` | Date picker | Birthdays, appointments |
| `time` | Time picker | Appointment times |
| `radio` | Circle buttons (pick one) | Yes/no, gender, single choice |
| `checkbox` | Square boxes (pick many) | Multiple selections |
| `file` | File picker | Upload documents, photos |
| `hidden` | Invisible | Hidden data sent with form |
| `tel` | Text box, numeric keyboard on phones | Phone numbers |
| `url` | Text box, keyboard with .com on phones | Website URLs |
| `color` | Color picker | Choosing colors |
| `range` | Slider | Selecting a value from a range |

---

### Concept 9: Forms — advanced validation attributes

You can validate forms WITHOUT JavaScript, using just HTML attributes:

```html
<form>
  <input type="text" required>
  <!-- "You must fill this in" — browser won't submit without it -->

  <input type="email" required>
  <!-- Browser checks: "does this look like an email?" (must contain @) -->

  <input type="text" minlength="3" maxlength="20">
  <!-- "Must be between 3 and 20 characters" -->

  <input type="number" min="0" max="150" step="1">
  <!-- "Must be between 0 and 150, whole numbers only" -->

  <input type="text" pattern="[A-Za-z]+">
  <!-- pattern = a regular expression the value must match
       [A-Za-z]+ = only letters, no numbers or special characters -->

  <input type="text" placeholder="Enter your name" autocomplete="name">
  <!-- autocomplete = browser can suggest saved values -->

  <input type="url" placeholder="https://example.com">
  <!-- Browser checks: "does this start with http:// or https://?" -->

  <input type="tel" placeholder="123-456-7890" pattern="[0-9]{3}-[0-9]{3}-[0-9]{4}">
  <!-- pattern = exactly: 3 digits, dash, 3 digits, dash, 4 digits -->
</form>
```

**Try this:** Submit an invalid form. The browser shows a message like "Please fill out this field" or "Please match the requested format." No JavaScript needed!

---

### Concept 10: HTML entities — special characters

Some characters have special meaning in HTML. To show them, you use **entities**:

| Entity | Shows as | What it is |
|--------|----------|------------|
| `&amp;` | & | Ampersand |
| `&lt;` | < | Less than |
| `&gt;` | > | Greater than |
| `&quot;` | " | Double quote |
| `&apos;` | ' | Single quote / apostrophe |
| `&copy;` | © | Copyright symbol |
| `&reg;` | ® | Registered trademark |
| `&trade;` | ™ | Trademark |
| `&nbsp;` | (space that won't break) | Non-breaking space |
| `&#9829;` | ♥ | Heart symbol |

```html
<p>HTML tags use &lt; and &gt; symbols.</p>
<p>© 2025 Mini Ayurvena. All rights reserved.</p>
<p>I &hearts; coding!</p>
```

---

### 🌐 Deep Dive: SEO Meta Tags — Making Google Love Your Page

Your HTML `<head>` can tell Google (and Facebook, Twitter, Slack) exactly what your page is about. These are called **meta tags**.

```html
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <!-- SEO Meta Tags — these tell Google what your page is about -->
  <title>Mini Ayurvena — Hospital Management System</title>
  <!-- The title shows in Google search results and browser tabs. 
       60 characters max — Google cuts off anything longer. -->

  <meta name="description" content="Mini Ayurvena is a modern hospital management system for patient records, doctor scheduling, and appointment booking.">
  <!-- This is the paragraph that shows under the title in Google results.
       Between 120-158 characters. If too long, Google cuts it off. -->

  <meta name="keywords" content="hospital, healthcare, appointment booking, patient management, doctors">
  <!-- Not used by Google anymore, but other search engines still use it. Doesn't hurt to include. -->

  <meta name="author" content="Manasa">
  <meta name="robots" content="index, follow">
  <!-- "index" = tell Google to list this page in search results
       "follow" = tell Google to also index the links on this page -->

  <!-- For pages you DON'T want in Google (like an admin panel): -->
  <!-- <meta name="robots" content="noindex, nofollow"> -->

  <!-- Canonical URL — tells Google the official version of this page
       (useful if the same content is accessible at multiple URLs) -->
  <link rel="canonical" href="https://mini-ayurvena.com/">
</head>
```

---

### 🔗 Deep Dive: Open Graph — How Your Page Looks When Shared

When you paste a link in WhatsApp, Slack, Facebook, or Twitter, a preview card appears — image, title, description. That's **Open Graph** (OG) tags at work.

```html
<head>
  <!-- Open Graph — controls how your page looks when shared on social media -->
  <meta property="og:title" content="Mini Ayurvena — Hospital Management">
  <!-- The title shown in the share card. Should match your page title. -->

  <meta property="og:description" content="Book appointments, manage patients, and track doctor schedules — all in one place.">
  <!-- The description shown in the share card. 2-3 sentences max. -->

  <meta property="og:image" content="https://mini-ayurvena.com/images/og-image.png">
  <!-- The image shown in the share card. Should be 1200x630 pixels for best results. -->
  <!-- Without this, social platforms will try to find any image on your page, usually badly. -->

  <meta property="og:url" content="https://mini-ayurvena.com/">
  <!-- The URL that the share card links to. -->

  <meta property="og:type" content="website">
  <!-- Can be: website, article, product, video.movie, and more. -->

  <meta property="og:locale" content="en_US">
  <!-- Language and region. en_US = English (US), en_IN = English (India), etc. -->

  <!-- Twitter has its own version (but if OG is set, Twitter usually picks it up): -->
  <meta name="twitter:card" content="summary_large_image">
  <!-- "summary_large_image" = shows a large image. "summary" = small image. -->
  <meta name="twitter:title" content="Mini Ayurvena — Hospital Management">
  <meta name="twitter:description" content="Book appointments, manage patients, and track doctor schedules.">
</head>
```

**Complete example for the hospital homepage:**
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <!-- Primary Meta Tags -->
  <title>Mini Ayurvena — Hospital Management System</title>
  <meta name="description" content="Modern hospital management: book appointments, manage patient records, and find the right doctor for your needs.">
  <meta name="robots" content="index, follow">

  <!-- Open Graph / Facebook -->
  <meta property="og:type" content="website">
  <meta property="og:url" content="https://mini-ayurvena.com/">
  <meta property="og:title" content="Mini Ayurvena — Hospital Management">
  <meta property="og:description" content="Modern hospital management: book appointments, manage patient records.">
  <meta property="og:image" content="https://mini-ayurvena.com/images/og-image.png">

  <!-- Twitter -->
  <meta property="twitter:card" content="summary_large_image">
  <meta property="twitter:url" content="https://mini-ayurvena.com/">
  <meta property="twitter:title" content="Mini Ayurvena — Hospital Management">
  <meta property="twitter:description" content="Modern hospital management: book appointments, manage patient records.">
  <meta property="twitter:image" content="https://mini-ayurvena.com/images/og-image.png">
</head>
```

**Real talk:** You won't see these tags doing anything while you're learning. They're invisible. But when you deploy and share your link, they determine whether your page looks professional or broken. Huge difference.

---

### ♿ Deep Dive: Accessibility (a11y) — Building for Everyone

**Accessibility** (shortened to "a11y" because there are 11 letters between 'a' and 'y') means making your website usable by people with disabilities — blind users, low vision, motor impairments, and more.

**Why it matters:**
1. **It's the law** — Many countries have laws requiring accessible websites
2. **It's the right thing** — ~15% of the world's population has some disability
3. **It makes your code better** — Accessible code is cleaner, more semantic code
4. **It helps SEO** — Many accessibility practices also help Google understand your page

**ARIA — Accessible Rich Internet Applications:**
ARIA attributes tell screen readers what elements do when the HTML tag alone isn't enough.

```html
<!-- BAD — a screen reader has no idea what this button does -->
<div class="close-btn" onclick="closeModal()">X</div>

<!-- GOOD — semantic HTML first, ARIA second -->
<button class="close-btn" onclick="closeModal()" aria-label="Close dialog">X</button>
<!-- aria-label = what a screen reader announces instead of "X" -->

<!-- Navigation landmark — helps screen reader users jump to navigation -->
<nav aria-label="Main navigation">
  <a href="/">Home</a>
  <a href="/patients">Patients</a>
</nav>

<!-- Form field with error message -->
<label for="email">Email</label>
<input
  type="email"
  id="email"
  aria-describedby="email-error"  ← links to the error message below
  aria-invalid="true"            ← tells screen reader "this field has an error"
>
<p id="email-error" class="error" role="alert">Please enter a valid email address</p>
<!-- role="alert" = screen reader announces this immediately -->

<!-- Dynamic content region (updates without page reload) -->
<div aria-live="polite" id="search-results">
  <!-- aria-live="polite" = announce updates when user is idle
       aria-live="assertive" = announce immediately (interrupt what user is hearing) -->
</div>

<!-- Progress indicator -->
<div role="progressbar" aria-valuenow="50" aria-valuemin="0" aria-valuemax="100">
  50% complete
</div>
```

**ARIA rules of thumb:**
1. **Don't use ARIA if you can use HTML.** A `<button>` is better than `<div role="button">`
2. **ARIA doesn't change behavior** — it only changes what screen readers announce. You still need JavaScript for actual functionality
3. **Test with a real screen reader** — VoiceOver (Mac), NVDA (Windows free), or JAWS (Windows)

**Accessibility checklist for every page you build:**
```html
<!-- 1. Use semantic HTML (header, nav, main, footer) -->
<header>...</header>
<nav>...</nav>
<main>...</main>
<footer>...</footer>

<!-- 2. Every image MUST have alt text -->
<img src="doctor.jpg" alt="Dr. Sharma in the hospital lobby">
<!-- Decorative images: alt="" (empty) tells screen readers to ignore it -->
<img src="decoration.png" alt="">

<!-- 3. Forms need labels on EVERY input -->
<label for="patient-name">Patient Name</label>
<input id="patient-name" type="text">

<!-- 4. Good color contrast -->
<!-- Light gray text on white = invisible to low-vision users -->
<!-- Dark text on light background = minimum contrast ratio 4.5:1 -->

<!-- 5. Focus indicators -->
<!-- Remove this for mouse users, keep for keyboard users:
      :focus-visible { outline: 2px solid blue; } -->

<!-- 6. Interactive elements must be keyboard accessible -->
<!-- A button can be focused and activated with Tab + Enter -->
<!-- A div with onclick cannot — unless you add tabindex="0" and onkeydown -->
```

**Quick test you can do right now:**
1. Open any webpage
2. Unplug your mouse (or just don't touch it)
3. Press `Tab` repeatedly
4. Can you reach every link, button, and form field?
5. Can you see where you are (a visible blue outline or highlight)?
6. Can you press `Enter` to activate things?

If the answer is no to any of these, the page has accessibility issues. Now you know what to look for.

---

## ✅ MINI CHECK-IN

1. What's the difference between `<ul>` and `<ol>`?
2. What does `required` do on an input?
3. Why use `<header>` and `<main>` instead of `<div>` everywhere?
4. What does `pattern="[0-9]+"` do on an input?
5. What does `&amp;` show?

If you got these — you're ready to build.

---

## 📋 TASKS

### 🔴 Task 1: Build a personal profile page

**What to build:** A page about YOU — with your name, photo placeholder, bio, skills, schedule table, and a contact form.

**File path:** `01-html/my-profile.html`

**Starting skeleton:**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Profile</title>
</head>
<body>

  <!-- HEADER -->
  <header>
    <h1>Your Name Here</h1>
    <p>A short tagline about you</p>
  </header>

  <main>
    <!-- PROFILE IMAGE -->
    <section>
      <h2>About Me</h2>
      <!-- Add an img tag here. For now, use a placeholder image URL: -->
      <!-- https://via.placeholder.com/200 (this is a fake image service) -->
      <!-- Or just use your own photo if you have one -->
      <p>Write 2-3 sentences about yourself. Where you're from, what you do, why you're learning to code.</p>
    </section>

    <!-- SKILLS LIST -->
    <section>
      <h2>My Skills</h2>
      <!-- Unordered list of 3-5 skills you have (they don't have to be coding skills!) -->
      <!-- Examples: Cooking, Photography, Public Speaking, Dancing, Problem Solving -->
    </section>

    <!-- WEEKLY SCHEDULE -->
    <section>
      <h2>Weekly Schedule</h2>
      <!-- A table with columns: Day, Morning, Afternoon, Evening -->
      <!-- Fill in what you typically do each day -->
    </section>

    <!-- CONTACT FORM -->
    <section>
      <h2>Contact Me</h2>
      <!-- A form with: -->
      <!-- - Name (text input) -->
      <!-- - Email (email input) -->
      <!-- - Message (textarea) -->
      <!-- - Submit button -->
    </section>
  </main>

  <!-- FOOTER -->
  <footer>
    <p>&copy; 2025 Your Name</p>
  </footer>

</body>
</html>
```

**Success condition:** Open `my-profile.html` in Chrome. You see your name, a photo (or placeholder), about you, your skills, your weekly schedule as a table, and a contact form with all fields.

**Stuck? Ask freebuff:**
> "I'm building my profile page. I got the header and about section working, but [what's not working]. Can you help?"

---

### 🔴 Task 2: Build the hospital homepage

**What to build:** The homepage of Mini Ayurvena hospital — nav, departments, doctor table, appointment form.

**File path:** `01-html/hospital-home.html`

**What it needs:**
- Hospital name as an `<h1>` 
- A `<nav>` with 4 links: Home, Patients, Doctors, Appointments (links can be `#` for now — that means "link to nowhere, just for practice")
- A section with 3 hospital departments
- A table of 3 doctors (Name, Specialization, Available Days)
- An appointment booking form (name, email, phone, doctor dropdown, date, notes, submit button)
- Proper semantic structure: `<header>`, `<main>`, `<footer>`

**Starting skeleton:**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Mini Ayurvena — Hospital</title>
</head>
<body>

  <header>
    <h1>🏥 Mini Ayurvena</h1>
    <nav>
      <a href="#">Home</a>
      <a href="#">Patients</a>
      <a href="#">Doctors</a>
      <a href="#">Appointments</a>
    </nav>
  </header>

  <main>
    <!-- DEPARTMENTS SECTION -->
    <section>
      <h2>Our Departments</h2>
      <!-- Add 3 departments using <article> tags -->
      <!-- Each article should have: department name (h3), description (p) -->
      <!-- Example: Cardiology, Neurology, Pediatrics -->
    </section>

    <!-- DOCTORS TABLE -->
    <section>
      <h2>Our Doctors</h2>
      <!-- A table with: Name, Specialization, Available Days -->
      <!-- Add 3 doctors with real-ish names and specializations -->
    </section>

    <!-- APPOINTMENT FORM -->
    <section>
      <h2>Book an Appointment</h2>
      <!-- A form with these fields (all required except notes): -->
      <!-- - Patient Name (text input) -->
      <!-- - Email (email input) -->
      <!-- - Phone (tel input with pattern validation) -->
      <!-- - Doctor (select dropdown — options: Dr. Sharma, Dr. Verma, Dr. Patel) -->
      <!-- - Date (date input) -->
      <!-- - Notes (textarea, not required) -->
      <!-- - Submit button -->
    </section>
  </main>

  <footer>
    <p>&copy; 2025 Mini Ayurvena. All rights reserved.</p>
    <p>123 Healthcare Lane, Medical District</p>
  </footer>

</body>
</html>
```

**Success condition:** Open `hospital-home.html` in Chrome. You see: a header with the hospital name and 4 nav links, a departments section with 3 departments, a doctors table with 3 doctors, a booking form with all the fields, and a footer. Everything is inside semantic tags.

**Stuck? Ask freebuff:**
> "I'm building the hospital homepage. I have the header and nav working, but I'm stuck on [what's not working]. Here's my code: [paste your HTML]"

---

### 🟡 Task 3: Link the two pages together

**What to do:** Add a link from the hospital homepage to your profile page, and a link from your profile page back to the hospital homepage.

**In `hospital-home.html`**, add this inside the nav:
```html
<a href="my-profile.html">My Profile</a>
```

**In `my-profile.html`**, add this inside the nav or footer:
```html
<a href="hospital-home.html">Back to Hospital</a>
```

**Success condition:** Click the "My Profile" link on the hospital page → it opens your profile. Click "Back to Hospital" on the profile page → it takes you back. Both files should be in the same `01-html/` folder.

---

### 🟡 Task 4: Add full semantic structure to both pages

**What to do:** Make sure BOTH pages have:
- `<header>` with the page title and nav
- `<main>` wrapping all the main content
- `<footer>` with copyright and any other info

If you already did this (good job!) — skip this task.

**Success condition:** Both files have `<header>`, `<main>`, `<footer>` wrapping the right content.

---

### 🔴 Task 5: Add form validation to the hospital booking form

**What to do:** Add HTML validation attributes to the booking form so invalid data is caught before submitting.

```html
<!-- Add these attributes to your form fields: -->

<!-- Phone field with pattern validation -->
<label for="phone">Phone:</label>
<input
  type="tel"
  id="phone"
  placeholder="9876543210"
  pattern="[0-9]{10}"
  title="Please enter a valid 10-digit phone number"
  required
>
<!-- pattern="[0-9]{10}" = exactly 10 digits -->

<!-- Email field with minlength -->
<label for="email">Email:</label>
<input type="email" id="email" placeholder="you@example.com" minlength="5" required>

<!-- Age field with min/max -->
<label for="age">Age:</label>
<input type="number" id="age" min="0" max="150" required>
```

**Success condition:** Try submitting the form with invalid data (e.g., a 2-digit phone number). The browser shows an error message without submitting.

---

### 🟢 Task 6: Build a quiz page with details/summary

**What to build:** A health awareness quiz page with 5 questions. Use `<details>` and `<summary>` to show/hide the correct answer.

**File path:** `01-html/quiz.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Health Quiz</title>
</head>
<body>
  <header>
    <h1>🧠 Health Awareness Quiz</h1>
    <p>Test your knowledge! Click each question to see the answer.</p>
  </header>

  <main>
    <ol>
      <li>
        <p><strong>How much water should you drink daily?</strong></p>
        <details>
          <summary>Show Answer</summary>
          <p><strong>8 glasses</strong> — About 2 liters. More if you exercise.</p>
        </details>
      </li>
      <li>
        <p><strong>How many hours of sleep do adults need?</strong></p>
        <details>
          <summary>Show Answer</summary>
          <p><strong>7-9 hours</strong> — Less than 6 hours can affect health.</p>
        </details>
      </li>
      <li>
        <p><strong>What does BMI stand for?</strong></p>
        <details>
          <summary>Show Answer</summary>
          <p><strong>Body Mass Index</strong> — A measure of body fat based on height and weight.</p>
        </details>
      </li>
      <li>
        <p><strong>Create your own question here</strong></p>
        <details>
          <summary>Show Answer</summary>
          <p><strong>Your answer here</strong></p>
        </details>
      </li>
      <li>
        <p><strong>Create another question here</strong></p>
        <details>
          <summary>Show Answer</summary>
          <p><strong>Your answer here</strong></p>
        </details>
      </li>
    </ol>
  </main>

  <footer>
    <p>&copy; 2025 Mini Ayurvena</p>
  </footer>
</body>
</html>
```

**Success condition:** Open `quiz.html` in Chrome. You see 5 questions. Click "Show Answer" — the answer expands below. Click it again — it collapses.

---

### 🟢 Task 7: Embed a video on the hospital page

**What to do:** Add a YouTube video (or any video) to the hospital homepage.

**File path:** Update `01-html/hospital-home.html`

Add this section after the departments section:

```html
<section>
  <h2>Virtual Tour</h2>
  <p>Take a look inside Mini Ayurvena:</p>

  <!-- YouTube embed — replace VIDEO_ID with the actual YouTube video ID -->
  <iframe
    width="560"
    height="315"
    src="https://www.youtube.com/embed/VIDEO_ID"
    title="Hospital Tour"
    allowfullscreen
  ></iframe>
  <!-- iframe = inline frame — embeds another webpage inside your page -->
  <!-- allowfullscreen = lets the user view the video in fullscreen mode -->
</section>
```

Find a hospital tour video on YouTube, copy the video ID (the part after `v=` in the URL), and replace `VIDEO_ID` with it.

**Success condition:** The hospital page has an embedded video that plays when you click it.

---

### 🟢 Task 8: Add a FAQ section with details/summary

**What to do:** Add an FAQ section to the hospital homepage using `<details>` and `<summary>`.

```html
<section>
  <h2>Frequently Asked Questions</h2>

  <details>
    <summary>What are your visiting hours?</summary>
    <p>Visiting hours are 10:00 AM to 7:00 PM, Monday through Saturday. Sundays: 10:00 AM to 2:00 PM.</p>
  </details>

  <details>
    <summary>Do you accept health insurance?</summary>
    <p>Yes, we accept all major insurance providers. Please bring your insurance card to your first appointment.</p>
  </details>

  <details>
    <summary>How do I cancel an appointment?</summary>
    <p>You can cancel by calling us at least 24 hours before your appointment. Late cancellations may incur a fee.</p>
  </details>

  <details>
    <summary>Add your own question here</summary>
    <p>Add your own answer here</p>
  </details>
</section>
```

**Success condition:** The FAQ section has collapsible questions. Clicking a question expands the answer.

---

## 🏥 THE PROJECT — Mini Ayurvena HTML Skeleton

You've already built most of it in the tasks above. This is the full picture:

By the end of Phase 1, you should have these files:

```
01-html/
├── my-profile.html        (your personal page)
├── hospital-home.html      (the hospital homepage — nav, departments, table, form, FAQ, video)
└── quiz.html               (bonus quiz page with collapsible answers)
```

**The hospital homepage** is the most important. It's the foundation of everything we'll build across the next 8 phases:
- Phase 2 → You'll style it to look like a real hospital website
- Phase 3 → You'll make the search and booking interactive
- Phase 4 → You'll add TypeScript types
- Phase 6 → You'll rebuild it as a React app
- Phase 7 → You'll connect it to a real backend API
- Phase 8 → Data will live in a real database
- Phase 9 → It goes live on the internet

Every line you wrote here gets used again. Nothing is wasted.

---

## 📚 WANT TO GO DEEPER?

These are optional — only if you finished everything and want more:

- **freeCodeCamp HTML Course:** `https://www.freecodecamp.org/learn/responsive-web-design/` (Do the first 2 sections)
- **MDN HTML Reference:** `https://developer.mozilla.org/en-US/docs/Web/HTML/Element` (Bookmark this. You'll use it forever.)
- **HTML Validator:** `https://validator.w3.org/` — paste your HTML and it tells you what's wrong
- **HTML Entities Reference:** `https://html.spec.whatwg.org/multipage/named-characters.html` — all entities

---

## ✅ BEFORE YOU MOVE ON

Can you answer these without looking at the code above?

- [ ] What is an HTML tag? (A label that tells the browser what content is)
- [ ] What's the difference between `<h1>` and `<h2>`? (h1 is the main title, h2 is a section title)
- [ ] What does the `href` attribute do? (Tells a link where to go)
- [ ] What's the difference between `<ul>` and `<ol>`? (ul = bullets, ol = numbers)
- [ ] What does `alt` do on an `<img>` tag? (Describes the image for accessibility and when it doesn't load)
- [ ] What's the difference between block and inline elements? (Block takes full width, inline sits next to others)
- [ ] Name 3 semantic HTML tags and why they matter. (header, main, footer — they help Google and screen readers)
- [ ] What does `type="email"` do on an input? (Checks if the input looks like an email)
- [ ] What does `pattern` do on an input? (Validates the input against a regular expression)
- [ ] What's the difference between `<thead>` and `<tbody>`? (thead = header row, tbody = data rows)
- [ ] What does `required` do? (Prevents form submission if the field is empty)
- [ ] What does `<details>` and `<summary>` do? (Creates a collapsible section)
- [ ] What does `&amp;` display? (The & symbol)
- [ ] What does `<fieldset>` and `<legend>` do? (Groups related form inputs with a label)

If you got all 14 — you're ready for Phase 2.

If you struggled with any — re-read the section in brackets above.

---

## 📤 HOW TO SUBMIT

```bash
git add .
git commit -m "phase 1 complete: html skeleton of mini ayurvena"
git push origin manasa
```

Then send the GitHub link to **Shivaganesh**.

---

## 👀 NEXT PHASE TEASER

**Phase 2: CSS + Tailwind.** Right now your hospital page looks like a document from 1995. We're about to fix that — colors, fonts, layouts, cards, and a mobile-friendly design. When you're done, it'll look like a real app that someone actually built.

Go to `02-CSS-TAILWIND.md` when you're ready.
