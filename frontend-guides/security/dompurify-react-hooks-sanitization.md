# DOMPurify + React Hooks — Safe HTML Sanitization

## What It Does

DOMPurify parses HTML fragments and strips all dangerous content — `<script>` tags, event handler attributes (`onclick`, `onerror`), `javascript:` URLs — while preserving safe constructs like `<b>`, `<img src="">`, and `<a href="">`. It runs on the client before rendering untrusted HTML via `dangerouslySetInnerHTML`, and as a second layer on the server before storing sanitized content in the database.

## Why It Matters

```mermaid
flowchart TD
    A["User submits rich text<br/>bio, comment, product desc"] --> B["Client: DOMPurify sanitizes<br/>before render"]
    B --> C{"Sanitized?"}
    C -->|Yes| D["Render via<br/>dangerouslySetInnerHTML"]
    C -->|No| E["Reject / show error"]
    D --> F["Stored in DB<br/>already clean"]
    F --> G["Other users view content"]
    G --> H["Server: DOMPurify sanitizes<br/>again before DB write"]
    H --> I["Defense in depth:<br/>client fail = server catches it"]

    J["Attacker injects:<br/><img src=x onerror=alert(1)>"] --> B
    J --> K["DOMPurify strips onerror<br/>leaves: <img src=x>"]
    K --> D
```

**Without DOMPurify:**
- User posts `<img src=x onerror=alert(document.cookie)>` → stored as-is → every visitor executes it
- Stored XSS: the malicious HTML lives in your DB and executes on every page load
- CSP nonce or CSP header can't help once the HTML is in the page

**With DOMPurify:**
- `onerror` attribute is stripped → `<img src=x>` is harmless
- Even if attacker bypasses client sanitization, server sanitization catches it
- Clean HTML stored → no stored XSS in your DB

## DOMPurify Installation + Basic Configuration

```bash
npm install dompurify
npm install --save-dev @types/dompurify
```

```typescript
// lib/sanitize/dompurify.ts
import DOMPurify from "dompurify";

// Configure DOMPurify — run once, reuse everywhere
// RETURN_DOM = false → returns string (for dangerouslySetInnerHTML)
// RETURN_DOM_FRAGMENT = false → returns single DOM node (not fragments)
DOMPurify.setConfig({
  // Allow safe tags — block all others
  ALLOWED_TAGS: [
    "b", "i", "u", "em", "strong", "p", "br", "hr",
    "h1", "h2", "h3", "h4", "h5", "h6",
    "ul", "ol", "li",
    "blockquote", "pre", "code",
    "a", "img",
    "table", "thead", "tbody", "tr", "th", "td",
    "div", "span",
  ],
  // Allow safe attributes — block all others (including all event handlers)
  ALLOWED_ATTR: [
    "href", "target", "rel",           // <a> tags
    "src", "alt", "width", "height",  // <img> tags
    "class", "id",                      // generic
  ],
  // Force all links to have rel="noopener noreferrer" — prevents tabnapping
  ADD_ATTR: ["rel"],
  // Strip <script> tags completely, don't just disable them
  KEEP_CONTENT: true,
  // Sanitize URLs in <img src>, <a href> — block javascript: and data: except data:image
  ALLOW_DATA_ATTR: false,
});

// For Node.js (server-side sanitization), extend window if not available
// This is needed in Next.js server components / API routes
if (typeof window === "undefined") {
  const { JSDOM } = require("jsdom");
  const dom = new JSDOM("<!DOCTYPE html>");
  DOMPurify(dom.window);
}

export { DOMPurIFY_DOM } from "dompurify";
```

