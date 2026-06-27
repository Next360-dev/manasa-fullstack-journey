# 🏆 Manasa's Full-Stack Journey — Progress Tracker

> **From zero to production-grade developer.** Check off each phase as you complete it.

---

## 📊 OVERVIEW

| Phase | Skill | Duration | Level | Status |
|-------|-------|----------|-------|--------|
| **00** | Setup, Git & GitHub | 1 week | Beginner | ⬜ |
| **01** | HTML | 2 weeks | Beginner | ⬜ |
| **02** | CSS & Tailwind | 2 weeks | Beginner | ⬜ |
| **03** | JavaScript | 6 weeks | Intermediate | ⬜ |
| **04** | TypeScript | 3 weeks | Intermediate | ⬜ |
| **05** | Python | 3 weeks | Intermediate | ⬜ |
| **06** | React & Next.js | 5 weeks | Intermediate | ⬜ |
| **07** | Node.js & NestJS | 4 weeks | Intermediate | ⬜ |
| **08** | PostgreSQL & Prisma | 3 weeks | Intermediate | ⬜ |
| **09** | Deployment (Ship It) | 3 weeks | Intermediate | ⬜ |
| **10** | Authentication & AuthZ | 3 weeks | Advanced | ⬜ |
| **11** | Testing & QA | 3 weeks | Advanced | ⬜ |
| **12** | Security & Production | 2 weeks | Advanced | ⬜ |
| **13** | Advanced Features & DevOps | 2 weeks | Advanced | ⬜ |
| | **TOTAL** | **~39 weeks (~10 months)** | | |

---

## 🎯 PHASE-BY-PHASE CHECKLIST

Check off each task when you've completed the phase.

### 📁 Phase 0 — Setup, Git & GitHub (Week 1)
- [ ] Installed: VS Code, Git, Node.js
- [ ] Practiced terminal navigation (`cd`, `ls`, `mkdir`, `pwd`)
- [ ] Created GitHub account
- [ ] Cloned the repo and created your `manasa` branch
- [ ] Pushed `about-me.md` to GitHub
- [ ] Ran the 6 core Git commands from memory
- [ ] Installed VS Code extensions (Prettier, ESLint, GitLens, Live Server)
- [ ] Created `README.md` for your journey

### 🏗️ Phase 1 — HTML (Weeks 2-3)
- [ ] Built a personal profile page with semantic HTML
- [ ] Built the hospital homepage (`hospital-home.html`)
- [ ] Added a table, form, navigation, and footer
- [ ] Linked pages together (profile ↔ hospital)
- [ ] Added form validation attributes
- [ ] Built a quiz page with `<details>`/`<summary>`
- [ ] Added SEO meta tags and Open Graph tags
- [ ] Understood ARIA accessibility basics

### 🎨 Phase 2 — CSS & Tailwind (Weeks 4-5)
- [ ] Created `style.css` and linked to HTML pages
- [ ] Styled the profile page (header, cards, table, form)
- [ ] Built 3 doctor cards with Flexbox
- [ ] Styled the hospital homepage
- [ ] Rebuilt doctor cards with Tailwind only
- [ ] Added media queries for mobile
- [ ] Added hover effects (lift, shadow transitions)
- [ ] Understood the box model (content → padding → border → margin)

### ⚡ Phase 3 — JavaScript (Weeks 6-11)
**Block 1 — Fundamentals:**
- [ ] Built a calculator (`add`, `subtract`, `multiply`, `divide`)
- [ ] Patient search functions (`searchByName`, `filterByBloodGroup`, `sortByAge`)
- [ ] Grade checker with edge case handling

**Block 2 — DOM:**
- [ ] Todo app (add, complete, delete tasks)
- [ ] Patient filter page (live search filtering)
- [ ] Counter app
- [ ] Understood closures, event delegation, debounce/throttle

**Block 3 — Fetch:**
- [ ] Weather app with real API data
- [ ] Appointment booking app
- [ ] Added localStorage to the todo app
- [ ] Quiz app with score tracking

