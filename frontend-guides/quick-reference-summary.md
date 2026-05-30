# Frontend Guides — Index

Production-grade reference documents for expert frontend developers building enterprise applications.

---

## 📁 Categories

### 🔐 Security
`security/`
- [Frontend Security: API Requests & XSS Prevention](./security/frontend-security-api-requests-xss-prevention.md) ← **MAIN INDEX**
- [Security Headers + CSP Nonce (Next.js)](./security/security-headers-csp-nonce-nextjs.md) ✅
- [CSRF Double-Submit Cookie (Next.js)](./security/csrf-double-submit-cookie-nextjs.md) ✅
- [Server Actions + Zod Validation (Next.js)](./security/server-actions-zod-validation-nextjs.md) ✅
- [DOMPurify + React Hooks](./security/dompurify-react-hooks-sanitization.md) ✅
- [Avoid eval / innerHTML — Code Injection Prevention](./security/avoid-eval-innerhtml-code-injection.md) ✅
- [Type-Shared Patterns (CSRF, Cookie, Zod, OWASP)](./security/type-shared-security-patterns-csrf-cookie-zod.md) ✅

### 🔑 Auth
`auth/`
- [Cookie & Token Strategy](./auth/cookie-token-strategy.md) ✅
- [JWT Best Practices (RFC 8725)](./auth/jwt-best-practices.md) ✅
- [OAuth/OIDC Integration](./auth/oauth-oidc-integration.md) ✅

### 📝 Forms
`forms/`
- [Zod + React Hook Form + shadcn/ui](./forms/zod-react-hook-form-schema-validation.md) ✅
- [React Hook Form + Zod + shadcn/ui](./forms/react-hook-form-zod-shadcn.md) ✅

### 📊 State Management
`state-management/`
- [TanStack Query Enterprise Patterns](./state-management/tanstack-query-enterprise-patterns.md) ✅
- [Angular Signals State Patterns](./state-management/angular-signals-state-patterns.md) ✅

### 🏗️ Framework

**Next.js** — `framework/nextjs/`
- [App Router Enterprise Patterns](./framework/nextjs/app-router-enterprise-patterns.md) ✅
- [Middleware Auth & Security](./framework/nextjs/middleware-auth-security.md) ✅

**React** — `framework/react/`
- [Hooks Enterprise Patterns](./framework/react/hooks-enterprise-patterns.md) ✅

**Angular** — `framework/angular/`
- [Angular Security: DomSanitizer, HTTP Interceptors, CSRF, Route Guards](./framework/angular/angular-security-dom-sanitizer-http-interceptors.md) ✅

**Vue** — `framework/vue/`
- [Vue 3 Security: DOMPurify, CSRF, VeeValidate, Navigation Guards](./framework/vue/vue3-security-dompurify-csrf-vee-validate.md) ✅

### 🛡️ Access Control
`access-control/`
- [RBAC — Role-Based Access Control (3-Layer Enforcement)](./access-control/rbac-access-control.md) ✅
- [ABAC — Attribute-Based Access Control](./access-control/abac-attribute-based-access-control.md) ✅
- [ReBAC — Relationship-Based Access Control](./access-control/rebac-relationship-based-access-control.md) ✅
- [OBAC — Object-Based Access Control](./access-control/obac-object-based-access-control.md) ✅
- [PBAC — Policy-Based Access Control (OPA/Casbin/Cedar)](./access-control/pbac-policy-based-access-control.md) ✅
- [Permission Hooks Patterns](./access-control/permission-hooks-patterns.md) ✅

### 📡 Observability
`observability/`
- [CSP Violation Reporting](./observability/csp-violation-reporting.md) ✅
- [Frontend Security Monitoring](./observability/frontend-security-monitoring.md) ✅

---

## 🔗 Official Documentation References

| Technology | Docs |
|---|---|
| Next.js | https://nextjs.org/docs |
| React | https://react.dev |
| Angular | https://angular.dev |
| Vue | https://vuejs.org |
| TypeScript | https://www.typescriptlang.org/docs |
| Zod | https://zod.dev |
| DOMPurify | https://github.com/cure53/DOMPurify |
| React Hook Form | https://react-hook-form.com |
| VeeValidate | https://vee-validate.logaretm.com/v4 |
| TanStack Query | https://tanstack.com/query/latest |
| Auth.js | https://authjs.dev |
| OpenPolicyAgent | https://www.openpolicyagent.org/docs/ |
| Casbin | https://casbin.org/ |
| AWS Cedar | https://docs.aws.amazon.com/verifiedpermissions/ |
| OWASP XSS | https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html |
| OWASP CSRF | https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html |
| OWASP RBAC | https://cheatsheetseries.owasp.org/cheatsheets/Access_Control_Cheat_Sheet.html |
| NIST ABAC | https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-162.pdf |
| RFC 8725 JWT | https://www.rfc-editor.org/rfc/rfc8725 |

