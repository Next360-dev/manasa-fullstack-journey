# PHASE 4 — TypeScript

**Duration:** 3 weeks
**Goal:** You understand what TypeScript adds to JavaScript. You can add types to everything you built.

---

## 📋 WHAT'S IN THIS PHASE

- [Basic Types & Inference](#concept-1-basic-types--the-building-blocks)
- [Interfaces & Optional Fields](#concept-3-interfaces--defining-the-shape-of-an-object)
- [Enums & Generics](#concept-6-enums--named-constants)
- [Union Types & Type Guards](#concept-8-union-types--one-of-several-types)
- [type vs interface](#concept-9-type-vs-interface--when-to-use-which)
- [Deep Dives: Discriminated Unions, satisfies, Mapped Types](#-deep-dive-discriminated-unions--one-field-tells-you-everything)
- [Tasks: Calculator → Hospital Types → Generics](#-tasks)
- [Common Errors](#-common-errors--how-to-fix-them)

---

## 🪝 THE HOOK

Every JavaScript developer has had this moment:

Your app crashes. The error says something like `Cannot read property 'name' of undefined`. And you stare at your code wondering "what should have been there?"

TypeScript fixes this. Before your code even runs, TypeScript checks it and says:

"Hey, this function expects a number but you're passing a string."
"Hey, this object doesn't have a property called 'name' — did you mean 'fullName'?"

It's like having a senior dev looking over your shoulder, catching your mistakes before they become bugs.

---

## 🧠 THE ANALOGY

JavaScript is a bag where you can throw anything in — a shoe, a sandwich, a phone charger. No labels. No organization.

TypeScript is the same bag, but with labels: "this pocket only holds apples."

```javascript
// JavaScript — anything goes. No warnings. Until it crashes.
let item = "hello";
item = 42;        // Fine. No complaint.
item = true;      // Also fine. Everything is fine. Until it's not.
item.toUpperCase();
// CRASH at runtime: "item.toUpperCase is not a function" (because it's a boolean now)
```

```typescript
// TypeScript — labels on everything. Catches it before it runs.
let item: string = "hello";
item = 42;        // ERROR: Type 'number' is not assignable to type 'string'
// TypeScript catches this BEFORE you run the code
```

---

## 🛠️ THE CORE CONCEPTS

### Setup: Installing TypeScript

First, install TypeScript globally:

```bash
npm install -g typescript
```

Check it worked:
```bash
tsc --version
# Should print: Version 5.x.x
```

**How to compile TypeScript to JavaScript:**

You write a `.ts` file. TypeScript compiles it to a `.js` file. The browser runs the `.js` file.

```bash
# Write your TypeScript in hello.ts
# Then compile it:
tsc hello.ts
# This creates hello.js
```

Try it. Create `hello.ts` with this:

```typescript
function greet(name: string): string {
  return `Hello, ${name}!`;
}

console.log(greet("Manasa"));
```

Run `tsc hello.ts`. Open `hello.js`. Notice it's plain JavaScript. That's all TypeScript does — adds types during development, removes them when compiling.

---

### Concept 1: Basic types — the building blocks

```typescript
// String — text
let name: string = "Manasa";

// Number — all numbers (no separate int/float)
let age: number = 25;
let price: number = 499.99;

// Boolean — true or false
let isActive: boolean = true;

// Array — a list of the SAME type
let fruits: string[] = ["apple", "banana", "orange"];
let numbers: number[] = [1, 2, 3, 4, 5];

// Alternative array syntax (same thing):
let fruits2: Array<string> = ["apple", "banana"];

// Any — avoid this. It disables type checking entirely
let anything: any = "can be anything";
anything = 42;        // TypeScript won't complain. But this defeats the purpose.
```

**Rule:** If you write `: any`, you're doing it wrong. Only use `any` as a last resort.

---

### Concept 2: Type inference — TypeScript is smart

You don't always need to write the type. TypeScript can figure it out:

```typescript
let name = "Manasa";
// TypeScript infers this is a string. You don't need :string

let age = 25;
// TypeScript infers this is a number

// If you try to change the type, TypeScript yells:
name = 42;
// ERROR: Type 'number' is not assignable to type 'string'
```

**When to write the type explicitly:**
- Function parameters (always)
- Function return types (usually)
- When the type isn't obvious from the value (rare)

---

### Concept 3: Interfaces — defining the shape of an object

An **interface** is a contract. It says "any object that claims to be this type MUST have these properties."

```typescript
// Define the shape of a Patient
interface Patient {
  id: number;
  name: string;
  age: number;
  bloodGroup: string;
}

// Now create a patient that follows this shape
const patient1: Patient = {
  id: 1,
  name: "Priya Sharma",
  age: 25,
  bloodGroup: "A+"
};

// TypeScript checks every property:
const patient2: Patient = {
  id: 2,
  name: "Rahul Verma",
  // Missing age → ERROR: Property 'age' is missing
};

const patient3: Patient = {
  id: 3,
  name: "Ananya Patel",
  age: 28,
  bloodGroup: "O+",
  phone: "9876543210"
  // Extra property → ERROR: 'phone' does not exist in type 'Patient'
};
```

**Interfaces are compile-time only.** They disappear when TypeScript compiles to JavaScript. They don't exist in the final code. They're just for catching errors during development.

---

### Concept 4: Optional properties with `?`

Sometimes a property might not exist. Mark it with `?`:

```typescript
interface Patient {
  id: number;
  name: string;
  age: number;
  bloodGroup: string;
  phone?: string;       // Optional — might or might not exist
  email?: string;       // Optional
}

// This is valid now:
const patient1: Patient = {
  id: 1,
  name: "Priya Sharma",
  age: 25,
  bloodGroup: "A+"
  // phone and email are missing — that's okay, they're optional
};

// This is also valid:
const patient2: Patient = {
  id: 2,
  name: "Rahul Verma",
  age: 32,
  bloodGroup: "B+",
  phone: "9876543210"   // phone is here, email isn't — both fine
};
```

---

### Concept 5: Functions with types

```typescript
// Every parameter needs a type
// The return type comes after the parentheses

function add(a: number, b: number): number {
  return a + b;
}

function greet(name: string): string {
  return `Hello, ${name}!`;
}

function printPatient(patient: Patient): void {
  // void = this function doesn't return anything
  console.log(`${patient.name}, Age: ${patient.age}`);
}

// Arrow functions with types
const multiply = (a: number, b: number): number => {
  return a * b;
};

// The type system catches mistakes:
add("5", 3);   // ERROR: Argument of type 'string' is not assignable to parameter of type 'number'
```

---

### Concept 6: Enums — named constants

An **enum** is a set of named constants. Use it when a value can only be one of a few options.

```typescript
enum BloodGroup {
  A_POS = "A+",
  A_NEG = "A-",
  B_POS = "B+",
  B_NEG = "B-",
  O_POS = "O+",
  O_NEG = "O-",
  AB_POS = "AB+",
  AB_NEG = "AB-"
}

enum AppointmentStatus {
  PENDING = "PENDING",
  CONFIRMED = "CONFIRMED",
  CANCELLED = "CANCELLED"
}

// Using enums in interfaces:
interface Patient {
  id: number;
  name: string;
  age: number;
  bloodGroup: BloodGroup;  // Can only be one of the BloodGroup values
  phone?: string;
}

interface Appointment {
  id: number;
  patientId: number;
  doctorId: number;
  date: string;
  time: string;
  status: AppointmentStatus;  // Can only be PENDING, CONFIRMED, or CANCELLED
}

// Creating a patient with enum:
const patient: Patient = {
  id: 1,
  name: "Priya Sharma",
  age: 25,
  bloodGroup: BloodGroup.A_POS
  // TypeScript auto-completes the options when you start typing BloodGroup.
  // It also prevents typos — "A+" works, but what if you typed "A=" instead?
};
```

---

### Concept 7: Generics — one function, any type

A **generic** is a function/interface that works with ANY type. The type is specified when you USE it, not when you WRITE it.

```typescript
// Without generics — you'd need a separate function for each type
function firstString(arr: string[]): string {
  return arr[0];
}

function firstNumber(arr: number[]): number {
  return arr[0];
}

// With generics — ONE function for ALL types
function first<T>(arr: T[]): T {
  return arr[0];
}

// Now use it with any type:
const firstFruit = first(["apple", "banana"]);     // T = string → returns string
const firstNumber = first([1, 2, 3]);               // T = number → returns number

// The most useful generic — ApiResponse<T>:
interface ApiResponse<T> {
  success: boolean;
  data: T;
  message: string;
}

// Now a response with patients looks like this:
const response: ApiResponse<Patient[]> = {
  success: true,
  data: [
    { id: 1, name: "Priya", age: 25, bloodGroup: BloodGroup.A_POS },
    { id: 2, name: "Rahul", age: 32, bloodGroup: BloodGroup.B_POS }
  ],
  message: "Patients fetched successfully"
};

// A response with a single doctor:
const doctorResponse: ApiResponse<Doctor> = {
  success: true,
  data: { id: 1, name: "Dr. Sharma", specialization: "Cardiologist", fee: 500 },
  message: "Doctor found"
};
```

---

### Concept 8: Union types — one of several types

```typescript
// A value that can be EITHER a string OR a number
let id: string | number;
id = 123;       // Fine
id = "P-123";   // Fine
id = true;      // ERROR: boolean is not string | number

// Useful for function parameters:
function getPatient(id: string | number): Patient | undefined {
  // Search by string (name) or number (ID)
}

// Type narrowing — TypeScript gets smarter inside conditional blocks:
function formatId(id: string | number): string {
  if (typeof id === "number") {
    // Inside this block, TypeScript KNOWS id is a number
    return `ID-${id.toString()}`;
  } else {
    // Inside this block, TypeScript KNOWS id is a string
    return id;  // Already a string
  }
}
```

---

### Concept 9: `type` vs `interface` — when to use which

```typescript
// interface — defines the shape of an object. Can be extended.
interface Patient {
  id: number;
  name: string;
}

interface PatientWithPhone extends Patient {
  // extends = copy everything from Patient, then add more
  phone: string;
}

// type — can do everything interface can, plus more
type Status = "PENDING" | "CONFIRMED" | "CANCELLED";
// This is a union type — can only be one of these 3 strings

type PatientOrDoctor = Patient | Doctor;
// Union type — either a Patient or a Doctor

// Rule of thumb:
// - Use interface for object shapes (most of the time)
// - Use type for unions, primitives, and complex types
```

---

### 🧠 Deep Dive: Discriminated Unions — One Field Tells You Everything

A **discriminated union** is a pattern where a single field (the "discriminant") tells you exactly which type you're dealing with.

```typescript
// Each type has the same field "kind" with a unique literal value
interface AppointmentPending {
  kind: "pending";
  id: number;
  patientId: number;
  doctorId: number;
  date: string;
}

interface AppointmentConfirmed {
  kind: "confirmed";
  id: number;
  patientId: number;
  doctorId: number;
  date: string;
  confirmedAt: string;     // Only confirmed appointments have this
  roomNumber: string;      // Only confirmed appointments have this
}

interface AppointmentCancelled {
  kind: "cancelled";
  id: number;
  patientId: number;
  doctorId: number;
  date: string;
  cancelledAt: string;     // Only cancelled appointments have this
  reason: string;          // Only cancelled appointments have this
}

// The union of all 3 types
type Appointment = AppointmentPending | AppointmentConfirmed | AppointmentCancelled;

// Now TypeScript can narrow the type based on the "kind" field:
function handleAppointment(appointment: Appointment) {
  switch (appointment.kind) {
    case "pending":
      console.log(appointment.date);           // ✅ Available on all
      // console.log(appointment.roomNumber);   // ❌ ERROR: doesn't exist on pending
      break;
    case "confirmed":
      console.log(appointment.roomNumber);      // ✅ Only available here
      console.log(appointment.confirmedAt);     // ✅ Only available here
      break;
    case "cancelled":
      console.log(appointment.reason);          // ✅ Only available here
      break;
  }
}
```

**Why this is powerful:** TypeScript knows inside each `case` block exactly which shape the object has. You get autocomplete for the right fields and errors for wrong ones. No runtime checks needed.

---

### 🧠 Deep Dive: Type Guards — Teaching TypeScript to Know Better

Sometimes TypeScript can't figure out the type. You use a **type guard** to narrow it down.

```typescript
// typeof guard — works for primitives
function formatValue(value: string | number): string {
  if (typeof value === "string") {
    // Inside this block, TypeScript KNOWS value is a string
    return value.toUpperCase();
  }
  // Outside the if, TypeScript KNOWS value must be a number
  return `$${value.toFixed(2)}`;
}

// instanceof guard — works for classes
class Patient {
  constructor(public name: string, public age: number) {}
}

class Doctor {
  constructor(public name: string, public specialization: string) {}

  diagnose() {
    return `${this.name} is diagnosing`;
  }
}

type Person = Patient | Doctor;

function work(person: Person) {
  if (person instanceof Doctor) {
    person.diagnose();  // ✅ TypeScript knows this is a Doctor
  }
}

// Custom type guard — when you need your own check
interface Patient {
  kind: "patient";
  bloodGroup: string;
}

interface Doctor {
  kind: "doctor";
  specialization: string;
}

type Person = Patient | Doctor;

// Custom type guard function
function isPatient(person: Person): person is Patient {
  // The return type "person is Patient" tells TypeScript:
  // "if this returns true, treat the argument as Patient"
  return person.kind === "patient";
}

function handlePerson(person: Person) {
  if (isPatient(person)) {
    console.log(person.bloodGroup);  // ✅ TypeScript knows it's Patient
  } else {
    console.log(person.specialization);  // ✅ TypeScript knows it's Doctor
  }
}
```

---

### 🧠 Deep Dive: The `satisfies` Operator — Check Without Changing the Type

`satisfies` checks that a value matches a type WITHOUT changing the type. This gives you the best of both worlds — type safety AND narrow inference.

```typescript
// Without satisfies:
const config: Record<string, string | number> = {
  apiUrl: "https://api.example.com",
  port: 3001,
  debug: true  // ERROR: boolean is not string | number
};
// Problem: everything is now string | number. You lose autocomplete.
// config.apiUrl → TypeScript thinks it's string | number, not specifically string

// With satisfies:
const config = {
  apiUrl: "https://api.example.com",
  port: 3001,
  debug: true,
} satisfies Record<string, string | number | boolean>;
// config.apiUrl → TypeScript knows it's "string" specifically (narrow type inferred)
// config.port → TypeScript knows it's "number" specifically
// You get the validation but keep the narrow types!

// Real-world example — hospital API endpoints:
const endpoints = {
  getPatients: "/api/patients",
  getPatient: (id: number) => `/api/patients/${id}`,
  createPatient: "/api/patients",
} satisfies Record<string, string | ((...args: any[]) => string)>;
// endpoints.getPatients → TypeScript knows it's a string
// endpoints.getPatient → TypeScript knows it's a function
```

---

### 🧠 Deep Dive: Mapped Types — Transforming Types Dynamically

**Mapped types** let you create a new type by transforming every property of an existing type.

```typescript
interface Patient {
  id: number;
  name: string;
  age: number;
  phone: string;
}

// Make all properties readonly (can't be changed after creation)
type ReadonlyPatient = { readonly [K in keyof Patient]: Patient[K] };
// Result: { readonly id: number; readonly name: string; ... }

// Make all properties nullable
type NullablePatient = { [K in keyof Patient]: Patient[K] | null };
// Result: { id: number | null; name: string | null; ... }

// TypeScript has built-in mapped types you'll use daily:
type ReadonlyPatient = Readonly<Patient>;     // Same as above
type PartialPatient = Partial<Patient>;       // All optional
type RequiredPatient = Required<Patient>;      // All required (removes optional)
type JustName = Pick<Patient, "id" | "name">; // Only these fields
type WithoutAge = Omit<Patient, "age">;        // Everything EXCEPT age

// Real example — making an update DTO that only allows certain fields:
type PatientUpdate = Partial<Pick<Patient, "name" | "age" | "phone">>;
// Can only update: name, age, phone. All optional. id can never change.

// Another real example — form errors:
type FormErrors<T> = { [K in keyof T]?: string };
// Usage:
type PatientFormErrors = FormErrors<Patient>;
// Result: { id?: string; name?: string; age?: string; phone?: string }
```

---

### 🧠 Deep Dive: TypeScript Modules — Importing and Exporting Types

In real projects, you put each interface in its own file and import them.

```typescript
// File: types/patient.ts
export interface Patient {
  id: number;
  name: string;
  age: number;
  bloodGroup: string;
}

export enum BloodGroup {
  A_POS = "A+",
  B_POS = "B+",
  O_POS = "O+",
}

// File: types/doctor.ts
export interface Doctor {
  id: number;
  name: string;
  specialization: string;
  fee: number;
}

// File: services/patient-service.ts
// Import types from other files
import { Patient, BloodGroup } from "../types/patient";
import { Doctor } from "../types/doctor";

async function registerPatient(data: Omit<Patient, "id">): Promise<Patient> {
  // ...
}

// File: types/index.ts — barrel export (re-export everything from one place)
export type { Patient } from "./patient";
export { BloodGroup } from "./patient";
export type { Doctor } from "./doctor";
// Now other files can import from "../types" instead of "../types/patient"
```

**Module rules for TypeScript:**
- Use `export` to make types visible to other files
- Use `import` to use types from other files
- `import type` = import only types (not values). This is an optimization
- TypeScript compiles to JavaScript modules — types disappear, values stay

```typescript
// Optimized import — only imports the TYPE, not the actual module
import type { Patient } from "../types/patient";
// Same as: import { Patient } from "../types/patient";
// But "import type" tells TypeScript to erase this import during compilation
```

---

## ✅ MINI CHECK-IN

1. What does an interface do?
2. What's the difference between `name: string` and `name?: string`?
3. What's a generic?

Got them? Let's build.

---

## 📋 TASKS

### WEEK 1

---

### 🔴 Task 1: Rewrite calculator with types

**What to do:** Rewrite your calculator from Phase 3 in TypeScript with proper types.

**File path:** `04-typescript/calculator.ts`

```typescript
// Add types to every parameter and return value

function add(a: number, b: number): number {
  return a + b;
}

function subtract(a: number, b: number): number {
  // Your code here
}

function multiply(a: number, b: number): number {
  // Your code here
}

function divide(a: number, b: number): number | string {
  // Return "Cannot divide by zero" if b is 0
  // Return number otherwise
}

// This should NOT compile:
// add("hello", 5);  → Try it. See the error.

console.log(add(10, 5));
console.log(divide(10, 0));
```

**How to test:**
```bash
tsc 04-typescript/calculator.ts   # Compiles to calculator.js
node 04-typescript/calculator.js   # Run the output
```

**Success condition:** `tsc` compiles without errors. Running the JS output shows correct results.

**Stuck? Ask freebuff:**
> "I'm compiling calculator.ts but tsc gives me this error: [paste error]. Here's my code: [paste code]"

---

### 🔴 Task 2: Typed patient interface and search

**What to build:** A Patient interface, an array of typed patients, and a typed search function.

**File path:** `04-typescript/patient.ts`

```typescript
// 1. Define a Patient interface
interface Patient {
  id: number;
  name: string;
  age: number;
  phone: string;
  bloodGroup: string;
}

// 2. Create an array of 3 patients using the Patient interface
const patients: Patient[] = [
  { id: 1, name: "Priya Sharma", age: 25, phone: "9876543210", bloodGroup: "A+" },
  // Add 2 more patients
];

// 3. A search function that takes a name and returns Patient | undefined
function findPatientByName(name: string): Patient | undefined {
  // Use .find() on the patients array
  // .toLowerCase() both the name and search term
}

// Test:
// console.log(findPatientByName("priya"));
// → Should print the patient object
// console.log(findPatientByName("nonexistent"));
// → Should print undefined
```

**Success condition:** `tsc` compiles without errors. The search function returns the right patient or undefined.

**Stuck? Ask freebuff:**
> "I'm writing the typed patient search. When I compile with tsc I get: [paste error]. Here's my code: [paste code]"

---

### WEEK 2

---

### 🔴 Task 3: Hospital type definitions

**What to build:** All the interfaces and enums for Mini Ayurvena.

**File path:** `04-typescript/hospital-types.ts`

```typescript
// 1. Enum for BloodGroup
enum BloodGroup {
  A_POS = "A+",
  A_NEG = "A-",
  B_POS = "B+",
  B_NEG = "B-",
  O_POS = "O+",
  O_NEG = "O-",
  AB_POS = "AB+",
  AB_NEG = "AB-"
}

// 2. Enum for AppointmentStatus
enum AppointmentStatus {
  PENDING = "PENDING",
  CONFIRMED = "CONFIRMED",
  CANCELLED = "CANCELLED"
}

// 3. Interface for Patient
interface Patient {
  id: number;
  name: string;
  age: number;
  bloodGroup: BloodGroup;
  phone: string;
  email?: string;
  address?: string;
}

// 4. Interface for Doctor
interface Doctor {
  id: number;
  name: string;
  specialization: string;
  fee: number;
}

// 5. Interface for Appointment
interface Appointment {
  id: number;
  patientId: number;
  doctorId: number;
  date: string;
  time: string;
  status: AppointmentStatus;
}
```

**Success condition:** `tsc 04-typescript/hospital-types.ts` compiles without errors. (There are no function calls yet, so there's nothing to run — just compile it.)

---

### 🔴 Task 4: Typed hospital functions

**What to build:** Functions that use the hospital types.

**File path:** `04-typescript/hospital-functions.ts` (you'll import from hospital-types.ts)

```typescript
// Import the types from the previous file — but for simplicity, just copy
// BloodGroup, AppointmentStatus, Patient, Doctor, Appointment into this file too
// (TypeScript modules are more complex — we'll learn that later)

// 1. Function to register a new patient
function registerPatient(patient: Patient): Patient {
  // Return a patient with a generated id
  // For now, just return the patient as-is (we'll add ID generation later)
  return patient;
}

// 2. Function to book an appointment
function bookAppointment(appointment: Appointment): Appointment {
  // Return the appointment with status set to PENDING
  return appointment;
}

// 3. Function to cancel an appointment
function cancelAppointment(id: number, appointments: Appointment[]): Appointment[] {
  // Return the filtered array (remove the appointment with matching id)
  // Or update its status to CANCELLED
}

// 4. Function to find a doctor by specialization
function findDoctorsBySpecialization(specialization: string, doctors: Doctor[]): Doctor[] {
  // Use .filter() to return matching doctors
}

// Test your functions:
const patient1: Patient = {
  id: 1,
  name: "Priya Sharma",
  age: 25,
  bloodGroup: BloodGroup.A_POS,
  phone: "9876543210"
};

console.log(registerPatient(patient1));
// Should print the patient object
```

**Success condition:** All functions compile without type errors. Running the JS output shows correct results.

**Stuck? Ask freebuff:**
> "I'm writing the hospital functions but tsc gives me this error on my cancelAppointment function: [paste error]. Here's my code: [paste code]"

---

### 🟡 Task 5: Optional fields on Patient

**What to do:** Add `email?` and `address?` as optional fields to the Patient interface. Then create one patient with email and one without. Both should compile.

**File path:** Same file (`04-typescript/hospital-types.ts`)

```typescript
interface Patient {
  id: number;
  name: string;
  age: number;
  bloodGroup: BloodGroup;
  phone: string;
  email?: string;    // Optional
  address?: string;  // Optional
}

// Both of these should be valid:
const patientWithEmail: Patient = {
  id: 1,
  name: "Priya Sharma",
  age: 25,
  bloodGroup: BloodGroup.A_POS,
  phone: "9876543210",
  email: "priya@email.com"
};

const patientWithoutEmail: Patient = {
  id: 2,
  name: "Rahul Verma",
  age: 32,
  bloodGroup: BloodGroup.B_POS,
  phone: "9123456789"
  // No email — that's fine, it's optional
};
```

**Success condition:** Both patients compile without errors.

---

### WEEK 3

---

### 🔴 Task 6: Generic ApiResponse

**What to build:** A generic `ApiResponse<T>` interface and functions that use it.

**File path:** `04-typescript/api-response.ts`

```typescript
// 1. Define the generic interface
interface ApiResponse<T> {
  success: boolean;
  data: T;
  message: string;
}

// 2. A function that returns fake data wrapped in ApiResponse
function getPatients(): ApiResponse<Patient[]> {
  return {
    success: true,
    data: [
      { id: 1, name: "Priya Sharma", age: 25, bloodGroup: BloodGroup.A_POS, phone: "9876543210" },
      { id: 2, name: "Rahul Verma", age: 32, bloodGroup: BloodGroup.B_POS, phone: "9123456789" }
    ],
    message: "Patients fetched successfully"
  };
}

// 3. A function that returns a single doctor
function getDoctor(id: number): ApiResponse<Doctor> {
  return {
    success: true,
    data: { id: id, name: "Dr. Sharma", specialization: "Cardiologist", fee: 500 },
    message: "Doctor found"
  };
}

// 4. A function that could fail
function findPatient(name: string): ApiResponse<Patient | null> {
  // If found: return { success: true, data: patient, message: "Found" }
  // If not found: return { success: false, data: null, message: "Patient not found" }
}

// Test:
const result = getPatients();
if (result.success) {
  console.log(result.data.length + " patients found");
  // TypeScript knows that data is Patient[] here
}
```

**Success condition:** The generic interface works with both `Patient[]` and `Doctor`. Compiles without errors.

**Stuck? Ask freebuff:**
> "I'm building the generic ApiResponse but when I call result.data.length, TypeScript says 'Object is possibly null'. Here's my code: [paste code]"

---

### 🟡 Task 7: Utility types — Omit and Partial

**What to do:** Create DTOs (Data Transfer Objects) using TypeScript utility types.

```typescript
// Omit<Type, Keys> — creates a type WITHOUT certain fields
// Use this when creating a new patient (no id yet — the server will generate it)
type CreatePatientDto = Omit<Patient, "id">;

// Now you can create a patient without an id:
const newPatient: CreatePatientDto = {
  name: "Vikram Singh",
  age: 45,
  bloodGroup: BloodGroup.A_NEG,
  phone: "9988776655"
  // No id — that's the point
};

// Partial<Type> — makes ALL fields optional
// Use this when updating a patient (maybe only update age, not the whole record)
type UpdatePatientDto = Partial<Patient>;

// Now you can update just one field:
const update: UpdatePatientDto = {
  age: 26  // Only changing the age. Everything else stays the same.
};
```

**Success condition:** Both DTOs compile without errors and behave as expected.

---

### 🟢 Task 8: Rewrite patient-search.js in TypeScript

**What to do:** Take your `patient-search.js` from Phase 3 and rewrite it completely in TypeScript with proper types for everything.

**File path:** `04-typescript/patient-search.ts`

```typescript
// Full TypeScript version of the patient search
// Use Patient interface, typed arrays, typed functions
// Include: searchByName, filterByBloodGroup, sortByAge
// All properly typed
```

**Success condition:** Full TypeScript version compiles and works identically to the JS version.

---

## ⚠️ COMMON ERRORS & HOW TO FIX THEM

**Error 1: "Type 'string' is not assignable to type 'number'"**
```
Type 'string' is not assignable to type 'number'
```
**Fix:** You're trying to pass a string where a number is expected. Common cause: `const age = input.value` — `.value` always returns a string! Use `Number(input.value)` or `parseInt(input.value)`.

**Error 2: "Property 'name' does not exist on type '{}'"**
```
Property 'name' does not exist on type '{}'
```
**Fix:** You declared an empty object `{}` but TypeScript doesn't know its shape. Define an interface first, then use it: `const patient: Patient = { ... }`.

**Error 3: "Object is possibly 'undefined'"**
```
Object is possibly 'undefined'.
```
**Fix:** The function return type includes `undefined`. TypeScript won't let you access properties on something that might be undefined. Use an `if` check: `if (patient) { patient.name }` or the optional chaining operator: `patient?.name`.

**Error 4: "Cannot redeclare block-scoped variable"**
```
Cannot redeclare block-scoped variable 'name'
```
**Fix:** You're using `const` or `let` with the same name in the same file/scope. This happens often in .ts files when testing in VS Code. Use `export {}` at the bottom of the file to make it a module, or wrap your code in a function.

**Error 5: `tsc` not found**
```
'tsc' is not recognized as an internal or external command
```
**Fix:** TypeScript isn't installed globally. Run `npm install -g typescript` and restart your terminal.

---

## 🏥 THE PROJECT — Mini Ayurvena Gets Types

By the end of Phase 4, you'll have:

```
04-typescript/
├── calculator.ts
├── patient.ts
├── hospital-types.ts
├── hospital-functions.ts
├── api-response.ts
└── patient-search.ts
```

Every interface and function you wrote here gets imported and used in the React backend (Phase 6) and the NestJS backend (Phase 7). The types you defined today will be the foundation of the entire app.

---

## 📚 WANT TO GO DEEPER?

- **TypeScript Handbook:** `https://www.typescriptlang.org/docs/handbook/2/everyday-types.html` — The official docs. Read the first 5 pages.
- **TypeScript Playground:** `https://www.typescriptlang.org/play/` — Try TypeScript in your browser without installing anything. Paste the `satisfies` examples there and see how the types narrow.
- **Type Challenges:** `https://github.com/type-challenges/type-challenges` — Level up your type skills with puzzles.

---

## ✅ BEFORE YOU MOVE ON

- [ ] What does an interface do? (Defines the shape/structure of an object)
- [ ] What's the difference between `name: string` and `name?: string`? (?: means optional)
- [ ] What does `T` mean in `ApiResponse<T>`? (T is a placeholder type — specified when using the generic)
- [ ] What does `void` mean for a function return type? (The function returns nothing)
- [ ] What does `Patient | undefined` mean? (The value is either a Patient or undefined)
- [ ] What's the difference between `interface` and `type`? (Interface for object shapes, type for unions/aliases)
- [ ] What does `Omit<Patient, "id">` do? (Creates a type without the id field)
- [ ] What does `Partial<Patient>` do? (Makes all fields optional)
- [ ] What command compiles a .ts file to .js? (tsc filename.ts)
- [ ] Why does TypeScript catch bugs that JavaScript doesn't? (TypeScript checks types at compile time, JavaScript checks at runtime)

If you got all 10 — you're ready for Phase 5.

---

## 📤 HOW TO SUBMIT

```bash
git add .
git commit -m "phase 4 complete: typescript types and interfaces"
git push origin manasa
```

Then send the GitHub link to **Shivaganesh**.

---

## 👀 NEXT PHASE TEASER

**Phase 5: Python.** A whole new language. JavaScript for the frontend, Python for the backend. Same concepts (variables, functions, loops, conditions), different spelling. By the end, you'll write scripts that process hospital data, read CSV files, and generate reports — all in Python.

Go to `05-PYTHON.md` when you're ready.
