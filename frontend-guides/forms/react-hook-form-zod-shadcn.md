# React Hook Form + Zod + shadcn/ui Integration

## What It Does

Combines React Hook Form (form state management), Zod (schema validation), and shadcn/ui (accessible components) into a production form workflow. Zod schemas define the single source of truth for form shape, `zodResolver` bridges them to React Hook Form, server errors are hydrated back into fields via `setError`, and shadcn/ui components handle accessibility and consistent styling.

## Why It Matters

```mermaid
sequenceDiagram
    participant U as User
    participant F as React Hook Form
    participant Z as Zod Schema
    participant S as Server

    U->>F: Fill form, submit
    F->>Z: schema.safeParse(formData)
    Z-->>F: { success: false, error: ZodError }
    F->>U: Inline field errors (no server call)

    Note over F,Z: Client validation catches obvious issues fast

    U->>F: Form valid, submit again
    F->>S: POST /api/orders (formData)
    S->>Z: serverSchema.parse(body)
    Z-->>S: { success: false, error: ZodError }
    S-->>F: { errors: { price: ["must be positive"] } }
    F->>U: Hydrate server errors via setError()

    Note over S: Server rejects — never reaches business logic
```

**Without integration:**
- Manual `useState` for form fields → verbose, no shared validation
- Server errors not mapped to fields → users don't see what went wrong
- Each form reinventing validation logic → inconsistent, easy to miss cases

**With integrated stack:**
- One Zod schema used in: form validation, API validation, type inference
- `zodResolver` → React Hook Form validates against Zod schema automatically
- `setError` hydrates server errors → same UX for client and server errors

## Zod Schema — Shared Between Client and Server

```typescript
// schemas/invoice.ts
import { z } from "zod";

/**
 * Invoice creation schema — used in both:
 * 1. React Hook Form (client) via zodResolver
 * 2. Server Action / API route (server) via schema.parse()
 *
 * Single source of truth — both client and server validate the same way.
 */
export const invoiceItemSchema = z.object({
  id: z.string().uuid().default(() => crypto.randomUUID()),
  description: z
    .string()
    .min(5, "Description must be at least 5 characters")
    .max(500, "Description cannot exceed 500 characters"),
  quantity: z
    .number()
    .int("Quantity must be a whole number")
    .positive("Quantity must be greater than zero")
    .max(9999, "Maximum quantity per line item is 9999"),
  unitPrice: z
    .number()
    .positive("Unit price must be greater than zero")
    .multipleOf(0.01, "Price must be in cents (no half-cent)"),
});

export const createInvoiceSchema = z.object({
  clientId: z.string().uuid("Invalid client ID"),
  invoiceNumber: z
    .string()
    .regex(/^INV-\d{6}$/, "Invoice number must be format INV-000000"),
  issueDate: z.coerce.date(),
  dueDate: z.coerce.date().refine(
    (date) => date > new Date(),
    "Due date must be in the future"
  ),
  items: z
    .array(invoiceItemSchema)
    .min(1, "At least one line item is required")
    .max(100, "Maximum 100 line items per invoice"),
  notes: z.string().max(2000).optional().or(z.literal("")),
  // Never accept total from client — always compute server-side
  // This field is validated but IGNORED in the server action
  totalAmount: z.number().optional(),
});

export type CreateInvoiceInput = z.infer<typeof createInvoiceSchema>;

// Partial schema for editing existing invoices
export const updateInvoiceSchema = createInvoiceSchema
  .pick({
    clientId: true,
    invoiceNumber: true,
    issueDate: true,
    dueDate: true,
    notes: true,
    items: true,
  })
  .partial()
  .extend({});

export type UpdateInvoiceInput = z.infer<typeof updateInvoiceSchema>;

// Discriminated union for invoice status workflow
export const invoiceStatusUpdateSchema = z.discriminatedUnion("status", [
  z.object({
    status: z.literal("draft"),
    items: z.array(invoiceItemSchema).min(1),
    dueDate: z.coerce.date(),
  }),
  z.object({
    status: z.literal("sent"),
    // Once sent, cannot modify items — only due date and notes
    items: z.array(invoiceItemSchema).optional(),
    dueDate: z.coerce.date().optional(),
    notes: z.string().max(2000).optional(),
  }),
  z.object({
    status: z.literal("paid"),
    // Paid invoices are immutable — no changes allowed
    paidAt: z.coerce.date(),
    paymentMethod: z.enum(["bank_transfer", "credit_card", "check"]),
  }),
]);

export type InvoiceStatusUpdate = z.infer<typeof invoiceStatusUpdateSchema>;
```

