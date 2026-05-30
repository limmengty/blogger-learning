# Permission Hooks Patterns

## What It Does

Permission hooks provide a declarative, type-safe way to check and consume authorization state in React components. These hooks translate the permission definitions from RBAC/ABAC/ReBAC into UI-accessible booleans and derived state, enabling components to render conditionally based on what the current user is allowed to do — without duplicating permission logic in every component.

## Why It Matters

```mermaid
flowchart LR
    A["Component needs<br/>to show/hide button"] --> B["usePermission('invoices:write')"]
    B --> C["Returns: boolean"]
    C --> D["Component conditionally renders<br/>button based on permission"]

    E["Permission changed (role upgraded)"] --> F["Permission hook re-evaluates<br/>React re-renders with new boolean"]

    style B fill:#e8f5e9
    style C fill:#e8f5e9
```

**Without permission hooks:**
- Permission checks scattered in component render → `if (user.role !== 'admin') return null`
- Duplicate logic across components → role check copied 10 times
- No type safety → string typos not caught until runtime
- UX flash → unauthorized content renders briefly before redirect

**With permission hooks:**
- Single `usePermission()` call → returns typed boolean
- Logic centralized in hook → role changes only need one update
- TypeScript catches typos → compile-time errors
- `SecureBoundary` → loading state while checking, then conditional render

## Permission Hook — Core Implementation

```typescript
// lib/auth/hooks/usePermission.ts
import { useMemo } from "react";
import { useAuthStore } from "@/stores/auth";
import { rolePermissionMap, type Permission, type Role } from "@/lib/auth/permissions";

/**
 * Core permission check hook.
 * Returns true if the current user has the specified permission.
 *
 * ⚠️ For UI logic only — does NOT enforce authorization (that's middleware + server actions).
 * ⚠️ Uses in-memory rolePermissionMap — assumes role is up-to-date from session.
 */
export function usePermission(permission: Permission): boolean {
  const user = useAuthStore((state) => state.user);

  return useMemo(() => {
    if (!user) return false;

    const perms = rolePermissionMap[user.role as Role];
    if (!perms) return false;

    // Superuser (*) has all permissions
    return perms.has("*") || perms.has(permission);
  }, [user?.role, permission]);
}

/**
 * Check if user has ALL of the specified permissions.
 * Use for actions requiring multiple permissions.
 */
export function usePermissions(permissions: Permission[]): boolean {
  const user = useAuthStore((state) => state.user);

  return useMemo(() => {
    if (!user) return false;

    const perms = rolePermissionMap[user.role as Role];
    if (!perms) return false;
    if (perms.has("*")) return true;

    return permissions.every((p) => perms.has(p));
  }, [user?.role, permissions.join()]);
}

/**
 * Check if user has ANY of the specified permissions.
 * Use for roles that grant access via multiple paths.
 */
export function useAnyPermission(permissions: Permission[]): boolean {
  const user = useAuthStore((state) => state.user);

  return useMemo(() => {
    if (!user) return false;

    const perms = rolePermissionMap[user.role as Role];
    if (!perms) return false;
    if (perms.has("*")) return true;

    return permissions.some((p) => perms.has(p));
  }, [user?.role, permissions.join()]);
}

/**
 * Get the current user's role.
 */
export function useUserRole(): Role | null {
  const user = useAuthStore((state) => state.user);
  return useMemo(() => (user?.role as Role) ?? null, [user?.role]);
}
```

