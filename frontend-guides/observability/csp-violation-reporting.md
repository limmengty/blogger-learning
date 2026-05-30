# CSP Violation Reporting — Security Monitoring

## What It Does

Content Security Policy (CSP) violation reports are browser-generated JSON reports sent to your server when the browser blocks a resource that violates your CSP. These reports are your primary signal for detecting both active XSS attacks against your application and CSP misconfiguration breaks during development. Without violation reporting, CSP silently blocks attacks — you never know they happened.

## Why It Matters

```mermaid
flowchart TD
    A["Attacker injects malicious script"] --> B["Browser loads page with CSP header"]
    B --> C["Injected script attempts to execute"]
    C --> D["Browser blocks — no nonce match"]
    D --> E["CSP violation report generated"]
    E --> F["POST to /api/csp-report<br/>with blocked-uri, violated-directive,<br/>original-policy"]
    F --> G["Security team reviews<br/>determine: attack vs misconfig"]
    G --> H{"Is this an attack?"}
    H -->|Misconfiguration| I["Fix CSP config<br/>whitelist the missing resource"]
    H -->|Attack| J["Alert security team<br/>start incident response"]
    J --> K["Block IP, rotate tokens,<br/>investigate breach"]

    style A fill:#ffcccc
    style K fill:#ff9999
    style I fill:#ccffcc
    style J fill:#fff3e0
```

**Without CSP reporting:**
- CSP silently blocks attacks — you have no visibility
- Misconfigurations break production silently — users see broken pages, no alert
- You cannot distinguish "CSP working as designed" from "CSP being bypassed"

**With CSP reporting:**
- Every blocked resource is logged — real-time visibility into attack attempts
- Misconfigurations surface immediately — fix before users are affected
- Reports contain enough context to distinguish attack (injected script) from breakage (missing CDN resource)

## CSP Report Configuration

### next.config.ts — Enable CSP with Report-URI

```typescript
// next.config.ts
const cspDirectives = [
  "default-src 'none'",
  // Nonce is injected by middleware per request
  "script-src 'nonce-{NONCE}' 'strict-dynamic'",
  "style-src 'self' 'unsafe-inline'",
  "img-src 'self' data: https:",
  "font-src 'self'",
  // Your API and trusted CDN only
  "connect-src 'self' https://api.yourapp.com https://cdn.yourapp.com",
  "frame-ancestors 'none'",
  "base-uri 'self'",
  "form-action 'self'",
  // Violation reports sent here
  "report-uri https://yourapp.com/api/csp-report",
].join("; ");

// In middleware, replace {NONCE} with actual per-request nonce
```

### Middleware — Per-Request CSP with Report-URI

```typescript
// middleware.ts
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";
import { randomBytes } from "node:crypto";

export function middleware(request: NextRequest) {
  const nonce = randomBytes(32).toString("base64");

  // Build CSP header with nonce and report-uri
  const cspHeader = [
    "default-src 'none'",
    `script-src 'nonce-${nonce}' 'strict-dynamic'",
    "style-src 'self' 'unsafe-inline'",
    "img-src 'self' data: https:",
    "font-src 'self'",
    "connect-src 'self' https://api.yourapp.com",
    "frame-ancestors 'none'",
    "base-uri 'self'",
    "form-action 'self'",
    // Report violations to your monitoring endpoint
    "report-uri https://yourapp.com/api/csp-report",
  ].join("; ");

  const response = NextResponse.next();
  response.headers.set("Content-Security-Policy", cspHeader);
  response.cookies.set("csp-nonce", nonce, {
    httpOnly: false,
    secure: true,
    sameSite: "strict",
    path: "/",
  });

  return response;
}
```

> 📖 **Docs**: [MDN CSP report-uri](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/report-uri) · [MDN CSP Violation Report](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP# Violation_reports)

## CSP Report Endpoint — Next.js API Route

```typescript
// app/api/csp-report/route.ts
import { NextRequest, NextResponse } from "next/server";
import { z } from "zod";

