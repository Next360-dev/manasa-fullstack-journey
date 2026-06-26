# Master Plan — What Freebuff Must Build

## Context
- Student: Manasa (complete beginner, zero coding experience)
- Mentor: Shivaganesh (her senior dev)
- Primary learning source: FreeCodeCamp (freecodecamp.org)
- AI help tool: freebuff (she uses this to get unstuck while doing tasks)
- Language level: Explain everything like a smart 10th grader. No jargon without explanation.

## Reference Style
Look at the existing training files in this repo for tone and structure reference.
The training files (24HR-JS-TS-BOOTCAMP.md etc.) are for experienced devs.
Manasa's files must be the beginner version of that same style.

---

## Rules for Every File Freebuff Creates

### Structure of Each File (follow this exactly)
1. **What is [technology]?** — Start with a real-world analogy. One paragraph. No jargon.
2. **Why do you need to learn this?** — Real reason. How it connects to the final goal (building Ayurvena-style apps).
3. **How does it work?** — Core concepts explained simply. Use examples.
4. **FreeCodeCamp** — Exact course name and section to complete BEFORE starting tasks.
5. **Week-by-week Tasks** — Broken by week. Each task labeled:
   - 🔴 MUST DO — cannot skip
   - 🟡 SHOULD DO — important, do this week
   - 🟢 BONUS — only if finished early
6. **Projects to Build** — Every phase ends with building something real.
7. **What you must know before moving on** — Checklist of concepts she must understand.
8. **How to submit** — Git add, commit, push instructions.
9. **Next phase link** — Bottom of every file.

### Writing Rules
- Write like you're talking to her directly ("you", not "the student")
- Every technical term must be explained the first time it appears
- Use analogies from real life (restaurant, house, phone, school etc.)
- No walls of text — use headers, bullet points, short paragraphs
- Remind her in every file: use freebuff to get unstuck, but understand what you're building
- Remind her in every file: commit after every task, not at the end

---

## Phase Plans

---

### PHASE 0 — 00-SETUP-GIT-GITHUB.md
**Duration:** 1 week
**Goal:** Manasa can set up her machine, use the terminal, understand Git and GitHub, push her first file.

