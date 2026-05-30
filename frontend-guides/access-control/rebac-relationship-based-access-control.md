# ReBAC — Relationship-Based Access Control

## What It Does

Relationship-Based Access Control (ReBAC) determines access based on the relationships between the subject and the resource — not just roles or attributes. A user can access a document if they are the owner, a collaborator, a member of the same organization, or have a specific relationship with that document. ReBAC naturally models social/organizational hierarchies: Google Drive sharing, GitHub repo access, and organizational charts all use relationship-based permissions.

## Why It Matters

```mermaid
flowchart TD
    A["User: Alice (alice@acme.com)"] --> B["Document: Q4 Budget.xlsx"]
    B --> C{"What relationships connect Alice to this document?"}
    C --> D["Alice is the OWNER<br/>✅ Full access"]
    C --> E["Alice is a COLLABORATOR<br/>✅ Read + write"]
    C --> F["Alice is VIEWER (shared by Bob)<br/>✅ Read only"]
    C --> G["Alice is NOT related to this doc<br/>❌ No access"]

    H["GitHub Organization: acme-corp"]
    H --> I["Repository: frontend-app"]
    I --> J["Alice is OWNER of org<br/>✅ Admin access to repo"]
    I --> K["Alice is MEMBER of team: devs<br/>✅ Read + write to repo"]
    I --> L["Alice has no relationship<br/>❌ No access"]

    style G fill:#ffcccc
    style L fill:#ffcccc
    style D fill:#ccffcc
    style E fill:#ccffcc
    style F fill:#ccffcc
```

**RBAC cannot express:**
- "User A can access document X if User A is a collaborator on document X"
- "User B can access project Y if User B is a member of the organization that owns project Y"
- "User C can access report Z if User C is the manager of the person who created report Z"

**ReBAC can express all of these** by storing and traversing relationship graphs.

## ReBAC Core Concepts

```mermaid
flowchart LR
    A["Subject"] -->|"OWNS"| B["Resource"]
    A -->|"COLLABORATES_WITH"| B
    A -->|"MEMBER_OF"| C["Organization"]
    C -->|"OWNS"| B
    D["Organization"] -->|"HAS_TEAM"| E["Team"]
    E -->|"MEMBER_OF"| A

    style A fill:#e3f2fd
    style B fill:#e8f5e9
    style E fill:#fff3e0
```

## Relationship Types

```typescript
// lib/auth/rebac/types.ts
/**
 * ReBAC relationship model.
 * Relationships are stored as tuples: (subject, relation, object)
 *
 * Examples:
 * - ("alice", "owner", "doc-123")
 * - ("alice", "viewer", "doc-456")
 * - ("team-devs", "member", "org-acme")
 * - ("org-acme", "owner", "repo-frontend")
 */
export type Relation =
  | "owner"
  | "editor"
  | "viewer"
  | "commenter"
  | "collaborator"
  | "member"
  | "admin"
  | "manager"
  | "parent"
  | "viewer_group";

export interface Relationship {
  subjectId: string;        // User ID or group ID
  subjectType: "user" | "group" | "service_account";
  relation: Relation;
  objectId: string;         // Resource ID
  objectType: string;       // "document" | "folder" | "repo" | "org" | "team"
  grantedBy: string;        // User ID who granted this relationship
  grantedAt: Date;
  expiresAt?: Date;          // Optional time-based expiry
}

/**
 * Check if a relationship grants a permission.
 * This is the core primitive for ReBAC — traverse the graph to determine access.
 */
export interface PermissionCheck {
  subjectId: string;
  permission: string;       // "read" | "write" | "delete" | "admin"
  objectId: string;
  objectType: string;
}
```

## Relationship Storage — Database Schema