---

## 📐 Document Structure Standard

Every document follows this structure:
- **What It Does** — 2–3 sentence summary
- **Why It Matters** — Mermaid diagram showing attack/defense flow
- **Implementation** — Complete runnable TypeScript code blocks
- **Key Insight** — Bold blockquote (one rule to internalize)
- **Anti-Patterns** — 3-column table (Anti-Pattern | Problem | Solution)

## 📏 Quality Rules

- Min 150 lines, max 400 lines per document
- TypeScript by default, all code blocks runnable (no `// ...`)
- Inline docs links on first concept use
- OWASP/NIST cited on all security/access control sections
- Mermaid diagrams for attack/defense flows
- Active voice, no fluff, no motivational padding

---

## 📋 Document Coverage Map

```
Security Headers + CSP Nonce ──────────────► Next.js
CSRF Double-Submit Cookie ─────────────────► Next.js + All Frameworks
Server Actions + Zod Validation ─────────────► Next.js + TypeScript
DOMPurify ──────────────────────────────────► React + Angular + Vue
Avoid eval / innerHTML ──────────────────────► React + All Frameworks
Zod + React Hook Form ──────────────────────► React + TypeScript
Cookie + Token Strategy ─────────────────────► All Frameworks
JWT Best Practices ─────────────────────────► All Frameworks
OAuth/OIDC Integration ──────────────────────► Next.js
Angular DomSanitizer + HTTP Interceptors ────► Angular
Vue DOMPurify + VeeValidate + Nav Guards ────► Vue
TanStack Query Enterprise Patterns ─────────► React
Angular Signals State Patterns ───────────────► Angular
RBAC 3-Layer Enforcement ────────────────────► All Frameworks
ABAC (Attribute-Based) ───────────────────────► All Frameworks
ReBAC (Relationship-Based) ───────────────────► All Frameworks
OBAC (Object-Based / ACL per Instance) ───────► All Frameworks
PBAC (Policy-Based / OPA / Casbin / Cedar) ──► All Frameworks
Permission Hooks ─────────────────────────────► React
CSP Violation Reporting ─────────────────────► All Frameworks
Frontend Security Monitoring ─────────────────► All Frameworks
```

---

## ✅ Document Status

| Document | Status |
|---|---|
| `security/frontend-security-api-requests-xss-prevention.md` | ✅ Main entry point |
| `security/security-headers-csp-nonce-nextjs.md` | ✅ Written |
| `security/csrf-double-submit-cookie-nextjs.md` | ✅ Written |
| `security/server-actions-zod-validation-nextjs.md` | ✅ Written |
| `security/dompurify-react-hooks-sanitization.md` | ✅ Written |
| `security/avoid-eval-innerhtml-code-injection.md` | ✅ Written |
| `security/type-shared-security-patterns-csrf-cookie-zod.md` | ✅ Written |
| `auth/cookie-token-strategy.md` | ✅ Written |
| `auth/jwt-best-practices.md` | ✅ Written |
| `auth/oauth-oidc-integration.md` | ✅ Written |
| `forms/zod-react-hook-form-schema-validation.md` | ✅ Written |
| `forms/react-hook-form-zod-shadcn.md` | ✅ Written |
| `framework/nextjs/app-router-enterprise-patterns.md` | ✅ Written |
| `framework/nextjs/middleware-auth-security.md` | ✅ Written |
| `framework/react/hooks-enterprise-patterns.md` | ✅ Written |
| `framework/angular/angular-security-dom-sanitizer-http-interceptors.md` | ✅ Written |
| `framework/vue/vue3-security-dompurify-csrf-vee-validate.md` | ✅ Written |
| `state-management/tanstack-query-enterprise-patterns.md` | ✅ Written |
| `state-management/angular-signals-state-patterns.md` | ✅ Written |
| `access-control/rbac-access-control.md` | ✅ Written |
| `access-control/abac-attribute-based-access-control.md` | ✅ Written |
| `access-control/rebac-relationship-based-access-control.md` | ✅ Written |
| `access-control/obac-object-based-access-control.md` | ✅ NEW |
| `access-control/pbac-policy-based-access-control.md` | ✅ Written |
| `access-control/permission-hooks-patterns.md` | ✅ Written |
| `observability/csp-violation-reporting.md` | ✅ Written |
| `observability/frontend-security-monitoring.md` | ✅ Written |

**Total: 28 documents**