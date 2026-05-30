# Server Actions + Zod Validation in Next.js

## What It Does

Server Actions are async functions that run on the server and can be invoked directly from React components (without an API route). Zod validates all incoming data — form state, JSON bodies, URL params — before any mutation logic executes. This closes the gap where client-side validation is stripped or bypassed and ensures every mutation has a typed, validated input.

## Why It Matters

```
Without Zod Validation on Server Actions:
  User submits form → client-side validation passes → network intercepted with Burp Suite
  Attacker modifies fields (price: 100 → price: 1, role: user → role: admin)
  Server action receives tampered data → processes without checking types
            → Price manipulation, privilege escalation, data corruption

With Zod + Server Actions:
  tampered data arrives → z.schema.parse() throws ZodError → 400 returned
  invalid fields are stripped → only validated data reaches business logic
            → Attacker's modified fields never reach database
```

## Zod Schema — Shared Input Validation

Define a schema once, use it in both the client (for React Hook Form) and the server (for Server Action validation). Types are derived from the schema — no duplication.

```typescript
// schemas/order.ts
import { z } from "zod";

export const orderItemSchema = z.object({
  productId: z.string().uuid("Invalid product ID format"),
  quantity: z.number().int().positive("Quantity must be a positive integer").max(100),
  unitPrice: z.number().positive("Unit price must be positive"),
});

export const createOrderSchema = z.object({
  items: z.array(orderItemSchema).min(1, "Order must have at least one item"),
  shippingAddress: z.object({
    street: z.string().min(5, "Street address is required").max(200),
    city: z.string().min(2, "City is required").max(100),
    state: z.string().length(2, "Use 2-letter state code"),
    zipCode: z
      .string()
      .regex(/^\d{5}(-\d{4})?$/, "Invalid US ZIP code format"),
    country: z.string().length(2).default("US"),
  }),
  // Prevent price manipulation — compute from product IDs server-side
  // Client sends this for display only, never trust for processing
  totalAmount: z.number().optional(),
  paymentMethodId: z.string().uuid("Invalid payment method"),
  notes: z.string().max(500).optional(),
});

// Infer TypeScript type from schema — single source of truth
export type CreateOrderInput = z.infer<typeof createOrderSchema>;
```