```sql
-- Core relationships table
CREATE TABLE relationships (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  subject_id UUID NOT NULL REFERENCES users(id),
  subject_type TEXT NOT NULL CHECK (subject_type IN ('user', 'group', 'service_account')),
  relation TEXT NOT NULL CHECK (relation IN (
    'owner', 'editor', 'viewer', 'commenter',
    'collaborator', 'member', 'admin', 'manager',
    'parent', 'viewer_group'
  )),
  object_id UUID NOT NULL,
  object_type TEXT NOT NULL CHECK (object_type IN ('document', 'folder', 'org', 'team', 'repo')),
  granted_by UUID REFERENCES users(id),
  granted_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  expires_at TIMESTAMPTZ,
  UNIQUE (subject_id, subject_type, relation, object_id, object_type)
);

-- Index for fast lookups
CREATE INDEX idx_relationships_subject ON relationships(subject_id, subject_type);
CREATE INDEX idx_relationships_object ON relationships(object_id, object_type);
CREATE INDEX idx_relationships_relation ON relationships(relation);

-- Hierarchical relationships (org → team → member)
CREATE TABLE org_membership (
  user_id UUID REFERENCES users(id),
  org_id UUID REFERENCES organizations(id),
  role TEXT NOT NULL DEFAULT 'member',
  joined_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  PRIMARY KEY (user_id, org_id)
);

CREATE TABLE team_membership (
  user_id UUID REFERENCES users(id),
  team_id UUID REFERENCES teams(id),
  joined_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  PRIMARY KEY (user_id, team_id)
);
```

## ReBAC Permission Resolution — Graph Traversal

```typescript
// lib/auth/rebac/resolve.ts
import { db } from "@/lib/db";

/**
 * ReBAC permission resolver.
 * Traverses the relationship graph to determine if a subject has a permission on an object.
 *
 * Permission inheritance:
 * - owner → all permissions
 * - editor → read, write, comment
 * - viewer → read only
 * - org_member → read on all org resources
 * - team_member → read/write on team resources
 */
export type Permission = "read" | "write" | "delete" | "admin" | "comment";

const PERMISSION_HIERARCHY: Record<Relation, Permission[]> = {
  owner: ["read", "write", "delete", "admin", "comment"],
  admin: ["read", "write", "delete", "admin", "comment"],
  editor: ["read", "write", "comment"],
  collaborator: ["read", "write", "comment"],
  commenter: ["read", "comment"],
  viewer: ["read"],
  viewer_group: ["read"],
  member: ["read"],
  manager: ["read", "write", "admin", "comment"],
  parent: ["read", "write", "delete", "admin", "comment"],
};

/**
 * Check if a subject has a specific permission on an object.
 * Traverses: direct relationships → group memberships → org membership → parent resources.
 */
export async function hasPermission(
  subjectId: string,
  objectId: string,
  requiredPermission: Permission
): Promise<boolean> {
  // ── Step 1: Direct relationship ───────────────────────────────────────
  const directRelation = await findDirectRelation(subjectId, objectId);
  if (directRelation && permissionImplies(directRelation, requiredPermission)) {
    return true;
  }

  // ── Step 2: Check group memberships ───────────────────────────────────
  const groupIds = await getGroupsForUser(subjectId);
  for (const groupId of groupIds) {
    const groupRelation = await findDirectRelation(groupId, objectId);
    if (groupRelation && permissionImplies(groupRelation, requiredPermission)) {
      return true;
    }
  }

  // ── Step 3: Check org membership (org owns the resource) ───────────────
  const userOrgs = await getOrgsForUser(subjectId);
  for (const orgId of userOrgs) {
    const orgOwnsResource = await db.relationships.findFirst({
      where: {
        subjectId: orgId,
        subjectType: "group", // orgs are treated as groups
        relation: "owner",
        objectId: objectId,
      },
    });
    if (orgOwnsResource && permissionImplies("member", requiredPermission)) {
      return true;
    }
  }

  // ── Step 4: Check team membership ──────────────────────────────────────
  const userTeams = await getTeamsForUser(subjectId);
  for (const teamId of userTeams) {
    const teamRelation = await findDirectRelation(teamId, objectId);
    if (teamRelation && permissionImplies(teamRelation, requiredPermission)) {
      return true;
    }
  }

  // ── Step 5: Check parent resource permissions ─────────────────────────
  // If user has access to parent folder, they have access to child resources
  const parentId = await getParentResourceId(objectId);
  if (parentId) {
    return hasPermission(subjectId, parentId, requiredPermission);
  }

  return false;
}

function permissionImplies(relation: Relation, permission: Permission): boolean {
  const allowed = PERMISSION_HIERARCHY[relation] ?? [];
  return allowed.includes(permission);
}

async function findDirectRelation(
  subjectId: string,
  objectId: string
): Promise<Relation | null> {
  const rel = await db.relationships.findFirst({
    where: {
      subjectId,
      objectId,
      expiresAt: { gt: new Date() }, // Not expired
    },
    orderBy: { grantedAt: "desc" },  // Most recent grant wins
  });
  return rel?.relation ?? null;
}

async function getGroupsForUser(userId: string): Promise<string[]> {
  const memberships = await db.groupMembership.findMany({
    where: { userId },
    include: { group: { select: { id: true } } },
  });
  return memberships.map((m) => m.group.id);
}

async function getOrgsForUser(userId: string): Promise<string[]> {
  const memberships = await db.orgMembership.findMany({
    where: { userId },
    include: { org: { select: { id: true } } },
  });
  return memberships.map((m) => m.org.id);
}

async function getTeamsForUser(userId: string): Promise<string[]> {
  const memberships = await db.teamMembership.findMany({
    where: { userId },
    include: { team: { select: { id: true } } },
  });
  return memberships.map((m) => m.team.id);
}

async function getParentResourceId(resourceId: string): Promise<string | null> {
  const resource = await db.document.findUnique({
    where: { id: resourceId },
    select: { parentId: true },
  });
  return resource?.parentId ?? null;
}
```

