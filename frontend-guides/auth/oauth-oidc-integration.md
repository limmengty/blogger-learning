# OAuth/OIDC Integration — Enterprise Patterns

## What It Does

OAuth 2.0 + OpenID Connect (OIDC) provides federated authentication via third-party identity providers (Google, GitHub, Microsoft Entra, Okta). This document covers the PKCE flow for SPAs, token handling, callback handling, session management with Auth.js (NextAuth v5), and securing OAuth state against CSRF attacks.

## Why It Matters

```mermaid
sequenceDiagram
    participant U as User
    participant C as Client (SPA)
    participant IdP as Identity Provider
    participant S as Server (API)

    Note over C,IdP: PKCE Flow (no client secret)

    C->>C: Generate code_verifier (random)<br/>Hash → code_challenge
    C->>IdP: GET /authorize<br/>?response_type=code<br/>&code_challenge=abc<br/>&state=rnd<br/>&redirect_uri=https://app.com/callback
    IdP->>U: Redirect to IdP login page
    U->>IdP: User authenticates
    IdP->>C: GET /callback?code=xyz&state=rnd
    C->>S: POST /api/auth/callback<br/>{ code: xyz, code_verifier, state }
    S->>IdP: POST /token<br/>{ code, code_verifier<br/>client_id, redirect_uri }
    IdP->>S: { access_token, id_token,<br/>refresh_token }
    S->>S: Validate id_token signature<br/>Extract user info from claims
    S->>C: Session cookie set<br/>User logged in

    Note over C,S: State parameter prevents CSRF on OAuth callback
```

**Without proper OAuth security:**
- No PKCE: attacker intercepts authorization code → exchanges for tokens → account takeover
- No state validation: CSRF on callback → attacker can bind victim's session to attacker's account
- No ID token validation: forge tokens from any OIDC provider → impersonate any user

**With PKCE + state + ID token validation:**
- Authorization code interception alone is useless (needs code_verifier)
- CSRF on callback is blocked (state mismatch)
- Only tokens from YOUR configured IdP are accepted (audience validation)

## PKCE — Code Verifier + Challenge

```typescript
// lib/auth/oauth/pkce.ts
import { randomBytes, createHash } from "node:crypto";

/**
 * PKCE (Proof Key for Code Exchange) — prevents authorization code interception attacks.
 *
 * Flow:
 * 1. Client generates code_verifier (random 43-128 char string)
 * 2. Client hashes verifier → code_challenge (base64url)
 * 3. Client sends code_challenge with /authorize request
 * 4. IdP returns authorization code
 * 5. Client sends code + code_verifier to /token endpoint
 * 6. IdP hashes code_verifier, compares to stored code_challenge
 *
 * Even if attacker intercepts the authorization code in step 4,
 * they cannot exchange it without the original code_verifier.
 */
export interface PKCEPair {
  codeVerifier: string;
  codeChallenge: string;
}

/**
 * Generate PKCE code verifier and challenge.
 * code_verifier: random 43-128 character string (unambiguous chars only)
 * code_challenge: BASE64URL(SHA256(code_verifier))
 */
export function generatePKCE(): PKCEPair {
  // Generate random bytes — at minimum 32 bytes for security
  const codeVerifier = randomBytes(48)
    .toString("base64")
    .replace(/\+/g, "-")
    .replace(/\//g, "_")
    .replace(/=/g, "");

  // SHA256 hash of the verifier, base64url encoded
  const hash = createHash("sha256").update(codeVerifier).digest("base64url");

  return {
    codeVerifier,
    codeChallenge: hash,
  };
}

/**
 * Validate that a state parameter hasn't been tampered with.
 * Store state in a secure cookie (httpOnly) before redirect to IdP.
 * On callback, compare returned state with stored state.
 */
export function generateState(): string {
  return randomBytes(16).toString("hex");
}

export function validateState(
  returnedState: string,
  storedState: string
): boolean {
  // Use timing-safe comparison — prevents timing attacks on state comparison
  if (returnedState.length !== storedState.length) return false;
  let result = 0;
  for (let i = 0; i < returnedState.length; i++) {
    result |= returnedState.charCodeAt(i) ^ storedState.charCodeAt(i);
  }
  return result === 0;
}
```

