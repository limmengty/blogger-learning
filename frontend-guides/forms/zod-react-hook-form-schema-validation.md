# Zod + React Hook Form — Schema-First Validation

## What It Does

Define a Zod schema as the single source of truth for form structure, derive TypeScript types from it (`z.infer<>`), use `zodResolver` to bridge it to React Hook Form, and validate API responses at the boundary before any business logic processes the data. Types flow from schema to form to server — no duplication, no drift.

## Why It Matters

```mermaid
sequenceDiagram
    participant C as Client Form
    participant RHF as React Hook Form
    participant Z as Zod Schema
    participant S as Server Action
    participant DB as Database

    C->>RHF: User submits form (price tampered: 1)
    RHF->>Z: schema.safeParse(formData)
    Z-->>RHF: { success: false, error: ZodError }
    RHF->>C: Display field errors<br/>No API call made

    Note over C,RHF: Client validation catches obvious tampering

    C->>S: Valid form data (price still tampered)
    S->>Z: schema.parse(rawInput)
    Z-->>S: ZodError (price must be positive)
    S->>C: { success: false, errors }
    C->>RHF: Hydrate server errors via setError()

    Note over S,DB: Server rejects — DB never sees tampered data
```

**Without Zod:**
- Client validation only → attacker bypasses with curl/Postman
- No type safety → `formData.get("price")` returns `FormDataEntryValue`, not `number`
- Server receives `string` instead of `number` → silent coercion or hard-to-debug errors
- Schema drift → form fields don't match server expectations

**With Zod:**
- Client and server share the same schema → consistent validation everywhere
- Type inference from schema → TypeScript catches field mismatches at compile time
- Tampering caught at client, rejected at server, never reaches DB

## Zod Schema — Source of Truth

```typescript
// schemas/invoice.ts
import { z } from "zod";

// Define once, use everywhere: client form + server action + API response
export const invoiceItemSchema = z.object({
  id: z.string().uuid(),
  description: z.string().min(5).max(500),
  quantity: z.number().int().positive().max(9999),
  unitPrice: z.number().positive().multipleOf(0.01),
});

export const createInvoiceSchema = z.object({
  clientId: z.string().uuid("Invalid client ID"),
  invoiceNumber: z
    .string()
    .regex(/^INV-\d{6}$/, "Invoice number must be INV-000000 format"),
  items: z.array(invoiceItemSchema).min(1, "At least one line item required"),
  dueDate: z.coerce.date().refine(
    (date) => date >= new Date(),
    "Due date must be in the future"
  ),
  notes: z.string().max(1000).optional(),
  // NEVER accept total from client — always compute server-side
  // Include as optional so the schema accepts the field but ignores it
  totalAmount: z.number().optional(),
});

// Discriminated union for invoice status updates
export const invoiceStatusSchema = z.discriminatedUnion("status", [
  z.object({
    status: z.literal("draft"),
    // Draft can be edited freely
    items: z.array(invoiceItemSchema),
  }),
  z.object({
    status: z.literal("sent"),
    // Sent invoices cannot change items — only due date and notes
    items: z.array(invoiceItemSchema).optional(),
    dueDate: z.coerce.date().optional(),
    notes: z.string().max(1000).optional(),
  }),
  z.object({
    status: z.literal("paid"),
    // Paid invoices are immutable — no changes allowed
  }),
]);

// Infer types from schema — single source of truth, no duplication
export type CreateInvoiceInput = z.infer<typeof createInvoiceSchema>;
export type InvoiceItem = z.infer<typeof invoiceItemSchema>;
export type InvoiceStatusUpdate = z.infer<typeof invoiceStatusSchema>;

// Partial schema for PATCH requests — all fields optional
export const updateInvoiceSchema = createInvoiceSchema.partial();
export type UpdateInvoiceInput = z.infer<typeof updateInvoiceSchema>;
```

