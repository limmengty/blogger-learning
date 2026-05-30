# Vue 3 Security — DOMPurify, CSRF & VeeValidate

## What It Does

Vue's `v-html` directive renders raw HTML without sanitization — same risk as React's `dangerouslySetInnerHTML`. This section covers DOMPurify integration for Vue templates, the double-submit cookie CSRF pattern via Axios interceptors, VeeValidate 4 with Zod `toTypedSchema()`, and Vue Router navigation guards for auth enforcement.

## Why It Matters

```mermaid
flowchart TD
    A["Rich text content<br/>user comment"] --> B["v-html directive"]
    B --> C{"DOMPurify sanitized?"}
    C -->|No| D["<script> payload stored"]
    C -->|Yes| E["Safe HTML rendered"]

    D --> F["<img onerror=fetch(...)>"] --> G["Stored XSS fires<br/>on every page load"]

    E --> H["onerror stripped<br/>script never executes"]
    G --> I["Attacker exfiltrates<br/>session cookies, personal data"]

    style C fill:#f0e68c
    style G fill:#ffcccc
    style H fill:#ccffcc
```

## DOMPurify Integration — v-html with Sanitization

```typescript
// composables/useSanitize.ts
import DOMPurify from "dompurify";

/**
 * Vue composable for sanitizing HTML content.
 * Memoized so re-renders don't re-sanitize the same content.
 * Works in both Options API and Composition API components.
 */
export function useSanitize() {
  const config = {
    ALLOWED_TAGS: [
      "b", "i", "u", "em", "strong", "p", "br", "hr",
      "h1", "h2", "h3", "h4", "h5", "h6",
      "ul", "ol", "li", "blockquote", "pre", "code",
      "a", "img", "table", "thead", "tbody", "tr", "th", "td", "div", "span",
    ],
    ALLOWED_ATTR: [
      "href", "target", "rel", "src", "alt", "width", "height",
      "class", "id", "style",
    ],
    ALLOW_DATA_ATTR: false,
  };

  function sanitize(html: string): string {
    if (!html) return "";
    return DOMPurify.sanitize(html, config);
  }

  function sanitizeAndLinkify(html: string): string {
    if (!html) return "";
    // Sanitize first, then add rel and target to links
    const clean = DOMPurify.sanitize(html, config);
    return clean.replace(
      /<a\s+href="([^"]+)"/g,
      '<a href="$1" target="_blank" rel="noopener noreferrer"'
    );
  }

  return {
    sanitize,
    sanitizeAndLinkify,
  };
}
```

### Vue Component with v-html

```vue
<!-- components/UserComment.vue -->
<script setup lang="ts">
import { computed } from "vue";
import { useSanitize } from "@/composables/useSanitize";

const props = defineProps<{
  author: string;
  content: string; // Raw HTML — attacker-controlled until sanitized
  createdAt: string;
}>();

const { sanitizeAndLinkify } = useSanitize();

// Sanitize when component mounts or when content changes
// computed is memoized — only re-runs when content changes
const safeContent = computed(() => sanitizeAndLinkify(props.content));
</script>

<template>
  <article class="comment">
    <header>
      <strong class="author">{{ author }}</strong>
      <time :datetime="createdAt">{{ new Date(createdAt).toLocaleString() }}</time>
    </header>

    <!-- v-html renders raw HTML — only use after DOMPurify sanitization -->
    <!-- React equivalent: dangerouslySetInnerHTML={{ __html: safeContent }} -->
    <div class="content" v-html="safeContent" />

    <!-- NEVER: <div v-html="content" /> — no sanitization -->
  </article>
</template>

<style scoped>
.comment {
  border: 1px solid #e5e7eb;
  padding: 1rem;
  border-radius: 0.5rem;
}

.content :deep(a) {
  color: #2563eb;
}
</style>
```