> 📖 **Docs**: [Google Zanzibar](https://research.google/pubs/arizona-state-university-and-google-inc/) (ReBAC system used by Google) · [OpenZiti ReBAC](https://openziti.io/blog/rebac/)

## ReBAC in Next.js — API Authorization

```typescript
// app/api/documents/[id]/route.ts
import { NextRequest, NextResponse } from "next/server";
import { hasPermission, type Permission } from "@/lib/auth/rebac/resolve";

/**
 * ReBAC-authorized API route.
 * Checks relationship-based permissions before returning data.
 */
export async function GET(
  request: NextRequest,
  { params }: { params: Promise<{ id: string }> }
) {
  const userId = request.headers.get("x-user-id");
  const { id } = await params;

  if (!userId) {
    return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
  }

  // ── ReBAC Permission Check ────────────────────────────────────────────────
  const canRead = await hasPermission(userId, id, "read");

  if (!canRead) {
    // Log unauthorized access attempt
    await auditLog.create({
      action: "readDocument",
      userId,
      resourceId: id,
      decision: "deny",
      reason: "No relationship granting read access",
    });

    return NextResponse.json({ error: "Forbidden" }, { status: 403 });
  }

  // ── Fetch document (user has read permission) ─────────────────────────
  const document = await db.document.findUnique({ where: { id } });

  return NextResponse.json(document);
}

export async function DELETE(
  request: NextRequest,
  { params }: { params: Promise<{ id: string }> }
) {
  const userId = request.headers.get("x-user-id");
  const { id } = await params;

  if (!userId) {
    return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
  }

  // ── ReBAC: only owner or admin can delete ─────────────────────────────
  const canDelete = await hasPermission(userId, id, "delete");

  if (!canDelete) {
    return NextResponse.json({ error: "Forbidden" }, { status: 403 });
  }

  await db.document.delete({ where: { id } });

  return NextResponse.json({ success: true });
}
```

## Sharing — Granting Relationships

```typescript
// lib/auth/rebac/share.ts
/**
 * Grant a relationship (share a resource).
 * This is how ReBAC permissions are created.
 */
export async function shareResource(
  sharerUserId: string,
  objectId: string,
  targetSubjectId: string,
  targetSubjectType: "user" | "group",
  relation: Relation,
  options?: { expiresAt?: Date; notify?: boolean }
): Promise<void> {
  // ── Verify sharer has admin/owner permission ────────────────────────────
  const canShare = await hasPermission(sharerUserId, objectId, "admin");
  if (!canShare) {
    throw new Error("Forbidden — cannot share this resource");
  }

  // ── Create the relationship ────────────────────────────────────────────
  await db.relationships.create({
    data: {
      subjectId: targetSubjectId,
      subjectType: targetSubjectType,
      relation,
      objectId,
      objectType: "document",
      grantedBy: sharerUserId,
      grantedAt: new Date(),
      expiresAt: options?.expiresAt,
    },
  });

  // ── Send notification (async) ──────────────────────────────────────────
  if (options?.notify) {
    await notifyUser(targetSubjectId, {
      type: "resource_shared",
      objectId,
      sharedBy: sharerUserId,
      relation,
    });
  }

  // ── Audit log ───────────────────────────────────────────────────────────
  await auditLog.create({
    action: "shareResource",
    userId: sharerUserId,
    resourceId: objectId,
    targetSubjectId,
    relation,
  });
}

/**
 * Revoke a relationship (unshare).
 */
export async function revokeAccess(
  revokerUserId: string,
  objectId: string,
  targetSubjectId: string
): Promise<void> {
  const canRevoke = await hasPermission(revokerUserId, objectId, "admin");
  if (!canRevoke) {
    throw new Error("Forbidden — cannot revoke access to this resource");
  }

  await db.relationships.deleteMany({
    where: {
      subjectId: targetSubjectId,
      objectId,
    },
  });
}
```

## Organization Hierarchy — Inheritance

```mermaid
flowchart TD
    A["Organization: acme.com"] -->|"OWNS"| B["Repository: frontend-app"]
    A -->|"OWNS"| C["Repository: backend-api"]
    A -->|"HAS_TEAM"| D["Team: frontend-devs"]
    A -->|"HAS_TEAM"| E["Team: backend-devs"]

    D -->|"MEMBER_OF"| F["Alice (frontend-dev lead)"]
    E -->|"MEMBER_OF"| G["Bob (backend-dev lead)"]
    A -->|"MEMBER_OF"| F
    A -->|"MEMBER_OF"| G

    F -->|"ADMIN on team"| D
    G -->|"ADMIN on team"| E

    F -->|"READ on repo"| B
    G -->|"READ on repo"| C

    F -->|"ADMIN on repo"| B
    G -->|"ADMIN on repo"| C

    style A fill:#e3f2fd
    style D fill:#fff3e0
    style F fill:#e8f5e9
```

```typescript
// lib/auth/rebac/org-hierarchy.ts
/**
 * Resolve org-level permissions.
 * If a user is an org admin, they have admin access to all resources in the org.
 * If a user is an org member, they have read access to all org resources.
 */
export async function getOrgRole(userId: string, orgId: string): Promise<string | null> {
  const membership = await db.orgMembership.findUnique({
    where: { userId_orgId: { userId, orgId } },
  });
  return membership?.role ?? null;
}

export async function hasOrgPermission(
  userId: string,
  orgId: string,
  resourceId: string,
  requiredPermission: Permission
): Promise<boolean> {
  const orgRole = await getOrgRole(userId, orgId);
  if (!orgRole) return false;

  // Org admin has full access to everything in the org
  if (orgRole === "owner" || orgRole === "admin") {
    return true;
  }

  // Org member has read access to all org resources
  if (orgRole === "member" && requiredPermission === "read") {
    // Verify resource belongs to this org
    const resource = await db.document.findUnique({
      where: { id: resourceId },
      select: { orgId: true },
    });
    return resource?.orgId === orgId;
  }

  return false;
}

/**
 * Check if user can access a resource via org hierarchy.
 * Used as fallback when direct relationship check fails.
 */
export async function checkOrgInheritance(
  userId: string,
  resourceId: string,
  permission: Permission
): Promise<boolean> {
  // Get the resource and find its owning org
  const resource = await db.document.findUnique({
    where: { id: resourceId },
    include: { org: { select: { id: true } } },
  });

  if (!resource?.org) return false;

  return hasOrgPermission(userId, resource.org.id, resourceId, permission);
}
```

## Key Insight

> **ReBAC answers the question "who is connected to this resource and how?" rather than "what role does this user have?" The relationship graph (owner, collaborator, org member, team member) naturally models how real organizations share access. When combined with RBAC (role gives base permission) and ABAC (attributes give context), ReBAC completes the authorization stack.**

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Storing relationships without expiry | Shared access never expires —累积 stale permissions | Always set `expiresAt` for temporary sharing; run cleanup jobs |
| No cycle detection in relationship graph | Circular relationships can cause infinite loops during traversal | Check for cycles before creating parent-child relationships |
| Linear traversal for deep hierarchies | Deep nesting (org → division → team → project → doc) causes N queries | Use recursive CTEs or materialized path for efficient hierarchy traversal |
| Not checking group membership expiry | User removed from group but cached permissions still valid | Invalidate cache on group membership change; use short TTL |
| Allowing anyone to grant any relationship | Users can grant admin to resources they don't own | Always verify granter has `admin` permission on the resource before creating relationship |
| No audit trail for relationship changes | Can't track who shared what with whom | Log every share/revoke with actor, target, timestamp, relationship type |
| Directly exposing relationship graph in API | Attackers can enumerate relationship graph (who has access to X) | Always check permissions before returning relationship data |
| Using ReBAC instead of RBAC for simple cases | Over-engineering for simple role checks | Use RBAC for role-based permissions; ReBAC only for relationship-based access |