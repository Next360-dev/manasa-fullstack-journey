# PHASE 6 — React & Next.js

**Duration:** 5 weeks
**Goal:** You can build a multi-page app in React and Next.js. You understand components, state, effects, and routing.

---

## 📋 WHAT'S IN THIS PHASE

**Weeks 1-2: React with Vite**
- [Components & JSX](#concept-1-what-is-a-react-component)
- [Props & State](#concept-3-props--passing-data-to-components)
- [useEffect & Data Fetching](#concept-5-useeffect--doing-things-when-the-component-loads)

**Weeks 3: Advanced State**
- [useReducer](#-deep-dive-usereducer--for-complex-state-logic)
- [Custom Hooks](#-deep-dive-custom-hooks--reuse-logic-not-just-ui)
- [useContext](#-deep-dive-usecontext--global-state-without-prop-drilling)

**Weeks 4-5: Next.js**
- [App Router & Routing](#concept-6-nextjs-app-router--filename--url)
- [Error Boundaries & Suspense](#-deep-dive-error-boundaries--catching-crashes-gracefully)
- [shadcn/ui Components](#-tasks)

**Also:** [Tasks](#-tasks) · [Common Errors](#-common-errors--how-to-fix-them) · [Checklist](#-before-you-move-on)

---

## 🪝 THE HOOK

Remember Phase 3, where you built the patient filter page? You had HTML, CSS, and JavaScript all in one file. That worked fine for one page. But imagine building a real app with 20 pages, 100 components, data loading from an API, users logging in...

Plain JavaScript just doesn't scale for that.

React solves this. It's the framework that powers Instagram, Facebook, Airbnb, Uber, Discord, Reddit, and most of the web you use every day. It organizes your code into **components** — reusable pieces that snap together like LEGO.

And Next.js adds routing on top — so your React app can have multiple pages.

---

## 🧠 THE ANALOGY

```
Plain HTML/CSS/JS = Building a house with bricks and cement on a field
React = LEGO blocks — build pieces, snap them together, reuse them
Next.js = The same LEGO set, but with pre-built rooms (pages) you can just drop in
```

You built with bricks in Phases 1-3. Now you're getting LEGO.

---

## 🛠️ THE CORE CONCEPTS

### Concept 1: What is a React component?

A **component** is a function that returns HTML (well, JSX — which is HTML-ish).

```jsx
// A React component — just a function that returns HTML
function WelcomeMessage() {
  return (
    <div>
      <h1>Welcome to Mini Ayurvena</h1>
      <p>Your health, our priority.</p>
    </div>
  );
}

// Use it like an HTML tag:
// <WelcomeMessage />
```

**Why this matters:** You can reuse `WelcomeMessage` anywhere in your app. One component, used 10 times. If you change it once, all 10 update.

---

### Concept 2: JSX — HTML inside JavaScript

JSX looks like HTML but lives inside JavaScript. There are 3 rules:

**Rule 1: `className` instead of `class`**
```jsx
// HTML: <div class="card">
// JSX:  <div className="card">
```
`class` is a reserved word in JavaScript. React uses `className` instead.

**Rule 2: `{}` for JavaScript inside HTML**
```jsx
const name = "Priya";

function Greeting() {
  return <h1>Hello, {name}!</h1>;
  // {} tells React: "this is JavaScript, not text"
}
```

**Rule 3: Everything must return one parent element**
```jsx
// This won't work:
function Bad() {
  return (
    <h1>Title</h1>
    <p>Paragraph</p>
  );
}

// Fix: wrap in a single parent:
function Good() {
  return (
    <div>
      <h1>Title</h1>
      <p>Paragraph</p>
    </div>
  );
}

// Or use <> (Fragment — no extra div in the output):
function Better() {
  return (
    <>
      <h1>Title</h1>
      <p>Paragraph</p>
    </>
  );
}
```

---

### Concept 3: Props — passing data to components

**Props** are how you pass data INTO a component. Like function parameters.

```jsx
// Component that accepts props
function PatientCard(props) {
  // props = { name: "Priya", age: 25, ... }
  return (
    <div className="bg-white p-4 rounded-lg shadow">
      <h3 className="font-bold">{props.name}</h3>
      <p>Age: {props.age}</p>
      <p>Blood Group: {props.bloodGroup}</p>
    </div>
  );
}

// Using the component with different data
function App() {
  return (
    <div>
      <PatientCard name="Priya Sharma" age={25} bloodGroup="A+" />
      <PatientCard name="Rahul Verma" age={32} bloodGroup="B+" />
      {/* Each card can have different data */}
    </div>
  );
}
```

---

### Concept 4: State — data that changes

**State** is data that lives inside a component and updates the UI when it changes.

```jsx
import { useState } from "react";
// useState is a "hook" — a special function that lets you add state to a component

function Counter() {
  // count = the current value (0)
  // setCount = the function to change it
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      {/* When you click this button, count changes, and the display updates */}
      <button onClick={() => setCount(count + 1)}>Add 1</button>
      <button onClick={() => setCount(0)}>Reset</button>
    </div>
  );
}
```

**What happens when you click:**
1. `setCount(count + 1)` changes the count from 0 to 1
2. React re-renders the component
3. The `<p>` now shows "Count: 1"
4. You didn't need `document.querySelector` or `.textContent` — it just updates

---

### Concept 5: useEffect — doing things when the component loads

```jsx
import { useState, useEffect } from "react";

function PatientList() {
  const [patients, setPatients] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  // useEffect runs code AFTER the component renders
  useEffect(() => {
    // This runs once when the component mounts (loads)
    async function fetchPatients() {
      try {
        const response = await fetch("/api/patients");
        const data = await response.json();
        setPatients(data);
      } catch (err) {
        setError("Failed to load patients");
      } finally {
        setLoading(false);
      }
    }

    fetchPatients();
  }, []);   // Empty array = run only once (on mount)

  if (loading) return <p>Loading patients...</p>;
  if (error) return <p className="text-red-500">{error}</p>;

  return (
    <div>
      {patients.map((patient) => (
        <PatientCard key={patient.id} name={patient.name} age={patient.age} />
      ))}
    </div>
  );
}
```

---

### Concept 6: Next.js App Router — filename = URL

Next.js gives you pages just by creating files:

```
app/page.tsx         → yoursite.com/
app/patients/page.tsx    → yoursite.com/patients
app/doctors/page.tsx     → yoursite.com/doctors
app/appointments/page.tsx → yoursite.com/appointments
```

Each file exports a React component:

```tsx
// app/page.tsx — the home page
export default function HomePage() {
  return (
    <div>
      <h1>Welcome to Mini Ayurvena</h1>
    </div>
  );
}
```

---

### Concept 7: 'use client' — when you need interactivity

In Next.js, components are **server components** by default (they don't have state or events). If you need `useState`, `useEffect`, or event handlers, add `'use client'` at the top:

```tsx
'use client';
// This tells Next.js: "This component needs to run in the browser"

import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>+</button>
    </div>
  );
}
```

---

### 🧠 Deep Dive: useReducer — For Complex State Logic

When `useState` gets messy (multiple related values, complex update logic), reach for `useReducer`. Think of it like `useState`'s older sibling — more work to set up, but way more organized.

```tsx
'use client';
import { useReducer } from "react";

// Step 1: Define the state shape
interface PatientFormState {
  name: string;
  age: string;
  bloodGroup: string;
  phone: string;
  errors: Record<string, string>;
  isSubmitting: boolean;
}

// Step 2: Define actions (what CAN happen to this state)
type PatientFormAction =
  | { type: "SET_FIELD"; field: string; value: string }
  | { type: "SET_ERROR"; field: string; message: string }
  | { type: "CLEAR_ERRORS" }
  | { type: "START_SUBMIT" }
  | { type: "FINISH_SUBMIT" }
  | { type: "RESET_FORM" };

// Step 3: Write the reducer function (takes current state + action → returns new state)
const initialState: PatientFormState = {
  name: "", age: "", bloodGroup: "", phone: "",
  errors: {}, isSubmitting: false
};

function patientFormReducer(state: PatientFormState, action: PatientFormAction): PatientFormState {
  switch (action.type) {
    case "SET_FIELD":
      return { ...state, [action.field]: action.value };
    case "SET_ERROR":
      return { ...state, errors: { ...state.errors, [action.field]: action.message } };
    case "CLEAR_ERRORS":
      return { ...state, errors: {} };
    case "START_SUBMIT":
      return { ...state, isSubmitting: true };
    case "FINISH_SUBMIT":
      return { ...state, isSubmitting: false };
    case "RESET_FORM":
      return initialState;
    default:
      return state;
  }
}

// Step 4: Use it in your component
function PatientForm() {
  const [state, dispatch] = useReducer(patientFormReducer, initialState);
  // dispatch = the function you call to send actions

  const handleSubmit = async () => {
    dispatch({ type: "START_SUBMIT" });
    dispatch({ type: "CLEAR_ERRORS" });

    try {
      await fetch("/api/patients", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          name: state.name,
          age: parseInt(state.age),
          bloodGroup: state.bloodGroup,
        }),
      });
      dispatch({ type: "RESET_FORM" });
    } catch {
      dispatch({ type: "SET_ERROR", field: "form", message: "Failed to save" });
    } finally {
      dispatch({ type: "FINISH_SUBMIT" });
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        value={state.name}
        onChange={(e) => dispatch({ type: "SET_FIELD", field: "name", value: e.target.value })}
      />
      {state.errors.name && <p className="text-red-500">{state.errors.name}</p>}

      <button type="submit" disabled={state.isSubmitting}>
        {state.isSubmitting ? "Saving..." : "Add Patient"}
      </button>
    </form>
  );
}
```

**When to use useState vs useReducer:**
| Situation | Use |
|-----------|-----|
| Simple value (toggle, counter) | `useState` |
| Multiple related values in one form | `useReducer` |
| Complex update logic | `useReducer` |
| State that depends on previous state | Either works, reducer is clearer |

---

### 🧠 Deep Dive: Custom Hooks — Reuse Logic, Not Just UI

A **custom hook** is a function that uses React hooks and starts with `use`. It lets you share stateful logic between components without copying code.

```tsx
'use client';
import { useState, useEffect } from "react";

// Custom hook: fetches data from any URL
function useFetch<T>(url: string) {
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    let cancelled = false;  // Prevent setting state if component unmounts

    async function fetchData() {
      try {
        setLoading(true);
        const response = await fetch(url);
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        const result = await response.json();
        if (!cancelled) setData(result);
      } catch (err) {
        if (!cancelled) setError(err instanceof Error ? err.message : "Unknown error");
      } finally {
        if (!cancelled) setLoading(false);
      }
    }

    fetchData();
    return () => { cancelled = true; };  // Cleanup function
  }, [url]);  // Re-fetch if URL changes

  return { data, loading, error };
}

// Now use this hook in ANY component:
function PatientList() {
  const { data: patients, loading, error } = useFetch<Patient[]>("/api/patients");
  // Generic! useFetch<Patient[]> means "I expect an array of Patients"

  if (loading) return <Spinner />;
  if (error) return <Error message={error} />;

  return patients.map(p => <PatientCard key={p.id} patient={p} />);
}

function DoctorList() {
  const { data: doctors, loading } = useFetch<Doctor[]>("/api/doctors");
  // Same hook, different URL, different type. Zero duplicated code.

  if (loading) return <Spinner />;
  return doctors.map(d => <DoctorCard key={d.id} doctor={d} />);
}
```

**Another useful custom hook — form state management:**
```tsx
function useForm<T extends Record<string, string>>(initialValues: T) {
  const [values, setValues] = useState<T>(initialValues);
  const [touched, setTouched] = useState<Record<keyof T, boolean>>({} as any);

  const handleChange = (field: keyof T) => (e: React.ChangeEvent<HTMLInputElement>) => {
    setValues(prev => ({ ...prev, [field]: e.target.value }));
  };

  const handleBlur = (field: keyof T) => () => {
    setTouched(prev => ({ ...prev, [field]: true }));
  };

  const reset = () => {
    setValues(initialValues);
    setTouched({} as any);
  };

  return { values, touched, handleChange, handleBlur, reset };
}

// Usage:
function AddPatientForm() {
  const { values, handleChange, reset } = useForm({
    name: "",
    age: "",
    bloodGroup: "",
  });

  return (
    <form>
      <input name="name" value={values.name} onChange={handleChange("name")} />
      <input name="age" value={values.age} onChange={handleChange("age")} />
    </form>
  );
}
```

---

### 🧠 Deep Dive: useContext — Global State Without Prop Drilling

**Prop drilling** is when you pass data through 5 levels of components just to get it to the one that needs it. `useContext` lets any component access shared data directly.

```tsx
'use client';
import { createContext, useContext, useState, ReactNode } from "react";

// Step 1: Create a context (like a shared data channel)
interface AuthContextType {
  user: { name: string; role: string } | null;
  login: (name: string, role: string) => void;
  logout: () => void;
}

const AuthContext = createContext<AuthContextType | null>(null);
// This creates a "pipe" that any component can connect to

// Step 2: Create a provider component (wraps the app, provides the data)
function AuthProvider({ children }: { children: ReactNode }) {
  const [user, setUser] = useState<AuthContextType["user"]>(null);

  const login = (name: string, role: string) => setUser({ name, role });
  const logout = () => setUser(null);

  return (
    <AuthContext.Provider value={{ user, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
}

// Step 3: Create a custom hook for consuming the context
function useAuth() {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error("useAuth must be used within an AuthProvider");
  }
  return context;
}

// Step 4: Wrap your app with the provider
// In layout.tsx:
// <AuthProvider>
//   <Navbar />
//   {children}
// </AuthProvider>

// Step 5: Any component can access auth state directly:
function Navbar() {
  const { user, logout } = useAuth();  // No props needed!

  return (
    <nav>
      {user ? (
        <>
          <span>Welcome, {user.name}</span>
          <button onClick={logout}>Logout</button>
        </>
      ) : (
        <button>Login</button>
      )}
    </nav>
  );
}

function PatientsPage() {
  const { user } = useAuth();  // Different component, same data

  if (user?.role !== "admin") {
    return <p>Access denied. Admins only.</p>;
  }

  return <PatientList />;
}
```

**The magic:** `Navbar` and `PatientsPage` are in completely different parts of the tree. Without Context, you'd have to thread `user` through every component between them. With Context, any component can access it directly.

---

### 🧠 Deep Dive: Error Boundaries — Catching Crashes Gracefully

When a React component crashes (a runtime error), the entire app goes blank. That's terrible UX.

**Error Boundaries** catch those errors and show a fallback UI instead of a white screen.

```tsx
'use client';
import { Component, ReactNode, ErrorInfo } from "react";  // Note: Error boundaries must be class components (hooks don't support this yet)
  // This is the ONE place in React where you need a class component.
  // React hasn't added error boundary hooks yet — they're planned for the future.

interface ErrorBoundaryProps {
  children: ReactNode;
  fallback?: ReactNode;
}

interface ErrorBoundaryState {
  hasError: boolean;
  error: Error | null;
}

export class ErrorBoundary extends Component<ErrorBoundaryProps, ErrorBoundaryState> {
  constructor(props: ErrorBoundaryProps) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  static getDerivedStateFromError(error: Error): ErrorBoundaryState {
    // Update state so the next render shows the fallback UI
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: ErrorInfo) {
    // Log the error to a service like Sentry
    console.error("Caught by boundary:", error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      // Show fallback UI (or default message)
      return this.props.fallback || (
        <div className="p-8 text-center">
          <h2 className="text-xl font-bold text-red-600">Something went wrong</h2>
          <p className="text-gray-600 mt-2">{this.state.error?.message}</p>
          <button
            onClick={() => this.setState({ hasError: false, error: null })}
            className="mt-4 bg-blue-600 text-white px-4 py-2 rounded"
          >
            Try again
          </button>
        </div>
      );
    }

    return this.props.children;
  }
}

// Usage — wrap any component that might crash:
<ErrorBoundary>
  <PatientList />  {/* If this crashes, the ErrorBoundary catches it */}
</ErrorBoundary>

// You can wrap at different levels:
<ErrorBoundary fallback={<p>Failed to load patients</p>}>
  <PatientList />
</ErrorBoundary>
```

**Where to add Error Boundaries:**
- Around each major section of your app (sidebar, main content, dashboard)
- Around data-fetching components
- At the root level as a last resort

---

### 🧠 Deep Dive: Suspense — Letting React Wait for Data

**Suspense** lets components "wait" for something (usually data) before rendering. It's a declarative way to handle loading states.

```tsx
'use client';
import { Suspense } from "react";

// A component that fetches data
export default function PatientList() {
  // This component will "suspend" while data is loading
  // React will show the nearest <Suspense> fallback instead
}

// The parent controls the loading state:
function Dashboard() {
  return (
    <div>
      <h1>Dashboard</h1>

      <Suspense fallback={<DashboardSkeleton />}>
        <StatCards />  {/* Shows skeleton until StatCards is ready */}
      </Suspense>

      <div className="grid grid-cols-2 gap-4 mt-6">
        <Suspense fallback={<div className="animate-pulse h-64 bg-gray-200 rounded" />}>
          <PatientList />  {/* Loads independently */}
        </Suspense>

        <Suspense fallback={<div className="animate-pulse h-64 bg-gray-200 rounded" />}>
          <AppointmentList />  {/* Loads independently */}
        </Suspense>
      </div>
    </div>
  );
}
```

**Key insight:** Each `<Suspense>` boundary is independent. `PatientList` and `AppointmentList` load in parallel. When one finishes, it appears immediately — the other keeps showing its fallback. No more "wait for everything to load" pattern.

---

## ✅ MINI CHECK-IN

1. What is a React component? (A function that returns JSX/HTML)
2. What's the difference between props and state? (Props are passed IN, state lives INSIDE)
3. What does `useEffect` do? (Runs code after render — usually for fetching data)

---

## 📋 TASKS

### WEEK 1-2: React with Vite

---

### 🔴 Task 1: Set up a React project with Vite

**What to do:** Create a new React + TypeScript project.

```bash
npm create vite@latest my-hospital-app -- --template react-ts
cd my-hospital-app
npm install
npm run dev
```

Open `http://localhost:5173` in Chrome. You should see the Vite + React starter page.

**Understand the folder structure:**
```
my-hospital-app/
├── src/
│   ├── App.tsx        ← Main app component
│   ├── main.tsx       ← Entry point
│   ├── index.css      ← Global styles
│   └── ...
├── public/
├── package.json
└── ...
```

**Success condition:** The Vite dev server runs. You see "Vite + React" in the browser.

---

### 🔴 Task 2: Build 3 card components

**What to build:** PatientCard, DoctorCard, and AppointmentCard components.

**File path:** `my-hospital-app/src/components/PatientCard.tsx`

```tsx
interface PatientCardProps {
  name: string;
  age: number;
  bloodGroup: string;
}

export default function PatientCard({ name, age, bloodGroup }: PatientCardProps) {
  return (
    <div className="bg-white rounded-xl p-4 shadow-md border border-gray-100">
      <h3 className="text-lg font-bold text-blue-600">{name}</h3>
      <p className="text-gray-600">Age: {age}</p>
      <p className="text-gray-600">Blood Group: {bloodGroup}</p>
    </div>
  );
}
```

**Also create:**
- `DoctorCard.tsx` — name, specialization, fee, "Book" button
- `AppointmentCard.tsx` — patient name, doctor name, date, time, status

**Success condition:** You can import and use all 3 components in `App.tsx`.

---

### 🔴 Task 3: Build a patient list page

**What to build:** A page that renders multiple PatientCards from an array.

**File path:** `my-hospital-app/src/pages/PatientList.tsx` (create the `pages` folder)

```tsx
import PatientCard from "../components/PatientCard";

const patients = [
  { id: 1, name: "Priya Sharma", age: 25, bloodGroup: "A+" },
  { id: 2, name: "Rahul Verma", age: 32, bloodGroup: "B+" },
  { id: 3, name: "Ananya Patel", age: 28, bloodGroup: "O+" },
  { id: 4, name: "Vikram Singh", age: 45, bloodGroup: "A-" },
  { id: 5, name: "Kavita Reddy", age: 35, bloodGroup: "AB+" },
];

export default function PatientList() {
  return (
    <div className="p-6">
      <h1 className="text-2xl font-bold mb-4">Patient Directory</h1>
      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
        {patients.map((patient) => (
          // The key={patient.id} is required — React uses it to track items
          <PatientCard
            key={patient.id}
            name={patient.name}
            age={patient.age}
            bloodGroup={patient.bloodGroup}
          />
        ))}
      </div>
    </div>
  );
}
```

Then in `App.tsx`, import and use `<PatientList />`.

**Success condition:** The browser shows 5 patient cards in a responsive grid.

---

### 🟡 Task 4: Add a search bar with useState

**What to do:** Add a search input that filters the patient list as you type.

```tsx
import { useState } from "react";

export default function PatientList() {
  const [searchTerm, setSearchTerm] = useState("");

  const patients = [ /* ... */ ];

  const filtered = patients.filter((patient) =>
    patient.name.toLowerCase().includes(searchTerm.toLowerCase())
  );

  return (
    <div className="p-6">
      <h1 className="text-2xl font-bold mb-4">Patient Directory</h1>

      <input
        type="text"
        placeholder="Search patients..."
        value={searchTerm}
        onChange={(e) => setSearchTerm(e.target.value)}
        className="w-full p-3 border rounded-lg mb-4"
      />

      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
        {filtered.map((patient) => (
          <PatientCard key={patient.id} {...patient} />
          // {...patient} spreads all properties as props
        ))}
      </div>
    </div>
  );
}
```

**Success condition:** Type in the search box → cards filter in real time.

---

### WEEK 3: State and Effects

---

### 🔴 Task 5: Fetch patients from an API

**What to do:** Replace hardcoded patients with data from JSONPlaceholder API.

```tsx
import { useState, useEffect } from "react";

export default function PatientList() {
  const [patients, setPatients] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    async function fetchPatients() {
      try {
        const response = await fetch(
          "https://jsonplaceholder.typicode.com/users"
        );
        const data = await response.json();
        // Map the response to our patient shape
        const mapped = data.map((user) => ({
          id: user.id,
          name: user.name,
          age: Math.floor(Math.random() * 40) + 18,  // Random age (18-58)
          bloodGroup: user.address.zipcode.slice(0, 2),  // Placeholder
        }));
        setPatients(mapped);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    }

    fetchPatients();
  }, []);

  if (loading) return <p className="p-6 text-gray-500">Loading patients...</p>;
  if (error) return <p className="p-6 text-red-500">Error: {error}</p>;

  return (
    // ... render patients
  );
}
```

**Success condition:** The page loads, shows "Loading patients..." briefly, then displays patient cards from the API.

---

### 🔴 Task 6: Loading state and error state

**What to do:** Make sure all 3 states look good:

1. **Loading** — Show "Loading patients..." centered, maybe with a spinner
2. **Success** — Show the patient cards in a grid
3. **Error** — Show "Something went wrong. Please try again." in red

Test the error state by making the URL wrong:
```tsx
// Change the URL to something invalid:
const response = await fetch("https://this-does-not-exist.com/api");
```

Fix it after testing. Never leave a broken URL in your code.

**Success condition:** All 3 states are handled visually. Error state doesn't crash the app.

---

### 🟡 Task 7: Add patient form

**What to build:** A controlled form component that adds patients to the list.

**File path:** `src/components/AddPatientForm.tsx`

```tsx
import { useState } from "react";

interface AddPatientFormProps {
  onAdd: (patient: { name: string; age: number; bloodGroup: string }) => void;
  // onAdd is a callback — the parent passes it, we call it when the form is ready
}

export default function AddPatientForm({ onAdd }: AddPatientFormProps) {
  const [name, setName] = useState("");
  const [age, setAge] = useState("");
  const [bloodGroup, setBloodGroup] = useState("");

  const handleSubmit = (e) => {
    e.preventDefault();
    if (!name || !age || !bloodGroup) return;

    onAdd({ name, age: Number(age), bloodGroup });
    // Clear the form
    setName("");
    setAge("");
    setBloodGroup("");
  };

  return (
    <form onSubmit={handleSubmit} className="bg-white p-4 rounded-lg shadow mb-6">
      <h2 className="font-bold mb-4">Add New Patient</h2>
      <div className="grid grid-cols-1 md:grid-cols-3 gap-3">
        <input placeholder="Name" value={name} onChange={(e) => setName(e.target.value)} />
        <input placeholder="Age" type="number" value={age} onChange={(e) => setAge(e.target.value)} />
        <input placeholder="Blood Group" value={bloodGroup} onChange={(e) => setBloodGroup(e.target.value)} />
      </div>
      <button type="submit" className="bg-blue-600 text-white px-4 py-2 rounded-lg mt-3">
        Add Patient
      </button>
    </form>
  );
}
```

**Success condition:** Fill in the form → click Add → new patient appears in the list.

---

### WEEK 4-5: Next.js

---

### 🔴 Task 8: Set up Next.js

**What to do:** Create a new Next.js project with TypeScript and Tailwind.

```bash
npx create-next-app@latest mini-ayurvena --typescript --tailwind --app
cd mini-ayurvena
npm run dev
```

Open `http://localhost:3000`. You should see the Next.js starter page.

**Success condition:** Next.js dev server runs. You see the starter page.

---

### 🔴 Task 9: Build 4 pages

**What to build:** 4 pages for Mini Ayurvena.

**File structure:**
```
mini-ayurvena/
├── app/
│   ├── page.tsx                  ← Dashboard (homepage)
│   ├── layout.tsx                ← Shared layout (wraps all pages)
│   ├── patients/
│   │   └── page.tsx              ← Patient list
│   ├── doctors/
│   │   └── page.tsx              ← Doctor cards
│   └── appointments/
│       └── page.tsx              ← Appointment booking
├── components/
│   ├── Navbar.tsx                ← Shared navigation
│   ├── PatientCard.tsx
│   ├── DoctorCard.tsx
│   └── AppointmentCard.tsx
```

**Dashboard (`app/page.tsx`):**
```tsx
export default function Dashboard() {
  return (
    <div className="p-6">
      <h1 className="text-3xl font-bold mb-6">🏥 Welcome to Mini Ayurvena</h1>

      <div className="grid grid-cols-1 md:grid-cols-3 gap-4 mb-8">
        <div className="bg-blue-50 rounded-xl p-6 border border-blue-200">
          <h2 className="text-gray-600 text-sm">Total Patients</h2>
          <p className="text-3xl font-bold text-blue-600">5</p>
        </div>
        <div className="bg-green-50 rounded-xl p-6 border border-green-200">
          <h2 className="text-gray-600 text-sm">Total Doctors</h2>
          <p className="text-3xl font-bold text-green-600">3</p>
        </div>
        <div className="bg-purple-50 rounded-xl p-6 border border-purple-200">
          <h2 className="text-gray-600 text-sm">Appointments Today</h2>
          <p className="text-3xl font-bold text-purple-600">8</p>
        </div>
      </div>
    </div>
  );
}
```

**Patients page:** Copy your PatientList component from Vite.
**Doctors page:** Grid of DoctorCards with hardcoded data.
**Appointments page:** A booking form with dropdowns for patient and doctor, plus a date picker.

**Success condition:** All 4 pages render at their respective routes (`/`, `/patients`, `/doctors`, `/appointments`).

---

### 🔴 Task 10: Build a shared Navbar

**What to do:** Create a Navbar component and add it to the layout so every page has navigation.

**File path:** `mini-ayurvena/components/Navbar.tsx`

```tsx
import Link from "next/link";
// Next.js Link component — for client-side navigation (no page refresh)

export default function Navbar() {
  return (
    <nav className="bg-blue-600 text-white p-4">
      <div className="max-w-6xl mx-auto flex items-center justify-between">
        <Link href="/" className="text-xl font-bold">
          🏥 Mini Ayurvena
        </Link>

        <div className="flex gap-6">
          <Link href="/" className="hover:underline">Dashboard</Link>
          <Link href="/patients" className="hover:underline">Patients</Link>
          <Link href="/doctors" className="hover:underline">Doctors</Link>
          <Link href="/appointments" className="hover:underline">Appointments</Link>
        </div>
      </div>
    </nav>
  );
}
```

**In `app/layout.tsx`**, wrap all pages with the Navbar:

```tsx
import Navbar from "../components/Navbar";

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <Navbar />
        <main>{children}</main>
      </body>
    </html>
  );
}
```

**Success condition:** Every page shows the navbar at the top with all 4 links. Clicking a link navigates without a page refresh.

---

### 🟡 Task 11: Add shadcn/ui components

**What to do:** Install shadcn/ui and use it in at least 2 pages.

```bash
npx shadcn@latest init
# Choose TypeScript, Tailwind, default color

npx shadcn@latest add card button input table
```

Then use shadcn components in your pages:

```tsx
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";

export default function Dashboard() {
  return (
    <div className="p-6">
      <h1 className="text-3xl font-bold mb-6">Dashboard</h1>
      <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
        <Card>
          <CardHeader>
            <CardTitle className="text-sm text-gray-500">Total Patients</CardTitle>
          </CardHeader>
          <CardContent>
            <p className="text-3xl font-bold">5</p>
          </CardContent>
        </Card>
        {/* More cards... */}
      </div>
    </div>
  );
}
```

**Success condition:** shadcn components render properly in your pages. They look polished.

---

### 🟢 Task 12: Loading skeletons

**What to do:** Use shadcn's Skeleton component to show a placeholder while data loads.

```bash
npx shadcn@latest add skeleton
```

```tsx
import { Skeleton } from "@/components/ui/skeleton";

// In your loading state:
if (loading) {
  return (
    <div className="space-y-4">
      <Skeleton className="h-8 w-48" />
      <div className="grid grid-cols-3 gap-4">
        <Skeleton className="h-32" />
        <Skeleton className="h-32" />
        <Skeleton className="h-32" />
      </div>
    </div>
  );
}
```

**Success condition:** When data is loading, skeletons appear instead of "Loading..." text.

---

## ⚠️ COMMON ERRORS & HOW TO FIX THEM

**Error 1: 'X' is not defined / cannot find module**
```
Module not found: Can't resolve './components/PatientCard'
```
**Fix:** Check your import path. Is the file in the right folder? Does the filename match exactly (case-sensitive!)? Did you forget to `export default` the component?

**Error 2: "Too many re-renders"**
```
Error: Too many re-renders. React limits the number of renders to prevent an infinite loop.
```
**Fix:** You're calling `setState()` directly in the component body (not inside a function or useEffect). This creates an infinite loop: render → setState → re-render → setState → ... Move it inside `useEffect` or an event handler.

**Error 3: Components don't update when state changes**
**Fix:** Are you mutating state directly? For arrays, don't do `arr.push(item)` — do `setArr([...arr, item])`. For objects, don't do `obj.name = "new"` — do `setObj({...obj, name: "new"})`. React needs a NEW reference to detect changes.

**Error 4: "Hydration failed" in Next.js**
```
Error: Hydration failed because the initial UI does not match what was rendered on the server
```
**Fix:** Server and client rendered different content. Common cause: using `Math.random()`, `Date.now()`, or reading from `localStorage` during render. Either use `'use client'` at the top, or wrap the dynamic content in `useEffect`.

**Error 5: Images don't load with Next.js Image**
```
Error: Invalid src prop. The hostname "images.example.com" is not configured under images.remotePatterns
```
**Fix:** Add the hostname to `next.config.js` under `images.remotePatterns`.

---

## 🏥 THE PROJECT — Mini Ayurvena Rebuilt in React

By the end of Phase 6:

```
mini-ayurvena/
├── app/
│   ├── page.tsx                  ← Dashboard with stat cards
│   ├── layout.tsx                ← Layout with Navbar
│   ├── patients/page.tsx         ← Patient list + search
│   ├── doctors/page.tsx          ← Doctor cards
│   └── appointments/page.tsx     ← Booking form
├── components/
│   ├── Navbar.tsx
│   ├── PatientCard.tsx
│   ├── DoctorCard.tsx
│   ├── AppointmentCard.tsx
│   └── AddPatientForm.tsx
├── lib/
│   └── utils.ts                  ← shadcn utility
├── components/ui/                ← shadcn components
│   ├── card.tsx
│   ├── button.tsx
│   └── ...
```

**This is the most important phase for your portfolio.** A real React + Next.js app with multiple pages, components, state management, and a polished UI.

---

## 📚 WANT TO GO DEEPER?

- **React Official Tutorial:** `https://react.dev/learn` — The best place to learn React. Start here if you're confused.
- **Next.js Learn:** `https://nextjs.org/learn` — Official Next.js course. Do the Dashboard App tutorial.
- **shadcn/ui Docs:** `https://ui.shadcn.com/docs` — Browse available components.
- **React DevTools:** Install the browser extension. It shows you component state and props LIVE.

---

## ✅ BEFORE YOU MOVE ON

- [ ] What is a React component? (A function that returns JSX/HTML)
- [ ] What's the difference between props and state? (Props are passed in, state is internal)
- [ ] What does `useState` return? (An array: [value, setValue])
- [ ] What does `useEffect` do? (Runs code after render — data fetching, subscriptions)
- [ ] Why use `key` on mapped elements? (React uses it to track items efficiently)
- [ ] What does `'use client'` do in Next.js? (Marks a component as browser-only)
- [ ] How does Next.js create routes? (Files in app/ — filename = URL path)
- [ ] What does the `Link` component do? (Client-side navigation without page reload)
- [ ] What's the difference between Vite and Next.js? (Vite = simple React, Next.js = routing + SSR)
- [ ] How does `onChange` work on an input? (Fires every time the input value changes)

If you got all 10 — you're ready for Phase 7.

---

## 📤 HOW TO SUBMIT

```bash
git add .
git commit -m "phase 6 complete: react and next.js rebuild of mini ayurvena"
git push origin manasa
```

Then send the GitHub link to **Shivaganesh**.

---

## 👀 NEXT PHASE TEASER

**Phase 7: Node.js + NestJS.** So far all your data has been hardcoded or fake. Now you build the real backend — a REST API that your Next.js frontend will call to get real data. And you'll test every endpoint with Postman. This is where you become a full-stack developer.

Go to `07-NODEJS-NESTJS.md` when you're ready.
