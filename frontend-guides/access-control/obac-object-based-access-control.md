# OBAC — Object-Based Access Control

## What It Does

Object-Based Access Control (OBAC) extends RBAC/ABAC by controlling access at the **individual resource instance level**, not just at the resource type level. While RBAC answers "can editors access invoices?" (type-level), OBAC answers "can this specific user access this specific invoice (invoice #12345)?" (instance-level). OBAC evaluates ownership, ACLs (Access Control Lists), and explicit permission grants on per-resource basis — the finest granularity of authorization control.

## Why It Matters

```mermaid
flowchart TD
    A["RBAC Check: user.role === 'editor'"] --> B["✅ PASS — editor has invoices:write"]
    B --> C["BUT: User is trying to access Invoice #12345"]
    C --> D["OBAC Check: Is user the owner of Invoice #12345?"]
    D --> E["No — Invoice #12345 belongs to another user"]
    E --> F["❌ OBAC DENIED — instance-level access denied"]

    G["RBAC Check: user.role === 'viewer'"] --> H["✅ PASS — viewer has invoices:read"]
    H --> I["User is trying to access Invoice #12345"]
    I --> J["OBAC Check: Is user the owner OR collaborator?"]
    J --> K["Yes — user is a collaborator on Invoice #12345"]
    K --> L["✅ OBAC ALLOWED — instance-level access granted"]

    style F fill:#ffcccc
    style L fill:#ccffcc
```

**RBAC/ABAC alone:**
- "editor" role has `invoices:write` → can write ALL invoices → data breach risk
- ABAC with `{ ownerId: user.id }` works but requires attribute matching per query

**OBAC:**
- Explicit ACL entry: `(user: alice, invoice: #12345, permission: write)` → per-instance grant
- Ownership check: `invoice.ownerId === user.id` → direct instance access
- Collaborator list: `invoice.collaborators[]` includes `user.id` → shared access

## OBAC vs RBAC vs ABAC — When to Use Which

```mermaid
flowchart TD
    A["Authorization Scope?"] --> B
    B --> C{"Level"}
    C -->|"Role (admin, editor, viewer)"| D["RBAC"]
    C -->|"Role + Attributes (department, time, location)"| E["ABAC"]
    C -->|"Role + Attributes + Specific Resource Instance"| F["OBAC"]
    C -->|"Relationship Graph (owner, collaborator, org)"| G["ReBAC"]
    C -->|"External Policy File (OPA, Casbin)"| H["PBAC"]

    D --> I["Simple orgs, role-based only"]
    E --> J["Context-aware decisions,<br/>geo/time/restrictions"]
    F --> K["Multi-tenant apps,<br/>resource-level sharing,<br/>ACL per instance"]
    G --> L["Social sharing,<br/>GitHub-like permissions,<br/>org hierarchies"]
    H --> M["Compliance-heavy,<br/>non-engineer policy editing,<br/>dynamic rules"]

    style F fill:#e8f5e9
```

| Model | Scope | Use When |
|---|---|---|
| **RBAC** | Role-level | Simple roles; no instance differentiation |
| **ABAC** | Role + Attributes | Context-based (time, location, clearance) |
| **OBAC** | Instance-level | Per-resource ACLs, ownership, collaborator lists |
| **ReBAC** | Relationship graph | Social/org hierarchies, transitive access |
| **PBAC** | Policy files | Externalized rules, audit by non-engineers |

## OBAC Architecture

```mermaid
flowchart LR
    A["Access Request<br/>user: alice, resource: invoice#123"] --> B["OBAC Engine"]
    B --> C["Check ACL Table<br/>(alice, invoice#123, write)?"]
    B --> D["Check Ownership<br/>invoice.ownerId === alice?"]
    B --> E["Check Collaborators<br/>invoice.collaborators.includes(alice)?"]
    B --> F["Check Inherited<br/>from group/org permissions"]
    C --> G["Any match?"]
    D --> G
    E --> G
    F --> G
    G --> H["Decision: ALLOW or DENY"]
```

## OBAC Data Model