### 🔷 Phase 4 — TypeScript (Weeks 12-14)
- [ ] Rewrote calculator with TypeScript types
- [ ] Typed patient interface and search
- [ ] Hospital type definitions (interfaces + enums)
- [ ] Typed hospital functions (CRUD operations)
- [ ] Generic `ApiResponse<T>` interface
- [ ] Utility types: `Omit`, `Partial`
- [ ] Rewrote patient-search in TypeScript
- [ ] Understood discriminated unions, `satisfies`, mapped types

### 🐍 Phase 5 — Python (Weeks 15-17)
- [ ] Patient manager (CLI menu program)
- [ ] Calculator in Python
- [ ] Blood group counter
- [ ] Hospital report from CSV (read, analyze, write report)
- [ ] Appointment conflict checker
- [ ] Hospital classes (Patient, Doctor, Appointment)
- [ ] Fetched weather API in Python with `requests`
- [ ] Patient manager with file persistence (JSON save/load)
- [ ] Understood virtual environments, decorators, generators

### ⚛️ Phase 6 — React & Next.js (Weeks 18-22)
**With Vite:**
- [ ] Set up React + TypeScript project
- [ ] Built PatientCard, DoctorCard, AppointmentCard components
- [ ] Patient list page with responsive grid
- [ ] Search bar with `useState`
- [ ] Fetch patients from API with loading/error states
- [ ] Add patient form (controlled form)

**With Next.js:**
- [ ] Set up Next.js with TypeScript + Tailwind
- [ ] Built 4 pages (Dashboard, Patients, Doctors, Appointments)
- [ ] Built shared Navbar with `Link` component
- [ ] Added shadcn/ui components
- [ ] Loading skeletons

### 🗄️ Phase 7 — NestJS (Weeks 23-26)
- [ ] Express warm-up server (GET, POST, DELETE)
- [ ] Tested all routes in Postman
- [ ] Set up NestJS project
- [ ] Built Patient module (Controller + Service)
- [ ] Built Doctor module
- [ ] Built Appointment module
- [ ] Added DTOs with `class-validator`
- [ ] Added `NotFoundException` handling
- [ ] Enabled CORS
- [ ] Connected Next.js frontend to NestJS backend
- [ ] Exported Postman collection
- [ ] Search endpoint (`GET /patients?name=...`)

### 🗃️ Phase 8 — PostgreSQL & Prisma (Weeks 27-29)
- [ ] Installed PostgreSQL and created a database
- [ ] Created tables with SQL (patients, doctors, appointments)
- [ ] Drew the ER diagram on paper
- [ ] Set up Prisma in the NestJS project
- [ ] Wrote Prisma schema (3 models with relations)
- [ ] Ran first migration
- [ ] Replaced in-memory array with Prisma in PatientsService
- [ ] Replaced Doctors and Appointments services
- [ ] Created seed file and ran it
- [ ] Verified data persistence (restart server — data survives)
- [ ] Added JOIN queries (include patient + doctor on appointments)
- [ ] Tested unique constraint on phone
- [ ] Added search with case-insensitive filter

### 🚀 Phase 9 — Deployment (Weeks 30-32)
- [ ] Verified full flow works locally (Next.js ↔ NestJS ↔ PostgreSQL)
- [ ] Environment variables set up properly (`.env` not committed)
- [ ] Replaced hardcoded URLs with env vars
- [ ] Deployed PostgreSQL on Railway
- [ ] Deployed NestJS on Railway
- [ ] Deployed Next.js on Vercel
- [ ] Ran seed on production database
- [ ] Tested the live app end to end
- [ ] Fixed deployment bugs (CORS, DB connection, Prisma client)
- [ ] Added loading states to every page
- [ ] Tested on mobile
- [ ] Wrote a README.md
- [ ] Recorded a demo video (optional)

### 🔐 Phase 10 — Authentication (Weeks 33-35)
- [ ] Added User model to Prisma schema
- [ ] Created signup API endpoint (bcrypt, JWT)
- [ ] Set up NextAuth.js with CredentialsProvider
- [ ] Added login/logout to Navbar
- [ ] Protected pages with middleware
- [ ] Add NextAuth SessionProvider wrapper
- [ ] Added NestJS JWT auth guard
- [ ] Role-based UI (show/hide based on role)
- [ ] Added Google Sign-in
- [ ] Role-based NestJS guard (`RolesGuard`)
- [ ] User-specific data filtering
- [ ] Signup form UI