> 📖 **Docs**: [Vue v-html](https://vuejs.org/api/built-in-directives.html#v-html) · [DOMPurify](https://github.com/cure53/DOMPurify)

## DOMPurify Safe Pipe (Vue 3)

For templates that prefer pipe syntax over composables:

```typescript
// pipes/safeHtml.ts
import type { PipeTransform } from "@angular/core";
import { Pipe } from "@angular/core";
import { DomSanitizer, SafeHtml } from "@angular/platform-browser";

/**
 * Angular pipe version of DOMPurify sanitization.
 * Use: <div [innerHTML]="user.bio | safeHtml"></div>
 */
@Pipe({ name: "safeHtml", pure: true })
export class SafeHtmlPipe implements PipeTransform {
  constructor(private sanitizer: DomSanitizer) {}

  transform(value: string | null | undefined): SafeHtml {
    if (!value) return "";
    const sanitized = this.sanitizer.sanitize(1, value) ?? "";
    return this.sanitizer.bypassSecurityTrustHtml(sanitized);
  }
}
```

```typescript
// For Vue (no built-in pipe system), use a composable or global filter:
import DOMPurify from "dompurify";

// Vue 3 global filter registration
export default {
  install(app: App) {
    app.config.globalProperties.$sanitize = (html: string) => {
      return DOMPurify.sanitize(html, {
        ALLOWED_TAGS: ["b", "i", "em", "strong", "p", "br", "ul", "ol", "li", "a", "img"],
        ALLOWED_ATTR: ["href", "src", "alt", "class"],
      });
    };
  },
};

// Usage in template: <div v-html="$sanitize(user.bio)" />
```

> 📖 **Docs**: [Vue 3 Composables](https://vuejs.org/guide/reusability/composables) · [Vue 3 Plugins](https://vuejs.org/guide/reusability/plugins.html)

## Axios Interceptor — CSRF Token Injection

```typescript
// lib/api/client.ts
import axios from "axios";

/**
 * Axios instance with CSRF token injection and auth headers.
 * All API calls through this client automatically get security headers.
 * Equivalent to React's apiClient interceptors and Angular's HTTP interceptors.
 */
export const apiClient = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  withCredentials: true, // Send cookies (including CSRF cookie) on cross-origin requests
  timeout: 15_000,
});

// Read CSRF token from cookie and attach to every mutating request
apiClient.interceptors.request.use((config) => {
  // Only attach CSRF token on state-changing methods
  const mutatingMethods = ["POST", "PUT", "PATCH", "DELETE"];
  if (mutatingMethods.includes(config.method?.toUpperCase() ?? "")) {
    const csrfToken = getCsrfTokenFromCookie();
    if (csrfToken) {
      config.headers["X-CSRF-Token"] = csrfToken;
    }
    // Standard header — browsers set this automatically for same-origin requests
    // Used as an additional CSRF check
    config.headers["X-Requested-With"] = "XMLHttpRequest";
  }

  return config;
});

// Handle 401 and 403 globally
apiClient.interceptors.response.use(
  (response) => response,
  async (error) => {
    const originalRequest = error.config;

    if (error.response?.status === 401 && !originalRequest._retry) {
      originalRequest._retry = true;

      try {
        // Attempt token refresh
        const { data } = await axios.post(
          "/api/auth/refresh",
          {},
          { withCredentials: true }
        );
        // Update stored token
        useAuthStore().setAccessToken(data.accessToken);
        // Retry original request with new token
        originalRequest.headers.Authorization = `Bearer ${data.accessToken}`;
        return apiClient(originalRequest);
      } catch {
        // Refresh failed — redirect to login
        useAuthStore().logout();
        window.location.href = "/login";
      }
    }

    if (error.response?.status === 403) {
      // CSRF validation failed
      console.error("[CSRF] Token validation failed");
      useAuthStore().logout();
      window.location.href = "/login?error=csrf";
    }

    return Promise.reject(error);
  }
);

function getCsrfTokenFromCookie(): string | null {
  if (typeof document === "undefined") return null;
  const match = document.cookie.match(/csrf-token=([^;]+)/);
  return match ? match[1] : null;
}
```

> 📖 **Docs**: [Axios Interceptors](https://axios-http.com/docs/interceptors) · [MDN Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)

## VeeValidate 4 + Zod toTypedSchema

```typescript
// composables/useInvoiceForm.ts
import { useForm, zodResolver } from "@vee-validate/zod";
import { toTypedSchema } from "@vee-validate/zod";
import { computed } from "vue";
import { createInvoiceSchema, type CreateInvoiceInput } from "@/schemas/invoice";

export function useInvoiceForm(onSubmit: (values: CreateInvoiceInput) => Promise<void>) {
  const {
    handleSubmit,
    register,
    setFieldError,
    errors,
    isSubmitting,
    values,
  } = useForm<CreateInvoiceInput>({
    validationSchema: zodResolver(toTypedSchema(createInvoiceSchema)),
    // Validate on blur — less jarring than onChange
    validateOnInput: false,
    validateOnBlur: true,
    // Validate all fields on submit — catch everything at once
    validateOnModelUpdate: false,
    initialValues: {
      invoiceNumber: "",
      items: [{ id: crypto.randomUUID(), description: "", quantity: 1, unitPrice: 0 }],
      dueDate: new Date(Date.now() + 30 * 24 * 60 * 60 * 1000).toISOString().split("T")[0],
      notes: "",
    },
  });

  /**
   * handleSubmit wraps the native form submit.
   * On valid submission, values are typed as CreateInvoiceInput.
   * On invalid, errors are available in the template via `errors`.
   */
  const onValidSubmit = handleSubmit(async (values) => {
    // Validate with Zod again on server-side before processing
    const result = createInvoiceSchema.safeParse(values);
    if (!result.success) {
      // Hydrate server errors back into VeeValidate fields
      result.error.errors.forEach((err) => {
        const path = err.path.join(".");
        setFieldError(path, err.message);
      });
      return;
    }
    await onSubmit(result.data);
  });

  return {
    register,
    handleSubmit: onValidSubmit,
    errors,
    isSubmitting,
    values,
  };
}
```

### Vue Component with VeeValidate

```vue
<!-- components/InvoiceForm.vue -->
<script setup lang="ts">
import { useInvoiceForm } from "@/composables/useInvoiceForm";

const { register, handleSubmit, errors, isSubmitting, values } = useInvoiceForm(
  async (data) => {
    const response = await apiClient.post("/api/invoices", data);
    if (response.status === 201) {
      window.location.href = `/invoices/${response.data.id}`;
    }
  }
);
</script>

<template>
  <form @submit="handleSubmit" novalidate>
    <!-- Invoice Number -->
    <div class="field">
      <label for="invoiceNumber">Invoice Number</label>
      <input
        id="invoiceNumber"
        type="text"
        v-bind="register('invoiceNumber')"
        placeholder="INV-000001"
      />
      <span v-if="errors.invoiceNumber" class="error">{{ errors.invoiceNumber }}</span>
    </div>

    <!-- Due Date -->
    <div class="field">
      <label for="dueDate">Due Date</label>
      <input
        id="dueDate"
        type="date"
        v-bind="register('dueDate')"
      />
      <span v-if="errors.dueDate" class="error">{{ errors.dueDate }}</span>
    </div>

    <!-- Line Items -->
    <fieldset>
      <legend>Line Items</legend>
      <div v-for="(item, index) in values.items" :key="item.id">
        <input v-bind="register(`items.${index}.description`)" placeholder="Description" />
        <span v-if="errors.items?.[index]?.description" class="error">
          {{ errors.items[index].description }}
        </span>
      </div>
    </fieldset>

    <!-- Notes -->
    <div class="field">
      <label for="notes">Notes</label>
      <textarea
        id="notes"
        rows="3"
        v-bind="register('notes')"
      />
      <span v-if="errors.notes" class="error">{{ errors.notes }}</span>
    </div>

    <button type="submit" :disabled="isSubmitting">
      {{ isSubmitting ? "Creating..." : "Create Invoice" }}
    </button>
  </form>
</template>
```

> 📖 **Docs**: [VeeValidate toTypedSchema](https://vee-validate.logaretm.com/v4/guide/composition-api/typed-schema/) · [VeeValidate Zod Resolver](https://vee-validate.logaretm.com/v4/guide/composition-api/validation/#using-zod-resolver)

## Vue Router Navigation Guards — Auth + Role Checks

```typescript
// router/index.ts
import { createRouter, createWebHistory, type NavigationGuardNext, type RouteLocationNormalized } from "vue-router";
import { useAuthStore } from "@/stores/auth";
import { usePermissionStore } from "@/stores/permission";

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes: [
    { path: "/", redirect: "/dashboard" },
    {
      path: "/login",
      name: "login",
      component: () => import("@/pages/LoginPage.vue"),
      meta: { public: true },
    },
    {
      path: "/dashboard",
      name: "dashboard",
      component: () => import("@/pages/DashboardPage.vue"),
      meta: { requiresAuth: true },
    },
    {
      path: "/admin",
      name: "admin",
      component: () => import("@/pages/AdminPage.vue"),
      meta: { requiresAuth: true, requiredPermission: "admin:access" },
    },
    {
      path: "/reports",
      name: "reports",
      component: () => import("@/pages/ReportsPage.vue"),
      meta: { requiresAuth: true, requiredPermission: "reports:read" },
    },
  ],
});

/**
 * Global beforeEach guard — runs before every navigation.
 * Checks authentication and permissions for all protected routes.
 * Equivalent to Next.js middleware + Angular CanActivate guards.
 */
router.beforeEach(
  async (
    to: RouteLocationNormalized,
    from: RouteLocationNormalized,
    next: NavigationGuardNext
  ) => {
    const authStore = useAuthStore();
    const permissionStore = usePermissionStore();

    // Public routes — allow without auth check
    if (to.meta.public) {
      next();
      return;
    }

    // Check authentication
    if (to.meta.requiresAuth && !authStore.isAuthenticated) {
      next({ name: "login", query: { returnUrl: to.fullPath } });
      return;
    }

    // Check permission if route requires one
    const requiredPermission = to.meta.requiredPermission as string | undefined;
    if (requiredPermission && !permissionStore.has(requiredPermission)) {
      // Log unauthorized access attempt
      console.warn(
        `[SECURITY] User ${authStore.user?.id} denied: ${to.fullPath} requires ${requiredPermission}`
      );
      next({ name: "unauthorized" });
      return;
    }

    next();
  }
);

export default router;
```

```typescript
// stores/permission.ts (Pinia)
import { defineStore } from "pinia";

export const usePermissionStore = defineStore("permission", {
  state: () => ({
    permissions: [] as string[],
  }),

  actions: {
    has(permission: string): boolean {
      // Check exact permission or wildcard patterns
      // e.g., "admin:users:write" grants access to "admin:users:read", "admin:users:delete"
      return (
        this.permissions.includes(permission) ||
        this.permissions.some(
          (p) =>
            p === "*" ||
            p === permission.split(":")[0] + ":*" ||
            p.endsWith("*") && permission.startsWith(p.slice(0, -1))
        )
      );
    },

    setPermissions(permissions: string[]) {
      this.permissions = permissions;
    },

    clearPermissions() {
      this.permissions = [];
    },
  },
});
```

> 📖 **Docs**: [Vue Router Navigation Guards](https://router.vuejs.org/guide/advanced/navigation-guards) · [Pinia](https://pinia.vuejs.org/core-concepts/stores.html)

## Key Insight

> **Vue's reactivity system doesn't protect you from XSS — `v-html` bypasses Vue's template escaping just like `dangerouslySetInnerHTML` in React. Every `v-html` is a potential injection point that requires DOMPurify sanitization before use, no matter how trusted the source appears.**

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| `v-html` with unsanitized user content | XSS payload in `v-html` executes immediately | Always: `v-html="$sanitize(content)"` with DOMPurify |
| Storing raw HTML in Pinia state | State contains executable XSS that re-renders across components | Sanitize on write, store clean HTML in state |
| CSRF token only in cookies | Token automatically sent on cross-origin POST — attacker can exploit | Add `X-CSRF-Token` header via Axios interceptor |
| Missing `beforeEach` guard on router | Protected routes accessible via direct URL without auth | Add global `beforeEach` guard, mark public routes with `meta.public` |
| Using `eval()` in composable | Any attacker-controlled config that flows through eval executes | Replace with lookup table or message-passing pattern |
| Not validating API responses | External API may return unexpected shapes with dangerous fields | Use Zod to parse + strip API responses |
| Forgetting `withCredentials: true` on Axios | Cookies not sent on CORS requests — auth fails silently | Set `withCredentials: true` in Axios config |
| `localStorage` for sensitive data | XSS can read localStorage and exfiltrate tokens | Use `httpOnly` cookies for tokens, in-memory for access token |