> 📖 **Docs**: [Zod Schemas](https://zod.dev/?id=primitives) · [Zod .infer](https://zod.dev/?id=infer) · [Zod Discriminated Union](https://zod.dev/?id=discriminated-unions)

## React Hook Form + zodResolver

```typescript
// components/InvoiceForm.tsx
"use client";

import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { createInvoiceSchema, type CreateInvoiceInput } from "@/schemas/invoice";
import { useActionState } from "react";
import { createInvoice } from "@/app/actions";

export function InvoiceForm({ clientId }: { clientId: string }) {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
    setError,  // For server error hydration
  } = useForm<CreateInvoiceInput>({
    resolver: zodResolver(createInvoiceSchema),
    // Validate on blur — less jarring than onChange validation
    mode: "onBlur",
    // Validate all fields on submit — catches all errors at once
    reValidateMode: "onSubmit",
    defaultValues: {
      clientId,
      items: [{ id: crypto.randomUUID(), description: "", quantity: 1, unitPrice: 0 }],
      dueDate: new Date(Date.now() + 30 * 24 * 60 * 60 * 1000),
    },
  });

  const [state, formAction, isPending] = useActionState(createInvoice, null);

  // Hydrate server errors back into the form via setError
  // This runs when the server action returns { success: false, errors }
  useEffect(() => {
    if (state?.errors) {
      Object.entries(state.errors).forEach(([field, messages]) => {
        const fieldName = field as keyof CreateInvoiceInput;
        if (Array.isArray(messages) && messages[0]) {
          setError(fieldName, { type: "server-error", message: messages[0] });
        }
      });
    }
  }, [state, setError]);

  return (
    <form action={formAction} onSubmit={handleSubmit(formAction)}>
      <input type="hidden" name="clientId" value={clientId} />

      {/* Invoice Number */}
      <div>
        <label htmlFor="invoiceNumber">Invoice Number</label>
        <input
          id="invoiceNumber"
          {...register("invoiceNumber")}
          placeholder="INV-000001"
        />
        {errors.invoiceNumber && (
          <span role="alert">{errors.invoiceNumber.message}</span>
        )}
      </div>

      {/* Due Date */}
      <div>
        <label htmlFor="dueDate">Due Date</label>
        <input
          id="dueDate"
          type="date"
          {...register("dueDate", { valueAsDate: true })}
        />
        {errors.dueDate && (
          <span role="alert">{errors.dueDate.message}</span>
        )}
      </div>

      {/* Notes */}
      <div>
        <label htmlFor="notes">Notes</label>
        <textarea
          id="notes"
          {...register("notes")}
          rows={3}
          maxLength={1000}
        />
        {errors.notes && (
          <span role="alert">{errors.notes.message}</span>
        )}
      </div>

      {/* Line Items — useFieldArray for dynamic add/remove */}
      <LineItems register={register} errors={errors} control={control} />

      <button type="submit" disabled={isPending}>
        {isPending ? "Creating..." : "Create Invoice"}
      </button>

      {state?.success && (
        <p role="status">Invoice created! ID: {state.invoiceId}</p>
      )}
    </form>
  );
}
```

> 📖 **Docs**: [React Hook Form useForm](https://react-hook-form.com/docs/useform) · [zodResolver](https://github.com/react-hook-form/resolvers#zod) · [setError](https://react-hook-form.com/docs/useform/seterror)

## useFieldArray — Dynamic Line Items

```typescript
// components/LineItems.tsx
import { useFieldArray, UseFormRegister, FieldErrors } from "react-hook-form";
import { type CreateInvoiceInput } from "@/schemas/invoice";

type LineItemsProps = {
  register: UseFormRegister<CreateInvoiceInput>;
  errors: FieldErrors<CreateInvoiceInput>;
  control: any; // UseFormControls type in real code
};

export function LineItems({ register, errors, control }: LineItemsProps) {
  const { fields, append, remove } = useFieldArray({
    control,
    name: "items",  // Matches z.array() field in schema
  });

  return (
    <fieldset>
      <legend>Line Items</legend>

      {fields.map((field, index) => (
        <div key={field.id} className="line-item">
          <input
            type="hidden"
            {...register(`items.${index}.id`)}
            defaultValue={field.id}
          />

          <div>
            <label htmlFor={`items.${index}.description`}>Description</label>
            <input
              id={`items.${index}.description`}
              {...register(`items.${index}.description`)}
              placeholder="Consulting services — Q2 2024"
            />
            {errors.items?.[index]?.description && (
              <span role="alert">{errors.items[index].description.message}</span>
            )}
          </div>

          <div>
            <label htmlFor={`items.${index}.quantity`}>Qty</label>
            <input
              id={`items.${index}.quantity`}
              type="number"
              min="1"
              max="9999"
              {...register(`items.${index}.quantity`, { valueAsNumber: true })}
            />
            {errors.items?.[index]?.quantity && (
              <span role="alert">{errors.items[index].quantity.message}</span>
            )}
          </div>

          <div>
            <label htmlFor={`items.${index}.unitPrice`}>Unit Price ($)</label>
            <input
              id={`items.${index}.unitPrice`}
              type="number"
              step="0.01"
              min="0"
              {...register(`items.${index}.unitPrice`, { valueAsNumber: true })}
            />
            {errors.items?.[index]?.unitPrice && (
              <span role="alert">{errors.items[index].unitPrice.message}</span>
            )}
          </div>

          <button type="button" onClick={() => remove(index)}>
            Remove
          </button>
        </div>
      ))}

      <button
        type="button"
        onClick={() =>
          append({
            id: crypto.randomUUID(),
            description: "",
            quantity: 1,
            unitPrice: 0,
          })
        }
      >
        + Add Line Item
      </button>
    </fieldset>
  );
}
```

> 📖 **Docs**: [React Hook Form useFieldArray](https://react-hook-form.com/docs/usefieldarray)

## API Response Validation — Prevent JSON Injection

```typescript
// lib/api/validateResponse.ts
import { z } from "zod";

/**
 * Validate an API response before using it in your application.
 * Prevents JSON injection where attacker responds with:
 * { "user": { "role": "admin" } } — extra fields you don't expect
 * or with unexpected data shapes that break your assumptions.
 */
export function validateResponse<T>(
  data: unknown,
  schema: z.Schema<T>
): { success: true; data: T } | { success: false; error: z.ZodError } {
  const result = schema.safeParse(data);
  return result;
}

// Usage in a fetch wrapper or TanStack Query
async function fetchInvoice(invoiceId: string): Promise<Invoice> {
  const response = await fetch(`/api/invoices/${invoiceId}`);

  if (!response.ok) {
    throw new Error(`Failed to fetch invoice: ${response.status}`);
  }

  // Parse JSON manually — don't assume it matches expected shape
  const raw = await response.json();

  // Validate against schema — strips unexpected fields, throws on missing required ones
  const result = validateResponse(raw, createInvoiceSchema);

  if (!result.success) {
    // Log for security monitoring — this might be an injection attempt
    console.error("[API RESPONSE VALIDATION FAILED]", result.error.flatten());
    throw new Error("Invoice data corrupted — contact support");
  }

  return result.data;
}

// Example: validating an API response for a user list
const userListSchema = z.object({
  users: z.array(
    z.object({
      id: z.string().uuid(),
      email: z.string().email(),
      role: z.enum(["admin", "editor", "viewer"]),
      // Explicitly list fields you expect — ignore everything else
      createdAt: z.string().datetime(),
    })
  ),
  total: z.number().int().nonnegative(),
  page: z.number().int().positive(),
});

async function fetchUserList(): Promise<z.infer<typeof userListSchema>> {
  const response = await fetch("/api/users");
  const raw = await response.json();
  const result = validateResponse(raw, userListSchema);
  if (!result.success) throw new Error("Invalid user list response");
  return result.data;
}
```

> 📖 **Docs**: [Zod safeParse](https://zod.dev/?id=safeparse) · [TanStack Query](https://tanstack.com/query/latest/docs/framework/react/overview)

## Custom Validator — Cross-Field Validation with .refine

```typescript
// schemas/invoice.ts — add custom validation beyond field-level checks

export const createInvoiceSchema = z.object({
  clientId: z.string().uuid(),
  invoiceNumber: z.string().regex(/^INV-\d{6}$/),
  items: z.array(invoiceItemSchema).min(1),
  dueDate: z.coerce.date(),
  notes: z.string().max(1000).optional(),
})
  .refine(
    (data) => {
      // Cross-field check: due date must be at least 7 days from now for new invoices
      const sevenDaysFromNow = new Date(Date.now() + 7 * 24 * 60 * 60 * 1000);
      return data.dueDate >= sevenDaysFromNow;
    },
    {
      message: "Due date must be at least 7 days from today",
      path: ["dueDate"],
    }
  )
  .refine(
    (data) => {
      // Check: total line items don't exceed max invoice value
      const total = data.items.reduce(
        (sum, item) => sum + item.quantity * item.unitPrice,
        0
      );
      return total <= 1_000_000; // $1M max per invoice
    },
    {
      message: "Invoice total exceeds maximum allowed value ($1,000,000)",
      path: ["items"],
    }
  );

// For more complex cross-field validation that needs access to the AST
export const complexSchema = z
  .object({ startDate: z.string(), endDate: z.string() })
  .superRefine((data, ctx) => {
    const start = new Date(data.startDate);
    const end = new Date(data.endDate);
    if (end <= start) {
      ctx.addIssue({
        code: z.ZodIssueCode.custom,
        message: "End date must be after start date",
        path: ["endDate"],
      });
    }
    if (end.getTime() - start.getTime() > 365 * 24 * 60 * 60 * 1000) {
      ctx.addIssue({
        code: z.ZodIssueCode.too_big,
        message: "Date range cannot exceed 1 year",
        path: ["endDate"],
      });
    }
  });
```

> 📖 **Docs**: [Zod .refine](https://zod.dev/?id=refine) · [Zod .superRefine](https://zod.dev/?id=superrefine)

## Key Insight

> **A Zod schema is a contract between your form and your server — if the schema accepts it, the server processes it. Client validation is for UX; server validation is for security. Both must pass, but never trust client validation alone to protect your server or database.**

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Using `z.any` or `z.unknown` then manually casting | Bypasses validation — no type safety, no runtime checks | Use `z.object({...})` with explicit fields |
| Sharing schema between client and server via separate file | Two files can drift — import from shared package | Import same schema file from `@/schemas/invoice` in both client and server |
| Skipping server-side validation | Client validation can be bypassed with curl/Postman/inspect | Always validate again in Server Action or API route |
| Storing unvalidated JSON in DB | Response from external API may contain injection payloads | Validate external API responses before storing in DB |
| `z.infer<>` used inconsistently | Form uses `z.infer<>` but server uses manual types → drift | Use `CreateInvoiceInput` everywhere — single type from schema |
| `z.any()` for "quick prototyping" | Becomes production code — no runtime safety | Replace with proper `z.object({...})` before shipping |
| Not using `.optional()` for truly optional fields | Required fields throw on missing — confusing UX vs server errors | Mark genuinely optional fields with `.optional()` |
| Custom validators without `.refine` | Complex validation inside the form component instead of schema | Move complex checks to `.refine()` or `.superRefine()` in the schema |