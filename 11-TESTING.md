# PHASE 11 — Testing & Quality Assurance

**Duration:** 3 weeks
**Goal:** Every service has unit tests. Every component renders correctly. Critical user flows are covered by E2E tests.

---

## 📋 WHAT'S IN THIS PHASE

- [The Testing Pyramid](#concept-1-the-testing-pyramid)
- [Jest — Writing Unit Tests](#concept-2-jest--the-test-runner)
- [Arrange → Act → Assert](#concept-3-the-3-as--arrange-act-assert)
- [Mocking Dependencies](#concept-4-mocking--testing-in-isolation)
- [React Component Testing](#concept-5-testing-react-components)
- [Playwright E2E Tests](#concept-6-playwright--testing-in-a-real-browser)
- [Deep Dives: Coverage, TDD, CI Pipeline](#-deep-dive-test-coverage---what-to-test)
- [Tasks: Backend → Frontend → E2E → CI](#-tasks)
- [Common Errors](#-common-errors--how-to-fix-them)

---

## 🪝 THE HOOK

Here's a scenario you've probably already experienced:

You make a "small change" to your code. Maybe you rename a function. Maybe you add a new feature. You run the app — looks fine. You push to GitHub.

The next day, Shivaganesh messages you: "The appointment booking is broken. What happened?"

Turns out your "small change" broke something you didn't think about. Stuff you didn't even test.

**Tests fix this.** You write a test once. Every time you change code, the test runs and tells you if you broke something. No surprises. No "oops I broke production."

Testing is what separates "it works on my machine" from "it works for everyone, forever."

---

## 🧠 THE ANALOGY

Think of your app as a house with many rooms.

- **Manual testing** = walking through every room every time you make a change. Exhausting. You'll skip rooms.
- **Automated tests** = motion sensors in every room. When something moves, you know immediately which room.
- **Unit tests** = sensors on individual light switches.
- **Integration tests** = sensors on entire circuits.
- **E2E tests** = sensors at every door that check the whole house works.

You don't need sensors everywhere. But the critical paths? Non-negotiable.

---

## 🛠️ THE CORE CONCEPTS

### Concept 1: The Testing Pyramid

```
        /\          E2E Tests (slow, few)
       /  \         Test the full app like a real user
      /    \
     /──────\       Integration Tests (medium)
    /        \      Test groups of components working together
   /──────────\     
  /            \    Unit Tests (fast, many)
 /              \   Test individual functions in isolation
```

**Rule of thumb:** Write lots of fast unit tests, a medium number of integration tests, and a few critical E2E tests. This catches most bugs quickly without slowing down your development.

---

### Concept 2: Jest — the test runner

**Jest** is the standard testing framework for JavaScript/TypeScript.

```bash
npm install -D jest @types/jest ts-jest
# -D = devDependencies (only needed during development)
```

**The structure of every test:**

```typescript
// File: src/patients/patients.service.spec.ts
// .spec.ts = Jest automatically finds files ending in .spec or .test

import { Test, TestingModule } from "@nestjs/testing";
import { PatientsService } from "./patients.service";

// `describe` groups related tests together
describe("PatientsService", () => {
  let service: PatientsService;

  // `beforeEach` runs before every test — sets up fresh state
  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [PatientsService],
    }).compile();

    service = module.get<PatientsService>(PatientsService);
  });

  // `it` is a single test
  it("should be defined", () => {
    expect(service).toBeDefined();
    // If service is undefined, the test fails
  });

  it("should return an empty array when no patients exist", () => {
    const result = service.findAll();
    expect(result).toEqual([]);
    // .toEqual checks deep equality — are these objects the same?
  });

  it("should add a patient", () => {
    const patient = service.create({ name: "Test", age: 25, bloodGroup: "A+" });
    expect(patient.id).toBe(1);
    expect(patient.name).toBe("Test");
    expect(service.findAll()).toHaveLength(1);
    // toHaveLength checks array length
  });
});
```

**Running tests:**
```bash
npm test
# Jest finds all .spec.ts files and runs them
# Output: PASS or FAIL with details on what failed
```

---

### Concept 3: The 3 A's — Arrange, Act, Assert

Every test follows this pattern:

```typescript
it("should search patients by name", () => {
  // ARRANGE — set up the data
  service.create({ name: "Priya Sharma", age: 25, bloodGroup: "A+" });
  service.create({ name: "Rahul Verma", age: 32, bloodGroup: "B+" });

  // ACT — do the thing you're testing
  const result = service.searchByName("priya");

  // ASSERT — check that it worked
  expect(result).toHaveLength(1);
  expect(result[0].name).toBe("Priya Sharma");
});
```

If you remember only one thing about testing, remember: **Arrange → Act → Assert**.

---

### Concept 4: Mocking — testing in isolation

When you test a NestJS service, you don't want to call the real database. That would be slow and require PostgreSQL to be running.

Instead, you **mock** the database — create a fake version that returns exactly what you tell it to.

```typescript
// Create a mock Prisma client
const mockPrisma = {
  patient: {
    findMany: jest.fn().mockResolvedValue([
      { id: 1, name: "Priya", age: 25, bloodGroup: "A+" },
      { id: 2, name: "Rahul", age: 32, bloodGroup: "B+" },
    ]),
    findUnique: jest.fn().mockResolvedValue(null),
    create: jest.fn().mockResolvedValue({ id: 3, name: "New", age: 30, bloodGroup: "O+" }),
    update: jest.fn().mockResolvedValue({ id: 1, name: "Priya Updated", age: 25, bloodGroup: "A+" }),
    delete: jest.fn().mockResolvedValue({ id: 1 }),
  },
};

// Use the mock in tests
beforeEach(async () => {
  const module = await Test.createTestingModule({
    providers: [
      PatientsService,
      { provide: PrismaClient, useValue: mockPrisma },
      // Instead of real PrismaClient, inject the mock
    ],
  }).compile();
  service = module.get(PatientsService);
});

it("should return all patients", async () => {
  const result = await service.findAll();
  expect(result).toHaveLength(2);
  expect(result[0].name).toBe("Priya");
  // Fast! No database needed. Takes milliseconds.
});
```

---

### Concept 5: Testing React components

**React Testing Library** lets you render components and test what they show.

```bash
npm install -D @testing-library/react @testing-library/jest-dom @testing-library/user-event
```

```tsx
// File: components/PatientCard.test.tsx
import { render, screen } from "@testing-library/react";
import PatientCard from "./PatientCard";

describe("PatientCard", () => {
  it("renders patient information", () => {
    // ARRANGE
    const patient = { name: "Priya Sharma", age: 25, bloodGroup: "A+" };

    // ACT — render the component
    render(<PatientCard name={patient.name} age={patient.age} bloodGroup={patient.bloodGroup} />);

    // ASSERT — check that specific text appears
    expect(screen.getByText("Priya Sharma")).toBeInTheDocument();
    // getByText finds an element with this text — fails if not found
    expect(screen.getByText("Age: 25")).toBeInTheDocument();
    expect(screen.getByText("Blood Group: A+")).toBeInTheDocument();
  });

  it("shows a placeholder when no doctor card image is available", () => {
    render(<PatientCard name="Only Name" age={30} bloodGroup="B+" />);

    // Check the card exists
    expect(screen.getByRole("heading")).toHaveTextContent("Only Name");
    // getByRole finds elements by their ARIA role
  });
});
```

**Testing button clicks:**
```tsx
import userEvent from "@testing-library/user-event";

it("calls onBook when button is clicked", async () => {
  const mockBook = jest.fn();
  // jest.fn() = a fake function that records when it's called

  render(<DoctorCard name="Dr. Sharma" specialization="Cardiologist" fee={500} onBook={mockBook} />);

  const button = screen.getByText("Book");
  await userEvent.click(button);
  // Simulate a user clicking the button

  expect(mockBook).toHaveBeenCalledTimes(1);
  // The mock function was called exactly once
});
```

---

### Concept 6: Playwright — testing in a real browser

**Playwright** opens a real browser and runs your app like a real user. It clicks buttons, fills forms, reads screens.

```bash
npm install -D @playwright/test
npx playwright install  # Downloads Chromium, Firefox, WebKit
```

```typescript
// File: e2e/appointment-booking.spec.ts
import { test, expect } from "@playwright/test";

test("user can book an appointment", async ({ page }) => {
  // ARRANGE — navigate to the page
  await page.goto("http://localhost:3000/login");
  // Open the login page in the browser

  // Fill in login form
  await page.fill('input[name="email"]', "manasa@email.com");
  await page.fill('input[name="password"]', "test123");
  await page.click('button[type="submit"]');
  // The browser types into the fields and clicks submit

  // ASSERT — we should be on the dashboard
  await expect(page).toHaveURL("http://localhost:3000/");

  // ACT — navigate to appointments
  await page.click("text=Appointments");
  await expect(page).toHaveURL(/.*appointments/);

  // Fill the booking form
  await page.selectOption("#patientSelect", "Priya Sharma");
  await page.selectOption("#doctorSelect", "Dr. Sharma");
  await page.fill("#dateInput", "2026-08-15");
  await page.fill("#timeInput", "10:00");
  await page.click("#bookBtn");

  // ASSERT — appointment appears
  await expect(page.locator(".appointment-card")).toHaveCount(1);
  // Playwright waits for the element to appear
});
```

---

## ✅ MINI CHECK-IN

1. What are the 3 A's of testing? (Arrange → Act → Assert)
2. What's the difference between unit tests and E2E tests? (Unit = small + fast, E2E = full app + slow)
3. Why do you mock the database in unit tests? (So tests are fast and don't need a real database)
4. What does `jest.fn()` do? (Creates a mock function that records how it's called)

---

## 📋 TASKS

### WEEK 1: Backend Tests

---

### 🔴 Task 1: Set up Jest in NestJS

**What to do:** NestJS comes with Jest pre-configured. Verify it works.

```bash
# In hospital-api/
npm test
```

You should see: `No tests found, exiting with code 0` (no tests yet, but Jest works).

**Success condition:** `npm test` runs without errors.

---

### 🔴 Task 2: Write tests for PatientsService

**What to do:** Test all 5 CRUD methods in PatientsService.

**File path:** `hospital-api/src/patients/patients.service.spec.ts`

```typescript
import { Test, TestingModule } from "@nestjs/testing";
import { PatientsService } from "./patients.service";
import { PrismaClient } from "@prisma/client";

describe("PatientsService", () => {
  let service: PatientsService;
  let prisma: PrismaClient;

  // Mock data
  const mockPatients = [
    { id: 1, name: "Priya Sharma", age: 25, bloodGroup: "A+", phone: "9876543210", createdAt: new Date() },
    { id: 2, name: "Rahul Verma", age: 32, bloodGroup: "B+", phone: "9123456789", createdAt: new Date() },
  ];

  const mockPrisma = {
    patient: {
      findMany: jest.fn().mockResolvedValue(mockPatients),
      findUnique: jest.fn(),
      create: jest.fn(),
      update: jest.fn(),
      delete: jest.fn(),
    },
  };

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [
        PatientsService,
        { provide: PrismaClient, useValue: mockPrisma },
      ],
    }).compile();

    service = module.get<PatientsService>(PatientsService);
    prisma = module.get<PrismaClient>(PrismaClient);
  });

  it("should be defined", () => {
    expect(service).toBeDefined();
  });

  it("should return all patients", async () => {
    const result = await service.findAll();
    expect(result).toEqual(mockPatients);
    expect(mockPrisma.patient.findMany).toHaveBeenCalledTimes(1);
  });

  it("should return a patient by id", async () => {
    mockPrisma.patient.findUnique.mockResolvedValue(mockPatients[0]);
    // Override the mock for this specific test

    const result = await service.findOne(1);
    expect(result).toEqual(mockPatients[0]);
  });

  it("should throw NotFoundException when patient not found", async () => {
    mockPrisma.patient.findUnique.mockResolvedValue(null);
    // No patient found

    await expect(service.findOne(999)).rejects.toThrow("Patient not found");
    // .rejects.toThrow = expect the promise to reject with this error
  });

  it("should create a patient", async () => {
    const newPatient = { id: 3, name: "New Patient", age: 30, bloodGroup: "O+", phone: "9988776655", createdAt: new Date() };
    mockPrisma.patient.create.mockResolvedValue(newPatient);

    const result = await service.create({ name: "New Patient", age: 30, bloodGroup: "O+", phone: "9988776655" });
    expect(result.name).toBe("New Patient");
    expect(mockPrisma.patient.create).toHaveBeenCalledWith({
      data: { name: "New Patient", age: 30, bloodGroup: "O+", phone: "9988776655" },
    });
  });

  it("should update a patient", async () => {
    const updated = { ...mockPatients[0], name: "Priya Updated" };
    mockPrisma.patient.findUnique.mockResolvedValue(mockPatients[0]);
    mockPrisma.patient.update.mockResolvedValue(updated);

    const result = await service.update(1, { name: "Priya Updated" });
    expect(result.name).toBe("Priya Updated");
  });

  it("should delete a patient", async () => {
    mockPrisma.patient.findUnique.mockResolvedValue(mockPatients[0]);

    await service.remove(1);
    expect(mockPrisma.patient.delete).toHaveBeenCalledWith({ where: { id: 1 } });
  });
});
```

**Success condition:** `npm test` shows all 6 tests passing (PASS).

**Stuck? Ask freebuff:**
> "I'm writing tests for PatientsService but `npm test` gives this error: [paste error]. Here's my test file: [paste code]"

---

### 🔴 Task 3: Test edge cases

**What to do:** Add tests for edge cases in PatientsService.

```typescript
it("should return empty array when no patients exist", async () => {
  mockPrisma.patient.findMany.mockResolvedValue([]);

  const result = await service.findAll();
  expect(result).toEqual([]);
});

it("should handle creating a patient with minimum fields", async () => {
  const minimalPatient = { id: 1, name: "Minimal", age: 0, bloodGroup: "A+", phone: "0000000000", createdAt: new Date() };
  mockPrisma.patient.create.mockResolvedValue(minimalPatient);

  const result = await service.create({ name: "Minimal", age: 0, bloodGroup: "A+", phone: "0000000000" });
  expect(result).toBeDefined();
});

it("should not throw when deleting existing patient", async () => {
  mockPrisma.patient.findUnique.mockResolvedValue(mockPatients[0]);

  await expect(service.remove(1)).resolves.not.toThrow();
});
```

**Success condition:** All 9 tests pass.

---

### 🔴 Task 4: Test DoctorsService and AppointmentsService

**What to do:** Write the same set of tests for DoctorsService and AppointmentsService.

**File path:** `hospital-api/src/doctors/doctors.service.spec.ts`
**File path:** `hospital-api/src/appointments/appointments.service.spec.ts`

Test at minimum:
- ✅ findAll returns data
- ✅ findOne returns correct item
- ✅ findOne throws NotFoundException for invalid ID
- ✅ create adds an item
- ✅ delete removes an item

**Success condition:** `npm test` shows 15+ tests all passing.

---

### WEEK 2: Frontend Tests

---

### 🔴 Task 5: Set up React Testing Library

**What to do:** Install testing libraries and create a test config.

```bash
# In mini-ayurvena/
npm install -D @testing-library/react @testing-library/jest-dom @testing-library/user-event jest-environment-jsdom
```

Create `jest.config.ts`:
```typescript
import type { Config } from "jest";

const config: Config = {
  testEnvironment: "jsdom",
  setupFiles: ["<rootDir>/jest.setup.ts"],
  // setupFiles runs before each test suite — good for importing @testing-library/jest-dom
  transform: { "^.+\\.(ts|tsx)$": "ts-jest" },
};

export default config;
```

**Success condition:** `npm test` runs (even if it finds 0 tests).

---

### 🔴 Task 6: Test PatientCard and DoctorCard components

**What to do:** Write tests for your UI components.

```tsx
// File: components/PatientCard.test.tsx
import { render, screen } from "@testing-library/react";
import PatientCard from "./PatientCard";

describe("PatientCard", () => {
  const defaultProps = {
    name: "Priya Sharma",
    age: 25,
    bloodGroup: "A+",
  };

  it("renders patient name", () => {
    render(<PatientCard {...defaultProps} />);
    expect(screen.getByText("Priya Sharma")).toBeInTheDocument();
  });

  it("renders patient age", () => {
    render(<PatientCard {...defaultProps} />);
    expect(screen.getByText("Age: 25")).toBeInTheDocument();
  });

  it("renders blood group", () => {
    render(<PatientCard {...defaultProps} />);
    expect(screen.getByText("Blood Group: A+")).toBeInTheDocument();
  });

  it("has correct role for screen readers", () => {
    render(<PatientCard {...defaultProps} />);
    expect(screen.getByRole("heading")).toHaveTextContent("Priya Sharma");
  });
});
```

**Success condition:** All component tests pass.

---

### 🔴 Task 7: Test the login form

**What to do:** Test that the login form works correctly.

```tsx
// File: app/login/__tests__/login.test.tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import LoginPage from "../page";

// Mock next-auth
jest.mock("next-auth/react", () => ({
  signIn: jest.fn(),
  useSession: jest.fn(() => ({ data: null, status: "unauthenticated" })),
}));

describe("Login Page", () => {
  it("renders login form", () => {
    render(<LoginPage />);

    expect(screen.getByPlaceholderText("Email")).toBeInTheDocument();
    expect(screen.getByPlaceholderText("Password")).toBeInTheDocument();
    expect(screen.getByRole("button", { name: /sign in/i })).toBeInTheDocument();
  });

  it("shows error message on failed login", async () => {
    const mockSignIn = require("next-auth/react").signIn;
    mockSignIn.mockResolvedValue({ error: "Invalid credentials" });

    render(<LoginPage />);

    await userEvent.type(screen.getByPlaceholderText("Email"), "wrong@email.com");
    await userEvent.type(screen.getByPlaceholderText("Password"), "wrongpass");
    await userEvent.click(screen.getByRole("button", { name: /sign in/i }));

    // Error message should appear
    const errorMsg = await screen.findByText(/Invalid credentials/i);
    expect(errorMsg).toBeInTheDocument();
  });
});
```

**Success condition:** Login form tests pass, including the error state.

---

### 🟡 Task 8: Test Navbar auth state

**What to do:** Test that Navbar shows correct buttons based on auth state.

```tsx
it("shows login button when not authenticated", () => {
  render(<Navbar />);
  // No session = logged out

  expect(screen.getByText("Login")).toBeInTheDocument();
  expect(screen.queryByText("Logout")).not.toBeInTheDocument();
});

it("shows logout and username when authenticated", () => {
  const mockSession = {
    user: { name: "Manasa", email: "manasa@email.com", role: "PATIENT" },
  };

  render(
    <SessionProvider session={mockSession}>
      <Navbar />
    </SessionProvider>
  );

  expect(screen.getByText("Manasa")).toBeInTheDocument();
  expect(screen.getByText("Logout")).toBeInTheDocument();
});
```

---

### WEEK 3: E2E Tests & CI

---

### 🔴 Task 9: Write an E2E test for booking

**What to do:** Write a Playwright test that logs in and books an appointment.

**File path:** `mini-ayurvena/e2e/appointment-booking.spec.ts`

```typescript
import { test, expect } from "@playwright/test";

test.describe("Appointment Booking Flow", () => {
  test("login and book an appointment", async ({ page }) => {
    // 1. Go to login page
    await page.goto("http://localhost:3000/login");

    // 2. Fill login form
    await page.fill('input[name="email"]', "manasa@email.com");
    await page.fill('input[name="password"]', "test123");
    await page.click('button[type="submit"]');

    // 3. Verify we're logged in (redirected to dashboard)
    await expect(page.locator("text=Welcome to Mini Ayurvena")).toBeVisible();

    // 4. Navigate to appointments page
    await page.click("text=Appointments");
    await expect(page).toHaveURL(/.*appointments/);

    // 5. Fill appointment form
    await page.selectOption("#patientSelect", "Priya Sharma");
    await page.selectOption("#doctorSelect", "Dr. Sharma");
    await page.fill("#dateInput", "2026-08-15");
    await page.fill("#timeInput", "10:00");
    await page.click("#bookBtn");

    // 6. Verify appointment appears
    await expect(page.locator(".appointment-card")).toHaveCount(1);
  });

  test("shows error when trying to book without filling form", async ({ page }) => {
    await page.goto("http://localhost:3000/appointments");
    await page.click("#bookBtn");

    // Form validation should catch empty fields
    await expect(page.locator("text=Please select a patient")).toBeVisible();
  });
});
```

**Success condition:** E2E tests run and pass. (You may need to start the dev server first.)

---

### 🔴 Task 10: Set up GitHub Actions for CI

**What to do:** Create a GitHub Actions workflow that runs tests on every push.

**File path:** `.github/workflows/ci.yml`

```yaml
name: CI Pipeline

on:
  push:
    branches: [main, manasa]
  pull_request:
    branches: [main]

jobs:
  test-backend:
    runs-on: ubuntu-latest

    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
          POSTGRES_DB: mini_ayurvena_test
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    defaults:
      run:
        working-directory: ./hospital-api

    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: "npm"
          cache-dependency-path: ./hospital-api/package-lock.json

      - run: npm ci
      - run: npx prisma migrate deploy
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/mini_ayurvena_test

      - run: npm test
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/mini_ayurvena_test

  test-frontend:
    runs-on: ubuntu-latest

    defaults:
      run:
        working-directory: ./mini-ayurvena

    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: "npm"
          cache-dependency-path: ./mini-ayurvena/package-lock.json

      - run: npm ci
      - run: npm test
```

**Now every push runs tests automatically.** If tests fail, the push is rejected. No broken code reaches production.

**Success condition:** Push to GitHub → Actions tab shows both workflows running → green checkmarks.

---

### 🟡 Task 11: Test appointment conflict checker

**What to do:** Add a test for the appointment conflict checker.

```typescript
it("should reject overlapping appointments for the same doctor", async () => {
  // ARRANGE — doctor already has an appointment at 10:00
  mockPrisma.appointment.findFirst.mockResolvedValue({
    id: 1, patientId: 1, doctorId: 1, date: "2026-08-15", time: "10:00", status: "PENDING"
  });

  // ACT — try to book the same slot
  const result = service.isSlotAvailable(1, "2026-08-15", "10:00");

  // ASSERT — should be unavailable
  expect(result).toBe(false);
});

it("should allow appointments at different times", async () => {
  mockPrisma.appointment.findFirst.mockResolvedValue(null);
  // No existing appointment found

  const result = service.isSlotAvailable(1, "2026-08-15", "14:00");
  expect(result).toBe(true);
});
```

---

### 🟢 Task 12: Set up test coverage

**What to do:** Add coverage reporting to your test setup.

```json
// In package.json scripts:
"test:coverage": "jest --coverage"
```

Run `npm run test:coverage`. It creates a `coverage/` folder with an HTML report showing which lines are tested. Open `coverage/lcov-report/index.html` in Chrome.

**Success condition:** Coverage report shows what's tested and what's not. Aim for 70%+ coverage on critical services.

---

## ⚠️ COMMON ERRORS & HOW TO FIX THEM

**Error 1: `npm test` says "No tests found"**
```
No tests found, exiting with code 0
```
**Fix:** Jest looks for files matching `*.spec.ts` or `*.test.ts`. Make sure your test file ends with `.spec.ts`. Also check that the file is inside the `src/` directory (Jest's default root).

**Error 2: "Cannot find module '@nestjs/testing'"**
```
Cannot find module '@nestjs/testing' from 'patients.service.spec.ts'
```
**Fix:** You didn't install dev dependencies. Run `npm install -D @nestjs/testing`. NestJS testing utilities are dev dependencies — needed for tests, not for running the app.

**Error 3: "connect ECONNREFUSED :5432" during CI**
```
Error: connect ECONNREFUSED ::1:5432
```
**Fix:** Your tests need a database, but the database isn't running in CI. Make sure your GitHub Actions workflow has the PostgreSQL service configured (see the CI config in Task 10).

**Error 4: Playwright can't find elements on the page**
```
Error: locator.click: Target closed
```
**Fix:** The page might not have loaded yet. Use `await page.waitForSelector('.appointment-card')` or `await expect(page.locator('.appointment-card')).toBeVisible()` instead of immediate `.click()`. Playwright is fast — sometimes faster than your app renders.

**Error 5: "Your test suite must contain at least one test"**
```
Your test suite must contain at least one test.
```
**Fix:** You created a `.spec.ts` file but didn't write any `it()` or `test()` blocks. Add at least one test, or delete the file if you don't need it.

---

## 🏥 THE PROJECT — Mini Ayurvena Gets Tested

By the end of Phase 11:

```
hospital-api/
├── src/patients/patients.service.spec.ts    ✅ 6+ tests
├── src/doctors/doctors.service.spec.ts       ✅ 6+ tests
├── src/appointments/appointments.service.spec.ts ✅ 6+ tests
└── coverage/                                  ← Coverage report

mini-ayurvena/
├── components/PatientCard.test.tsx           ✅ 4 tests
├── components/DoctorCard.test.tsx            ✅ 4 tests
├── app/login/__tests__/login.test.tsx        ✅ 2 tests
├── e2e/appointment-booking.spec.ts           ✅ 2 E2E tests
└── .github/workflows/ci.yml                  ← Auto-runs all tests

.github/workflows/ci.yml                      ← GitHub Actions CI
```

**You now have:** 20+ unit tests, component tests, and E2E tests. Every push runs them automatically.

---

## 📚 WANT TO GO DEEPER?

- **Jest Docs:** `https://jestjs.io/docs/getting-started`
- **React Testing Library:** `https://testing-library.com/docs/react-testing-library/intro`
- **Playwright:** `https://playwright.dev/docs/intro`
- **Testing Trophy vs Pyramid:** `https://kentcdodds.com/blog/the-testing-trophy-and-testing-classifications`

---

## ✅ BEFORE YOU MOVE ON

- [ ] What are the 3 A's of testing? (Arrange → Act → Assert)
- [ ] What does `jest.fn()` create? (A mock function)
- [ ] Why mock the database in unit tests? (Speed, isolation, no external dependencies)
- [ ] What's the difference between unit and E2E tests? (Unit = isolated, fast. E2E = full flow, slow)
- [ ] How do you check a function was called in Jest? (`expect(mockFn).toHaveBeenCalledWith(...)`)
- [ ] What does `screen.getByText("Hello")` do? (Finds an element containing "Hello")
- [ ] How do you simulate a button click in tests? (`userEvent.click(button)`)
- [ ] What does `.rejects.toThrow()` check? (That a promise rejects with an error)
- [ ] What file pattern does Jest look for? (`*.spec.ts` or `*.test.ts`)
- [ ] What does GitHub Actions CI do? (Runs tests automatically on every push)

If you got all 10 — you're ready for Phase 12.

---

## 📤 HOW TO SUBMIT

```bash
git add .
git commit -m "phase 11 complete: testing with jest, playwright, and ci pipeline"
git push origin manasa
```

Then send the GitHub link to **Shivaganesh**.

---

## 👀 NEXT PHASE TEASER

**Phase 12: Security & Production Readiness.** Your app works. Your tests pass. But is it safe? Could someone steal data? Could they crash your server? This phase teaches you to harden your app against real-world attacks and optimize it for real users. This is what separates a side project from a production app.

Go to `12-SECURITY-PRODUCTION.md` when you're ready.
