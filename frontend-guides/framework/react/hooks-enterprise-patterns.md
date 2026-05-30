# React Hooks Enterprise Patterns

## What It Does

Production-grade patterns for custom React hooks: data fetching with TanStack Query, form state with React Hook Form + Zod, server state vs client state separation, optimistic updates with rollback, and permission-based UI rendering. These patterns scale across large teams and complex applications without prop-drilling or state synchronization bugs.

## Why It Matters

```mermaid
flowchart LR
    A["TanStack Query<br/>fetches data"] --> B["Cache stores<br/>result"]
    B --> C["Component subscribes<br/>to cache"]
    C --> D["Another component<br/>mutates data"]

    D --> E["Invalidate key<br/>auto-refetch"]
    E --> C
    D --> F["Optimistic update<br/>UI updates immediately"]
    F --> G["Rollback on error<br/>if server rejects"]
    G --> H["Cache consistent<br/>with server"]

    style F fill:#e8f5e9
    style G fill:#fff3e0
```

**Without these patterns:**
- Data fetched in component → re-fetches on re-render → loading flash on every navigation
- Form state in local useState → cannot share validation across forms
- Optimistic updates with no rollback → UI shows wrong state when server rejects
- Permissions checked in render → flash of unauthorized UI before redirect

**With these patterns:**
- TanStack Query caches results → instant renders, no loading flash
- Zod schemas shared client ↔ server → one validation definition, consistent everywhere
- Optimistic mutations with rollback → UI feels instant, reverts correctly on failure
- Permission hooks check once → unauthorized content never rendered

## TanStack Query — Query Key Factory Pattern

Query keys must be consistent and versioned so that cache invalidation targets exactly the data you want to refresh.

```typescript
// lib/queryKeys.ts
/**
 * Centralized query key factory.
 * All query keys defined here — if the structure changes, only this file needs updating.
 * Provides type safety for all query key arrays.
 */
export const queryKeys = {
  // User queries
  user: {
    all: ["user"] as const,
    list: (filters?: UserFilters) => ["user", "list", filters] as const,
    detail: (id: string) => ["user", "detail", id] as const,
    permissions: (id: string) => ["user", "permissions", id] as const,
  },

  // Invoice queries
  invoice: {
    all: ["invoice"] as const,
    list: (filters?: InvoiceFilters) => ["invoice", "list", filters] as const,
    detail: (id: string) => ["invoice", "detail", id] as const,
    items: (invoiceId: string) => ["invoice", "items", invoiceId] as const,
  },

  // Dashboard queries
  dashboard: {
    stats: (period: string) => ["dashboard", "stats", period] as const,
    recentOrders: (limit: number) => ["dashboard", "recentOrders", limit] as const,
  },

  // Generic helpers
  byId: (entity: string, id: string) => [entity, "detail", id] as const,
};

export type UserFilters = {
  role?: string;
  search?: string;
  page?: number;
};

export type InvoiceFilters = {
  clientId?: string;
  status?: "draft" | "sent" | "paid";
  fromDate?: string;
  toDate?: string;
};
```

### useQuery — Dashboard Stats with Stale Time Tuning

```typescript
// hooks/useDashboardStats.ts
import { useQuery } from "@tanstack/react-query";
import { queryKeys } from "@/lib/queryKeys";

type DashboardStats = {
  totalRevenue: number;
  pendingInvoices: number;
  activeClients: number;
  monthlyGrowth: number;
};

async function fetchDashboardStats(period: string): Promise<DashboardStats> {
  const response = await fetch(`/api/dashboard/stats?period=${period}`);
  if (!response.ok) throw new Error("Failed to fetch dashboard stats");
  return response.json();
}

export function useDashboardStats(period: "7d" | "30d" | "90d" | "1y" = "30d") {
  return useQuery({
    queryKey: queryKeys.dashboard.stats(period),
    queryFn: () => fetchDashboardStats(period),
    // Data is fresh for 5 minutes — no refetch on every mount
    // Dashboard stats don't change every second — reduces API load
    staleTime: 5 * 60 * 1000,
    // Keep unused data in cache for 10 minutes — fast back-navigation
    gcTime: 10 * 60 * 1000,
    // Refetch on window focus (user returns to tab after 5+ minutes)
    refetchOnWindowFocus: true,
    // Don't refetch on reconnect (user coming back from offline — don't hammer API)
    refetchOnReconnect: false,
  });
}
```