```typescript
// lib/auth/obac/types.ts

/**
 * OBAC Permission — a direct grant of a permission on a specific resource instance.
 * Stored in an Access Control List (ACL) table.
 */
export interface ObjectPermission {
  id: string;
  subjectId: string;        // User or group ID
  subjectType: "user" | "group";
  objectId: string;          // Resource instance ID (e.g., invoice-123)
  objectType: string;        // Resource type (e.g., "invoice")
  permission: Permission;     // read | write | delete | admin
  grantedBy: string;         // User ID who granted this
  grantedAt: Date;
  expiresAt?: Date;
  conditions?: PermissionConditions; // Optional conditions on the grant
}

export type Permission = "read" | "write" | "delete" | "admin" | "comment";

export interface PermissionConditions {
  // Time-based restriction: only valid during these hours
  validFrom?: string;        // "09:00"
  validUntil?: string;        // "18:00"
  validDays?: ("Mon" | "Tue" | "Wed" | "Thu" | "Fri" | "Sat" | "Sun")[];
  // IP-based restriction
  allowedIpRanges?: string[];
  // Custom metadata conditions
  metadataFilter?: Record<string, string>;
}

/**
 * Resource with OBAC metadata.
 * The resource itself carries its ACL-relevant attributes.
 */
export interface ResourceWithACL {
  id: string;
  type: string;
  ownerId: string;
  ownerType: "user" | "group" | "org";
  isPublic: boolean;         // Public resources bypass OBAC checks
  sensitivity: "low" | "medium" | "high" | "critical";
  collaborators: CollaboratorEntry[];
  tags: string[];
}

export interface CollaboratorEntry {
  userId: string;
  permission: Permission;
  addedAt: Date;
  addedBy: string;
}
```

## Database Schema — ACL Table

```sql
-- Core ACL: per-instance permissions
CREATE TABLE object_permissions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  subject_id UUID NOT NULL REFERENCES users(id),
  subject_type TEXT NOT NULL CHECK (subject_type IN ('user', 'group')),
  object_id UUID NOT NULL,                              -- Resource instance ID
  object_type TEXT NOT NULL,                             -- Resource type
  permission TEXT NOT NULL CHECK (permission IN ('read', 'write', 'delete', 'admin', 'comment')),
  granted_by UUID REFERENCES users(id),
  granted_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  expires_at TIMESTAMPTZ,

  -- Unique constraint: no duplicate grants
  UNIQUE (subject_id, subject_type, object_id, object_type, permission)
);

-- Index for fast lookup by object
CREATE INDEX idx_object_permissions_object
  ON object_permissions(object_id, object_type);

-- Index for fast lookup by subject
CREATE INDEX idx_object_permissions_subject
  ON object_permissions(subject_id, subject_type);

-- Collaborators stored on the resource (denormalized for performance)
CREATE TABLE resource_collaborators (
  resource_id UUID NOT NULL,
  resource_type TEXT NOT NULL,
  user_id UUID NOT NULL REFERENCES users(id),
  permission TEXT NOT NULL CHECK (permission IN ('read', 'write', 'delete', 'admin', 'comment')),
  added_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  added_by UUID REFERENCES users(id),
  PRIMARY KEY (resource_id, resource_type, user_id)
);

CREATE INDEX idx_collaborators_user ON resource_collaborators(user_id);
```

## OBAC Engine — Permission Resolution

```typescript
// lib/auth/obac/engine.ts
import { db } from "@/lib/db";

/**
 * OBAC permission resolver.
 * Checks instance-level permissions from:
 * 1. Direct ACL entries (object_permissions table)
 * 2. Resource owner check (resource.ownerId === subjectId)
 * 3. Collaborator list (resource.collaborators includes subjectId)
 * 4. Inherited group/org permissions
 */
export async function hasObjectPermission(
  subjectId: string,
  objectId: string,
  objectType: string,
  requiredPermission: Permission
): Promise<boolean> {
  const now = new Date();

  // ── Step 1: Check ACL table ────────────────────────────────────────────
  const aclEntry = await db.objectPermissions.findFirst({
    where: {
      subjectId,
      objectId,
      objectType,
      permission: requiredPermission,
      OR: [
        { expiresAt: null },
        { expiresAt: { gt: now } },
      ],
    },
  });
  if (aclEntry) return true;

  // ── Step 2: Check resource ownership ───────────────────────────────────
  const resource = await db[objectType].findUnique({
    where: { id: objectId },
    select: { ownerId: true, ownerType: true },
  });
  if (resource?.ownerId === subjectId) return true;

  // ── Step 3: Check collaborator list ───────────────────────────────────
  const collaborator = await db.resourceCollaborators.findFirst({
    where: {
      resourceId: objectId,
      resourceType: objectType,
      userId: subjectId,
      permission: requiredPermission,
    },
  });
  if (collaborator) return true;

  // ── Step 4: Check group memberships ───────────────────────────────────
  const groupMemberships = await db.groupMembership.findMany({
    where: { userId: subjectId },
    select: { groupId: true },
  });
  const groupIds = groupMemberships.map((m) => m.groupId);

  if (groupIds.length > 0) {
    const groupAclEntry = await db.objectPermissions.findFirst({
      where: {
        subjectId: { in: groupIds },
        subjectType: "group",
        objectId,
        objectType,
        permission: requiredPermission,
        OR: [
          { expiresAt: null },
          { expiresAt: { gt: now } },
        ],
      },
    });
    if (groupAclEntry) return true;
  }

  // ── Step 5: Check public flag ──────────────────────────────────────────
  if (resource && (resource as any).isPublic && requiredPermission === "read") {
    return true;
  }

  return false;
}

/**
 * Get all permissions a user has on a specific resource instance.
 */
export async function getObjectPermissions(
  subjectId: string,
  objectId: string,
  objectType: string
): Promise<Permission[]> {
  const permissions = new Set<Permission>();

  // ACL entries
  const acls = await db.objectPermissions.findMany({
    where: { subjectId, objectId, objectType },
  });
  acls.forEach((a) => permissions.add(a.permission as Permission));

  // Owner
  const resource = await db[objectType].findUnique({
    where: { id: objectId },
    select: { ownerId: true },
  });
  if (resource?.ownerId === subjectId) {
    permissions.add("read");
    permissions.add("write");
    permissions.add("delete");
    permissions.add("admin");
  }

  // Collaborators
  const collabs = await db.resourceCollaborators.findMany({
    where: { resourceId: objectId, resourceType: objectType, userId: subjectId },
  });
  collabs.forEach((c) => permissions.add(c.permission as Permission));

  return Array.from(permissions);
}
```

