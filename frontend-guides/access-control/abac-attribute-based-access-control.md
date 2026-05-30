# ABAC — Attribute-Based Access Control

## What It Does

Attribute-Based Access Control (ABAC) evaluates access decisions based on attributes of the subject (user), resource, action, and environment — not just roles. A user with `editor` role can edit only invoices where `invoice.ownerId === user.id` and `invoice.status === 'draft'`. RBAC alone cannot express these constraints; ABAC adds attribute conditions that are evaluated at runtime for every access decision.

## Why It Matters

```mermaid
flowchart TD
    A["User: role=editor, id=123"] --> B["ABAC Policy Engine"]
    B --> C{"Resource: invoice #456<br/>ownerId=123, status=draft"}

    C --> D{"Action: update<br/>subject:editor<br/>resource:draft owned"}

    D --> E["Decision: ALLOW"]
    E --> F["Editor updates their own draft invoice"]

    G["Same user, same role"] --> H["Resource: invoice #789<br/>ownerId=456, status=sent"]
    H --> I{"Action: update<br/>subject:editor<br/>resource:not owned OR not draft"}

    I --> J["Decision: DENY"]
    J --> K["Editor cannot modify:<br/>- Invoices they don't own<br/>- Invoices that are already sent"]
```

**RBAC alone:**
- `editor` role has `invoices:write` → editor can edit ANY invoice → data leak
- Cannot express "owner can edit their own resources" → too broad

**ABAC:**
- Policy: `subject.role === 'editor' AND resource.ownerId === subject.id AND resource.status === 'draft'`
- Evaluated per-resource → editor can only edit their own draft invoices → correct

## ABAC Architecture — Policy Evaluation Pipeline

```mermaid
flowchart LR
    A["Access Request<br/>Who → What → Action"] --> B["Context Collector<br/>Fetch all attributes"]
    B --> C["Policy Engine<br/>Evaluate policies against attributes"]
    C --> D["Decision: ALLOW / DENY"]
    D --> E["Effect logged to audit trail"]

    F["Subject Attributes<br/>role, id, department,<br/>clearance level, location"] --> B
    G["Resource Attributes<br/>ownerId, status, sensitivity,<br/>department, classification"] --> B
    H["Environment Attributes<br/>time, IP, device, risk score"] --> B
```

## Attribute Types

```typescript
// lib/auth/abac/types.ts
/**
 * ABAC attribute categories:
 * - Subject: who is making the request
 * - Resource: what is being accessed
 * - Action: what is being done
 * - Environment: context of the request
 */
export interface SubjectAttributes {
  id: string;
  role: string;
  email: string;
  department: string;
  location: string;       // Country/region for geo-based restrictions
  clearanceLevel: number; // 1-5 security clearance
  ipAddress: string;
  deviceTrusted: boolean;
  lastAuthAt: Date;
}

export interface ResourceAttributes {
  id: string;
  type: string;          // "invoice", "report", "user"
  ownerId: string;
  department: string;    // Resource's department (for department-based access)
  status: string;
  sensitivity: "low" | "medium" | "high" | "critical";
  classification: string; // "public", "internal", "confidential", "secret"
  createdAt: Date;
  tags: string[];
}

export interface ActionAttributes {
  type: "read" | "write" | "delete" | "execute" | "export";
  targetResourceType: string;
  isBulk: boolean;       // Is this a bulk operation?
}

export interface EnvironmentAttributes {
  timestamp: Date;
  ipAddress: string;
  userAgent: string;
  riskScore: number;    // 0-100, computed by risk engine
  isWorkingHours: boolean;
}
```

## ABAC Policy Definition