// Define the shape of a CSP violation report
const cspReportSchema = z.object({
  "csp-report": z.object({
    "blocked-uri": z.string().optional(),
    "violated-directive": z.string().optional(),
    "original-policy": z.string().optional(),
    "disposition": z.enum(["enforce", "report"]).optional(),
    "status-code": z.number().optional(),
    "referrer": z.string().optional(),
    "script-sample": z.string().optional(), // First 40 chars of blocked script
  }),
});

export async function POST(request: NextRequest) {
  // Parse and validate the incoming report
  let report: z.infer<typeof cspReportSchema>;

  try {
    const body = await request.json();
    const parsed = cspReportSchema.safeParse(body);
    if (!parsed.success) {
      // Log malformed reports — might be attack probe
      console.warn("[CSP] Malformed report received:", parsed.error.flatten());
      return NextResponse.json({ received: true }); // Return 200 to stop retries
    }
    report = parsed.data;
  } catch {
    return NextResponse.json({ error: "Invalid JSON" }, { status: 400 });
  }

  const violatedDirective = report["csp-report"]["violated-directive"] ?? "unknown";
  const blockedUri = report["csp-report"]["blocked-uri"] ?? "unknown";
  const scriptSample = report["csp-report"]["script-sample"] ?? "";

  // ── Classify: Attack vs Misconfiguration ──────────────────────────────
  const isAttack = classifyCSPViolation(violatedDirective, blockedUri, scriptSample);

  // ── Log to your monitoring service ────────────────────────────────────
  const logEntry = {
    timestamp: new Date().toISOString(),
    type: isAttack ? "CSP_ATTACK" : "CSP_BREAKAGE",
    violatedDirective,
    blockedUri,
    scriptSample,
    originalPolicy: report["csp-report"]["original-policy"],
    statusCode: report["csp-report"]["status-code"],
    referrer: report["csp-report"]["referrer"],
  };

  // Send to your SIEM / logging service
  await sendToSecurityMonitor(logEntry);

  // Real-time alert for potential attacks (async — don't block response)
  if (isAttack) {
    sendSecurityAlert(logEntry).catch(() => {
      // Non-blocking — don't fail the report collection
    });
  }

  return NextResponse.json({ received: true });
}

/**
 * Classify a CSP violation as either:
 * - Attack: injected script from user-controlled source
 * - Misconfiguration: legitimate resource blocked by overly strict policy
 */
function classifyCSPViolation(
  violatedDirective: string,
  blockedUri: string,
  scriptSample: string
): "attack" | "misconfiguration" {
  // ── Indicators of an XSS Attack ──────────────────────────────────────

  // Script from inline event handler — classic XSS pattern
  if (
    scriptSample.includes("onerror") ||
    scriptSample.includes("onload") ||
    scriptSample.includes("onclick")
  ) {
    return "attack";
  }

  // Script from data: URI — often used in XSS payloads
  if (blockedUri.startsWith("data:")) {
    return "attack";
  }

  // Script from a domain you don't own
  const trustedDomains = ["yourapp.com", "cdn.yourapp.com", "fonts.googleapis.com"];
  const isTrustedDomain = trustedDomains.some((d) => blockedUri.includes(d));
  if (blockedUri.startsWith("http") && !isTrustedDomain && violatedDirective.includes("script-src")) {
    return "attack";
  }

  // Inline script (no src) — blocked if nonce not present
  if (blockedUri === "inline" && scriptSample.length > 0) {
    // Inline script blocked — could be XSS or just missing nonce
    // Check if it looks like a normal app script vs suspicious
    if (scriptSample.includes("fetch(") || scriptSample.includes("eval")) {
      return "attack";
    }
  }

  // ── Indicators of Misconfiguration ───────────────────────────────────

  // Missing CDN or library in allow-list — common during development
  if (blockedUri.includes("unpkg.com") || blockedUri.includes("cdnjs")) {
    return "misconfiguration";
  }

  // Missing font or stylesheet resource
  if (violatedDirective.includes("style-src") || violatedDirective.includes("font-src")) {
    return "misconfiguration";
  }

  // Third-party analytics or tracking script
  if (blockedUri.includes("google-analytics") || blockedUri.includes("segment")) {
    return "misconfiguration";
  }

  // Default: treat as misconfiguration until proven attack
  return "misconfiguration";
}
```

> 📖 **Docs**: [MDN CSP Violation Report Format](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP# Violation_reports) · [Zod safeParse](https://zod.dev/?id=safeparse)

## Security Monitoring Integration

```typescript
// lib/security/sendToMonitor.ts
/**
 * Send CSP violation to your security monitoring service.
 * Supports: Datadog, Splunk, Sentry, custom SIEM.
 */
