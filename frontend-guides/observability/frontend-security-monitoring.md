# Frontend Security Monitoring — Runtime Attack Detection

## What It Does

Frontend security monitoring captures runtime security events — CSP violations, authentication anomalies, suspicious API calls, and unexpected error patterns — and sends them to a centralized security data pipeline (SIEM). This gives security teams visibility into attack attempts that target the browser, not just the server, and enables real-time alerting on patterns that indicate active exploitation.

## Why It Matters

```mermaid
flowchart TD
    A["XSS Payload injected"] --> B["CSP blocks script execution"]
    B --> C["CSP violation report<br/>sent to /api/csp-report"]
    C --> D["Security monitor logs<br/>+ classifies attack"]
    D --> E{"Is this attack?"}
    E -->|Misconfiguration| F["Fix CSP config"]
    E -->|Attack| G["Alert security team<br/>block IP, rotate tokens"]
    G --> H["Incident response<br/>begins"]

    A2["Brute force login"] --> B2["Rate limit triggered"]
    B2 --> C2["Auth anomaly logged"]
    C2 --> D2["Risk score computed"]
    D2 --> E2{"Score > threshold?"}
    E2 -->|Low| F2["Monitor"]
    E2 -->|High| G2["Block IP<br/>notify security"]

    style G fill:#ff9999
    style G2 fill:#ff9999
```

**Without frontend security monitoring:**
- CSP violations are invisible — you never know your CSP blocked an attack
- XSS payloads in client-side logs never reach security team
- Auth anomalies on the client side (multiple failed logins) are lost
- Security team only sees server-side events — blind to client-side attacks

**With monitoring:**
- Every CSP violation logged with full context → catch XSS attacks
- Auth failures tracked client-side → detect credential stuffing
- API error rate anomalies detected → catch business logic attacks
- Security events correlated across client + server → full attack chain visibility

## Security Event Types

```typescript
// lib/security/events.ts
/**
 * Frontend security events — captured and sent to SIEM.
 * Each event has a severity, category, and structured payload.
 */
export type SecurityEventType =
  | "CSP_VIOLATION"
  | "AUTH_FAILURE"
  | "AUTH_ANOMALY"
  | "RATE_LIMIT_HIT"
  | "XSS_ATTEMPT"
  | "CSRF_FAILURE"
  | "TOKEN_EXPIRED"
  | "SUSPICIOUS_API_CALL"
  | "PERMISSION_DENIED";

export interface SecurityEvent {
  type: SecurityEventType;
  severity: "low" | "medium" | "high" | "critical";
  timestamp: string;            // ISO 8601
  userId?: string;             // If authenticated
  sessionId?: string;          // Browser session
  ip?: string;                 // Client IP (from header or proxy)
  url: string;                  // Page where event occurred
  userAgent: string;
  payload: Record<string, unknown>; // Event-specific data
}

/**
 * Severity classification based on event type and frequency.
 */
export function classifySeverity(
  type: SecurityEventType,
  payload: Record<string, unknown>
): "low" | "medium" | "high" | "critical" {
  switch (type) {
    case "CSP_VIOLATION": {
      // CSP violation with script sample = likely XSS
      if (payload["script-sample"]) return "high";
      return "medium";
    }
    case "AUTH_FAILURE":
      // Multiple failures = likely brute force
      if ((payload["failure-count"] as number) > 3) return "high";
      return "medium";
    case "AUTH_ANOMALY":
      // Impossible travel, unusual IP = critical
      return "critical";
    case "RATE_LIMIT_HIT":
      return "medium";
    case "XSS_ATTEMPT":
      return "high";
    case "CSRF_FAILURE":
      return "high";
    default:
      return "low";
  }
}
```