## OBAC + RBAC — Combined Enforcement

```typescript
// lib/auth/obac/rbac+obac.ts
import { hasPermission, type Permission as RBACPermission } from "@/lib/auth/permissions";
import { hasObjectPermission, type Permission as OBACPermission } from "@/lib/auth/obac/engine";

/**
 * Combined RBAC + OBAC authorization.
 *
 * Flow:
 * 1. RBAC checks if the user's role has the base permission on the resource type
 *    e.g., "can editors write invoices at all?"
 * 2. If RBAC passes, OBAC checks if the user has instance-level access
 *    e.g., "can this editor write THIS specific invoice?"
 *
 * Both must pass.
 */
export async function authorizeWithRBACAndOBAC(
  subjectId: string,
  subjectRole: string,
  objectId: string,
  objectType: string,
  requiredRBACPermission: RBACPermission,
  requiredOBACPermission: OBACPermission
): Promise<{ allowed: boolean; reason: string }> {
  // ── Step 1: RBAC — does the role have the base permission? ───────────────
  if (!hasPermission(subjectRole as any, requiredRBACPermission)) {
    return {
      allowed: false,
      reason: `[RBAC] Role ${subjectRole} lacks ${requiredRBACPermission}`,
    };
  }

  // ── Step 2: OBAC — does the user have instance-level access? ────────────
  const hasOBAC = await hasObjectPermission(
    subjectId,
    objectId,
    objectType,
    requiredOBACPermission
  );

  if (!hasOBAC) {
    return {
      allowed: false,
      reason: `[OBAC] User ${subjectId} lacks ${requiredOBACPermission} on ${objectType}:${objectId}`,
    };
  }

  return { allowed: true, reason: "RBAC + OBAC authorized" };
}
```

## Granting and Revoking Instance Permissions