async function sendToSecurityMonitor(entry: CSPLogEntry): Promise<void> {
  // ── Datadog ──────────────────────────────────────────────────────────
  if (process.env.DATADOG_API_KEY) {
    await fetch("https://http-intake.logs.datadoghq.com/v1/input", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "DD-API-KEY": process.env.DATADOG_API_KEY,
      },
      body: JSON.stringify({
        "@timestamp": entry.timestamp,
        service: "frontend",
        event: entry.type,
        violated_directive: entry.violatedDirective,
        blocked_uri: entry.blockedUri,
        script_sample: entry.scriptSample,
        csp_policy: entry.originalPolicy,
      }),
    });
  }

  // ── Sentry ───────────────────────────────────────────────────────────
  // Sentry can capture CSP violations as security events
  // Use captureMessage with level 'warning' or 'error' for attacks
  if (process.env.SENTRY_DSN) {
    // Import Sentry only if configured — avoid runtime errors
    const Sentry = await import("@sentry/nextjs");
    Sentry.captureMessage(
      `[${entry.type}] ${entry.violatedDirective}: ${entry.blockedUri}`,
      {
        level: entry.type === "CSP_ATTACK" ? "error" : "warning",
        extra: {
          scriptSample: entry.scriptSample,
          referrer: entry.referrer,
          statusCode: entry.statusCode,
        },
      }
    );
  }
}

/**
 * Send real-time alert for potential attacks.
 * Alerts go to Slack, PagerDuty, or email.
 */
async function sendSecurityAlert(entry: CSPLogEntry): Promise<void> {
  // ── Slack Webhook ─────────────────────────────────────────────────────
  if (process.env.SLACK_WEBHOOK_URL) {
    const color = entry.type === "CSP_ATTACK" ? "#ff0000" : "#ffcc00";
    await fetch(process.env.SLACK_WEBHOOK_URL, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        attachments: [
          {
            color,
            title: entry.type === "CSP_ATTACK" ? "🚨 CSP Attack Detected" : "⚠️ CSP Misconfiguration",
            fields: [
              { title: "Violated Directive", value: entry.violatedDirective, short: true },
              { title: "Blocked URI", value: entry.blockedUri, short: true },
              { title: "Script Sample", value: entry.scriptSample || "N/A", short: false },
              { title: "Timestamp", value: entry.timestamp, short: true },
            ],
            footer: "CSP Violation Report",
          },
        ],
      }),
    });
  }
}
```

## CSP Dashboard — Aggregate Reporting

```typescript
// app/api/csp-report/route.ts — Extended with aggregation

/**
 * For high-volume CSP reports, aggregate before sending to monitoring.
 * Count violations per directive per hour, send summary instead of each report.
 */
const violationBuffer = new Map<string, number>(); // key: directive, value: count

export async function POST(request: NextRequest) {
  const body = await request.json();
  const key = body["csp-report"]?.["violated-directive"] ?? "unknown";

  violationBuffer.set(key, (violationBuffer.get(key) ?? 0) + 1);

  // Flush every 100 reports or every minute
  if (violationBuffer.size >= 100) {
    await flushBuffer();
  }

  return NextResponse.json({ received: true });
}