> 📖 **Docs**: [OWASP AppSensor](https://owasp.org/www-project-appsensor/) · [MDN Reporting API](https://developer.mozilla.org/en-US/docs/Web/API/Reporting_API)

## Security Monitor — Core Implementation

```typescript
// lib/security/monitor.ts
/**
 * Frontend security monitor — singleton that captures and reports
 * security events to your SIEM.
 *
 * Events are buffered and sent in batches to reduce network overhead.
 */
import { browser } from "@tauri-apps/api/http";

class SecurityMonitor {
  private events: SecurityEvent[] = [];
  private flushInterval = 5_000; // Flush every 5 seconds
  private maxBufferSize = 50;   // Or every 50 events
  private endpoint = "/api/security/events";
  private isProduction = process.env.NODE_ENV === "production";

  constructor() {
    if (typeof window === "undefined") return; // SSR guard

    // Set up automatic flush on interval
    setInterval(() => this.flush(), this.flushInterval);

    // Flush before page unload — capture as many events as possible
    window.addEventListener("beforeunload", () => this.flush());
  }

  /**
   * Capture a security event.
   * Called from throughout the app — CSP violation handler, auth service, etc.
   */
  capture(event: Omit<SecurityEvent, "timestamp">) {
    if (!this.isProduction && event.type !== "CSP_VIOLATION") {
      // In dev, only log CSP violations (don't spam monitoring)
      console.warn("[Security Event]", event.type, event.payload);
      return;
    }

    const fullEvent: SecurityEvent = {
      ...event,
      timestamp: new Date().toISOString(),
      url: typeof window !== "undefined" ? window.location.href : "",
      userAgent: typeof navigator !== "undefined" ? navigator.userAgent : "",
    };

    this.events.push(fullEvent);

    // Immediate send for high-severity events
    if (event.severity === "critical" || event.severity === "high") {
      this.flush();
    }

    // Buffer full — flush immediately
    if (this.events.length >= this.maxBufferSize) {
      this.flush();
    }
  }

  /**
   * Flush buffered events to the server.
   * Batches events to reduce network overhead.
   */
  async flush() {
    if (this.events.length === 0) return;

    const eventsToSend = [...this.events];
    this.events = [];

    try {
      await fetch(this.endpoint, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ events: eventsToSend }),
        // Keep-alive to ensure the request completes on page unload
        keepalive: true,
      });
    } catch (err) {
      // On failure, put events back in buffer (don't lose events)
      this.events.unshift(...eventsToSend);
      console.error("[Security Monitor] Failed to send events:", err);
    }
  }
}

export const securityMonitor = new SecurityMonitor();
```

## CSP Violation Handler

```typescript
// lib/security/csp-handler.ts
/**
 * Register CSP violation reporting via the Reporting API.
 * Works alongside CSP report-uri — catches violations that report-uri might miss.
 *
 * The Reporting API captures violations that the browser generates,
 * even if your server isn't configured to receive report-uri.
 */
export function initCSPReporting() {
  if (typeof window === "undefined") return;

  // Use the Reporting API if available (Chrome 107+, Edge 107+)
  if ("ReportingObserver" in window) {
    const observer = new ReportingObserver(
      (reports) => {
        reports.forEach((report) => {
          if (report.type === "csp-violation") {
            const cspReport = (report as any).body;

            securityMonitor.capture({
              type: "CSP_VIOLATION",
              severity: classifyCSPViolation(cspReport),
              url: window.location.href,
              payload: {
                violatedDirective: cspReport["violated-directive"],
                blockedUri: cspReport["blocked-uri"],
                scriptSample: cspReport["script-sample"],
                originalPolicy: cspReport["original-policy"],
                referrer: cspReport["referrer"],
                statusCode: cspReport["status-code"],
              },
            });
          }
        });
      },
      {
        // Monitor only CSP violations
        types: ["csp-violation"],
        buffered: true,
      }
    );

    observer.observe();
  }

  // Fallback: Listen for csp-violation events via document event
  // (Less reliable — some browsers don't fire this event)
  document.addEventListener("securitypolicyviolation", (event) => {
    securityMonitor.capture({
      type: "CSP_VIOLATION",
      severity: classifyCSPViolation(event as any),
      url: window.location.href,
      payload: {
        violatedDirective: (event as any).violatedDirective,
        blockedUri: (event as any).blockedURI,
        effectiveDirective: (event as any).effectiveDirective,
        disposition: (event as any).disposition,
      },
    });
  });
}

function classifyCSPViolation(report: any): "low" | "medium" | "high" | "critical" {
  const blockedUri = report["blocked-uri"] ?? "";
  const scriptSample = report["script-sample"] ?? "";

  // Inline event handlers — classic XSS
  if (
    scriptSample.includes("onerror") ||
    scriptSample.includes("onload") ||
    scriptSample.includes("onclick")
  ) {
    return "high";
  }

  // Inline script execution blocked
  if (blockedUri === "inline" && scriptSample.length > 0) {
    return "medium";
  }

  // External script from suspicious domain
  if (blockedUri.startsWith("http") && !isTrustedDomain(blockedUri)) {
    return "high";
  }

  // Data URI — potential XSS
  if (blockedUri.startsWith("data:")) {
    return "medium";
  }

  return "low";
}

function isTrustedDomain(uri: string): boolean {
  try {
    const url = new URL(uri);
    const trusted = [
      "yourapp.com",
      "cdn.yourapp.com",
      "fonts.googleapis.com",
      "fonts.gstatic.com",
    ];
    return trusted.some((d) => url.hostname.endsWith(d));
  } catch {
    return false;
  }
}
```

> 📖 **Docs**: [MDN ReportingObserver](https://developer.mozilla.org/en-US/docs/Web/API/ReportingObserver) · [MDN securitypolicyviolation event](https://developer.mozilla.org/en-US/docs/Web/API/Element/securitypolicyviolation_event)

## Auth Failure Tracker

```typescript
// lib/security/auth-tracker.ts
/**
 * Track authentication failures client-side.
 * Sends events when:
 * - Multiple failed login attempts detected (credential stuffing)
 * - Token refresh failures
 * - Impossible travel (login from two distant locations in short time)
 */
import { securityMonitor } from "@/lib/security/monitor";
import { tokenStore } from "@/lib/auth/tokenStore";

interface AuthFailureEvent {
  failureCount: number;
  lastFailureAt: string;
  lastIp?: string;
  lastUserAgent?: string;
}

// Track failures in memory — reset on successful login
let authFailures: AuthFailureEvent = {
  failureCount: 0,
  lastFailureAt: "",
};

export function trackAuthFailure(
  ip?: string,
  userAgent?: string
) {
  authFailures.failureCount++;
  authFailures.lastFailureAt = new Date().toISOString();
  authFailures.lastIp = ip;
  authFailures.lastUserAgent = userAgent;

  if (authFailures.failureCount >= 3) {
    securityMonitor.capture({
      type: "AUTH_FAILURE",
      severity: authFailures.failureCount >= 5 ? "high" : "medium",
      payload: {
        failureCount: authFailures.failureCount,
        lastFailureAt: authFailures.lastFailureAt,
        lastIp: authFailures.lastIp,
        lastUserAgent: authFailures.lastUserAgent,
      },
    });
  }
}

export function trackAuthSuccess() {
  if (authFailures.failureCount > 0) {
    // Log the reset as a medium event — successful login after failures
    securityMonitor.capture({
      type: "AUTH_ANOMALY",
      severity: "low",
      payload: {
        message: "Login successful after auth failures",
        previousFailureCount: authFailures.failureCount,
      },
    });
  }
  authFailures = { failureCount: 0, lastFailureAt: "" };
}

export function trackTokenRefreshFailure() {
  securityMonitor.capture({
    type: "AUTH_FAILURE",
    severity: "high",
    payload: {
      message: "Token refresh failed — user logged out",
      failureCount: 1,
    },
  });
}
```

## API Error Rate Monitor

```typescript
// lib/security/api-monitor.ts
/**
 * Monitor API error patterns — catches business logic attacks.
 * If error rate spikes on a specific endpoint, it might indicate:
 * - Brute force attempt (auth endpoint)
 * - SQL injection (search endpoint)
 * - Business logic abuse (pricing, inventory)
 */
import { securityMonitor } from "@/lib/security/monitor";

// Sliding window: track error counts per endpoint per minute
const errorCounts = new Map<string, { count: number; resetAt: number }>();
const ERROR_THRESHOLD = 10; // Errors per minute before alerting

export function trackApiError(endpoint: string, statusCode: number) {
  const now = Date.now();

  // Get or create counter for this endpoint
  let counter = errorCounts.get(endpoint);
  if (!counter || counter.resetAt < now) {
    counter = { count: 0, resetAt: now + 60_000 }; // 1-minute window
    errorCounts.set(endpoint, counter);
  }

  counter.count++;

  // Only track 4xx and 5xx as errors (not 401/403 which are normal auth events)
  if (statusCode >= 400 && statusCode < 500 && statusCode !== 401 && statusCode !== 403) {
    if (counter.count > ERROR_THRESHOLD) {
      securityMonitor.capture({
        type: "SUSPICIOUS_API_CALL",
        severity: "high",
        payload: {
          endpoint,
          errorCount: counter.count,
          windowMs: 60_000,
          sampleStatusCode: statusCode,
        },
      });
    }
  }
}
```

## Security Events API Endpoint

```typescript
// app/api/security/events/route.ts
import { NextRequest, NextResponse } from "next/server";
import { z } from "zod";

const securityEventSchema = z.object({
  type: z.enum([
    "CSP_VIOLATION", "AUTH_FAILURE", "AUTH_ANOMALY",
    "RATE_LIMIT_HIT", "XSS_ATTEMPT", "CSRF_FAILURE",
    "TOKEN_EXPIRED", "SUSPICIOUS_API_CALL", "PERMISSION_DENIED",
  ]),
  severity: z.enum(["low", "medium", "high", "critical"]),
  timestamp: z.string().datetime(),
  userId: z.string().optional(),
  sessionId: z.string().optional(),
  ip: z.string().optional(),
  url: z.string(),
  userAgent: z.string(),
  payload: z.record(z.unknown()),
});

const eventsSchema = z.object({
  events: z.array(securityEventSchema).min(1).max(100),
});

export async function POST(request: NextRequest) {
  // Validate incoming events — reject malformed payloads
  const body = await request.json();
  const parsed = eventsSchema.safeParse(body);

  if (!parsed.success) {
    return NextResponse.json({ error: "Invalid events" }, { status: 400 });
  }

  // Rate limit by IP — prevent flooding
  const ip = request.headers.get("x-forwarded-for") ?? "unknown";
  const rateLimitKey = `security-events:${ip}`;
  const rateLimit = await getFromRedis(rateLimitKey);

  if (rateLimit && parseInt(rateLimit) > 100) {
    return NextResponse.json({ error: "Rate limited" }, { status: 429 });
  }
  await incrementRedis(rateLimitKey, 60); // Expire in 60 seconds

  // Process each event
  for (const event of parsed.data.events) {
    await processSecurityEvent(event);
  }

  return NextResponse.json({ received: parsed.data.events.length });
}

async function processSecurityEvent(event: z.infer<typeof securityEventSchema>) {
  // Log to your SIEM (Datadog, Splunk, etc.)
  await sendToSIEM(event);

  // Real-time alerting for high/critical events
  if (event.severity === "high" || event.severity === "critical") {
    await sendAlert(event);
  }
}

async function sendToSIEM(event: z.infer<typeof securityEventSchema>) {
  // Datadog
  if (process.env.DATADOG_API_KEY) {
    await fetch("https://http-intake.logs.datadoghq.com/v1/input", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "DD-API-KEY": process.env.DATADOG_API_KEY,
      },
      body: JSON.stringify({
        "@timestamp": event.timestamp,
        service: "frontend-security",
        event_type: event.type,
        severity: event.severity,
        user_id: event.userId,
        url: event.url,
        ip: event.ip,
        payload: event.payload,
      }),
    });
  }

  // Sentry — security events as breadcrumbs
  if (process.env.SENTRY_DSN && event.severity !== "low") {
    const Sentry = await import("@sentry/nextjs");
    Sentry.addBreadcrumb({
      category: "security",
      message: `${event.type} [${event.severity}]`,
      data: event.payload,
      level: event.severity === "critical" ? "error" : "warning",
    });
  }
}

async function sendAlert(event: z.infer<typeof securityEventSchema>) {
  // Slack alert for high/critical events
  if (process.env.SLACK_WEBHOOK_URL) {
    const severityEmoji = event.severity === "critical" ? "🚨" : "⚠️";
    await fetch(process.env.SLACK_WEBHOOK_URL, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        text: `${severityEmoji} Frontend Security Event: ${event.type}`,
        blocks: [
          {
            type: "section",
            text: {
              type: "mrkdwn",
              text: `*${event.severity.toUpperCase()}* — ${event.type}\n` +
                `URL: ${event.url}\n` +
                `User: ${event.userId ?? "anonymous"}\n` +
                `IP: ${event.ip ?? "unknown"}\n` +
                `Timestamp: ${event.timestamp}`,
            },
          },
          {
            type: "section",
            text: {
              type: "mrkdwn",
              text: `\`\`\`${JSON.stringify(event.payload, null, 2)}\`\`\``,
            },
          },
        ],
      }),
    });
  }
}
```

> 📖 **Docs**: [Datadog Log Management](https://docs.datadoghq.com/logs/) · [Sentry Security](https://docs.sentry.io/product/security/)

## Integrated Security Monitoring Setup

```typescript
// app/layout.tsx (or _app.tsx for pages router)
import { initCSPReporting } from "@/lib/security/csp-handler";
import { securityMonitor } from "@/lib/security/monitor";

