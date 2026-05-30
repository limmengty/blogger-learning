# Security Headers + CSP Nonce in Next.js

## What It Does

Applies browser security headers via `next.config.ts` and injects a per-request cryptographic nonce into inline scripts so the browser blocks any injected scripts that don't match the nonce — even if an attacker successfully injects a `<script>` tag into the page.

## Why It Matters

```
Without Security Headers:
  Reflected XSS → <script>alert(1)</script> in URL → executes in user browser
  Clickjacking  → <iframe src="https://app.com/admin"></iframe> → user clicks blind
  MIME sniff   → uploaded.jpg treated as HTML → executes injected content
            → Attack succeeds silently

With Security Headers:
  Reflected XSS → script tag injected → CSP blocks execution (no nonce match)
  Clickjacking  → X-Frame-Options: DENY → iframe render blocked
  MIME sniff    → X-Content-Type-Options: nosniff → browser trusts Content-Type
            → Attack fails, browser enforces the guard
```

## Security Headers in next.config.ts

Apply a comprehensive set of security headers to all routes, with CSP controlling what resources load and from where.

```typescript
// next.config.ts (Next.js 14+ App Router)
import type { NextConfig } from "next";

const securityHeaders: Array<{
  key: string;
  value: string;
}> = [
  // Prevent browser from sniffing content type — forces Content-Type header
  {
    key: "X-Content-Type-Options",
    value: "nosniff",
  },
  // Prevent page from being embedded in iframes — stops clickjacking
  {
    key: "X-Frame-Options",
    value: "DENY",
  },
  // Control referrer information sent to other origins
  {
    key: "Referrer-Policy",
    value: "strict-origin-when-cross-origin",
  },
  // Control which browser features/apis can be used (camera, mic, etc.)
  {
    key: "Permissions-Policy",
    value: "camera=(), microphone=(), geolocation=(), payment=()",
  },
  // Force HTTPS for 1 year (include subdomains, preload for browsers to hard-cache)
  {
    key: "Strict-Transport-Security",
    value: "max-age=63072000; includeSubDomains; preload",
  },
  // Content Security Policy — controls what scripts, styles, frames load
  {
    key: "Content-Security-Policy",
    // Default: block everything unless explicitly allowed
    // 'unsafe-inline' allows inline scripts (use nonce instead — see CSP Nonce Strategy)
    // 'unsafe-eval' allows eval() — NEVER use in production
    // nonce will be injected per-request in middleware
    value: [
      "default-src 'none'",
      "script-src 'nonce-{NONCE}' 'strict-dynamic'",
      "style-src 'self' 'unsafe-inline'", // 'unsafe-inline' needed for Next.js CSS-in-JS
      "img-src 'self' data: https:",
      "font-src 'self'",
      "connect-src 'self' https://api.yourapp.com",
      "frame-ancestors 'none'",
      "base-uri 'self'",
      "form-action 'self'",
      "frame-src 'none'",
    ]
      .join("; ")
      .replace("{NONCE}", "REPLACE_WITH_NONCE"),
  },
];

const nextConfig: NextConfig = {
  async headers() {
    return [
      {
        // Apply security headers to all routes
        source: "/:path*",
        headers: securityHeaders,
      },
      {
        // Stricter headers for API routes — no framing, no caching of errors
        source: "/api/:path*",
        headers: [
          ...securityHeaders,
          // Prevent browsers from caching API responses — reduces exposure
          { key: "Cache-Control", value: "no-store, no-cache, must-revalidate" },
          // For APIs that return personal data — ensure browser doesn't proxy
          { key: "Pragma", value: "no-cache" },
        ],
      },
    ];
  },
};

export default nextConfig;
```

