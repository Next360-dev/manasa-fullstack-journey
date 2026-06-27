# PHASE 7 — Node.js & NestJS

**Duration:** 4 weeks
**Goal:** You can build a REST API. You understand how a server works. You can test every endpoint in Postman.

---

## 📋 WHAT'S IN THIS PHASE

- [What is a Server?](#concept-1-what-is-a-server)
- [REST API & HTTP Methods](#concept-2-what-is-rest)
- [Express Warm-up](#concept-3-express--the-simplest-way-to-build-a-server)
- [NestJS Architecture](#concept-4-nestjs--the-organized-way-to-build-a-server)
- [DTOs & Validation](#concept-5-dtos-and-validation)
- [CORS & Postman](#concept-6-cors--letting-your-frontend-talk-to-your-backend)
- [Deep Dives: Guards, Interceptors, Pipes, Config](#-deep-dive-guards-interceptors-and-pipes--nestjs-middleware)
- [Tasks: Express → NestJS → Doctor Module → Connect Frontend](#-tasks)
- [Common Errors](#-common-errors--how-to-fix-them)

---

## 🪝 THE HOOK

So far, all your data has been hardcoded — sitting in JavaScript arrays or React state. That's fine for learning. But real apps need data to come from somewhere persistent, somewhere that's always running, somewhere multiple people can access at the same time.

That somewhere is called a **server** (or backend, or API).

Every time you open Instagram and see your feed, a server somewhere sent that data to your phone. Every time you search on Google, a server processed your query. Every time you book a cab on Uber, a server handles the booking.

You're about to build one of those servers.

---

## 🧠 THE ANALOGY

A server is a restaurant kitchen.

```
Frontend (Next.js) = The waiter — takes orders, brings food to customers
Server (NestJS) = The kitchen — receives orders, cooks food, sends it back
Database (next phase) = The pantry — stores all the ingredients
```

The kitchen doesn't care who the customer is. It just processes orders and sends food back. That's exactly what your API will do.

---

## 🛠️ THE CORE CONCEPTS

### Concept 1: What is a server?

A **server** is a program that:
1. Listens for requests (usually on a specific **port**, like 3001)
2. Processes the request (validates data, runs business logic)
3. Sends back a response (usually JSON data)

```
Client (browser) ─── GET /patients ───→ Server
                   ←── JSON response ──→
```

You run the server. It stays running. It waits for requests forever. When a request arrives, it handles it and goes back to waiting.

---

### Concept 2: What is REST?

**REST** is a set of conventions for how clients and servers talk to each other.

Each endpoint (URL) does one thing:

| HTTP Method | URL | What it does |
|-------------|-----|-------------|
| GET | `/patients` | Get all patients |
| GET | `/patients/1` | Get patient with id 1 |
| POST | `/patients` | Create a new patient |
| PUT | `/patients/1` | Update patient with id 1 |
| DELETE | `/patients/1` | Delete patient with id 1 |

**HTTP methods explained with a restaurant analogy:**

- **GET** → "What's on the menu?" (read data)
- **POST** → "I'd like to order this" (create data)
- **PUT** → "Change my order, please" (update data)
- **DELETE** → "Cancel my order" (delete data)

**HTTP status codes you'll use daily:**

| Code | Meaning | When to use |
|------|---------|-------------|
| 200 | OK | Everything worked |
| 201 | Created | A new resource was created (POST) |
| 400 | Bad Request | Client sent invalid data |
| 404 | Not Found | Resource doesn't exist |
| 500 | Internal Server Error | Something broke on the server |

---

### Concept 3: Express — the simplest way to build a server

Before NestJS, let's build a quick server with **Express** (the most popular Node.js framework) so you see the basics.

```bash
mkdir express-hospital
cd express-hospital
npm init -y
npm install express
```

Create `server.js`:

```javascript
const express = require("express");
const app = express();
app.use(express.json());   // Tell Express to accept JSON in request bodies

// In-memory array of patients (replaced by a real database in Phase 8)
let patients = [
  { id: 1, name: "Priya Sharma", age: 25, bloodGroup: "A+" },
  { id: 2, name: "Rahul Verma", age: 32, bloodGroup: "B+" },
  { id: 3, name: "Ananya Patel", age: 28, bloodGroup: "O+" }
];

let nextId = 4;

// GET /patients — return all patients
app.get("/patients", (req, res) => {
  res.json(patients);
});

// GET /patients/:id — return one patient
app.get("/patients/:id", (req, res) => {
  const id = parseInt(req.params.id);
  const patient = patients.find((p) => p.id === id);

  if (!patient) {
    return res.status(404).json({ message: "Patient not found" });
  }

  res.json(patient);
});

// POST /patients — create a new patient
app.post("/patients", (req, res) => {
  const { name, age, bloodGroup } = req.body;

  if (!name || !age || !bloodGroup) {
    return res.status(400).json({ message: "Name, age, and blood group are required" });
  }

  const patient = { id: nextId++, name, age, bloodGroup };
  patients.push(patient);

  res.status(201).json(patient);
});

// DELETE /patients/:id — delete a patient
app.delete("/patients/:id", (req, res) => {
  const id = parseInt(req.params.id);
  const index = patients.findIndex((p) => p.id === id);

  if (index === -1) {
    return res.status(404).json({ message: "Patient not found" });
  }

  patients.splice(index, 1);
  res.json({ message: "Patient deleted" });
});

// Start the server
app.listen(3001, () => {
  console.log("Server running on http://localhost:3001");
});
```

Run it:
```bash
node server.js
```

Now open `http://localhost:3001/patients` in your browser. You should see JSON data — the array of 3 patients.

**You just built a server.** It's running right now, on your machine, waiting for requests.

---

### Concept 4: NestJS — the organized way to build a server

Express works fine for small projects. But bigger projects need structure. That's what **NestJS** provides.

**NestJS architecture:**
```
Request ──→ Controller (handles HTTP) ──→ Service (business logic) ──→ Response
```

- **Controller** — receives the HTTP request, decides what to do with it
- **Service** — contains the actual logic (like searching patients, booking appointments)
- **Module** — groups related controllers and services together

---

### Concept 5: DTOs and validation

**DTO** = Data Transfer Object. It defines what data is expected when creating or updating something.

```typescript
// What do you need to create a patient? Name, age, bloodGroup, phone.
// The DTO defines this:
export class CreatePatientDto {
  name: string;
  age: number;
  bloodGroup: string;
  phone: string;
}
```

With `class-validator`, you can add validation rules:

```bash
npm install class-validator class-transformer
```

```typescript
import { IsString, IsNumber, IsNotEmpty } from "class-validator";

export class CreatePatientDto {
  @IsString()
  @IsNotEmpty()
  name: string;

  @IsNumber()
  @IsNotEmpty()
  age: number;

  @IsString()
  @IsNotEmpty()
  bloodGroup: string;

  @IsString()
  phone?: string;
}
```

Now if someone sends `POST /patients` without a name, NestJS automatically returns `400 Bad Request` with a clear error message. No manual validation code needed.

---

### Concept 6: CORS — letting your frontend talk to your backend

Your frontend (Next.js at `http://localhost:3000`) and your backend (NestJS at `http://localhost:3001`) are on different **origins**. By default, browsers block requests between different origins.

**CORS** (Cross-Origin Resource Sharing) is how you tell the browser "it's okay, this frontend is allowed to talk to this backend."

In NestJS, you enable it with ONE line:

```typescript
// In main.ts
import { NestFactory } from "@nestjs/core";
import { AppModule } from "./app.module";

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.enableCors();   // ← THIS LINE. One line. Everything works.

  await app.listen(3001);
}
bootstrap();
```

---

### Concept 7: Postman — testing your API

**Postman** is a tool for testing APIs without building a frontend. Download it from `https://www.postman.com/downloads/`.

**How to test your API:**

1. Open Postman
2. Create a new request
3. Set the method (GET, POST, PUT, DELETE)
4. Enter the URL (`http://localhost:3001/patients`)
5. For POST, go to Body → raw → JSON and enter:
```json
{
  "name": "New Patient",
  "age": 30,
  "bloodGroup": "AB+"
}
```
6. Click Send

You should see the response. You just sent data to your server and it processed it.

---

### 🧠 Deep Dive: Guards, Interceptors, and Pipes — NestJS Middleware

NestJS has 3 powerful concepts that sit between the request and your controller, or between your controller and the response.

**Pipes — transform and validate incoming data:**
You've already used `ValidationPipe`. Pipes run BEFORE your controller method.

```typescript
// Built-in pipes:
@Get(":id")
findOne(@Param("id", ParseIntPipe) id: number) {
  // ParseIntPipe automatically converts "1" to 1
  // If the param isn't a valid number, it returns 400 before your code runs
  return this.patientsService.findOne(id);
}

// Default values with DefaultValuePipe:
@Get()
findAll(@Query("page", new DefaultValuePipe(1), ParseIntPipe) page: number) {
  // If no page query param, defaults to 1
  return this.patientsService.findAll(page);
}
```

**Guards — who is allowed to access this endpoint?**
Guards run AFTER pipes but BEFORE your controller. They return true/false to allow or deny access.

```typescript
import { Injectable, CanActivate, ExecutionContext } from "@nestjs/common";

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private readonly allowedRoles: string[]) {}

  canActivate(context: ExecutionContext): boolean {
    const request = context.switchToHttp().getRequest();
    const user = request.user;  // Set by authentication middleware

    return this.allowedRoles.includes(user?.role);
  }
}

// Usage:
@Controller("patients")
export class PatientsController {
  @Get()
  @UseGuards(new RolesGuard(["admin", "doctor"]))
  // Only users with role "admin" or "doctor" can access this
  async findAll() {
    return this.patientsService.findAll();
  }

  @Post()
  @UseGuards(new RolesGuard(["admin"]))
  // Only admins can create patients
  async create(@Body() dto: CreatePatientDto) {
    return this.patientsService.create(dto);
  }
}

// Also useful: AuthGuard (from @nestjs/passport)
// @UseGuards(AuthGuard('jwt')) → protects an endpoint with JWT authentication
```

**Interceptors — modify requests and responses:**
Interceptors wrap around your request handling. They can transform the response, add logging, or measure timing.

```typescript
import { Injectable, NestInterceptor, ExecutionContext, CallHandler } from "@nestjs/common";
import { Observable } from "rxjs";
import { map } from "rxjs/operators";

@Injectable()
export class WrapResponseInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    // Runs BEFORE the controller
    const now = Date.now();

    return next.handle().pipe(
      // Runs AFTER the controller, transforms the response
      map((data) => ({
        success: true,
        timestamp: new Date().toISOString(),
        data,
      })),
    );
  }
}

// Now every response looks like:
// {
//   "success": true,
//   "timestamp": "2026-07-10T10:00:00.000Z",
//   "data": { ... actual data ... }
// }

// Timing interceptor — log how long endpoints take:
@Injectable()
export class TimingInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    const start = Date.now();
    const method = context.switchToHttp().getRequest().method;
    const url = context.switchToHttp().getRequest().url;

    return next.handle().pipe(
      tap(() => {
        const duration = Date.now() - start;
        console.log(`${method} ${url} — ${duration}ms`);
      }),
    );
  }
}
```

**Exception Filters — handling errors your way:**
Instead of NestJS's default error format, you can customize how errors are sent to the client.

```typescript
import {
  ExceptionFilter,
  Catch,
  ArgumentsHost,
  HttpException,
} from "@nestjs/common";
import { Response } from "express";

@Catch(HttpException)
export class HttpExceptionFilter implements ExceptionFilter {
  catch(exception: HttpException, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<Response>();
    const status = exception.getStatus();

    response.status(status).json({
      success: false,
      statusCode: status,
      message: exception.message,
      timestamp: new Date().toISOString(),
      // Add a "requestId" here to help debugging
    });
  }
}
// Register globally in main.ts:
// app.useGlobalFilters(new HttpExceptionFilter());
```

**The complete request lifecycle in NestJS:**
```
Request → Middleware → Guard → Interceptor (before) → Pipe → Controller → Service
                                                          ↓
Response ← Middleware ← Guard ← Interceptor (after) ← ← ← ←
```

---

### 🧠 Deep Dive: Environment Configuration in NestJS

Different environments (local, staging, production) need different settings. Never hardcode them.

```bash
# Install the config module
npm install @nestjs/config
```

```typescript
// In app.module.ts — load config globally
import { ConfigModule } from "@nestjs/config";

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,  // Available in all modules without re-importing
      envFilePath: ".env",  // File to read variables from
    }),
  ],
})
export class AppModule {}
```

```typescript
// In your service — inject the config
import { ConfigService } from "@nestjs/config";

export class PatientsService {
  constructor(private configService: ConfigService) {
    const dbUrl = this.configService.get<string>("DATABASE_URL");
    const port = this.configService.get<number>("PORT", 3001);  // Default: 3001
    const isProduction = this.configService.get<string>("NODE_ENV") === "production";
  }
}
```

**The config files pattern:**
```
.env                ← Local development (not committed)
.env.example        ← Template showing what variables are needed (committed)
.env.production     ← Production settings (not committed, set on server)
```

**Example `.env.example` to commit:**
```
# Database
DATABASE_URL=postgresql://user:password@localhost:5432/mini_ayurvena

# Server
PORT=3001
NODE_ENV=development

# API Keys (add as your app grows)
JWT_SECRET=your-secret-here
```

**Just like the MASTER-PLAN says** — env vars change per environment, your code stays the same.

---

## ✅ MINI CHECK-IN

1. What does `GET /patients` do? (Returns all patients)
2. What does `POST /patients` do? (Creates a new patient)
3. What does a 404 status code mean? (Not Found)
4. What does CORS do? (Lets frontend and backend on different ports talk to each other)

---

## 📋 TASKS

### WEEK 1: Express Warm-up

---

### 🔴 Task 1: Build an Express server with 3 routes

**What to do:** Create an Express server with in-memory data. GET, POST, DELETE routes for patients.

**File path:** `07-nodejs/express-server/server.js`

Use the example code from Concept 3 above. Make it work.

**Test in the browser:**
- `http://localhost:3001/patients` → see the patient array
- `http://localhost:3001/patients/1` → see the first patient
- Test POST using Postman

**Success condition:** Server runs on port 3001. All 3 routes work. Browser shows JSON.

**Stuck? Ask freebuff:**
> "I'm running my Express server but when I visit http://localhost:3001/patients, the page doesn't load. Here's my code: [paste code]"

---

### 🔴 Task 2: Test all routes in Postman

**What to do:** Download Postman and test ALL your endpoints.

**How to test POST in Postman:**
1. Method: POST
2. URL: `http://localhost:3001/patients`
3. Headers: `Content-Type: application/json`
4. Body → raw → JSON:
```json
{
  "name": "Test Patient",
  "age": 30,
  "bloodGroup": "AB+"
}
```
5. Click Send

**What to test:**
- `GET /patients` → 200, returns array
- `GET /patients/1` → 200, returns patient
- `GET /patients/999` → 404, "Patient not found"
- `POST /patients` with valid data → 201, returns new patient
- `POST /patients` with missing data → 400 or 500 (depends on your validation)
- `DELETE /patients/1` → 200, "Patient deleted"

**Success condition:** All 6 tests pass in Postman.

**Stuck? Ask freebuff:**
> "When I POST to /patients in Postman, I get a 500 error. Here's my code: [paste code]"

---

### 🟡 Task 3: Add GET by ID route

**What to do:** Add a `GET /patients/:id` route that returns one patient or 404.

```javascript
app.get("/patients/:id", (req, res) => {
  const id = parseInt(req.params.id);
  // req.params = route parameters (like :id)
  // parseInt converts string "1" to number 1

  const patient = patients.find((p) => p.id === id);

  if (!patient) {
    return res.status(404).json({ message: "Patient not found" });
  }

  res.json(patient);
});
```

**Success condition:** `GET /patients/1` returns the patient. `GET /patients/999` returns 404.

---

### WEEK 2: NestJS

---

### 🔴 Task 4: Set up NestJS

**What to do:** Create a NestJS project and understand the folder structure.

```bash
npm install -g @nestjs/cli
nest new hospital-api
cd hospital-api
npm run start:dev
```

Visit `http://localhost:3000` — you should see "Hello World!"

**Folder structure to understand:**
```
hospital-api/
├── src/
│   ├── main.ts              ← Entry point (starts the server)
│   ├── app.module.ts        ← Root module (wires everything together)
│   ├── app.controller.ts    ← Root controller
│   └── app.service.ts       ← Root service
├── nest-cli.json
├── package.json
└── tsconfig.json
```

**NestJS CLI commands to know:**
```bash
nest generate module patients     # Creates a module
nest generate controller patients # Creates a controller
nest generate service patients    # Creates a service
```

**Success condition:** NestJS dev server runs. `http://localhost:3000` shows "Hello World!"

**Stuck? Ask freebuff:**
> "I ran `nest new hospital-api` but it failed with this error: [paste error]. What do I do?"

---

### 🔴 Task 5: Build the Patient module

**What to do:** Create a complete Patient module with all 5 endpoints.

```bash
# Generate the module, controller, and service
nest generate module patients
nest generate controller patients
nest generate service patients
```

**File: `src/patients/patients.service.ts`**
```typescript
import { Injectable, NotFoundException } from "@nestjs/common";

interface Patient {
  id: number;
  name: string;
  age: number;
  bloodGroup: string;
}

@Injectable()
export class PatientsService {
  private patients: Patient[] = [
    { id: 1, name: "Priya Sharma", age: 25, bloodGroup: "A+" },
    { id: 2, name: "Rahul Verma", age: 32, bloodGroup: "B+" },
    { id: 3, name: "Ananya Patel", age: 28, bloodGroup: "O+" },
  ];
  private nextId = 4;

  findAll(): Patient[] {
    return this.patients;
  }

  findOne(id: number): Patient {
    const patient = this.patients.find((p) => p.id === id);
    if (!patient) {
      throw new NotFoundException("Patient not found");
    }
    return patient;
  }

  create(createPatientDto: { name: string; age: number; bloodGroup: string }): Patient {
    const patient = { id: this.nextId++, ...createPatientDto };
    this.patients.push(patient);
    return patient;
  }

  update(id: number, updatePatientDto: Partial<Patient>): Patient {
    const patient = this.findOne(id);
    Object.assign(patient, updatePatientDto);
    return patient;
  }

  remove(id: number): void {
    const index = this.patients.findIndex((p) => p.id === id);
    if (index === -1) {
      throw new NotFoundException("Patient not found");
    }
    this.patients.splice(index, 1);
  }
}
```

**File: `src/patients/patients.controller.ts`**
```typescript
import { Controller, Get, Post, Put, Delete, Param, Body } from "@nestjs/common";
import { PatientsService } from "./patients.service";

@Controller("patients")
export class PatientsController {
  constructor(private readonly patientsService: PatientsService) {}
  // Dependency injection — NestJS creates the service and passes it in

  @Get()
  findAll() {
    return this.patientsService.findAll();
  }

  @Get(":id")
  findOne(@Param("id") id: string) {
    return this.patientsService.findOne(+id);  // The + converts string to number
  }

  @Post()
  create(@Body() body: { name: string; age: number; bloodGroup: string }) {
    return this.patientsService.create(body);
  }

  @Put(":id")
  update(@Param("id") id: string, @Body() body: Partial<{ name: string; age: number; bloodGroup: string }>) {
    return this.patientsService.update(+id, body);
  }

  @Delete(":id")
  remove(@Param("id") id: string) {
    return this.patientsService.remove(+id);
  }
}
```

**Success condition:** All 5 endpoints work. Test each one in Postman.

**Stuck? Ask freebuff:**
> "My NestJS controller isn't working. When I visit GET /patients I get 404. Here's my code: [paste code]"

---

### WEEK 3: Doctor + Appointment Modules

---

### 🔴 Task 6: Build the Doctor module

**What to do:** Create Doctor module (same pattern as Patient).

```bash
nest generate module doctors
nest generate controller doctors
nest generate service doctors
```

Doctor entity: `{ id, name, specialization, fee }`

Endpoints: GET all, GET by ID, POST, PUT, DELETE

**Success condition:** All 5 doctor endpoints work in Postman.

---

### 🔴 Task 7: Build the Appointment module

**What to do:** Create Appointment module.

```bash
nest generate module appointments
nest generate controller appointments
nest generate service appointments
```

Appointment entity: `{ id, patientId, doctorId, date, time, status }`

Endpoints:
- `POST /appointments` — takes `{ patientId, doctorId, date, time }`, sets status to "PENDING"
- `GET /appointments` — returns all appointments
- `GET /appointments/patient/:patientId` — returns appointments for a specific patient
- `PUT /appointments/:id/cancel` — sets status to "CANCELLED"

**Success condition:** Booking an appointment works. Getting a patient's appointments works.

**Stuck? Ask freebuff:**
> "My appointment service can't find the patient or doctor when booking. Here's my code: [paste code]"

---

### 🟡 Task 8: Add DTOs with class-validator

**What to do:** Add validation so bad data gets rejected with clear errors.

```bash
npm install class-validator class-transformer
```

**File: `src/patients/dto/create-patient.dto.ts`**
```typescript
import { IsString, IsNumber, IsNotEmpty } from "class-validator";

export class CreatePatientDto {
  @IsString()
  @IsNotEmpty()
  name: string;

  @IsNumber()
  @IsNotEmpty()
  age: number;

  @IsString()
  @IsNotEmpty()
  bloodGroup: string;

  @IsString()
  phone?: string;
}
```

In `main.ts`, add the global validation pipe:
```typescript
import { ValidationPipe } from "@nestjs/common";

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.useGlobalPipes(new ValidationPipe());
  await app.listen(3000);
}
```

Now if you POST without a name, you get:
```json
{
  "statusCode": 400,
  "message": ["name should not be empty"],
  "error": "Bad Request"
}
```

**Success condition:** POST to `/patients` without a name → 400 with error message. POST with all data → 201.

---

### 🟡 Task 9: Add NotFoundException

**What to do:** Make sure all "get by ID" endpoints throw `NotFoundException` if not found.

```typescript
import { NotFoundException } from "@nestjs/common";

// In your service:
findOne(id: number) {
  const item = this.items.find((i) => i.id === id);
  if (!item) {
    throw new NotFoundException("Item not found");
  }
  return item;
}
```

**Success condition:** `GET /patients/999` returns 404 with a message instead of crashing.

---

### WEEK 4: Connect to Frontend

---

### 🔴 Task 10: Enable CORS

**What to do:** Add `app.enableCors()` in `main.ts` so your Next.js frontend can call this API.

**In `hospital-api/src/main.ts`:**
```typescript
import { NestFactory } from "@nestjs/core";
import { AppModule } from "./app.module";

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.enableCors();  // ← This is the only line you need to add

  await app.listen(3001);  // ← Change to 3001 (so it doesn't conflict with Next.js)
}
bootstrap();
```

**Success condition:** Your frontend (running on port 3000) can fetch from the backend (port 3001) without CORS errors.

---

### 🔴 Task 11: Connect Next.js to NestJS

**What to do:** Replace all hardcoded data in your Next.js app with real API calls.

**In `mini-ayurvena/app/patients/page.tsx`:**
```tsx
'use client';
import { useState, useEffect } from "react";

export default function PatientsPage() {
  const [patients, setPatients] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    async function fetchPatients() {
      try {
        const response = await fetch("http://localhost:3001/patients");
        const data = await response.json();
        setPatients(data);
      } catch (err) {
        console.error("Failed to fetch patients:", err);
      } finally {
        setLoading(false);
      }
    }

    fetchPatients();
  }, []);

  if (loading) return <p>Loading...</p>;

  return (
    <div className="p-6">
      <h1 className="text-2xl font-bold mb-4">Patient Directory</h1>
      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
        {patients.map((patient) => (
          <div key={patient.id} className="bg-white p-4 rounded-lg shadow">
            <h3 className="font-bold">{patient.name}</h3>
            <p>Age: {patient.age}</p>
            <p>Blood: {patient.bloodGroup}</p>
          </div>
        ))}
      </div>
    </div>
  );
}
```

**Also connect:**
- Doctor page → fetch from `http://localhost:3001/doctors`
- Appointment form → POST to `http://localhost:3001/appointments`
- Appointment list → GET from `http://localhost:3001/appointments`

**Success condition:** The Next.js app shows REAL data from your NestJS API. Adding a patient on the frontend adds it to the backend. Refreshing the page shows it still there.

**Stuck? Ask freebuff:**
> "My Next.js page is trying to fetch from localhost:3001 but getting a CORS error. Here's my code: [paste code]"

---

### 🟡 Task 12: Export a Postman collection

**What to do:** Save all your API endpoints as a Postman collection and export it.

1. In Postman, create a Collection called "Mini Ayurvena API"
2. Add all endpoints:
   - GET /patients
   - GET /patients/:id
   - POST /patients
   - PUT /patients/:id
   - DELETE /patients/:id
   - GET /doctors
   - POST /doctors
   - GET /appointments
   - POST /appointments
   - PUT /appointments/:id/cancel
3. Click the three dots → Export → Collection v2.1
4. Save it as `07-nodejs/postman-collection.json`

**Success condition:** The exported JSON file is committed to the repo.

---

### 🟢 Task 13: Add a search endpoint

**What to do:** Add `GET /patients?name=priya` — filters patients by name on the server.

```typescript
// In patients.controller.ts
@Get()
findAll(@Query("name") name?: string) {
  if (name) {
    return this.patientsService.searchByName(name);
  }
  return this.patientsService.findAll();
}

// In patients.service.ts
searchByName(name: string): Patient[] {
  return this.patients.filter((p) =>
    p.name.toLowerCase().includes(name.toLowerCase())
  );
}
```

**Success condition:** `GET /patients?name=priya` returns only matching patients.

---

## ⚠️ COMMON ERRORS & HOW TO FIX THEM

**Error 1: "Cannot GET /patients" — 404 on every route**
```
{"statusCode":404,"message":"Cannot GET /patients"}
```
**Fix:** Your NestJS server is running but the route doesn't exist. Check: does your controller have the `@Controller('patients')` decorator? Did you add the controller to the module? Check `patients.module.ts` — the controller must be in the `controllers` array.

**Error 2: POST request returns empty body**
```javascript
// req.body is {} or undefined
```
**Fix (Express):** You need `app.use(express.json())` middleware. Without it, Express doesn't parse JSON bodies.

**Fix (NestJS):** Make sure you're sending `Content-Type: application/json` header in Postman. Without it, NestJS won't parse the body.

**Error 3: "Port 3000 is already in use"**
```
Error: listen EADDRINUSE: address already in use :::3000
```
**Fix:** The NestJS server is already running. Either stop it (Ctrl+C in the terminal where it's running) or change the port in `main.ts`. Use port 3001 for NestJS (so Next.js on 3000 doesn't conflict).

**Error 4: "Nest can't resolve dependencies of PatientsService"**
```
Nest can't resolve dependencies of PatientsService
```
**Fix:** You added something to the constructor of PatientsService but didn't add it to the module's `providers` array. Make sure `PrismaModule` is imported in `patients.module.ts`.

**Error 5: CORS blocking requests from frontend**
```
Access to fetch at 'http://localhost:3001/patients' from origin 'http://localhost:3000' has been blocked by CORS policy
```
**Fix:** Add `app.enableCors()` in `main.ts`. Make sure it's added BEFORE `app.listen()`.

---

## 🏥 THE PROJECT — Mini Ayurvena Gets a Backend

By the end of Phase 7:

```
hospital-api/
├── src/
│   ├── main.ts                    ← Entry point, CORS enabled
│   ├── app.module.ts
│   ├── patients/
│   │   ├── patients.module.ts
│   │   ├── patients.controller.ts  ← 5 endpoints
│   │   ├── patients.service.ts     ← Business logic
│   │   └── dto/
│   │       ├── create-patient.dto.ts
│   │       └── update-patient.dto.ts
│   ├── doctors/
│   │   └── ...                     ← Same pattern
│   └── appointments/
│       └── ...                     ← Same pattern
```

**Your Next.js app is now a REAL full-stack app.** It calls a real backend API that processes requests and returns real data. When Phase 8 adds a database, the data will even survive server restarts.

---

## 📚 WANT TO GO DEEPER?

- **NestJS Documentation:** `https://docs.nestjs.com/` — Complete docs. Read the "Controllers" and "Providers" sections.
- **Postman Learning Center:** `https://learning.postman.com/` — All things Postman.
- **REST API Tutorial:** `https://restapitutorial.com/` — HTTP methods and status codes explained.

---

## ✅ BEFORE YOU MOVE ON

- [ ] What does `GET /patients` do? (Returns all patients)
- [ ] What does `POST /patients` do? (Creates a new patient)
- [ ] What does `DELETE /patients/1` do? (Deletes patient with id 1)
- [ ] What does a 201 status code mean? (Created)
- [ ] What does a 404 status code mean? (Not Found)
- [ ] What does a 400 status code mean? (Bad Request — client sent invalid data)
- [ ] What does CORS do? (Allows frontend and backend on different ports to talk)
- [ ] What's the difference between a Controller and a Service in NestJS? (Controller = HTTP handling, Service = business logic)
- [ ] What does `@Body()` do in a NestJS controller? (Extracts the request body)
- [ ] What does `@Param("id")` do? (Extracts a route parameter)

If you got all 10 — you're ready for Phase 8.

---

## 📤 HOW TO SUBMIT

```bash
git add .
git commit -m "phase 7 complete: nestjs backend api with crud endpoints"
git push origin manasa
```

Then send the GitHub link to **Shivaganesh**.

---

## 👀 NEXT PHASE TEASER

**Phase 8: PostgreSQL + Prisma.** Your server's data disappears every time you restart it. That's about to change. PostgreSQL is a real database that saves everything forever. Prisma is the tool that connects your NestJS code to PostgreSQL with zero SQL. By the end, your data survives everything.

Go to `08-POSTGRESQL-PRISMA.md` when you're ready.
