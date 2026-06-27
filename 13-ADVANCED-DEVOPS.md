# PHASE 13 — Advanced Features & DevOps

**Duration:** 2 weeks
**Goal:** Real-time features work. The app runs in Docker. CI/CD pipeline automates everything. Errors are tracked in production.

---

## 📋 WHAT'S IN THIS PHASE

- [WebSockets & Real-Time Notifications](#concept-1-websockets--real-time-communication)
- [File Uploads with Cloudinary](#concept-2-file-uploads-with-cloud-storage)
- [Docker & Docker Compose](#concept-3-docker--consistent-environments)
- [CI/CD Pipeline (GitHub Actions)](#concept-4-cicd-pipeline-with-github-actions)
- [Sentry Error Tracking](#concept-5-sentry--error-tracking)
- [Production Monitoring](#concept-6-production-monitoring-checklist)
- [Deep Dives: Rollbacks, Performance Monitoring](#-deep-dive-rollback-strategies)
- [Tasks: WebSockets → Docker → CI/CD → Sentry](#-tasks)
- [Common Errors](#-common-errors--how-to-fix-them)

---

## 🪝 THE HOOK

You know what's frustrating? When a user reports a bug and you have NO idea what happened. No logs. No error report. No way to see what went wrong.

You know what's even more frustrating? When your app crashes because you forgot to restart the server after a deploy. Or when a patient books an appointment but the doctor never gets notified.

This final phase closes all those gaps.

- **Real-time notifications** — when someone books, the doctor knows instantly
- **File uploads** — patients can add profile pictures
- **Docker** — your app runs the same everywhere, every time
- **CI/CD** — push code, tests run, app deploys, all automatically
- **Error tracking** — Sentry catches bugs before users complain
- **Monitoring** — you know when things go wrong before anyone else does

After this phase, Mini Ayurvena isn't just an app you built. It's a production-grade system you can maintain.

---

## 🧠 THE ANALOGY

Think of your app like a restaurant kitchen:

- **Real-time notifications** = the bell that rings when an order comes in. The chef knows instantly.
- **File uploads** = the pantry where ingredients (photos, documents) are stored.
- **Docker** = the kitchen itself — pre-equipped with every tool, ready to cook anywhere.
- **CI/CD** = the automated dishwasher and prep line — things happen in the background without you thinking about them.
- **Error tracking (Sentry)** = the smoke detector. It alerts you when something's burning.
- **Monitoring** = the thermometer in the fridge. Tells you if temperatures are safe.

---

## 🛠️ THE CORE CONCEPTS

### Concept 1: WebSockets — Real-time Communication

**HTTP** works like this: you ask, the server answers. Always you → server. If the server has new data, it can't tell you until you ask.

**WebSockets** work like a phone call: once connected, both sides can talk anytime. The server can push updates without waiting for you to ask.

```diff
- HTTP:    Client: "Any appointments?" → Server: "No." → Client: "Now?" → Server: "No."
+ WebSocket: Client opens connection → Server: "New appointment booked!" (instantly)
```

**Socket.io** is the most popular WebSocket library:

```bash
npm install socket.io @nestjs/platform-socket.io
```

```typescript
// NestJS — a WebSocket gateway (replaces @Controller)
import { WebSocketGateway, WebSocketServer, SubscribeMessage } from "@nestjs/websockets";
import { Server, Socket } from "socket.io";

@WebSocketGateway({
  cors: { origin: "*" },
})
export class AppointmentsGateway {
  @WebSocketServer()
  server: Server;  // The WebSocket server instance

  // When a new appointment is created, emit an event
  notifyNewAppointment(appointment: any) {
    this.server.emit("new-appointment", appointment);
    // Send "new-appointment" event to ALL connected clients
    // Every browser with the page open gets notified
  }

  // Or notify a specific doctor:
  notifyDoctor(doctorId: number, appointment: any) {
    this.server.to(`doctor-${doctorId}`).emit("new-appointment", appointment);
    // Only sends to the specific doctor's connected clients
  }

  @SubscribeMessage("join-doctor-room")
  handleJoinRoom(client: Socket, doctorId: number) {
    client.join(`doctor-${doctorId}`);
    // This client is now subscribed to doctor-{id} notifications
  }
}
```

**In the Next.js frontend:**
```typescript
"use client";
import { useEffect, useState } from "react";
import { io, Socket } from "socket.io-client";

export default function NotificationListener() {
  const [notifications, setNotifications] = useState([]);

  useEffect(() => {
    // Connect to the WebSocket server
    const socket: Socket = io("http://localhost:3001");

    // Listen for new appointments
    socket.on("new-appointment", (appointment) => {
      setNotifications((prev) => [appointment, ...prev]);
      // Show a toast or notification
      alert(`New appointment: ${appointment.patientName} with ${appointment.doctorName}`);
    });

    // Join the doctor's room (if user is a doctor)
    const role = localStorage.getItem("role");
    const doctorId = localStorage.getItem("doctorId");
    if (role === "DOCTOR" && doctorId) {
      socket.emit("join-doctor-room", parseInt(doctorId));
    }

    // Cleanup on unmount
    return () => {
      socket.disconnect();
    };
  }, []);

  return (
    <div className="fixed bottom-4 right-4 space-y-2">
      {notifications.slice(0, 3).map((n, i) => (
        <div key={i} className="bg-blue-600 text-white p-3 rounded-lg shadow-lg animate-slide-in">
          <p className="font-bold">New Appointment</p>
          <p className="text-sm">{n.patientName} → {n.doctorName}</p>
        </div>
      ))}
    </div>
  );
}
```

---

### Concept 2: File Uploads with Cloud Storage

Never store uploaded files on your server. They take up space, slow down backups, and get lost when you redeploy. Use **cloud storage** instead.

**Cloudinary** has a generous free tier for image hosting:

```bash
npm install cloudinary multer
```

```typescript
// NestJS — file upload endpoint
import { Controller, Post, UseInterceptors, UploadedFile } from "@nestjs/common";
import { FileInterceptor } from "@nestjs/platform-express";
import { v2 as cloudinary } from "cloudinary";

cloudinary.config({
  cloud_name: process.env.CLOUDINARY_CLOUD_NAME,
  api_key: process.env.CLOUDINARY_API_KEY,
  api_secret: process.env.CLOUDINARY_API_SECRET,
});

@Controller("upload")
export class UploadController {
  @Post("profile-picture")
  @UseInterceptors(FileInterceptor("file"))
  async uploadProfilePicture(@UploadedFile() file: Express.Multer.File) {
    // Upload the file buffer to Cloudinary
    const result = await new Promise((resolve, reject) => {
      cloudinary.uploader.upload_stream(
        { folder: "mini-ayurvena/profiles", width: 200, height: 200, crop: "fill" },
        (error, result) => (error ? reject(error) : resolve(result)),
      ).end(file.buffer);
    });

    // Return the URL
    return { url: result.secure_url };
  }
}
```

**In the Next.js frontend:**
```tsx
"use client";
import { useState } from "react";

export default function ProfilePictureUpload() {
  const [uploading, setUploading] = useState(false);
  const [url, setUrl] = useState("");

  const handleUpload = async (e: React.ChangeEvent<HTMLInputElement>) => {
    const file = e.target.files?.[0];
    if (!file) return;

    setUploading(true);

    const formData = new FormData();
    formData.append("file", file);

    const response = await fetch("http://localhost:3001/upload/profile-picture", {
      method: "POST",
      body: formData,
    });

    const data = await response.json();
    setUrl(data.url);
    setUploading(false);
  };

  return (
    <div>
      <input type="file" accept="image/*" onChange={handleUpload} disabled={uploading} />
      {uploading && <p>Uploading...</p>}
      {url && <img src={url} alt="Profile" className="w-24 h-24 rounded-full" />}
    </div>
  );
}
```

---

### Concept 3: Docker — Consistent Environments

**Docker** packages your app with everything it needs — Node.js, dependencies, config — into a container. That container runs identically on your laptop, on a teammate's machine, on a server, anywhere.

**Dockerfile for Next.js:**
```dockerfile
# File: mini-ayurvena/Dockerfile

# Step 1: Install dependencies
FROM node:20-alpine AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci

# Step 2: Build the app
FROM node:20-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

# Step 3: Production image
FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production

COPY --from=builder /app/.next ./.next
COPY --from=builder /app/public ./public
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./package.json

EXPOSE 3000
CMD ["npm", "start"]
```

**Docker Compose — run everything with one command:**
```yaml
# File: docker-compose.yml (in the project root)
version: "3.8"

services:
  # PostgreSQL database
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: mini_ayurvena
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

  # NestJS API
  api:
    build: ./hospital-api
    ports:
      - "3001:3001"
    environment:
      DATABASE_URL: postgresql://postgres:postgres@db:5432/mini_ayurvena
      JWT_SECRET: ${JWT_SECRET:-change-me-in-production}
      CLOUDINARY_CLOUD_NAME: ${CLOUDINARY_CLOUD_NAME}
      CLOUDINARY_API_KEY: ${CLOUDINARY_API_KEY}
      CLOUDINARY_API_SECRET: ${CLOUDINARY_API_SECRET}
    depends_on:
      db:
        condition: service_healthy

  # Next.js frontend
  frontend:
    build: ./mini-ayurvena
    ports:
      - "3000:3000"
    environment:
      NEXT_PUBLIC_API_URL: http://api:3001
      NEXTAUTH_SECRET: ${NEXTAUTH_SECRET:-change-me-in-production}
      NEXTAUTH_URL: http://localhost:3000
    depends_on:
      - api

volumes:
  pgdata:
    # Docker volume — persists database data even when containers are removed
```

**One command to start everything:**
```bash
docker compose up -d
# -d = detached mode (runs in background)

# See what's running:
docker compose ps

# See logs:
docker compose logs -f api

# Stop everything:
docker compose down

# Stop AND delete volumes (data is gone):
docker compose down -v
```

---

### Concept 4: CI/CD Pipeline with GitHub Actions

Your pipeline (already started in Phase 11) now does the full workflow:

```yaml
# File: .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]  # Only deploy from main branch

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
          POSTGRES_DB: mini_ayurvena_test
        ports: ["5432:5432"]

    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20 }

      - name: Test Backend
        working-directory: ./hospital-api
        run: |
          npm ci
          npx prisma migrate deploy
          npm test
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/mini_ayurvena_test

      - name: Test Frontend
        working-directory: ./mini-ayurvena
        run: |
          npm ci
          npm test

  deploy:
    needs: test  # Only runs if tests pass
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Deploy to Railway (Backend)
        run: |
          # Railway CLI deploys the backend
          npx railway up --service hospital-api
        env:
          RAILWAY_TOKEN: ${{ secrets.RAILWAY_TOKEN }}

      - name: Deploy to Vercel (Frontend)
        run: |
          # Vercel CLI deploys the frontend
          npx vercel --prod --token=${{ secrets.VERCEL_TOKEN }}
```

**The flow:**
```
Push to main → Tests run → Tests pass? → Deploy to Railway + Vercel
                       ↓
                Tests fail? → No deploy. Fix and push again.
```

---

### Concept 5: Sentry — Error Tracking

**Sentry** catches every error in your app and shows you exactly what happened — stack trace, browser, user, line of code.

```bash
npm install @sentry/nextjs
```

```typescript
// File: sentry.config.ts (in Next.js app)
import * as Sentry from "@sentry/nextjs";

Sentry.init({
  dsn: process.env.SENTRY_DSN,     // Your project's DSN from sentry.io
  tracesSampleRate: 1.0,            // Capture 100% of transactions in dev
  environment: process.env.NODE_ENV,

  // Ignore common errors that aren't bugs:
  ignoreErrors: [
    "ResizeObserver loop limit exceeded",
    "Network request failed",
  ],
});
```

**Now, every error is automatically captured:**

```typescript
// An unhandled error:
function PatientList() {
  const [patients, setPatients] = useState([]);

  useEffect(() => {
    fetch("/api/nonexistent")  // This will fail
      .then((res) => res.json())
      .then(setPatients);
    // ERROR: No .catch() — the promise rejection is caught by Sentry
  }, []);
}

// Sentry captures:
// - The full error message and stack trace
// - The user's browser, OS, device
// - What URL they were on
// - Which lines of code were executing
// - You get an email: "New error in production"
```

**Manual error reporting:**
```typescript
import * as Sentry from "@sentry/nextjs";

try {
  await fetch("/api/patients").then((r) => r.json());
} catch (error) {
  Sentry.captureException(error);
  // Still show a friendly message to the user:
  setError("Could not load patients. Please try again.");
}
```

**Set up alerts in Sentry:** get an email/Slack message when a new error type appears in production.

---

### Concept 6: Production Monitoring Checklist

```typescript
// Health check endpoint — ping this every 5 minutes
@Controller("health")
export class HealthController {
  constructor(private prisma: PrismaClient) {}

  @Get()
  async check() {
    const dbOk = await this.prisma.$queryRaw`SELECT 1`.catch(() => false);
    // Check if the database is reachable

    return {
      status: dbOk ? "ok" : "degraded",
      timestamp: new Date().toISOString(),
      uptime: process.uptime(),
      memory: process.memoryUsage(),
      // memory.heapUsed = how much RAM the app is using
    };
  }
}
```

**Set up Uptime Robot (free):** Pings your health endpoint every 5 minutes. Emails you if it goes down.

---

## ✅ MINI CHECK-IN

1. What's the difference between HTTP and WebSockets? (HTTP = ask/answer, WebSocket = two-way continuous)
2. Why not store uploaded files on your server? (Space, backup issues, lost on redeploy)
3. What problem does Docker solve? ("Works on my machine" — same environment everywhere)
4. What does Sentry do? (Catches errors in production, shows stack traces)

---

## 📋 TASKS

### WEEK 1: Real-time & File Uploads

---

### 🔴 Task 1: Add WebSocket notifications

**What to do:** Set up Socket.io in NestJS to push real-time notifications.

```bash
cd hospital-api
npm install socket.io @nestjs/platform-socket.io
```

Create the WebSocket gateway (use code from Concept 1).

In `appointments.service.ts`, call the gateway when an appointment is created:
```typescript
@Injectable()
export class AppointmentsService {
  constructor(
    private prisma: PrismaClient,
    private appointmentsGateway: AppointmentsGateway,
  ) {}

  async create(data: CreateAppointmentDto) {
    const appointment = await this.prisma.appointment.create({ data });

    // Notify connected clients
    this.appointmentsGateway.notifyNewAppointment(appointment);

    return appointment;
  }
}
```

**Success condition:** Open two browser tabs. Book an appointment in one tab. See a notification appear in the other tab instantly.

**Stuck? Ask freebuff:**
> "I set up the WebSocket gateway but when I book an appointment, the frontend doesn't receive the notification. Here's my gateway code: [paste code]. Here's my frontend code: [paste code]"

---

### 🔴 Task 2: Add appointment notifications to the frontend

**What to do:** Show a toast/notification when a new appointment is booked.

**File path:** `mini-ayurvena/components/NotificationListener.tsx`

Use the code from Concept 1. Add it to your layout so it shows on all pages.

**Success condition:** When someone books an appointment, a notification slides in from the corner of the screen showing "New Appointment: Priya → Dr. Sharma."

---

### 🔴 Task 3: Add file upload for patient profile pictures

**What to do:** Allow patients to upload a profile picture.

```bash
npm install cloudinary multer
```

1. Create a Cloudinary account (free): `https://cloudinary.com/`
2. Get your cloud name, API key, API secret
3. Create the upload endpoint in NestJS (use code from Concept 2)
4. Add profile picture upload to the patient profile page

**Success condition:** A patient can upload a profile picture. The image appears on their profile card. The URL points to Cloudinary (not your server).

---

### 🟡 Task 4: Pagination — Loading More Patients

**What to do:** Instead of loading all patients at once, load them page by page.

```typescript
// Backend — add pagination to findAll
async findAll(page: number = 1, limit: number = 10) {
  const skip = (page - 1) * limit;
  // Page 1: skip 0, take 10 → items 1-10
  // Page 2: skip 10, take 10 → items 11-20

  const [patients, total] = await Promise.all([
    this.prisma.patient.findMany({
      skip,
      take: limit,
      orderBy: { createdAt: "desc" },
    }),
    this.prisma.patient.count(),  // Total number of patients
  ]);

  return {
    data: patients,
    meta: {
      total,
      page,
      limit,
      totalPages: Math.ceil(total / limit),
    },
  };
}
```

```tsx
// Frontend — "Load More" button
function PatientList() {
  const [patients, setPatients] = useState([]);
  const [page, setPage] = useState(1);
  const [hasMore, setHasMore] = useState(true);

  const loadMore = async () => {
    const response = await fetch(`/api/patients?page=${page}&limit=10`);
    const data = await response.json();

    setPatients((prev) => [...prev, ...data.data]);
    setHasMore(page < data.meta.totalPages);
    setPage((p) => p + 1);
  };

  return (
    <div>
      {patients.map((p) => <PatientCard key={p.id} patient={p} />)}

      {hasMore && (
        <button onClick={loadMore} className="w-full bg-gray-100 py-2 rounded mt-4">
          Load More Patients
        </button>
      )}
    </div>
  );
}
```

**Success condition:** Patient list shows 10 at a time. Click "Load More" → next 10 load. Show "No more patients" when all are loaded.

---

### WEEK 2: Docker, CI/CD & Monitoring

---

### 🔴 Task 5: Create Dockerfile for both apps

**What to do:** Create Dockerfiles for your NestJS API and Next.js frontend.

**Files to create:**
- `hospital-api/Dockerfile`
- `mini-ayurvena/Dockerfile`
- `docker-compose.yml` (project root)

Use the Docker Compose from Concept 3.

**Build and test:**
```bash
docker compose up -d
# Wait for everything to start
docker compose logs -f api  # Check the API logs
```

Open `http://localhost:3000` — your app should work with Docker.

**Success condition:** `docker compose up` starts PostgreSQL, API, and frontend. The app works at localhost:3000. Docker is running the API, not your local Node.

---

### 🔴 Task 6: Set up GitHub Actions deploy pipeline

**What to do:** Create the full CI/CD pipeline that tests and deploys.

```bash
mkdir -p .github/workflows
```

Create `.github/workflows/deploy.yml` using the code from Concept 4.

**Set up secrets in GitHub:**
1. Go to your repo on GitHub → Settings → Secrets and variables → Actions
2. Add these secrets:
   - `RAILWAY_TOKEN` — from Railway dashboard
   - `VERCEL_TOKEN` — from Vercel dashboard
   - `SENTRY_DSN` — from Sentry project

**Success condition:** Push to `main` → GitHub Actions runs tests → tests pass → both apps deploy automatically.

---

### 🔴 Task 7: Set up Sentry error tracking

**What to do:** Add Sentry to both frontend and backend.

1. Create a free account at `https://sentry.io/`
2. Create a project for Next.js
3. Follow the setup wizard to configure your Next.js app

**Verify it works:**
```typescript
// Trigger a test error
Sentry.captureMessage("Test error — is Sentry working?");
```

**Success condition:** You see the test error in the Sentry dashboard. If you force an error in your app, it appears in Sentry within seconds.

---

### 🔴 Task 8: Add health check endpoint

**What to do:** Create a `/health` endpoint that shows the app status.

**File path:** `hospital-api/src/health/health.controller.ts`

Use the code from Concept 6.

**Set up Uptime Robot:**
1. Go to `https://uptimerobot.com/` (free tier)
2. Add a new monitor
3. URL: `https://your-api.railway.app/health`
4. Interval: 5 minutes
5. Alert when down

**Success condition:** The health endpoint returns `{ status: "ok", uptime: 12345 }`. Uptime Robot pings it every 5 minutes.

---

### 🟡 Task 9: Docker Compose — add profile picture upload

**What to do:** Update the Docker Compose to include Cloudinary config.

```yaml
api:
  build: ./hospital-api
  environment:
    CLOUDINARY_CLOUD_NAME: ${CLOUDINARY_CLOUD_NAME}
    CLOUDINARY_API_KEY: ${CLOUDINARY_API_KEY}
    CLOUDINARY_API_SECRET: ${CLOUDINARY_API_SECRET}
```

Create a `.env` file in the project root (not committed):
```bash
CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-api-key
CLOUDINARY_API_SECRET=your-api-secret
```

**Success condition:** File uploads work in Docker.

---

### 🟡 Task 10: Performance monitoring

**What to do:** Set up basic performance monitoring.

```typescript
// Add this middleware to NestJS — logs slow requests
import { Injectable, NestMiddleware } from "@nestjs/common";
import { Request, Response, NextFunction } from "express";

@Injectable()
export class RequestTimingMiddleware implements NestMiddleware {
  use(req: Request, res: Response, next: NextFunction) {
    const start = Date.now();

    res.on("finish", () => {
      const duration = Date.now() - start;
      if (duration > 1000) {
        // Log requests that take more than 1 second
        console.warn(`🐢 SLOW: ${req.method} ${req.url} — ${duration}ms`);
      }
    });

    next();
  }
}
```

**Success condition:** Slow API requests are logged. You can identify and fix performance bottlenecks.

---

### 🟢 Task 11: Create a Rollback.md document

**What to do:** Document how to revert a bad deployment.

**File path:** `ROLLBACK.md`

```markdown
# Rollback Guide — Mini Ayurvena

## How to undo a bad deployment

### Frontend (Vercel)
1. Go to Vercel dashboard → Deployments
2. Find the last working deployment
3. Click the three dots → "Promote to Production"
4. Done. The previous version is live.

### Backend (Railway)
1. Go to Railway dashboard → Deployments
2. Find the last working deployment
3. Click "Redeploy"
4. Done. The previous version is live.

### Database rollback
1. Run: `npx prisma migrate down` (reverts last migration)
2. Or restore from backup if data is corrupted

### Emergency — if everything is broken
1. `git checkout <last-working-commit-hash>`
2. `git push --force origin main`
3. CI/CD will deploy the old code
```

**Success condition:** A non-technical person could follow this guide to roll back a bad deployment.

---

### 🟢 Task 12: Record the final demo video

**What to do:** Record a 3-minute video showing everything you've built.

**Show:**
1. ✅ The live app URL — visit in the browser
2. ✅ Login as different roles (admin, doctor, patient)
3. ✅ Role-based UI changes
4. ✅ Booking an appointment (real-time notification)
5. ✅ Uploading a profile picture
6. ✅ Docker running locally
7. ✅ GitHub Actions CI passing
8. ✅ Sentry dashboard showing an error
9. ✅ Health check endpoint returning "ok"

**Upload:** Send to Shivaganesh.

---

## ⚠️ COMMON ERRORS & HOW TO FIX THEM

**Error 1: WebSocket connection fails**
```
WebSocket connection to 'ws://localhost:3001/socket.io/' failed
```
**Fix:** The WebSocket server isn't running or CORS is blocking it. Make sure:
1. The Socket.io gateway is properly configured in NestJS
2. CORS is enabled for the WebSocket gateway: `@WebSocketGateway({ cors: { origin: "*" } })`
3. The frontend is connecting to the right URL

**Error 2: Docker "port is already allocated"**
```
Error: driver failed programming external connectivity on endpoint ... Bind for 0.0.0.0:3000 failed: port is already allocated
```
**Fix:** You still have a local server running on port 3000 (probably your Next.js dev server). Stop it with `Ctrl+C` before running `docker compose up`. Or change the local port mapping.

**Error 3: Docker build fails — "npm ci" can't find package-lock.json**
```
npm ci can only install packages when your package.json and package-lock.json or npm-shrinkwrap.json are in sync
```
**Fix:** `npm ci` requires `package-lock.json`. Make sure you've committed it to git. If you don't have one, run `npm install` locally first (which generates it), then try again.

**Error 4: Sentry shows "This error originated from..." but no details**
**Fix:** You're catching errors but not re-throwing them to Sentry. Make sure you're not accidentally swallowing errors with empty `catch` blocks. If you catch an error and handle it, still report it:
```typescript
try {
  await riskyOperation();
} catch (error) {
  Sentry.captureException(error);  // Report to Sentry
  // Then handle gracefully for the user
  setError("Something went wrong");
}
```

**Error 5: GitHub Actions "Resource not accessible by integration"**
```
! [remote rejected] main -> main (push declined due to branch protection rules)
```
**Fix:** Your workflow is trying to push or create a PR but doesn't have permission. Go to GitHub → Settings → Actions → General → "Workflow permissions" → set to "Read and write permissions."

---

## 🏥 THE PROJECT — Mini Ayurvena, Production Grade

By the end of Phase 13:

```
mini-ayurvena/
├── components/NotificationListener.tsx    ← Real-time WebSocket notifications
├── components/ProfilePictureUpload.tsx    ← File upload to Cloudinary
├── Dockerfile                             ← Containerized frontend
├── sentry.config.ts                       ← Error tracking
└── middleware.ts                          ← Already from Phase 10

hospital-api/
├── src/appointments/appointments.gateway.ts ← WebSocket gateway
├── src/upload/upload.controller.ts        ← File upload endpoint
├── src/health/health.controller.ts        ← Health check endpoint
├── prisma/schema.prisma                   ← Profile picture URL field
├── Dockerfile                             ← Containerized backend

.github/workflows/
├── ci.yml                                 ← Test pipeline
└── deploy.yml                             ← Deploy pipeline

docker-compose.yml                         ← One command, everything runs

ROLLBACK.md                                ← How to undo a bad deploy

.env                                       ← Shared env vars for Docker
```

**Features:**
- ✅ Real-time notifications (Socket.io)
- ✅ File uploads (Cloudinary)
- ✅ Pagination (load more)
- ✅ Docker containers
- ✅ CI/CD pipeline (test → build → deploy)
- ✅ Error tracking (Sentry)
- ✅ Health check + uptime monitoring
- ✅ Rollback guide

---

## 📚 WANT TO GO DEEPER?

- **Socket.io Docs:** `https://socket.io/docs/v4/`
- **Cloudinary Upload Docs:** `https://cloudinary.com/documentation/upload_images`
- **Docker Tutorial:** `https://docs.docker.com/get-started/`
- **GitHub Actions Docs:** `https://docs.github.com/en/actions`
- **Sentry Docs:** `https://docs.sentry.io/platforms/javascript/guides/nextjs/`

---

## ✅ BEFORE YOU MOVE ON

- [ ] What's the difference between HTTP and WebSockets? (HTTP = request/response, WebSocket = persistent two-way)
- [ ] What problem does Socket.io solve? (Real-time bidirectional communication)
- [ ] Why use cloud storage instead of saving files on your server? (Space, redundancy, CDN delivery)
- [ ] What does Docker do? (Packages app + environment into a portable container)
- [ ] What does `docker compose up -d` do? (Starts all services in background)
- [ ] What's the CI/CD pipeline flow? (Push → test → build → deploy)
- [ ] What does Sentry capture? (Errors, stack traces, browser info, user details)
- [ ] What does a health check endpoint return? (Status: ok/degraded, uptime, memory usage)
- [ ] What does `git checkout <commit>` do? (Reverts code to a previous commit)
- [ ] Where do you store secret API keys for Docker? (`.env` file, not committed to git)

If you got all 10 — you've completed the entire curriculum. 🎉

---

## 📤 HOW TO SUBMIT

```bash
git add .
git commit -m "phase 13 complete: advanced features, docker, ci/cd, and monitoring"
git push origin manasa
```

Then send the **GitHub repo link** and **live URL** to Shivaganesh.

---

## 🎉 YOU DID IT

13 phases. ~10 months. From "what's a terminal?" to "my production-grade app is live on the internet."

Here's everything you learned:

| Phase | Skill | Level |
|-------|-------|-------|
| 0 | Terminal, Git, GitHub, VS Code, Node.js | Beginner |
| 1 | HTML — structure, semantics, forms, ARIA | Beginner |
| 2 | CSS — Flexbox, Grid, Tailwind, animations | Beginner |
| 3 | JavaScript — fundamentals, DOM, fetch, closures, promises | Intermediate |
| 4 | TypeScript — interfaces, generics, unions, mapped types | Intermediate |
| 5 | Python — scripting, data processing, classes, pip | Intermediate |
| 6 | React + Next.js — components, state, routing, hooks | Intermediate |
| 7 | NestJS — REST APIs, controllers, services, guards | Intermediate |
| 8 | PostgreSQL — SQL, Prisma, schema design, migrations | Intermediate |
| 9 | Deployment — Vercel, Railway, full-stack architecture | Intermediate |
| 10 | Authentication — JWT, NextAuth, roles, OAuth | Advanced |
| 11 | Testing — Jest, React Testing Library, Playwright, CI | Advanced |
| 12 | Security — Helmet, rate limiting, XSS, performance | Advanced |
| 13 | DevOps — WebSockets, Docker, CI/CD, Sentry, monitoring | Advanced |

**You're a full-stack developer. Not just someone who follows tutorials — someone who ships production-grade apps. Go build something that matters.**
