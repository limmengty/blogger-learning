# JWT Best Practices — RFC 8725

## What It Does

JSON Web Tokens (JWT) are signed JSON structures used to securely transmit claims between parties. This document covers RFC 8725 requirements for JWT security: algorithm selection (RS256 over HS256), token structure and claims validation, refresh rotation, and preventing common JWT vulnerabilities that lead to authentication bypass.

## Why It Matters

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant A as Attacker

    Note over S,A: Algorithm Confusion Attack (alg:none)

    S->>C: JWT signed with RS256<br/>{ "alg": "RS256", "kid": "key1" }
    C->>A: Attacker intercepts token
    A->>A: Modify token header<br/>{ "alg": "none", "kid": "key1" }
    A->>S: Forged token with alg=none<br/>Server accepts unsigned token
    S->>A: Grant access as any user<br/>Full account takeover

    Note over S,A: Prevention: Validate alg is in allow-list

    Note over C,S: RS256 vs HS256 Confusion

    S->>C: JWT signed with RS256<br/>Server has RSA public key
    Note over A: HS256 uses shared secret —<br/>if client trusts RS256 key as HS256 secret,<br/>attacker can sign with HS256 using the RSA public key
    A->>S: Token signed with HS256<br/>using RSA public key as secret<br/>Server (misconfigured) accepts HS256
    S->>A: Algorithm confusion attack succeeds
```

**Without proper JWT security:**
- Algorithm confusion: attacker changes `alg` from RS256 to `none` → server accepts unsigned token
- HS256 with shared secret in frontend: RSA public key used as HMAC secret → forge any token
- Long-lived tokens without revocation: stolen tokens remain valid indefinitely

**With RFC 8725 compliance:**
- Algorithm allow-list: only RS256, ES256 accepted — `none`, HS256 rejected
- Short-lived access tokens (5–15 min): stolen tokens expire quickly
- Refresh token rotation: stolen refresh used once, both tokens invalidated

## JWT Structure — Anatomy

```
eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.   ← Header (base64url)
eyJzdWIiOiJ1c2VyLTEyMyIsImlhdCI6MTYy   ← Payload (base64url)
QMy4wMDAwMTIzNDU2Nzg5MGFiY2RlZmdoa   ← Signature (base64url)
```

```typescript
// JWT Header structure
interface JWTHeader {
  alg: "RS256" | "ES256";    // Algorithm — never "none", "HS256"
  typ: "JWT";                // Type
  kid: string;              // Key ID — identifies which key signed this token
  ctg?: string;             // Critical parameters (RFC 8725)
}

// JWT Payload claims
interface JWTPayload {
  // Registered claims (RFC 7519)
  iss: string;              // Issuer — must match your server
  sub: string;              // Subject — user ID
  aud: string | string[];   // Audience — must be your API
  exp: number;             // Expiration time — Unix timestamp, access token: 15 min
  nbf: number;             // Not Before — token not valid before this time
  iat: number;             // Issued At — when token was created
  jti: string;             // JWT ID — unique identifier, used for revocation

  // Custom claims
  role: "admin" | "editor" | "viewer";
  permissions: string[];
  email: string;
}
```

> 📖 **Docs**: [RFC 8725 JWT Best Practices](https://www.rfc-editor.org/rfc/rfc8725) · [RFC 7519 JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519)

## Algorithm Selection — RS256 (Required)

```typescript
// lib/auth/jwt.ts
import { createHash, randomBytes, createSign, createVerify } from "node:crypto";

/**
 * RSA key pair generation — generate once, store securely.
 * Public key goes in client-facing config (or JWKS endpoint).
 * Private key never leaves the server.
 *
 * RS256 (RSA Signature with SHA-256):
 * - Asymmetric: server signs with private key, clients verify with public key
 * - Client cannot forge tokens — they don't have the private key
 * - Preferred over HS256 for all production applications
 */