> 📖 **Docs**: [React Hook Pattern](https://react.dev/reference/react/hooks) · [TanStack Query](https://tanstack.com/query/latest)

## SecureBoundary — Loading-Safe Permission Wrapper

```typescript
// lib/auth/hooks/SecureBoundary.tsx
import { usePermission, type Permission } from "@/lib/auth/hooks/usePermission";
import { useAuthStore } from "@/stores/auth";

/**
 * Shows a loading skeleton while auth state is being determined.
 * Prevents flash of unauthorized content during initial load.
 *
 * Wraps children in a secure boundary — renders loading, authorized content,
 * or fallback based on the user's permission.
 */
export function SecureBoundary({
  permission,
  children,
  fallback = null,
  loadingFallback = <Skeleton height={40} />,
}: {
  permission: Permission;
  children: React.ReactNode;
  fallback?: React.ReactNode;
  loadingFallback?: React.ReactNode;
}) {
  const hasPermission = usePermission(permission);
  const isLoading = useAuthStore((state) => state.isLoading);

  if (isLoading) {
    return <>{loadingFallback}</>;
  }

  if (!hasPermission) {
    return <>{fallback}</>;
  }

  return <>{children}</>;
}

/**
 * Loading-safe wrapper for entire pages.
 * Use in page components to prevent unauthorized content flash on navigation.
 */
export function SecurePage({
  permission,
  children,
  unauthorizedPath = "/unauthorized",
}: {
  permission: Permission;
  children: React.ReactNode;
  unauthorizedPath?: string;
}) {
  const hasPermission = usePermission(permission);
  const isLoading = useAuthStore((state) => state.isLoading);
  const router = useRouter(); // available in client components

  useEffect(() => {
    if (!isLoading && !hasPermission) {
      router.replace(unauthorizedPath);
    }
  }, [isLoading, hasPermission, router, unauthorizedPath]);

  if (isLoading) {
    return <PageSkeleton />;
  }

  if (!hasPermission) {
    return null; // Will redirect via useEffect
  }

  return <>{children}</>;
}
```

## PermissionGate — Declarative Conditional Render

```typescript
// lib/auth/components/PermissionGate.tsx
"use client";

import { usePermission, type Permission } from "@/lib/auth/hooks/usePermission";

/**
 * Declarative permission wrapper — renders children only if user has permission.
 * Use instead of manual `if (!canDo) return null` in component bodies.
 *
 * Examples:
 *   <PermissionGate permission="invoices:write">
 *     <InvoiceEditButton />
 *   </PermissionGate>
 *
 *   <PermissionGate permission="admin:access" fallback={<span>Admin only</span>}>
 *     <AdminPanel />
 *   </PermissionGate>
 */
export function PermissionGate({
  permission,
  children,
  fallback = null,
}: {
  permission: Permission;
  children: React.ReactNode;
  fallback?: React.ReactNode;
}) {
  const hasPermission = usePermission(permission);

  if (!hasPermission) {
    return <>{fallback}</>;
  }

  return <>{children}</>;
}

/**
 * Permission switch — renders one of several children based on permission level.
 * Use for role-aware UI (admin sees more options than viewer).
 *
 * Example:
 *   <PermissionSwitch>
 *     <AdminPanel when="admin:access" />
 *     <EditorPanel when="invoices:write" />
 *     <ViewerPanel />
 *   </PermissionSwitch>
 */
export function PermissionSwitch({
  children,
}: {
  children: React.ReactNode;
}) {
  const rendered = Array.isArray(children) ? children : [children];

  // Find first matching condition (priority order in children array)
  for (const child of rendered) {
    if (!child?.props?.when) {
      // No condition — default fallback (render last)
      continue;
    }
    const permission = child.props.when as Permission;
    if (usePermission(permission)) {
      return <>{child}</>;
    }
  }

  // Return last child with no condition (fallback)
  const fallback = rendered.find((c) => !c?.props?.when);
  return fallback ? <>{fallback}</> : null;
}

/**
 * HOC version — wraps a component with permission check.
 * Use when you can't use hooks in a class component or HOC pattern is preferred.
 */
export function withPermission<P extends object>(
  WrappedComponent: React.ComponentType<P>,
  requiredPermission: Permission
) {
  return function PermissionWrapper(props: P) {
    const hasPermission = usePermission(requiredPermission);

    if (!hasPermission) {
      return null;
    }

    return <WrappedComponent {...props} />;
  };
}
```

## Permission-Aware Data Fetching

```typescript
// lib/auth/hooks/usePermissionsData.ts
import { useQuery } from "@tanstack/react-query";
import { useAuthStore } from "@/stores/auth";
import { rolePermissionMap, type Permission, type Role } from "@/lib/auth/permissions";

/**
 * Permission-aware data fetching.
 * Only fetches data the user has permission to see.
 * Uses TanStack Query for caching and background refresh.
 */
export function useAccessibleInvoices() {
  const user = useAuthStore((state) => state.user);
  const userRole = user?.role as Role;

  const canReadAll = usePermission("invoices:read");

  return useQuery({
    queryKey: ["invoices", "accessible", userRole],
    queryFn: async () => {
      if (!user) return [];

      // Admin/Editor sees all invoices
      if (rolePermissionMap[userRole]?.has("*") ||
          rolePermissionMap[userRole]?.has("invoices:read")) {
        return fetch("/api/invoices").then((r) => r.json());
      }

      // Viewer sees only their own invoices
      return fetch(`/api/invoices?ownerId=${user.id}`).then((r) => r.json());
    },
    enabled: Boolean(user),
    staleTime: 5 * 60 * 1000,
  });
}

/**
 * Permission-aware detail fetching.
 * Returns null if user doesn't have permission to view the resource.
 */
export function useAccessibleInvoice(invoiceId: string | null) {
  const canRead = usePermission("invoices:read");

  return useQuery({
    queryKey: ["invoice", invoiceId],
    queryFn: async () => {
      if (!invoiceId || !canRead) return null;
      return fetch(`/api/invoices/${invoiceId}`).then((r) => r.json());
    },
    enabled: Boolean(invoiceId) && canRead,
  });
}
```

## Permission Composition — Complex Conditions

```typescript
// lib/auth/hooks/usePermission.ts (extended)

/**
 * Check permission with additional context (e.g., resource ownership).
 * Use when permission depends on both role AND resource relationship.
 */
export function useCanAccessResource(
  resourceOwnerId: string,
  resourceStatus: string,
  action: "read" | "write" | "delete"
): boolean {
  const user = useAuthStore((state) => state.user);
  const userId = user?.id;
  const userRole = user?.role as Role;

  return useMemo(() => {
    if (!userId) return false;

    // Admin can do anything
    if (rolePermissionMap[userRole]?.has("*")) return true;

    // Owner can do anything to their own resources
    if (resourceOwnerId === userId) return true;

    // Editors can write draft resources they don't own
    if (
      action === "write" &&
      resourceOwnerId !== userId &&
      resourceStatus === "draft" &&
      rolePermissionMap[userRole]?.has("invoices:write")
    ) {
      return true;
    }

    // Viewers can read any resource
    if (action === "read" && rolePermissionMap[userRole]?.has("invoices:read")) {
      return true;
    }

    return false;
  }, [userId, userRole, resourceOwnerId, resourceStatus, action]);
}

/**
 * Permission level — numeric score for comparing permission depth.
 * Useful for sorting or determining maximum access level.
 */
export function usePermissionLevel(): number {
  const user = useAuthStore((state) => state.user);
  const userRole = user?.role as Role;

  return useMemo(() => {
    const perms = rolePermissionMap[userRole];
    if (!perms) return 0;
    if (perms.has("*")) return 100; // Superuser
    if (perms.has("admin:access")) return 80;
    if (perms.has("invoices:delete")) return 60;
    if (perms.has("invoices:write")) return 40;
    if (perms.has("invoices:read")) return 20;
    return 0;
  }, [user?.role]);
}
```

## Usage Examples — Complete Component Patterns

```typescript
// components/InvoiceActions.tsx
"use client";

import { PermissionGate, usePermission } from "@/lib/auth/hooks";
import { PermissionSwitch } from "@/lib/auth/components/PermissionGate";
import { useCanAccessResource } from "@/lib/auth/hooks/usePermission";

export function InvoiceActions({ invoice }: { invoice: Invoice }) {
  const canWrite = usePermission("invoices:write");
  const canDelete = usePermission("invoices:delete");
  const canAccess = useCanAccessResource(invoice.userId, invoice.status, "write");

  return (
    <div className="invoice-actions">
      {/* View is available to anyone with read permission */}
      <PermissionGate permission="invoices:read">
        <button onClick={() => viewInvoice(invoice.id)}>View</button>
      </PermissionGate>

      {/* Edit only for: owner, or editor with draft status */}
      <PermissionGate permission="invoices:write">
        <button
          onClick={() => editInvoice(invoice.id)}
          disabled={!canAccess}
        >
          {canAccess ? "Edit" : "View Only"}
        </button>
      </PermissionGate>

      {/* Delete only for admins */}
      <PermissionGate permission="invoices:delete" fallback={<span className="muted">Admin only</span>}>
        <button
          className="danger"
          onClick={() => confirmDelete(invoice.id)}
        >
          Delete
        </button>
      </PermissionGate>

      {/* Export based on role */}
      <PermissionSwitch>
        <AdminExportPanel when="admin:access" key="admin" />
        <ExportButton when="reports:export" key="export" />
        <DisabledExportMessage key="none" />
      </PermissionSwitch>
    </div>
  );
}

/**
 * Role-aware page sections
 */
export function InvoiceDetailPage({ invoice }: { invoice: Invoice }) {
  return (
    <div className="invoice-detail">
      <InvoiceHeader invoice={invoice} />

      {/* Admin section */}
      <SecureBoundary permission="admin:access" fallback={<hr />}>
        <AdminNotes invoiceId={invoice.id} />
      </SecureBoundary>

      {/* Editor section */}
      <SecureBoundary permission="invoices:write">
        <InvoiceEditor invoice={invoice} />
      </SecureBoundary>

      {/* Viewer section */}
      <SecureBoundary permission="invoices:read">
        <InvoiceViewer invoice={invoice} />
      </SecureBoundary>

      {/* Everyone can see status */}
      <InvoiceStatus status={invoice.status} />
    </div>
  );
}
```

## Advanced — Permission Context Provider

```typescript
// lib/auth/context/PermissionContext.tsx
import React, { createContext, useContext, useMemo } from "react";
import { useAuthStore } from "@/stores/auth";
import { rolePermissionMap, type Permission, type Role } from "@/lib/auth/permissions";

interface PermissionContextValue {
  can: (permission: Permission) => boolean;
  canAny: (permissions: Permission[]) => boolean;
  canAll: (permissions: Permission[]) => boolean;
  role: Role | null;
  isAdmin: boolean;
  isLoading: boolean;
}

const PermissionContext = createContext<PermissionContextValue | null>(null);

export function PermissionProvider({ children }: { children: React.ReactNode }) {
  const user = useAuthStore((state) => state.user);
  const isLoading = useAuthStore((state) => state.isLoading);

  const value = useMemo<PermissionContextValue>(() => {
    const role = user?.role as Role | null;
    const perms = role ? rolePermissionMap[role] : new Set<Permission>();

    return {
      can: (permission) => {
        if (!perms) return false;
        return perms.has("*") || perms.has(permission);
      },
      canAny: (permissions) => {
        if (!perms) return false;
        if (perms.has("*")) return true;
        return permissions.some((p) => perms.has(p));
      },
      canAll: (permissions) => {
        if (!perms) return false;
        if (perms.has("*")) return true;
        return permissions.every((p) => perms.has(p));
      },
      role: role ?? null,
      isAdmin: perms?.has("admin:access") ?? false,
      isLoading,
    };
  }, [user?.role, isLoading]);

  return (
    <PermissionContext.Provider value={value}>
      {children}
    </PermissionContext.Provider>
  );
}

export function usePermissionContext(): PermissionContextValue {
  const ctx = useContext(PermissionContext);
  if (!ctx) {
    throw new Error("usePermissionContext must be used within PermissionProvider");
  }
  return ctx;
}

// Usage in components:
// const { can, isAdmin } = usePermissionContext();
// if (can("invoices:write")) { ... }
```

## Key Insight

> **Permission hooks are the UI layer's interface to authorization — they translate server-side permission logic into boolean values that React components can consume. They are not authorization enforcement (that's server-side), they're the UI's conditional rendering engine. Use them to hide buttons, show sections, and enable/disable features based on what the user is allowed to do.**

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Permission hooks for security decisions | Hook returns boolean, component could bypass it | Always enforce authorization in middleware + server actions; hooks are UI only |
| Not memoizing permission checks | Permission evaluated on every render → unnecessary re-computation | Use `useMemo` in custom hooks to cache role → permission mapping |
| Permission check in render without hook | `role === 'admin' ? ... : null` scattered in render → hard to audit | Extract to `usePermission('admin:access')` — one place to change |
| Not handling loading state | Auth state loading → permission returns false → unauthorized UI shown | Wrap components in `SecureBoundary` with loading skeleton |
| Using localStorage for permission state | XSS can manipulate localStorage → permission spoofing | Always read permissions from server-side session/JWT |
| Permission check without fallback | User sees nothing when denied — no context why | Always provide `fallback` prop to explain unavailability |
| Permission hooks without types | `usePermission('invoces:write')` — typo not caught until runtime | Use Zod enum or const assertion for Permission type |
| Checking too many permissions in one hook | `usePermissions(['a', 'b', 'c', ...])` with 10+ items — slow | Split into separate hooks or use permission level scores |