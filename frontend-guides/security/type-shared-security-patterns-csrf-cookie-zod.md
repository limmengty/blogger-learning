# Type-Shared Security Patterns — CSRF, Cookies, Zod & Security Headers

## What It Does

These patterns apply regardless of framework — Next.js, React, Angular, or Vue. They cover the full security surface of a frontend application: CSRF attack prevention, cookie configuration, input validation with Zod, security headers reference, and OWASP cheat sheet citations. Every framework-specific document in this guide builds on these patterns.

## Why It Matters

```mermaid
flowchart LR
    A["Browser auto-sends cookies<br/>on every request to your domain"] --> B["Attacker tricks user to<br/>visit evil.com"]
    B --> C["Form POST from evil.com<br/>targets your API"]
    C --> D{"Same-Origin Policy blocks:"}
    D --> E["Reading your cookies"]
    D --> F["Setting custom headers<br/>(X-CSRF-Token)"]
    C --> G["But browser SENDS cookies<br/>automatically to your API"]

    G --> H{"CSRF Token validates?"}
    H -->|No token| I["Server processes<br/>forged request"]
    H -->|Valid token| J["Server rejects<br/>forged request"]
    I --> K["Order placed, data changed,<br/>account modified — attacker wins"]
    J --> L["403 Forbidden<br/>Attack blocked"]

    style I fill:#ffcccc
    style J fill:#ccffcc
```

## CSRF Double-Submit Cookie Pattern — Framework-Agnostic

The CSRF double-submit pattern works identically in any framework. The flow:

1. **Server generates** a cryptographically random token (32 bytes / 256 bits minimum)
2. **Server sets** it as a cookie (httpOnly: false — client JS must read it)
3. **Client reads** the token and sends it as a custom header on every state-changing request
4. **Server validates** both cookie and header values match

The attacker cannot read the cookie (Same-Origin Policy) and cannot set the custom header (cross-origin scripts cannot set `X-CSRF-Token`). The server rejects requests that lack the matching header.

```typescript
// lib/security/csrf.ts
import { randomBytes } from "node:crypto";

export interface CsrfTokenPair {
  cookieValue: string;
  headerValue: string;
}

/**
 * Generate a new CSRF token pair.
 * The cookie value and header value are identical — the server validates they match.
 * Using the same value in both places means the attacker would need to:
 * 1. Read the cookie (blocked by Same-Origin Policy)
 * 2. Set a custom header (blocked by cross-origin script restriction)
 * Both conditions must be met to forge a valid request.
 */
export function generateCsrfTokenPair(): CsrfTokenPair {
  const token = randomBytes(32).toString("hex");
  return {
    cookieValue: token,
    headerValue: token,
  };
}

/**
 * Validate a CSRF token pair using timing-safe comparison.
 * Prevents timing attacks where attacker guesses token byte-by-byte
 * by measuring response time differences.
 */
export function validateCsrfToken(
  cookieValue: string,
  headerValue: string
): boolean {
  if (!cookieValue || !headerValue) return false;
  if (cookieValue.length !== headerValue.length) return false;

  // Constant-time comparison — takes the same amount of time regardless
  // of where the first difference occurs in the strings
  let result = 0;
  for (let i = 0; i < cookieValue.length; i++) {
    result |= cookieValue.charCodeAt(i) ^ headerValue.charCodeAt(i);
  }
  return result === 0;
}
```

