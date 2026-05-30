# RBAC Access Control — Three-Layer Enforcement

## What It Does

Role-Based Access Control (RBAC) enforces authorization across three independent layers — Middleware/Edge (route access), Server/Business Logic (data access), and UI (render access) — so that a single mistake at any layer doesn't expose unauthorized access. Permissions are defined once in a shared configuration, checked everywhere, and the same permission map drives the entire authorization surface.

## Why It Matters

```mermaid
flowchart TB
    subgraph L1["Layer 1: Middleware / Edge"]
        A1["Route: /admin/dashboard"]
        A2["Middleware checks: role === 'admin'"]
        A3["❌ Redirect if not admin"]
    end

    subgraph L2["Layer 2: Server / Business Logic"]
        B1["Action: deleteInvoice(id)"]
        B2["Server checks: hasPermission('invoices:delete')"]
        B3["❌ 403 if no permission"]
    end

    subgraph L3["Layer 3: UI / Presentation"]
        C1["Component: <DeleteButton />"]
        C2["usePermission('invoices:delete')"]
        C3["❌ Don't render if no permission"]
    end

    A2 -->|Passed| B1
    B2 -->|Passed| C1

    style A3 fill:#ffcccc
    style B3 fill:#ffcccc
    style C3 fill:#ffcccc
```

**Without three-layer enforcement:**
- Middleware only → server action still processes request if middleware is bypassed
- Server only → unauthorized UI renders, then server rejects → poor UX
- UI only → server has no authorization → data leak via API directly

**With three-layer enforcement:**
- Each layer independently validates → all three must pass for access to be granted
- Defense in depth: if one layer has a bug, the others still block unauthorized access
- UX: unauthorized content never rendered, not just rejected after render

## Permission Configuration — Single Source of Truth

```typescript
// lib/auth/permissions.ts
import { z } from "zod";

/**
 * Permission types — defines what actions a user can perform.
 * Single source of truth — used in middleware, server actions, and UI hooks.
 */
export const Permission = z.enum([
  "users:read",
  "users:write",
  "users:delete",
  "invoices:read",
  "invoices:write",
  "invoices:delete",
  "reports:read",
  "reports:export",
  "settings:read",
  "settings:write",
  "admin:access",
  "*", // Superuser — bypasses all permission checks
]);

export type Permission = z.infer<typeof Permission>;

/**
 * Role definition — a role is a set of permissions.
 * Define roles here, assign roles to users in the database.
 */
export const Role = z.enum(["admin", "editor", "viewer", "guest"]);
export type Role = z.infer<typeof Role>;

export interface RoleDefinition {
  role: Role;
  label: string;
  permissions: Permission[];
}

export const roleDefinitions: RoleDefinition[] = [
  {
    role: "admin",
    label: "Administrator",
    permissions: [
      "users:read", "users:write", "users:delete",
      "invoices:read", "invoices:write", "invoices:delete",
      "reports:read", "reports:export",
      "settings:read", "settings:write",
      "admin:access",
      "*",
    ],
  },
  {
    role: "editor",
    label: "Editor",
    permissions: [
      "invoices:read", "invoices:write",
      "reports:read",
      "settings:read",
    ],
  },
  {
    role: "viewer",
    label: "Viewer",
    permissions: [
      "invoices:read",
      "reports:read",
    ],
  },
  {
    role: "guest",
    label: "Guest",
    permissions: [],
  },
];

/**
 * Build a permission map for quick lookup: role → Set of permissions.
 * Use this in middleware and server-side permission checks.
 */
export const rolePermissionMap: Record<Role, Set<Permission>> = Object.fromEntries(
  roleDefinitions.map((def) => [def.role, new Set(def.permissions)])
) as Record<Role, Set<Permission>>;

/**
 * Check if a role has a specific permission.
 * Includes wildcard (*) handling — admin with * has all permissions.
 */
export function hasPermission(role: Role, permission: Permission): boolean {
  const perms = rolePermissionMap[role];
  if (!perms) return false;
  if (perms.has("*")) return true; // Superuser
  return perms.has(permission);
}

/**
 * Get all permissions for a role — used for UI display, token claims, etc.
 */
export function getPermissionsForRole(role: Role): Permission[] {
  return Array.from(rolePermissionMap[role] ?? []);
}
```