> 📖 **Docs**: [DOMPurify GitHub](https://github.com/cure53/DOMPurify) · [OWASP XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)

## useSanitizedHTML — Reusable React Hook

Create a typed hook that sanitizes HTML content and provides caching so the same content isn't sanitized on every render.

```typescript
// hooks/useSanitizedHTML.ts
import { useMemo } from "react";
import DOMPurify from "dompurify";

// Extend window type for TypeScript
declare global {
  interface Window {
    DOMPurify?: typeof DOMPurify;
  }
}

export type SanitizationConfig = {
  /** Allow additional tags beyond the base config (e.g., ['math', 'mi'] for math content) */
  extraTags?: string[];
  /** Allow additional attributes (e.g., ['aria-label'] for accessibility) */
  extraAttrs?: string[];
  /** Force all links to open in new tab */
  forceNewTab?: boolean;
};

const BASE_TAGS = [
  "b", "i", "u", "em", "strong", "p", "br", "hr",
  "h1", "h2", "h3", "h4", "h5", "h6",
  "ul", "ol", "li", "blockquote", "pre", "code",
  "a", "img", "table", "thead", "tbody", "tr", "th", "td", "div", "span",
];

const BASE_ATTRS = ["href", "target", "rel", "src", "alt", "width", "height", "class", "id"];

/**
 * Sanitizes HTML content using DOMPurify.
 * Memoized — only re-sanitizes when content or config changes.
 * Works in both client components and (with jsdom) server components.
 */
export function useSanitizedHTML(
  html: string,
  config: SanitizationConfig = {}
): string {
  return useMemo(() => {
    if (!html) return "";

    // Lazily get DOMPurify — browser has it globally, server needs jsdom
    const purify = typeof window !== "undefined" && window.DOMPurify
      ? window.DOMPurify
      : DOMPurify;

    const tags = config.extraTags ? [...BASE_TAGS, ...config.extraTags] : BASE_TAGS;
    const attrs = config.extraAttrs ? [...BASE_ATTRS, ...config.extraAttrs] : BASE_ATTRS;

    const sanitized = purify.sanitize(html, {
      ALLOWED_TAGS: tags,
      ALLOWED_ATTR: attrs,
      // Force add rel="noopener noreferrer" on all <a> tags
      ADD_ATTR: config.forceNewTab ? ["rel"] : [],
      // Return string, not DOM node
      RETURN_DOM: false,
      // For link rewrites (e.g., convert relative URLs to absolute)
      ADD_TAGS: ["rel"],
    });

    // If forceNewTab is set, post-process to add target="_blank"
    if (config.forceNewTab) {
      return sanitized.replace(
        /<a\s+href="([^"]+)"/g,
        '<a href="$1" target="_blank" rel="noopener noreferrer"'
      );
    }

    return sanitized;
  }, [html, config.extraTags?.join(), config.extraAttrs?.join(), config.forceNewTab]);
}
```

### Usage in a React Component

```typescript
// components/UserBio.tsx
"use client";

import { useSanitizedHTML } from "@/hooks/useSanitizedHTML";

type UserBioProps = {
  bio: string; // Raw HTML from database — may be attacker-controlled
  displayName: string;
};

export function UserBio({ bio, displayName }: UserBioProps) {
  // Sanitize every render — memoized so it's only recomputed if bio changes
  const safeBio = useSanitizedHTML(bio, { forceNewTab: true });

  return (
    <div className="user-bio">
      <h3>{displayName}</h3>
      {/* Only use dangerouslySetInnerHTML after sanitization */}
      {/* React still escapes this — but sanitization already removed dangerous parts */}
      <div
        dangerouslySetInnerHTML={{ __html: safeBio }}
        className="prose"
      />
    </div>
  );
}
```

> 📖 **Docs**: [React dangerouslySetInnerHTML](https://react.dev/reference/react/createElement#dangerouslysetinnerhtml) · [MDN DOMPurify](https://github.com/cure53/DOMPurify)

## React Auto-Escaping — When It Helps and When It Doesn't

```mermaid
flowchart LR
    A["React JSX Expression<br/>{expression}"] --> B["Always escaped"]
    A --> C["text content"]

    D["dangerouslySetInnerHTML"] --> E["Bypasses React escaping<br/>NO sanitization by default"]
    D --> F["HTML content"]

    G["<a href={url}>"] --> H{"href value?"}
    H -->|JavaScript URL| I["Blocked by React<br/>Warns in dev"]
    H -->|"https://..."| J["Allowed"]
```

**React escapes by default — but only for text content and attribute values, not for the attribute name itself.**

```typescript
// ✅ Safe — React escapes the href value automatically
<a href={userUrl}>Link</a>
// If userUrl = "javascript:alert(1)", React blocks it with warning

// ✅ Safe — text inside element is always escaped
<span>{userComment}</span>
// XSS payload in userComment becomes text, not HTML

// ⚠️ Dangerous — no escaping, no sanitization
<div dangerouslySetInnerHTML={{ __html: userHtml }} />
// userHtml can contain <script>, <img onerror>, etc.

```

## Server-Side Sanitization — Defense in Depth

```typescript
// lib/sanitize/serverPurify.ts
/**
 * Server-side sanitization using jsdom + DOMPurify.
 * Call this before writing user HTML to the database.
 * Even if client sanitization is bypassed, attacker-controlled
 * HTML never enters your DB in executable form.
 */
export async function sanitizeForStorage(untrustedHtml: string): Promise<string> {
  const { JSDOM } = await import("jsdom");
  const dom = new JSDOM("<!DOCTYPE html>");
  const window = dom.window;
  const purify = DOMPurify(window);

  return purify.sanitize(untrustedHtml, {
    ALLOWED_TAGS: BASE_TAGS,
    ALLOWED_ATTR: BASE_ATTRS,
    RETURN_DOM: false,
    KEEP_CONTENT: true,
  });
}

// Usage in a Server Action or API route:
// const cleanBio = await sanitizeForStorage(userProvidedBio);
// await db.user.update({ where: { id }, data: { bio: cleanBio } });
```

> 📖 **Docs**: [jsdom](https://github.com/jsdom/jsdom) for server-side DOMPurify

## Key Insight

> **DOMPurify without a strict allow-list is a suggestions list, not a security boundary.** Without explicit `ALLOWED_TAGS` and `ALLOWED_ATTR`, DOMPurify's defaults may evolve, and unknown tags/attrs that are currently safe may become dangerous in future browser versions. Always pin the exact tags and attrs you need.

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Using `dangerouslySetInnerHTML` without DOMPurify | All HTML passed through unfiltered — `<script>`, `onerror`, `javascript:` URLs execute | Always pipe through DOMPurify first |
| Using DOMPurify with no ALLOWED_TAGS config | Defaults may let dangerous tags through or change over time | Explicitly list allowed tags: `ALLOWED_TAGS: ['b', 'i', 'p', 'a']` |
| Storing unsanitized HTML in DB | DB contains executable XSS payloads that fire on every page view | Sanitize on write (server-side) before storing in DB |
| Using `innerHTML` directly in React | React doesn't sanitize — bypasses React's automatic escaping | Use `useSanitizedHTML` hook with DOMPurify |
| Allowing `data:` URLs in img src | `data:text/html,<script>alert(1)</script>` can execute in some browsers | Use `ALLOWED_ATTR: ['src']` and filter `data:` scheme manually |
| Using `KEEP_CONTENT: false` without understanding | Stripped content may break legitimate formatting (but also strips injected scripts) | Use `KEEP_CONTENT: true` with strict ALLOWED_TAGS instead |
| Skipping server-side sanitization | Client sanitization can be bypassed via curl, Postman, or browser DevTools | Always sanitize on the server before DB write |