```typescript
// Example: Express/Koa/Fastify middleware for CSRF validation
// Works with any Node.js HTTP framework
export function csrfValidationHandler(
  cookieName = "csrf-token",
  headerName = "x-csrf-token"
) {
  return async (ctx: any, next: () => Promise<void>) => {
    // Only validate mutating methods — GET/HEAD/OPTIONS are read-only
    const mutatingMethods = ["POST", "PUT", "PATCH", "DELETE"];
    if (!mutatingMethods.includes(ctx.method.toUpperCase())) {
      await next();
      return;
    }

    // Also check X-Requested-With header — browsers set this automatically
    // for same-origin XHR/fetch, and cross-origin scripts cannot set it
    const requestedWith = ctx.get("x-requested-with");
    if (requestedWith !== "XMLHttpRequest") {
      ctx.status = 403;
      ctx.body = { error: "CSRF validation failed" };
      return;
    }

    const cookieToken = ctx.cookies.get(cookieName);
    const headerToken = ctx.get(headerName);

    if (!cookieToken || !headerToken) {
      ctx.status = 403;
      ctx.body = { error: "CSRF token missing" };
      return;
    }

    if (!validateCsrfToken(cookieToken, headerToken)) {
      ctx.status = 403;
      ctx.body = { error: "CSRF token mismatch" };
      return;
    }

    await next();
  };
}
```

> 📖 **Docs**: [OWASP CSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) · [MDN SameSite Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies)

## Cookie Security Configuration — Complete Reference

Every cookie carrying session or CSRF data must be configured with these attributes:

```typescript
export interface CookieConfig {
  name: string;
  value: string;
  httpOnly: boolean;       // Cannot be read by client JS — prevents XSS stealing cookies
  secure: boolean;         // Only sent over HTTPS — prevents MITM from intercepting cookie
  sameSite: "strict" | "lax" | "none";  // Controls when cookie is sent in cross-origin requests
  path?: string;            // Scope cookie to specific URL path
  domain?: string;         // Scope cookie to specific domain
  maxAge?: number;          // Expiry in seconds from now
}

const sessionCookie: CookieConfig = {
  name: "session",
  value: userSessionToken,
  httpOnly: true,          // ✅ Block client JS from reading — XSS cannot exfiltrate
  secure: true,            // ✅ HTTPS only — no cleartext transmission
  sameSite: "strict",      // ✅ Never sent on cross-origin requests — browser blocks it
  path: "/",
  maxAge: 60 * 60 * 8,    // 8-hour expiry — logout earlier if sensitivity requires
};

const csrfCookie: CookieConfig = {
  name: "csrf-token",
  value: csrfTokenPair.cookieValue,
  httpOnly: false,         // ⚠️ Must be readable by client JS to attach as header
  secure: true,
  sameSite: "strict",
  path: "/",
  maxAge: 60 * 60 * 8,
};
```

### SameSite Attribute Decision Tree

```
                    User clicks link to another site
                              │
                              ▼
              ┌───────────────────────────────┐
              │ Is the request same-origin?   │
              └───────────────────────────────┘
                      │               │
                    YES               NO
                      │               │
                      ▼               ▼
           Cookie ALWAYS sent    ┌────────────────────────────┐
                                 │ SameSite value?             │
                                 └────────────────────────────┘
                                         │    │       │
                                     Strict  Lax     None
                                         │    │       │
                                         ▼    │       │
                            Never sent  ▼    │       ▼
                            on any     Sent  │   Sent ALWAYS
                            cross-site │    │   but requires Secure
                             request   │    │
                                 └──────┴────┘
                                  (Lax + GET only via link)
```

| SameSite Value | Cross-Origin GET (link) | Cross-Origin POST (form) | Cross-Origin AJAX | notes |
|---|---|---|---|---|
| `Strict` | ❌ Blocked | ❌ Blocked | ❌ Blocked | Most secure — breaks legitimate navigation |
| `Lax` | ✅ Allowed | ❌ Blocked | ❌ Blocked | Good balance — allows navigation, blocks forms |
| `None` | ✅ Allowed | ✅ Allowed | ✅ Allowed | Requires `Secure`; use only for cross-site APIs |

> 📖 **Docs**: [MDN Set-Cookie / SameSite](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie) · [OWASP SameSite Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SameSite_Cheat_Sheet.html)

## Zod Schema-First — Type Shared Across Client & Server