async function flushBuffer() {
  if (violationBuffer.size === 0) return;

  const snapshot = new Map(violationBuffer);
  violationBuffer.clear();

  await sendToSecurityMonitor({
    timestamp: new Date().toISOString(),
    type: "CSP_AGGREGATE",
    aggregate: Object.fromEntries(snapshot),
  });
}
```

## Report-Only Mode — Safely Roll Out CSP

```typescript
// next.config.ts — Use Content-Security-Policy-Report-Only during rollout
// This sends reports WITHOUT blocking anything — safe for testing

const cspReportOnlyHeader = [
  "default-src 'none'",
  "script-src 'nonce-{NONCE}' 'strict-dynamic'",
  "style-src 'self' 'unsafe-inline'",
  "img-src 'self' data: https:",
  "font-src 'self'",
  "connect-src 'self' https://api.yourapp.com",
  "frame-ancestors 'none'",
  "base-uri 'self'",
  "form-action 'self'",
  // Report-Only: log violations but don't block anything
  "report-uri https://yourapp.com/api/csp-report",
].join("; ");

// During initial rollout, use report-only mode:
// response.headers.set("Content-Security-Policy-Report-Only", cspReportOnlyHeader);
// After confirming no breakage, switch to:
// response.headers.set("Content-Security-Policy", cspHeader);
```

## Testing CSP — Verify Reports Are Received

```typescript
// test/csp-violation.spec.ts
/**
 * Playwright test to verify CSP violation reports are sent correctly.
 * Use during CI to catch broken CSP configuration before production.
 */
import { test, expect } from "@playwright/test";

test("CSP blocks inline script and sends violation report", async ({ page }) => {
  // Intercept CSP violation reports
  const cspReports: any[] = [];
  await page.route("**/api/csp-report", async (route) => {
    const report = route.request().postDataJSON();
    cspReports.push(report);
    await route.fulfill({ status: 200, body: '{"received":true}' });
  });

  // Navigate to a page with known CSP
  await page.goto("/dashboard");

  // Inject a script inline — CSP should block it
  await page.evaluate(() => {
    const el = document.createElement("script");
    el.textContent = "console.log('blocked?');";
    document.body.appendChild(el);
  });

  // Verify a CSP violation report was sent
  expect(cspReports.length).toBeGreaterThan(0);
  expect(cspReports[0]["csp-report"]["violated-directive"]).toContain("script-src");
});
```

> 📖 **Docs**: [Playwright CSP Testing](https://playwright.dev/docs/api-testing) · [MDN CSP Testing](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP# Testing_CSP_policies)

## Key Insight

> **A CSP without violation reporting is a smoke detector with no alarm — you know it exists, but you never know when it goes off. Every blocked XSS payload is a real attack that failed because of your CSP. If you're not collecting reports, you have no way to know whether your CSP is blocking attacks, misconfigured, or too permissive to be useful.**

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| No `report-uri` in CSP | Violations are invisible — you never know about attacks or breakage | Always add `report-uri` or `report-to` endpoint to CSP header |
| Returning error status from report endpoint | Browser retries failed reports indefinitely — may DDoS your server | Return `200 OK` from report endpoint, log errors internally |
| Not validating CSP report structure | Attacker floods your report endpoint with garbage — no filtering | Use Zod schema to validate report structure before processing |
| Storing reports in local file only | No aggregation, no alerting, file fills up disk | Send to SIEM/Security monitoring service — Datadog, Splunk, Sentry |
| `Content-Security-Policy-Report-Only` in production | Reports but doesn't block — users are vulnerable during attack | Switch to `Content-Security-Policy` after confirming report-only is clean |
| Ignoring violations from `blocked-uri: inline` | Inline scripts might be legitimate (missing nonce) or actual attacks | Investigate `script-sample` field in inline violations — look for `onerror`, `eval` |
| Rate limiting the report endpoint | Legitimate violations might be throttled during attack | Rate limit on client IP in monitoring layer, not at endpoint |
| Not alerting on high violation rates | Sudden spike indicates attack or broken third-party dependency | Alert if > 10 violations/minute — automatic Slack alert to security team |