# Angular Security — DomSanitizer, HTTP Interceptors & CSRF Protection

## What It Does

Angular's DomSanitizer sanitizes values that would otherwise be dangerous to bind in templates — bypassing security contexts like `innerHTML`, `style`, `href`, `src`, and `action`. HTTP Interceptors attach CSRF tokens and auth headers to every request automatically. Route Guards enforce authorization before activating routes.

## Why It Matters

```mermaid
flowchart TD
    A["User posts rich text content<br/>with embedded HTML"] --> B["Angular template uses<br/>[innerHTML]="userContent"]
    B --> C{"Trust level?"}
    C -->|NONE| D["DomSanitizer.sanitize()<br/>strips dangerous parts"]
    C -->|HTML| E["browser executes<br/>injected scripts"]
    C -->|RESOURCE_URL| F["URL used in style/src<br/>— SSRF possible"]

    D --> G["Safe HTML rendered<br/>in template"]

    E --> H["Stored XSS fires on<br/>every page view"]

    style D fill:#ccffcc
    style H fill:#ffcccc
```

## DomSanitizer — Safe HTML Binding

Angular's DomSanitizer provides methods to tell Angular you trust a value in a specific security context. Use the right method for the right context — using the wrong one opens XSS holes.

```typescript
// app.component.ts
import { Component } from "@angular/core";
import { DomSanitizer, SafeHtml, SafeStyle, SafeUrl } from "@angular/platform-browser";

@Component({
  selector: "app-user-profile",
  template: `
    <!-- Safe: bypassSecurityTrustHtml for rich text content -->
    <div [innerHTML]="sanitizedBio"></div>

    <!-- Safe: bypassSecurityTrustStyle for dynamic CSS values -->
    <div [style]="sanitizedTheme">User Theme</div>

    <!-- Safe: bypassSecurityTrustUrl for URLs you control -->
    <a [href]="sanitizedUrl" target="_blank">External Link</a>

    <!-- Safe: bypassSecurityTrustResourceUrl for iframes/scripts -->
    <iframe [srcdoc]="sanitizedDoc"></iframe>
  `,
})
export class UserProfileComponent {
  sanitizedBio: SafeHtml = "";
  sanitizedTheme: SafeStyle = "";
  sanitizedUrl: SafeUrl = "";
  sanitizedDoc: SafeHtml = "";

  constructor(private sanitizer: DomSanitizer) {}

  // NEVER bind raw html to [innerHTML] — always sanitize first
  sanitizeUserBio(rawHtml: string): void {
    // sanitize() removes script tags, event handlers, javascript: URLs
    // but leaves safe tags like <b>, <i>, <p>, <img>
    this.sanitizedBio = this.sanitizer.bypassSecurityTrustHtml(
      this.sanitizer.sanitize(1 /* SECURITY_CONTEXT.HTML */) ?? ""
    );
  }

  sanitizeUserTheme(cssValue: string): SafeStyle {
    // Only trust CSS values from your own allow-list
    return this.sanitizer.bypassSecurityTrustStyle(cssValue);
  }

  sanitizeExternalUrl(url: string): SafeUrl {
    // Only allow https URLs from allowed domains
    const allowedDomains = ["trusted-partner.com", "api.yourapp.com"];
    const urlObj = new URL(url);
    if (allowedDomains.some((d) => urlObj.hostname.endsWith(d))) {
      return this.sanitizer.bypassSecurityTrustUrl(url);
    }
    // Untrusted URL — return safe fallback
    return this.sanitizer.bypassSecurityTrustUrl("about:blank");
  }

  // NEVER store the result of bypassSecurityTrustHtml without also
  // sanitizing with sanitize() — trust bypass alone is not enough
  sanitizeDocContent(html: string): SafeHtml {
    // Step 1: sanitize to remove dangerous parts
    const cleaned = this.sanitizer.sanitize(1, html) ?? "";
    // Step 2: explicitly trust the cleaned HTML
    return this.sanitizer.bypassSecurityTrustHtml(cleaned);
  }
}
```