/**
 * Initialize all frontend security monitoring.
 * Called once on app startup.
 */
export function initSecurityMonitoring() {
  // Set up CSP violation reporting
  initCSPReporting();

  // Set up global error handler for uncaught exceptions
  window.addEventListener("error", (event) => {
    securityMonitor.capture({
      type: "XSS_ATTEMPT",
      severity: "high",
      payload: {
        message: event.message,
        filename: event.filename,
        lineno: event.lineno,
        colno: event.colno,
      },
    });
  });

  // Track unhandled promise rejections
  window.addEventListener("unhandledrejection", (event) => {
    securityMonitor.capture({
      type: "XSS_ATTEMPT",
      severity: "medium",
      payload: {
        message: `Unhandled rejection: ${event.reason}`,
      },
    });
  });

  // Monitor fetch failures globally
  const originalFetch = window.fetch;
  window.fetch = async (...args) => {
    try {
      const response = await originalFetch(...args);

      // Track auth errors
      if (response.status === 401) {
        trackTokenRefreshFailure();
      }

      // Track API error rates
      if (response.status >= 400 && args[0]?.toString().includes("/api/")) {
        trackApiError(args[0] as string, response.status);
      }

      return response;
    } catch (error) {
      securityMonitor.capture({
        type: "SUSPICIOUS_API_CALL",
        severity: "medium",
        payload: {
          url: args[0]?.toString(),
          error: String(error),
        },
      });
      throw error;
    }
  };
}

