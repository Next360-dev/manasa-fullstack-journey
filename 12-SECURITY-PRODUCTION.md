# PHASE 12 — Security & Production Readiness

**Duration:** 2 weeks
**Goal:** The app follows security best practices. XSS, CSRF, and injection attacks are prevented. Performance is optimized.

---

## 📋 WHAT'S IN THIS PHASE

- [OWASP Top 10 Simplified](#concept-1-the-owasp-top-10--the-10-biggest-threats)
- [Helmet.js — Security Headers](#concept-2-helmetjs--security-headers-in-one-line)
- [XSS Prevention](#concept-3-xss--when-users-inject-code)
- [Rate Limiting](#concept-4-rate-limiting--stop-brute-force)
- [Performance Optimization](#concept-5-performance--making-the-app-fast)
- [Caching Strategies](#concept-6-caching--dont-compute-the-same-thing-twice)
- [Deep Dives: CSP, Redis, Bundle Analysis](#-deep-dive-content-security-policy)
- [Tasks: Security → Performance → Monitoring](#-tasks)
- [Common Errors](#-common-errors--how-to-fix-them)

---

## 🪝 THE HOOK

You know what happens to apps that don't think about security?

- In 2023, a hacker stole data from 37 million patients by exploiting a simple API vulnerability.
- In 2022, a single XSS attack on a healthcare site exposed 500,000 medical records.
- Every day, automated bots scan the internet for vulnerable apps.

Your Mini Ayurvena app has real patient data (even if dummy data). It has login. It has API endpoints. It is a target.

This phase teaches you to think like a hacker so you can build like a defender. Not paranoid. Just prepared.

---

## 🧠 THE ANALOGY

Building features without security is like building a house with no locks on the doors. Looks great. Works fine. Until someone walks in.

Security is:
- **Front door lock** = authentication (Phase 10 ✅)
- **Window locks** = input validation, XSS prevention
- **Door chain** = rate limiting (can't force the door open with repeated attempts)
- **Security camera** = logging and monitoring
- **Fire extinguisher** = error handling that doesn't leak information

---

## 🛠️ THE CORE CONCEPTS

### Concept 1: The OWASP Top 10 — The 10 biggest threats

**OWASP** (Open Web Application Security Project) publishes a list of the 10 most critical web security risks. Here they are, simplified:

| # | Risk | What it means | How Mini Ayurvena handles it |
|---|------|---------------|------------------------------|
| 1 | **Broken Access Control** | Users can access data they shouldn't | JWT + RolesGuard (Phase 10) |
| 2 | **Cryptographic Failures** | Passwords stored in plain text | bcrypt hashing (Phase 10) |
| 3 | **Injection** | SQL, NoSQL, command injection | Prisma parameterized queries |
| 4 | **Insecure Design** | Flaws in app architecture | Proper NestJS layered design |
| 5 | **Security Misconfiguration** | Default configs, unnecessary features | Helmet.js (this phase) |
| 6 | **Vulnerable Components** | Outdated dependencies | `npm audit` (this phase) |
| 7 | **Auth Failures** | Weak login, session issues | NextAuth + JWT (Phase 10) |
| 8 | **Data Integrity Failures** | Tampered data, CSRF | CSRF tokens (this phase) |
| 9 | **Logging Failures** | No trace of attacks | Sentry (Phase 13) |
| 10 | **SSRF** | Server-side request forgery | Input validation |

**You don't need to memorize all 10.** Just know they exist. Every time you build a feature, ask: "which OWASP risk does this touch?"

---

### Concept 2: Helmet.js — Security Headers in One Line

**Helmet.js** sets HTTP security headers that prevent common attacks. You add ONE line and get 15+ security headers automatically.

```bash
npm install helmet
```

```typescript
// In NestJS main.ts
import helmet from "helmet";

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.use(helmet());
  // This ONE line sets all these security headers:
  // - Content-Security-Policy: prevents XSS by controlling what resources can load
  // - X-Content-Type-Options: prevents MIME type sniffing
  // - X-Frame-Options: prevents clickjacking (your page in an iframe on another site)
  // - Strict-Transport-Security: forces HTTPS
  // - X-DNS-Prefetch-Control: controls browser DNS prefetching
  // - And 10+ more headers

  await app.listen(3001);
}
```

**Before Helmet — inspect your headers:**
```bash
curl -I http://localhost:3001
# Output might show: no security headers at all
```

**After Helmet:**
```bash
curl -I http://localhost:3001
# Output shows: X-Frame-Options: SAMEORIGIN, Content-Security-Policy: ..., etc.
```

---

### Concept 3: XSS — When Users Inject Code

**XSS** (Cross-Site Scripting) is when an attacker injects malicious JavaScript into your page. For example:

```html
<!-- If a patient's name is: <script>stealCookies()</script> -->
<!-- And you render it directly: -->
<h1>Welcome, <script>stealCookies()</script>!</h1>
<!-- The script runs. The attacker now has your cookies. -->
```

**How to prevent XSS:**

1. **Never trust user input.** Every input is potentially malicious.

2. **Use libraries that auto-escape.** React does this by default. If you do:
```tsx
// SAFE — React escapes the content automatically
<div>{userInput}</div>
// If userInput = "<script>alert('xss')</script>"
// React renders: &lt;script&gt;alert('xss')&lt;/script&gt;
// It's displayed as text, not executed as code
```

3. **Sanitize HTML on the backend** (defense in depth):
```typescript
import * as sanitizeHtml from "sanitize-html";

function sanitize(input: string): string {
  return sanitizeHtml(input, {
    allowedTags: [],        // No HTML tags allowed
    allowedAttributes: {},  // No attributes allowed
  });
}

// Use it on every user input:
const cleanName = sanitize(userInput);
// "<script>alert('xss')</script>" becomes "alert('xss')"
// The script tags are stripped
```

4. **Content Security Policy (CSP)** — tells the browser what scripts are allowed:
```typescript
// With Helmet, configure CSP:
app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      scriptSrc: ["'self'", "'unsafe-inline'"],
      styleSrc: ["'self'", "'unsafe-inline'"],
      imgSrc: ["'self'", "data:", "https:"],
      // Only allow scripts from your own domain
      // Block inline scripts unless they have a nonce
    },
  },
}));
```

---

### Concept 4: Rate Limiting — Stop Brute Force

Without rate limiting, an attacker can try 1 million passwords per minute. With rate limiting, they get 5 tries, then blocked for 15 minutes.

```bash
npm install @nestjs/throttler
```

```typescript
// In app.module.ts
import { ThrottlerModule, ThrottlerGuard } from "@nestjs/throttler";
import { APP_GUARD } from "@nestjs/core";

@Module({
  imports: [
    ThrottlerModule.forRoot([
      {
        ttl: 60000,    // Time window: 60 seconds
        limit: 10,     // Max 10 requests per window
        // 10 requests per minute per IP. Normal users won't notice.
        // Attackers are blocked after 10 attempts.
      },
    ]),
  ],
  providers: [
    {
      provide: APP_GUARD,
      useClass: ThrottlerGuard,  // Apply globally to all endpoints
    },
  ],
})
export class AppModule {}

// Stricter limits for login:
@Controller("auth")
export class AuthController {
  @Post("login")
  @SkipThrottle(false)  // Enable throttling (it's disabled by default on this endpoint)
  @Throttle({ default: { ttl: 60000, limit: 5 } })  // Max 5 login attempts per minute
  async login(@Body() dto: LoginDto) {
    return this.authService.login(dto);
  }
}
```

**What the user sees when rate-limited:**
```json
{
  "statusCode": 429,
  "message": "Too Many Requests — you have been rate limited. Try again in 60 seconds.",
  "error": "ThrottlerException"
}
```

---

### Concept 5: Performance — Making the App Fast

Users expect pages to load in under 2 seconds. After 3 seconds, 40% of users leave.

**Next.js Image Component — automatic optimization:**
```tsx
import Image from "next/image";

// BAD — regular img tag, no optimization
<img src="/doctor.jpg" alt="Doctor" width="400" height="300" />

// GOOD — Next.js Image (optimizes, lazy loads, responsive)
<Image
  src="/doctor.jpg"
  alt="Dr. Sharma"
  width={400}
  height={300}
  priority  // Load immediately (use for hero images above the fold)
/>
// Next.js automatically:
// - Serves WebP format (smaller than JPEG)
// - Generates multiple sizes for different screens
// - Lazy loads images below the fold
// - Adds blur placeholder while loading
```

**Bundle analysis — find what's making your app slow:**
```bash
npm install -D @next/bundle-analyzer
```

```javascript
// next.config.js
const withBundleAnalyzer = require("@next/bundle-analyzer")({
  enabled: process.env.ANALYZE === "true",
});

module.exports = withBundleAnalyzer({
  // your Next.js config
});
```

```bash
ANALYZE=true npm run build
# Opens a browser showing a visual map of your bundle size
# Find the big blocks and optimize them
```

**Lazy loading — don't load what you don't need:**
```tsx
import dynamic from "next/dynamic";

// BAD — loads immediately, even if user never opens it
import ReportChart from "./ReportChart";

// GOOD — loads only when the component is rendered
const ReportChart = dynamic(() => import("./ReportChart"), {
  loading: () => <p>Loading chart...</p>,
  ssr: false,  // Don't render on server (it's browser-only)
});
```

---

### Concept 6: Caching — Don't Compute the Same Thing Twice

**CDN caching — for static assets (images, CSS, JS files):**
```typescript
// In Next.js, static files in /public are automatically cached by CDN
// Vercel adds Cache-Control headers automatically

// For API responses, add cache headers:
app.get("/patients", (req, res) => {
  res.set("Cache-Control", "public, max-age=60, stale-while-revalidate=300");
  // Cache for 60 seconds, but serve stale for up to 300 seconds while re-fetching
  res.json(patients);
});
```

**Database query caching with Redis:**
```bash
npm install @nestjs/cache-manager cache-manager cache-manager-redis-store
```

```typescript
// In your service — cache expensive queries:
async findAll() {
  const cacheKey = "patients:all";

  // Try cache first
  const cached = await this.cacheManager.get(cacheKey);
  if (cached) {
    return cached;  // Return cached data immediately
  }

  // Cache miss — query database
  const patients = await this.prisma.patient.findMany();

  // Store in cache for 60 seconds
  await this.cacheManager.set(cacheKey, patients, 60);

  return patients;
}
// Next request within 60 seconds: instant response from cache
// After 60 seconds: fresh data from database
```

---

## ✅ MINI CHECK-IN

1. Name 3 security headers Helmet.js sets. (CSP, X-Frame-Options, HSTS)
2. What does rate limiting prevent? (Brute force attacks, DoS)
3. How does React help prevent XSS? (Auto-escapes content in JSX)
4. What does lazy loading do? (Loads components only when needed)

---

## 📋 TASKS

### WEEK 1: Security Hardening

---

### 🔴 Task 1: Add Helmet.js

**What to do:** Add security headers to your NestJS backend.

```bash
cd hospital-api
npm install helmet
```

In `main.ts`:
```typescript
import helmet from "helmet";

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.use(helmet());
  app.enableCors({
    origin: process.env.FRONTEND_URL || "http://localhost:3000",
    // Only allow your frontend domain
  });

  await app.listen(3001);
}
```

**Verify it works:**
```bash
curl -I http://localhost:3001
```
Look for: `X-Frame-Options`, `X-Content-Type-Options`, `Strict-Transport-Security` in the response headers.

**Success condition:** Security headers are present in all API responses.

---

### 🔴 Task 2: Add rate limiting

**What to do:** Add rate limiting to all endpoints, with stricter limits on login.

```bash
npm install @nestjs/throttler
```

Configure ThrottlerModule in `app.module.ts` (use the code from Concept 4).

**Test it:**
```bash
# Make 11 rapid requests:
for i in $(seq 1 11); do
  curl -s http://localhost:3001/patients -o /dev/null -w "%{http_code}\n"
done
# First 10 should return 200, 11th should return 429
```

**Success condition:** After 10 requests per minute, you get 429 Too Many Requests.

---

### 🔴 Task 3: Add input sanitization

**What to do:** Add HTML sanitization to all user inputs.

```bash
npm install sanitize-html
```

Create a helper:
```typescript
// File: src/common/utils/sanitize.ts
import sanitizeHtml from "sanitize-html";

export function sanitize(input: string): string {
  return sanitizeHtml(input, {
    allowedTags: [],
    allowedAttributes: {},
  });
}
```

Create a NestJS pipe that automatically sanitizes all inputs:
```typescript
// File: src/common/pipes/sanitize.pipe.ts
import { PipeTransform, Injectable } from "@nestjs/common";

@Injectable()
export class SanitizePipe implements PipeTransform {
  transform(value: any) {
    if (typeof value === "string") {
      return sanitize(value);
    }
    if (typeof value === "object" && value !== null) {
      Object.keys(value).forEach((key) => {
        if (typeof value[key] === "string") {
          value[key] = sanitize(value[key]);
        }
      });
    }
    return value;
  }
}
```

**Success condition:** `<script>alert('xss')</script>` entered in any form field becomes `alert('xss')` when saved.

---

### 🔴 Task 4: Security audit — npm audit

**What to do:** Check your dependencies for known vulnerabilities.

```bash
npm audit
# Shows a table of vulnerabilities: severity, package, title, path

# Fix what you can automatically:
npm audit fix
# This updates packages to safe versions when possible

# If vulnerabilities remain, check each one:
npm audit --audit-level=high
# Shows only high and critical vulnerabilities
```

**Success condition:** `npm audit` shows 0 critical, 0 high vulnerabilities. Your dependencies are safe.

---

### 🔴 Task 5: Enable HTTPS in production

**What to do:** Ensure Railway serves your API over HTTPS.

**Railway does this automatically** — every Railway URL is served over HTTPS. But you should also redirect HTTP to HTTPS:

```typescript
// In NestJS main.ts — force HTTPS
app.use((req, res, next) => {
  if (req.headers["x-forwarded-proto"] !== "https" && process.env.NODE_ENV === "production") {
    return res.redirect(`https://${req.headers.host}${req.url}`);
  }
  next();
});
```

**Success condition:** Visiting your Railway URL over HTTP redirects to HTTPS. The padlock icon shows in the browser.

---

### WEEK 2: Performance Optimization

---

### 🔴 Task 6: Optimize images with Next.js Image

**What to do:** Replace all `<img>` tags with Next.js `<Image>` component.

```tsx
// Before:
<img src="/doctors/dr-sharma.jpg" alt="Dr. Sharma" className="rounded-full" />

// After:
import Image from "next/image";

<Image
  src="/doctors/dr-sharma.jpg"
  alt="Dr. Sharma"
  width={80}
  height={80}
  className="rounded-full"
/>
```

Also configure allowed image domains in `next.config.js`:
```javascript
module.exports = {
  images: {
    remotePatterns: [
      { protocol: "https", hostname: "images.unsplash.com" },
      { protocol: "https", hostname: "res.cloudinary.com" },  // For Phase 13 uploads
    ],
  },
};
```

**Success condition:** All images use the Next.js Image component. Lighthouse audit shows "Properly sized images" and "Next-gen formats" as passing.

---

### 🔴 Task 7: Run bundle analyzer

**What to do:** Find and fix large dependencies.

```bash
npm install -D @next/bundle-analyzer
```

Configure and run:
```bash
ANALYZE=true npm run build
```

This opens a browser with a visual map of your bundle. Look for:
- 🟥 Red blocks = big dependencies
- Multiple copies of the same library (a sign of dependency conflicts)
- Libraries that could be lazy-loaded

**Common fixes:**
```tsx
// Instead of importing a heavy library at the top of the file:
import { Chart } from "react-chartjs-2";

// Lazy load it — loads only when the component renders:
const Chart = dynamic(() => import("react-chartjs-2").then(mod => mod.Chart), {
  ssr: false,
});
```

**Success condition:** Bundle size is under 300KB for the main bundle (excluding Next.js runtime).

---

### 🔴 Task 8: Add loading states and Suspense

**What to do:** Add Suspense boundaries to every page that fetches data.

```tsx
import { Suspense } from "react";
import { Skeleton } from "@/components/ui/skeleton";

function LoadingSkeleton() {
  return (
    <div className="space-y-4">
      <Skeleton className="h-8 w-48" />
      <div className="grid grid-cols-3 gap-4">
        {[1, 2, 3].map((i) => (
          <Skeleton key={i} className="h-32 rounded-xl" />
        ))}
      </div>
    </div>
  );
}

// Instead of a "Loading..." text, show a skeleton:
export default function PatientsPage() {
  return (
    <Suspense fallback={<LoadingSkeleton />}>
      <PatientList />
    </Suspense>
  );
}
```

**Success condition:** Every data-fetching page shows a skeleton while loading. No page shows a blank white screen.

---

### 🟡 Task 9: Add Redis caching

**What to do:** Cache frequently accessed API endpoints.

```bash
npm install @nestjs/cache-manager cache-manager
```

```typescript
// In app.module.ts
import { CacheModule } from "@nestjs/cache-manager";

@Module({
  imports: [
    CacheModule.register({
      ttl: 60,  // Cache for 60 seconds
      max: 100, // Maximum 100 items in cache
    }),
  ],
})
```

```typescript
// In PatientsService
@Injectable()
export class PatientsService {
  constructor(
    private prisma: PrismaClient,
    @Inject(CACHE_MANAGER) private cacheManager: Cache,
  ) {}

  async findAll() {
    const cacheKey = "patients:all";
    const cached = await this.cacheManager.get(cacheKey);
    if (cached) return cached;

    const patients = await this.prisma.patient.findMany();
    await this.cacheManager.set(cacheKey, patients, 60);
    return patients;
  }

  async create(data: CreatePatientDto) {
    const patient = await this.prisma.patient.create({ data });
    await this.cacheManager.del("patients:all");  // Clear cache when data changes
    return patient;
  }
}
```

**Success condition:** First request takes normal time. Second request (within 60 seconds) is instant — served from cache.

---

### 🟡 Task 10: Add database indexes

**What to do:** Add Prisma indexes for frequently queried fields.

```prisma
model Patient {
  id          Int      @id @default(autoincrement())
  name        String
  age         Int
  phone       String   @unique
  bloodGroup  String
  createdAt   DateTime @default(now())

  // Add indexes for search and filter queries:
  @@index([name])              // Fast search by name
  @@index([bloodGroup])        // Fast filter by blood group
  @@index([bloodGroup, age])   // Composite: fast filter by both

  appointments Appointment[]
}
```

Run `npx prisma migrate dev --name add-indexes`.

**Success condition:** Queries that filter by name or blood group use indexes (check with `EXPLAIN ANALYZE`).

---

### 🟢 Task 11: Lighthouse audit

**What to do:** Run a Lighthouse audit and fix any issues.

1. Open Chrome DevTools → Lighthouse tab
2. Click "Analyze page load"
3. Check scores for: Performance, Accessibility, SEO, Best Practices

**Common fixes:**
- **Low Performance** → lazy load components, optimize images, reduce bundle size
- **Low Accessibility** → add alt text, fix contrast, add labels
- **Low SEO** → add meta tags, semantic HTML, proper heading hierarchy
- **Low Best Practices** → use HTTPS, proper image sizes, no console errors

**Success condition:** Lighthouse scores of 90+ on all 4 categories.

---

## ⚠️ COMMON ERRORS & HOW TO FIX THEM

**Error 1: Helmet.js breaks the admin panel or frontend**
```
Refused to load the script '...' because it violates the following Content Security Policy directive
```
**Fix:** Helmet's default CSP (Content Security Policy) blocks inline scripts and external resources. Configure CSP to allow what you need:
```typescript
app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      scriptSrc: ["'self'", "'unsafe-inline'"],  // Allow inline scripts
      styleSrc: ["'self'", "'unsafe-inline'"],    // Allow inline styles
    },
  },
}));
```

**Error 2: Rate limiting blocks legitimate users**
```
429 Too Many Requests
```
**Fix:** Your rate limit is too strict. If the frontend makes multiple API calls when a page loads (e.g., patients + doctors + appointments in parallel), those count as 3 requests. Increase the limit: `ttl: 60000, limit: 30` and see if that's comfortable. Then adjust down.

**Error 3: Bundle analyzer shows a huge dependency**
```
// Some package is 500KB+ in the bundle
```
**Fix:** Check if you can import only what you need:
```typescript
// BAD — imports the whole library
import { Chart } from "chart.js";

// GOOD — imports only the specific chart type
import { Line } from "react-chartjs-2";
```
Or lazy-load the component with `dynamic()`.

**Error 4: Images still show as "not optimized" in Lighthouse**
**Fix:** Make sure you:
1. Used `import Image from "next/image"` (not the `<img>` tag)
2. Added `width` and `height` props (they're required)
3. Configured `remotePatterns` in `next.config.js` for external images
4. Used `priority` for above-the-fold images

---

## 🏥 THE PROJECT — Mini Ayurvena Gets Secured

By the end of Phase 12:

```
hospital-api/
├── src/main.ts                         ← Helmet.js, CORS, HTTPS redirect
├── src/common/
│   ├── pipes/sanitize.pipe.ts           ← Input sanitization
│   └── utils/sanitize.ts               ← Sanitize helper
├── prisma/schema.prisma                ← Database indexes added
└── .env                                ← RATE_LIMIT_TTL, RATE_LIMIT_MAX

mini-ayurvena/
├── next.config.js                      ← Image optimization config
├── app/page.tsx                        ← Loading skeletons on all pages
├── components/LoadingSkeleton.tsx       ← Reusable skeleton component
└── .env.local                          ← NEXT_PUBLIC_API_URL
```

**Security features active:**
- ✅ Helmet security headers on all responses
- ✅ Rate limiting on all endpoints (5/min on login, 10/min on API)
- ✅ Input sanitization on all user inputs
- ✅ HTTPS enforced in production
- ✅ 0 critical vulnerabilities (npm audit)

**Performance features active:**
- ✅ Optimized images with Next.js Image
- ✅ Bundle analysis completed
- ✅ Lazy loading for heavy components
- ✅ Loading skeletons on all pages
- ✅ API caching (optional with Redis)

---

## 📚 WANT TO GO DEEPER?

- **OWASP Top 10:** `https://owasp.org/www-project-top-ten/`
- **Security Headers Checker:** `https://securityheaders.com/` — Paste your URL and get a grade
- **Web.dev (Lighthouse):** `https://web.dev/measure/` — Free performance audit
- **Next.js Image Optimization:** `https://nextjs.org/docs/app/building-your-application/optimizing/images`

---

## ✅ BEFORE YOU MOVE ON

- [ ] What does Helmet.js do? (Sets 15+ security HTTP headers)
- [ ] What does rate limiting prevent? (Brute force, abuse, DoS attacks)
- [ ] How do you prevent XSS? (Sanitize input, escape output, CSP header)
- [ ] What does Content-Security-Policy do? (Controls what resources can load)
- [ ] How does Next.js Image optimize images? (WebP, responsive sizes, lazy loading)
- [ ] What does bundle analyzer show? (Visual map of bundle size by dependency)
- [ ] What does `Suspense` do? (Shows a fallback until async content loads)
- [ ] Why add database indexes? (Make search/filter queries faster)
- [ ] What does `npm audit` check? (Known vulnerabilities in dependencies)
- [ ] Name 3 things you can cache. (CDN assets, API responses, database queries)

If you got all 10 — you're ready for Phase 13.

---

## 📤 HOW TO SUBMIT

```bash
git add .
git commit -m "phase 12 complete: security hardening and performance optimization"
git push origin manasa
```

Then send the GitHub link to **Shivaganesh**.

---

## 👀 NEXT PHASE TEASER

**Phase 13: Advanced Features & DevOps.** Real-time notifications when someone books an appointment. File uploads for patient photos. Docker containers that run everywhere. A CI/CD pipeline that tests, builds, and deploys automatically. Sentry error tracking that catches issues before users report them. This is the final phase. After this, you're not just a full-stack developer — you're one who can build, ship, and maintain production-grade apps.

Go to `13-ADVANCED-DEVOPS.md` when you're ready.
