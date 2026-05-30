# Next.js Middleware Auth & Security

## What It Does

Next.js middleware runs at the edge before every request — enforcing authentication, applying security headers, validating CSRF tokens, and checking permissions on all routes that require protection. It acts as the outermost gatekeeper: unauthenticated requests are rejected before they reach any page, API route, or Server Action.

## Why It Matters

```mermaid
flowchart TD
    A["Request arrives at edge"] --> B["Middleware runs BEFORE page renders"]
    B --> C{"Is route protected?"}
    C -->|Public| D["Next.js processes request normally"]
    C -->|Protected| E["Middleware checks auth cookie + CSRF token"]
    E --> F{"Valid session?"}
    F -->|No| G["302 Redirect to /login<br/>Auth cookie missing or expired"]
    F -->|Yes| H["Next.js processes request<br/>User ID available to Server Components"]
    G --> I["Attack blocked before reaching application code"]
    H --> J["Page rendered with user context"]

    K["CSRF validation in middleware<br/>on all mutating requests"]
    J --> K
    K --> L{"CSRF token valid?"}
    L -->|No| M["403 Forbidden<br/>Request rejected before business logic"]
    L -->|Yes| N["Request proceeds<br/>Server Action executes"]
```

**Without middleware auth:**
- Protected pages render server-side with user data → unauthenticated users see data → information leak
- API routes check auth inside the handler → expensive DB lookups on every request → performance waste
- Security headers only on specific routes → easy to miss a route

**With middleware auth:**
- Every request validated at edge before reaching any application code
- Unauthenticated requests rejected in microseconds — no DB call made
- Security headers applied globally — no route can forget to include them

## Middleware — Auth Guard + Security Headers

```typescript
// middleware.ts (Edge Runtime)
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";
import { randomBytes } from "node:crypto";

/**
 * Middleware executes BEFORE the page renders.
 * Use it for:
 * 1. Authentication — reject unauthenticated requests before any code runs
 * 2. Security headers — apply to every response
 * 3. CSRF validation — reject invalid CSRF tokens on state-changing requests
 * 4. Rate limiting — apply per-IP limits at the edge
 */
export function middleware(request: NextRequest) {
  const response = NextResponse.next();

  // ── Security Headers on EVERY response ──────────────────────────────
  const securityHeaders = {
    "X-Content-Type-Options": "nosniff",
    "X-Frame-Options": "DENY",
    "Referrer-Policy": "strict-origin-when-cross-origin",
    "Permissions-Policy": "camera=(), microphone=(), geolocation=(), payment=()",
    "Strict-Transport-Security": "max-age=63072000; includeSubDomains; preload",
  };

  Object.entries(securityHeaders).forEach(([key, value]) => {
    response.headers.set(key, value);
  });

  // ── Authentication Check ──────────────────────────────────────────────
  const sessionCookie = request.cookies.get("session");
  const publicPaths = ["/login", "/register", "/forgot-password", "/reset-password"];
  const isPublicPath = publicPaths.some((p) => request.nextUrl.pathname.startsWith(p));

  // If route is protected and no session — redirect to login
  if (!sessionCookie && !isPublicPath && !request.nextUrl.pathname.startsWith("/api/auth")) {
    const loginUrl = new URL("/login", request.url);
    loginUrl.searchParams.set("returnUrl", request.nextUrl.pathname);
    return NextResponse.redirect(loginUrl);
  }

  // If logged in and trying to access login page — redirect to dashboard
  if (sessionCookie && isPublicPath) {
    return NextResponse.redirect(new URL("/dashboard", request.url));
  }

  // ── CSRF Token Generation ────────────────────────────────────────────
  const mutatingMethods = ["POST", "PUT", "PATCH", "DELETE"];
  const isMutatingRequest = mutatingMethods.includes(request.method);

  if (isMutatingRequest) {
    // Validate CSRF token on all state-changing requests
    const csrfCookie = request.cookies.get("csrf-token")?.value;
    const csrfHeader = request.headers.get("x-csrf-token");
    const requestedWith = request.headers.get("x-requested-with");

    // Check 1: X-Requested-With header (browsers block cross-origin scripts from setting this)
    if (requestedWith !== "XMLHttpRequest") {
      return NextResponse.json(
        { error: "CSRF validation failed — cross-origin request blocked" },
        { status: 403 }
      );
    }

    // Check 2: Double-submit — both cookie and header must be present and match
    if (!csrfCookie || !csrfHeader) {
      return NextResponse.json(
        { error: "CSRF token missing" },
        { status: 403 }
      );
    }

    if (!timingSafeEqual(csrfCookie, csrfHeader)) {
      return NextResponse.json(
        { error: "CSRF token mismatch" },
        { status: 403 }
      );
    }
  }

  // ── CSP Nonce Generation ─────────────────────────────────────────────
  const nonce = randomBytes(32).toString("base64");
  const cspHeader = [
    "default-src 'none'",
    `script-src 'nonce-${nonce}' 'strict-dynamic'`,
    "style-src 'self' 'unsafe-inline'",
    "img-src 'self' data: https:",
    "font-src 'self'",
    "connect-src 'self' https://api.yourapp.com",
    "frame-ancestors 'none'",
    "base-uri 'self'",
    "form-action 'self'",
  ].join("; ");

  response.headers.set("Content-Security-Policy", cspHeader);

  // Propagate nonce to React via cookie
  response.cookies.set("csp-nonce", nonce, {
    httpOnly: false,
    secure: true,
    sameSite: "strict",
    path: "/",
  });

  return response;
}

function timingSafeEqual(a: string, b: string): boolean {
  if (a.length !== b.length) return false;
  let result = 0;
  for (let i = 0; i < a.length; i++) result |= a.charCodeAt(i) ^ b.charCodeAt(i);
  return result === 0;
}

export const config = {
  /**
   * Match all routes EXCEPT:
   * - _next/static — Next.js static assets (no auth needed)
   * - _next/image — Next.js image optimization (no auth needed)
   * - favicon.ico — static file
   * - api/trpc — handled separately
   * - .*\\..*$ — files with extensions (e.g., /robots.txt, /sitemap.xml)
   */
  matcher: [
    "/((?!_next/static|_next/image|favicon.ico|api/trpc|.*\\..*$).*)",
  ],
};
```