Define Zod schemas in a shared package. Both the client (forms, API clients) and server (API routes, Server Actions) import the same schema. TypeScript types are inferred from the schema, not duplicated.

```typescript
// packages/shared/schemas/user.ts
import { z } from "zod";

export const userSchema = z.object({
  id: z.string().uuid(),
  email: z.string().email(),
  name: z.string().min(2).max(100),
  role: z.enum(["admin", "editor", "viewer"]),
  avatarUrl: z.string().url().nullable(),
  createdAt: z.string().datetime(),
  updatedAt: z.string().datetime(),
});

// Inferred type — used in both client and server code
export type User = z.infer<typeof userSchema>;

// Partial schema for PATCH (updating specific fields)
export const updateUserSchema = userSchema.partial();
export type UpdateUserInput = z.infer<typeof updateUserSchema>;

// Create schema for registration
export const registerSchema = z.object({
  email: z.string().email("Invalid email address"),
  name: z.string().min(2, "Name must be at least 2 characters"),
  password: z
    .string()
    .min(12, "Password must be at least 12 characters")
    .regex(/[A-Z]/, "Password must contain at least one uppercase letter")
    .regex(/[a-z]/, "Password must contain at least one lowercase letter")
    .regex(/[0-9]/, "Password must contain at least one number")
    .regex(/[^A-Za-z0-9]/, "Password must contain at least one special character"),
  confirmPassword: z.string(),
}).refine((data) => data.password === data.confirmPassword, {
  message: "Passwords do not match",
  path: ["confirmPassword"],
});

export type RegisterInput = z.infer<typeof registerSchema>;
```

```typescript
// Client: React Hook Form with zodResolver
import { registerSchema } from "@shared/schemas/user";
import { zodResolver } from "@hookform/resolvers/zod";
import { useForm } from "react-hook-form";
import { z } from "zod";

type RegisterFormData = z.infer<typeof registerSchema>;

function RegisterForm() {
  const { register, handleSubmit, formState: { errors } } = useForm<RegisterFormData>({
    resolver: zodResolver(registerSchema),
    mode: "onBlur",
  });
  // ...
}

// Server: Next.js API route using the same schema
import { registerSchema } from "@shared/schemas/user";

export async function POST(request: Request) {
  const body = await request.json();

  // Same schema, same validation — no duplication
  const result = registerSchema.safeParse(body);
  if (!result.success) {
    return Response.json(
      { error: "Validation failed", details: result.error.flatten() },
      { status: 400 }
    );
  }

  // result.data is typed as RegisterInput — fully validated and sanitized
  const user = await authService.register(result.data);
  return Response.json({ userId: user.id }, { status: 201 });
}
```