**What to explain:**
- What is a terminal / command line (it's like talking to the computer directly)
- What is VS Code (the tool where you write code)
- What is Git (save system for code — like saving a game checkpoint)
- What is GitHub (Google Drive for code — stores it online)
- Why developers use both every single day

**Tools to install (step by step):**
- VS Code → https://code.visualstudio.com
- Git → https://git-scm.com
- Node.js LTS → https://nodejs.org
- Create GitHub account → https://github.com

**FreeCodeCamp:** No course. Use https://learngitbranching.js.org (finish first 4 levels)

**Core Git commands to learn:**
- git clone, git branch, git checkout, git status, git add, git commit, git push, git pull, git log

**Tasks:**
🔴 Install all tools and verify with `git --version` and `node --version`
🔴 Create GitHub account, send username to Shivaganesh
🔴 Clone this repo, create branch called `manasa`, push first file `about-me.md`
🔴 Practice the 6 core commands daily until they are muscle memory
🟡 Finish all 4 levels on learngitbranching.js.org
🟢 Create a README.md describing this journey

**Output:** `about-me.md` pushed to `manasa` branch on GitHub

---

### PHASE 1 — 01-HTML.md
**Duration:** 2 weeks
**Goal:** Manasa can build any webpage structure from scratch without help.

**What to explain:**
- HTML is the skeleton of a webpage (house structure analogy — walls, rooms, doors)
- What a tag is, what an element is, what an attribute is
- Block vs inline elements
- Semantic HTML and why it matters

**FreeCodeCamp:**
- Responsive Web Design → "Learn HTML by Building a Cat Photo App" (complete all steps)
- Responsive Web Design → "Learn HTML Forms by Building a Registration Form" (complete all steps)

**Core concepts:** h1-h6, p, a, img, ul, ol, li, div, span, form, input, button, table, header, nav, main, section, article, footer

**Tasks:**
🔴 Finish Cat Photo App on FCC
🔴 Finish Registration Form on FCC
🔴 Build `01-html/my-profile.html` — name, photo, about me, skills list, weekly schedule table, contact section
🔴 Build `01-html/hospital-home.html` — hospital name, nav bar, departments list, doctors table (name/specialization/days), appointment form
🟡 Add semantic tags throughout (header, nav, main, section, footer)
🟡 Link two pages together using anchor tags
🟢 Build a quiz page with 3 questions using radio buttons

**Output:** Personal profile page + Hospital homepage

---

### PHASE 2 — 02-CSS-TAILWIND.md
**Duration:** 2 weeks
**Goal:** Manasa can style any HTML page, use Flexbox, make it mobile-friendly, use Tailwind CSS.

**What to explain:**
- CSS is the paint and decoration of a house (the HTML built the structure)
- What a selector is, what a property is, what a value is
- The box model (every element is a box — margin, border, padding, content)
- Flexbox (arranging things in rows and columns)
- Responsive design (page adapts to phone and desktop)
- What Tailwind CSS is (pre-made CSS classes so you write less CSS)

**FreeCodeCamp:**
- Responsive Web Design → "Learn Basic CSS by Building a Cafe Menu"
- Responsive Web Design → "Learn CSS Colors by Building a Set of Colored Markers"
- Responsive Web Design → "Learn the CSS Box Model by Building a Rothko Painting"
- Responsive Web Design → "Learn CSS Flexbox by Building a Photo Gallery"
- Responsive Web Design → "Learn Responsive Web Design by Building a Piano"

**Core concepts:** selectors, colors, fonts, box model, flexbox, grid, media queries, Tailwind utility classes

**Tasks:**
🔴 Complete all 5 FCC sections above
🔴 Style `my-profile.html` from Phase 1 with a CSS file — colors, fonts, spacing
🔴 Build `02-css/doctor-cards.html` — 3 doctor cards in a row using Flexbox (photo, name, specialization, fee)
🔴 Make the hospital homepage fully styled — professional colors, styled nav, styled form, styled table
🟡 Install Tailwind via CDN and rebuild the doctor cards using Tailwind classes only
🟡 Add media queries — page must look good on mobile too
🟢 Add a hover animation on doctor cards

**Output:** Fully styled hospital homepage + doctor cards layout

---

### PHASE 3 — 03-JAVASCRIPT.md
**Duration:** 6 weeks
**Goal:** Manasa understands programming logic, can manipulate the webpage, fetch data from an API.

**What to explain:**
- JavaScript is the brain of the website (HTML = skeleton, CSS = skin, JS = brain)
- What a variable is, what a function is, what an array is, what an object is
- How JavaScript runs in the browser
- What the DOM is (Document Object Model — JS can read and change the HTML)
- What an API is (a way to get data from another server)
- What async/await is (waiting for something to finish before continuing)

**FreeCodeCamp:** JavaScript Algorithms and Data Structures (complete full certification — all sections)

**Week breakdown:**
- Week 1-2: Variables, functions, arrays, objects, loops, conditions
- Week 3-4: DOM manipulation, events, making the page interactive
- Week 5-6: Fetch API, async/await, Promises, error handling

**Tasks week by week:**
Week 1-2:
🔴 Complete FCC JS sections: Basic JavaScript + ES6
🔴 Build `03-javascript/calculator.js` — add, subtract, multiply, divide functions
🔴 Build `03-javascript/patient-search.js` — array of patients, search by name, filter by blood group, sort by age

Week 3-4:
🔴 Complete FCC JS sections: Regular Expressions + Debugging + Data Structures
🔴 Build `03-javascript/todo-app/` — add task, complete task, delete task (DOM manipulation, no framework)
🔴 Build `03-javascript/patient-filter/` — live search bar that filters a patient list as you type

Week 5-6:
🔴 Complete FCC JS sections: Functional Programming + Algorithm Scripting
🔴 Build `03-javascript/weather-app/` — fetch weather from Open-Meteo API (free, no key needed), display on page
🔴 Build `03-javascript/appointment-app/` — patient list + doctor list + book appointment (full JS app, no backend)
🟡 Add error handling (try/catch) to all fetch calls
🟢 Add local storage so todo list survives page refresh

**Output:** Calculator + Todo App + Patient Filter + Weather App + Appointment App

---

### PHASE 4 — 04-TYPESCRIPT.md
**Duration:** 3 weeks
**Goal:** Manasa understands TypeScript and can convert JavaScript code to TypeScript.

**What to explain:**
- TypeScript is JavaScript with a safety net
- Analogy: JS is like driving without a seatbelt. TS is the same car with a seatbelt — same speed, safer.
- What a type is, what an interface is, what an enum is
- Why the entire Ayurvena project uses TypeScript (catches bugs before they happen)
- TypeScript compiles down to JavaScript — the browser still runs JS

**FreeCodeCamp:** No dedicated TS course. Use official TypeScript docs: https://www.typescriptlang.org/docs/handbook/intro.html
Read: The TypeScript Handbook (Basics → Everyday Types → Functions → Object Types → Generics)

**Core concepts:** string, number, boolean, arrays, interfaces, types, enums, generics, optional fields, type guards

**Tasks:**
Week 1:
🔴 Install TypeScript globally: `npm install -g typescript`
🔴 Rewrite `calculator.js` from Phase 3 in TypeScript with proper types
🔴 Rewrite `patient-search.js` with interfaces for Patient object

Week 2:
🔴 Create `04-typescript/hospital-types.ts` — define interfaces for Patient, Doctor, Appointment, Hospital
🔴 Create functions using those interfaces — registerPatient, bookAppointment, cancelAppointment
🟡 Add enums for BloodGroup, AppointmentStatus, DoctorSpecialization

Week 3:
🔴 Learn generics — create a generic ApiResponse<T> interface
🔴 Build `04-typescript/api-simulation.ts` — typed async functions simulating hospital API calls
🟢 Add utility types (Partial, Required, Pick, Omit) to the hospital types

**Output:** Full typed hospital model system in TypeScript

---

### PHASE 5 — 05-PYTHON.md
**Duration:** 3 weeks
**Goal:** Manasa can write Python scripts, automate tasks, and understand why Python is useful alongside JS.

**What to explain:**
- Python is a simpler, cleaner programming language
- Analogy: If JavaScript is a Swiss army knife (does everything in the browser), Python is a kitchen knife (great for scripts, data, automation, AI)
- Why developers use Python: automation, data processing, backend APIs (FastAPI), scripting, AI/ML
- Python syntax vs JavaScript syntax — same concepts, different spelling

**FreeCodeCamp:** Scientific Computing with Python (complete first 5 projects)

**Core concepts:** variables, functions, lists, dictionaries, loops, conditions, file reading, classes, pip packages

**Tasks:**
Week 1:
🔴 Install Python → https://python.org
🔴 Complete FCC Python: "Learn String Manipulation by Building a Cipher"
🔴 Complete FCC Python: "Learn How to Work with Numbers and Strings by Implementing the Luhn Algorithm"
🔴 Build `05-python/patient_manager.py` — add, search, list, delete patients using a list of dictionaries

Week 2:
🔴 Complete FCC Python: "Learn Lambda Functions by Building an Expense Tracker"
🔴 Build `05-python/hospital_report.py` — read a CSV file of patients, calculate average age, count by blood group, write report to a new file
🟡 Build `05-python/appointment_checker.py` — check if a time slot is available given a list of existing appointments

Week 3:
🔴 Complete FCC Python: "Learn Python Classes by Building a Sudoku Solver"
🔴 Build `05-python/hospital_classes.py` — Patient class, Doctor class, Appointment class with methods
🟡 Install requests library (`pip install requests`), call a public API from Python, print the result
🟢 Build a simple CLI tool that takes patient name as input and shows their info

**Output:** Patient manager script + Hospital report generator + Python hospital classes

---

### PHASE 6 — 06-REACT-NEXTJS.md
**Duration:** 5 weeks
**Goal:** Manasa can build a multi-page web app using React and Next.js, fetch real data, manage state.

**What to explain:**
- React is a way to build UIs with reusable blocks called components
- Analogy: LEGO blocks — each piece (component) is built once, used everywhere
- Why React exists — building UIs with plain JS becomes a mess in big apps
- What Next.js is — React with superpowers (routing, server rendering, better performance)
- Why Ayurvena uses Next.js for the web panels

**FreeCodeCamp:** Front End Development Libraries → React section (complete all)

**Core concepts:** components, props, state, useState, useEffect, event handlers, conditional rendering, lists and keys, React Router, API calls from React, Next.js App Router, layouts, pages

**Tasks:**
Week 1-2:
🔴 Complete FCC React section
🔴 Create React app using Vite: `npm create vite@latest`
🔴 Build `06-react/components/` — PatientCard, DoctorCard, AppointmentCard as separate components
🔴 Build a Patient List page — map over array of patients, render PatientCard for each

Week 3:
🔴 Add useState — search bar that filters the patient list live
🔴 Add useEffect — fetch patients from JSONPlaceholder API on page load
🟡 Add a form component to add a new patient to the list

Week 4-5:
🔴 Switch to Next.js: `npx create-next-app@latest`
🔴 Build `06-nextjs/` — Hospital Management UI with pages:
  - `/` — dashboard with total patients, total doctors, total appointments count
  - `/patients` — patient list with search
  - `/doctors` — doctor list
  - `/appointments` — appointment booking form
🔴 Add Tailwind CSS to Next.js project (it comes by default with create-next-app)
🟡 Add shadcn/ui components — use Button, Card, Input, Table from shadcn
🟢 Add loading states and error states to all fetch calls

**Output:** Full Hospital Management UI in Next.js + Tailwind + shadcn

---

### PHASE 7 — 07-NODEJS-NESTJS.md
**Duration:** 4 weeks
**Goal:** Manasa can build a REST API with NestJS, understand how a server works, test with Postman.

**What to explain:**
- Node.js is JavaScript running on the server (not in the browser)
- Analogy: JavaScript was always in the browser (customer side). Node.js moved it to the kitchen (server side).
- What Express is — a simple way to handle requests in Node.js
- What NestJS is — Express with structure (the Ayurvena project uses this)
- What a REST API is — a set of URLs that return or accept data
- What GET, POST, PUT, DELETE mean
- What Postman is — a tool to test your API without building a frontend

**FreeCodeCamp:** Back End Development and APIs (complete full certification)

**Core concepts:** server, request, response, routes, controllers, services, modules, DTOs, middleware, HTTP methods, JSON, Postman

**Tasks:**
Week 1:
🔴 Complete FCC Backend sections: Managing Packages with NPM + Basic Node + Express
🔴 Build a simple Express server with 3 routes: GET /patients, POST /patients, DELETE /patients/:id
🔴 Test all routes in Postman

Week 2:
🔴 Complete FCC Backend sections: MongoDB + Mongoose (skip MongoDB, focus on API structure patterns)
🔴 Install NestJS: `npm install -g @nestjs/cli` → `nest new hospital-api`
🔴 Build Patient module in NestJS — controller, service, module
🔴 Endpoints: GET /patients, GET /patients/:id, POST /patients, PUT /patients/:id, DELETE /patients/:id

Week 3:
🔴 Build Doctor module — same pattern as Patient
🔴 Build Appointment module — POST /appointments (takes patientId + doctorId + date + time)
🟡 Add DTOs with validation using class-validator
🟡 Add basic error handling (NotFoundException, BadRequestException)

Week 4:
🔴 Test all endpoints in Postman — create a Postman collection with all requests saved
🔴 Connect the Next.js frontend from Phase 6 to this NestJS API
🟡 Add CORS so the frontend can call the backend
🟢 Add a search endpoint — GET /patients?name=rahul

**Output:** Full Hospital REST API in NestJS + Postman collection + connected to Next.js frontend

---

### PHASE 8 — 08-POSTGRESQL-PRISMA.md
**Duration:** 3 weeks
**Goal:** Manasa can design a database schema, write SQL queries, and connect PostgreSQL to NestJS using Prisma.

**What to explain:**
- A database is a permanent storage room — when the server restarts, data saved in DB survives
- Analogy: RAM is like a whiteboard (fast but erased when power goes off). A database is a notebook (slower but permanent).
- What PostgreSQL is — the most powerful free relational database (Ayurvena uses this)
- What a table is, what a row is, what a column is
- What a primary key and foreign key are
- What Prisma is — a tool that lets you talk to the database using TypeScript instead of raw SQL

**FreeCodeCamp:** Relational Database certification → complete first 3 projects

**Core concepts:** tables, rows, columns, primary key, foreign key, relations, SELECT, INSERT, UPDATE, DELETE, JOIN, Prisma schema, migrations, Prisma Client

**Tasks:**
Week 1:
🔴 Install PostgreSQL → https://postgresql.org
🔴 Complete FCC Relational DB: "Learn Relational Databases by Building a Mario Database"
🔴 Complete FCC Relational DB: "Learn Bash Scripting by Building Five Programs"
🔴 Design the hospital schema on paper first:
  - patients table (id, name, age, phone, blood_group, created_at)
  - doctors table (id, name, specialization, fee, created_at)
  - appointments table (id, patient_id, doctor_id, date, time, status)
🔴 Create these tables in PostgreSQL and write basic SQL queries

Week 2:
🔴 Install Prisma in the NestJS project from Phase 7
🔴 Write the same schema in `schema.prisma`
🔴 Run `prisma migrate dev` — creates the tables automatically
🔴 Replace all in-memory arrays in NestJS services with Prisma database calls

Week 3:
🔴 Write a seed file — insert 5 patients, 3 doctors, 10 appointments
🔴 Test that data persists after restarting the server
🟡 Add a JOIN query — get appointments with patient name and doctor name included
🟢 Add database indexes on frequently searched fields (name, phone)

**Output:** Hospital database in PostgreSQL connected to NestJS API via Prisma

---

### PHASE 9 — 09-FULLSTACK-PROJECT.md
**Duration:** 3 weeks
**Goal:** Connect everything. Build and deploy a complete full stack hospital app — live on the internet.

**What to explain:**
- Full stack means you built all three parts: frontend + backend + database
- How they talk to each other (React calls NestJS API, NestJS talks to PostgreSQL)
- What deployment means — putting your app on the internet so anyone can visit it
- Where to deploy: Vercel (frontend), Railway (backend + database) — both free

**No FreeCodeCamp.** This is all building.

**The Project: Mini Ayurvena**
A simplified version of the hospital system:

Frontend (Next.js on Vercel):
- Dashboard — patient count, doctor count, appointment count
- Patients page — list, search, add new patient
- Doctors page — list, add new doctor
- Appointments page — book appointment, see all appointments

Backend (NestJS on Railway):
- Patient CRUD API
- Doctor CRUD API
- Appointment API
- CORS configured for Vercel frontend URL

Database (PostgreSQL on Railway):
- patients, doctors, appointments tables
- Prisma managing all queries

**Tasks:**
Week 1:
🔴 Wire up the full stack locally — Next.js calls NestJS which reads from PostgreSQL
🔴 Make sure all 4 pages work end to end
🔴 Add environment variables (.env) — never hardcode database URL or API URL
🟡 Add basic form validation on the frontend

Week 2:
🔴 Deploy PostgreSQL on Railway
🔴 Deploy NestJS backend on Railway — connect to the Railway PostgreSQL
🔴 Deploy Next.js frontend on Vercel — set the backend URL as an environment variable
🟡 Run the seed file on the production database

Week 3:
🔴 Test the live app — book an appointment on the live URL end to end
🔴 Fix any deployment bugs
🟡 Add a loading spinner while data is fetching
🟢 Share the live URL with Shivaganesh for review

**Output:** A live, deployed full stack hospital management app on the internet

---

## What Freebuff Must NOT Do
- Do not skip the "What is this?" explanation section
- Do not skip the real-world analogy at the start of each file
- Do not use jargon without explaining it
- Do not write tasks without the 🔴 🟡 🟢 labels
- Do not forget the "What you must know before moving on" checklist at the end of each file
- Do not forget the git submit instructions at the end of each file
- Do not mix technologies in one phase — one phase = one technology only