```typescript
// lib/auth/obac/grant.ts
/**
 * Grant a user permission on a specific resource instance.
 * Used for explicit sharing (e.g., "Share this invoice with Alice").
 */
export async function grantObjectPermission(
  granterId: string,
  objectId: string,
  objectType: string,
  targetUserId: string,
  permission: Permission,
  options?: { expiresAt?: Date; notify?: boolean }
): Promise<void> {
  // Verify granter has admin or owner permission on the resource
  const canGrant = await hasObjectPermission(granterId, objectId, objectType, "admin");
  if (!canGrant) {
    const isOwner = await isResourceOwner(granterId, objectId, objectType);
    if (!isOwner) {
      throw new Error("Forbidden — cannot grant access to this resource");
    }
  }

  // Create or update ACL entry
  await db.objectPermissions.upsert({
    where: {
      subjectId_subjectType_objectId_objectType_permission: {
        subjectId: targetUserId,
        subjectType: "user",
        objectId,
        objectType,
        permission,
      },
    },
    create: {
      subjectId: targetUserId,
      subjectType: "user",
      objectId,
      objectType,
      permission,
      grantedBy: granterId,
      grantedAt: new Date(),
      expiresAt: options?.expiresAt,
    },
    update: {
      grantedBy: granterId,
      grantedAt: new Date(),
      expiresAt: options?.expiresAt,
    },
  });

  // Also add to collaborator list (denormalized for fast lookup)
  await db.resourceCollaborators.upsert({
    where: {
      resourceId_resourceType_userId: {
        resourceId: objectId,
        resourceType: objectType,
        userId: targetUserId,
      },
    },
    create: {
      resourceId: objectId,
      resourceType: objectType,
      userId: targetUserId,
      permission,
      addedBy: granterId,
      addedAt: new Date(),
    },
    update: {
      permission,
      addedBy: granterId,
      addedAt: new Date(),
    },
  });

  // Send notification (async)
  if (options?.notify) {
    await notifyUser(targetUserId, {
      type: "resource_shared",
      resourceId: objectId,
      resourceType: objectType,
      permission,
      sharedBy: granterId,
    });
  }

  // Audit log
  await auditLog.create({
    action: "grantObjectPermission",
    userId: granterId,
    targetUserId,
    resourceId: objectId,
    resourceType: objectType,
    permission,
  });
}

/**
 * Revoke a user's permission on a specific resource instance.
 */
export async function revokeObjectPermission(
  revokerId: string,
  objectId: string,
  objectType: string,
  targetUserId: string
): Promise<void> {
  const canRevoke = await hasObjectPermission(revokerId, objectId, objectType, "admin");
  if (!canRevoke) {
    throw new Error("Forbidden — cannot revoke access to this resource");
  }

  await db.objectPermissions.deleteMany({
    where: {
      subjectId: targetUserId,
      objectId,
      objectType,
    },
  });

  await db.resourceCollaborators.deleteMany({
    where: {
      resourceId: objectId,
      resourceType: objectType,
      userId: targetUserId,
    },
  });
}
```

## OBAC in Next.js API Route

```typescript
// app/api/invoices/[id]/route.ts
import { NextRequest, NextResponse } from "next/server";
import { hasObjectPermission } from "@/lib/auth/obac/engine";
import { authorizeWithRBACAndOBAC } from "@/lib/auth/obac/rbac+obac";
import type { Permission as RBACPermission } from "@/lib/auth/permissions";
import type { Permission as OBACPermission } from "@/lib/auth/obac/engine";

export async function GET(
  request: NextRequest,
  { params }: { params: Promise<{ id: string }> }
) {
  const userId = request.headers.get("x-user-id");
  const userRole = request.headers.get("x-user-role") as string;
  const { id } = await params;

  if (!userId) {
    return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
  }

  // Combined RBAC + OBAC check
  const { allowed, reason } = await authorizeWithRBACAndOBAC(
    userId,
    userRole,
    id,
    "invoice",
    "invoices:read" as RBACPermission,
    "read" as OBACPermission
  );

  if (!allowed) {
    await auditLog.create({
      action: "readInvoice",
      userId,
      resourceId: id,
      decision: "deny",
      reason,
    });
    return NextResponse.json({ error: "Forbidden" }, { status: 403 });
  }

  const invoice = await db.invoice.findUnique({ where: { id } });

  return NextResponse.json(invoice);
}

export async function DELETE(
  request: NextRequest,
  { params }: { params: Promise<{ id: string }> }
) {
  const userId = request.headers.get("x-user-id");
  const userRole = request.headers.get("x-user-role") as string;
  const { id } = await params;

  if (!userId) {
    return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
  }

  const { allowed, reason } = await authorizeWithRBACAndOBAC(
    userId,
    userRole,
    id,
    "invoice",
    "invoices:delete" as RBACPermission,
    "delete" as OBACPermission
  );

  if (!allowed) {
    return NextResponse.json({ error: "Forbidden" }, { status: 403 });
  }

  await db.invoice.delete({ where: { id } });

  return NextResponse.json({ success: true });
}
```

## Instance-Level Bulk Operations

```typescript
// lib/auth/obac/bulk.ts
/**
 * Filter a list of resource IDs to only those the user has permission to access.
 * Used for bulk operations where some resources may be inaccessible.
 */
export async function filterAccessibleResources(
  subjectId: string,
  subjectRole: string,
  resourceIds: string[],
  resourceType: string,
  permission: Permission
): Promise<string[]> {
  const accessible: string[] = [];

  for (const resourceId of resourceIds) {
    const { allowed } = await authorizeWithRBACAndOBAC(
      subjectId,
      subjectRole,
      resourceId,
      resourceType,
      "invoices:read" as any,
      permission
    );
    if (allowed) {
      accessible.push(resourceId);
    }
  }

  return accessible;
}

/**
 * Bulk delete with OBAC — only deletes resources the user has delete permission on.
 * Returns which resources were deleted and which were skipped.
 */
export async function bulkDeleteInvoices(
  subjectId: string,
  subjectRole: string,
  invoiceIds: string[]
): Promise<{ deleted: string[]; skipped: string[]; errors: string[] }> {
  const deleted: string[] = [];
  const skipped: string[] = [];
  const errors: string[] = [];

  for (const invoiceId of invoiceIds) {
    try {
      const { allowed } = await authorizeWithRBACAndOBAC(
        subjectId,
        subjectRole,
        invoiceId,
        "invoice",
        "invoices:delete" as any,
        "delete"
      );

      if (!allowed) {
        skipped.push(invoiceId);
        continue;
      }

      await db.invoice.delete({ where: { id: invoiceId } });
      deleted.push(invoiceId);
    } catch (err) {
      errors.push(`Failed to delete ${invoiceId}: ${err}`);
    }
  }

  return { deleted, skipped, errors };
}
```