// Initialize in app entry point
if (typeof window !== "undefined") {
  initSecurityMonitoring();
}
```

## Dashboard — Security Events Overview

```typescript
// app/api/security/dashboard/route.ts
/**
 * Security dashboard API — aggregates events for the security team.
 */
export async function GET(request: NextRequest) {
  const searchParams = request.nextUrl.searchParams;
  const hours = parseInt(searchParams.get("hours") ?? "24", 10);
  const severity = searchParams.get("severity");

  const since = new Date(Date.now() - hours * 60 * 60 * 1000).toISOString();

  // Query your SIEM or database for events
  const events = await querySIEM({
    since,
    severity: severity ?? undefined,
    limit: 100,
  });

  const stats = {
    totalEvents: events.length,
    byType: groupBy(events, "type"),
    bySeverity: groupBy(events, "severity"),
    criticalEvents: events.filter((e) => e.severity === "critical"),
    cspViolations: events.filter((e) => e.type === "CSP_VIOLATION"),
    authFailures: events.filter((e) => e.type === "AUTH_FAILURE"),
    recentAttackPatterns: detectAttackPatterns(events),
  };

  return NextResponse.json(stats);
}

function detectAttackPatterns(events: SecurityEvent[]) {
  const patterns: string[] = [];

  // Multiple auth failures from same IP
  const authByIp = groupBy(events.filter((e) => e.type === "AUTH_FAILURE"), "ip");
  const bruteForce = Object.entries(authByIp).find(([, evts]) => evts.length > 10);
  if (bruteForce) patterns.push(`Brute force from IP ${bruteForce[0]}: ${bruteForce[1].length} attempts`);

  // Multiple XSS attempts
  const xssCount = events.filter((e) => e.type === "CSP_VIOLATION" &&
    (e.payload["script-sample"] as string)?.includes("onerror"));
  if (xssCount.length > 3) {
    patterns.push(`Multiple XSS attempts detected: ${xssCount.length} violations`);
  }

  return patterns;
}
```

## Key Insight

> **Frontend security monitoring fills the gap between your server-side WAF and your browser. Server-side tools can't see CSP violations, client-side XSS attempts that were blocked, or authentication failures that happened entirely in the browser. Without frontend monitoring, your security team is flying blind to the half of the attack surface that lives in the user's browser.**

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Only monitoring server-side events | Client-side attacks (XSS, CSP violations) invisible to security team | Add CSP violation monitoring + client-side auth failure tracking |
| Not using `keepalive: true` on beacon requests | Page unload kills the fetch, events are lost | Always `keepalive: true` on security event beacon calls |
| Sending events one at a time | Network overhead, rate limiting | Buffer events and send in batches (every 5s or 50 events) |
| Not classifying severity | All events treated equally — critical ones buried | Classify at capture: critical events trigger immediate alerts |
| Storing events in localStorage | XSS can read and tamper security logs | Send events to server/Siem immediately — localStorage is attacker-controlled |
| No alerting on high event rates | Spike in CSP violations not noticed until next day | Alert if > 10 high-severity events per minute |
| Not monitoring auth failures client-side | Credential stuffing attacks not visible | Track failed logins client-side, send event on multiple failures |
| Ignoring CSP violations in non-production | Misconfigurations not caught before deployment | Monitor CSP violations in staging with lower threshold |
| Sending full URL with query params | Query params may contain tokens, PII | Strip sensitive query params (token, key, password) before sending |
| No user ID in events | Anonymous events can't be correlated to user sessions | When capturing events, include userId from session if available |