```typescript
// lib/auth/abac/policies.ts
import { z } from "zod";

/**
 * ABAC policy structure.
 * Policies are evaluated in order; first matching policy wins.
 * If no policy matches, access is denied (default-deny).
 */
export interface ABACPolicy {
  id: string;
  description: string;
  priority: number;        // Lower = evaluated first

  // Conditions — all must match for the policy to apply
  conditions: {
    subject?: Partial<SubjectAttributes>;  // e.g., { role: "editor" }
    resource?: Partial<ResourceAttributes>;  // e.g., { status: "draft" }
    action?: Partial<ActionAttributes>;        // e.g., { type: "write" }
    environment?: Partial<EnvironmentAttributes>; // e.g., { riskScore: { le: 30 } }
  };

  // Effect when conditions match
  effect: "allow" | "deny";

  // Obligations — actions to perform when policy matches (e.g., log, notify)
  obligations?: string[];
}

export const policies: ABACPolicy[] = [
  // Policy 1: Owner can read their own resources
  {
    id: "owner-read",
    description: "Users can read resources they own",
    priority: 1,
    conditions: {
      subject: {},
      resource: {},
      action: { type: "read" },
      environment: {},
    },
    effect: "allow",
    // Custom match function for owner comparison
    match: (sub, res) => res.ownerId === sub.id,
  },

  // Policy 2: Owner can write their own DRAFT resources
  {
    id: "owner-write-draft",
    description: "Owner can write resources they own, only if status is draft",
    priority: 2,
    conditions: {
      subject: {},
      resource: { status: "draft" },
      action: { type: "write" },
    },
    effect: "allow",
    match: (sub, res) => res.ownerId === sub.id && res.status === "draft",
  },

  // Policy 3: Admin can read all resources
  {
    id: "admin-read-all",
    description: "Admins can read any resource",
    priority: 3,
    conditions: {
      subject: { role: "admin" },
      resource: {},
      action: { type: "read" },
    },
    effect: "allow",
  },

  // Policy 4: Editor can read invoices in their department
  {
    id: "dept-invoice-read",
    description: "Editors can read invoices from their own department",
    priority: 4,
    conditions: {
      subject: { role: "editor" },
      resource: { type: "invoice" },
      action: { type: "read" },
    },
    effect: "allow",
    match: (sub, res) => sub.department === res.department,
  },

  // Policy 5: High sensitivity resources require high clearance
  {
    id: "high-sensitivity-restriction",
    description: "Resources with high sensitivity require clearance level 3+",
    priority: 5,
    conditions: {
      resource: { sensitivity: "high" },
    },
    effect: "deny",
    match: (sub) => (sub.clearanceLevel ?? 0) < 3,
    // Explicitly denied if clearance is insufficient — overrides allow
  },

  // Policy 6: Outside working hours, read-only for non-admins
  {
    id: "after-hours-readonly",
    description: "Non-admins have read-only access outside working hours",
    priority: 6,
    conditions: {
      subject: { role: "admin" },
      environment: { isWorkingHours: false },
    },
    effect: "allow",
    match: (sub, res, env) => sub.role === "admin" && env.isWorkingHours === false && res.type !== "write",
  },

  // Policy 7: Block high-risk requests (risk score > 50)
  {
    id: "high-risk-block",
    description: "Block requests with risk score above 50",
    priority: 7,
    conditions: {
      environment: { riskScore: { gt: 50 } },
    },
    effect: "deny",
  },

  // Policy 8: Location-based restriction — certain resources only from HQ
  {
    id: "location-restriction",
    description: "Sensitive resources can only be accessed from HQ location",
    priority: 8,
    conditions: {
      resource: { classification: "secret" },
      environment: { location: "US" }, // Only US location allowed
    },
    effect: "deny",
    match: (sub, res, env) => res.classification === "secret" && env.location !== "US",
  },
];
```