> 📖 **Docs**: [Next.js Middleware](https://nextjs.org/docs/app/building-your-application/routing/middleware) · [Next.js Route Matchers](https://nextjs.org/docs/app/building-your-application/routing/middleware#matching-paths)

## Route Protection with `matcher` Patterns

```typescript
// middleware.ts — Extended with role-based route protection
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

interface RouteConfig {
  path: string;
  requiredRoles?: string[];
  requiredPermissions?: string[];
}

const protectedRoutes: RouteConfig[] = [
  { path: "/dashboard", requiredRoles: ["admin", "editor", "viewer"] },
  { path: "/admin", requiredRoles: ["admin"] },
  { path: "/settings", requiredPermissions: ["settings:write"] },
  { path: "/reports", requiredRoles: ["admin", "editor"] },
  { path: "/api/admin/*", requiredRoles: ["admin"] },
];

export function middleware(request: NextRequest) {
  const pathname = request.nextUrl.pathname;

  // Find matching route config
  const routeConfig = protectedRoutes.find((r) => {
    if (r.path.includes("*")) {
      // Wildcard matching — convert /api/admin/* to regex
      const pattern = r.path.replace("*", ".*");
      return new RegExp(`^${pattern}`).test(pathname);
    }
    return pathname.startsWith(r.path);
  });

  if (!routeConfig) {
    // No route config — public route or unmatched — let through
    return NextResponse.next();
  }

  // Validate session exists
  const sessionCookie = request.cookies.get("session");
  if (!sessionCookie) {
    const loginUrl = new URL("/login", request.url);
    loginUrl.searchParams.set("returnUrl", pathname);
    return NextResponse.redirect(loginUrl);
  }

  // Validate session and get user permissions from session token
  // In production: decode JWT or query DB with session token
  const session = await validateSession(sessionCookie.value);
  if (!session) {
    return NextResponse.redirect(new URL("/login", request.url));
  }

  // Role-based check
  if (routeConfig.requiredRoles && !routeConfig.requiredRoles.includes(session.user.role)) {
    return NextResponse.redirect(new URL("/unauthorized", request.url));
  }

  // Permission-based check
  if (routeConfig.requiredPermissions) {
    const hasAllPermissions = routeConfig.requiredPermissions.every((p) =>
      session.user.permissions.includes(p)
    );
    if (!hasAllPermissions) {
      return NextResponse.redirect(new URL("/unauthorized", request.url));
    }
  }

  // Attach user context to headers for downstream use
  // Server Components can read these via headers()
  const response = NextResponse.next();
  response.headers.set("x-user-id", session.user.id);
  response.headers.set("x-user-role", session.user.role);
  response.headers.set("x-user-permissions", JSON.stringify(session.user.permissions));

  return response;
}
```

> 📖 **Docs**: [Next.js Route Groups for Middleware](https://nextjs.org/docs/app/building-your-application/routing/route-groups)

## Middleware for API Routes — Rate Limiting

```typescript
// lib/rateLimit.ts
/**
 * Simple in-memory rate limiter for edge middleware.
 * For production, use a distributed store (Redis) — in-memory resets on cold start.
 */
const rateLimitMap = new Map<string, { count: number; resetAt: number }>();

export function rateLimit(
  identifier: string,
  limit: number = 100,
  windowMs: number = 60_000
): { allowed: boolean; remaining: number } {
  const now = Date.now();
  const record = rateLimitMap.get(identifier);

  if (!record || record.resetAt < now) {
    rateLimitMap.set(identifier, { count: 1, resetAt: now + windowMs });
    return { allowed: true, remaining: limit - 1 };
  }

  if (record.count >= limit) {
    return { allowed: false, remaining: 0 };
  }

  record.count++;
  return { allowed: true, remaining: limit - record.count };
}
```

```typescript
// middleware.ts — Rate limiting applied at edge
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";
import { rateLimit } from "@/lib/rateLimit";

export async function middleware(request: NextRequest) {
  // Apply rate limiting to all API routes
  if (request.nextUrl.pathname.startsWith("/api/")) {
    // Use IP as identifier — in production use user ID if authenticated
    const ip = request.headers.get("x-forwarded-for")?.split(",")[0] ?? "unknown";
    const { allowed, remaining } = rateLimit(ip, 100, 60_000); // 100 req/min

    const response = NextResponse.next();
    response.headers.set("X-RateLimit-Remaining", String(remaining));

    if (!allowed) {
      return NextResponse.json(
        { error: "Too many requests" },
        {
          status: 429,
          headers: {
            "Retry-After": "60",
            "X-RateLimit-Remaining": "0",
          },
        }
      );
    }
  }

  return NextResponse.next();
}
```

## Server Component — Read Auth from Middleware Headers

```typescript
// app/dashboard/layout.tsx
import { cookies, headers } from "next/headers";

export default async function DashboardLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  // Read user context set by middleware — available in all Server Components
  const headersList = await headers();
  const userId = headersList.get("x-user-id");
  const userRole = headersList.get("x-user-role");

  if (!userId) {
    // Middleware should have redirected unauthenticated users
    // This is a safety check for Server Components that skip middleware
    redirect("/login");
  }

  // Optionally read from DB to get full user data
  const user = await db.user.findUnique({
    where: { id: userId },
    select: { id: true, name: true, email: true, role: true },
  });

  return (
    <div className="dashboard">
      <aside>{/* Sidebar with role-based nav items */}</aside>
      <main>{children}</main>
    </div>
  );
}
```

## Middleware + Server Actions — CSRF + Auth Validation

```typescript
// app/actions.ts
"use server";

import { headers } from "next/headers";

export async function submitOrder(formData: FormData) {
  // Read user context set by middleware — already validated
  const headersList = await headers();
  const userId = headersList.get("x-user-id");
  const userRole = headersList.get("x-user-role");

  if (!userId) {
    throw new Error("Unauthorized — user context not found");
  }

  // Validate CSRF token (middleware already validated, but double-check)
  const csrfCookie = cookies().get("csrf-token")?.value;
  const csrfHeader = headersList.get("x-csrf-token");

  if (!csrfCookie || !csrfHeader || csrfCookie !== csrfHeader) {
    throw new Error("CSRF validation failed");
  }

  // Proceed with business logic — user is authenticated and CSRF is valid
  const order = await db.order.create({
    data: {
      userId,
      items: parseOrderItems(formData),
      shippingAddress: parseAddress(formData),
    },
  });

  return { orderId: order.id };
}
```

> 📖 **Docs**: [Next.js Server Actions](https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations) · [Next.js headers()](https://nextjs.org/docs/app/api-reference/functions/headers)

## Auth Redirect with Return URL

```typescript
// middleware.ts — Preserving return URL after login

// When redirecting to login, preserve where the user wanted to go
const loginUrl = new URL("/login", request.url);
loginUrl.searchParams.set("returnUrl", request.nextUrl.pathname + request.nextUrl.search);

// On the login page, read returnUrl and redirect after successful login
// app/login/page.tsx
"use client";

import { useSearchParams, useRouter } from "next/navigation";

export default function LoginPage() {
  const router = useRouter();
  const searchParams = useSearchParams();
  const returnUrl = searchParams.get("returnUrl") ?? "/dashboard";

  async function handleLogin(formData: FormData) {
    const result = await loginAction(formData);
    if (result.success) {
      router.push(returnUrl); // Redirect to original destination
    }
  }

  return <LoginForm onSubmit={handleLogin} />;
}
```

## Key Insight

> **Middleware is the outermost gate — it must reject unauthenticated requests before any application code runs, not after. If your middleware allows unauthenticated requests to reach Server Components, you've already leaked data into the page before checking whether the user should see it. Validate at the edge, not in the page.**

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Auth check inside Server Component (not middleware) | Page renders with user data before auth check → information leak | Move auth check to middleware, reject before page renders |
| Checking auth in every API route individually | Duplicated logic, easy to forget in new routes | Enforce auth in middleware globally — single point of control |
| `matcher: ["/:path*"]` without exclusions | Middleware runs on static assets, images, causing overhead | Exclude `_next/static`, `_next/image`, `favicon.ico`, known public paths |
| No rate limiting on API routes | Brute force attacks on login, password reset, API endpoints | Add rate limiting in middleware — apply to `/api/*` routes |
| Redirect loop on middleware auth failure | `/login` redirects to `/login` → infinite loop | Check session cookie AND current path: if on login page and have session, redirect to dashboard |
| Trusting `x-user-id` header from client directly | Attacker forges these headers to impersonate users | User ID must come from validated session cookie, set by middleware only |
| No CSRF check in middleware for API routes | API routes vulnerable to CSRF even with auth cookie | Check `X-CSRF-Token` header + cookie on all mutating requests in middleware |
| Storing sensitive data in middleware response headers | Headers are visible in network tab — not a place for secrets | Use headers only for non-sensitive context (user ID, role); auth token stays in cookie |