## OBAC with Time-Limited Access

```typescript
// lib/auth/obac/time-limited.ts
/**
 * Grant time-limited access to a resource.
 * Used for temporary sharing, time-sensitive collaboration.
 */
export async function grantTemporaryAccess(
  granterId: string,
  objectId: string,
  objectType: string,
  targetUserId: string,
  permission: Permission,
  durationMinutes: number
): Promise<void> {
  const expiresAt = new Date(Date.now() + durationMinutes * 60 * 1000);

  await grantObjectPermission(granterId, objectId, objectType, targetUserId, permission, {
    expiresAt,
    notify: true,
  });
}

/**
 * Check permission with time conditions.
 * If the ACL entry has validFrom/validUntil, check current time.
 */
export async function hasObjectPermissionWithTimeCheck(
  subjectId: string,
  objectId: string,
  objectType: string,
  requiredPermission: Permission
): Promise<boolean> {
  const aclEntry = await db.objectPermissions.findFirst({
    where: { subjectId, objectId, objectType, permission: requiredPermission },
  });

  if (!aclEntry) return false;

  // Check time conditions on the ACL entry
  if (aclEntry.expiresAt && aclEntry.expiresAt < new Date()) {
    return false; // Expired
  }

  // Check validFrom/validUntil time window
  const conditions = aclEntry.conditions as PermissionConditions | null;
  if (conditions?.validFrom && conditions?.validUntil) {
    const now = new Date();
    const currentHour = now.getHours();
    const currentDay = ["Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat"][now.getDay()];

    const [fromH, fromM] = conditions.validFrom.split(":").map(Number);
    const [untilH, untilM] = conditions.validUntil.split(":").map(Number);
    const currentMinutes = currentHour * 60 + now.getMinutes();
    const fromMinutes = fromH * 60 + fromM;
    const untilMinutes = untilH * 60 + untilM;

    if (currentMinutes < fromMinutes || currentMinutes > untilMinutes) {
      return false;
    }

    if (conditions.validDays && !conditions.validDays.includes(currentDay as any)) {
      return false;
    }
  }

  return true;
}
```

## Key Insight

> **OBAC is the final layer of authorization precision — when RBAC says "editors can write invoices" and ABAC says "editors in the finance department can write invoices," OBAC says "this specific editor can write this specific invoice." The combination of all three (RBAC for base permission, ABAC for contextual constraints, OBAC for instance-level grants) provides the most complete authorization model for enterprise applications.**

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| OBAC without RBAC baseline | Every request hits the database for instance-level checks | Always check RBAC first: does the role have the base permission? |
| Storing ACL entries without expiry | Temporary sharing becomes permanent | Always set `expiresAt` for time-limited grants; run cleanup jobs |
| Checking OBAC on every request (no caching) | N database queries per request → slow authorization | Cache OBAC decisions with 60s TTL; invalidate on ACL change |
| Bulk operations bypassing OBAC | `DELETE /invoices?ids=1,2,3` deletes all without per-instance check | Filter by accessible IDs first, then delete |
| Not auditing OBAC decisions | Can't trace who accessed what resource | Log every hasObjectPermission call: subject, object, decision |
| Using OBAC for simple role checks | Over-engineering when RBAC would suffice | Use RBAC for role-based; OBAC only when instance-level granularity needed |
| Allowing anyone to grant OBAC permissions | Users share resources they don't own | Always check granter has `admin` or `owner` permission before creating ACL entry |
| Not cleaning up deleted resources' ACL entries | Orphaned ACL rows accumulate | Run cleanup job when resource is deleted: `DELETE FROM object_permissions WHERE object_id = ?` |
| Mixing OBAC with ReBAC without clear boundary | Unclear which system governs which access | Document: OBAC for direct grants/ACLs; ReBAC for relationship-based (org/team) |