> 📖 **Docs**: [OWASP RBAC](https://cheatsheetseries.owasp.org/cheatsheets/Access_Control_Cheat_Sheet.html) · [RBAC Wikipedia](https://en.wikipedia.org/wiki/Role-based_access_control)

## Layer 1 — Middleware Route Protection

```typescript
// middleware.ts (Next.js Edge Runtime)
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";
import { Role, hasPermission } from "@/lib/auth/permissions";

/**
 * Route protection configuration.
 * Maps URL patterns to required permissions.
 * Middleware enforces these before any page renders.
 */
const routePermissions: Array<{
  pathPattern: string; // Supports wildcard: "/admin/*"
  requiredPermissions: string[];
  requireAll?: boolean; // If true, user needs ALL permissions. If false, ANY one is enough.
}> = [
  {
    pathPattern: "/admin",
    requiredPermissions: ["admin:access"],
    requireAll: true,
  },
  {
    pathPattern: "/admin/users",
    requiredPermissions: ["users:read", "users:write", "users:delete"],
    requireAll: false, // Any of these permissions grants access to user management
  },
  {
    pathPattern: "/dashboard",
    requiredPermissions: ["invoices:read", "reports:read"],
    requireAll: false,
  },
  {
    pathPattern: "/invoices",
    requiredPermissions: ["invoices:read"],
    requireAll: false,
  },
  {
    pathPattern: "/settings",
    requiredPermissions: ["settings:read", "settings:write"],
    requireAll: false,
  },
  {
    pathPattern: "/api/admin/*",
    requiredPermissions: ["admin:access"],
    requireAll: true,
  },
];

export async function middleware(request: NextRequest) {
  const pathname = request.nextUrl.pathname;

  // Skip auth for public routes
  const publicPaths = ["/login", "/register", "/forgot-password", "/api/auth"];
  if (publicPaths.some((p) => pathname.startsWith(p))) {
    return NextResponse.next();
  }

  // ── Step 1: Authenticate — is the user logged in? ────────────────────
  const sessionCookie = request.cookies.get("session");
  if (!sessionCookie) {
    return redirectToLogin(request);
  }

  // ── Step 2: Validate session and get user role ─────────────────────────
  const session = await validateSession(sessionCookie.value);
  if (!session) {
    return redirectToLogin(request);
  }

  // ── Step 3: Authorization — does the role have the required permission? ─
  const routeConfig = routePermissions.find((r) =>
    pathname.startsWith(r.pathPattern) || new RegExp(`^${r.pathPattern.replace("*", ".*")}`).test(pathname)
  );

  // No route config = public route (or unmatched) — let through
  if (!routeConfig) {
    return NextResponse.next();
  }

  const userRole = session.user.role as Role;

  // Superuser (*) bypasses all route-level checks
  if (rolePermissionMap[userRole]?.has("*")) {
    return NextResponse.next();
  }

  // Check permissions
  const hasAccess = routeConfig.requireAll
    ? routeConfig.requiredPermissions.every((p) => hasPermission(userRole, p as Permission))
    : routeConfig.requiredPermissions.some((p) => hasPermission(userRole, p as Permission));

  if (!hasAccess) {
    // Log unauthorized access attempt
    console.warn(
      `[RBAC] User ${session.user.id} (role: ${userRole}) denied access to ${pathname}`
    );
    return NextResponse.redirect(new URL("/unauthorized", request.url));
  }

  // ── Step 4: Pass user context to downstream handlers ──────────────────
  const response = NextResponse.next();
  response.headers.set("x-user-id", session.user.id);
  response.headers.set("x-user-role", userRole);
  return response;
}

function redirectToLogin(request: NextRequest) {
  const loginUrl = new URL("/login", request.url);
  loginUrl.searchParams.set("returnUrl", request.nextUrl.pathname);
  return NextResponse.redirect(loginUrl);
}
```

> 📖 **Docs**: [Next.js Middleware Matcher](https://nextjs.org/docs/app/building-your-application/routing/middleware#matching-paths)

## Layer 2 — Server Action Authorization

```typescript
// app/actions.ts
"use server";

import { headers, cookies } from "next/headers";
import { hasPermission, Permission, Role } from "@/lib/auth/permissions";

/**
 * Authorize a server action — call this at the top of every server action
 * that performs a mutation or accesses sensitive data.
 *
 * This is the second layer — middleware has already validated the route,
 * but server actions can be called directly (not just via page navigation).
 * Double-check authorization here.
 */
export async function authorize(
  permission: Permission,
  options?: { throwOnFail?: boolean }
): Promise<boolean> {
  const headersList = await headers();
  const userId = headersList.get("x-user-id");
  const userRole = headersList.get("x-user-role") as Role | null;

  if (!userId || !userRole) {
    if (options?.throwOnFail) throw new Error("Unauthorized — no user context");
    return false;
  }

  if (!hasPermission(userRole, permission)) {
    // Log security event
    console.warn(
      `[RBAC] User ${userId} (role: ${userRole}) attempted ${permission} — denied`
    );
    if (options?.throwOnFail) throw new Error(`Forbidden — missing permission: ${permission}`);
    return false;
  }

  return true;
}

/**
 * Example: Invoice deletion with full authorization
 */
export async function deleteInvoice(invoiceId: string) {
  // Layer 2a: Authenticate — user must be logged in
  const isAuthorized = await authorize("invoices:delete", { throwOnFail: false });
  if (!isAuthorized) {
    return { success: false, error: "Unauthorized" };
  }

  // Layer 2b: Additional business rule — user can only delete their own invoices
  // unless they have admin:access
  const headersList = await headers();
  const userRole = headersList.get("x-user-role") as Role;
  const userId = headersList.get("x-user-id");

  const invoice = await db.invoice.findUnique({
    where: { id: invoiceId },
    select: { userId: true },
  });

  if (!invoice) {
    return { success: false, error: "Invoice not found" };
  }

  // Editors can delete their own invoices, admins can delete any
  if (invoice.userId !== userId && !hasPermission(userRole, "admin:access")) {
    return { success: false, error: "Forbidden — not your invoice" };
  }

  // Proceed with deletion
  await db.invoice.delete({ where: { id: invoiceId } });
  return { success: true };
}

/**
 * Example: Bulk invoice update with granular permission check
 */
export async function bulkUpdateInvoiceStatus(
  invoiceIds: string[],
  newStatus: "draft" | "sent" | "paid"
) {
  // Only editors and admins can bulk update
  const isAuthorized = await authorize("invoices:write", { throwOnFail: true });

  // Editors can only update invoices they own; admins can update any
  const headersList = await headers();
  const userRole = headersList.get("x-user-role") as Role;
  const userId = headersList.get("x-user-id");

  const isAdmin = hasPermission(userRole, "admin:access");

  // Validate all invoices are accessible to this user
  const invoices = await db.invoice.findMany({
    where: { id: { in: invoiceIds } },
    select: { id: true, userId: true },
  });

  const ownInvoiceIds = invoices.filter((inv) => inv.userId === userId).map((inv) => inv.id);
  const otherInvoiceIds = invoices.filter((inv) => inv.userId !== userId).map((inv) => inv.id);

  if (!isAdmin && otherInvoiceIds.length > 0) {
    // Trying to modify invoices that aren't theirs — reject entirely
    // Never partial authorization for bulk operations
    return {
      success: false,
      error: `Cannot update ${otherInvoiceIds.length} invoices you don't own`,
    };
  }

  await db.invoice.updateMany({
    where: { id: { in: isAdmin ? invoiceIds : ownInvoiceIds } },
    data: { status: newStatus },
  });

  return {
    success: true,
    updatedCount: isAdmin ? invoiceIds.length : ownInvoiceIds.length,
  };
}
```

> 📖 **Docs**: [Next.js Server Actions](https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations)

## Layer 3 — UI Permission Gate

```typescript
// components/PermissionGate.tsx
"use client";

