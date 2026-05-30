# Angular Signals State Patterns

## What It Does

Angular Signals (v17+) provide a reactive state management primitive built into the framework — `signal()`, `computed()`, and `effect()` — that replace Zone.js-based change detection with fine-grained reactivity. Signals update only the components that read them, eliminating unnecessary re-renders and removing the need for `OnPush` strategy tuning. When combined with `computed()` for derived state and `effect()` for side effects, signals form a complete reactive state system without external libraries.

## Why It Matters

```mermaid
flowchart TD
    A["signal('John')"] --> B["Component reads signal<br/>registers dependency"]
    B --> C["signal.set('Jane')"]
    C --> D["Only components reading<br/>this signal re-render"]
    D --> E["No Zone.js traversal<br/>No full tree diff"]
    E --> F["Precise updates:<br/>targeted, fast, predictable"]

    G["Traditional useState/useBehaviorSubject"] --> H["Any emission → Zone.js check<br/>Parent → child check all ancestors"]
    H --> I["Re-render entire subtree<br/>even if data didn't change"]

    style F fill:#e8f5e9
    style I fill:#fff3e0
```

**Without Signals:**
- `BehaviorSubject` in service → emits → entire component subtree re-renders
- `OnPush` strategy required to avoid over-rendering — easy to misconfigure
- Change detection runs on every async event (XHR, setTimeout, click) — expensive
- Zone.js monkey-patching of all async APIs → overhead on every event

**With Signals:**
- Fine-grained reactivity → only components reading the signal re-render
- No Zone.js needed for signal updates → zone-less ready applications
- `computed()` creates derived values that auto-update → no manual subscriptions
- `effect()` runs side effects when dependencies change → cleanup handled automatically

## Signal Fundamentals — signal(), computed(), effect()

```typescript
// signals/basic-signals.ts
import { signal, computed, effect, Injectable } from "@angular/core";

/**
 * Signal — reactive value container.
 * Creating a signal: signal(initialValue)
 * Reading: signal() (getter)
 * Writing: signal.set(newValue) or signal.update(v => newValue)
 */
export const count = signal(0);

// Reading a signal in template:
// {{ count() }} — calling the signal getter subscribes to changes

// Updating a signal
count.set(5);                      // Direct set
count.update((c) => c + 1);        // Functional update
count.update((c) => c * 2);        // More complex update

/**
 * Computed — derived signal that recalculates when dependencies change.
 * computed() returns a readonly signal.
 * The computation only runs when the computed signal is READ.
 * Results are cached until any dependency changes.
 */
export const doubled = computed(() => count() * 2);
export const message = computed(() => `Count is: ${count()}`);

// Chained computed
const price = signal(100);
const tax = signal(0.08);
const total = computed(() => price() * (1 + tax()));
// total() → 108
// When price or tax changes, total auto-recalculates

/**
 * Effect — side effect that runs when its dependencies change.
 * Use for: localStorage sync, DOM manipulation, logging, non-Angular integrations.
 * Effects run AFTER rendering — don't use for rendering logic.
 */
effect(() => {
  // This effect re-runs whenever count() changes
  console.log("Count changed:", count());

  // Synchronize to localStorage — good pattern for persistence
  localStorage.setItem("count", String(count()));
});

// Effects are automatically disposed when the containing component is destroyed
// No manual unsubscribe needed — unlike RxJS subscriptions

/**
 * Effect cleanup — return a function from effect
 */
effect(() => {
  const interval = setInterval(() => {
    console.log("Interval tick");
  }, 1000);

  // Cleanup function — runs before the effect re-runs or on destroy
  return () => clearInterval(interval);
});
```