> 📖 **Docs**: [Angular DomSanitizer](https://angular.dev/api/platform-browser/DomSanitizer) · [Angular Security Contexts](https://angular.io/guide/security#sanitization-and-security-contexts)

## DomSanitizer Pipe — Reusable Sanitization

```typescript
// pipes/safe-html.pipe.ts
import { Pipe, PipeTransform } from "@angular/core";
import { DomSanitizer, SafeHtml } from "@angular/platform-browser";

@Pipe({
  name: "safeHtml",
  // Pure pipe — only recomputes when input changes
  pure: true,
})
export class SafeHtmlPipe implements PipeTransform {
  constructor(private sanitizer: DomSanitizer) {}

  transform(value: string | null | undefined): SafeHtml {
    if (!value) return "";

    // Always sanitize first, then explicitly trust the result
    const sanitized = this.sanitizer.sanitize(1, value) ?? "";
    return this.sanitizer.bypassSecurityTrustHtml(sanitized);
  }
}

// Usage in template:
// <div [innerHTML]="user.bio | safeHtml"></div>
```

## HTTP Interceptor — Auth + CSRF Token Injection

```typescript
// interceptors/auth.interceptor.ts
import { HttpInterceptorFn, HttpErrorResponse } from "@angular/common/http";
import { inject } from "@angular/core";
import { catchError, throwError } from "rxjs";
import { AuthService } from "@services/auth.service";

/**
 * Attaches auth token and CSRF token to all outbound requests.
 * Runs on every HTTP call — no need to manually add headers per call.
 */
export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const authService = inject(AuthService);
  const token = authService.getAccessToken();
  const csrfToken = this.getCsrfToken();

  // Clone request and add common headers
  let authReq = req.clone({
    setHeaders: {
      // Attach Bearer token if available
      ...(token ? { Authorization: `Bearer ${token}` } : {}),
      // Attach CSRF token as custom header
      ...(csrfToken ? { "X-CSRF-Token": csrfToken } : {}),
      // Standard header that browsers set automatically for same-origin requests
      // Used as an additional CSRF check (Same-Origin Policy blocks cross-origin scripts)
      "X-Requested-With": "XMLHttpRequest",
    },
    // Send credentials (cookies) on cross-origin requests when needed
    withCredentials: true,
  });

  return next(authReq).pipe(
    catchError((error: HttpErrorResponse) => {
      if (error.status === 401) {
        // Token expired — attempt refresh
        return authService.refreshToken().pipe(
          // Retry original request with new token
          switchMap(() => next(authReq))
        );
      }
      if (error.status === 403) {
        // CSRF validation failed — logout and redirect to login
        authService.logout();
        window.location.href = "/login?csrf=failed";
      }
      return throwError(() => error);
    })
  );
};

export const provideAuthInterceptor = () => ({
  provide: HTTP_INTERCEPTORS,
  useClass: AuthInterceptor,
  multi: true,
});
```

```typescript
// interceptors/csrf.interceptor.ts
import { HttpInterceptorFn } from "@angular/common/http";

/**
 * Dedicated CSRF interceptor — generates and attaches CSRF token.
 * Provide this alongside authInterceptor.
 */
export const csrfInterceptor: HttpInterceptorFn = (req, next) => {
  // Only attach CSRF token on state-changing methods
  const mutatingMethods = ["POST", "PUT", "PATCH", "DELETE"];
  if (!mutatingMethods.includes(req.method)) {
    return next(req);
  }

  // Read CSRF token from cookie — document.cookie in browser context
  const token = getCsrfTokenFromCookie();
  if (!token) {
    return next(req);
  }

  const csrfReq = req.clone({
    setHeaders: {
      "X-CSRF-Token": token,
    },
  });

  return next(csrfReq);
};

function getCsrfTokenFromCookie(): string | null {
  if (typeof document === "undefined") return null;
  const match = document.cookie.match(/csrf-token=([^;]+)/);
  return match ? match[1] : null;
}
```

> 📖 **Docs**: [Angular HTTP Interceptors](https://angular.io/guide/http-interceptors) · [MDN SameSite Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies)

## Angular Built-in CSRF Support

Angular's `HttpClient` has built-in CSRF protection via `withXsrfConfiguration()` — but it requires the server to set a specific cookie name.

```typescript
// app.config.ts
import { ApplicationConfig, provideHttpClient, withInterceptors } from "@angular/core";
import { provideHttpClient, withXsrfCookies, withXsrfConfiguration } from "@angular/common/http";

export const appConfig: ApplicationConfig = {
  providers: [
    provideHttpClient(
      // Angular will look for this cookie and send it as a header automatically
      withXsrfConfiguration({
        cookieName: "csrf-token",    // Cookie name the server sets
        headerName: "X-CSRF-Token",  // Header name Angular sends
      })
    ),
  ],
};
```

```typescript
// services/csrf.service.ts
import { Injectable } from "@angular/core";
import { HttpClient } from "@angular/common/http";
import { Observable } from "rxjs";

@Injectable({ providedIn: "root" })
export class CsrfService {
  constructor(private http: HttpClient) {}

  /**
   * Fetch a new CSRF token from the server.
   * Call this on app init and after logout/login.
   * The server sets the cookie; Angular reads it automatically for subsequent requests.
   */
  refreshToken(): Observable<{ token: string }> {
    return this.http.get<{ token: string }>("/api/csrf-token");
  }

  getToken(): string | null {
    if (typeof document === "undefined") return null;
    const match = document.cookie.match(/csrf-token=([^;]+)/);
    return match ? match[1] : null;
  }
}
```

## Route Guards — CanActivate, CanLoad

```typescript
// guards/auth.guard.ts
import { inject } from "@angular/core";
import { CanActivateFn, Router } from "@angular/router";
import { AuthService } from "@services/auth.service";
import { PermissionService } from "@services/permission.service";

/**
 * Guard that redirects to login if user is not authenticated.
 * Use on any route that requires an active session.
 */
export const authGuard: CanActivateFn = (route, state) => {
  const authService = inject(AuthService);
  const router = inject(Router);

  if (authService.isAuthenticated()) {
    return true;
  }

  // Store attempted URL so we can redirect back after login
  router.navigate(["/login"], {
    queryParams: { returnUrl: state.url },
  });
  return false;
};

/**
 * Guard that checks specific permissions.
 * Use on routes that require a specific role.
 */
export const permissionGuard(requiredPermission: string): CanActivateFn {
  return (route, state) => {
    const permissionService = inject(PermissionService);
    const router = inject(Router);

    if (permissionService.hasPermission(requiredPermission)) {
      return true;
    }

    // Log security event — unauthorized access attempt
    console.warn(`[SECURITY] User ${authService.getUserId()} denied access to ${state.url}`);
    router.navigate(["/unauthorized"]);
    return false;
  };
}

// Usage in route config:
// { path: 'admin', component: AdminComponent,
//   canActivate: [authGuard, permissionGuard('admin:access')] }
```

```typescript
// app.routes.ts
import { Routes } from "@angular/router";
import { authGuard, permissionGuard } from "@guards/auth.guard";

export const routes: Routes = [
  {
    path: "dashboard",
    loadComponent: () => import("./pages/dashboard/dashboard.component"),
    canActivate: [authGuard],
  },
  {
    path: "admin",
    loadComponent: () => import("./pages/admin/admin.component"),
    canActivate: [authGuard, permissionGuard("admin:access")],
  },
  {
    path: "settings",
    loadComponent: () => import("./pages/settings/settings.component"),
    // Only editors and admins can access settings
    canActivate: [authGuard, permissionGuard("settings:write")],
  },
  {
    path: "reports",
    loadComponent: () => import("./pages/reports/reports.component"),
    // All authenticated users can view reports
    canActivate: [authGuard],
  },
];
```

## Angular Reactive Forms + Zod Validator

```typescript
// validators/zod.validator.ts
import { AbstractControl, ValidationErrors, ValidatorFn } from "@angular/forms";
import { z } from "zod";

/**
 * Create an Angular ValidatorFn from a Zod schema.
 * Use this to bridge Zod validation into Angular Reactive Forms.
 */
export function zodValidator<T>(schema: z.Schema<T>): ValidatorFn {
  return (control: AbstractControl): ValidationErrors | null => {
    const result = schema.safeParse(control.value);

    if (result.success) {
      return null; // Valid — no errors
    }

    // Convert Zod errors to Angular ValidationErrors
    const errors: ValidationErrors = {};
    result.error.errors.forEach((err) => {
      const path = err.path.join(".") || "value";
      errors[path] = err.message;
    });

    return errors;
  };
}
```

```typescript
// components/invoice-form.component.ts
import { Component } from "@angular/core";
import { FormBuilder, FormGroup, ReactiveFormsModule, Validators } from "@angular/forms";
import { zodValidator } from "@validators/zod.validator";
import { createInvoiceSchema } from "@schemas/invoice";

@Component({
  selector: "app-invoice-form",
  standalone: true,
  imports: [ReactiveFormsModule],
  template: `
    <form [formGroup]="invoiceForm" (ngSubmit)="onSubmit()">
      <div>
        <label>Invoice Number</label>
        <input formControlName="invoiceNumber" placeholder="INV-000001" />
        @if (invoiceForm.get('invoiceNumber')?.errors?.['pattern']) {
          <span class="error">Must be INV-000000 format</span>
        }
      </div>

      <div>
        <label>Due Date</label>
        <input type="date" formControlName="dueDate" />
        @if (invoiceForm.get('dueDate')?.errors?.['futureDate']) {
          <span class="error">Due date must be in the future</span>
        }
      </div>

      <button type="submit" [disabled]="invoiceForm.invalid">Create Invoice</button>
    </form>
  `,
})
export class InvoiceFormComponent {
  invoiceForm: FormGroup;

  constructor(private fb: FormBuilder) {
    this.invoiceForm = this.fb.group({
      invoiceNumber: [
        "",
        [Validators.required, Validators.pattern(/^INV-\d{6}$/)],
      ],
      dueDate: ["", [Validators.required]],
      notes: ["", [Validators.maxLength(1000)]],
    });
  }

  onSubmit(): void {
    if (this.invoiceForm.invalid) return;

    const rawValue = this.invoiceForm.getRawValue();
    const result = createInvoiceSchema.safeParse(rawValue);

    if (!result.success) {
      // Handle Zod errors — set field-level errors
      result.error.errors.forEach((err) => {
        const field = err.path[0] as string;
        this.invoiceForm.get(field)?.setErrors({ zodError: err.message });
      });
      return;
    }

    // Submit valid data to server
    this.submitInvoice(result.data);
  }
}
```

> 📖 **Docs**: [Angular Reactive Forms](https://angular.io/guide/reactive-forms) · [Zod .refine](https://zod.dev/?id=refine)

## Key Insight

> **Angular's sanitization is comprehensive but not telepathic — DomSanitizer removes dangerous constructs from HTML, but if you use `bypassSecurityTrustHtml` on untrusted input without a prior `sanitize()` call, you've opened an XSS hole that Angular can't close.**

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| `bypassSecurityTrustHtml` without prior `sanitize()` | Trust bypass removes Angular's safety checks | Always: `sanitize()` → `bypassSecurityTrustHtml()` |
| Using `[innerHTML]` with raw user input | No sanitization — user HTML executes as-is | Use pipe or service: `[innerHTML]="user.html \| safeHtml"` |
| Storing unsanitized HTML in backend | External API returns malicious HTML → stored in DB → XSS on render | Validate + sanitize all external data before storing |
| CSRF token only in Authorization header | Some browsers send Authorization on cross-origin requests | Use `X-CSRF-Token` custom header + SameSite cookie |
| No route guards on sensitive pages | Dashboard/admin pages accessible to unauthenticated users | Add `CanActivate` guard to every sensitive route |
| `withCredentials: false` for APIs requiring cookies | Cookies not sent → session auth fails for cross-origin APIs | Set `withCredentials: true` on HTTP client for cookie auth |
| Using `url` directly in iframe `src` without sanitization | `javascript:` URL in iframe src executes code | Use `DomSanitizer.bypassSecurityTrustResourceUrl()` with validation |