> 📖 **Docs**: [Next.js Security Headers](https://nextjs.org/docs/app/building-your-application/configuring/content-security-policy) · [MDN CSP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP) · [MDN X-Frame-Options](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/X-Frame-Options)

## CSP Nonce Strategy — Per-Request Injection via Middleware

A CSP nonce is a cryptographically random string generated per request. Inline scripts in your HTML must carry the matching `nonce` attribute for the browser to execute them. An injected `<script>` tag won't have the nonce, so the browser blocks it — even if the attacker controls the page HTML.

The nonce must be generated in middleware (edge runtime) and passed to the page via a cookie so the server-rendered HTML can read it and inject it into script tags.

### Middleware: Generate + Propagate Nonce

```typescript
// middleware.ts (Edge Runtime — runs before every request)
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";
import { randomBytes } from "node:crypto";

export function middleware(request: NextRequest) {
  // Generate a cryptographically strong nonce — 32 bytes, base64-encoded
  // Re-create on every request so stolen nonces are useless
  const nonce = randomBytes(32).toString("base64");

  // CSP Nonce header — the browser validates nonce matches the CSP policy
  // 'Content-Security-Policy-Report-Only' is useful during rollout to collect
  // violations without blocking — switch to 'Content-Security-Policy' once stable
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

  // Propagate nonce to server components via cookie — Next.js reads it on the server
  const response = NextResponse.next();
  response.cookies.set("csp-nonce", nonce, {
    httpOnly: false,  // Must be readable by client JS for React to inject into scripts
    secure: true,
    sameSite: "strict",
    path: "/",
  });

  // Set CSP header on the response — browser validates inline scripts against nonce
  response.headers.set("Content-Security-Policy", cspHeader);

  return response;
}

export const config = {
  // Match all routes — middleware runs on every page, API, and static file
  // Exclude Next.js internals that don't need CSP
  matcher: [
    "/((?!_next/static|_next/image|favicon.ico|api/trpc|.*\\..*$).*)",
  ],
};
```

### Server Component: Read Nonce from Cookie, Pass to React

```typescript
// app/layout.tsx
import { cookies } from "next/headers";

export default function RootLayout({ children }: { children: React.ReactNode }) {
  // Read nonce set by middleware — available in Server Components and Server Actions
  const cookieStore = cookies();
  const nonce = cookieStore.get("csp-nonce")?.value ?? "";

  return (
    <html lang="en">
      {/* Pass nonce to React so it injects nonce="" on all inline script tags */}
      {/* React 18+ uses this to satisfy CSP requirements */}
      <head nonce={nonce} />
      <body>{children}</body>
    </html>
  );
}
```

### Server Action: Validate Nonce Before Execution

```typescript
// app/actions.ts
"use server";

import { cookies } from "next/headers";
import { randomBytes } from "node:crypto";

export async function submitInvoice(formData: FormData) {
  const cookieStore = cookies();
  const nonceFromCookie = cookieStore.get("csp-nonce")?.value ?? "";

  // Regenerate what middleware would have produced for this request
  // In practice, store the nonce in a session or pass via hidden form field
  const expected = randomBytes(32).toString("base64");

  // Reject if nonce doesn't match — prevents server action from being invoked
  // by a forged request that lacks the valid nonce
  if (nonceFromCookie !== expected) {
    throw new Error("Invalid nonce — possible CSRF");
  }

  // Proceed with server action logic...
}
```

> 📖 **Docs**: [Next.js Middleware](https://nextjs.org/docs/app/building-your-application/routing/middleware) · [CSP strict-dynamic](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP) · [OWASP CSP Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html)

## CSP Report-URI — Violation Monitoring

Collect browser reports when CSP blocks a resource. This catches both attacks and legitimate breakage during development.

```typescript
// middleware.ts — add report-uri to CSP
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
  // Send CSP violation reports to your monitoring endpoint
  "report-uri https://yourapp.com/api/csp-report",
  // 'report-to' is the newer Reporting API — use both for browser compatibility
  "report-to csp-endpoint",
].join("; ");

response.headers.set("Reporting-Endpoints", "csp-endpoint=\"https://yourapp.com/api/csp-report\"");
```

### CSP Report Endpoint (Next.js API Route)

```typescript
// app/api/csp-report/route.ts
import { NextRequest, NextResponse } from "next/server";

export async function POST(request: NextRequest) {
  const report = await request.json();

  // Log to your monitoring service (Datadog, Sentry, etc.)
  console.error("[CSP VIOLATION]", JSON.stringify(report, null, 2));

  // Store for security team review
  // In production: send to SIEM, Slack alert, or dashboard
  await fetch("https://your-monitoring.example.com/csp", {
    method: "POST",
    body: JSON.stringify({
      timestamp: new Date().toISOString(),
      violatedDirective: report["csp-report"]?.["violated-directive"],
      blockedURI: report["csp-report"]?.["blocked-uri"],
      originalPolicy: report["csp-report"]?.["original-policy"],
    }),
  }).catch(() => {
    // Non-blocking — don't fail the report collection
  });

  return NextResponse.json({ received: true });
}
```

> 📖 **Docs**: [MDN CSP report-uri](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP) · [MDN Reporting API](https://developer.mozilla.org/en-US/docs/Web/API/Reporting_API)

## Key Insight

> **A CSP without a nonce is a policy you write but can't enforce.** Without nonce-based inline script control, you must use `'unsafe-inline'` which allows any injected script to execute — defeating the purpose of CSP entirely.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| `script-src 'self' 'unsafe-inline'` | 'unsafe-inline' lets injected scripts run — CSP is neutered | Use `'nonce-{value}'` and inject nonce on all inline scripts |
| Setting CSP in `<meta>` tag | Meta tags cannot use nonces — static policy with no per-request rotation | Set CSP via HTTP headers in `next.config.ts` or middleware |
| Missing `frame-ancestors` | Clickjacking possible if your app is embedded in a malicious iframe | Set `frame-ancestors 'none'` to block all framing |
| `default-src '*'` | Wildcard allows resources from any origin — XSS can load attacker scripts | Whitelist specific domains: `default-src 'self' https://trusted-cdn.com` |
| No `report-uri` | CSP violations are invisible — you don't know when attacks are attempted | Add `report-uri` or `report-to` to collect violation reports |
| Using `X-XSS-Protection` | Legacy XSS filter was deprecated (Chrome removed it) — can cause edge cases | Remove it; CSP nonce handles XSS prevention properly |
| No HSTS preload | First HTTP request to your domain can be intercepted before HSTS kicks in | Add `; includeSubDomains; preload` and submit to hstspreload.org |