export function generateKeyPair(): { publicKey: string; privateKey: string } {
  const { publicKey, privateKey } = require("node:crypto").generateKeyPairSync("rsa", {
    modulusLength: 2048,       // 2048-bit minimum, 4096-bit preferred
    publicKeyEncoding: {
      type: "spki",
      format: "pem",
    },
    privateKeyEncoding: {
      type: "pkcs8",
      format: "pem",
    },
  });
  return { publicKey, privateKey };
}

/**
 * Sign a JWT with RS256 (RSA-SHA256).
 * Uses the server's private key — only the server can sign tokens.
 */
export function signJWT(payload: object, privateKey: string): string {
  const header = {
    alg: "RS256",
    typ: "JWT",
    kid: process.env.JWT_KEY_ID ?? "key-1",
  };

  const base64Header = Buffer.from(JSON.stringify(header)).toString("base64url");
  const base64Payload = Buffer.from(JSON.stringify(payload)).toString("base64url");

  const signingInput = `${base64Header}.${base64Payload}`;

  // Create signature using RSA-SHA256
  const signer = createSign("RSA-SHA256");
  signer.update(signingInput);
  signer.end();
  const signature = signer.sign(privateKey, "base64url");

  return `${signingInput}.${signature}`;
}
```

### Algorithm Allow-List — Never Accept These

```typescript
// lib/auth/validateJWT.ts
/**
 * JWT algorithm validation — RFC 8725 compliance.
 *
 * NEVER accept:
 * - "none" — unsigned tokens, trivial to forge
 * - "HS256" — symmetric, secret must be shared with client — breakable if leaked
 * - "HS384", "HS512" — same issue as HS256
 * - "RSA-SHA1" — SHA1 is broken for signatures
 *
 * ALWAYS accept:
 * - "RS256" — RSA Signature with SHA-256 (asymmetric)
 * - "ES256" — ECDSA with P-256 and SHA-256 (smaller keys, equivalent security)
 * - "RS384", "RS512" — RSA with SHA-384/SHA-512 if compliance requires
 */
const ALLOWED_ALGORITHMS = new Set(["RS256", "ES256"]);

export function validateAlgorithm(header: { alg?: string }): void {
  if (!header.alg) {
    throw new Error("Token missing algorithm header");
  }

  if (!ALLOWED_ALGORITHMS.has(header.alg)) {
    throw new Error(
      `Algorithm "${header.alg}" not allowed. ` +
      `Accepted: ${[...ALLOWED_ALGORITHMS].join(", ")}. ` +
      `See RFC 8725 for security requirements.`
    );
  }
}
```

## JWT Validation — Complete Pipeline

```typescript
// lib/auth/validateJWT.ts
import { createVerify } from "node:crypto";
import { z } from "zod";

const JWTHeaderSchema = z.object({
  alg: z.string(),
  typ: z.string().optional(),
  kid: z.string().optional(),
});

const JWTPayloadSchema = z.object({
  // Registered claims with validation
  iss: z.string().refine((v) => v === process.env.JWT_ISSUER, {
    message: `Issuer mismatch: expected ${process.env.JWT_ISSUER}`,
  }),
  sub: z.string(),   // Subject — user ID
  aud: z.union([z.string(), z.array(z.string())]).refine((v) => {
    const audiences = Array.isArray(v) ? v : [v];
    return audiences.includes(process.env.JWT_AUDIENCE ?? "");
  }, { message: "Audience not recognized" }),
  exp: z.number().refine((v) => v > Date.now() / 1000, {
    message: "Token expired",
  }),
  nbf: z.number().refine((v) => v <= Date.now() / 1000, {
    message: "Token not yet valid",
  }).optional(),
  iat: z.number(),
  jti: z.string().optional(),  // JWT ID — for revocation tracking

  // Custom claims
  role: z.string().optional(),
  permissions: z.array(z.string()).optional(),
});