> 📖 **Docs**: [Zod Schema Sharing](https://zod.dev/?id=primitives) · [OWASP Input Validation](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html)

## Security Headers — Complete Reference Table

| Header | Value | What It Prevents | Browser Support |
|---|---|---|---|
| `Content-Security-Policy` | `default-src 'self'; script-src 'nonce-...' 'strict-dynamic'` | XSS, code injection, framing | All modern browsers |
| `X-Content-Type-Options` | `nosniff` | MIME sniffing — browser executing content as HTML | All modern browsers |
| `X-Frame-Options` | `DENY` or `SAMEORIGIN` | Clickjacking — embedding your page in an iframe | All modern browsers (deprecated, use CSP `frame-ancestors`) |
| `X-XSS-Protection` | `0` | Legacy XSS filter (deprecated — remove, CSP nonce handles it) | Old Chrome/IE — deprecated |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Leaking sensitive paths in Referer header | All modern browsers |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=()` | Unwanted browser API access (camera, mic, payment) | All modern browsers |
| `Strict-Transport-Security` | `max-age=63072000; includeSubDomains; preload` | Downgrade attacks (HTTP → HTTPS hijacking) | All modern browsers |
| `Cache-Control` | `no-store, no-cache` (for API responses with personal data) | Browser caching sensitive data on shared devices | All modern browsers |

### CSP Directive Quick Reference

```typescript
const cspDirectives = {
  // Default policy — block everything unless explicitly allowed
  "default-src": "'self'",

  // Scripts — nonce-based for inline, hash for critical inline blocks
  "script-src": "'self' 'nonce-abc123' 'strict-dynamic'",

  // Styles — 'unsafe-inline' needed for CSS-in-JS frameworks (emotion, styled-components)
  // Consider moving to CSS files to avoid 'unsafe-inline'
  "style-src": "'self' 'unsafe-inline'",

  // Images — allow data: for inline SVGs, https: for external images
  "img-src": "'self' data: https:",

  // Fonts
  "font-src": "'self'",

  // API calls
  "connect-src": "'self' https://api.yourapp.com",

  // Frames — block all framing (prevents clickjacking)
  "frame-ancestors": "'none'",

  // Restrict <form> action to same origin — prevents redirect-based CSRF
  "form-action": "'self'",

  // Restrict which URLs can be set as <base> href (prevents relative path attacks)
  "base-uri": "'self'",

  // Object/plugin restriction — block all plugins (Flash, Java, etc.)
  "object-src": "'none'",
};
```

> 📖 **Docs**: [MDN CSP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP) · [MDN Security Headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Security)

## OWASP References — When to Cite Each Cheat Sheet

| Attack Vector | OWASP Cheat Sheet | Key Rule |
|---|---|---|
| XSS prevention | [XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) | Context-aware output encoding — never put untrusted data in HTML without sanitization |
| CSRF prevention | [CSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) | Synchronizer token + SameSite cookie + custom header validation |
| Cookie security | [SameSite Cookie](https://cheatsheetseries.owasp.org/cheatsheets/SameSite_Cheat_Sheet.html) | SameSite=Strict for auth cookies, SameSite=Lax for会话 cookies |
| JWT security | [JWT Security](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html) | RS256 vs HS256, short expiry, refresh rotation |
| Input validation | [Input Validation](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html) | Sanitize → Validate → Normalize pipeline |
| Injection prevention | [Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Injection_Prevention_Cheat_Sheet.html) | Parameterized queries, allow-list validation, no string concatenation in SQL/command construction |

## Key Insight

> **The security of your frontend is only as strong as the validation at the data boundary.** A Zod schema on the client is for UX; a Zod schema on the server is for security; CSP headers are for runtime prevention; and OWASP cheat sheets are for ensuring you haven't missed an entire class of attack. Layer all four — no single control is sufficient alone.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Storing tokens in `localStorage` | XSS can read localStorage and exfiltrate all tokens | Use `httpOnly` cookies — client JS cannot read them |
| `SameSite=Lax` on auth cookie | Cross-origin form POST sends the cookie — CSRF possible on top-level navigation | Use `SameSite=Strict` for auth cookies; CSRF token as backup |
| Trusting client-provided data in server mutation | Attacker modifies price, role, permissions in form data before sending | Always validate with Zod in Server Action / API route |
| Not validating external API responses | Third-party API returns unexpected shape — your code breaks or gets injected | Use Zod `schema.parse()` on all external API responses before using data |
| Wildcard CORS (`Access-Control-Allow-Origin: *`) | Any website can call your API on the user's behalf | Whitelist specific origins: `https://app.yourapp.com` only |
| `Access-Control-Allow-Credentials: true` with wildcard origin | Browser ignores wildcard when credentials are allowed | Must specify explicit origin when using credentials |
| No HSTS preload | First HTTP visit to your domain can be intercepted before HSTS loads | Add `includeSubDomains; preload` and submit to hstspreload.org |
| Using MD5/SHA1 for token generation | These are broken — trivial to find collisions | Use `crypto.randomBytes(32)` — cryptographically secure RNG |
| Not rotating tokens on logout | Old tokens remain valid after logout — session hijack possible | Invalidate session/token in DB on logout, rotate CSRF on login |