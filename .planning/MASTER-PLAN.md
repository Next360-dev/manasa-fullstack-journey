# MASTER PLAN — Platform Design Brief for Freebuff

## Who is this for?
**Manasa.** Complete beginner. Zero coding experience. Smart, curious, Gen-Z.
She's never written a line of code. She doesn't know what a terminal is.
She has a phone, a laptop, and a goal.

## Who is freebuff?
Freebuff is the AI that creates these course files.
Each file freebuff creates = one complete phase of the curriculum.

---

## THE #1 PLATFORM RULE

**Every file must be 100% self-contained.**

This means:
- The file TEACHES the concept (don't send her to another site to learn it)
- The file SHOWS the syntax with real working examples
- The file GIVES the tasks with enough detail that she knows exactly what to type
- She should NEVER need to open another tab to understand the lesson

FreeCodeCamp, MDN, W3Schools — these are **optional supplements only**.
They go at the bottom of the file under "want to go deeper?" — NOT as the primary source.

If the file says "go learn this on FreeCodeCamp" and she gets lost on FreeCodeCamp,
we lost her. That's a platform failure. Not her failure.

---

## THE VOICE

Write like a smart, funny senior dev who genuinely wants her to win.
Not a textbook. Not a YouTube tutorial. Not a corporate training module.

**Tone:** Direct. Warm. A little roasting. Gen-Z energy without being cringe.
**Sentence length:** Short. Medium. Never a wall of text.
**Jargon rule:** Any technical word used for the first time must be explained immediately in brackets or the next sentence. Not in a footnote. Right there.

**Examples of voice:**

DON'T write:
> "Variables are named storage locations in memory that hold values of various data types."

DO write:
> "A variable is basically a labeled box. You put something in it, give it a name, and grab it later. That's it."

DON'T write:
> "Ensure that you have correctly configured your development environment prior to proceeding."

DO write:
> "Before we do anything — let's make sure your setup actually works. Run this. If it prints a version number, you're good. If it errors, freebuff will fix it."

---

## STRUCTURE OF EVERY PHASE FILE (follow exactly, in this order)

### 1. HOOK — first 5 lines
No intro fluff. Start with something that makes her go "oh that's actually cool."
Real-world hook. What does this technology DO that she already knows?

Example for JavaScript:
> "Every time you type in a search bar and the page updates without refreshing — that's JavaScript. Every notification, every button that does something, every countdown timer — JavaScript. It's the reason websites feel alive."

### 2. THE ANALOGY — what is this thing really?
One short, clear real-world analogy. Something she's seen with her own eyes.
Healthcare, food, school, phone — pick what fits.

Pattern: "[Technology] is like [thing she knows] because [the parallel]."

### 3. THE CORE CONCEPTS (inline teaching — this is the most important section)
Teach the actual concepts. With real code. Explained line by line.
Format:
- Concept name (bold)
- One sentence plain English explanation
- Code example
- What the code does, explained in plain English

Every code block must have a comment on each line that isn't obvious.
Every code block must be something she could copy into VS Code and it would run.

DO NOT dump 20 concepts at once. Group them. Teach 3-4, then a mini task, then 3-4 more.

### 4. MINI CHECK-INS (scattered throughout)
After every concept cluster, a 1-2 question "does this make sense?" check.
Not a quiz. Just: "Before we move on — can you explain what X does in your own words?
If yes, keep going. If no, re-read the section above."

### 5. TASKS — week by week
Every task must have:
- **What to build** (the name and what it does)
- **What file to create** (exact path: `03-javascript/calculator.js`)
- **Starting code** (give her the skeleton — she fills it in)
- **What it should do when it works** (the success condition — what she sees/gets)
- **Freebuff prompt** (if she's stuck — the exact question to paste into freebuff)
- **Label:** 🔴 MUST DO / 🟡 SHOULD DO / 🟢 BONUS

Task label rules:
- 🔴 MUST DO — she cannot move to the next phase without this
- 🟡 SHOULD DO — builds on the core, do this week if possible
- 🟢 BONUS — only if she finishes everything else and has time

### 6. THE PROJECT
Every phase ends with one bigger build that uses everything she learned.
This is always a piece of Mini Ayurvena — the hospital app that gets built across all phases.
Give her:
- What page/feature she's building
- The exact file structure to create
- A wireframe in ASCII if it helps visualize
- Step-by-step "start here, then do this, then do this"

### 7. BEFORE YOU MOVE ON
A checklist. 6-8 questions she must be able to answer WITHOUT looking.
If she can't answer them — she re-reads the relevant section. Not the whole file.
Give her the section name to go back to.

Example:
> - [ ] What's the difference between `let` and `const`? (Section: Variables)
> - [ ] What does `querySelector` do? (Section: DOM)
> - [ ] What happens if you forget `await` on a fetch call? (Section: Async)

### 8. HOW TO SUBMIT
Same in every file. The exact 3 commands. Nothing more.
```
git add .
git commit -m "phase X complete: [what she built]"
git push
```
Then: "Send the GitHub link to Shivaganesh."

### 9. NEXT PHASE TEASER
One line. What's coming next and why it matters.
Make it something she looks forward to.

Example:
> "Next up: CSS. Right now your page is ugly. We're going to fix that."

---

## THE THROUGH-LINE PROJECT: MINI AYURVENA

Every phase builds one piece of the same hospital app.
Nothing is throwaway. Every task she does in Phase 1 gets used in Phase 6.

This matters because:
- She sees the whole thing come together
- She doesn't do "random exercises" — everything has a real reason
- By Phase 9, she's deploying something she built from scratch across 8 months

### What Mini Ayurvena has:
- Patient list (search, add, delete)
- Doctor list (cards with specialization and fee)
- Appointment booking form
- Dashboard (counts of patients, doctors, appointments)
- A working backend API
- A real PostgreSQL database
- Deployed live on Vercel + Railway

### Which phase builds which piece:
| Phase | What gets added to Mini Ayurvena |
|-------|----------------------------------|
| 0 | Repo is set up. Folder structure created. |
| 1 | HTML skeleton of all 4 pages |
| 2 | CSS styling — looks like a real app |
| 3 | JavaScript — search bar works, form submits, data filters |
| 4 | TypeScript — all JS files converted, typed interfaces |
| 5 | Python — data processing scripts for hospital reports |
| 6 | React + Next.js — full rebuild as a proper app |
| 7 | NestJS backend — real API that the frontend calls |
| 8 | PostgreSQL — data saved in a real database |
| 9 | Deployed live — share the URL |
| 10 | Authentication — login, signup, roles (admin/doctor/patient) |
| 11 | Testing — unit tests, integration tests, E2E tests all passing |
| 12 | Security — rate limiting, XSS/CSRF protection, HTTPS enforced |
| 13 | Advanced — WebSockets, Docker, CI/CD pipeline, file uploads |

---

### PHASE 10 — `10-AUTHENTICATION.md`
**Duration:** 3 weeks
**Goal:** Users can sign up, log in, and get role-based access. Protected routes exist on both frontend and backend.

**What to teach inline:**
- What authentication is (proving who you are — like showing your ID at airport security)
- What authorization is (what you're ALLOWED to do — like a boarding pass vs crew badge)
- Difference between authentication and authorization
- What JWT is (JSON Web Token — a digitally signed card that proves identity)
- Access tokens vs refresh tokens (the card vs the ID that gets you a new card)
- Password hashing with bcrypt (never store plain text passwords)
- NextAuth.js — the standard auth library for Next.js
- Login/signup pages with the Mini Ayurvena theme
- Protected routes — pages that redirect to login if not authenticated
- Role-based access — admin can delete, doctor can view, patient can book
- NestJS auth guards — protecting API endpoints
- Social login with Google/GitHub

**Tasks:**
Week 1:
🔴 Install NextAuth.js. Set up the auth provider with credentials (email + password).
🔴 Create login page at `/login` and signup page at `/signup`.
🔴 Add auth buttons to the Navbar — show "Login" when logged out, "Logout (email)" when logged in.

Week 2:
🔴 Add protected routes — `/patients`, `/doctors`, `/appointments` redirect to login if not authenticated.
🔴 Add roles to the User model in Prisma (ADMIN, DOCTOR, PATIENT).
🔴 Add NestJS auth module — JWT guard, login endpoint, protected API routes.
🟡 Add Google sign-in button alongside email/password.

Week 3:
🔴 Role-based UI — admin sees "Delete Patient" button, doctors see "Add Prescription", patients can only view.
🔴 Backend role guards — `DELETE /patients/:id` requires admin role.
🟡 Add "Forgot password" flow.
🟢 Add session management — "Active sessions" page where you can log out other devices.

---

### PHASE 11 — `11-TESTING.md`
**Duration:** 3 weeks
**Goal:** Every service has unit tests. Every component renders correctly. Critical user flows are covered by E2E tests.

**What to teach inline:**
- Why testing matters: catching bugs before deployment, refactoring with confidence, documenting how code should work
- The testing pyramid: Unit tests (fast, many) > Integration tests > E2E tests (slow, few)
- Jest — how to write a test: `describe`, `it`, `expect`, `toBe`, `toEqual`
- Testing NestJS services — mock the database, test the business logic
- Testing React components — render a component, check it shows the right data
- Playwright for E2E — open a browser, log in, book an appointment, verify it worked
- The 3 stages of every test: Arrange (set up) → Act (do the thing) → Assert (check it worked)
- Test coverage: 100% is a trap, focus on critical paths

**Tasks:**
Week 1:
🔴 Write unit tests for `PatientsService` — test `findAll`, `findOne`, `create`, `update`, `remove`.
🔴 Test edge cases — what happens when you try to get a non-existent patient?
🔴 Test validation — what happens when you create a patient without a name?

Week 2:
🔴 Write snapshot tests for `PatientCard`, `DoctorCard`, `Navbar` components.
🔴 Test user interactions — click "Book" button, check that the appointment appears.
🔴 Test the login form — fill in email + password, submit, check redirect.

Week 3:
🔴 Write an E2E test that: logs in → navigates to patients → searches → books appointment.
🔴 Add GitHub Actions workflow that runs all tests on every push.
🟡 Write a test for the appointment conflict checker.
🟢 Set up test coverage reporting.

---

### PHASE 12 — `12-SECURITY-PRODUCTION.md`
**Duration:** 2 weeks
**Goal:** The app follows security best practices. XSS, CSRF, and injection attacks are prevented. Performance is optimized.

**What to teach inline:**
- OWASP Top 10 simplified — the 10 most common web security risks
- XSS (Cross-Site Scripting) — never trust user input, sanitize everything
- CSRF (Cross-Site Request Forgery) — state-changing requests need a token
- SQL injection — Prisma already prevents this, but understand why parameterized queries matter
- Helmet.js — set security headers (Content-Security-Policy, X-Frame-Options, etc.)
- Rate limiting — prevent brute force attacks on login
- Input validation — never trust the client, validate on the server
- HTTPS — always, everywhere
- Performance: Next.js Image component, lazy loading, bundle analysis
- Caching: CDN for static assets, Redis for API responses

**Tasks:**
Week 1:
🔴 Add Helmet.js to NestJS — set secure HTTP headers.
🔴 Add rate limiting — max 5 login attempts per minute per IP.
🔴 Add input sanitization — strip HTML tags from all user inputs.
🔴 Enable HTTPS on Railway.

Week 2:
🔴 Optimize all images with Next.js `<Image>` component.
🔴 Run bundle analyzer — find and fix large dependencies.
🔴 Add loading states and Suspense boundaries for all pages.
🟡 Set up Redis caching for frequently accessed API endpoints.
🟢 Add Content Security Policy header.

---

### PHASE 13 — `13-ADVANCED-DEVOPS.md`
**Duration:** 2 weeks
**Goal:** Real-time features work. The app runs in Docker. CI/CD pipeline automates everything. Errors are tracked in production.

**What to teach inline:**
- WebSockets vs HTTP — HTTP is "ask and receive," WebSockets are "push updates when something changes"
- Socket.io — the go-to library for real-time features
- Real-time notifications: when someone books an appointment, the doctor gets a notification
- File uploads with cloud storage (uploading profile pictures, medical reports)
- Docker — why containerization matters ("it works on my machine" problem)
- Docker Compose — run all services with one command
- GitHub Actions — automate testing, building, and deployment
- Sentry — catch and report errors in production
- Production debugging — logs, metrics, alerts
- Rollback strategies — how to undo a bad deployment

**Tasks:**
Week 1:
🔴 Add real-time notifications with Socket.io — doctor gets notified when a patient books.
🔴 Add file upload for patient profile pictures — store on Cloudinary (free tier).
🔴 Create a Dockerfile for both frontend and backend.
🔴 Create Docker Compose file to run everything together.

Week 2:
🔴 Set up GitHub Actions CI/CD — test → build → deploy.
🔴 Add Sentry to both frontend and backend — catch errors in production.
🔴 Add a health check endpoint and set up uptime monitoring.
🟡 Add a Rollback.md document describing how to revert a deployment.
🟢 Add automated database backup to the CI/CD pipeline.

---

## PHASE-BY-PHASE SPECS FOR FREEBUFF

---

### PHASE 0 — `00-SETUP-GIT-GITHUB.md`
**Duration:** 1 week
**Goal:** Machine is set up. Git works. She pushes her first file. She feels like a developer.

**What to teach inline (don't send her elsewhere):**
- What a terminal is and why devs use it (analogy: typing commands is faster than clicking)
- What VS Code is (the kitchen where you cook code)
- What Git is (save system — like checkpoints in a game)
- What GitHub is (Google Drive for code, but also your portfolio)
- The 6 core Git commands she'll use forever:
  - `git clone` — download a repo
  - `git status` — what changed?
  - `git add .` — stage everything
  - `git commit -m "message"` — save a checkpoint
  - `git push` — upload to GitHub
  - `git pull` — download latest from GitHub

**Tools to install (give exact steps, not just links):**
- VS Code — give the download link, give the install steps, show what it looks like when done
- Git — same
- Node.js LTS — same
- Verification: `git --version` and `node --version` in the terminal → show what the output looks like

**Tasks:**
🔴 Install all 3 tools. Run `git --version` and `node --version`. Screenshot shows version numbers.
🔴 Create GitHub account. Username sent to Shivaganesh.
🔴 Clone this repo. Create branch `manasa`. Push file `about-me.md` with 5 things about herself.
🔴 Practice the 6 commands until they feel natural. Run each one and understand the output.
🟡 Explore VS Code — install the extensions: Prettier, ES Lint, GitLens. Explain what each does.
🟢 Create a README.md describing what this journey is about.

**Freebuff prompt if stuck:**
> "I'm trying to run [command] in my terminal and getting this error: [paste error]. I'm on Windows. What's wrong?"

**Success condition for Phase 0:**
She can type all 6 Git commands from memory and knows what each one does.

---

### PHASE 1 — `01-HTML.md`
**Duration:** 2 weeks
**Goal:** She can build any webpage structure from scratch. No help needed.

**What to teach inline:**
Start with: open a `.html` file in VS Code, open it in Chrome, see it live. Do this first.

Concepts to teach with working code examples:
- What HTML is (skeleton of a webpage — walls, rooms, doors of a house)
- What a tag is: `<p>hello</p>` — opening tag, content, closing tag
- What an attribute is: `<img src="photo.jpg">` — extra info about the tag
- Block vs inline (div takes the whole line, span sits next to other things)
- The must-know tags: h1-h6, p, a, img, ul, ol, li, div, span, form, input, button
- Semantic HTML: header, nav, main, section, article, footer (explain WHY it matters — accessibility, Google)
- Forms: input types (text, email, number, radio, checkbox), labels, buttons
- Tables: thead, tbody, tr, th, td

**Teaching approach:** Show the tag → show a real example → show what it renders in the browser (describe it)

**Tasks:**
🔴 Build `01-html/my-profile.html` — name, photo placeholder, about me paragraph, skills list, weekly schedule table, contact form (name + email + message + submit button). All semantic tags.
🔴 Build `01-html/hospital-home.html` — hospital name as h1, nav with 4 links (Home, Patients, Doctors, Appointments), section with 3 departments, table of 3 doctors (name / specialization / days available), appointment form.
🟡 Link the two pages together — nav in hospital-home links to my-profile and back.
🟡 Add a semantic structure to both files: header at top, main in the middle, footer at bottom.
🟢 Build `01-html/quiz.html` — 3 multiple choice questions using radio buttons. Submit button at the bottom.

**Starting skeleton to give her:**
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Your title here</title>
  </head>
  <body>
    <!-- your content goes here -->
  </body>
</html>
```
Explain every line of that skeleton. She should know what each one does.

---

### PHASE 2 — `02-CSS-TAILWIND.md`
**Duration:** 2 weeks
**Goal:** She can style any page. Understands the box model. Can use Flexbox. Has used Tailwind.

**What to teach inline:**
- What CSS is (the paint, furniture, lighting of the house HTML built)
- How CSS connects to HTML: `<link rel="stylesheet" href="style.css">`
- Selectors: element (`p`), class (`.card`), id (`#header`) — with examples of each
- The box model: every element is a box. Content → Padding → Border → Margin. Draw it in ASCII.
- Colors: hex, rgb, named colors — show examples
- Typography: font-size, font-weight, font-family, text-align
- Spacing: margin (outside the box), padding (inside the box)
- Flexbox — teach this properly:
  - `display: flex` on the parent
  - `justify-content`: left/center/right/space-between
  - `align-items`: top/center/bottom
  - Show a 3-card row being built step by step
- Media queries — what they are, why mobile-first matters, how to write one
- Tailwind CSS: what it is (pre-made CSS classes), install via CDN (one line in `<head>`), most-used classes

**ASCII box model diagram to include:**
```
+---------------------------+
|         MARGIN            |
|  +---------------------+  |
|  |      BORDER         |  |
|  |  +---------------+  |  |
|  |  |   PADDING     |  |  |
|  |  |  +---------+  |  |  |
|  |  |  | CONTENT |  |  |  |
|  |  |  +---------+  |  |  |
|  |  +---------------+  |  |
|  +---------------------+  |
+---------------------------+
```

**Tasks:**
🔴 Create `02-css/style.css` and link it to `my-profile.html` from Phase 1. Style it: pick 2 colors, a font from Google Fonts, add spacing, make it look clean.
🔴 Build `02-css/doctor-cards.html` — 3 doctor cards side by side using Flexbox. Each card: doctor name, specialization, fee, "Book" button.
🔴 Style the hospital homepage — styled nav (horizontal), styled table (alternating row colors), styled form (inputs look nice).
🟡 Add Tailwind via CDN. Rebuild the doctor cards using ONLY Tailwind utility classes. No separate CSS file.
🟡 Add one media query — on mobile (screen width below 600px), the doctor cards stack vertically instead of side by side.
🟢 Add a hover effect on the doctor cards — slight shadow + translate up on hover.

**Exact Tailwind CDN line to paste:**
```html
<script src="https://cdn.tailwindcss.com"></script>
```
Explain: paste this in `<head>`. Now you can use any Tailwind class anywhere in the file.

---

### PHASE 3 — `03-JAVASCRIPT.md`
**Duration:** 6 weeks
**Goal:** She understands programming logic. Can make a webpage interactive. Can fetch data from an API.

**This is the longest phase. Split it into 3 clear blocks.**

**BLOCK 1 (Week 1-2): Programming fundamentals**
Teach inline with short working examples for every concept:
- Variables: `let`, `const`, `var` — what's the difference, when to use which
- Data types: string, number, boolean, null, undefined — with examples
- Operators: `+`, `-`, `*`, `/`, `===`, `!==`, `>`, `<`, `&&`, `||`, `!`
- Functions: how to declare, how to call, parameters vs arguments, return value
- Arrays: what they are, how to create, `.push()`, `.pop()`, `.length`, `.filter()`, `.map()`, `.find()`
- Objects: key-value pairs, how to read, how to update
- Loops: `for`, `for...of`, `.forEach()`
- Conditions: `if`, `else if`, `else`, ternary operator

**BLOCK 2 (Week 3-4): DOM — making the page interactive**
- What the DOM is (the browser's JavaScript version of your HTML — a tree of elements)
- `document.querySelector()` and `document.querySelectorAll()`
- Reading values: `.textContent`, `.value`, `.innerHTML`
- Changing values: same properties
- Events: `addEventListener('click', fn)`, `addEventListener('input', fn)`
- Show a complete working example: button that toggles text

**BLOCK 3 (Week 5-6): Fetching data from the internet**
- What an API is (a waiter — you ask, it brings data from the kitchen/server)
- `fetch()` — what it does
- Promises — what they are (a promise to give you something later)
- `async/await` — cleaner way to wait for a Promise
- `try/catch` — what happens when fetch fails
- `JSON.parse()` and why API data comes as text
- Show a complete working fetch from Open-Meteo API (free, no key, works immediately)

**Tasks:**
Week 1-2:
🔴 `03-javascript/calculator.js` — functions: add, subtract, multiply, divide. Each takes 2 numbers, returns the result. Test in console.
🔴 `03-javascript/patient-search.js` — array of 5 patient objects (name, age, bloodGroup). Functions: searchByName(name), filterByBloodGroup(group), sortByAge(). Each returns filtered/sorted array.
🟡 `03-javascript/grade-checker.js` — function takes score (0-100), returns grade letter + pass/fail.

Week 3-4:
🔴 `03-javascript/todo-app/` — HTML + CSS + JS. Add task, mark complete (strikethrough), delete task. No frameworks.
🔴 `03-javascript/patient-filter/` — static HTML with 5 patient cards. Search input at the top. As she types, cards hide/show based on name match. (DOM manipulation — no fetch yet)
🟡 `03-javascript/counter/` — page with a number, + button, - button, reset button. Number changes in real time.

Week 5-6:
🔴 `03-javascript/weather-app/` — fetch from Open-Meteo API. Show temperature, wind speed, weather condition for a hardcoded city (Delhi). Handle loading and error states.
🔴 `03-javascript/appointment-app/` — patient dropdown, doctor dropdown, date input, submit button. On submit — add a new appointment card to the page. Stored in an array. Page looks good.
🟡 Add `localStorage` to the todo app — tasks survive page refresh.
🟢 `03-javascript/quiz-app/` — 5 questions, 4 choices each. Show score at the end.

**Give her the starting code for the weather app:**
```javascript
async function getWeather() {
  try {
    const response = await fetch(
      'https://api.open-meteo.com/v1/forecast?latitude=28.61&longitude=77.21&current_weather=true'
    );
    const data = await response.json();
    console.log(data); // see what comes back first
    // now display it on the page
  } catch (error) {
    console.log('something went wrong:', error);
  }
}

getWeather();
```
Tell her: run this first. Look at what `console.log(data)` prints. Then figure out how to display `data.current_weather.temperature` on the page.

---

### PHASE 4 — `04-TYPESCRIPT.md`
**Duration:** 3 weeks
**Goal:** She understands what TypeScript adds to JavaScript. Can add types to everything she built.

**What to teach inline:**
- JavaScript lets you put any type of thing in a variable. TypeScript makes you say WHAT type.
- Analogy: JS is a bag where you can throw anything in. TS is a bag with labels — "only apples go here."
- How to install TypeScript and compile: `npm install -g typescript` → write `.ts` file → `tsc file.ts` → runs as `.js`
- Types: `string`, `number`, `boolean`, `string[]`, `number[]`
- Interfaces: defining the shape of an object
- Functions with typed parameters and return types
- Optional fields with `?`
- Enums: a set of named constants
- Generics: `ApiResponse<T>` — teach this simply with one good example
- Union types: `string | number`
- `type` vs `interface` — when to use which

**Teach this progression:**
1. Show untyped JS code → show the bug TypeScript would have caught → show the typed version
2. Do this for 3 different examples. Let the pattern sink in before moving to new syntax.

**Tasks:**
Week 1:
🔴 Rewrite `calculator.js` as `calculator.ts` with proper types on every function.
🔴 Create `04-typescript/patient.ts` — interface for Patient (id: number, name: string, age: number, phone: string, bloodGroup: string). Create an array of 3 patients using that interface. Write a search function that takes a name and returns Patient | undefined.

Week 2:
🔴 `04-typescript/hospital-types.ts` — interfaces for: Patient, Doctor (id, name, specialization, fee), Appointment (id, patientId, doctorId, date, time, status). Add enum for AppointmentStatus: PENDING, CONFIRMED, CANCELLED. Add enum for BloodGroup: A_POS, A_NEG, B_POS, B_NEG, O_POS, O_NEG, AB_POS, AB_NEG.
🔴 Write functions using those interfaces: `registerPatient(patient: Patient): Patient`, `bookAppointment(appointment: Appointment): Appointment`, `cancelAppointment(id: number, appointments: Appointment[]): Appointment[]`
🟡 Add optional fields to Patient: email?, address?

Week 3:
🔴 Create `ApiResponse<T>` generic interface: `{ success: boolean; data: T; message: string }`. Use it to type a fake API function that returns `ApiResponse<Patient[]>`.
🟡 Add utility types — make a `CreatePatientDto` using `Omit<Patient, 'id'>` (no id on create). Make a `UpdatePatientDto` using `Partial<Patient>` (all fields optional on update).
🟢 Rewrite `patient-search.js` from Phase 3 fully in TypeScript with all hospital types.

---

### PHASE 5 — `05-PYTHON.md`
**Duration:** 3 weeks
**Goal:** She can write Python scripts that process data. Understands why Python exists alongside JavaScript.

**What to teach inline:**
- Python vs JavaScript: same concepts (variables, functions, loops, conditions) — different spelling
- Why Python: simpler to read, great for data processing, automation, AI/ML, backend scripts
- Analogy: JS is the restaurant frontend (what customers see). Python is the kitchen backend (processing, automation, data)
- Installation and running: `python --version`, run a `.py` file with `python filename.py`
- Key syntax differences from JS (teach these as a comparison table):

| Concept | JavaScript | Python |
|---------|-----------|--------|
| Variable | `let name = "Manasa"` | `name = "Manasa"` |
| Function | `function greet(name) {}` | `def greet(name):` |
| Array/List | `[1, 2, 3]` | `[1, 2, 3]` |
| Dictionary | `{ name: "Manasa" }` | `{ "name": "Manasa" }` |
| Print | `console.log("hi")` | `print("hi")` |
| If | `if (x > 0) {}` | `if x > 0:` |
| Loop | `for (let x of arr) {}` | `for x in arr:` |

- File reading and writing: `open()`, `read()`, `write()`
- Classes in Python: `class Patient:`, `__init__`, methods
- pip packages: `pip install requests` → `import requests`

**Tasks:**
Week 1:
🔴 `05-python/patient_manager.py` — list of patient dictionaries. Functions: add_patient(patient), search_patient(name), list_all_patients(), delete_patient(name). Menu-driven CLI: she can type 1-4 and the program does the right thing.
🔴 `05-python/calculator.py` — same calculator from Phase 3, rewritten in Python. Shows she understands the syntax switch.
🟡 `05-python/blood_group_counter.py` — given a list of patients, count how many have each blood group. Print a summary.

Week 2:
🔴 `05-python/hospital_report.py` — reads a CSV file of 10 patients (she creates the CSV too). Calculates: average age, youngest patient, oldest patient, blood group breakdown. Writes the report to `hospital_report.txt`.
🟡 `05-python/appointment_checker.py` — given a list of existing appointments (list of dicts with date + time + doctorId), and a new appointment request, check if the doctor is free at that time. Return True/False.

Week 3:
🔴 `05-python/hospital_classes.py` — Patient class, Doctor class, Appointment class. Patient class: `__init__`, `to_dict()`, `__str__`. Doctor class: same. Appointment class: links a Patient and Doctor with date + time.
🟡 `pip install requests`. Fetch from the Open-Meteo API in Python. Print the temperature for Delhi. (Same API she used in JS — show her it's the same concept, different language.)
🟢 Extend `patient_manager.py` to save and load patients from a JSON file. Data survives between runs.

**Give her the CSV format to use:**
```
name,age,blood_group,phone
Priya,25,A+,9876543210
Rahul,32,B+,9123456789
...
```

---

### PHASE 6 — `06-REACT-NEXTJS.md`
**Duration:** 5 weeks
**Goal:** She can build a multi-page app in React and Next.js. Understands components, state, effects, and routing.

**What to teach inline:**
- Why React: plain JS DOM manipulation gets messy in big apps. React organizes it with components.
- Analogy: Plain JS UI = building a house brick by brick on a field. React = LEGO blocks. Build pieces, snap them together.
- What a component is: a function that returns HTML (JSX)
- What props are: data you pass INTO a component (like function parameters)
- What state is: data that lives INSIDE a component and updates the UI when it changes
- `useState` hook — explain with a counter example, step by step
- `useEffect` hook — runs code after render. Use it to fetch data when page loads.
- JSX rules: `className` not `class`, `{}` for JavaScript inside HTML, everything must return one parent element
- What Next.js adds: automatic routing (filename = URL), better performance, built-in API routes
- Next.js App Router: `app/page.tsx` = homepage, `app/patients/page.tsx` = `/patients` page
- `'use client'` directive — when to add it and why

**Show her how Vite + React works first (Week 1-2) then transition to Next.js (Week 3-5)**

Teach `useState` with this working example (show the full file):
```jsx
import { useState } from 'react'

export default function Counter() {
  const [count, setCount] = useState(0)  // count starts at 0

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Add 1</button>
      <button onClick={() => setCount(0)}>Reset</button>
    </div>
  )
}
```
Explain: every time `setCount` is called, the component re-renders. The number on screen updates automatically.

**Tasks:**
Week 1-2 (React with Vite):
🔴 `npm create vite@latest my-hospital-app -- --template react-ts` — set it up, run `npm run dev`, see the browser.
🔴 Build 3 components in `src/components/`: `PatientCard.tsx`, `DoctorCard.tsx`, `AppointmentCard.tsx`. Each takes props. Shows the info. Looks decent.
🔴 Build `src/pages/PatientList.tsx` — array of 5 hardcoded patients, maps over them, renders a `PatientCard` for each.
🟡 Add `useState` search bar — filters the patient list as she types.

Week 3 (State and Effects):
🔴 Add `useEffect` to `PatientList.tsx` — fetch patients from JSONPlaceholder API on page load (`https://jsonplaceholder.typicode.com/users`). Map the response to patient shape.
🔴 Add a loading state: show "Loading patients..." while fetching. Show list when done. Show "Something went wrong." on error.
🟡 Build `AddPatientForm.tsx` — controlled form component. On submit, adds new patient to the list.

Week 4-5 (Next.js):
🔴 `npx create-next-app@latest mini-ayurvena --typescript --tailwind --app` — set up Next.js.
🔴 Build 4 pages:
  - `app/page.tsx` — Dashboard: "Welcome to Mini Ayurvena" + 3 stat cards (total patients, total doctors, total appointments — hardcoded for now)
  - `app/patients/page.tsx` — Patient list with search bar
  - `app/doctors/page.tsx` — Doctor cards grid
  - `app/appointments/page.tsx` — Appointment booking form
🔴 Add a shared `Navbar` component used on every page. Links to all 4 pages.
🟡 Add shadcn/ui: `npx shadcn@latest init`. Use `Card`, `Button`, `Input`, `Table` components from shadcn in at least 2 pages.
🟢 Add loading skeletons (use shadcn `Skeleton` component) to the patient list while data loads.

---

### PHASE 7 — `07-NODEJS-NESTJS.md`
**Duration:** 4 weeks
**Goal:** She can build a REST API. Understands how a server works. Can test every endpoint in Postman.

**What to teach inline:**
- What a server is: a computer that listens for requests and sends back responses. Always on. Always listening.
- Analogy: A server is like a restaurant kitchen. Customers (frontend) place orders. Kitchen (server) processes them and sends food (data) back.
- What Node.js is: JavaScript running on the server instead of in the browser. Same language, different place.
- What a REST API is: a set of URLs that your frontend can call to get or send data. Each URL does one thing.
- HTTP methods — teach with restaurant analogy:
  - GET → "what's on the menu?" (read data)
  - POST → "I'd like to order this" (create data)
  - PUT → "change my order" (update data)
  - DELETE → "cancel my order" (delete data)
- HTTP status codes to know: 200 OK, 201 Created, 400 Bad Request, 404 Not Found, 500 Server Error
- What Postman is: a tool to test your API without building a frontend. Like a menu you can test orders from.
- What NestJS is: NestJS = a framework that forces you to organize Node.js code properly. Controller handles the request. Service does the work. Module wires them together.

**Teach this NestJS pattern with a real working example (patient module):**
```
Request → Controller → Service → (data) → Service → Controller → Response
```

```typescript
// patient.controller.ts
@Controller('patients')
export class PatientController {
  constructor(private readonly patientService: PatientService) {}

  @Get()
  findAll() {
    return this.patientService.findAll();
  }

  @Post()
  create(@Body() createPatientDto: CreatePatientDto) {
    return this.patientService.create(createPatientDto);
  }
}
```
Explain every decorator: `@Controller`, `@Get`, `@Post`, `@Body`. What each one does.

**Tasks:**
Week 1 (Express warm-up):
🔴 `npm init -y` → `npm install express`. Build `server.js` with 3 routes: `GET /patients` (returns array), `POST /patients` (adds to array), `DELETE /patients/:id` (removes from array). Array starts with 3 hardcoded patients.
🔴 Test all 3 routes in Postman. Show her exactly how to set up a POST request with a JSON body in Postman.
🟡 Add a `GET /patients/:id` route that returns one patient or 404 if not found.

Week 2 (NestJS):
🔴 `npm install -g @nestjs/cli` → `nest new hospital-api`. Understand the folder structure (show her what each folder does).
🔴 `nest generate module patients` + `nest generate controller patients` + `nest generate service patients`. Build Patient module with all 5 endpoints: GET all, GET one, POST, PUT, DELETE.
🔴 Store patients in an in-memory array (no database yet — that's Phase 8). Test all endpoints in Postman.

Week 3 (Doctor + Appointment modules):
🔴 Build Doctor module — same pattern as Patient.
🔴 Build Appointment module: POST `/appointments` takes `{ patientId, doctorId, date, time }`. GET `/appointments` returns all. GET `/appointments/:patientId` returns all appointments for that patient.
🟡 Add DTOs with `class-validator`: `@IsString()`, `@IsNumber()`, `@IsNotEmpty()`. Add `ValidationPipe` globally. Now bad data gets rejected with a clear error.
🟡 Add `NotFoundException` in GET by ID: if not found, throw `new NotFoundException('Patient not found')`.

Week 4 (Connect to frontend):
🔴 Add CORS: `app.enableCors()` in `main.ts`. Now the Next.js frontend can call this API.
🔴 In the Next.js app from Phase 6 — replace all hardcoded data with real API calls to this NestJS server. Patient list loads from `GET /patients`. Form submits to `POST /patients`.
🟡 Create a Postman collection with all endpoints saved. Export as JSON and commit it to the repo.
🟢 Add a search endpoint: `GET /patients?name=priya` — filters patients by name on the server.

---

### PHASE 8 — `08-POSTGRESQL-PRISMA.md`
**Duration:** 3 weeks
**Goal:** She can design a database schema. Can write SQL. Can connect PostgreSQL to NestJS with Prisma.

**What to teach inline:**
- Why databases: when the server restarts, arrays in memory are gone. A database is permanent storage.
- Analogy: server memory is a whiteboard (fast, erased when power off). Database is a filing cabinet (permanent, survives everything).
- What PostgreSQL is: a relational database. Think Excel — rows and columns. But more powerful and handles millions of rows.
- What a table is (like an Excel sheet), a row is (one record), a column is (one field), a primary key is (the unique ID for each row)
- What a foreign key is: a column that points to the ID of another table (how tables are connected)
- Core SQL to teach with working examples:
  - `SELECT * FROM patients`
  - `SELECT name, age FROM patients WHERE blood_group = 'A+'`
  - `INSERT INTO patients (name, age) VALUES ('Priya', 25)`
  - `UPDATE patients SET age = 26 WHERE id = 1`
  - `DELETE FROM patients WHERE id = 1`
  - Basic `JOIN`: get all appointments with the patient name and doctor name
- What Prisma is: write your database schema in a `.prisma` file using TypeScript-like syntax. Prisma creates the tables and gives you TypeScript functions to query them. No raw SQL needed.
- `schema.prisma` → `prisma migrate dev` → tables created → use `prisma.patient.findMany()` in your service

**Show her the full Prisma schema for Mini Ayurvena:**
```prisma
model Patient {
  id          Int           @id @default(autoincrement())
  name        String
  age         Int
  phone       String        @unique
  bloodGroup  String
  createdAt   DateTime      @default(now())
  appointments Appointment[]
}

model Doctor {
  id             Int           @id @default(autoincrement())
  name           String
  specialization String
  fee            Int
  createdAt      DateTime      @default(now())
  appointments   Appointment[]
}

model Appointment {
  id        Int      @id @default(autoincrement())
  patientId Int
  doctorId  Int
  date      String
  time      String
  status    String   @default("PENDING")
  patient   Patient  @relation(fields: [patientId], references: [id])
  doctor    Doctor   @relation(fields: [doctorId], references: [id])
}
```
Explain every line.

**Tasks:**
Week 1:
🔴 Install PostgreSQL. Open pgAdmin (or psql in terminal). Create a database called `mini_ayurvena`.
🔴 Write SQL to create the 3 tables manually (patients, doctors, appointments). Run them.
🔴 Write SQL queries: insert 3 patients, 2 doctors, 5 appointments. Query all appointments with patient and doctor name using JOIN.
🔴 Design the schema on paper first — draw the 3 tables and the arrows between them.

Week 2:
🔴 `npm install prisma @prisma/client` in the NestJS project. `npx prisma init`.
🔴 Write `schema.prisma` with the 3 models. Run `npx prisma migrate dev --name init`.
🔴 Replace in-memory array in `PatientsService` with real Prisma calls: `prisma.patient.findMany()`, `prisma.patient.create()`, etc.
🔴 Do the same for Doctors and Appointments services.

Week 3:
🔴 Write `prisma/seed.ts` — inserts 5 patients, 3 doctors, 10 appointments. Run with `npx prisma db seed`.
🔴 Restart the server. Confirm data is still there (it was in PostgreSQL, not in memory).
🟡 Add a JOIN query in the Appointments service — when returning appointments, include patient name and doctor name.
🟡 Add a `@unique` constraint on patient phone number. Test that duplicate phone gets rejected.
🟢 Add a search in the Patients service: `prisma.patient.findMany({ where: { name: { contains: searchTerm } } })`.

---

### PHASE 9 — `09-FULLSTACK-PROJECT.md`
**Duration:** 3 weeks
**Goal:** Everything is wired up. The app is deployed. It's live. She shares the URL.

**What to teach inline:**
- What "full stack" means: you built all three layers. Frontend + backend + database.
- How they talk to each other: Browser → Next.js → NestJS API → PostgreSQL → back up the chain
- What deployment means: putting your app on a server that's always on so anyone can visit it
- Where to deploy:
  - **Vercel** (frontend — Next.js): free, automatic, connected to GitHub
  - **Railway** (backend + database — NestJS + PostgreSQL): free tier, easy setup
- What environment variables are: secret values you don't put in code. Database URLs, API keys.

**Tasks:**
Week 1 (wire everything locally):
🔴 Make sure all 4 pages in Next.js call the correct NestJS endpoints (not hardcoded data).
🔴 Make sure all NestJS endpoints query PostgreSQL via Prisma.
🔴 Test the full flow end to end locally: add a patient on the frontend → see it appear → restart server → it's still there (in DB).
🟡 Add `.env` file to NestJS with `DATABASE_URL`. Add `.env.local` to Next.js with `NEXT_PUBLIC_API_URL=http://localhost:3001`. Neither is committed to git (add to `.gitignore`).

Week 2 (deploy):
🔴 Deploy PostgreSQL on Railway. Copy the connection string.
🔴 Deploy NestJS on Railway. Set `DATABASE_URL` as environment variable on Railway.
🔴 Deploy Next.js on Vercel. Set `NEXT_PUBLIC_API_URL` to the Railway backend URL.
🔴 Run seed file on production database.
🟡 Test the live app — book an appointment using the real live URL. Confirm it shows up.

Week 3 (polish + submit):
🔴 Fix any bugs from deployment. (There will be bugs. That's normal. Debug them.)
🔴 Add a loading spinner (Tailwind animate-spin or shadcn Spinner) to every page that fetches data.
🔴 Test on mobile — does it look okay on a phone screen?
🟡 Write a README.md in the project root explaining what the app is and how to run it locally.
🟢 Record a 2-minute Loom video showing the app working end to end. Share with Shivaganesh.

**Final output:** Live URL of Mini Ayurvena + GitHub repo link.

---

## WHAT FREEBUFF MUST NEVER DO

- Send her to another site to learn the core concept (FCC, MDN, YouTube) without teaching it inline first
- Use a technical term without immediately explaining it
- Write a task without telling her what the output looks like when it works
- Write a task without giving a starting skeleton or freebuff rescue prompt
- Skip the "before you move on" checklist
- Skip the git commit instructions at the end
- Combine two technologies in one phase

## WHAT FREEBUFF MUST ALWAYS DO

- Write the core teaching content inline in the file — not as a link
- Give working code examples for every concept
- Give her the starter skeleton for every task (she fills it in, not writes from scratch)
- Label every task 🔴 🟡 🟢
- End every file with the checklist + git instructions + next phase teaser
- Write in a tone that is warm, direct, a little funny — never dry or textbook
- Make every project connect to Mini Ayurvena (the hospital app)
- Include a "stuck? ask freebuff exactly this:" prompt for every task