> 📖 **Docs**: [TanStack Query Query Keys](https://tanstack.com/query/latest/docs/framework/react/guides/query-keys) · [TanStack useQuery](https://tanstack.com/query/latest/docs/framework/react/reference/useQuery)

## TanStack Query — Optimistic Updates with Rollback

```typescript
// hooks/useUpdateInvoice.ts
import { useMutation, useQueryClient } from "@tanstack/react-query";
import { queryKeys } from "@/lib/queryKeys";
import type { Invoice, UpdateInvoiceInput } from "@/schemas/invoice";

export function useUpdateInvoice() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: async (input: UpdateInvoiceInput) => {
      const response = await fetch(`/api/invoices/${input.id}`, {
        method: "PATCH",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(input),
      });
      if (!response.ok) {
        const error = await response.json();
        throw new Error(error.message ?? "Update failed");
      }
      return response.json() as Promise<Invoice>;
    },

    // ── Optimistic Update ────────────────────────────────────────────
    onMutate: async (input: UpdateInvoiceInput) => {
      // Cancel any outgoing refetches — we want to optimistically update
      // the cached data without it being overwritten by a stale response
      await queryClient.cancelQueries({ queryKey: queryKeys.invoice.detail(input.id) });

      // Snapshot the current value — used for rollback if the mutation fails
      const previousInvoice = queryClient.getQueryData<Invoice>(
        queryKeys.invoice.detail(input.id)
      );

      // Immediately update the cache — UI updates before server responds
      queryClient.setQueryData<Invoice>(
        queryKeys.invoice.detail(input.id),
        (old) => old ? { ...old, ...input, status: "pending_sync" } : old
      );

      // Also update the list — optimistically mark as pending
      queryClient.setQueryData(
        queryKeys.invoice.list(),
        (old: Invoice[] | undefined) =>
          old?.map((inv) =>
            inv.id === input.id ? { ...inv, ...input, status: "pending_sync" } : inv
          )
      );

      // Return context for rollback
      return { previousInvoice };
    },

    // ── Rollback on Error ────────────────────────────────────────────
    onError: (err, input, context) => {
      // If mutation failed, restore the previous cached value
      if (context?.previousInvoice) {
        queryClient.setQueryData(
          queryKeys.invoice.detail(input.id),
          context.previousInvoice
        );
        // Also restore the list
        queryClient.setQueryData(
          queryKeys.invoice.list(),
          (old: Invoice[] | undefined) =>
            old?.map((inv) =>
              inv.id === input.id ? context.previousInvoice! : inv
            )
        );
      }
      // Show error toast — user knows the update failed
      toast.error(`Failed to update invoice: ${err.message}`);
    },

    // ── Sync Cache on Success ─────────────────────────────────────────
    onSuccess: (updatedInvoice) => {
      // Replace the optimistic "pending_sync" data with real server data
      queryClient.setQueryData(
        queryKeys.invoice.detail(updatedInvoice.id),
        updatedInvoice
      );
      queryClient.setQueryData(
        queryKeys.invoice.list(),
        (old: Invoice[] | undefined) =>
          old?.map((inv) => inv.id === updatedInvoice.id ? updatedInvoice : inv)
      );
      toast.success("Invoice updated");
    },
  });
}
```

### usage

```typescript
// components/InvoiceStatusBadge.tsx
export function InvoiceStatusBadge({ invoiceId }: { invoiceId: string }) {
  const { data: invoice } = useQuery({
    queryKey: queryKeys.invoice.detail(invoiceId),
    queryFn: () => fetch(`/api/invoices/${invoiceId}`).then((r) => r.json()),
  });

  const updateInvoice = useUpdateInvoice();

  async function markAsPaid() {
    await updateInvoice.mutateAsync({ id: invoiceId, status: "paid" });
  }

  return (
    <div>
      <span className={`status status-${invoice?.status}`}>
        {invoice?.status ?? "loading"}
      </span>
      <button onClick={markAsPaid} disabled={updateInvoice.isPending}>
        {updateInvoice.isPending ? "Updating..." : "Mark Paid"}
      </button>
    </div>
  );
}
```

> 📖 **Docs**: [TanStack Query Optimistic Updates](https://tanstack.com/query/latest/docs/framework/react/guides/optimistic-updates) · [TanStack useMutation](https://tanstack.com/query/latest/docs/framework/react/reference/useMutation)

## React Hook Form + Zod — Advanced Patterns

### Server Error Hydration (React Hook Form → Server Action)

```typescript
// hooks/useActionForm.ts
import { useForm, UseFormProps } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { ZodSchema } from "zod";
import { useEffect } from "react";

type ActionState<T> = {
  success: boolean;
  errors?: Record<string, string[]>;
  values?: Partial<T>;
};

type UseActionFormOptions<T> = Omit<UseFormProps<T>, "resolver"> & {
  schema: ZodSchema<T>;
  actionState?: ActionState<T> | null;
};

/**
 * React Hook Form with Zod resolver + server error hydration.
 * Automatically maps server ZodError to form field errors.
 */
export function useActionForm<T>({
  schema,
  actionState,
  ...formProps
}: UseActionFormOptions<T>) {
  const form = useForm<T>({
    resolver: zodResolver(schema),
    ...formProps,
  });

  // Hydrate server errors into the form when server action returns errors
  useEffect(() => {
    if (actionState?.errors) {
      Object.entries(actionState.errors).forEach(([field, messages]) => {
        const fieldName = field as keyof T;
        if (Array.isArray(messages) && messages[0]) {
          form.setError(fieldName, {
            type: "server-error",
            message: messages[0],
          });
        }
      });
    }
  }, [actionState, form]);

  // Pre-fill form with values returned by server (e.g., after successful mutation)
  useEffect(() => {
    if (actionState?.values) {
      form.reset(actionState.values);
    }
  }, [actionState?.success]);

  return form;
}
```

### Multi-Step Form with React Hook Form

```typescript
// components/MultiStepInvoiceForm.tsx
"use client";

import { useForm, useFieldArray } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { useState } from "react";
import { createInvoiceSchema, type CreateInvoiceInput } from "@/schemas/invoice";

const steps = ["client", "items", "shipping", "review"] as const;

export function MultiStepInvoiceForm() {
  const [currentStep, setCurrentStep] = useState(0);
  const {
    register,
    handleSubmit,
    control,
    trigger,
    formState: { errors },
  } = useForm<CreateInvoiceInput>({
    resolver: zodResolver(createInvoiceSchema),
    mode: "onBlur",
    defaultValues: {
      items: [{ id: crypto.randomUUID(), description: "", quantity: 1, unitPrice: 0 }],
    },
  });

  const { fields, append, remove } = useFieldArray({
    control,
    name: "items",
  });

  // Validate current step before moving to next
  async function nextStep() {
    const stepFields = getStepFields(steps[currentStep]);
    const isValid = await trigger(stepFields as (keyof CreateInvoiceInput)[]);
    if (isValid) setCurrentStep((s) => s + 1);
  }

  function getStepFields(step: typeof steps[number]) {
    switch (step) {
      case "client": return ["clientId", "invoiceNumber"] as const;
      case "items": return ["items"] as const;
      case "shipping": return ["shippingAddress"] as const;
      case "review": return [] as const;
    }
  }

  function onSubmit(data: CreateInvoiceInput) {
    // Submit to server action
    submitInvoice(data);
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      {/* Step indicator */}
      <div className="step-indicator">
        {steps.map((step, i) => (
          <span key={step} className={i <= currentStep ? "active" : ""}>
            {step}
          </span>
        ))}
      </div>

      {/* Step 1: Client */}
      {currentStep === 0 && (
        <div>
          <select {...register("clientId")}>
            <option value="">Select client</option>
          </select>
          <input {...register("invoiceNumber")} placeholder="INV-000001" />
          {errors.clientId && <span>{errors.clientId.message}</span>}
        </div>
      )}

      {/* Step 2: Items */}
      {currentStep === 1 && (
        <div>
          {fields.map((field, index) => (
            <div key={field.id}>
              <input {...register(`items.${index}.description`)} />
              <input type="number" {...register(`items.${index}.quantity`, { valueAsNumber: true })} />
              <input type="number" step="0.01" {...register(`items.${index}.unitPrice`, { valueAsNumber: true })} />
              <button type="button" onClick={() => remove(index)}>Remove</button>
            </div>
          ))}
          <button type="button" onClick={() => append({ id: crypto.randomUUID(), description: "", quantity: 1, unitPrice: 0 })}>
            + Add Item
          </button>
        </div>
      )}

      {/* Step 3: Shipping */}
      {currentStep === 2 && (
        <div>
          <input {...register("shippingAddress.street")} placeholder="Street" />
          <input {...register("shippingAddress.city")} placeholder="City" />
          <input {...register("shippingAddress.state")} placeholder="State" maxLength={2} />
          <input {...register("shippingAddress.zipCode")} placeholder="ZIP" />
        </div>
      )}

      {/* Step 4: Review */}
      {currentStep === 3 && (
        <div>
          <button type="submit">Submit Invoice</button>
        </div>
      )}

      <div className="nav">
        {currentStep > 0 && (
          <button type="button" onClick={() => setCurrentStep((s) => s - 1)}>Back</button>
        )}
        {currentStep < 3 && (
          <button type="button" onClick={nextStep}>Next</button>
        )}
      </div>
    </form>
  );
}
```

> 📖 **Docs**: [React Hook Form useFieldArray](https://react-hook-form.com/docs/usefieldarray) · [React Hook Form mode](https://react-hook-form.com/docs/useform#mode)

## usePermission — Role-Based UI Hook

```typescript
// hooks/usePermission.ts
import { useMemo } from "react";
import { useAuthStore } from "@/stores/auth";

type Permission = string;
type Role = "admin" | "editor" | "viewer";

/**
 * Permission map — defines what each role can do.
 * Single source of truth — used in middleware AND UI hooks.
 */
export const rolePermissions: Record<Role, Permission[]> = {
  admin: [
    "users:read", "users:write", "users:delete",
    "invoices:read", "invoices:write", "invoices:delete",
    "reports:read", "reports:export",
    "settings:read", "settings:write",
    "*", // Admin has all permissions
  ],
  editor: [
    "invoices:read", "invoices:write",
    "reports:read",
    "settings:read",
  ],
  viewer: [
    "invoices:read",
    "reports:read",
  ],
};

/**
 * Hook to check if the current user has a specific permission.
 * Use this to conditionally render UI elements based on permissions.
 *
 * ✅ const canEdit = usePermission("invoices:write");
 * ✅ usePermission("admin") → true for admin, false for editor
 *
 * ❌ Don't use in render — use for conditional rendering only:
 * ❌ if (!canEdit) throw new Error("unauthorized"); // ✗
 */
export function usePermission(permission: Permission): boolean {
  const user = useAuthStore((state) => state.user);

  return useMemo(() => {
    if (!user) return false;

    const userPermissions = rolePermissions[user.role as Role] ?? [];
    return (
      userPermissions.includes("*") ||
      userPermissions.includes(permission)
    );
  }, [user?.role, permission]);
}

/**
 * Hook to check multiple permissions at once.
 * Returns true only if ALL permissions are granted.
 */
export function usePermissions(permissions: Permission[]): boolean {
  const user = useAuthStore((state) => state.user);

  return useMemo(() => {
    if (!user) return false;
    const userPermissions = rolePermissions[user.role as Role] ?? [];
    return permissions.every(
      (p) => userPermissions.includes("*") || userPermissions.includes(p)
    );
  }, [user?.role, permissions.join()]);
}

/**
 * Component that only renders children if user has the required permission.
 * Use as a wrapper for protected UI sections.
 */
export function PermissionGate({
  permission,
  children,
  fallback,
}: {
  permission: Permission;
  children: React.ReactNode;
  fallback?: React.ReactNode;
}) {
  const hasPermission = usePermission(permission);

  if (!hasPermission) return fallback ?? null;
  return <>{children}</>;
}
```

```typescript
// Usage in components
function InvoiceActions({ invoice }: { invoice: Invoice }) {
  const canEdit = usePermission("invoices:write");
  const canDelete = usePermission("invoices:delete");
  const isAdmin = usePermission("admin");

  return (
    <div className="actions">
      {canEdit && <button onClick={() => editInvoice(invoice.id)}>Edit</button>}
      {canDelete && isAdmin && (
        <button onClick={() => deleteInvoice(invoice.id)}>Delete</button>
      )}
    </div>
  );
}
```

> 📖 **Docs**: [TanStack Query Query Keys](https://tanstack.com/query/latest/docs/framework/react/guides/query-keys) · [React Hook Form useForm](https://react-hook-form.com/docs/useform)

## useDebounce + useLocalStorage — Performance Hooks

```typescript
// hooks/useDebounce.ts
import { useState, useEffect } from "react";

/**
 * Debounce a value — delays updating the returned value
 * until after `delay` ms have passed since the last change.
 * Use for search inputs, window resize handlers, expensive computations.
 */
export function useDebounce<T>(value: T, delay: number = 300): T {
  const [debouncedValue, setDebouncedValue] = useState<T>(value);

  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);

  return debouncedValue;
}

// Usage:
// const debouncedSearch = useDebounce(searchTerm, 500);
// useEffect(() => { fetchResults(debouncedSearch); }, [debouncedSearch]);
```

```typescript
// hooks/useLocalStorage.ts
import { useState, useEffect } from "react";

/**
 * Sync state to localStorage — persists across page reloads.
 * SSR-safe: only reads/writes on client, not during server render.
 */
export function useLocalStorage<T>(
  key: string,
  initialValue: T
): [T, (value: T) => void] {
  const [storedValue, setStoredValue] = useState<T>(() => {
    if (typeof window === "undefined") return initialValue;
    try {
      const item = window.localStorage.getItem(key);
      return item ? (JSON.parse(item) as T) : initialValue;
    } catch {
      return initialValue;
    }
  });

  useEffect(() => {
    try {
      window.localStorage.setItem(key, JSON.stringify(storedValue));
    } catch {
      // localStorage might be full or disabled — fail silently
    }
  }, [key, storedValue]);

  return [storedValue, setStoredValue];
}
```

## Key Insight

> **TanStack Query's cache is the single source of truth for server data — not component local state, not useEffect fetches, not Redux. Once you model your query keys correctly and wire optimistic updates with rollback, your UI becomes consistent with the server automatically, without manually syncing state across components.**

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Query key as plain string (`queryKey: "users"`) | Invalidation can't target specific filters — must invalidate all users | Use array format: `["users", { role: "admin" }]` for granular control |
| No `staleTime` — refetches on every mount | Loading flash on every navigation, increased API load | Set `staleTime` appropriately (5 min for dashboard, 30s for real-time data) |
| No rollback on optimistic update failure | UI shows incorrect state after server rejection | Always implement `onError` → restore previous cache state |
| useEffect for data fetching | No caching, no dedup, re-fetches on every render | Use TanStack Query `useQuery` — handles caching, dedup, background refresh |
| Putting server state in useState | Prop-drilling, state sync bugs across components | TanStack Query for server state, Zustand/Pinia for client state |
| Checking permissions in render (not hook) | Permission check happens after component renders — flash of unauthorized UI | Use `PermissionGate` wrapper or `usePermission` hook — render nothing if unauthorized |
| No `gcTime` — cache grows indefinitely | Memory leak in long-running SPAs | Set `gcTime` (garbage collection time) — typically 5–10 minutes |
| Fetch in parent, pass as prop to deeply nested children | Prop drilling, re-renders cascade | TanStack Query: any child calls `useQuery(key)` — shares cache, no prop passing |