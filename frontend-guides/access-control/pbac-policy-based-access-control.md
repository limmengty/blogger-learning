# PBAC — Policy-Based Access Control

## What It Does

Policy-Based Access Control (PBAC) externalizes authorization logic into declarative policy files evaluated by a dedicated policy engine (OpenPolicyAgent/OPA, Casbin, AWS Cedar). Policies are written in a purpose-built language (Rego for OPA, CEL for Cedar, Casbin CFG for Casbin) — not embedded in application code. This enables non-engineers to audit and modify access rules without code changes, supports dynamic policy updates without deployment, and provides audit trails for every policy decision.

## Why It Matters

```mermaid
flowchart TD
    A["Access Request"] --> B["Policy Engine<br/>(OPA / Casbin / Cedar)"]
    B --> C["Policy File<br/>allow if role==admin OR<br/>resource.owner==subject"]
    C --> D["Decision: ALLOW<br/>Log: policy=X, result=allow"]

    E["Admin updates policy via UI<br/>No code change, no redeploy"] --> C

    F["Policy Engine evaluates<br/>100+ policies in <1ms"] --> G["Response: ALLOW/DENY"]
    G --> H["Application enforces decision"]
```

**Without PBAC:**
- Authorization logic scattered across application code → hard to audit
- Policy changes require code deployment → slow response to incidents
- Non-engineers can't modify access rules → security team blocked

**With PBAC:**
- Centralized policy files → single source of truth for authorization
- Policy changes via UI/API → no code deployment, instant effect
- Audit trail of every policy decision → compliance-ready

## PBAC Architecture

```mermaid
flowchart LR
    A["Application"] -->|"Request: who can access what"| B["Policy Agent / SDK"]
    B --> C["Policy Engine<br/>(OPA / Casbin / Cedar)"]
    C --> D["Policy Bundle<br/>(.rego, .rego.tar.gz)"]
    D --> E["Decision returned<br/>ALLOW / DENY"]
    E --> B --> A
```

## OPA — OpenPolicyAgent Integration

```typescript
// lib/auth/pbac/opa.ts
import { use } from "opentelemetry-api";

/**
 * OpenPolicyAgent (OPA) integration for PBAC.
 * OPA evaluates Rego policies and returns decisions.
 *
 * Options:
 * 1. OPA as a sidecar (recommended for microservices)
 * 2. OPA as a microservice (simpler networking)
 * 3. Bundled WASM module (for edge/frontend use cases)
 *
 * For Next.js: use OPA as a microservice or embedded Rego evaluation.
 * This example shows OPA as a microservice.
 */
export interface OPAInput {
  subject: {
    id: string;
    role: string;
    department: string;
    permissions: string[];
  };
  resource: {
    id: string;
    type: string;
    ownerId: string;
    department: string;
    status: string;
  };
  action: {
    type: string;
  };
  environment: {
    timestamp: string;
    ip: string;
    riskScore: number;
  };
}

export interface OPADecision {
  result: "allow" | "deny";
  reason: string;
  policy: string;
}

export async function evaluateOPA(input: OPAInput): Promise<OPADecision> {
  const opaUrl = process.env.OPA_URL ?? "http://localhost:8181";

  const response = await fetch(`${opaUrl}/v1/data/authz/allow`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Authorization: `Bearer ${process.env.OPA_API_KEY}`,
    },
    body: JSON.stringify({ input }),
  });

  if (!response.ok) {
    throw new Error(`OPA request failed: ${response.status}`);
  }

  const { result, reason, policy } = await response.json();
  return { result, reason, policy };
}
```

## Rego Policy — Authorization Rules

```rego
# policies/authz.rego
package authz

import future.keywords.if

# Default deny
default allow := false

# Allow if user is admin
allow if {
    input.subject.role == "admin"
}

# Allow if user is the resource owner
allow if {
    input.resource.ownerId == input.subject.id
}

# Allow if user's department matches resource department
allow if {
    input.subject.department == input.resource.department
    input.action.type == "read"
}

# Allow editors to write their own draft resources
allow if {
    input.subject.role == "editor"
    input.resource.ownerId == input.subject.id
    input.resource.status == "draft"
    input.action.type == "write"
}

# Deny high-risk requests (risk score > 50)
deny_high_risk if {
    input.environment.riskScore > 50
}

# Deny access outside working hours for non-admins
deny_after_hours if {
    input.subject.role != "admin"
    hour := time.clock(time.now_ns())[0]
    hour < 9
}

deny_after_hours if {
    input.subject.role != "admin"
    hour := time.clock(time.now_ns())[0]
    hour >= 20
}
```