/**
 * Full JWT validation pipeline:
 * 1. Parse without verification (get header)
 * 2. Validate algorithm against allow-list
 * 3. Verify signature against public key
 * 4. Validate claims (exp, nbf, iss, aud, sub)
 * 5. Check revocation list
 */
export function validateJWT(
  token: string,
  publicKey: string
): { valid: true; payload: z.infer<typeof JWTPayloadSchema> } | { valid: false; error: string } {
  try {
    const parts = token.split(".");
    if (parts.length !== 3) {
      return { valid: false, error: "Invalid token format" };
    }

    const [headerB64, payloadB64, signatureB64] = parts;

    // Step 1: Parse header (no verification yet)
    const header = JSON.parse(Buffer.from(headerB64, "base64url").toString("utf8"));
    const validatedHeader = JWTHeaderSchema.parse(header);

    // Step 2: Validate algorithm
    validateAlgorithm(validatedHeader);

    // Step 3: Verify signature
    const signingInput = `${headerB64}.${payloadB64}`;
    const verifier = createVerify("RSA-SHA256");
    verifier.update(signingInput);
    verifier.end();

    const isValidSignature = verifier.verify(publicKey, signatureB64, "base64url");
    if (!isValidSignature) {
      return { valid: false, error: "Invalid signature" };
    }

    // Step 4: Parse and validate payload
    const payload = JSON.parse(Buffer.from(payloadB64, "base64url").toString("utf8"));
    const validatedPayload = JWTPayloadSchema.parse(payload);

    // Step 5: Check revocation list (Redis or DB)
    if (validatedPayload.jti && isTokenRevoked(validatedPayload.jti)) {
      return { valid: false, error: "Token has been revoked" };
    }

    return { valid: true, payload: validatedPayload };
  } catch (err) {
    if (err instanceof z.ZodError) {
      return { valid: false, error: `Validation failed: ${err.errors.map((e) => e.message).join(", ")}` };
    }
    return { valid: false, error: "Token validation failed" };
  }
}

/**
 * Check if a JWT ID has been revoked.
 * Use Redis for production — in-memory Map for single-instance deployments.
 */
const revokedTokens = new Set<string>();

function isTokenRevoked(jti: string): boolean {
  return revokedTokens.has(jti);
}

export function revokeToken(jti: string): void {
  revokedTokens.add(jti);
  // In production: also set expiry (tokens expire, no need to store forever)
  // revokedTokens.set(jti, Date.now() + TOKEN_TTL_MS);
}
```

> 📖 **Docs**: [RFC 8725 Section 3 — Algorithm Validation](https://www.rfc-editor.org/rfc/rfc8725) · [Zod refine](https://zod.dev/?id=refine)

## Access Token + Refresh Token Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    Note over C,S: Login — Access + Refresh issued
    C->>S: POST /api/auth/login { email, password }
    S->>S: Validate credentials
    S->>S: Generate RS256 access token (15 min)<br/>+ refresh token (7 days)
    S->>C: { accessToken: "eyJ...", refreshToken: "xyz" }
    C->>C: accessToken in memory<br/>refreshToken in httpOnly cookie

    Note over C,S: API Call with Access Token
    C->>S: GET /api/data<br/>Authorization: Bearer eyJ...
    S->>S: Validate JWT (RS256, check exp, iss, aud)
    S->>C: 200 OK { data }

    Note over C,S: Access Token Expired — Refresh
    C->>S: GET /api/data<br/>Authorization: Bearer eyJ... (expired)
    S->>S: JWT expired → return 401
    C->>S: POST /api/auth/refresh<br/>Cookie: refresh-token=xyz
    S->>S: Validate refresh cookie<br/>Rotate: invalidate old, issue new
    S->>C: { accessToken: "new..." }<br/>Set-Cookie: refresh-token=new
    C->>S: Retry original request with new access token

    Note over C,S: Refresh Token Stolen + Used by Attacker
    A->>S: POST /api/auth/refresh<br/>Cookie: refresh-token=stolen
    S->>S: Validate refresh, rotate
    S->>C: { accessToken: "forged..." }
    Note over S: Both tokens invalidated — attacker AND legitimate user
    S->>C: Original user next refresh → 401 → must re-login
```

