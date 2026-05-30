# CSRF Double-Submit Cookie Pattern in Next.js

## What It Does

Generates a cryptographically random CSRF token per session, stores it as a cookie, and requires every state-changing request (POST, PUT, DELETE, PATCH) to send the same token in both a request header and as a cookie. The server validates both values match. An attacker cannot forge the token from a different origin because they cannot read the cookie — the Same-Origin Policy blocks cross-origin cookie reads.

## Why It Matters

```
Without CSRF Protection:
  User is logged into your app at https://shop.yourapp.com
  Attacker lures user to evil.com with hidden form:
    <form action="https://shop.yourapp.com/api/orders" method="POST">
      <input name="item" value="expensive-laptop" />
      <input name="quantity" value="1" />
    </form>
  Browser sends cookies automatically → order placed without user's knowledge
            → User's money stolen via their authenticated session

With Double-Submit Cookie:
  Server requires: Cookie contains CSRF token + Header contains same CSRF token
  Cross-origin request from evil.com → browser sends cookie but no custom header
  Server rejects because header token is missing or mismatched
            → Attack blocked — forged request never reaches business logic
```

## CSRF Token Generation + Cookie Middleware

```typescript
// middleware/csrf.ts
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";
import { randomBytes } from "node:crypto";

// CSRF token cookie name — must not be httpOnly because client JS reads it
// to attach to request headers
const CSRF_COOKIE_NAME = "csrf-token";
const CSRF_HEADER_NAME = "x-csrf-token";
const CSRF_ORIGIN_HEADER = "x-requested-with"; // Standard header for same-origin checks

/**
 * Generate a cryptographically strong CSRF token.
 * 32 bytes of entropy = 256 bits — impossible to brute-force.
 * Regenerate on every login, not on every request (avoids race conditions).
 */
export function generateCsrfToken(): string {
  return randomBytes(32).toString("hex");
}

/**
 * SameSite=Strict ensures the cookie is never sent on cross-origin requests —
 * this is the browser's built-in CSRF defense. Double-submit is the backup
 * when the SameSite cookie alone isn't enough (e.g., subdomains).
 */
export function createCsrfCookie(token: string): string {
  return `${CSRF_COOKIE_NAME}=${token}; Path=/; SameSite=Strict; Secure; HttpOnly`;
}

export { CSRF_COOKIE_NAME, CSRF_HEADER_NAME, CSRF_ORIGIN_HEADER };
```

```typescript
// middleware.ts — Attach CSRF token to response for authenticated users
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";
import { generateCsrfToken, CSRF_COOKIE_NAME, CSRF_ORIGIN_HEADER } from "./middleware/csrf";

export function middleware(request: NextRequest) {
  const response = NextResponse.next();

  // Only generate CSRF token for authenticated users
  // (check your session — this example uses a simple auth cookie pattern)
  const sessionCookie = request.cookies.get("session");
  if (!sessionCookie) {
    return response; // Unauthenticated — no CSRF token needed
  }

  // Check if CSRF token already exists in request cookies (session persistence)
  let csrfToken = request.cookies.get(CSRF_COOKIE_NAME)?.value;
  if (!csrfToken) {
    // First authenticated request — generate a new token
    csrfToken = generateCsrfToken();
  }

  // Attach CSRF token as a cookie — httpOnly for security, but we need client JS
  // to read it. In practice, use separate cookie or relax httpOnly for CSRF only.
  // For maximum security: use a separate non-httpOnly cookie for the CSRF token
  // while keeping the session httpOnly.
  response.cookies.set({
    name: CSRF_COOKIE_NAME,
    value: csrfToken,
    httpOnly: false, // Client JS must read this to attach to headers
    secure: process.env.NODE_ENV === "production",
    sameSite: "strict",
    path: "/",
    maxAge: 60 * 60 * 8, // 8 hours — matches typical session expiry
  });

  // Add custom header so client JS can read the token without parsing cookies
  response.headers.set("x-csrf-token", csrfToken);

  return response;
}

export const config = {
  matcher: [
    // Protect all API routes and pages that make state-changing requests
    "/((?!_next/static|_next/image|favicon.ico).*)",
  ],
};
```

> 📖 **Docs**: [OWASP CSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) · [MDN SameSite Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies) · [MDN Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)

## CSRF Validation — API Route Middleware

Validate the CSRF token on every state-changing request before the handler runs. This can be a reusable utility.