> 📖 **Docs**: [RFC 7636 PKCE](https://www.rfc-editor.org/rfc/rfc7636) · [OAuth 2.0 for SPAs](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-spa-05)

## OAuth Callback Handler — Next.js API Route

```typescript
// app/api/auth/callback/[provider]/route.ts
import { NextRequest, NextResponse } from "next/server";
import { generatePKCE, generateState, validateState } from "@/lib/auth/oauth/pkce";
import { cookies } from "next/headers";

/**
 * OAuth callback handler — receives authorization code from IdP,
 * exchanges for tokens, validates ID token, creates session.
 *
 * This is the most security-critical OAuth endpoint — every step must be validated.
 */
export async function GET(
  request: NextRequest,
  { params }: { params: Promise<{ provider: string }> }
) {
  const { provider } = await params;
  const searchParams = request.nextUrl.searchParams;
  const code = searchParams.get("code");
  const state = searchParams.get("state");
  const error = searchParams.get("error");

  // ── Step 1: Check for OAuth errors ─────────────────────────────────────
  if (error) {
    console.error(`[OAuth Error] ${provider}: ${error}`);
    return NextResponse.redirect(new URL("/login?error=oauth_denied", request.url));
  }

  if (!code || !state) {
    return NextResponse.redirect(new URL("/login?error=oauth_invalid", request.url));
  }

  // ── Step 2: Validate state parameter (CSRF protection) ────────────────────
  const cookieStore = await cookies();
  const storedState = cookieStore.get(`oauth_state_${provider}`)?.value;
  const storedPkceVerifier = cookieStore.get(`oauth_pkce_${provider}`)?.value;

  if (!storedState || !validateState(state, storedState)) {
    return NextResponse.redirect(new URL("/login?error=oauth_state_invalid", request.url));
  }

  // Clean up state cookies after validation
  // (State is single-use — prevent replay attacks)
  const response = NextResponse.next();
  response.cookies.delete(`oauth_state_${provider}`);
  response.cookies.delete(`oauth_pkce_${provider}`);

  if (!storedPkceVerifier) {
    return NextResponse.redirect(new URL("/login?error=oauth_missing_pkce", request.url));
  }

  // ── Step 3: Exchange code for tokens ────────────────────────────────────
  const providerConfig = getProviderConfig(provider);
  const redirectUri = `${process.env.NEXT_PUBLIC_APP_URL}/api/auth/callback/${provider}`;

  let tokenResponse: TokenResponse;
  try {
    const tokenPayload = new URLSearchParams({
      grant_type: "authorization_code",
      code,
      redirect_uri: redirectUri,
      client_id: providerConfig.clientId,
      code_verifier: storedPkceVerifier,
    });

    tokenResponse = await fetch(providerConfig.tokenEndpoint, {
      method: "POST",
      headers: { "Content-Type": "application/x-www-form-urlencoded" },
      body: tokenPayload.toString(),
    }).then((r) => r.json());
  } catch {
    return NextResponse.redirect(new URL("/login?error=oauth_token_failed", request.url));
  }

  if (!tokenResponse.access_token) {
    return NextResponse.redirect(new URL("/login?error=oauth_no_token", request.url));
  }

  // ── Step 4: Validate ID token (OIDC) ──────────────────────────────────────
  const idTokenPayload = await validateIdToken(
    tokenResponse.id_token,
    providerConfig
  );

  if (!idTokenPayload) {
    return NextResponse.redirect(new URL("/login?error=oauth_id_token_invalid", request.url));
  }

  // ── Step 5: Create or update user, create session ─────────────────────────
  const user = await findOrCreateOAuthUser({
    provider,
    providerUserId: idTokenPayload.sub,
    email: idTokenPayload.email,
    name: idTokenPayload.name ?? idTokenPayload.preferred_username,
    avatarUrl: idTokenPayload.picture,
  });

  await createSession(user, tokenResponse.refresh_token);

  // Redirect to dashboard (or originally intended URL)
  const returnUrl = cookieStore.get("oauth_return_url")?.value ?? "/dashboard";
  response.cookies.delete("oauth_return_url");

  return NextResponse.redirect(new URL(returnUrl, request.url));
}

interface TokenResponse {
  access_token: string;
  id_token: string;
  refresh_token?: string;
  expires_in: number;
  token_type: string;
}
```

## Auth.js (NextAuth v5) — OAuth Configuration

```typescript
// auth.ts (NextAuth v5 / Auth.js)
import NextAuth from "next-auth";
import { ZodAdapter } from "next-auth/adapters";
import { db } from "@/lib/db";
import GoogleProvider from "next-auth/providers/google";
import GitHubProvider from "next-auth/providers/github";
import MicrosoftEntraProvider from "next-auth/providers/microsoft-entra-id";
import CredentialsProvider from "next-auth/providers/credentials";
import { z } from "zod";

/**
 * Auth.js (NextAuth v5) configuration.
 * Handles OAuth providers, session strategy, callbacks, and JWT configuration.
 *
 * Session strategy: JWT for stateless sessions, database sessions for refresh rotation.
 * JWT is preferred for SPAs — no DB lookup on every request.
 * Database sessions are needed when you need immediate token revocation.
 */
export const { handlers, auth, signIn, signOut } = NextAuth({
  adapter: ZodAdapter(db), // Custom adapter with Zod schemas

  providers: [
    GoogleProvider({
      clientId: process.env.GOOGLE_CLIENT_ID!,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET!,
      // PKCE is enabled by default in Auth.js — no extra config needed
      authorization: {
        params: {
          scope: "openid email profile",
          prompt: "select_account", // Always show account selector
        },
      },
    }),

    GitHubProvider({
      clientId: process.env.GITHUB_CLIENT_ID!,
      clientSecret: process.env.GITHUB_CLIENT_SECRET!,
      authorization: {
        params: { scope: "read:user user:email" },
      },
    }),

    MicrosoftEntraProvider({
      clientId: process.env.MICROSOFT_CLIENT_ID!,
      clientSecret: process.env.MICROSOFT_CLIENT_SECRET!,
      tenantId: process.env.MICROSOFT_TENANT_ID!,
    }),
  ],

  // JWT-based sessions — stateless, no DB lookup needed
  session: {
    strategy: "jwt",
    maxAge: 30 * 24 * 60 * 60, // 30 days
  },

  // JWT configuration — what claims to include, encryption
  jwt: {
    maxAge: 30 * 24 * 60 * 60, // 30 days
    // Custom payload — include role and permissions in JWT
    async customToken(token, user, account, profile) {
      if (user) {
        token.role = user.role;
        token.permissions = user.permissions;
      }
      return token;
    },
  },

  // Callbacks — control what goes into the session
  callbacks: {
    async jwt({ token, user, account, profile }) {
      // On initial sign in (account present, user present)
      if (account && user) {
        // Fetch full user from DB to get role and permissions
        const dbUser = await db.user.findUnique({
          where: { email: token.email! },
          select: { role: true, permissions: true },
        });
        token.role = dbUser?.role ?? "viewer";
        token.permissions = dbUser?.permissions ?? [];
      }
      return token;
    },

    async session({ session, token }) {
      // Expose role and permissions to the client session
      if (session.user) {
        session.user.id = token.sub!;
        session.user.role = token.role as string;
        session.user.permissions = token.permissions as string[];
      }
      return session;
    },

    async redirect({ url, baseUrl }) {
      // Redirect after sign in — stay on same origin
      if (url.startsWith(baseUrl)) return url;
      // Redirect to dashboard after OAuth sign in
      return baseUrl + "/dashboard";
    },
  },

  pages: {
    signIn: "/login",          // Custom login page
    error: "/login",           // OAuth errors redirect here
    verifyRequest: "/verify",  // Email magic link verification page
  },

  // Security settings
  cookies: {
    sessionToken: {
      name: "next-auth.session-token",
      options: {
        httpOnly: true,
        secure: process.env.NODE_ENV === "production",
        sameSite: "lax",
        path: "/",
      },
    },
  },
});
```

> 📖 **Docs**: [Auth.js Getting Started](https://authjs.dev/getting-started) · [Auth.js OAuth Providers](https://authjs.dev/reference/core/providers)

## Middleware — Protect Routes with Auth.js

```typescript
// middleware.ts
import { auth } from "@/auth";

export default auth((req) => {
  const isLoggedIn = !!req.auth;
  const isPublicPath = ["/login", "/register", "/forgot-password"].some((p) =>
    req.nextUrl.pathname.startsWith(p)
  );
  const isOAuthCallback = req.nextUrl.pathname.startsWith("/api/auth/callback");

  // Allow OAuth callbacks through (they handle their own auth)
  if (isOAuthCallback) return NextResponse.next();

  // Redirect logged-in users away from public pages
  if (isLoggedIn && isPublicPath) {
    return NextResponse.redirect(new URL("/dashboard", req.url));
  }

  // Redirect unauthenticated users to login
  if (!isLoggedIn && !isPublicPath) {
    const loginUrl = new URL("/login", req.url);
    loginUrl.searchParams.set("returnUrl", req.nextUrl.pathname);
    return NextResponse.redirect(loginUrl);
  }

  return NextResponse.next();
});

export const config = {
  matcher: ["/((?!_next/static|_next/image|favicon.ico|api/auth).*)"],
};
```

## OAuth User Registration — Find or Create

```typescript
// lib/auth/oauth-user.ts
import { db } from "@/lib/db";
import { randomBytes } from "node:crypto";

interface OAuthUserInput {
  provider: string;
  providerUserId: string;
  email: string;
  name: string;
  avatarUrl?: string;
}

/**
 * Find existing user by OAuth provider + ID, or create a new user.
 * This is called on every OAuth callback — handles both new signups
 * and returning users who previously signed in with the same provider.
 */
export async function findOrCreateOAuthUser(input: OAuthUserInput) {
  // First, check if this OAuth connection already exists
  const existingConnection = await db.oAuthConnection.findUnique({
    where: {
      provider_providerUserId: {
        provider: input.provider,
        providerUserId: input.providerUserId,
      },
    },
    include: { user: true },
  });

  if (existingConnection) {
    // Returning user — update last used timestamp
    await db.oAuthConnection.update({
      where: { id: existingConnection.id },
      data: { lastUsedAt: new Date() },
    });
    return existingConnection.user;
  }

  // Check if a user with this email already exists (non-OAuth account)
  const existingUser = await db.user.findUnique({
    where: { email: input.email },
  });

  if (existingUser) {
    // Email already registered — link OAuth connection to existing account
    const connection = await db.oAuthConnection.create({
      data: {
        userId: existingUser.id,
        provider: input.provider,
        providerUserId: input.providerUserId,
      },
    });
    return existingUser;
  }

  // New user — create user + OAuth connection in a transaction
  const newUser = await db.$transaction(async (tx) => {
    const user = await tx.user.create({
      data: {
        email: input.email,
        name: input.name,
        avatarUrl: input.avatarUrl,
        role: "viewer", // Default role for new OAuth users
        emailVerified: new Date(), // OAuth email is pre-verified
      },
    });

    await tx.oAuthConnection.create({
      data: {
        userId: user.id,
        provider: input.provider,
        providerUserId: input.providerUserId,
      },
    });

    return user;
  });

  return newUser;
}
```

## ID Token Validation — Full OIDC Checks

```typescript
// lib/auth/validateIdToken.ts
import { createRemoteJWKSet, jwtVerify } from "jose";

/**
 * Validate an OIDC ID token.
 * Must verify: signature, issuer, audience, expiration, nonce.
 *
 * Uses JWKS (JSON Web Key Set) from the IdP — fetched and cached.
 * The IdP's public keys are fetched once and cached.
 */
export async function validateIdToken(
  idToken: string,
  providerConfig: ProviderConfig
): Promise<IdTokenPayload | null> {
  try {
    // JWKS endpoint — contains the IdP's public keys for signature verification
    const JWKS = createRemoteJWKSet(new URL(providerConfig.jwksUri));

    const { payload } = await jwtVerify(idToken, JWKS, {
      // issuer must match exactly — prevents tokens from other IdPs
      issuer: providerConfig.issuer,
      // audience must be your client ID — prevents tokens meant for other apps
      audience: providerConfig.clientId,
      // If nonce was used in /authorize, validate it here
      // nonce: storedNonce,
    });

    return payload as IdTokenPayload;
  } catch (err) {
    console.error("[ID Token Validation Failed]", err);
    return null;
  }
}

interface IdTokenPayload {
  iss: string;           // Issuer — must match IdP
  sub: string;          // Subject — unique user ID at IdP
  aud: string;           // Audience — must be your client ID
  exp: number;           // Expiration
  iat: number;           // Issued at
  nonce?: string;       // Nonce if used in /authorize
  email?: string;
  name?: string;
  preferred_username?: string;
  picture?: string;
}

interface ProviderConfig {
  clientId: string;
  clientSecret: string;
  issuer: string;
  jwksUri: string;
  tokenEndpoint: string;
  authorizationEndpoint: string;
}
```

## Key Insight

> **OAuth without PKCE is not secure for SPAs — the authorization code can be intercepted on the network, and without PKCE, the attacker exchanges it for tokens without any secret. Always use PKCE for browser-based OAuth clients, validate the state parameter on every callback to prevent CSRF, and verify the ID token's issuer and audience before trusting any user identity claim.**

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| OAuth without PKCE in SPA | Authorization code intercepted → attacker exchanges for tokens | Use PKCE — code_verifier is needed for token exchange |
| No state parameter validation | CSRF on OAuth callback → attacker binds victim's session | Generate random state, store in cookie, validate on callback |
| Not validating ID token audience | Token meant for another app (different aud) is accepted | Always validate `aud` equals your client ID |
| Storing refresh token in localStorage | XSS can steal refresh token → long-lived account access | Store refresh token in httpOnly cookie — never in JS storage |
| Not cleaning up state cookie after use | State can be replayed — attacker uses captured state | Delete state cookie immediately after validation |
| Allowing redirect URI wildcards | Attacker registers malicious redirect URI → authorization code goes to attacker | Validate exact redirect URI match — no wildcards, no subdirectories |
| Not handling OAuth errors | User sees blank page or gets stuck | Handle `error` query param on callback — redirect to login with message |
| Trusting OAuth user info without validation | Provider returns malicious data — email can be forged in some flows | Always use ID token claims, not userinfo endpoint, for identity |
| Long-lived access tokens from OAuth | Stolen tokens remain valid for hours/days | Keep OAuth access token TTL short (1 hour), use refresh to get new ones |
| Not linking OAuth accounts to existing email | User with email already registered can't link their OAuth account | On callback, check if email exists → offer to link existing account |