### 🧪 Phase 11 — Testing (Weeks 36-38)
- [ ] Set up Jest in NestJS
- [ ] Wrote tests for PatientsService (CRUD + edge cases)
- [ ] Wrote tests for DoctorsService
- [ ] Wrote tests for AppointmentsService
- [ ] Set up React Testing Library in Next.js
- [ ] Tested PatientCard and DoctorCard components
- [ ] Tested login form (including error state)
- [ ] Tested Navbar auth state
- [ ] Wrote Playwright E2E test for booking flow
- [ ] Set up GitHub Actions CI pipeline
- [ ] Tested appointment conflict checker
- [ ] Set up test coverage reporting

### 🛡️ Phase 12 — Security & Production (Weeks 39-40)
- [ ] Added Helmet.js security headers
- [ ] Added rate limiting (stricter on login)
- [ ] Added input sanitization (XSS prevention)
- [ ] Ran `npm audit` and fixed vulnerabilities
- [ ] Enabled HTTPS in production
- [ ] Optimized images with Next.js `Image` component
- [ ] Ran bundle analyzer and optimized
- [ ] Added Suspense + loading skeletons everywhere
- [ ] Added caching (in-memory or Redis)
- [ ] Added database indexes for performance
- [ ] Ran Lighthouse audit (90+ on all categories)

### 🔧 Phase 13 — Advanced & DevOps (Weeks 41-42)
- [ ] Added WebSocket notifications (Socket.io)
- [ ] Showed toast notifications on new appointments
- [ ] File upload with Cloudinary
- [ ] Added pagination (load more patients)
- [ ] Created Dockerfile for both apps
- [ ] Created `docker-compose.yml` (PostgreSQL + API + Frontend)
- [ ] Set up GitHub Actions deploy pipeline
- [ ] Set up Sentry error tracking
- [ ] Created health check endpoint
- [ ] Set up Uptime Robot monitoring
- [ ] Created `ROLLBACK.md` guide
- [ ] Recorded the final demo video

---

## 🛠️ TECH STACK SUMMARY

| Layer | Technology | Phase |
|-------|-----------|-------|
| **Editor** | VS Code | 0 |
| **Version Control** | Git + GitHub | 0 |
| **Package Manager** | npm | 0 |
| **Frontend (HTML)** | Semantic HTML5, ARIA | 1 |
| **Styling** | CSS3, Flexbox, Grid, Tailwind CSS | 2 |
| **Frontend Language** | JavaScript (ES6+) | 3 |
| **Typed Language** | TypeScript | 4 |
| **Scripting** | Python | 5 |
| **Frontend Framework** | React 19 + Next.js 15 (App Router) | 6 |
| **UI Library** | shadcn/ui | 6 |
| **Backend Framework** | NestJS | 7 |
| **Database** | PostgreSQL | 8 |
| **ORM** | Prisma | 8 |
| **Deployment (Frontend)** | Vercel | 9 |
| **Deployment (Backend/DB)** | Railway | 9 |
| **Auth** | NextAuth.js, JWT, bcrypt | 10 |
| **Testing** | Jest, React Testing Library, Playwright | 11 |
| **CI/CD** | GitHub Actions | 11 |
| **Security** | Helmet.js, rate limiting, sanitization | 12 |
| **Real-time** | Socket.io | 13 |
| **File Storage** | Cloudinary | 13 |
| **Containers** | Docker, Docker Compose | 13 |
| **Error Tracking** | Sentry | 13 |
| **Monitoring** | Uptime Robot | 13 |

---

## 🏅 MILESTONES & BADGES