> 📖 **Docs**: [NIST ABAC Guide](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-162.pdf) · [ABAC vs RBAC](https://csrc.nist.gov/publications/detail/sp/800-162/final)

## ABAC Policy Engine — Evaluation

```typescript
// lib/auth/abac/engine.ts
import { policies, type ABACPolicy } from "./policies";
import type { SubjectAttributes, ResourceAttributes, ActionAttributes, EnvironmentAttributes } from "./types";

export interface AccessRequest {
  subject: SubjectAttributes;
  resource: ResourceAttributes;
  action: ActionAttributes;
  environment: EnvironmentAttributes;
}

export type AccessDecision = "allow" | "deny";

export interface AccessResult {
  decision: AccessDecision;
  matchedPolicy?: ABACPolicy;
  reason: string;
}

/**
 * Evaluate ABAC policies against an access request.
 * Policies are sorted by priority; first matching policy determines the decision.
 * Default-deny: if no policy matches, access is denied.
 */
export function evaluateAccess(request: AccessRequest): AccessResult {
  // Sort policies by priority (lower number = higher priority = evaluated first)
  const sortedPolicies = [...policies].sort((a, b) => a.priority - b.priority);

  for (const policy of sortedPolicies) {
    if (policyMatches(policy, request)) {
      const decision = policy.effect;
      const reason = `[ABAC] Policy "${policy.id}" matched: ${policy.description}`;

      return {
        decision,
        matchedPolicy: policy,
        reason,
      };
    }
  }

  // Default-deny: no policy matched → deny
  return {
    decision: "deny",
    reason: "[ABAC] No matching policy — default deny",
  };
}

function policyMatches(policy: ABACPolicy, request: AccessRequest): boolean {
  const { subject, resource, action, environment } = request;

  // Check subject conditions
  if (policy.conditions.subject) {
    if (!matchAttributes(policy.conditions.subject, subject)) {
      return false;
    }
  }

  // Check resource conditions
  if (policy.conditions.resource) {
    if (!matchAttributes(policy.conditions.resource, resource)) {
      return false;
    }
  }

  // Check action conditions
  if (policy.conditions.action) {
    if (!matchAttributes(policy.conditions.action, action)) {
      return false;
    }
  }

  // Check environment conditions
  if (policy.conditions.environment) {
    if (!matchAttributes(policy.conditions.environment, environment)) {
      return false;
    }
  }

  // Custom match function (for comparisons like ownerId === subject.id)
  if (policy.match) {
    return policy.match(subject, resource, action, environment);
  }

  return true;
}

/**
 * Match attribute conditions against actual values.
 * Supports operators: eq (equals), ne (not equals), in, gt, lt, le, ge, contains
 */
function matchAttributes(conditions: Record<string, any>, attributes: Record<string, any>): boolean {
  for (const [key, expected] of Object.entries(conditions)) {
    const actual = attributes[key];

    if (typeof expected === "object" && expected !== null) {
      // Complex condition: { gt: 50 }, { in: ["a", "b"] }, { ne: "x" }
      for (const [op, value] of Object.entries(expected)) {
        switch (op) {
          case "gt":
            if (!(actual > value)) return false;
            break;
          case "lt":
            if (!(actual < value)) return false;
            break;
          case "le":
            if (!(actual <= value)) return false;
            break;
          case "ge":
            if (!(actual >= value)) return false;
            break;
          case "ne":
            if (actual === value) return false;
            break;
          case "in":
            if (!Array.isArray(value) || !value.includes(actual)) return false;
            break;
          case "contains":
            if (Array.isArray(actual) && !actual.includes(value)) return false;
            break;
        }
      }
    } else {
      // Simple equality
      if (actual !== expected) return false;
    }
  }
  return true;
}
```

## ABAC in Next.js Server Action

```typescript
// app/actions.ts — ABAC-enforced server action
"use server";

import { evaluateAccess, type AccessRequest } from "@/lib/auth/abac/engine";
import type { SubjectAttributes, ResourceAttributes, ActionAttributes, EnvironmentAttributes } from "@/lib/auth/abac/types";
import { headers } from "next/headers";

export async function updateInvoice(
  invoiceId: string,
  updates: Partial<Invoice>
): Promise<{ success: boolean; error?: string }> {
  // ── Build subject attributes from session ──────────────────────────────
  const headersList = await headers();
  const userId = headersList.get("x-user-id") ?? "";
  const userRole = headersList.get("x-user-role") ?? "";
  const userDepartment = headersList.get("x-user-department") ?? "";
  const userIp = headersList.get("x-forwarded-for") ?? "unknown";

  const subject: SubjectAttributes = {
    id: userId,
    role: userRole,
    email: "", // Would come from session
    department: userDepartment,
    location: "US",
    clearanceLevel: userRole === "admin" ? 5 : 1,
    ipAddress: userIp,
    deviceTrusted: true,
    lastAuthAt: new Date(),
  };

  // ── Fetch resource and build resource attributes ────────────────────────
  const invoice = await db.invoice.findUnique({ where: { id: invoiceId } });
  if (!invoice) {
    return { success: false, error: "Invoice not found" };
  }

  const resource: ResourceAttributes = {
    id: invoice.id,
    type: "invoice",
    ownerId: invoice.userId,
    department: invoice.department,
    status: invoice.status,
    sensitivity: invoice.amount > 10000 ? "high" : "medium",
    classification: invoice.amount > 50000 ? "confidential" : "internal",
    createdAt: invoice.createdAt,
    tags: invoice.tags ?? [],
  };

  // ── Build action attributes ──────────────────────────────────────────────
  const action: ActionAttributes = {
    type: "write",
    targetResourceType: "invoice",
    isBulk: false,
  };

  // ── Build environment attributes ───────────────────────────────────────
  const now = new Date();
  const hour = now.getHours();
  const environment: EnvironmentAttributes = {
    timestamp: now,
    ipAddress: userIp,
    userAgent: headersList.get("user-agent") ?? "",
    riskScore: computeRiskScore(userIp, now),
    isWorkingHours: hour >= 9 && hour < 18,
  };

  // ── Evaluate ABAC policy ────────────────────────────────────────────────
  const request: AccessRequest = { subject, resource, action, environment };
  const result = evaluateAccess(request);

  // Log the access decision
  await auditLog.create({
    userId,
    action: "updateInvoice",
    resourceType: "invoice",
    resourceId: invoiceId,
    decision: result.decision,
    policyId: result.matchedPolicy?.id,
    reason: result.reason,
    ipAddress: userIp,
    timestamp: now,
  });

  if (result.decision === "deny") {
    return { success: false, error: result.reason };
  }

  // ── Proceed with update ──────────────────────────────────────────────────
  const updated = await db.invoice.update({
    where: { id: invoiceId },
    data: updates,
  });

  return { success: true };
}

/**
 * Compute risk score based on IP, time, device trust.
 * In production, use a dedicated risk engine (Auth0, CAS SpEL, etc.)
 */
function computeRiskScore(ip: string, timestamp: Date): number {
  let score = 0;

  // Known suspicious IP ranges
  if (ip.startsWith("10.0.0.")) score += 10;
  if (ip.startsWith("192.168.")) score += 5;

  // Outside working hours slightly increases risk
  const hour = timestamp.getHours();
  if (hour < 9 || hour >= 20) score += 15;

  // New IP for this user (would track in session history)
  // score += 20;

  return Math.min(score, 100);
}
```

> 📖 **Docs**: [NIST SP 800-162 ABAC](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-162.pdf)

## ABAC + RBAC Hybrid — Combined Enforcement

```mermaid
flowchart TD
    A["Request: editor updates invoice #456"] --> B["RBAC Check<br/>role === 'editor'? ✅"]
    B --> C["RBAC passed — user has 'invoices:write'"]
    C --> D["ABAC Check<br/>ownerId === userId AND status === 'draft'?"]
    D -->|No match| E["ABAC DENIED<br/>Not owner OR not draft"]
    E --> F["403 Forbidden"]
    D -->|Match| G["ABAC ALLOWED"]
    G --> H["Update proceeds"]

    style E fill:#ffcccc
    style G fill:#ccffcc
```

```typescript
// lib/auth/rbac+abac.ts
import { hasPermission, type Permission } from "@/lib/auth/permissions";
import { evaluateAccess, type AccessRequest } from "@/lib/auth/abac/engine";

/**
 * Combined RBAC + ABAC enforcement.
 * Step 1: RBAC validates basic role permission
 * Step 2: ABAC validates attribute-based constraints
 * Both must pass for access to be granted.
 */
export async function authorizeWithRBACAndABAC(
  subjectAttributes: AccessRequest["subject"],
  resourceAttributes: AccessRequest["resource"],
  actionAttributes: AccessRequest["action"],
  environmentAttributes: AccessRequest["environment"],
  requiredPermission: Permission
): Promise<{ allowed: boolean; reason: string }> {
  // ── Step 1: RBAC — does the role have the basic permission? ────────────────
  if (!hasPermission(subjectAttributes.role as any, requiredPermission)) {
    return {
      allowed: false,
      reason: `[RBAC] Role ${subjectAttributes.role} lacks permission: ${requiredPermission}`,
    };
  }

  // ── Step 2: ABAC — do attribute conditions allow this specific access? ─────
  const request: AccessRequest = {
    subject: subjectAttributes,
    resource: resourceAttributes,
    action: actionAttributes,
    environment: environmentAttributes,
  };

  const result = evaluateAccess(request);

  return {
    allowed: result.decision === "allow",
    reason: result.reason,
  };
}
```

## Key Insight

> **ABAC without RBAC is a policy engine without a permission baseline; RBAC without ABAC is a role without context. The hybrid approach uses RBAC to answer "can this role perform this action at all?" and ABAC to answer "can this user perform this action on this specific resource in this context?" — together they form a complete authorization model.**

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| ABAC policies evaluated without RBAC baseline | Any authenticated user can trigger ABAC evaluation — no role guard | Always check RBAC first: does the role have the base permission? |
| Complex policies without testing | Policies with many conditions hard to verify | Write unit tests for every policy with representative access requests |
| No policy priority ordering | Ambiguous which policy applies when multiple match | Explicit priority field on every policy; document conflict resolution |
| Attribute values from untrusted sources | Attacker manipulates request attributes to bypass policies | Validate and normalize all attribute values before policy evaluation |
| No audit logging of ABAC decisions | Security team can't see why access was granted/denied | Log every evaluateAccess result: subject, resource, policy, decision |
| Default-allow when no policy matches | No policy = access granted — attacker crafts request that matches nothing | Default-deny: no matching policy = access denied |
| Caching ABAC decisions | Stale attributes (user role changed, resource ownership changed) | ABAC decisions should not be cached — always evaluate fresh |
| Overly complex policy conditions | Policies with 10+ conditions are hard to audit, slow to evaluate | Break complex policies into simpler policies with priority ordering |