import { usePermission, Permission } from "@/hooks/usePermission";

/**
 * Renders children only if user has the required permission.
 * Use this to hide UI elements that the user cannot interact with.
 * This is the third layer — purely for UX, not security.
 *
 * Security is enforced in Layers 1 and 2. This prevents showing
 * buttons that would fail if clicked.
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

  if (!hasPermission) return <>{fallback}</>;
  return <>{children}</>;
}

/**
 * Wraps a loading skeleton while permission is being checked.
 * Prevents flash of unauthorized content during initial load.
 */
export function SecureBoundary({
  permission,
  children,
  fallback = null,
}: {
  permission: Permission;
  children: React.ReactNode;
  fallback?: React.ReactNode;
}) {
  const hasPermission = usePermission(permission);
  const isLoading = useAuthStore((state) => state.isLoading);

  if (isLoading) {
    return <Skeleton height={40} />;
  }

  if (!hasPermission) return <>{fallback}</>;
  return <>{children}</>;
}
```

### usage in components

```typescript
// components/InvoiceList.tsx
function InvoiceList({ invoices }: { invoices: Invoice[] }) {
  return (
    <div className="invoice-list">
      {invoices.map((invoice) => (
        <InvoiceRow key={invoice.id} invoice={invoice} />
      ))}
    </div>
  );
}