### Token Generation — Access + Refresh

```typescript
// lib/auth/tokenService.ts
import { signJWT, validateJWT } from "@/lib/auth/jwt";
import { randomBytes } from "node:crypto";

const JWT_ISSUER = process.env.JWT_ISSUER ?? "yourapp";
const JWT_AUDIENCE = process.env.JWT_AUDIENCE ?? "yourapp-api";

interface TokenPair {
  accessToken: string;
  refreshToken: string;
  expiresAt: Date;
}

interface UserContext {
  id: string;
  email: string;
  role: string;
  permissions: string[];
}

/**
 * Generate access + refresh token pair.
 * Access token is JWT (RS256), short-lived (15 min).
 * Refresh token is opaque (random), long-lived (7 days), stored in DB.
 */
export async function generateTokenPair(
  user: UserContext,
  privateKey: string
): Promise<TokenPair> {
  const now = Math.floor(Date.now() / 1000);

  // Access token: JWT with user claims — short TTL
  const jti = randomBytes(16).toString("hex"); // Unique ID for revocation tracking
  const accessToken = signJWT(
    {
      iss: JWT_ISSUER,
      sub: user.id,          // User ID as subject
      aud: JWT_AUDIENCE,
      exp: now + 15 * 60,    // 15 minutes
      nbf: now,
      iat: now,
      jti,                  // JWT ID — used to revoke this token
      role: user.role,
      permissions: user.permissions,
      email: user.email,
    },
    privateKey
  );

  // Refresh token: opaque random string — stored in DB, sent as httpOnly cookie
  const refreshToken = randomBytes(32).toString("hex");
  const refreshExpiresAt = new Date(Date.now() + 7 * 24 * 60 * 60 * 1000); // 7 days

  // Store refresh token in database — maps token → user, expiry, revocation state
  await db.refreshToken.create({
    data: {
      token: await hashToken(refreshToken),
      userId: user.id,
      expiresAt: refreshExpiresAt,
      revoked: false,
    },
  });

  return {
    accessToken,
    refreshToken,
    expiresAt: refreshExpiresAt,
  };
}

/**
 * Hash refresh token before storing in DB — can't be used if DB is leaked.
 * Use bcrypt or argon2 — not plain text.
 */
async function hashToken(token: string): Promise<string> {
  const bcrypt = await import("bcrypt");
  return bcrypt.hash(token, 12);
}
```

### Refresh Token Rotation

```typescript
// app/api/auth/refresh/route.ts
import { NextRequest, NextResponse } from "next/server";
import { validateJWT } from "@/lib/auth/validateJWT";
import { generateTokenPair } from "@/lib/auth/tokenService";
import { verifyToken } from "@/lib/auth/verifyToken"; // bcrypt compare

export async function POST(request: NextRequest) {
  // Refresh token comes from httpOnly cookie — not accessible to client JS
  const refreshCookie = request.cookies.get("refresh-token");
  if (!refreshCookie?.value) {
    return NextResponse.json({ error: "No refresh token" }, { status: 401 });
  }

  // Look up refresh token in database
  const stored = await db.refreshToken.findUnique({
    where: { token: await hashToken(refreshCookie.value) },
    include: { user: true },
  });

  if (!stored || stored.revoked || stored.expiresAt < new Date()) {
    // Token invalid, expired, or revoked
    // Revoke ALL refresh tokens for this user — attacker might have stolen it
    if (stored?.userId) {
      await db.refreshToken.updateMany({
        where: { userId: stored.userId },
        data: { revoked: true },
      });
    }
    return NextResponse.json({ error: "Refresh token invalid" }, { status: 401 });
  }

  // Rotate: invalidate old refresh token, issue new pair
  await db.refreshToken.update({
    where: { id: stored.id },
    data: { revoked: true },
  });

  // Generate new access + refresh tokens
  const tokens = await generateTokenPair(
    {
      id: stored.user.id,
      email: stored.user.email,
      role: stored.user.role,
      permissions: stored.user.permissions,
    },
    process.env.JWT_PRIVATE_KEY!
  );

  const response = NextResponse.json({
    accessToken: tokens.accessToken,
  });

  // Set new refresh token as httpOnly cookie
  response.cookies.set("refresh-token", tokens.refreshToken, {
    httpOnly: true,
    secure: true,
    sameSite: "strict",
    path: "/",
    maxAge: 60 * 60 * 24 * 7, // 7 days
  });

  return response;
}
```