| Badge | Milestone | Phase |
|-------|-----------|-------|
| 🖥️ **Terminal Explorer** | Pushed your first file to GitHub | 0 |
| 🏗️ **Page Builder** | Built a complete HTML page with structure | 1 |
| 🎨 **Style Master** | Made a page look good with CSS | 2 |
| ⚡ **Interactive** | Made a page respond to user actions | 3 |
| 🔷 **Type Safe** | Caught a bug before it ran (TypeScript) | 4 |
| 🐍 **Polyglot** | Wrote production code in 2 languages | 5 |
| ⚛️ **React Developer** | Built a real React app with components | 6 |
| 🗄️ **API Builder** | Built a working REST API | 7 |
| 🗃️ **Data Architect** | Designed a database schema + migrations | 8 |
| 🚀 **Shipped!** | Deployed a full-stack app to the internet | 9 |
| 🔐 **Gatekeeper** | Added login, roles, and protected routes | 10 |
| 🧪 **Quality Assured** | CI/CD pipeline with automated tests | 11 |
| 🛡️ **Security Hardened** | Production security and performance | 12 |
| 🏆 **Full-Stack Developer** | All 13 phases complete! 🎉 | 13 |

---

## 📅 ESTIMATED TIMELINE

```
Week  1 ─ Phase 0  ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
Weeks 2-3 ─ Phase 1  ██░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
Weeks 4-5 ─ Phase 2  ████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
Weeks 6-11 ─ Phase 3 ██████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
Weeks 12-14 ─ Phase 4 █████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
Weeks 15-17 ─ Phase 5 ████████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░
Weeks 18-22 ─ Phase 6 ██████████████████████░░░░░░░░░░░░░░░░░░░░░░░
Weeks 23-26 ─ Phase 7 ████████████████████████████░░░░░░░░░░░░░░░░░░
Weeks 27-29 ─ Phase 8 ██████████████████████████████████░░░░░░░░░░░░
Weeks 30-32 ─ Phase 9 ████████████████████████████████████████░░░░░░
Weeks 33-35 ─ Phase 10████████████████████████████████████████████░░░░
Weeks 36-38 ─ Phase 11████████████████████████████████████████████████░░
Weeks 39-40 ─ Phase 12██████████████████████████████████████████████████░░
Weeks 41-42 ─ Phase 13████████████████████████████████████████████████████
```

---

## 🏥 PROJECT THROUGH-LINE: MINI AYURVENA

Every phase builds on the same project. Here's how it evolves:

| Phase | What Mini Ayurvena Gains |
|-------|-------------------------|
| **1** | HTML skeleton — structure, forms, tables |
| **2** | Styling — colors, layout, mobile-friendly |
| **3** | Interactivity — search, filters, data fetching |
| **4** | Types — TypeScript catches bugs before running |
| **5** | Python scripts — data processing, CSV reports |
| **6** | React rebuild — components, routing, state |
| **7** | Backend API — NestJS with real CRUD endpoints |
| **8** | Database — PostgreSQL with Prisma, data persists |
| **9** | Live URL — deployed on Vercel + Railway |
| **10** | Auth — login, signup, roles (admin/doctor/patient) |
| **11** | Tests — automated quality checks, CI pipeline |
| **12** | Security — Helmet, rate limiting, XSS prevention |
| **13** | DevOps — Docker, Sentry, WebSockets, monitoring |

---

## 📝 QUICK REFERENCE — KEY COMMANDS

### Git
```bash
git clone <url>          # Download a repo
git checkout -b <name>   # Create and switch to a branch
git add .                # Stage all changes
git commit -m "msg"      # Save a checkpoint
git push origin <branch> # Upload to GitHub
git pull                 # Download latest from GitHub
git log --oneline        # Show commit history (compact)
```

### npm
```bash
npm init -y               # Create package.json
npm install <pkg>         # Install a package
npm install -D <pkg>      # Install as dev dependency
npm run <script>          # Run a script
npx <command>             # Run a command without installing
```

### Docker
```bash
docker compose up -d      # Start all services in background
docker compose down       # Stop all services
docker compose logs -f    # View live logs
```

### Prisma
```bash
npx prisma migrate dev --name <name>  # Create a migration
npx prisma db seed                    # Run seed file
npx prisma studio                     # Open database GUI
npx prisma generate                   # Regenerate client
```

---

> **Print this page or keep it open.** Check off each phase as you complete it. You've got this! 🚀
