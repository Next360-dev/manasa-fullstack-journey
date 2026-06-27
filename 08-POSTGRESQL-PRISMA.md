# PHASE 8 — PostgreSQL & Prisma

**Duration:** 3 weeks
**Goal:** You can design a database schema. You can write SQL. You can connect PostgreSQL to NestJS with Prisma.

---

## 📋 WHAT'S IN THIS PHASE

- [Relational Databases & Tables](#concept-1-what-is-a-relational-database)
- [SQL: SELECT, INSERT, UPDATE, DELETE](#concept-2-core-sql--the-language-of-databases)
- [Primary Keys & Foreign Keys](#concept-3-primary-keys-and-foreign-keys)
- [Prisma Schema & Migrations](#concept-4-prisma--typescript-for-your-database)
- [Prisma CRUD Operations](#concept-5-prisma-crud--the-actual-queries)
- [Deep Dives: Indexing, Transactions, Raw SQL](#-deep-dive-database-indexing--making-queries-fast)
- [Tasks: SQL → Prisma → Seed → Connect to Frontend](#-tasks)
- [Common Errors](#-common-errors--how-to-fix-them)

---

## 🪝 THE HOOK

Right now, your server stores data in a JavaScript array. That means:

1. **Restart the server → data is gone.** Every time you save code and restart, you lose everything.
2. **Two people can't use it at once.** If Manasa adds a patient and Priya adds one at the same time, one of them gets lost.
3. **Your data is in memory.** If your computer crashes, it's all gone.

This is why real apps use databases. A **database** is a separate program that saves data permanently. It handles multiple users, never forgets, and never loses data.

PostgreSQL is one of the most popular databases in the world. Prisma makes it easy to use from TypeScript.

---

## 🧠 THE ANALOGY

```
Server memory = Whiteboard — fast, easy, erased when you leave the room
PostgreSQL = Filing cabinet — everything is saved, survives anything, anyone can open it
```

Prisma is the tool that writes and reads your filing cabinet for you. You tell it the structure of your data (the schema), and it handles everything else.

---

## 🛠️ THE CORE CONCEPTS

### Concept 1: What is a relational database?

A **relational database** stores data in **tables** (like Excel sheets). Each table has **columns** (fields) and **rows** (records).

```
Table: patients
┌─────┬──────────────┬─────┬─────────────┐
│ id  │ name         │ age │ blood_group │
├─────┼──────────────┼─────┼─────────────┤
│ 1   │ Priya Sharma │ 25  │ A+          │
│ 2   │ Rahul Verma  │ 32  │ B+          │
│ 3   │ Ananya Patel │ 28  │ O+          │
└─────┴──────────────┴─────┴─────────────┘
```

Tables can be **related** to each other with **foreign keys**. An appointment belongs to a patient (patientId) and a doctor (doctorId).

```
Table: appointments
┌─────┬───────────┬──────────┬────────────┬───────┬──────────┐
│ id  │ patientId │ doctorId │ date       │ time  │ status   │
├─────┼───────────┼──────────┼────────────┼───────┼──────────┤
│ 1   │ 1         │ 1        │ 2026-07-10 │ 10:00 │ PENDING  │
│ 2   │ 2         │ 1        │ 2026-07-10 │ 11:00 │ CONFIRMED│
└─────┴───────────┴──────────┴────────────┴───────┴──────────┘
```

This is called a **relational** database — because the tables are related to each other.

---

### Concept 2: Core SQL — the language of databases

**SQL** (Structured Query Language) is how you talk to databases directly. Even with Prisma doing most of the work, knowing SQL is important.

```sql
-- SELECT — read data
SELECT * FROM patients;
-- Returns all columns (*) from the patients table

SELECT name, age FROM patients WHERE blood_group = 'A+';
-- Returns only name and age of patients with A+ blood

-- INSERT — add data
INSERT INTO patients (name, age, blood_group) VALUES ('Priya', 25, 'A+');

-- UPDATE — change data
UPDATE patients SET age = 26 WHERE id = 1;

-- DELETE — remove data
DELETE FROM patients WHERE id = 1;

-- JOIN — combine data from multiple tables
SELECT 
  appointments.id,
  patients.name AS patient_name,
  doctors.name AS doctor_name,
  appointments.date,
  appointments.time
FROM appointments
JOIN patients ON appointments.patientId = patients.id
JOIN doctors ON appointments.doctorId = doctors.id;
-- This returns appointments WITH the patient name and doctor name in one query
```

---

### Concept 3: Primary keys and foreign keys

**Primary key** = the unique identifier for each row. Usually `id`. Every table has one.

**Foreign key** = a column that contains the primary key of ANOTHER table. This is how tables relate.

```
patients.id (primary key) ←─ appointments.patientId (foreign key)
doctors.id (primary key)   ←─ appointments.doctorId (foreign key)
```

An appointment's `patientId` value must match a real patient's `id`. PostgreSQL enforces this — you can't create an appointment for a patient that doesn't exist.

---

### Concept 4: Prisma — TypeScript for your database

**Prisma** lets you define your database schema in a TypeScript-like file. It then:
1. Creates the actual tables in PostgreSQL
2. Gives you TypeScript functions to query the database (no raw SQL needed)
3. Generates TypeScript types for everything

```prisma
// schema.prisma — the single source of truth for your database

model Patient {
  id          Int           @id @default(autoincrement())
  // @id = primary key. @default(autoincrement()) = auto-generate 1, 2, 3...

  name        String
  age         Int
  phone       String        @unique
  // @unique = no two patients can have the same phone number

  bloodGroup  String
  createdAt   DateTime      @default(now())
  // @default(now()) = automatically set to current date/time when created

  appointments Appointment[]
  // One patient can have MANY appointments (one-to-many relationship)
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
  // @relation tells Prisma: "this is a foreign key"
  // A patientId must match a real Patient.id
  // A doctorId must match a real Doctor.id
}
```

**Prisma workflow:**
1. Write/edit `schema.prisma`
2. Run `npx prisma migrate dev --name describe_change`
3. Prisma generates the SQL and runs it against PostgreSQL
4. Tables are created/updated
5. Prisma generates TypeScript types
6. Use `prisma.patient.findMany()` in your NestJS services

---

### Concept 5: Prisma CRUD — the actual queries

```typescript
import { PrismaClient } from "@prisma/client";
const prisma = new PrismaClient();

// CREATE
const patient = await prisma.patient.create({
  data: {
    name: "Priya Sharma",
    age: 25,
    phone: "9876543210",
    bloodGroup: "A+"
  }
});

// READ ALL
const patients = await prisma.patient.findMany();

// READ ONE
const patient = await prisma.patient.findUnique({
  where: { id: 1 }
});

// READ with filter
const matches = await prisma.patient.findMany({
  where: { bloodGroup: "A+" }
});

// UPDATE
const patient = await prisma.patient.update({
  where: { id: 1 },
  data: { age: 26 }
});

// DELETE
await prisma.patient.delete({
  where: { id: 1 }
});

// READ with RELATIONS (JOIN)
const appointments = await prisma.appointment.findMany({
  include: {
    patient: true,   // Include the full patient object
    doctor: true     // Include the full doctor object
  }
});
```

Notice how the Prisma queries look almost exactly like the NestJS service functions you wrote in Phase 7? That's by design. You just replace `this.patients.find()` with `prisma.patient.findMany()`.

---

### 🧠 Deep Dive: Database Indexing — Making Queries Fast

Without an index, finding a patient by name means PostgreSQL reads EVERY ROW in the patients table. If you have 1 million patients, that's 1 million rows checked. **A full table scan.**

An **index** is like the index at the back of a textbook. Instead of reading every page to find "Dr. Sharma," you look in the index, find "Sharma → page 392," and turn directly there.

```prisma
// In Prisma, add @unique or @@index to create indexes:
model Patient {
  id          Int      @id @default(autoincrement())
  name        String
  age         Int
  phone       String   @unique  // Creates a UNIQUE index — fast lookups by phone
  bloodGroup  String
  createdAt   DateTime @default(now())

  @@index([name])              // Index for searching by name
  @@index([bloodGroup])        // Index for filtering by blood group
  @@index([age])               // Index for sorting/filtering by age
  // These are called "composite indexes" — index on multiple fields:
  @@index([bloodGroup, age])   // For queries like "A+ patients over 30"

  appointments Appointment[]
}
```

**When to add indexes:**
- Fields you search by (`WHERE name = '...'`)
- Fields you sort by (`ORDER BY age`)
- Foreign keys (`patientId`, `doctorId`) — Prisma does this automatically
- Fields you filter by (`WHERE bloodGroup = 'A+'`)

**When NOT to add indexes:**
- Small tables (under 1000 rows — PostgreSQL reads them faster than checking an index)
- Fields you never search or filter by
- Fields that change frequently (indexes slow down writes)

**Check if your query uses an index (EXPLAIN ANALYZE):**
```sql
EXPLAIN ANALYZE SELECT * FROM patients WHERE name = 'Priya Sharma';
```
If you see "Seq Scan" (sequential scan = full table read), you need an index.
If you see "Index Scan" or "Bitmap Heap Scan," your index is working.

---

### 🧠 Deep Dive: Transactions — All or Nothing

A **transaction** ensures that a group of database operations either ALL succeed or ALL fail. No partial updates.

**Real example — booking an appointment:**
1. Check if the doctor is available
2. Create the appointment
3. Update the doctor's schedule

If step 2 succeeds but step 3 fails, you have an appointment that isn't reflected in the schedule. That's a bug.

```typescript
import { PrismaClient } from "@prisma/client";
const prisma = new PrismaClient();

async function bookAppointment(patientId: number, doctorId: number, date: string, time: string) {
  // The $transaction function runs everything in a transaction
  return await prisma.$transaction(async (tx) => {
    // tx = the transaction client — use this instead of prisma

    // Step 1: Check doctor availability
    const existingAppointment = await tx.appointment.findFirst({
      where: { doctorId, date, time, status: { not: "CANCELLED" } }
    });

    if (existingAppointment) {
      throw new Error("Doctor is not available at this time");
    }

    // Step 2: Create the appointment
    const appointment = await tx.appointment.create({
      data: { patientId, doctorId, date, time, status: "PENDING" }
    });

    // Step 3: Log the booking (if this fails, step 2 is rolled back)
    await tx.auditLog.create({
      data: {
        action: "BOOK_APPOINTMENT",
        appointmentId: appointment.id,
        timestamp: new Date()
      }
    });

    return appointment;
  });
  // If ANY step throws an error, ALL changes are rolled back
  // The database is left exactly as it was before the transaction started
}
```

**Why transactions matter for Mini Ayurvena:**
- Booking appointments without conflicts
- Registering a patient and creating their first appointment in one go
- Updating a doctor's fee and logging the change
- Any operation where "half-done" is worse than "not done"

---

### 🧠 Deep Dive: Raw SQL in Prisma — When You Need More Power

Prisma handles 95% of your queries. But sometimes you need raw SQL — complex reports, full-text search, or database-specific features.

```typescript
// Raw query — returns an array of plain objects
const patients = await prisma.$queryRaw`
  SELECT id, name, age, "bloodGroup" as "bloodGroup"
  FROM patients
  WHERE age > ${minAge}
  ORDER BY name
`;
// Note: Use $queryRaw for SELECT queries
// Use template literals with ${} for parameters (safe from SQL injection)

// Raw execute — for INSERT, UPDATE, DELETE
const result = await prisma.$executeRaw`
  UPDATE patients
  SET age = ${newAge}
  WHERE id = ${patientId}
`;
// Returns the number of rows affected

// Complex report example — appointments per doctor with counts:
const report = await prisma.$queryRaw`
  SELECT
    d.name as doctor_name,
    d.specialization,
    COUNT(a.id) as total_appointments,
    COUNT(CASE WHEN a.status = 'PENDING' THEN 1 END) as pending,
    COUNT(CASE WHEN a.status = 'CONFIRMED' THEN 1 END) as confirmed
  FROM doctors d
  LEFT JOIN appointments a ON a."doctorId" = d.id
  GROUP BY d.id, d.name, d.specialization
  ORDER BY total_appointments DESC
`;
```

**⚠️ Raw SQL rules:**
- Always use ${variable} template parameters — NEVER concatenate strings into SQL
- This prevents SQL injection (a hacker tricking your database into running malicious code)
- Prisma's regular queries are SQL-injection-proof. Raw queries are not unless you use parameters

**When to use raw SQL:**
- Complex aggregation (GROUP BY with multiple conditions)
- Full-text search (`WHERE name ILIKE '%search%'` is PostgreSQL-specific)
- Performance-critical queries (you can write more optimized SQL than Prisma generates)
- Database-specific features (PostGIS for location, tsvector for search)

---

## ✅ MINI CHECK-IN

1. What is a primary key? (The unique ID for each row in a table)
2. What is a foreign key? (A column that references the primary key of another table)
3. What does `npx prisma migrate dev` do? (Creates/updates database tables from your schema)

---

## 📋 TASKS

### WEEK 1: SQL Basics

---

### 🔴 Task 1: Install PostgreSQL and create a database

**What to do:** Install PostgreSQL and create a database for Mini Ayurvena.

**Download:** `https://www.postgresql.org/download/windows/`

During installation:
- Set a password (write it down — you'll need it)
- Leave the default port (5432)

After installation, open **pgAdmin** (a GUI tool that comes with PostgreSQL):
1. Right-click "Databases" → Create → Database
2. Name: `mini_ayurvena`
3. Save

Or use the terminal:
```bash
# Connect to PostgreSQL
psql -U postgres

# Create database
CREATE DATABASE mini_ayurvena;

# Connect to the new database
\c mini_ayurvena;
```

**Success condition:** The `mini_ayurvena` database exists.

---

### 🔴 Task 2: Create tables with SQL

**What to do:** Run SQL commands to create the 3 tables manually.

```sql
-- In psql or pgAdmin query tool:

CREATE TABLE patients (
  id SERIAL PRIMARY KEY,
  -- SERIAL = auto-incrementing integer
  name VARCHAR(100) NOT NULL,
  age INTEGER NOT NULL,
  phone VARCHAR(15) UNIQUE NOT NULL,
  "bloodGroup" VARCHAR(5) NOT NULL,
  "createdAt" TIMESTAMP DEFAULT NOW()
);

CREATE TABLE doctors (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  specialization VARCHAR(100) NOT NULL,
  fee INTEGER NOT NULL,
  "createdAt" TIMESTAMP DEFAULT NOW()
);

CREATE TABLE appointments (
  id SERIAL PRIMARY KEY,
  "patientId" INTEGER NOT NULL REFERENCES patients(id),
  "doctorId" INTEGER NOT NULL REFERENCES doctors(id),
  date VARCHAR(20) NOT NULL,
  time VARCHAR(10) NOT NULL,
  status VARCHAR(20) DEFAULT 'PENDING',
  "createdAt" TIMESTAMP DEFAULT NOW()
);

-- Insert some data to test
INSERT INTO patients (name, age, phone, "bloodGroup") VALUES
('Priya Sharma', 25, '9876543210', 'A+'),
('Rahul Verma', 32, '9123456789', 'B+'),
('Ananya Patel', 28, '9988776655', 'O+');

INSERT INTO doctors (name, specialization, fee) VALUES
('Dr. Sharma', 'Cardiologist', 500),
('Dr. Verma', 'Neurologist', 800),
('Dr. Patel', 'Pediatrician', 400);

-- Query with JOIN
SELECT a.id, p.name AS patient, d.name AS doctor, a.date, a.time, a.status
FROM appointments a
JOIN patients p ON a."patientId" = p.id
JOIN doctors d ON a."doctorId" = d.id;
```

**Success condition:** All 3 tables are created. Data inserts work. The JOIN query returns results.

**Stuck? Ask freebuff:**
> "I'm trying to create the appointments table but getting this SQL error: [paste error]. Here's my CREATE TABLE statement: [paste code]"

---

### 🔴 Task 3: Draw the database schema on paper

**What to do:** Grab a pen and paper (or a whiteboard). Draw 3 boxes:

```
┌─────────────────┐
│    patients     │
├─────────────────┤
│ id (PK)         │
│ name            │
│ age             │
│ phone (unique)  │
│ bloodGroup      │
│ createdAt       │
└─────────────────┘
       │ 1
       │
       │ *
┌─────────────────┐
│  appointments   │
├─────────────────┤
│ id (PK)         │
│ patientId (FK)──┘
│ doctorId (FK)───┐
│ date            │
│ time            │
│ status          │
│ createdAt       │
└─────────────────┘
       │ *
       │
       │ 1
┌─────────────────┐
│    doctors      │
├─────────────────┤
│ id (PK)         │
│ name            │
│ specialization  │
│ fee             │
│ createdAt       │
└─────────────────┘
```

- The `1` and `*` mean "one patient has many appointments"
- PK = Primary Key, FK = Foreign Key
- The arrows show the relationships

Draw this from memory. If you can draw it correctly, you understand the schema.

**Success condition:** A correct diagram of the 3 tables and their relationships.

---

### WEEK 2: Prisma

---

### 🔴 Task 4: Set up Prisma in the NestJS project

**What to do:** Install Prisma and write the schema.

```bash
# In your hospital-api directory (the NestJS project from Phase 7)
npm install prisma @prisma/client
npx prisma init
```

This creates `prisma/schema.prisma` and a `.env` file.

**Update `.env`** with your PostgreSQL connection string:
```
DATABASE_URL="postgresql://postgres:YOUR_PASSWORD@localhost:5432/mini_ayurvena"
```

Replace `YOUR_PASSWORD` with the password you set during PostgreSQL installation.

**Write `prisma/schema.prisma`:**
```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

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
  createdAt DateTime @default(now())
  patient   Patient  @relation(fields: [patientId], references: [id])
  doctor    Doctor   @relation(fields: [doctorId], references: [id])
}
```

**Run the migration:**
```bash
npx prisma migrate dev --name init
```

This creates the 3 tables in PostgreSQL. Check pgAdmin — they should be there.

**Success condition:** `npx prisma migrate dev` completes without errors. Tables appear in PostgreSQL.

**Stuck? Ask freebuff:**
> "I ran npx prisma migrate dev and got this error: [paste error]. Here's my DATABASE_URL: [paste it, with password hidden]"

---

### 🔴 Task 5: Replace in-memory array with Prisma in PatientsService

**What to do:** Update PatientsService to use Prisma instead of an in-memory array.

```typescript
// src/patients/patients.service.ts
import { Injectable, NotFoundException } from "@nestjs/common";
import { PrismaClient } from "@prisma/client";

@Injectable()
export class PatientsService {
  private prisma = new PrismaClient();

  async findAll() {
    return await this.prisma.patient.findMany();
    // Instead of: return this.patients;
  }

  async findOne(id: number) {
    const patient = await this.prisma.patient.findUnique({
      where: { id }
    });

    if (!patient) {
      throw new NotFoundException("Patient not found");
    }

    return patient;
  }

  async create(data: { name: string; age: number; bloodGroup: string; phone: string }) {
    return await this.prisma.patient.create({
      data: {
        name: data.name,
        age: data.age,
        phone: data.phone,        // New field! Add it to your DTO too
        bloodGroup: data.bloodGroup
      }
    });
  }

  async update(id: number, data: Partial<{ name: string; age: number; bloodGroup: string; phone: string }>) {
    // First check it exists
    await this.findOne(id);

    return await this.prisma.patient.update({
      where: { id },
      data
    });
  }

  async remove(id: number) {
    await this.findOne(id);

    return await this.prisma.patient.delete({
      where: { id }
    });
  }
}
```

**Make the controller methods `async` too:**
```typescript
@Get()
async findAll() {
  return await this.patientsService.findAll();
}
```

**Success condition:** All patient endpoints still work, but now data is in PostgreSQL. Restart the server — data survives.

---

### 🔴 Task 6: Replace Doctors and Appointments services with Prisma

**What to do:** Same conversion for DoctorsService and AppointmentsService.

**DoctorsService:**
```typescript
async findAll() {
  return await this.prisma.doctor.findMany();
}

async findOne(id: number) {
  const doctor = await this.prisma.doctor.findUnique({ where: { id } });
  if (!doctor) throw new NotFoundException("Doctor not found");
  return doctor;
}

async create(data: { name: string; specialization: string; fee: number }) {
  return await this.prisma.doctor.create({ data });
}
```

**AppointmentsService:**
```typescript
async create(data: { patientId: number; doctorId: number; date: string; time: string }) {
  // Verify patient exists
  const patient = await this.prisma.patient.findUnique({ where: { id: data.patientId } });
  if (!patient) throw new NotFoundException("Patient not found");

  // Verify doctor exists
  const doctor = await this.prisma.doctor.findUnique({ where: { id: data.doctorId } });
  if (!doctor) throw new NotFoundException("Doctor not found");

  return await this.prisma.appointment.create({
    data: {
      patientId: data.patientId,
      doctorId: data.doctorId,
      date: data.date,
      time: data.time
    }
  });
}

async findByPatient(patientId: number) {
  return await this.prisma.appointment.findMany({
    where: { patientId },
    include: {
      patient: true,
      doctor: true
    }
  });
}
```

**Success condition:** All endpoints work with real database data. Creating an appointment with an invalid patientId returns a 404 error.

---

### WEEK 3: Seeds and Polish

---

### 🔴 Task 7: Create a seed file

**What to do:** Write a script that inserts initial data into the database.

**File: `prisma/seed.ts`**

First, install the seed dependencies:
```bash
npm install -D ts-node @types/node
```

**Write `prisma/seed.ts`:**
```typescript
import { PrismaClient } from "@prisma/client";
const prisma = new PrismaClient();

async function main() {
  console.log("🌱 Seeding database...");

  // Create patients
  const patient1 = await prisma.patient.create({
    data: { name: "Priya Sharma", age: 25, phone: "9876543210", bloodGroup: "A+" }
  });
  const patient2 = await prisma.patient.create({
    data: { name: "Rahul Verma", age: 32, phone: "9123456789", bloodGroup: "B+" }
  });
  const patient3 = await prisma.patient.create({
    data: { name: "Ananya Patel", age: 28, phone: "9988776655", bloodGroup: "O+" }
  });
  const patient4 = await prisma.patient.create({
    data: { name: "Vikram Singh", age: 45, phone: "9554433221", bloodGroup: "A-" }
  });
  const patient5 = await prisma.patient.create({
    data: { name: "Kavita Reddy", age: 35, phone: "9777665544", bloodGroup: "AB+" }
  });

  // Create doctors
  const doctor1 = await prisma.doctor.create({
    data: { name: "Dr. Sharma", specialization: "Cardiologist", fee: 500 }
  });
  const doctor2 = await prisma.doctor.create({
    data: { name: "Dr. Verma", specialization: "Neurologist", fee: 800 }
  });
  const doctor3 = await prisma.doctor.create({
    data: { name: "Dr. Patel", specialization: "Pediatrician", fee: 400 }
  });

  // Create appointments
  await prisma.appointment.create({
    data: { patientId: patient1.id, doctorId: doctor1.id, date: "2026-07-10", time: "10:00" }
  });
  await prisma.appointment.create({
    data: { patientId: patient2.id, doctorId: doctor1.id, date: "2026-07-10", time: "11:00" }
  });
  await prisma.appointment.create({
    data: { patientId: patient3.id, doctorId: doctor2.id, date: "2026-07-10", time: "10:00" }
  });

  console.log("✅ Seeding complete!");
}

main()
  .catch((e) => {
    console.error(e);
    process.exit(1);
  })
  .finally(async () => {
    await prisma.$disconnect();
  });
```

**Add to `package.json`:**
```json
{
  "prisma": {
    "seed": "ts-node prisma/seed.ts"
  }
}
```

**Run it:**
```bash
npx prisma db seed
```

**Success condition:** Seed runs without errors. Data appears in PostgreSQL.

---

### 🔴 Task 8: Restart and verify data persistence

**What to do:** Stop your NestJS server. Start it again. Check if data is still there.

```bash
# Stop the server (Ctrl+C)
# Start it again
npm run start:dev

# Open Postman and GET /patients
# Data should still be there
```

This is the test: if data survives a restart, you've successfully moved from in-memory storage to a real database.

**Success condition:** After restart, all patients, doctors, and appointments are still there.

---

### 🟡 Task 9: Add JOIN query in Appointments

**What to do:** When fetching appointments, include patient and doctor names.

```typescript
async findAll() {
  return await this.prisma.appointment.findMany({
    include: {
      patient: {
        select: { id: true, name: true, phone: true }
        // Only return these fields from patient
      },
      doctor: {
        select: { id: true, name: true, specialization: true, fee: true }
      }
    }
  });
}
```

**Success condition:** `GET /appointments` returns appointments with nested patient and doctor objects.

---

### 🟡 Task 10: Test unique phone constraint

**What to do:** Try to create two patients with the same phone number.

```bash
POST /patients
{
  "name": "Test Patient",
  "age": 30,
  "phone": "9876543210",  ← This phone belongs to Priya already
  "bloodGroup": "O+"
}
```

This should fail with a Prisma error (because `phone` is marked `@unique` in the schema).

**Success condition:** Duplicate phone numbers are rejected. The database enforces uniqueness.

---

### 🟢 Task 11: Add search to Patients service

**What to do:** Add a search function that filters patients by name.

```typescript
async searchByName(name: string) {
  return await this.prisma.patient.findMany({
    where: {
      name: {
        contains: name,
        mode: "insensitive"   // Case-insensitive search
      }
    }
  });
}
```

**Success condition:** `GET /patients?name=priya` returns matching patients.

---

## ⚠️ COMMON ERRORS & HOW TO FIX THEM

**Error 1: "Can't reach database server"**
```
Can't reach database server: `localhost:5432`
```
**Fix:** PostgreSQL isn't running. Open pgAdmin or run `pg_isready` to check. On Windows, check Services (search "Services" in Start Menu → find PostgreSQL → make sure it's running). Or just restart your computer.

**Error 2: "Relation 'patients' does not exist"**
```
ERROR: relation "patients" does not exist
```
**Fix:** You ran the Prisma query but the table hasn't been created yet. Run `npx prisma migrate dev` first to create all tables.

**Error 3: "Unique constraint failed on the fields: (`phone`)"**
```
Unique constraint failed on the constraint: `Patient_phone_key`
```
**Fix:** You tried to create a patient with a phone number that already exists in the database. This is working correctly! The `@unique` constraint on `phone` prevents duplicates. Enter a different phone number.

**Error 4: "Foreign key constraint failed"**
```
Foreign key constraint failed on field: `patientId`
```
**Fix:** You tried to create an appointment with a `patientId` that doesn't exist in the patients table. Make sure the patient exists first. This is PostgreSQL protecting your data integrity.

**Error 5: Prisma migrate says "No changes found"**
```
Already in sync, no changes to make
```
**Fix:** You ran `prisma migrate dev` but you didn't change the schema. Make your changes in `schema.prisma` first, then run the migration.

---

## 🏥 THE PROJECT — Mini Ayurvena Gets a Database

By the end of Phase 8:

```
hospital-api/
├── prisma/
│   ├── schema.prisma     ← 3 models: Patient, Doctor, Appointment
│   ├── seed.ts           ← Initial data
│   └── migrations/       ← Auto-generated migration files
├── src/
│   ├── patients/
│   │   └── patients.service.ts  ← Uses prisma.patient
│   ├── doctors/
│   │   └── doctors.service.ts   ← Uses prisma.doctor
│   └── appointments/
│       └── appointments.service.ts ← Uses prisma.appointment
└── .env                  ← DATABASE_URL
```

**Data now:**
- Survives server restarts ✓
- Is protected by database constraints ✓
- Can handle multiple users ✓
- Can be queried with powerful filters ✓

---

## 📚 WANT TO GO DEEPER?

- **PostgreSQL Tutorial:** `https://www.postgresqltutorial.com/` — Everything PostgreSQL
- **Prisma Docs:** `https://www.prisma.io/docs` — Read "Getting Started" and "Concepts"
- **SQL Zoo:** `https://sqlzoo.net/` — Interactive SQL exercises
- **pgAdmin Guide:** `https://www.pgadmin.org/docs/` — GUI tool for PostgreSQL

---

## ✅ BEFORE YOU MOVE ON

- [ ] What is a primary key? (Unique ID for each row in a table)
- [ ] What is a foreign key? (Column referencing another table's primary key)
- [ ] What does `@unique` do in Prisma? (Ensures no duplicate values in that column)
- [ ] What does `@default(autoincrement())` do? (Auto-generates IDs: 1, 2, 3...)
- [ ] What does `@relation` do in Prisma? (Defines a foreign key relationship)
- [ ] What does `npx prisma migrate dev` do? (Creates/updates database tables)
- [ ] What does `include: { patient: true }` do in a Prisma query? (Also fetches the related patient data — a JOIN)
- [ ] What's the difference between `findMany` and `findUnique`? (findMany = multiple results, findUnique = one result by unique field)
- [ ] Why does restarting the server no longer delete data? (Data is in PostgreSQL, not in memory)
- [ ] What command runs the seed file? (npx prisma db seed)

If you got all 10 — you're ready for Phase 9.

---

## 📤 HOW TO SUBMIT

```bash
git add .
git commit -m "phase 8 complete: postgresql database with prisma"
git push origin manasa
```

Then send the GitHub link to **Shivaganesh**.

---

## 👀 NEXT PHASE TEASER

**Phase 9: Ship it.** Everything is built. Your app works locally. Now we put it on the internet — real URL, real database, real backend. Anyone can visit. This is the final phase. After this, you're a full-stack developer.

Go to `09-FULLSTACK-PROJECT.md` when you're ready.