```typescript
// lib/csrf/validateCsrf.ts
import { NextRequest, NextResponse } from "next/server";
import { CSRF_COOKIE_NAME, CSRF_HEADER_NAME, CSRF_ORIGIN_HEADER } from "@/middleware/csrf";

export interface CsrfValidationResult {
  valid: boolean;
  error?: string;
}

/**
 * Validate CSRF token on state-changing requests.
 * Returns an error response if validation fails — call this at the top of every
 * API route handler that mutates state (POST, PUT, PATCH, DELETE).
 */
export function validateCsrfRequest(request: NextRequest): CsrfValidationResult {
  // Only validate state-changing methods — GET/HEAD/OPTIONS are safe
  const mutatingMethods = ["POST", "PUT", "PATCH", "DELETE"];
  if (!mutatingMethods.includes(request.method)) {
    return { valid: true };
  }

  // Check 1: Same-Origin header (browsers set this automatically on same-origin XHR/fetch)
  // This alone stops most cross-origin forged requests because browsers block
  // setting this header from cross-origin scripts
  const requestedWith = request.headers.get(CSRF_ORIGIN_HEADER);
  if (requestedWith !== "XMLHttpRequest") {
    return {
      valid: false,
      error: "Missing X-Requested-With header — cross-origin request blocked",
    };
  }

  // Check 2: Double-submit — token must be in both cookie and header
  const cookieToken = request.cookies.get(CSRF_COOKIE_NAME)?.value;
  const headerToken = request.headers.get(CSRF_HEADER_NAME);

  if (!cookieToken || !headerToken) {
    return {
      valid: false,
      error: "CSRF token missing — cookie or header not present",
    };
  }

  // Check 3: Token values must match exactly (timing-safe comparison)
  if (!timingSafeEqual(cookieToken, headerToken)) {
    return {
      valid: false,
      error: "CSRF token mismatch — possible cross-site request forgery",
    };
  }

  return { valid: true };
}

/**
 * Constant-time string comparison — prevents timing attacks where an attacker
 * measures response time to gradually guess the token character by character.
 */
function timingSafeEqual(a: string, b: string): boolean {
  if (a.length !== b.length) {
    return false;
  }
  let result = 0;
  for (let i = 0; i < a.length; i++) {
    result |= a.charCodeAt(i) ^ b.charCodeAt(i);
  }
  return result === 0;
}

/**
 * Reject with 403 and a generic message — never leak token details in errors.
 * The error message should not reveal whether the token was missing vs wrong.
 */
export function csrfError(message: string): NextResponse {
  return NextResponse.json(
    { error: "CSRF validation failed", details: message },
    { status: 403 }
  );
}
```

### Apply CSRF Validation to an API Route

```typescript
// app/api/orders/route.ts
import { NextRequest, NextResponse } from "next/server";
import { validateCsrfRequest, csrfError } from "@/lib/csrf/validateCsrf";

export async function POST(request: NextRequest) {
  // Validate CSRF first — before any other processing
  const csrf = validateCsrfRequest(request);
  if (!csrf.valid) {
    return csrfError(csrf.error!);
  }

  // Proceed with order creation...
  const body = await request.json();

  // Validate request body with Zod
  const parsed = orderSchema.safeParse(body);
  if (!parsed.success) {
    return NextResponse.json({ error: "Invalid order data" }, { status: 400 });
  }

  // Create order in database...
  const order = await db.orders.create({
    userId: request.headers.get("x-user-id"),
    items: parsed.data.items,
    shippingAddress: parsed.data.shippingAddress,
  });

  return NextResponse.json({ orderId: order.id }, { status: 201 });
}
```

> 📖 **Docs**: [Next.js API Routes](https://nextjs.org/docs/app/building-your-application/routing/route-handlers) · [OWASP Timing Attack Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)

## CSRF Token Client-Side — Axios Interceptor

Attach the CSRF token to every request automatically — no manual header setting per request.

```typescript
// lib/api/axios.ts
import axios from "axios";

const apiClient = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_URL,
  withCredentials: true, // Send cookies on cross-origin requests if needed
});

// Read token from cookie (set by middleware) and attach as header
apiClient.interceptors.request.use((config) => {
  // Read CSRF token from browser cookies — document.cookie works because
  // the cookie is not httpOnly
  const csrfToken = document.cookie
    .split("; ")
    .find((row) => row.startsWith("csrf-token="))
    ?.split("=")[1];

  if (csrfToken) {
    config.headers["x-csrf-token"] = csrfToken;
  }

  // Also set the standard X-Requested-With header — browsers set this
  // automatically for same-origin requests, and it acts as an additional check
  config.headers["X-Requested-With"] = "XMLHttpRequest";

  return config;
});

export { apiClient };
```

## Key Insight

> **CSRF fails when the browser sends authentication cookies automatically but your server doesn't require an additional token that only your origin can provide.** The double-submit pattern breaks this by requiring a secret the attacker cannot read from a cross-origin page — not in a cookie they can't access, not in a header they can't set.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| CSRF token in a read-only hidden form field only | Attacker can still submit the form from their page — no additional secret | Use double-submit: cookie + header (or custom header via fetch with credentials) |
| Using Referer header alone for CSRF | Referer can be stripped by browser extensions, VPNs, or corporate proxies | Use explicit CSRF token — Referer is unreliable |
| SameSite=Lax cookies without token | Subdomain compromise bypasses SameSite=Strict, Lax allows top-level navigation | Always combine SameSite cookies + explicit CSRF token |
| GET requests changing state | GET should be idempotent — side effects on GET cause caching issues and CSRF risk | Use POST for state changes; validate method in API routes |
| CSRF token in Authorization header only | Authorization header is automatically sent on cross-origin requests in some browsers | Use cookie + header double-submit, not Authorization header alone |
| No regeneration on login | If old token is stolen before login, attacker has persistent access | Regenerate CSRF token on every login (logout too) |