function InvoiceRow({ invoice }: { invoice: Invoice }) {
  return (
    <div className="invoice-row">
      <span>{invoice.number}</span>
      <span>{invoice.clientName}</span>
      <span>{invoice.totalAmount}</span>

      {/* Action buttons gated by permission */}
      <div className="actions">
        <PermissionGate permission="invoices:read">
          <button onClick={() => viewInvoice(invoice.id)}>View</button>
        </PermissionGate>

        <PermissionGate permission="invoices:write">
          <button onClick={() => editInvoice(invoice.id)}>Edit</button>
        </PermissionGate>

        {/* Delete is only visible to admins */}
        <PermissionGate
          permission="invoices:delete"
          fallback={<span className="muted">Only admins can delete</span>}
        >
          <button
            className="danger"
            onClick={() => confirmDelete(invoice.id)}
          >
            Delete
          </button>
        </PermissionGate>

        {/* Export only visible to editors and admins */}
        <PermissionGate permission="reports:export">
          <button onClick={() => exportInvoice(invoice.id)}>Export</button>
        </PermissionGate>
      </div>
    </div>
  );
}
```

## Permission Hooks — Client-Side Access Check

```typescript
// hooks/usePermission.ts
import { useMemo } from "react";
import { useAuthStore } from "@/stores/auth";
import { rolePermissionMap, Permission, Role } from "@/lib/auth/permissions";

/**
 * Check if the current user has a specific permission.
 * Use for conditional logic in components.
 *
 * ⚠️ This is for UI logic only — do not use for security decisions.
 * Security is enforced in middleware (Layer 1) and server actions (Layer 2).
 * This hook exists to conditionally render or enable UI elements.
 */
export function usePermission(permission: Permission): boolean {
  const user = useAuthStore((state) => state.user);

  return useMemo(() => {
    if (!user) return false;
    const perms = rolePermissionMap[user.role as Role];
    if (!perms) return false;
    return perms.has("*") || perms.has(permission);
  }, [user?.role, permission]);
}

