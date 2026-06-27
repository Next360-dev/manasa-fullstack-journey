# PHASE 10 — Authentication & Authorization

**Duration:** 3 weeks
**Goal:** Users can sign up, log in, and get role-based access. Protected routes exist on both frontend and backend.

---

## 📋 WHAT'S IN THIS PHASE

- [Authentication vs Authorization](#-the-analogy)
- [Password Hashing & JWT](#concept-1-passwords--never-store-them-raw)
- [NextAuth.js Setup](#concept-3-nextauthjs--auth-for-nextjs)
- [Protected Routes & Middleware](#concept-4-protected-routes--keeping-pages-safe)
- [Role-Based Access Control](#concept-5-role-based-access--who-can-do-what)
- [Social Login (Google OAuth)](#concept-6-social-login--sign-in-with-google)
- [Deep Dive: Refresh Tokens](#-deep-dive-refresh-tokens--staying-logged-in)
- [Tasks: Signup → Login → Roles → Google Auth](#-tasks)
- [Common Errors](#-common-errors--how-to-fix-them)

---

## 🪝 THE HOOK

Right now, anyone can visit your app. Anyone can book appointments. Anyone can delete patients. That's fine for a demo. But for a real hospital app?

The receptionist should be able to book appointments but NOT delete doctors.
The doctor should see their schedule but NOT change appointment fees.
The admin should do everything.
A random person from the internet should see NOTHING until they log in.

That's what this phase is about — **authentication** (who are you?) and **authorization** (what are you allowed to do?).

By the end of this phase, Mini Ayurvena will have login, signup, roles, and protected pages. It becomes a real app that real people could use.

---

## 🧠 THE ANALOGY

Authentication is like airport security.

- **Authentication** = showing your ID at the checkpoint. "Yes, you are Manasa. You are who you say you are."
- **Authorization** = what your boarding pass says. "Manasa can board flight AI-202. Manasa cannot enter the cockpit."
- **Session** = the stamp on your hand at a concert. Shows you already checked in.
- **Token** = a digital version of that hand stamp — proves you already logged in.

You need both: prove who you are, then limit what you can do.

---

## 🛠️ THE CORE CONCEPTS

### Concept 1: Passwords — never store them raw

When a user signs up, they send a password. You NEVER store the password as-is. If someone steals your database, they'd have everyone's passwords.

Instead, you **hash** the password — turn it into a scrambled string that CANNOT be reversed.

```typescript
// BAD — never do this
const user = await prisma.user.create({
  data: { email: "manasa@email.com", password: "mypassword123" }
  // If the database leaks, mypassword123 is visible to everyone
});

// GOOD — hash the password first
import * as bcrypt from "bcrypt";

const saltRounds = 10;  // How many times to scramble it. 10-12 is standard.
const hashedPassword = await bcrypt.hash("mypassword123", saltRounds);
// hashedPassword = "$2b$10$X7... (60 chars of random-looking text)"
// You CANNOT reverse this back to "mypassword123"

const user = await prisma.user.create({
  data: { email: "manasa@email.com", password: hashedPassword }
});

// To check a password on login:
const isValid = await bcrypt.compare("mypassword123", user.password);
// bcrypt.compare() hashes the input and compares it to the stored hash
// Returns true if they match, false if not
```

**Analogy:** Hashing is like blending a smoothie. You can turn fruit into a smoothie (hash the password), but you can't turn a smoothie back into fruit (reverse the hash).

---

### Concept 2: JWT — the digital ID card

**JWT** (JSON Web Token) is a small, digitally signed piece of data that proves who a user is. It looks like this:

```
eyJhbGciOiJIUzI1NiJ9.eyJlbWFpbCI6Im1hbmFzYUBnbWFpbC5jb20iLCJyb2xlIjoiQURNSU4ifQ.dQw4w9WgXcQ
```

It has 3 parts separated by dots:
1. **Header** — what type of token and how it's signed
2. **Payload** — the actual data (user email, role, token expiry)
3. **Signature** — proves the token wasn't tampered with

```typescript
// On the backend — create a JWT when user logs in
import * as jwt from "jsonwebtoken";

const token = jwt.sign(
  {
    userId: user.id,
    email: user.email,
    role: user.role,
  },
  process.env.JWT_SECRET,  // A secret string only YOUR server knows
  { expiresIn: "7d" }      // Token expires in 7 days
);

// When a request comes in — verify the JWT
try {
  const decoded = jwt.verify(token, process.env.JWT_SECRET);
  // decoded = { userId: 1, email: "manasa@email.com", role: "ADMIN", iat: ..., exp: ... }
  // If the token was tampered with or expired, this throws an error
} catch (error) {
  // Token is invalid — return 401 Unauthorized
}
```

**Why JWT over session cookies for APIs:**
- **Stateless** — the server doesn't store the session. The token IS the proof.
- **Scalable** — any server can verify a JWT without talking to a database.
- **Mobile-friendly** — works for apps, APIs, and websites.

---

### Concept 3: NextAuth.js — auth for Next.js

**NextAuth.js** (now called Auth.js) is the standard authentication library for Next.js. It handles login, signup, sessions, and social login with minimal code.

```bash
npm install next-auth @auth/prisma-adapter
```

```typescript
// File: app/api/auth/[...nextauth]/route.ts
import NextAuth from "next-auth";
import CredentialsProvider from "next-auth/providers/credentials";
import { PrismaAdapter } from "@auth/prisma-adapter";
import { prisma } from "@/lib/prisma";
import bcrypt from "bcrypt";

const handler = NextAuth({
  adapter: PrismaAdapter(prisma),
  // PrismaAdapter stores sessions in your PostgreSQL database

  providers: [
    CredentialsProvider({
      name: "credentials",
      credentials: {
        email: { label: "Email", type: "email" },
        password: { label: "Password", type: "password" },
      },
      async authorize(credentials) {
        if (!credentials?.email || !credentials?.password) {
          throw new Error("Email and password required");
        }

        // Find the user by email
        const user = await prisma.user.findUnique({
          where: { email: credentials.email },
        });

        if (!user) {
          throw new Error("No user found with this email");
        }

        // Check the password
        const isValid = await bcrypt.compare(
          credentials.password,
          user.password
        );

        if (!isValid) {
          throw new Error("Invalid password");
        }

        // Return the user object (NextAuth stores this in the session)
        return {
          id: user.id.toString(),
          email: user.email,
          name: user.name,
          role: user.role,
        };
      },
    }),
  ],

  callbacks: {
    // Add role to the session so we can use it in components
    async session({ session, token }) {
      if (session.user) {
        session.user.id = token.sub!;
        session.user.role = token.role as string;
      }
      return session;
    },
    async jwt({ token, user }) {
      if (user) {
        token.role = user.role;
      }
      return token;
    },
  },

  pages: {
    signIn: "/login",      // Custom login page URL
    error: "/login",       // Redirect here on auth errors
  },

  session: {
    strategy: "jwt",       // Use JWT for sessions
    maxAge: 7 * 24 * 60 * 60,  // 7 days
  },

  secret: process.env.NEXTAUTH_SECRET,
});

export { handler as GET, handler as POST };
```

**What this does:**
1. User visits `/login` and types email + password
2. NextAuth calls `authorize()` — checks credentials against the database
3. If valid, creates a JWT session and sets a cookie
4. Browser sends this cookie with every request
5. `useSession()` in your components reads the cookie to know who's logged in

---

### Concept 4: Protected routes — keeping pages safe

Once auth is set up, you protect pages two ways:

```typescript
// 1. Client-side — redirect if not logged in
"use client";
import { useSession } from "next-auth/react";
import { redirect } from "next/navigation";

export default function ProtectedPage() {
  const { data: session, status } = useSession();
  // session = the user data (or null if not logged in)
  // status = "loading" | "authenticated" | "unauthenticated"

  if (status === "loading") {
    return <p>Checking authentication...</p>;
  }

  if (status === "unauthenticated") {
    redirect("/login");
    // Send them to login if they're not authenticated
  }

  return (
    <div>
      <h1>Welcome, {session.user?.name}</h1>
      <p>Your role: {session.user?.role}</p>
    </div>
  );
}

// 2. Server-side — middleware (runs before the page loads)
// File: middleware.ts (in the root of your Next.js project)
export { default } from "next-auth/middleware";

export const config = {
  matcher: ["/patients/:path*", "/doctors/:path*", "/appointments/:path*"],
  // These routes require authentication
  // If not logged in, user is redirected to /login automatically
};
```

---

### Concept 5: Role-based access — who can do what

Not all users are the same. Mini Ayurvena has 3 roles:

| Role | Can do |
|------|--------|
| **ADMIN** | Everything — CRUD patients, doctors, appointments, manage users |
| **DOCTOR** | View patients, view own appointments, update appointment status |
| **PATIENT** | View own profile, book appointments, cancel own appointments |

```typescript
// In the Prisma schema — add a User model with roles
enum Role {
  ADMIN
  DOCTOR
  PATIENT
}

model User {
  id       Int    @id @default(autoincrement())
  email    String @unique
  password String
  name     String
  role     Role   @default(PATIENT)
}

// In a component — conditionally show UI based on role
function DeletePatientButton({ patientId }: { patientId: number }) {
  const { data: session } = useSession();

  if (session?.user?.role !== "ADMIN") {
    return null;  // Don't render the button at all for non-admins
  }

  return (
    <button
      onClick={() => deletePatient(patientId)}
      className="bg-red-600 text-white px-4 py-2 rounded"
    >
      Delete Patient
    </button>
  );
}

// In NestJS — protect API endpoints with guards
@Controller("patients")
export class PatientsController {
  @Delete(":id")
  @UseGuards(JwtAuthGuard, RolesGuard)
  @Roles("ADMIN")  // Only admins can delete
  async remove(@Param("id") id: string) {
    return this.patientsService.remove(+id);
  }

  @Post()
  @UseGuards(JwtAuthGuard, RolesGuard)
  @Roles("ADMIN", "DOCTOR")  // Admins AND doctors can create patients
  async create(@Body() dto: CreatePatientDto) {
    return this.patientsService.create(dto);
  }

  @Get()
  @UseGuards(JwtAuthGuard)  // Any authenticated user can view patients
  async findAll() {
    return this.patientsService.findAll();
  }
}
```

---

### Concept 6: Social login — "Sign in with Google"

Social login removes friction. Users click one button instead of filling a form.

```typescript
// In your NextAuth config, add a Google provider:
import GoogleProvider from "next-auth/providers/google";

const handler = NextAuth({
  providers: [
    GoogleProvider({
      clientId: process.env.GOOGLE_CLIENT_ID!,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET!,
    }),
    // ... credentials provider
  ],
});

// In your login page:
import { signIn } from "next-auth/react";

function LoginPage() {
  return (
    <div>
      <button onClick={() => signIn("google")}>
        Sign in with Google
      </button>
      <button onClick={() => signIn("credentials", { email, password })}>
        Sign in with Email
      </button>
    </div>
  );
}
```

**To get Google Client ID + Secret:**
1. Go to https://console.cloud.google.com/
2. Create a project → "APIs & Services" → "Credentials"
3. Create OAuth 2.0 Client ID (Web application)
4. Add redirect URI: `http://localhost:3000/api/auth/callback/google`
5. Copy the Client ID and Client Secret to your `.env` file

---

## ✅ MINI CHECK-IN

1. What's the difference between authentication and authorization? (Auth = who you are, authZ = what you can do)
2. Why hash passwords instead of storing them directly? (If database leaks, passwords are safe)
3. What does a JWT contain? (User identity + signature proving it's valid)
4. What does NextAuth's `authorize()` callback do? (Checks credentials and returns user data if valid)

---

## 📋 TASKS

### WEEK 1: Set Up Auth

---

### 🔴 Task 1: Add User model to Prisma

**What to do:** Add users to your database schema.

**File path:** Update `hospital-api/prisma/schema.prisma`

```prisma
enum Role {
  ADMIN
  DOCTOR
  PATIENT
}

model User {
  id        Int      @id @default(autoincrement())
  email     String   @unique
  password  String
  name      String
  role      Role     @default(PATIENT)
  createdAt DateTime @default(now())
}
```

Run `npx prisma migrate dev --name add-users`.

**Success condition:** The `users` table exists in PostgreSQL with all columns.

---

### 🔴 Task 2: Create signup API endpoint

**What to do:** Add a `POST /auth/signup` endpoint in NestJS.

**File path:** `hospital-api/src/auth/auth.controller.ts`

```typescript
@Controller("auth")
export class AuthController {
  constructor(private readonly authService: AuthService) {}

  @Post("signup")
  async signup(@Body() dto: SignupDto) {
    return this.authService.signup(dto);
  }
}
```

**In the service:**
```typescript
async signup(dto: SignupDto) {
  // Check if email already exists
  const existing = await this.prisma.user.findUnique({
    where: { email: dto.email }
  });
  if (existing) {
    throw new ConflictException("Email already registered");
  }

  // Hash password
  const hashedPassword = await bcrypt.hash(dto.password, 10);

  // Create user
  const user = await this.prisma.user.create({
    data: {
      email: dto.email,
      password: hashedPassword,
      name: dto.name,
      role: dto.role || Role.PATIENT,
    },
  });

  // Generate JWT
  const token = jwt.sign(
    { userId: user.id, email: user.email, role: user.role },
    process.env.JWT_SECRET!,
    { expiresIn: "7d" }
  );

  return { token, user: { id: user.id, email: user.email, name: user.name, role: user.role } };
}
```

**Success condition:** `POST /auth/signup` with name, email, password returns a JWT token. Calling it twice with the same email returns 409 Conflict.

---

### 🔴 Task 3: Set up NextAuth.js

**What to do:** Install and configure NextAuth in your Next.js app.

```bash
npm install next-auth @auth/prisma-adapter bcrypt
```

Create `app/api/auth/[...nextauth]/route.ts` with the config from Concept 3 above.

**Success condition:** You see a login page at `/login`. You can sign up and log in.

**Stuck? Ask freebuff:**
> "I set up NextAuth but when I try to log in, I get 'No user found with this email'. Here's my NextAuth config: [paste code]. The user exists in the database."

---

### 🔴 Task 4: Add login and logout to Navbar

**What to do:** Update the Navbar to show login/logout buttons.

```tsx
"use client";
import { useSession, signOut } from "next-auth/react";
import Link from "next/link";

export default function Navbar() {
  const { data: session } = useSession();
  // session = { user: { name, email, role } } or null

  return (
    <nav className="bg-blue-600 text-white p-4">
      <div className="max-w-6xl mx-auto flex items-center justify-between">
        <Link href="/" className="text-xl font-bold">🏥 Mini Ayurvena</Link>

        <div className="flex gap-6 items-center">
          <Link href="/patients">Patients</Link>
          <Link href="/doctors">Doctors</Link>
          <Link href="/appointments">Appointments</Link>

          {session ? (
            <div className="flex items-center gap-3">
              <span>{session.user?.name}</span>
              <button onClick={() => signOut()} className="bg-white text-blue-600 px-3 py-1 rounded">
                Logout
              </button>
            </div>
          ) : (
            <Link href="/login" className="bg-white text-blue-600 px-3 py-1 rounded">
              Login
            </Link>
          )}
        </div>
      </div>
    </nav>
  );
}
```

**Success condition:** When logged out, Navbar shows "Login" button. When logged in, it shows the user's name and "Logout" button.

---

### WEEK 2: Protected Routes & Roles

---

### 🔴 Task 5: Protect pages with middleware

**What to do:** Create `middleware.ts` that redirects unauthenticated users to login.

**File path:** `mini-ayurvena/middleware.ts`

```typescript
export { default } from "next-auth/middleware";

export const config = {
  matcher: ["/patients/:path*", "/doctors/:path*", "/appointments/:path*"],
};
```

Also wrap your app with `SessionProvider`:

Next.js App Router layouts are **Server Components** by default — they can't use hooks. So we create a separate client component wrapper:

```tsx
// File: app/providers.tsx (NEW file — client component wrapper)
"use client";
import { SessionProvider } from "next-auth/react";

export default function Providers({ children }: { children: React.ReactNode }) {
  return <SessionProvider>{children}</SessionProvider>;
  // SessionProvider needs to be a client component because it uses React context
}
```

```tsx
// File: app/layout.tsx (updated)
import Providers from "./providers";
// This layout is a Server Component — it can import client components

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <Providers>
          <Navbar />
          <main>{children}</main>
        </Providers>
      </body>
    </html>
  );
}
```

**Success condition:** Visiting `/patients` while logged out → redirected to `/login`. After login → taken back to `/patients`.

---

### 🔴 Task 6: Add NestJS JWT auth guard

**What to do:** Protect your NestJS API endpoints with a JWT guard.

```bash
npm install @nestjs/jwt @nestjs/passport passport passport-jwt
```

```typescript
// File: src/auth/jwt-auth.guard.ts
import { Injectable, ExecutionContext, UnauthorizedException } from "@nestjs/common";
import { AuthGuard } from "@nestjs/passport";
import { Reflector } from "@nestjs/core";

@Injectable()
export class JwtAuthGuard extends AuthGuard("jwt") {
  constructor(private reflector: Reflector) {
    super();
  }

  handleRequest(err, user, info, context) {
    if (err || !user) {
      throw err || new UnauthorizedException("Invalid or expired token");
    }
    return user;
  }
}
```

Now the frontend sends the JWT with every request:
```typescript
// In your Next.js API calls:
const response = await fetch("/api/patients", {
  headers: {
    "Authorization": `Bearer ${session.jwt}`,  // Send the JWT
  },
});
```

**Success condition:** Accessing `GET /patients` without a JWT → 401 Unauthorized. With a valid JWT → returns data.

---

### 🔴 Task 7: Role-based UI

**What to do:** Show/hide UI elements based on user role.

```tsx
function PatientActions({ patient, onDelete }) {
  const { data: session } = useSession();
  const role = session?.user?.role;

  return (
    <div className="flex gap-2">
      <button className="bg-blue-600 text-white px-3 py-1 rounded">View</button>

      {role === "ADMIN" && (
        <>
          <button className="bg-yellow-600 text-white px-3 py-1 rounded">Edit</button>
          <button onClick={onDelete} className="bg-red-600 text-white px-3 py-1 rounded">
            Delete
          </button>
        </>
      )}

      {role === "DOCTOR" && (
        <button className="bg-green-600 text-white px-3 py-1 rounded">
          Add Prescription
        </button>
      )}
    </div>
  );
}
```

**Success condition:** Admin sees "Edit" and "Delete" buttons. Doctor sees "Add Prescription". Patient sees only "View".

---

### 🟡 Task 8: Add Google Sign-in

**What to do:** Add "Sign in with Google" button to the login page.

1. Get Google OAuth credentials from Google Cloud Console
2. Add them to `.env.local`:
```bash
GOOGLE_CLIENT_ID=your-client-id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your-client-secret
```
3. Add GoogleProvider to NextAuth config
4. Add a Google sign-in button to the login page

**Success condition:** Login page has both "Sign in with Email" and "Sign in with Google" options. Google login works.

---

### WEEK 3: Polish

---

### 🔴 Task 9: Add role-based NestJS guard

**What to do:** Create a `RolesGuard` that checks user roles on protected endpoints.

```typescript
// File: src/auth/roles.guard.ts
import { Injectable, CanActivate, ExecutionContext, ForbiddenException } from "@nestjs/common";
import { Reflector } from "@nestjs/core";

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const requiredRoles = this.reflector.getAllAndOverride<string[]>("roles", [
      context.getHandler(),
      context.getClass(),
    ]);

    if (!requiredRoles) {
      return true;  // No roles required = anyone can access
    }

    const { user } = context.switchToHttp().getRequest();
    // user was set by the JwtAuthGuard

    if (!requiredRoles.includes(user.role)) {
      throw new ForbiddenException("You don't have permission to perform this action");
    }

    return true;
  }
}

// Custom decorator for setting roles:
import { SetMetadata } from "@nestjs/common";
export const Roles = (...roles: string[]) => SetMetadata("roles", roles);
```

**Success condition:** `DELETE /patients/1` works for admin, returns 403 Forbidden for doctor and patient.

---

### 🔴 Task 10: Show user-specific data

**What to do:** Filter data based on user role.

- **Patient** sees only their own appointments
- **Doctor** sees only appointments assigned to them
- **Admin** sees everything

```typescript
// In AppointmentsService:
async findAll(userId: number, userRole: string) {
  if (userRole === "ADMIN") {
    return this.prisma.appointment.findMany({ include: { patient: true, doctor: true } });
  }

  if (userRole === "DOCTOR") {
    return this.prisma.appointment.findMany({
      where: { doctorId: userId },
      include: { patient: true },
    });
  }

  // PATIENT — only their own appointments
  return this.prisma.appointment.findMany({
    where: { patientId: userId },
    include: { doctor: true },
  });
}
```

**Success condition:** Different users see different data based on their role.

---

### 🟡 Task 11: Signup form UI

**What to do:** Build a proper signup page.

**File path:** `mini-ayurvena/app/signup/page.tsx`

```tsx
"use client";
import { useState } from "react";
import { useRouter } from "next/navigation";

export default function SignupPage() {
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [role, setRole] = useState("PATIENT");
  const [error, setError] = useState("");
  const router = useRouter();

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setError("");

    try {
      const response = await fetch("http://localhost:3001/auth/signup", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ name, email, password, role }),
      });

      if (!response.ok) {
        const data = await response.json();
        throw new Error(data.message || "Signup failed");
      }

      router.push("/login?signup=success");
    } catch (err) {
      setError(err.message);
    }
  };

  return (
    <div className="max-w-md mx-auto mt-10 p-6 bg-white rounded-xl shadow-md">
      <h1 className="text-2xl font-bold mb-6">Create Account</h1>

      {error && <p className="text-red-500 mb-4">{error}</p>}

      <form onSubmit={handleSubmit} className="space-y-4">
        <input placeholder="Name" value={name} onChange={(e) => setName(e.target.value)} required />
        <input type="email" placeholder="Email" value={email} onChange={(e) => setEmail(e.target.value)} required />
        <input type="password" placeholder="Password" value={password} onChange={(e) => setPassword(e.target.value)} required minLength={6} />

        <select value={role} onChange={(e) => setRole(e.target.value)}>
          <option value="PATIENT">Patient</option>
          <option value="DOCTOR">Doctor</option>
          <option value="ADMIN">Admin</option>
        </select>

        <button type="submit" className="w-full bg-blue-600 text-white py-2 rounded-lg">
          Sign Up
        </button>
      </form>

      <p className="mt-4 text-center text-sm">
        Already have an account? <a href="/login" className="text-blue-600">Log in</a>
      </p>
    </div>
  );
}
```

**Success condition:** Users can sign up, then log in with their new credentials.

---

### 🟢 Task 12: "Forgot password" flow

**What to do:** (Bonus) Add a password reset flow. When user clicks "Forgot password," send a reset link to their email.

Simplified approach without email — use a security question:
```typescript
// A simpler approach — admin can reset user passwords
@Post("auth/reset-password")
@UseGuards(JwtAuthGuard, RolesGuard)
@Roles("ADMIN")
async resetPassword(@Body() dto: { userId: number; newPassword: string }) {
  const hashed = await bcrypt.hash(dto.newPassword, 10);
  await this.prisma.user.update({
    where: { id: dto.userId },
    data: { password: hashed },
  });
  return { message: "Password reset successfully" };
}
```

---

### 🧠 Deep Dive: Refresh Tokens — Staying Logged In

JWTs expire (you set `expiresIn: "7d"`). After 7 days, the user has to log in again. That's annoying.

**Refresh tokens** solve this: a short-lived access token (15 minutes) + a long-lived refresh token (30 days). When the access token expires, the refresh token gets you a new one without asking the user to log in again.

```typescript
// Step 1: Generate both tokens on login
async login(email: string, password: string) {
  const user = await this.prisma.user.findUnique({ where: { email } });
  if (!user) throw new UnauthorizedException();

  const isValid = await bcrypt.compare(password, user.password);
  if (!isValid) throw new UnauthorizedException();

  // Access token — short-lived (15 minutes)
  const accessToken = jwt.sign(
    { userId: user.id, role: user.role },
    process.env.JWT_SECRET!,
    { expiresIn: "15m" }
  );

  // Refresh token — long-lived (30 days)
  const refreshToken = jwt.sign(
    { userId: user.id, type: "refresh" },
    process.env.JWT_REFRESH_SECRET!,
    { expiresIn: "30d" }
  );

  return { accessToken, refreshToken, user };
}

// Step 2: Endpoint to refresh the access token
@Post("refresh")
async refresh(@Body() body: { refreshToken: string }) {
  try {
    const decoded = jwt.verify(body.refreshToken, process.env.JWT_REFRESH_SECRET!);

    const newAccessToken = jwt.sign(
      { userId: decoded.userId, role: decoded.role },
      process.env.JWT_SECRET!,
      { expiresIn: "15m" }
    );

    return { accessToken: newAccessToken };
  } catch {
    throw new UnauthorizedException("Invalid or expired refresh token");
  }
}

// Step 3: On the frontend — check expiry and refresh automatically
async function fetchWithAuth(url: string, options: RequestInit = {}) {
  let response = await fetch(url, {
    ...options,
    headers: { ...options.headers, Authorization: `Bearer ${getAccessToken()}` },
  });

  if (response.status === 401) {
    // Token expired — try refreshing
    const refreshResponse = await fetch("/api/auth/refresh", {
      method: "POST",
      body: JSON.stringify({ refreshToken: getRefreshToken() }),
    });

    if (refreshResponse.ok) {
      const { accessToken } = await refreshResponse.json();
      saveAccessToken(accessToken);

      // Retry the original request with the new token
      response = await fetch(url, {
        ...options,
        headers: { ...options.headers, Authorization: `Bearer ${accessToken}` },
      });
    } else {
      // Refresh failed — redirect to login
      window.location.href = "/login";
    }
  }

  return response;
}
```

**When to add refresh tokens:** For Phase 10, skip this. The 7-day JWT is fine for learning. Add refresh tokens when you're building for real users who stay logged in for weeks.

---

## ⚠️ COMMON ERRORS & HOW TO FIX THEM

**Error 1: "invalid signature" on JWT verification**
```
JsonWebTokenError: invalid signature
```
**Fix:** The JWT was signed with one secret but verified with another. Make sure `JWT_SECRET` in your `.env` is the same everywhere. Copy-paste, don't retype.

**Error 2: NextAuth "No user found with this email"**
```
Error: No user found with this email
```
**Fix:** The user exists but `authorize()` can't find them. Check: are users being created in the same database that NextAuth is querying? If your signup endpoint writes to one database and NextAuth reads from a different one, they won't match.

**Error 3: CORS errors on auth endpoints**
```
Access to fetch at 'http://localhost:3001/auth/signup' has been blocked by CORS policy
```
**Fix:** Make sure `app.enableCors()` is in your NestJS `main.ts`. Your Next.js frontend runs on `:3000` and NestJS on `:3001` — the browser blocks cross-origin requests by default.

**Error 4: NextAuth callback URL not configured (Google OAuth)**
```
Error: redirect_uri_mismatch
```
**Fix:** In Google Cloud Console, add the EXACT callback URL. For local: `http://localhost:3000/api/auth/callback/google`. For production: `https://your-app.vercel.app/api/auth/callback/google`.

**Error 5: PrismaAdapter "Unknown model 'User'"**
```
Error: Unknown model "User". Did you forget to run prisma generate?
```
**Fix:** You added the User model to `schema.prisma` but didn't run Prisma commands. Run `npx prisma generate` to generate the client and `npx prisma migrate dev --name add-users` to create the table.

---

## 🏥 THE PROJECT — Mini Ayurvena Gets Authentication

By the end of Phase 10:

```
mini-ayurvena/
├── app/
│   ├── api/auth/[...nextauth]/route.ts    ← NextAuth config
│   ├── login/page.tsx                      ← Login page
│   ├── signup/page.tsx                     ← Signup page
│   └── middleware.ts                       ← Protected route config
├── components/
│   ├── AuthProvider.tsx                     ← SessionProvider wrapper
│   └── RoleBasedUI.tsx                      ← Role-based rendering
└── .env.local                              ← NEXTAUTH_SECRET, GOOGLE_CLIENT_ID

hospital-api/
├── src/auth/
│   ├── auth.module.ts
│   ├── auth.controller.ts                   ← Signup endpoint
│   ├── auth.service.ts                      ← Password hashing, JWT generation
│   ├── jwt-auth.guard.ts                    ← JWT verification
│   └── roles.guard.ts                       ← Role checking
└── prisma/schema.prisma                     ← User model added
```

**New concepts learned:**
- Password hashing with bcrypt
- JWT tokens (generation, verification, expiry)
- NextAuth.js configuration
- Protected routes on both frontend (middleware) and backend (guards)
- Role-based access control
- Social login (Google OAuth)

**Cross-reference:** Your auth guards from this phase will protect Phase 11's test endpoints. The User model you added will be needed for the audit logging in Phase 13.

---

## 📚 WANT TO GO DEEPER?

- **NextAuth.js Docs:** `https://next-auth.js.org/getting-started/introduction`
- **JWT.io:** `https://jwt.io/` — Paste a JWT and decode it visually
- **bcrypt docs:** `https://www.npmjs.com/package/bcrypt`
- **OWASP Password Storage:** `https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html`

---

## ✅ BEFORE YOU MOVE ON

- [ ] What's the difference between authentication and authorization? (Auth = identity, authZ = permissions)
- [ ] Why hash passwords? (So a database leak doesn't expose user passwords)
- [ ] What does bcrypt.compare() do? (Compares a plain text password to a hashed one)
- [ ] What 3 parts make up a JWT? (Header, payload, signature)
- [ ] What does NextAuth's `authorize()` callback return? (User object on success, null/throw on failure)
- [ ] How do you protect a page from unauthenticated users in Next.js? (Middleware or `useSession` redirect)
- [ ] How do you protect an API endpoint in NestJS? (JwtAuthGuard + RolesGuard)
- [ ] What does `@Roles("ADMIN")` do? (Restricts endpoint access to admin users only)
- [ ] Where do you put social login credentials? (In `.env.local`, referenced in NextAuth config)
- [ ] How does role-based UI work? (Check `session.user.role` and conditionally render elements)

If you got all 10 — you're ready for Phase 11.

---

## 📤 HOW TO SUBMIT

```bash
git add .
git commit -m "phase 10 complete: authentication and authorization"
git push origin manasa
```

Then send the GitHub link to **Shivaganesh**.

---

## 👀 NEXT PHASE TEASER

**Phase 11: Testing.** You know how sometimes you make a change and suddenly something breaks and you have no idea what? Tests fix that. You write tests once, and every time you change code, they tell you if you broke something. This is the skill that separates professionals from amateurs. And you're about to learn it.

Go to `11-TESTING.md` when you're ready.