```rego
# policies/invoice.rego
package authz.invoice

import future.keywords.if

# Invoice read: owner, collaborator, or same department
allow_read if {
    input.resource.type == "invoice"
    input.resource.ownerId == input.subject.id
}

allow_read if {
    input.resource.type == "invoice"
    input.subject.department == input.resource.department
}

allow_read if {
    input.resource.type == "invoice"
    "invoices:read" in input.subject.permissions
}

# Invoice write: owner or editor with ownership
allow_write if {
    input.resource.type == "invoice"
    input.resource.ownerId == input.subject.id
    input.resource.status == "draft"
}

allow_write if {
    input.resource.type == "invoice"
    input.resource.ownerId == input.subject.id
    input.subject.role == "admin"
}

# Invoice delete: owner or admin only
allow_delete if {
    input.resource.type == "invoice"
    input.resource.ownerId == input.subject.id
    input.subject.role == "admin"
}

# Aggregate decision for invoice
allow if allow_read
allow if allow_write
allow if allow_delete
```

> 📖 **Docs**: [OpenPolicyAgent](https://www.openpolicyagent.org/docs/) · [OPA Rego Language](https://www.openpolicyagent.org/docs/latest/policy-language/)

## Casbin — Alternative Policy Engine

```typescript
// lib/auth/pbac/casbin.ts
/**
 * Casbin integration — alternative to OPA.
 * Casbin uses a model + policy file approach.
 * Good for simpler use cases, supports more languages (Go, Node.js, Python, Java).
 *
 * For Next.js/Node.js, use node-casbin.
 */
import { newModel, String } from "casbin";
import { newEnforcer } from "casbin";

const modelDefinition = `
[request_definition]
r = sub, obj, act

[policy_definition]
p = sub, obj, act

[role_definition]
g = _, _

[policy_effect]
e = some(where (p.eft == allow))

[matchers]
m = g(r.sub, p.obj) && r.obj == p.obj && r.act == p.act
`;

/**
 * Initialize Casbin enforcer with model and policy.
 * In production: sync policy from DB or S3 on changes.
 */
export async function createCasbinEnforcer() {
  const enforcer = await newEnforcer(
    modelDefinition,  // Model definition string
    [
      // Policy: admin can do anything
      ["admin", "invoice", "read"],
      ["admin", "invoice", "write"],
      ["admin", "invoice", "delete"],
      // Editor can read/write their own
      ["editor", "invoice", "read"],
      // Viewer can read
      ["viewer", "invoice", "read"],
    ]
  );

  return enforcer;
}

export async function authorizeWithCasbin(
  subjectId: string,
  objectId: string,
  action: string
): Promise<boolean> {
  const enforcer = await createCasbinEnforcer();
  return enforcer.enforce(subjectId, objectId, action);
}
```

> 📖 **Docs**: [Casbin](https://casbin.org/) · [Casbin Node.js](https://github.com/casbin/node-casbin)

## AWS Cedar — Cloud-native Policy Engine

```typescript
// lib/auth/pbac/cedar.ts
/**
 * AWS Cedar integration for PBAC.
 * Cedar policies are written in Cedar policy language.
 * Native integration with AWS services (Lambda, API Gateway, IAM).
 *
 * Use @oysterlabs/cedar-agent for standalone evaluation,
 * or AWS Verified Permissions for managed service.
 */
import { Cedar } from "@oysterlabs/cedar-agent";

interface CedarPrincipal {
  id: string;
  role: string;
  department: string;
}

interface CedarResource {
  id: string;
  type: string;
  owner: string;
  department: string;
}

interface CedarContext {
  timestamp: string;
  ip: string;
}

/**
 * Evaluate a Cedar policy.
 * Cedar policies use a simple policy language:
 *
 * permit(
 *   principal in Role::"admin",
 *   action in [Action::"read"],
 *   resource in Resource::"document"
 * );
 */
export async function evaluateCedar(
  principal: CedarPrincipal,
  action: string,
  resource: CedarResource,
  context: CedarContext
): Promise<boolean> {
  const cedar = new Cedar({
    policySet: process.env.CEDAR_POLICIES!, // Base64-encoded policy set
  });

  const result = cedar.evaluate({
    principal: {
      id: principal.id,
      type: principal.role, // e.g., "Role::editor"
    },
    action: {
      id: action,
      type: "Action",
    },
    resource: {
      id: resource.id,
      type: resource.type, // e.g., "Resource::document"
    },
    context: {
      timestamp: context.timestamp,
      ip: context.ip,
    },
  });

  return result.permit === "permit";
}
```

```cedar
// policies/invoice.cedar
// Permit admins to perform any action
@id("admin-all")
permit(
  principal in Role::"admin",
  action in Action::"all",
  resource in Resource::"invoice"
);

// Permit owner to read and write their own draft invoices
@id("owner-draft-rw")
permit(
  principal == User::(input.resource.owner),
  action in [Action::"read", Action::"write"],
  resource in Resource::"invoice"
) when {
  resource.status == "draft"
};

// Permit editors to read invoices in their department
@id("dept-invoice-read")
permit(
  principal in Role::"editor",
  action == Action::"read",
  resource in Resource::"invoice"
) when {
  principal.department == resource.department
};

// Deny delete for non-admins
@id("deny-delete-non-admin")
forbid(
  principal,
  action == Action::"delete",
  resource in Resource::"invoice"
) when {
  principal.role != "admin"
};
```

> 📖 **Docs**: [AWS Cedar](https://docs.aws.amazon.com/verifiedpermissions/latest/cedar-ug/) · [Cedar Policy Language](https://docs.aws.amazon.com/verifiedpermissions/latest/cedar/policy-language.html)

## PBAC in Next.js — Integration Pattern

```typescript
// lib/auth/pbac/evaluate.ts
import { evaluateOPA } from "./opa";
import type { OPAInput } from "./opa";

export type PolicyEngine = "opa" | "casbin" | "cedar";

export interface PolicyDecision {
  allowed: boolean;
  engine: PolicyEngine;
  policyId: string;
  reason: string;
  latencyMs: number;
}

/**
 * Evaluate access request using configured policy engine.
 * Supports OPA (default), Casbin, or Cedar.
 */
export async function evaluateAccess(
  input: OPAInput,
  engine: PolicyEngine = "opa"
): Promise<PolicyDecision> {
  const start = Date.now();

  switch (engine) {
    case "opa": {
      const result = await evaluateOPA(input);
      return {
        allowed: result.result === "allow",
        engine: "opa",
        policyId: result.policy,
        reason: result.reason,
        latencyMs: Date.now() - start,
      };
    }

    case "casbin": {
      // Casbin evaluation
      const allowed = await authorizeWithCasbin(
        input.subject.id,
        input.resource.id,
        input.action.type
      );
      return {
        allowed,
        engine: "casbin",
        policyId: "casbin-policy",
        reason: allowed ? "matched" : "no-match",
        latencyMs: Date.now() - start,
      };
    }

    case "cedar": {
      const allowed = await evaluateCedar(
        {
          id: input.subject.id,
          role: input.subject.role,
          department: input.subject.department,
        },
        input.action.type,
        {
          id: input.resource.id,
          type: input.resource.type,
          owner: input.resource.ownerId,
          department: input.resource.department,
        },
        { timestamp: input.environment.timestamp, ip: input.environment.ip }
      );
      return {
        allowed,
        engine: "cedar",
        policyId: "cedar-policy",
        reason: allowed ? "permit" : "deny",
        latencyMs: Date.now() - start,
      };
    }
  }
}

/**
 * Cached policy decision — avoid re-evaluating same request multiple times.
 * Use for resources that are accessed frequently by the same user.
 */
const decisionCache = new Map<string, { decision: PolicyDecision; expiresAt: number }>();

export async function evaluateAccessCached(
  input: OPAInput,
  engine: PolicyEngine = "opa",
  ttlMs = 60_000 // 1 minute cache by default
): Promise<PolicyDecision> {
  const cacheKey = JSON.stringify(input);

  const cached = decisionCache.get(cacheKey);
  if (cached && cached.expiresAt > Date.now()) {
    return cached.decision;
  }

  const decision = await evaluateAccess(input, engine);
  decisionCache.set(cacheKey, { decision, expiresAt: Date.now() + ttlMs });

  return decision;
}
```

## Server Action — PBAC Authorization

```typescript
// app/actions.ts — PBAC-authorized server action
"use server";

import { evaluateAccessCached, type PolicyDecision } from "@/lib/auth/pbac/evaluate";
import { headers } from "next/headers";

export async function updateInvoice(
  invoiceId: string,
  updates: Partial<Invoice>
): Promise<{ success: boolean; error?: string }> {
  const headersList = await headers();
  const userId = headersList.get("x-user-id") ?? "";
  const userRole = headersList.get("x-user-role") ?? "";
  const userDept = headersList.get("x-user-department") ?? "";

  const invoice = await db.invoice.findUnique({ where: { id: invoiceId } });
  if (!invoice) {
    return { success: false, error: "Invoice not found" };
  }

  // ── Build policy input ──────────────────────────────────────────────────
  const input = {
    subject: {
      id: userId,
      role: userRole,
      department: userDept,
      permissions: [], // Would come from session/token
    },
    resource: {
      id: invoice.id,
      type: "invoice",
      ownerId: invoice.userId,
      department: invoice.department,
      status: invoice.status,
    },
    action: { type: "write" },
    environment: {
      timestamp: new Date().toISOString(),
      ip: headersList.get("x-forwarded-for") ?? "unknown",
      riskScore: 0,
    },
  };

  // ── Evaluate policy ─────────────────────────────────────────────────────
  const decision = await evaluateAccessCached(input, "opa");

  // ── Log policy decision ─────────────────────────────────────────────────
  await auditLog.create({
    userId,
    action: "updateInvoice",
    resourceId: invoiceId,
    decision: decision.allowed ? "allow" : "deny",
    engine: decision.engine,
    policyId: decision.policyId,
    reason: decision.reason,
    latencyMs: decision.latencyMs,
  });

  if (!decision.allowed) {
    return { success: false, error: `Access denied: ${decision.reason}` };
  }

  // ── Proceed with update ─────────────────────────────────────────────────
  const updated = await db.invoice.update({
    where: { id: invoiceId },
    data: updates,
  });

  return { success: true };
}
```

## Policy Management UI — Admin Interface

```typescript
// components/PolicyManager.tsx
/**
 * Policy management UI — allows admins to view and modify policies.
 * Changes are applied via OPA Data API (no redeployment needed).
 */
"use client";

import { useState } from "react";

export function PolicyManager() {
  const [policies, setPolicies] = useState<Policy[]>([]);
  const [selectedPolicy, setSelectedPolicy] = useState<Policy | null>(null);

  async function updatePolicy(policyId: string, newRego: string) {
    // Push policy update to OPA via Data API
    await fetch(`${process.env.OPA_URL}/v1/data/authz/policies/${policyId}`, {
      method: "PUT",
      headers: {
        "Content-Type": "application/json",
        Authorization: `Bearer ${process.env.OPA_API_KEY}`,
      },
      body: JSON.stringify({ rego: newRego }),
    });

    // Trigger policy reload
    await fetch(`${process.env.OPA_URL}/v1/policies/reload`, {
      method: "POST",
      headers: { Authorization: `Bearer ${process.env.OPA_API_KEY}` },
    });
  }

  return (
    <div className="policy-manager">
      <h2>Authorization Policies</h2>

      {policies.map((policy) => (
        <div key={policy.id} className="policy-card">
          <h3>{policy.name}</h3>
          <p>{policy.description}</p>
          <button onClick={() => setSelectedPolicy(policy)}>Edit</button>
        </div>
      ))}

      {selectedPolicy && (
        <PolicyEditor
          policy={selectedPolicy}
          onSave={(rego) => updatePolicy(selectedPolicy.id, rego)}
        />
      )}
    </div>
  );
}
```

## Key Insight

> **PBAC externalizes authorization logic from your application into a dedicated policy engine — OPA, Casbin, or Cedar — where policies are declarative, version-controlled, and can be updated without code changes. This turns authorization from "what does this function do?" into "what does this policy file say?" — auditable by non-engineers, deployable without downtime, and testable in isolation from your application code.**

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Embedding policy logic in application code | Policy changes require code deployment → slow incident response | Use PBAC: external policy files updated via API |
| No policy testing | Policy changes can break authorization in production | Write Rego/Cedar unit tests; use `opa test` before deploying |
| Policy engine as a single point of failure | OPA down → all authorization fails | Use local fallback (deny-all) when policy engine is unreachable; cache decisions |
| Storing credentials in policy files | Policy files may contain secrets | Use environment variables or secrets manager for credentials |
| Not versioning policies | Can't roll back to previous policy version | Store policy files in Git; tag releases |
| Allowing runtime policy updates without review | Admin can modify policies without change control | Require PR review for policy changes; audit log of all modifications |
| Policy evaluation without logging | Can't trace why access was granted/denied | Log every evaluateAccess call: subject, resource, policy, decision, latency |
| Complex policies that no one understands | Security risk — policies may have unintended effects | Break complex policies into simple modules; require policy review by security team |