> 📖 **Docs**: [Zod Schemas](https://zod.dev/?id=primitives) · [Zod discriminatedUnion](https://zod.dev/?id=discriminated-unions) · [Zod .partial](https://zod.dev/?id=partial)

## React Hook Form + zodResolver Setup

```typescript
// components/forms/InvoiceForm.tsx
"use client";

import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { createInvoiceSchema, type CreateInvoiceInput } from "@/schemas/invoice";
import { useActionState, useEffect } from "react";
import { createInvoice } from "@/app/actions";
import { useFieldArray, Controller } from "react-hook-form";
import {
  Form,
  FormControl,
  FormDescription,
  FormField,
  FormItem,
  FormLabel,
  FormMessage,
} from "@/components/ui/form";
import { Input } from "@/components/ui/input";
import { Button } from "@/components/ui/button";
import { Textarea } from "@/components/ui/textarea";
import {
  Select,
  SelectContent,
  SelectItem,
  SelectTrigger,
  SelectValue,
} from "@/components/ui/select";

type ActionState = {
  success: boolean;
  errors?: Record<string, string[]>;
  invoiceId?: string;
};

export function InvoiceForm({ clients }: { clients: Client[] }) {
  // useActionState — React 19 / Next.js 15 way to handle form action state
  const [state, formAction, isPending] = useActionState<ActionState, FormData>(
    createInvoice,
    null
  );

  const form = useForm<CreateInvoiceInput>({
    resolver: zodResolver(createInvoiceSchema),
    // Validate on blur — less jarring than onChange
    mode: "onBlur",
    // Validate all fields on submit — catch everything at once
    reValidateMode: "onSubmit",
    defaultValues: {
      invoiceNumber: "",
      issueDate: new Date(),
      dueDate: new Date(Date.now() + 30 * 24 * 60 * 60 * 1000),
      items: [
        { id: crypto.randomUUID(), description: "", quantity: 1, unitPrice: 0 },
      ],
      notes: "",
    },
  });

  const { fields, append, remove } = useFieldArray({
    control: form.control,
    name: "items",
  });

  // ── Server Error Hydration ─────────────────────────────────────────────
  // Map server ZodError to React Hook Form field errors
  useEffect(() => {
    if (state?.errors) {
      Object.entries(state.errors).forEach(([field, messages]) => {
        const formField = field as keyof CreateInvoiceInput;
        if (Array.isArray(messages) && messages[0]) {
          form.setError(formField, {
            type: "server-error",
            message: messages[0],
          });
        }
      });
    }
  }, [state, form]);

  // Serialize form data for FormData transport
  function handleSubmit(values: CreateInvoiceInput) {
    const formData = new FormData();
    formData.set("clientId", values.clientId);
    formData.set("invoiceNumber", values.invoiceNumber);
    formData.set("issueDate", values.issueDate.toISOString());
    formData.set("dueDate", values.dueDate.toISOString());
    formData.set("items", JSON.stringify(values.items));
    formData.set("notes", values.notes ?? "");

    formAction(formData);
  }

  return (
    <Form {...form}>
      <form onSubmit={form.handleSubmit(handleSubmit)} className="space-y-6">
        {/* Global error message */}
        {state?.message && !state.success && (
          <div className="rounded-md bg-red-50 p-4 text-red-600 text-sm">
            {state.message}
          </div>
        )}

        {/* Client Selection */}
        <FormField
          control={form.control}
          name="clientId"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Client</FormLabel>
              <FormControl>
                <Select onValueChange={field.onChange} defaultValue={field.value}>
                  <SelectTrigger>
                    <SelectValue placeholder="Select a client" />
                  </SelectTrigger>
                  <SelectContent>
                    {clients.map((client) => (
                      <SelectItem key={client.id} value={client.id}>
                        {client.name} ({client.email})
                      </SelectItem>
                    ))}
                  </SelectContent>
                </Select>
              </FormControl>
              <FormDescription>Select the client for this invoice</FormDescription>
              <FormMessage />
            </FormItem>
          )}
        />

        {/* Invoice Number + Issue Date (row layout) */}
        <div className="grid grid-cols-2 gap-4">
          <FormField
            control={form.control}
            name="invoiceNumber"
            render={({ field }) => (
              <FormItem>
                <FormLabel>Invoice Number</FormLabel>
                <FormControl>
                  <Input placeholder="INV-000001" {...field} />
                </FormControl>
                <FormMessage />
              </FormItem>
            )}
          />

          <FormField
            control={form.control}
            name="issueDate"
            render={({ field }) => (
              <FormItem>
                <FormLabel>Issue Date</FormLabel>
                <FormControl>
                  <Input
                    type="date"
                    value={field.value instanceof Date ? field.value.toISOString().split("T")[0] : ""}
                    onChange={(e) => field.onChange(new Date(e.target.value))}
                  />
                </FormControl>
                <FormMessage />
              </FormItem>
            )}
          />
        </div>

        {/* Due Date */}
        <FormField
          control={form.control}
          name="dueDate"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Due Date</FormLabel>
              <FormControl>
                <Input
                  type="date"
                  value={field.value instanceof Date ? field.value.toISOString().split("T")[0] : ""}
                  onChange={(e) => field.onChange(new Date(e.target.value))}
                />
              </FormControl>
              <FormMessage />
            </FormItem>
          )}
        />

        {/* Line Items — Dynamic Field Array */}
        <div className="space-y-4">
          <div className="flex items-center justify-between">
            <FormLabel>Line Items</FormLabel>
            <Button
              type="button"
              variant="outline"
              size="sm"
              onClick={() =>
                append({ id: crypto.randomUUID(), description: "", quantity: 1, unitPrice: 0 })
              }
            >
              + Add Item
            </Button>
          </div>

          {fields.map((field, index) => (
            <div key={field.id} className="flex gap-4 items-end p-4 border rounded-md">
              <FormField
                control={form.control}
                name={`items.${index}.description`}
                render={({ field }) => (
                  <FormItem className="flex-1">
                    <FormLabel className={index > 0 ? "" : "sr-only"}>
                      Description
                    </FormLabel>
                    <FormControl>
                      <Input placeholder="Consulting services..." {...field} />
                    </FormControl>
                    <FormMessage />
                  </FormItem>
                )}
              />

              <FormField
                control={form.control}
                name={`items.${index}.quantity`}
                render={({ field }) => (
                  <FormItem className="w-24">
                    <FormLabel className={index > 0 ? "" : "sr-only"}>Qty</FormLabel>
                    <FormControl>
                      <Input
                        type="number"
                        min="1"
                        {...field}
                        onChange={(e) => field.onChange(parseInt(e.target.value, 10))}
                      />
                    </FormControl>
                    <FormMessage />
                  </FormItem>
                )}
              />

              <FormField
                control={form.control}
                name={`items.${index}.unitPrice`}
                render={({ field }) => (
                  <FormItem className="w-32">
                    <FormLabel className={index > 0 ? "" : "sr-only"}>Unit Price</FormLabel>
                    <FormControl>
                      <Input
                        type="number"
                        step="0.01"
                        min="0"
                        {...field}
                        onChange={(e) => field.onChange(parseFloat(e.target.value))}
                      />
                    </FormControl>
                    <FormMessage />
                  </FormItem>
                )}
              />

              {fields.length > 1 && (
                <Button
                  type="button"
                  variant="ghost"
                  size="sm"
                  onClick={() => remove(index)}
                >
                  Remove
                </Button>
              )}
            </div>
          ))}
        </div>

        {/* Notes */}
        <FormField
          control={form.control}
          name="notes"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Notes (optional)</FormLabel>
              <FormControl>
                <Textarea rows={3} maxLength={2000} {...field} />
              </FormControl>
              <FormDescription>
                Additional notes for the client (max 2000 characters)
              </FormDescription>
              <FormMessage />
            </FormItem>
          )}
        />

        {/* Submit */}
        <div className="flex gap-4 justify-end">
          <Button type="button" variant="outline" onClick={() => form.reset()}>
            Reset
          </Button>
          <Button type="submit" disabled={isPending}>
            {isPending ? "Creating..." : "Create Invoice"}
          </Button>
        </div>

        {/* Success state */}
        {state?.success && (
          <div className="rounded-md bg-green-50 p-4 text-green-700 text-sm">
            Invoice created! ID: {state.invoiceId}
          </div>
        )}
      </form>
    </Form>
  );
}
```

> 📖 **Docs**: [React Hook Form useForm](https://react-hook-form.com/docs/useform) · [zodResolver](https://github.com/react-hook-form/resolvers#zod) · [useFieldArray](https://react-hook-form.com/docs/usefieldarray) · [shadcn Form](https://ui.shadcn.com/docs/components/form)

## shadcn/ui Form Components — Complete Setup

```typescript
// components/ui/form.tsx (shadcn auto-generated)
import * as React from "react";
import { type FieldPath, type FieldValues, useFormContext } from "react-hook-form";
import { cn } from "@/lib/utils";

// Re-export shadcn form primitives — these are auto-generated via CLI
// npx shadcn@latest add form
export const Form = FormProvider;
export const FormField = <
  TFieldValues extends FieldValues = FieldValues,
  TName extends FieldPath<TFieldValues> = FieldPath<TFieldValues>
>({ ... }) => { ... }; // Standard shadcn form wrapper

export const FormItem = React.forwardRef<HTMLDivElement, HTMLAttributes<HTMLDivElement>>(
  ({ className, ...props }, ref) => (
    <div ref={ref} className={cn("space-y-2", className)} {...props} />
  )
);

export const FormLabel = React.forwardRef<HTMLLabelElement, React.LabelHTMLAttributes<HTMLLabelElement>>(
  ({ className, ...props }, ref) => (
    <label
      ref={ref}
      className={cn("text-sm font-medium leading-none peer-disabled:cursor-not-allowed peer-disabled:opacity-70", className)}
      {...props}
    />
  )
);

export const FormControl = React.forwardRef<HTMLDivElement, HTMLAttributes<HTMLDivElement>>(
  ({ ...props }, ref) => <div ref={ref} {...props} />
);

export const FormMessage = React.forwardRef<HTMLParagraphElement, React.HTMLAttributes<HTMLParagraphElement>>(
  ({ className, children, ...props }, ref) => {
    const { state } = useFormContext();
    // Auto-displays error message from react-hook-form
    return (
      <p
        ref={ref}
        className={cn("text-sm font-medium text-red-500", className)}
        {...props}
      >
        {children ?? state.error?.message}
      </p>
    );
  }
);
```

## Server Action — Zod Validation + Error Mapping

```typescript
// app/actions.ts
"use server";

import { createInvoiceSchema, type CreateInvoiceInput } from "@/schemas/invoice";
import { revalidatePath } from "next/cache";

type ActionState = {
  success: boolean;
  errors?: Record<string, string[]>;
  message?: string;
  invoiceId?: string;
};

export async function createInvoice(
  prevState: ActionState | null,
  formData: FormData
): Promise<ActionState> {
  // ── Auth Check ─────────────────────────────────────────────────────────
  const userId = await getUserId(); // From headers set by middleware
  if (!userId) {
    return { success: false, message: "Unauthorized" };
  }

  // ── Parse Form Data ────────────────────────────────────────────────────
  const rawInput: Partial<CreateInvoiceInput> = {
    clientId: formData.get("clientId") as string,
    invoiceNumber: formData.get("invoiceNumber") as string,
    issueDate: formData.get("issueDate") as string,
    dueDate: formData.get("dueDate") as string,
    items: JSON.parse(formData.get("items") as string ?? "[]"),
    notes: (formData.get("notes") as string) || undefined,
  };

  // ── Zod Validation (Server-Side) ─────────────────────────────────────
  // This is the REAL validation — client validation is for UX only
  const parsed = createInvoiceSchema.safeParse(rawInput);

  if (!parsed.success) {
    // Map Zod errors to flat record for client hydration
    const errors: Record<string, string[]> = {};
    parsed.error.errors.forEach((err) => {
      const path = err.path.join(".");
      if (!errors[path]) errors[path] = [];
      errors[path].push(err.message);
    });

    return {
      success: false,
      errors,
      message: "Validation failed — see errors below",
    };
  }

  // ── Server-Side Price Computation ──────────────────────────────────────
  // NEVER trust totalAmount from client — always compute from DB
  const computedTotal = await computeInvoiceTotal(parsed.data.items);

  if (computedTotal <= 0) {
    return {
      success: false,
      errors: { items: ["Total amount must be greater than zero"] },
    };
  }

  // ── Database Transaction ─────────────────────────────────────────────
  try {
    const invoice = await db.$transaction(async (tx) => {
      const created = await tx.invoice.create({
        data: {
          ...parsed.data,
          totalAmount: computedTotal,
          userId,
          status: "draft",
        },
      });

      // Update inventory for each line item
      for (const item of parsed.data.items) {
        await tx.product.update({
          where: { id: item.id },
          data: { inventory: { decrement: item.quantity } },
        });
      }

      return created;
    });

    // Revalidate dashboard so the new invoice appears
    revalidatePath("/dashboard");
    revalidatePath("/dashboard/invoices");

    return {
      success: true,
      invoiceId: invoice.id,
      message: "Invoice created successfully",
    };
  } catch (err) {
    console.error("[Invoice Creation Error]", err);
    return {
      success: false,
      message: "Failed to create invoice — please try again",
    };
  }
}
```

## Edit Form — Pre-populate with Existing Data

```typescript
// components/forms/EditInvoiceForm.tsx
"use client";

import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { updateInvoiceSchema, type UpdateInvoiceInput } from "@/schemas/invoice";
import { useEffect } from "react";
import { updateInvoice } from "@/app/actions";

export function EditInvoiceForm({ invoice }: { invoice: Invoice }) {
  const form = useForm<UpdateInvoiceInput>({
    resolver: zodResolver(updateInvoiceSchema),
    mode: "onBlur",
    defaultValues: {
      clientId: invoice.clientId,
      invoiceNumber: invoice.invoiceNumber,
      issueDate: new Date(invoice.issueDate),
      dueDate: new Date(invoice.dueDate),
      items: invoice.items,
      notes: invoice.notes ?? "",
    },
  });

  async function onSubmit(values: UpdateInvoiceInput) {
    const result = await updateInvoice(invoice.id, values);
    if (result.success) {
      window.location.href = `/dashboard/invoices/${invoice.id}`;
    }
  }

  return (
    <Form {...form}>
      <form onSubmit={form.handleSubmit(onSubmit)}>
        {/* Form fields — same as create form */}
        <Button type="submit" disabled={form.formState.isSubmitting}>
          {form.formState.isSubmitting ? "Saving..." : "Save Changes"}
        </Button>
      </form>
    </Form>
  );
}
```

> 📖 **Docs**: [React Hook Form setError](https://react-hook-form.com/docs/useform/seterror) · [React Hook Form reset](https://react-hook-form.com/docs/useform/reset)

## Key Insight

> **The Zod schema is the contract between your form and your server — client validation is a convenience for users (fast feedback), server validation is a security boundary (not bypassable). If a server action only validates via React Hook Form on the client, an attacker can curl the endpoint directly and bypass all your validation. Always parse with Zod in the server action, no matter what the client validation says.**

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Server action trusting `FormData` without Zod | curl/Postman bypasses client validation — bad data reaches DB | Always `schema.parse()` in server action |
| Not using `zodResolver` — manual validation | Two separate validation systems — drift, bugs | Use `zodResolver` for consistent schema-driven validation |
| Server errors not mapped via `setError` | Server returns `{ error: "Invalid" }` — form doesn't show it | `form.setError(field, { type: "server-error", message })` |
| Default values not matching schema | Form renders with `undefined` values — schema validation fails on blur | Always provide `defaultValues` matching schema defaults |
| `useState` for form fields instead of React Hook Form | Manual dirty tracking, manual validation, no schema integration | Use `useForm` + `zodResolver` — even for simple forms |
| Not resetting form after successful submit | Old values persist — next open shows stale data | Call `form.reset()` after successful server action |
| `mode: "onSubmit"` without `reValidateMode` | Errors only show after submit — user clicks submit multiple times | Set `reValidateMode: "onSubmit"` to validate all fields on first submit attempt |
| Storing computed values (total, price) in form | Client can modify hidden price field — price manipulation | Always compute totals server-side from product DB records |