/**
 * Check multiple permissions — ALL must be present.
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
 * Check any of the given permissions — ONE must be present.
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
```

## API Route Authorization — REST Endpoints

```typescript
// app/api/invoices/[id]/route.ts
import { NextRequest, NextResponse } from "next/server";
import { authorize, hasPermission } from "@/lib/auth/permissions";
import { Role } from "@/lib/auth/permissions";

/**
 * All API routes should validate authorization — not just page routes.
 * Middleware handles route-level access, but API routes need
 * permission-level access checks for fine-grained control.
 */
export async function GET(
  request: NextRequest,
  { params }: { params: Promise<{ id: string }> }
) {
  const { id } = await params;

  // Authorize: user must have invoices:read permission
  const isAuthorized = await authorize("invoices:read", { throwOnFail: false });
  if (!isAuthorized) {
    return NextResponse.json({ error: "Forbidden" }, { status: 403 });
  }

  const invoice = await db.invoice.findUnique({ where: { id } });
  if (!invoice) {
    return NextResponse.json({ error: "Not found" }, { status: 404 });
  }

  // Additional check: user can only read their own invoices unless admin
  const userRole = request.headers.get("x-user-role") as Role;
  const userId = request.headers.get("x-user-id");

  if (invoice.userId !== userId && !hasPermission(userRole, "admin:access")) {
    return NextResponse.json({ error: "Forbidden" }, { status: 403 });
  }

  return NextResponse.json(invoice);
}

export async function DELETE(
  request: NextRequest,
  { params }: { params: Promise<{ id: string }> }
) {
  const { id } = await params;

  // Authorize: user must have invoices:delete permission
  const isAuthorized = await authorize("invoices:delete", { throwOnFail: false });
  if (!isAuthorized) {
    return NextResponse.json({ error: "Forbidden" }, { status: 403 });
  }

  const invoice = await db.invoice.findUnique({ where: { id } });
  const userRole = request.headers.get("x-user-role") as Role;
  const userId = request.headers.get("x-user-id");

  if (invoice.userId !== userId && !hasPermission(userRole, "admin:access")) {
    return NextResponse.json({ error: "Cannot delete another user's invoice" }, { status: 403 });
  }

  await db.invoice.delete({ where: { id } });
  return NextResponse.json({ success: true });
}
```

## Key Insight

> **RBAC fails when authorization is a suggestion, not a requirement. Every server action, API route, and UI component that doesn't check permissions is a potential backdoor. The only safe approach is to assume every mutation is unauthorized until proven otherwise — check permissions in every entry point, not just at the route level.**

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Checking permissions only in UI | Server API is unprotected — attacker calls directly with valid session cookie | Always check permissions in server actions (Layer 2) — UI checks are for UX only |
| Superuser role without audit trail | `*` permission means all actions logged under same user ID | Require explicit permissions in audit logs, don't log `*` as a permission |
| Permission stored in JWT without validation | Attacker crafts JWT with `role: admin` — server trusts it | Always validate permissions server-side from DB or session, not from client-provided token |
| Bulk operations without per-item permission check | User with `invoices:write` for own invoices deletes ALL invoices | Check each item individually — reject if user lacks access to any item |
| Static role assignment without expiration | User role changed in DB but old token still has old permissions | Short token lifetimes (15 min), re-check role on refresh |
| Not logging authorization failures | Security team can't detect brute force or insider threat | Log all authorization failures with user ID, attempted permission, timestamp |
| Admin role too broad | Admin can do everything — single point of failure for all attacks | Consider granular admin roles (user-admin, invoice-admin, system-admin) |
| No guest/null role defined | Unauthenticated users fall through without explicit denial | Define a `guest` role with zero permissions — explicitly deny everything |
| Caching permission checks in memory | Permissions stale after DB update — user retains old access | Permission checks must read from session/DB, not in-memory cache |