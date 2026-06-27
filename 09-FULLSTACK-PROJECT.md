# PHASE 9 — Full Stack Project: Ship It

**Duration:** 3 weeks
**Goal:** Everything is wired up. The app is deployed. It's live. You share the URL.

---

## 📋 WHAT'S IN THIS PHASE

- [Full-Stack Architecture](#concept-1-what-is-full-stack)
- [Deployment Platforms: Vercel + Railway](#concept-2-where-to-deploy)
- [Environment Variables](#concept-3-environment-variables)
- [Deep Dives: CI/CD, Docker, Sentry](#-deep-dive-cicd--automate-everything)
- [Tasks: Wire Locally → Deploy → Polish](#-tasks)
- [Common Errors](#-common-errors--how-to-fix-them)

---

## 🪝 THE HOOK

Everything you've built for the last 8 months has been running on your laptop. Only you can see it. Only you can use it.

That changes this week.

By the end of this phase, Mini Ayurvena will have:
- A real URL you can send to anyone
- A real PostgreSQL database in the cloud
- A real backend API handling requests from anywhere
- A frontend that looks great on both desktop and phone

This is the moment where you go from "learning to code" to "I built something real."

---

## 🧠 THE ANALOGY

Your laptop is your workshop. You've been building a beautiful piece of furniture there.

Deployment is moving that furniture from your workshop into a store window where everyone can see it.

```
Local development = Building in your garage
Deployment = Moving it to a storefront on Main Street
```

---

## 🛠️ THE CORE CONCEPTS

### Concept 1: What is "full stack"?

**Full stack** means you built all three layers:

```
Frontend (Next.js) ─────→ Backend (NestJS) ─────→ Database (PostgreSQL)
   Browser                Server in the cloud         Cloud database
```

- The **frontend** is what users see (your React components)
- The **backend** is the API that provides data (your NestJS endpoints)
- The **database** is where data is stored permanently (your PostgreSQL tables)

Each layer is deployed separately, but they talk to each other over the internet.

---

### Concept 2: Where to deploy

| Layer | Where | Why |
|-------|-------|-----|
| Frontend | **Vercel** | Free, connects to GitHub, auto-deploys on push |
| Backend API | **Railway** | Free tier, easy PostgreSQL setup |
| Database | **Railway** | Same platform as backend — less config |

---

### Concept 3: Environment variables

**Environment variables** are secrets you don't put in your code. Database URLs, API keys, configuration values.

```bash
# In your NestJS .env file (NOT committed to git):
DATABASE_URL="postgresql://user:password@host:5432/dbname"

# In your NextJS .env.local file (NOT committed to git):
NEXT_PUBLIC_API_URL="http://localhost:3001"
```

When you deploy, you set these same variables in the cloud platform's dashboard. Your code reads them the same way, but the values change based on where it's running.

```typescript
// This code works both locally AND in production:
const dbUrl = process.env.DATABASE_URL;
const apiUrl = process.env.NEXT_PUBLIC_API_URL;
```

---

### Concept 4: The deployment flow

```
1. Push code to GitHub
2. Vercel detects the push, builds Next.js, deploys it
3. Railway detects the push, builds NestJS, deploys it
4. Both use environment variables configured in their dashboards
5. Done. Your app is live.
```

---

### 🧠 Deep Dive: CI/CD — Automate Everything

**CI/CD** (Continuous Integration / Continuous Deployment) means: every time you push code, a pipeline runs tests, builds your app, and deploys it automatically.

```
Push to GitHub → Run tests → Build → Deploy to Vercel/Railway
       ↓                                    ↓
If tests fail,   If build fails,         Auto-deploy
no deploy        no deploy               on success
```

**You already have basic CI/CD with Vercel and Railway** — they auto-deploy when you push to main. But let's add tests to the pipeline so broken code never reaches production.

**GitHub Actions — the pipeline runner:**

Create `.github/workflows/ci.yml` in your project:
```yaml
name: CI Pipeline

on:
  push:
    branches: [main, manasa]  # Run on push to these branches

jobs:
  test:
    runs-on: ubuntu-latest

    services:
      # Start a PostgreSQL service for integration tests
      postgres:
        image: postgres:16
        env:
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
          POSTGRES_DB: mini_ayurvena_test
        ports:
          - 5432:5432

    steps:
      - uses: actions/checkout@v4  # Download the code

      - uses: actions/setup-node@v4  # Install Node.js
        with:
          node-version: 20

      - name: Install dependencies
        working-directory: ./hospital-api
        run: npm ci  # Clean install (uses package-lock.json)

      - name: Run Prisma migrations
        working-directory: ./hospital-api
        run: npx prisma migrate deploy
        # migrate deploy = run pending migrations (non-interactive, CI-safe)
        # NOT migrate dev (which creates new migrations and asks questions)
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/mini_ayurvena_test

      - name: Run tests
        working-directory: ./hospital-api
        run: npm test
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/mini_ayurvena_test

      - name: Build
        working-directory: ./hospital-api
        run: npm run build
```

**GitHub workflow explained:**
1. Every push to `main` or `manasa` triggers this pipeline
2. It spins up a temporary PostgreSQL database
3. Downloads your code, installs dependencies, runs migrations
4. Runs tests — if any test fails, the pipeline stops (🚫 no deploy)
5. If all tests pass, builds the app (✅ safe to deploy)

---

### 🧠 Deep Dive: Docker — "It Works on My Machine" No More

**Docker** packages your app with everything it needs to run (Node.js, dependencies, config) into a single container. That container runs identically on your laptop, on a server, anywhere.

```
Without Docker:
"It works on my machine!" → "Oh no, production has a different OS/Node version/library"

With Docker:
Same container everywhere. Every time. No surprises.
```

**Dockerfile for NestJS backend:**
```dockerfile
# Dockerfile in hospital-api/

# Step 1: Use a Node.js base image
FROM node:20-alpine AS builder
# alpine = minimal Linux (~5MB). Keeps the image small.

# Step 2: Set working directory
WORKDIR /app

# Step 3: Copy package files first (Docker caches this layer)
COPY package*.json ./
RUN npm ci
# Only these commands re-run if package.json changes

# Step 4: Copy the rest of the code
COPY . .

# Step 5: Generate Prisma client and build
RUN npx prisma generate
RUN npm run build

# Step 6: Production image (smaller, no dev dependencies)
FROM node:20-alpine AS production
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/prisma ./prisma
COPY package*.json ./

# Step 7: Start the app
EXPOSE 3001
CMD ["node", "dist/main"]
```

**Docker commands you'll use:**
```bash
# Build the image
docker build -t hospital-api .

# Run the container (with environment variables)
docker run -p 3001:3001 --env-file .env hospital-api

# See running containers
docker ps

# Stop a container
docker stop <container-id>
```

**Docker Compose — run everything together:**
Create `docker-compose.yml` in the project root:
```yaml
version: "3.8"

services:
  db:
    image: postgres:16
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: mini_ayurvena
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data  # Persist data between restarts

  api:
    build: ./hospital-api
    ports:
      - "3001:3001"
    environment:
      DATABASE_URL: postgresql://postgres:postgres@db:5432/mini_ayurvena
    depends_on:
      - db  # Wait for PostgreSQL to start first

  frontend:
    build: ./mini-ayurvena
    ports:
      - "3000:3000"
    environment:
      NEXT_PUBLIC_API_URL: http://api:3001
    depends_on:
      - api

volumes:
  pgdata:
```

Now you start everything with one command:
```bash
docker compose up
# Starts PostgreSQL, NestJS, and Next.js
# All connected and talking to each other
```

---

### 🧠 Deep Dive: Monitoring and Error Tracking

Your app is live. People are using it. How do you know if it's working?

**Sentry — catch errors in production:**

```bash
npm install @sentry/nextjs  # For frontend
npm install @sentry/node     # For backend (optional)
```

```typescript
// In your Next.js app, sentry.config.ts:
import * as Sentry from "@sentry/nextjs";

Sentry.init({
  dsn: "https://your-sentry-dsn@sentry.io/project-id",
  tracesSampleRate: 1.0,  // Log every request (lower in production)
  environment: process.env.NODE_ENV,
});

// Now, every unhandled error in your app is automatically captured
// Sentry shows you the stack trace, the user's browser, the exact line that broke
// You get an email when a new error appears
```

**What to monitor in production:**
| What | Why | How |
|------|-----|-----|
| HTTP 5xx errors | Server is crashing | Sentry, Railway logs |
| HTTP 4xx errors | Users hitting wrong URLs | Railway logs |
| Slow responses | Database queries too slow | Railway logs, custom timing |
| CPU/Memory | Server running out of resources | Railway dashboard |
| Uptime | Is the site accessible? | Uptime Robot (free, pings every 5 min) |

**Simple health check endpoint:**
```typescript
// In NestJS — add a health endpoint
@Controller("health")
export class HealthController {
  @Get()
  check() {
    return {
      status: "ok",
      timestamp: new Date().toISOString(),
      uptime: process.uptime(),
    };
  }
}
```

Now set up Uptime Robot (free) to ping `https://your-api.railway.app/health` every 5 minutes. If it goes down, you get an alert.

---

## ✅ MINI CHECK-IN

1. What are the 3 layers of a full-stack app? (Frontend, Backend, Database)
2. What's an environment variable? (A config value set outside your code)
3. What does `NEXT_PUBLIC_API_URL` do? (Tells the frontend where the backend is)

---

## 📋 TASKS

### WEEK 1: Wire Everything Locally

---

### 🔴 Task 1: Make sure the full flow works locally

**What to do:** Run everything together and test end to end.

**Start all 3 services:**

**1. PostgreSQL** — should be running (if you installed it, it's probably running as a service)

**2. NestJS backend:**
```bash
cd hospital-api
npm run start:dev
# Should be running on http://localhost:3001
```

**3. Next.js frontend:**
```bash
cd mini-ayurvena
npm run dev
# Should be running on http://localhost:3000
```

**Full flow test — do this exact sequence:**
1. Open `http://localhost:3000` in Chrome
2. Go to the Patients page → you should see patient cards from the database (seeded data)
3. Go to the Doctors page → you should see doctor cards
4. Go to the Appointments page → book an appointment
5. Check that the new appointment appears
6. Restart the NestJS server → refresh the page → data is still there

**Success condition:** The entire flow works. Adding data on the frontend persists through server restarts.

**Stuck? Ask freebuff:**
> "My Next.js app can't fetch from the NestJS backend. I'm getting this error in the browser console: [paste error]. Both servers are running."

---

### 🟡 Task 2: Set up environment variables properly

**What to do:** Make sure your secrets are in `.env` files that are NOT committed to git.

**NestJS — `.env` at the root of `hospital-api/`:**
```
DATABASE_URL="postgresql://postgres:YOUR_PASSWORD@localhost:5432/mini_ayurvena"
```

**Next.js — `.env.local` at the root of `mini-ayurvena/`:**
```
NEXT_PUBLIC_API_URL=http://localhost:3001
```

**Add these files to `.gitignore`:**

In `hospital-api/.gitignore`:
```
node_modules/
.env
dist/
```

In `mini-ayurvena/.gitignore`:
```
node_modules/
.env.local
.next/
```

**Success condition:** Running `git status` does NOT show `.env` or `.env.local` as changed files.

---

### 🟡 Task 3: Replace hardcoded API URLs with environment variables

**In your Next.js code, replace `http://localhost:3001` with:**
```typescript
const API_URL = process.env.NEXT_PUBLIC_API_URL || "http://localhost:3001";
```

**In each page or component that calls the API:**
```typescript
const response = await fetch(`${API_URL}/patients`);
// Instead of: await fetch("http://localhost:3001/patients");
```

**Why this matters:** When deployed, `NEXT_PUBLIC_API_URL` will point to the Railway URL. Your code works the same everywhere.

---

### WEEK 2: Deploy

---

### 🔴 Task 4: Deploy PostgreSQL on Railway

**What to do:** Create a cloud database.

1. Go to `https://railway.app/` and create an account (GitHub login works)
2. Click "New Project"
3. Select "Provision PostgreSQL"
4. Wait a minute – Railway creates a PostgreSQL database for you
5. Click on the PostgreSQL service → "Connect" tab
6. Copy the **Postgres Connection String** (starts with `postgresql://...`)
7. Save this somewhere — you'll need it in the next step

**Success condition:** A PostgreSQL database is running in the cloud. You have its connection URL.

---

### 🔴 Task 5: Deploy NestJS on Railway

**What to do:** Deploy your backend API.

1. In Railway, click "New Project" → "Deploy from GitHub repo"
2. Select your GitHub repo (select the `hospital-api` folder if your repo has multiple projects)
3. Railway detects it's a Node.js/NestJS project automatically
4. Go to the "Variables" tab and add:
   - Key: `DATABASE_URL`
   - Value: (paste the PostgreSQL connection string from step 4)
5. Go to "Settings" → the "Port" should be 3001
6. Railway deploys automatically

Wait for the deployment to finish (green "Running" status). Click the generated URL — you should see your NestJS app.

**Test it:** Append `/patients` to the Railway URL. You should see patient data from the cloud database. (You'll need to run the seed first — see Task 7.)

**Success condition:** Your NestJS API is accessible at a Railway URL. `GET /patients` returns data.

**Stuck? Ask freebuff:**
> "I deployed my NestJS app on Railway but it's not starting. The logs show: [paste error]. Here's my package.json: [paste key parts]"

---

### 🔴 Task 6: Deploy Next.js on Vercel

**What to do:** Deploy your frontend.

1. Go to `https://vercel.com/` and create an account (GitHub login)
2. Click "Add New" → "Project"
3. Import your GitHub repo (select the `mini-ayurvena` folder)
4. Vercel detects Next.js automatically
5. Add environment variable:
   - Key: `NEXT_PUBLIC_API_URL`
   - Value: (paste your Railway NestJS URL, like `https://hospital-api.up.railway.app`)
6. Click "Deploy"

Wait for deployment (about 1-2 minutes). Vercel gives you a URL like `mini-ayurvena.vercel.app`.

**Success condition:** Your Next.js app is live at a `*.vercel.app` URL. Open it. It works.

**Stuck? Ask freebuff:**
> "I deployed my Next.js app on Vercel but the pages that fetch from my API show errors. The Vercel logs say: [paste log]. My Railway backend URL is: [paste URL]"

---

### 🔴 Task 7: Run seed on the production database

**What to do:** Populate the cloud database with initial data.

```bash
# In your local hospital-api directory, change the .env to point to Railway DB:
DATABASE_URL="postgresql://..."  # ← Paste the Railway connection string

# Run the seed:
npx prisma db seed

# Change .env back to local:
DATABASE_URL="postgresql://postgres:YOUR_PASSWORD@localhost:5432/mini_ayurvena"
```

Or use Railway's web terminal:
1. In Railway, click on your NestJS service
2. Click "Connect" → "Shell" (web terminal)
3. Run: `npx prisma db seed`
4. This runs the seed inside the deployed container

**Success condition:** Open your Vercel URL → data is there. Patients, doctors all loaded from the cloud database.

---

### 🟡 Task 8: Test the live app end to end

**What to do:** Use the LIVE URL (not localhost) to do everything:

1. Open the Vercel URL in Chrome
2. Navigate to all 4 pages
3. Book an appointment
4. Check that the appointment appears
5. Refresh the page — confirm the appointment is still there
6. Open it on your phone — does it look okay?

**Success condition:** The live app works end to end on both desktop and mobile.

---

### WEEK 3: Polish

---

### 🔴 Task 9: Fix deployment bugs

**What to do:** There will be bugs. That's normal. Fix them.

**Common deployment bugs and their fixes:**

**"API not reachable — CORS error"**
- Make sure `app.enableCors()` is in your NestJS `main.ts`
- On Railway, make sure CORS allows the Vercel domain

**"Database connection refused"**
- On Railway, make sure your NestJS service and PostgreSQL service are in the same project
- Check the `DATABASE_URL` environment variable is set correctly

**"Prisma client not generated"**
- In your Railway deploy, add a build command: `npx prisma generate && npm run build`
- The Prisma client must be generated during deployment

**Fix the build command in `hospital-api/package.json`:**
```json
"scripts": {
  "build": "npx prisma generate && nest build",
  "start:prod": "node dist/main"
}
```

**Success condition:** All bugs are fixed. The app runs smoothly on the live URL.

---

### 🔴 Task 10: Add loading states to every page

**What to do:** Every page that fetches data should show a loading spinner.

Use Tailwind's built-in spinner:
```tsx
if (loading) {
  return (
    <div className="flex justify-center items-center py-20">
      <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-blue-600"></div>
    </div>
  );
}
```

**Success condition:** Every page shows a spinner while data loads. No page shows a blank screen.

---

### 🔴 Task 11: Test on mobile

**What to do:** Open the live URL on your phone. Check:
- Does the navigation work?
- Do the cards stack vertically?
- Are buttons big enough to tap?
- Does the form look okay?

**Fixes if something looks bad:**
- Check your media queries are working
- Make sure you used responsive Tailwind classes (`md:grid-cols-2`, `lg:grid-cols-3`)
- Increase padding on mobile for better touch targets

**Success condition:** The app looks reasonable on a phone screen.

---

### 🟡 Task 12: Write a README.md

**What to do:** Create a `README.md` in the project root that explains what the app is and how to run it locally.

```markdown
# Mini Ayurvena 🏥

A full-stack hospital management application built with:
- **Frontend:** Next.js + React + TypeScript + Tailwind CSS
- **Backend:** NestJS + TypeScript
- **Database:** PostgreSQL + Prisma

## Features
- Patient management (view, add, search, delete)
- Doctor directory
- Appointment booking
- Dashboard with stats

## Live URL
[https://mini-ayurvena.vercel.app](your-vercel-url)

## Running Locally

### Prerequisites
- Node.js 20+
- PostgreSQL running locally

### Setup

1. Clone the repo
2. Install backend dependencies:
   \`\`\`bash
   cd hospital-api
   npm install
   npx prisma migrate dev
   npx prisma db seed
   npm run start:dev
   \`\`\`

3. Install frontend dependencies:
   \`\`\`bash
   cd mini-ayurvena
   npm install
   npm run dev
   \`\`\`

4. Open http://localhost:3000

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /patients | List all patients |
| GET | /patients/:id | Get one patient |
| POST | /patients | Create a patient |
| GET | /doctors | List all doctors |
| POST | /appointments | Book an appointment |
```

**Success condition:** A clean README is at the root of your GitHub repo.

---

### 🟢 Task 13: Record a 2-minute video

**What to do:** Record a short Loom video showing the app working end to end.

**What to show:**
1. Open the live URL
2. Navigate through all 4 pages
3. Book an appointment
4. Refresh — data is still there

**Upload:** Send the Loom link to Shivaganesh.

---

## 🏥 THE PROJECT — Mini Ayurvena Is Live

By the end of Phase 9, this is what you've built:

```
🌐 LIVE: https://mini-ayurvena.vercel.app
├── 🎨 Frontend (Next.js + Tailwind + shadcn/ui)
│   ├── Dashboard with stats
│   ├── Patient directory with search
│   ├── Doctor cards grid
│   └── Appointment booking form
│
├── ⚙️ Backend API (NestJS) → railway.app
│   ├── 15+ REST endpoints
│   ├── Input validation
│   └── Error handling
│
└── 🗄️ Database (PostgreSQL + Prisma) → railway.app
    ├── 3 tables with relationships
    ├── Migrations
    └── Seed data
```

## ⚠️ COMMON ERRORS & HOW TO FIX THEM

**Error 1: Railway deployment fails — build error**
```
Error: Could not find package.json
```
**Fix:** Railway doesn't know your NestJS project is in the `hospital-api/` subfolder. In Railway dashboard → Settings → set "Root Directory" to `hospital-api`.

**Error 2: Vercel deployment fails — "Command "npm run build" exited with 1"**
```
Error: Command "npm run build" exited with 1
```
**Fix:** Check the build logs in Vercel dashboard. Common causes: missing environment variables (like `NEXT_PUBLIC_API_URL`), TypeScript errors, or missing dependencies. Fix the issue locally, then push again.

**Error 3: Database connection refused in production**
```
Can't reach database server: `localhost:5432`
```
**Fix:** Your NestJS app is trying to connect to `localhost:5432` (your local PostgreSQL), but in production there's no local PostgreSQL. Set the `DATABASE_URL` environment variable in Railway to point to the Railway PostgreSQL instance.

**Error 4: CORS error in production**
```
Access to fetch at 'https://your-api.railway.app/patients' has been blocked by CORS policy
```
**Fix:** Configure CORS in your NestJS app to allow your Vercel frontend URL. In `main.ts`:
```typescript
app.enableCors({
  origin: process.env.FRONTEND_URL || "http://localhost:3000",
});
```
Then set `FRONTEND_URL` on Railway to your Vercel URL.

**Error 5: "Prisma Client could not be generated" on Railway**
```
Error: Prisma Client could not be generated
```
**Fix:** Add `npx prisma generate` to your build command. In `package.json`:
```json
"build": "npx prisma generate && nest build"
```

---

**You built this. From zero to deployed. In 8 months.**

---

## 📚 WANT TO GO DEEPER?

- **Vercel Docs:** `https://vercel.com/docs` — Deploying Next.js apps
- **Railway Docs:** `https://docs.railway.app/` — Deploying backends and databases
- **Loom:** `https://www.loom.com/` — Record and share quick videos

---

## ✅ BEFORE YOU MOVE ON

- [ ] What are the 3 layers of a full-stack app? (Frontend, Backend, Database)
- [ ] What platform did you use for the frontend? (Vercel)
- [ ] What platform did you use for the backend and database? (Railway)
- [ ] What's an environment variable and why use it? (Config values outside code — different per environment)
- [ ] What does `NEXT_PUBLIC_API_URL` do? (Tells the frontend where the backend is)
- [ ] What's a CORS error and how do you fix it? (Browser blocks cross-origin requests — fix with app.enableCors())
- [ ] What does `npx prisma db seed` do? (Inserts initial data into the database)
- [ ] What does `npx prisma generate` do? (Generates the TypeScript Prisma client)
- [ ] How do you fix "Prisma client not generated" on deployment? (Add it to the build script)
- [ ] Where is your live URL? (https://mini-ayurvena.vercel.app)

---

## 📤 HOW TO SUBMIT

```bash
git add .
git commit -m "phase 9 complete: full stack project deployed live"
git push origin manasa
```

Then:

1. Send the **GitHub repo link** to Shivaganesh
2. Send the **live URL** to Shivaganesh
3. Send the **Loom video link** (if you made one) to Shivaganesh

---

## 🎉 YOU DID IT

10 phases. 8 months. From "what's a variable?" to "my app is live on the internet."

Here's everything you learned:

| Skill | Where |
|-------|-------|
| Setting up a dev environment | Phase 0 |
| HTML — building web page structure | Phase 1 |
| CSS + Tailwind — making it look good | Phase 2 |
| JavaScript — making it interactive | Phase 3 |
| TypeScript — catching bugs before they run | Phase 4 |
| Python — data processing and scripts | Phase 5 |
| React + Next.js — building real apps | Phase 6 |
| Node.js + NestJS — building backend APIs | Phase 7 |
| PostgreSQL + Prisma — storing data forever | Phase 8 |
| Deploying — shipping it to the world | Phase 9 |

**You're a full-stack developer now. Go build something.**

---

## 👀 WHAT'S NEXT?

You just shipped your first full-stack app. That's huge.

**But you're not done yet.** The next 4 phases take you from "deployed something that works" to "building production-grade apps that real companies would trust":

| Phase | What you'll learn | Duration |
|-------|-------------------|----------|
| **10. Authentication** | Login, signup, roles, protected routes | 3 weeks |
| **11. Testing** | Unit tests, E2E tests, CI pipeline | 3 weeks |
| **12. Security & Production** | Rate limiting, XSS/CSRF, performance | 2 weeks |
| **13. Advanced & DevOps** | WebSockets, Docker, error tracking | 2 weeks |

Take a short break — you've earned it. But when you're ready, go to `10-AUTHENTICATION.md`.
