# Manasa Full Stack Journey — GSD Roadmap

## Project Goal
Build a complete self-learning curriculum for a zero-experience beginner (Manasa) to reach full stack developer level in 6-8 months. One technology per phase, no mixing. Task-based, project-driven. FreeCodeCamp is the learning source. Freebuff AI helps her get unstuck and build tasks.

## Curriculum Structure
Each phase = one markdown file. Every file must cover:
1. What is this technology (simple real-world analogy)
2. Why does it exist (real reason, not textbook)
3. How it works (core concepts in plain English)
4. FreeCodeCamp course sections to complete (exact names)
5. Tasks — labeled MUST DO / SHOULD DO / BONUS
6. Projects to build (real, tangible output per phase)
7. What to know before moving to next phase
8. How to submit via git

---

## Phases

| # | Phase | File | Duration | Status |
|---|-------|------|----------|--------|
| 0 | Setup + Git + GitHub | `phase-0-setup-git-github.md` | 2 weeks | ⬜ Not Started |
| 1 | HTML | `phase-1-html.md` | 3 weeks | ⬜ Not Started |
| 2 | CSS | `phase-2-css.md` | 3 weeks | ⬜ Not Started |
| 3 | JavaScript | `phase-3-javascript.md` | 8 weeks | ⬜ Not Started |
| 4 | React | `phase-4-react.md` | 6 weeks | ⬜ Not Started |
| 5 | Node.js + Express | `phase-5-nodejs.md` | 4 weeks | ⬜ Not Started |
| 6 | PostgreSQL | `phase-6-postgresql.md` | 3 weeks | ⬜ Not Started |
| 7 | Full Stack Project | `phase-7-fullstack-project.md` | 3 weeks | ⬜ Not Started |

**Total: ~32 weeks / 8 months**

---

## Phase Goals

### Phase 0 — Setup + Git + GitHub (2 weeks)
**Goal:** Manasa can set up her machine, use VS Code, understand what Git and GitHub are, create a branch, commit and push files confidently.
**Output:** `about-me.md` pushed to her own branch on GitHub.
**FreeCodeCamp:** None. Use https://learngitbranching.js.org
**Key concepts:** terminal, VS Code, git init, clone, branch, add, commit, push, pull, status, log

---

### Phase 1 — HTML (3 weeks)
**Goal:** Manasa understands what HTML is, can build a webpage structure from scratch without help.
**Output:** Personal profile page + Hospital homepage (nav, departments, doctors table, appointment form).
**FreeCodeCamp:** Responsive Web Design → Cat Photo App + Registration Form
**Key concepts:** tags, elements, attributes, semantic HTML, forms, tables, links, images

---

### Phase 2 — CSS (3 weeks)
**Goal:** Manasa can style any HTML page, use Flexbox for layouts, make a page mobile-friendly.
**Output:** Fully styled hospital homepage — responsive, professional color scheme, flexbox doctor cards.
**FreeCodeCamp:** Responsive Web Design → Cafe Menu + Colored Markers + Box Model + Flexbox + Responsive Design
**Key concepts:** selectors, box model, colors, fonts, flexbox, grid, media queries

---

### Phase 3 — JavaScript (8 weeks)
**Goal:** Manasa understands programming logic, can manipulate the DOM, fetch data from an API, handle async code.
**Output (week by week):**
- Week 1-2: Calculator
- Week 3-4: Todo list (DOM manipulation)
- Week 5-6: Patient search + filter (array methods)
- Week 7-8: Hospital appointment booking app (full JS, fetch from mock API)
**FreeCodeCamp:** JavaScript Algorithms and Data Structures (full certification)
**Key concepts:** variables, functions, arrays, objects, loops, conditions, DOM, events, fetch, async/await, promises

---

### Phase 4 — React (6 weeks)
**Goal:** Manasa understands component-based thinking, can build a multi-page React app with state management.
**Output:** Hospital management frontend — patient list, doctor list, appointment booking, all in React.
**FreeCodeCamp:** Front End Development Libraries → React section
**Key concepts:** components, props, state, hooks (useState, useEffect), conditional rendering, lists, forms

---

### Phase 5 — Node.js + Express (4 weeks)
**Goal:** Manasa can build a REST API with Express, understands how a server works, can test with Postman.
**Output:** Hospital API — patient CRUD, doctor CRUD, appointment booking endpoints.
**FreeCodeCamp:** Back End Development and APIs (full certification)
**Key concepts:** Node.js, Express, REST, GET/POST/PUT/DELETE, JSON, middleware, Postman, routing

---

### Phase 6 — PostgreSQL (3 weeks)
**Goal:** Manasa understands relational databases, can write SQL, connect a database to her Express API.
**Output:** Hospital database schema (patients, doctors, appointments tables) + Express API connected to real PostgreSQL.
**FreeCodeCamp:** Relational Database certification → first 3 projects
**Key concepts:** tables, rows, columns, primary key, foreign key, SELECT, INSERT, UPDATE, DELETE, JOIN, pg library

---

### Phase 7 — Full Stack Project (3 weeks)
**Goal:** Manasa connects everything — React frontend + Express backend + PostgreSQL database — and deploys it live.
**Output:** Mini Hospital Management System live on the internet.
- Frontend: React (Vercel)
- Backend: Node.js + Express (Railway)
- Database: PostgreSQL (Railway)
**Key concepts:** CORS, environment variables, deployment, connecting frontend to backend, .env files

---

## Rules for File Authors (Freebuff)

When creating each phase file:

1. **Start with a real-world analogy** — no jargon in the first paragraph
2. **Explain WHY before HOW** — why does this technology exist? what problem does it solve?
3. **FreeCodeCamp first** — always tell her to complete the FCC exercises before starting tasks
4. **Task labels must be used:**
   - 🔴 MUST DO — core, cannot skip
   - 🟡 SHOULD DO — important, do this week
   - 🟢 BONUS — only if finished early
5. **Every phase has a project** — she must build something real, not just do exercises
6. **End every file with:**
   - "What you must know before moving on" checklist
   - Git commit and push instructions
   - Link to next phase
7. **Language rule:** Write as if explaining to a smart 10th grader. No assumed knowledge.
8. **Freebuff note in every file:** Remind Manasa she can use freebuff to get unstuck — but she must understand what she's building, not just copy the output blindly.

---

## State Tracking

Update `STATE.md` when each phase is completed by Manasa.