> 📖 **Docs**: [Angular Signals](https://angular.dev/guide/signals) · [Angular computed](https://angular.dev/guide/signals#computed) · [Angular effect](https://angular.dev/guide/signals#effects)

## Angular Service — Signal-Based State

```typescript
// services/invoice.state.ts
import { Injectable, signal, computed } from "@angular/core";
import { HttpClient } from "@angular/common/http";

/**
 * Signal-based state service — replaces BehaviorSubject pattern.
 * Exposes signals for state, computed for derived values.
 * Components subscribe by reading signals — no manual subscription management.
 */
@Injectable({ providedIn: "root" })
export class InvoiceStateService {
  // Private signals — only state service can write
  private _invoices = signal<Invoice[]>([]);
  private _loading = signal(false);
  private _error = signal<string | null>(null);
  private _selectedInvoiceId = signal<string | null>(null);

  // Public readonly signals — components can read but not write
  readonly invoices = this._invoices.asReadonly();
  readonly loading = this._loading.asReadonly();
  readonly error = this._error.asReadonly();
  readonly selectedInvoiceId = this._selectedInvoiceId.asReadonly();

  // Computed — derived state that auto-updates
  readonly selectedInvoice = computed(() => {
    const id = this._selectedInvoiceId();
    if (!id) return null;
    return this._invoices().find((inv) => inv.id === id) ?? null;
  });

  readonly invoiceCount = computed(() => this._invoices().length);

  readonly unpaidInvoices = computed(() =>
    this._invoices().filter((inv) => inv.status !== "paid")
  );

  readonly unpaidTotal = computed(() =>
    this.unpaidInvoices().reduce((sum, inv) => sum + inv.totalAmount, 0)
  );

  readonly recentInvoices = computed(() =>
    this._invoices()
      .slice()
      .sort((a, b) => new Date(b.createdAt).getTime() - new Date(a.createdAt).getTime())
      .slice(0, 5)
  );

  constructor(private http: HttpClient) {}

  // ── Actions ─────────────────────────────────────────────────────────────

  async loadInvoices() {
    this._loading.set(true);
    this._error.set(null);

    try {
      const invoices = await this.http
        .get<Invoice[]>("/api/invoices")
        .toPromise();
      this._invoices.set(invoices ?? []);
    } catch (err) {
      this._error.set("Failed to load invoices");
    } finally {
      this._loading.set(false);
    }
  }

  async createInvoice(data: CreateInvoiceInput) {
    this._loading.set(true);
    try {
      const invoice = await this.http
        .post<Invoice>("/api/invoices", data)
        .toPromise();
      // Optimistic update — add to local state immediately
      this._invoices.update((invoices) => [invoice!, ...invoices]);
      return invoice;
    } catch (err) {
      this._error.set("Failed to create invoice");
      throw err;
    } finally {
      this._loading.set(false);
    }
  }

  async deleteInvoice(id: string) {
    // Optimistic delete — remove immediately, restore on error
    const previous = this._invoices();
    this._invoices.update((invoices) => invoices.filter((inv) => inv.id !== id));

    try {
      await this.http.delete(`/api/invoices/${id}`).toPromise();
    } catch (err) {
      // Rollback on error
      this._invoices.set(previous);
      this._error.set("Failed to delete invoice");
    }
  }

  selectInvoice(id: string | null) {
    this._selectedInvoiceId.set(id);
  }

  clearError() {
    this._error.set(null);
  }
}
```

## Component — Consuming Signals

```typescript
// components/invoice-list.component.ts
import { Component, inject } from "@angular/core";
import { CommonModule } from "@angular/common";
import { toSignal } from "@angular/router";
import { InvoiceStateService } from "@/services/invoice.state";
import { InvoiceRowComponent } from "./invoice-row.component";
import { SkeletonComponent } from "@/components/ui/skeleton";

@Component({
  selector: "app-invoice-list",
  standalone: true,
  imports: [CommonModule, InvoiceRowComponent, SkeletonComponent],
  template: `
    <div class="invoice-list">
      <!-- Loading state -->
      @if (invoiceState.loading()) {
        @for (i of [1,2,3]; track i) {
          <Skeleton height="60px" />
        }
      }

      <!-- Error state -->
      @if (invoiceState.error(); as errorMsg) {
        <div class="error-banner">
          <span>{{ errorMsg }}</span>
          <button (click)="invoiceState.loadInvoices()">Retry</button>
        </div>
      }

      <!-- Invoice grid -->
      <div class="invoice-grid">
        @for (invoice of invoiceState.invoices(); track invoice.id) {
          <app-invoice-row
            [invoice]="invoice"
            [selected]="invoice.id === invoiceState.selectedInvoiceId()"
            (select)="invoiceState.selectInvoice(invoice.id)"
            (delete)="invoiceState.deleteInvoice(invoice.id)"
          />
        }
      </div>

      <!-- Empty state -->
      @if (!invoiceState.loading() && invoiceState.invoices().length === 0) {
        <div class="empty-state">
          <p>No invoices yet</p>
          <button (click)="goToCreate()">Create your first invoice</button>
        </div>
      }

      <!-- Stats summary -->
      <div class="stats-bar">
        <span>{{ invoiceState.invoiceCount() }} invoices</span>
        <span class="divider">|</span>
        <span class="unpaid">
          {{ invoiceState.unpaidInvoices().length }} unpaid
          (${{ invoiceState.unpaidTotal() | number:'1.2-2' }})
        </span>
      </div>
    </div>
  `,
})
export class InvoiceListComponent {
  // Inject the signal-based state service
  invoiceState = inject(InvoiceStateService);

  ngOnInit() {
    this.invoiceState.loadInvoices();
  }
}
```

### Signal from RxJS Observable — `toSignal()`

```typescript
// components/dashboard.component.ts
import { Component, inject } from "@angular/core";
import { toSignal } from "@angular/router";
import { interval, map } from "rxjs";
import { HttpClient } from "@angular/common/http";

@Component({
  selector: "app-dashboard",
  template: `
    <div class="dashboard">
      <h1>Dashboard</h1>

      <!-- Convert Observable → Signal -->
      <p>Server time: {{ serverTime() }}</p>
      <p>Count: {{ count() }}</p>
    </div>
  `,
})
export class DashboardComponent {
  private http = inject(HttpClient);

  // Observable to Signal — auto-subscribes, completes on destroy
  serverTime = toSignal(
    this.http.get<{ time: string }>("/api/time").pipe(
      map((r) => r.time)
    ),
    { initialValue: "loading..." }
  );

  // Convert interval to signal
  count = toSignal(interval(1000), { initialValue: 0 });
}
```

> 📖 **Docs**: [Angular toSignal](https://angular.dev/api/router/toSignal) · [Angular Signals Overview](https://angular.dev/guide/signals)

## Computed — Complex Derived State

```typescript
// signals/computed-signals.ts
import { signal, computed } from "@angular/core";

interface User {
  id: string;
  name: string;
  role: "admin" | "editor" | "viewer";
  isActive: boolean;
  lastLoginAt: Date;
}

// Complex computed — multi-step derivation
const users = signal<User[]>([]);

const activeUsers = computed(() =>
  users().filter((u) => u.isActive)
);

const adminUsers = computed(() =>
  users().filter((u) => u.role === "admin")
);

// Computed depending on another computed
const activeAdminCount = computed(() =>
  users().filter((u) => u.isActive && u.role === "admin").length
);

// Computed with grouping
const usersByRole = computed(() => {
  const groups: Record<string, User[]> = {};
  for (const user of users()) {
    if (!groups[user.role]) groups[user.role] = [];
    groups[user.role].push(user);
  }
  return groups;
});

// Usage:
// usersByRole()['admin'] → all admin users
// usersByRole()['editor'] → all editor users

// Computed with sorting + filtering
const recentlyActiveUsers = computed(() => {
  const oneWeekAgo = new Date(Date.now() - 7 * 24 * 60 * 60 * 1000);
  return users()
    .filter((u) => u.isActive && u.lastLoginAt > oneWeekAgo)
    .sort((a, b) => b.lastLoginAt.getTime() - a.lastLoginAt.getTime());
});
```

## effect() — Side Effects with Auto-Cleanup

```typescript
// signals/effect-signals.ts
import { effect, signal } from "@angular/core";

@Component({
  selector: "app-user-profile",
  template: `
    <div>
      <input
        [value]="name()"
        (input)="name.set($any($event.target).value)"
      />
      <p>Preview: {{ name() }}</p>
    </div>
  `,
})
export class UserProfileComponent {
  name = signal("John");

  constructor() {
    // Sync name to localStorage on change
    effect(() => {
      localStorage.setItem("user-name", this.name());
    });

    // Sync to document title
    effect(() => {
      document.title = `User: ${this.name()}`;
    });

    // Sync URL query params
    effect(() => {
      const params = new URLSearchParams(window.location.search);
      params.set("name", this.name());
      const newUrl = `${window.location.pathname}?${params.toString()}`;
      window.history.replaceState(null, "", newUrl);
    });

    // Cleanup pattern — return cleanup function
    effect(() => {
      const listener = (e: KeyboardEvent) => {
        if (e.key === "Escape") {
          this.name.set("");
        }
      };
      document.addEventListener("keydown", listener);

      // Cleanup runs before next effect execution or on destroy
      return () => document.removeEventListener("keydown", listener);
    });
  }
}
```

## Signal-Based Form State

```typescript
// signals/form-signals.ts
import { signal, computed } from "@angular/core";
import { signal, computed } from "@angular/core";

interface FormState {
  name: string;
  email: string;
  role: string;
  isSubmitting: boolean;
  errors: Record<string, string>;
}

@Component({
  selector: "app-user-form",
  template: `
    <form (ngSubmit)="submit()">
      <input
        [value]="form().name"
        (input)="updateField('name', $any($event.target).value)"
      />
      @if (form().errors['name']) {
        <span class="error">{{ form().errors['name'] }}</span>
      }

      <input
        [value]="form().email"
        (input)="updateField('email', $any($event.target).value)"
      />

      <button type="submit" [disabled]="form().isSubmitting">
        {{ form().isSubmitting ? 'Saving...' : 'Save' }}
      </button>
    </form>
  `,
})
export class UserFormComponent {
  form = signal<FormState>({
    name: "",
    email: "",
    role: "",
    isSubmitting: false,
    errors: {},
  });

  // Derived state
  isValid = computed(() => {
    const f = this.form();
    return f.name.length >= 2 && f.email.includes("@") && f.role !== "";
  });

  updateField(field: keyof FormState, value: string) {
    this.form.update((f) => ({
      ...f,
      [field]: value,
      errors: { ...f.errors, [field]: "" }, // Clear error on change
    }));
  }

  async submit() {
    if (!this.isValid()) return;

    this.form.update((f) => ({ ...f, isSubmitting: true }));

    try {
      await this.saveUser(this.form());
      this.form.update((f) => ({ ...f, isSubmitting: false }));
    } catch (err: any) {
      this.form.update((f) => ({
        ...f,
        isSubmitting: false,
        errors: { name: err.message },
      }));
    }
  }
}
```

## Key Insight

> **Signals are Angular's answer to the question "why does clicking a button in my Angular app check the entire component tree?" By making change detection explicit and dependency-driven, signals update only the components that depend on the changed data — no Zone.js traversal, no unnecessary re-renders, and no `OnPush` configuration required to get good performance.**

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Calling signal in template without `()` | `{{ count }}` — reads value once, no subscription | Always `{{ count() }}` — call the signal getter to subscribe |
| Mutating signal value directly `invoices.push()` | Mutation doesn't trigger change detection | `invoices.update(list => [...list, newItem])` — immutable update |
| Side effect in `computed()` | Computed values should be pure — no side effects | Move side effects to `effect()` |
| Using `effect()` for data loading | Effects run after rendering — may cause flicker | Use `toSignal()` with HttpClient for data fetching |
| Not using `asReadonly()` on exposed signals | Components can write to service state — state corruption | Expose `readonlyX = x.asReadonly()` in services |
| `effect()` without cleanup returning cleanup function | Interval/listener leaks if effect re-runs | Always return cleanup function from effect |
| Mixing signals with RxJS subjects | Two reactive systems — confusion, double-subscriptions | Choose one: signals for state, RxJS for streams/events |
| `computed()` with expensive operations without memoization | Recomputes on every read if dependencies didn't change | Computed values are cached — just ensure dependencies are correct |
| Using `signal()` for async data without `toSignal()` | Manual subscription management, memory leak risk | Use `toSignal()` to convert Observables to signals automatically |