## JWT in Client — Store Securely

```typescript
// lib/auth/tokenStore.ts
/**
 * In-memory token store — access token only, never localStorage.
 *
 * Access token is a JWT — readable by client JS to extract claims (role, permissions).
 * But it should NEVER be persisted — page reload clears it, XSS can only steal it
 * during the page session (15 min TTL limits exposure).
 */
let accessToken: string | null = null;

export const tokenStore = {
  getAccessToken(): string | null {
    return accessToken;
  },

  setAccessToken(token: string | null) {
    accessToken = token;
  },

  clear() {
    accessToken = null;
  },
};

/**
 * Extract claims from JWT without verification (for UI only).
 * NEVER trust unverified claims for security decisions — use validateJWT() for that.
 */
export function decodeJWTUnverified(token: string): Record<string, unknown> | null {
  try {
    const [, payload] = token.split(".");
    return JSON.parse(atob(payload));
  } catch {
    return null;
  }
}

// Client-side: extract user info from JWT for UI (NOT for security decisions)
export function getUserFromToken(token: string) {
  const claims = decodeJWTUnverified(token);
  if (!claims) return null;
  return {
    id: claims.sub as string,
    role: claims.role as string,
    permissions: claims.permissions as string[],
  };
}
```

## Key Insight

> **JWT security fails in two ways: algorithm confusion (accepting `none` or `HS256`) and trusting unverified claims. The fix is simple: maintain an algorithm allow-list, reject tokens with untrusted algorithms, and always verify signatures server-side. Claims in the JWT payload are visible to client JS — use them for UI, not for authorization decisions, which must be server-validated on every request.**

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Accepting `alg: "none"` | Attacker removes signature → server accepts unsigned token → full auth bypass | Reject all algorithms not in your allow-list (RS256, ES256 only) |
| Using HS256 with shared secret in frontend | RSA public key can be used as HMAC secret → attacker forges tokens | Use RS256 asymmetric — only server has private key |
| Not validating `iss` (issuer) | Attacker uses token from their own server (different issuer) | Always validate `iss` matches your expected issuer |
| Not validating `aud` (audience) | Token meant for `api-A` used on `api-B` — cross-service token reuse | Always validate `aud` matches your API |
| Long-lived access tokens (hours) | Stolen token remains valid for hours → large attack window | Keep access token TTL to 5–15 minutes |
| Not checking `exp` | Expired tokens accepted → session doesn't actually expire | Always validate `exp` claim |
| Storing JWT in localStorage | XSS can read localStorage → persistent token theft | Store only in memory (short-lived) or httpOnly cookie (refresh only) |
| Revoking tokens without `jti` | No way to track which specific token is revoked | Include `jti` (JWT ID) in every token; store revoked JTIs in Redis |
| Using `kid` without key lookup validation | Attacker crafts token with `kid` pointing to a key they control | Validate `kid` exists in your key store before looking up the key |
| Replay attack with captured token | Attacker replays captured token after user changes password | Invalidate all user tokens on password change |