> 📖 **Docs**: [Zod Schemas](https://zod.dev/?id=primitives) · [Zod .infer](https://zod.dev/?id=infer) · [Zod .refine](https://zod.dev/?id=refine)

## Server Action — Full Validation Pipeline

```typescript
// app/actions.ts
"use server";

import { z } from "zod";
import { createOrderSchema, type CreateOrderInput } from "@/schemas/order";
import { auth } from "@/lib/auth"; // Your auth implementation

export async function createOrder(formData: FormData | Partial<CreateOrderInput>) {
  /**
   * Step 1: Authenticate — reject if not logged in
   * Server Actions don't have access to cookies automatically in Next.js 14+
   * Pass the validated session or throw early
   */
  const session = await auth();
  if (!session?.user) {
    throw new Error("Unauthorized — must be logged in to create orders");
  }

  /**
   * Step 2: Parse input — convert FormData or JSON to typed object
   * If input doesn't match schema shape, Zod throws immediately
   */
  let rawInput: Partial<CreateOrderInput>;

  if (formData instanceof FormData) {
    // Convert FormData to plain object for Zod
    rawInput = {
      items: JSON.parse(formData.get("items") as string ?? "[]"),
      shippingAddress: {
        street: formData.get("street") as string,
        city: formData.get("city") as string,
        state: formData.get("state") as string,
        zipCode: formData.get("zipCode") as string,
        country: (formData.get("country") as string) || "US",
      },
      paymentMethodId: formData.get("paymentMethodId") as string,
      notes: formData.get("notes") as string | undefined,
    };
  } else {
    rawInput = formData;
  }

  /**
   * Step 3: Validate with Zod — throws ZodError if invalid
   * safeParse returns { success: true, data } or { success: false, error }
   * Use parse() in Server Actions — you want it to throw on bad input
   */
  let validatedInput: CreateOrderInput;
  try {
    validatedInput = createOrderSchema.parse(rawInput);
  } catch (err) {
    if (err instanceof z.ZodError) {
      // Return validation errors to client for display
      return {
        success: false,
        errors: err.flatten().fieldErrors,
        message: "Validation failed — see field errors below",
      };
    }
    throw err; // Re-throw non-Zod errors (network, DB, etc.)
  }

  /**
   * Step 4: Server-side price validation
   * NEVER trust the totalAmount from the client — recalculate from products
   * This prevents price manipulation attacks where attacker sets price: 1
   */
  const productIds = validatedInput.items.map((i) => i.productId);
  const products = await db.product.findMany({
    where: { id: { in: productIds } },
    select: { id: true, price: true, inventory: true },
  });

  const productMap = new Map(products.map((p) => [p.id, p]));
  let computedTotal = 0;

  for (const item of validatedInput.items) {
    const product = productMap.get(item.productId);
    if (!product) {
      return {
        success: false,
        errors: { items: [`Product ${item.productId} not found`] },
      };
    }
    if (product.inventory < item.quantity) {
      return {
        success: false,
        errors: { items: [`Insufficient inventory for product ${item.productId}`] },
      };
    }
    computedTotal += product.price * item.quantity;
  }

  /**
   * Step 5: Database transaction — create order + update inventory
   * Use a transaction so partial failures (one product out of stock) don't
   * leave the database in an inconsistent state
   */
  const order = await db.$transaction(async (tx) => {
    const created = await tx.order.create({
      data: {
        userId: session.user.id,
        items: validatedInput.items,
        shippingAddress: validatedInput.shippingAddress,
        // Use computed total, not client-provided total
        totalAmount: computedTotal,
        paymentMethodId: validatedInput.paymentMethodId,
        notes: validatedInput.notes,
        status: "pending",
      },
    });

    // Decrement inventory for each item
    for (const item of validatedInput.items) {
      await tx.product.update({
        where: { id: item.productId },
        data: { inventory: { decrement: item.quantity } },
      });
    }

    return created;
  });

  /**
   * Step 6: Revalidate related queries so the UI updates immediately
   * This ensures the user's order list shows the new order without page reload
   */
  // revalidatePath("/dashboard/orders"); // Uncomment when using router

  return {
    success: true,
    orderId: order.id,
    totalAmount: computedTotal,
  };
}
```

> 📖 **Docs**: [Next.js Server Actions](https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations) · [Zod safeParse vs parse](https://zod.dev/?id=safeparse)

## Client Component — Invoke Server Action with useActionState

```typescript
// app/dashboard/orders/new/page.tsx
"use client";

import { useActionState } from "react";
import { createOrder } from "@/app/actions";
import { createOrderSchema } from "@/schemas/order";

type OrderActionState = {
  success: boolean;
  errors?: Record<string, string[]>;
  message?: string;
  orderId?: string;
  totalAmount?: number;
};

export default function NewOrderPage() {
  const [state, formAction, isPending] = useActionState<OrderActionState, FormData>(
    createOrder,
    null
  );

  return (
    <form action={formAction}>
      {/* Display non-field errors */}
      {state?.message && !state.success && (
        <p role="alert" style={{ color: "red" }}>
          {state.message}
        </p>
      )}

      {/* Items — JSON stringified for FormData transport */}
      <input type="hidden" name="items" value={JSON.stringify([])} />

      <fieldset>
        <legend>Shipping Address</legend>
        <div>
          <label htmlFor="street">Street</label>
          <input name="street" id="street" required />
          {state?.errors?.shippingAddress?.street && (
            <span role="alert">{state.errors.shippingAddress.street[0]}</span>
          )}
        </div>

        <div>
          <label htmlFor="city">City</label>
          <input name="city" id="city" required />
        </div>

        <div>
          <label htmlFor="state">State (2-letter code)</label>
          <input name="state" id="state" maxLength={2} pattern="[A-Z]{2}" />
          {state?.errors?.shippingAddress?.state && (
            <span role="alert">{state.errors.shippingAddress.state[0]}</span>
          )}
        </div>

        <div>
          <label htmlFor="zipCode">ZIP Code</label>
          <input name="zipCode" id="zipCode" pattern="^\d{5}(-\d{4})?$" />
          {state?.errors?.shippingAddress?.zipCode && (
            <span role="alert">{state.errors.shippingAddress.zipCode[0]}</span>
          )}
        </div>
      </fieldset>

      <div>
        <label htmlFor="paymentMethodId">Payment Method</label>
        <select name="paymentMethodId" id="paymentMethodId" required>
          <option value="">Select payment method</option>
          <option value="pm_card_visa">Visa ending in 4242</option>
          <option value="pm_card_mastercard">Mastercard ending in 5555</option>
        </select>
      </div>

      <div>
        <label htmlFor="notes">Order Notes (optional)</label>
        <textarea name="notes" id="notes" maxLength={500} rows={3} />
      </div>

      <button type="submit" disabled={isPending}>
        {isPending ? "Placing Order..." : "Place Order"}
      </button>

      {state?.success && (
        <p role="status">
          Order placed! ID: {state.orderId}, Total: ${state.totalAmount}
        </p>
      )}
    </form>
  );
}
```

> 📖 **Docs**: [React useActionState](https://react.dev/reference/react/useActionState) · [React Hook Form](https://react-hook-form.com/docs/useform) with `zodResolver` for richer client validation

## Environment Variable Validation at Startup

Validate environment variables at server startup so misconfigured deployments fail immediately rather than quietly corrupting behavior.

```typescript
// lib/env.ts
import { z } from "zod";

const envSchema = z.object({
  // Public — safe to expose to client
  NEXT_PUBLIC_API_URL: z.string().url("NEXT_PUBLIC_API_URL must be a valid URL"),
  NEXT_PUBLIC_APP_ENV: z.enum(["development", "test", "production"]).default("production"),

  // Private — server-only, never sent to client
  DATABASE_URL: z.string().url("DATABASE_URL must be a configured"),
  AUTH_SECRET: z.string().min(32, "AUTH_SECRET must be at least 32 characters"),
  REDIS_URL: z.string().url().optional(),

  // AWS — never expose to client even via NEXT_PUBLIC_
  AWS_ACCESS_KEY_ID: z.string().optional(),
  AWS_SECRET_ACCESS_KEY: z.string().optional(),
});

/**
 * Validate env vars at module load time.
 * If any required var is missing/wrong type, Next.js fails to start
 * rather than running with undefined configs and producing hard-to-debug errors.
 */
const parsed = envSchema.safeParse(process.env);

if (!parsed.success) {
  console.error("❌ Invalid environment variables:", parsed.error.flatten().fieldErrors);
  throw new Error(
    "Environment variable validation failed. Check .env.local and deployment config."
  );
}

export const env = parsed.data;
```

> 📖 **Docs**: [Next.js Environment Variables](https://nextjs.org/docs/app/building-your-application/configuring/environment-variables) · [Zod .default](https://zod.dev/?id=default)

## Key Insight

> **Server Actions are just RPC endpoints with a convenient calling convention — they have the same vulnerabilities as REST APIs (injection, mass assignment, missing authorization). Every Server Action must validate input with Zod and enforce authorization before any mutation, or it's a backdoor into your database.**

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Trusting `request.formData()` without Zod validation | FormData keys can be forged or omitted — arrays can be sent as strings | Pipe formData through `createOrderSchema.parse()` before processing |
| Passing computed values (price, total) from client | Attacker modifies hidden fields to set price: 1 | Always compute totals server-side from product DB records |
| No authorization check in Server Action | Authenticated user can call the action — but do they own the resource? | Check `session.user.id === resource.userId` before any mutation |
| Using `.parse()` in production without error handling | Zod parse throws — uncaught exceptions become 500 errors | Wrap in try/catch, return `{ success: false, errors }` to client |
| Storing sensitive data (passwords, tokens) in form fields | Hidden inputs are visible in page source, logged in server access logs | Use server-side session storage, never form fields for secrets |