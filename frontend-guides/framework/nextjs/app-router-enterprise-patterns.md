# Next.js App Router Enterprise Patterns

## What It Does

Next.js 14+ App Router enables React Server Components, streaming, and nested layouts — but using them correctly requires knowing when to use Server vs Client Components, how to structure route groups, parallel routes, and how to stream data without causing hydration mismatches. This document covers the architectural patterns that make App Router applications maintainable at scale.

## Why It Matters

```mermaid
flowchart TD
    A["Request: GET /dashboard/orders/ORD-123"] --> B["Route Group: (marketing) — shared for marketing pages"]
    B --> C["Parallel Route: @users (sidebar) | @content (main)"]
    C --> D["Server Component: fetches data, no JS bundle"]
    D --> E["Streaming: shell sends immediately, content streams in"]
    E --> F["Client Component: interactive part (filters, pagination)"]

    style D fill:#e8f5e9
    style F fill:#fff3e0
```

**Without these patterns:**
- `use client` on everything → huge JS bundles, no server rendering benefits
- `useEffect` data fetching → loading flashes, no caching, no prefetch
- Large page components → no streaming, slow FCP even with fast data

**With these patterns:**
- Server Components for data → zero client JS for data fetching
- Streaming → fast FCP, progressive content loading
- Route groups → code-split layouts, no prop drilling

## Server vs Client Component Decision Tree

```
                  Is this component interactive?
                  (useState, useEffect, event handlers)
                              │
              ┌───────────────┴───────────────┐
              NO                            YES
              │                               │
              ▼                               ▼
    Is this component fetching data?    Does it need browser APIs?
              │                           (window, document, localStorage)
              │                               │
       ┌──────┴──────┐                        │         │
      YES           NO                      YES       NO
       │             │                       │         │
       ▼             ▼                       ▼         ▼
  Server Component  Server Component    Client     Server Component
  (async, no "use   (pure presentational)  Component  + useEffect for
   client" directive)                      ("use client")  browser-only init
```

### Server Component — Data Fetching

```typescript
// app/dashboard/orders/[id]/page.tsx
import { Suspense } from "react";
import { db } from "@/lib/db";
import { cookies, headers } from "next/headers";

// Server Component — async, reads auth from headers set by middleware
export default async function OrderDetailPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  // Runs on server — direct DB access, no API needed
  const { id } = await params;
  const headersList = await headers();
  const userId = headersList.get("x-user-id");

  // Parallel data fetching — orders and line items fetched concurrently
  const [order, recentOrders] = await Promise.all([
    db.order.findUnique({
      where: { id, userId },
      include: { items: true, client: true },
    }),
    db.order.findMany({
      where: { userId },
      orderBy: { createdAt: "desc" },
      take: 5,
      select: { id: true, number: true, totalAmount: true, status: true },
    }),
  ]);

  if (!order) {
    notFound();
  }

  return (
    <div>
      {/* Pass data down as props — no prop drilling, clean component tree */}
      <OrderHeader order={order} />
      <div className="grid">
        <OrderItems items={order.items} />
        <RecentOrdersSidebar recentOrders={recentOrders} />
      </div>
      {/* Interactive client component for real-time updates */}
      <OrderStatusTracker orderId={order.id} initialStatus={order.status} />
    </div>
  );
}
```

### Client Component — Interactive Elements

```typescript
// components/OrderStatusTracker.tsx
"use client";

import { useState, useEffect } from "react";
import { useUpdateInvoice } from "@/hooks/useUpdateInvoice";

/**
 * Client Component — only for interactive elements.
 * Minimal JS bundle: only this component loads the interactive code.
 * Server parts of the page (order details) remain zero-JS.
 */
export function OrderStatusTracker({
  orderId,
  initialStatus,
}: {
  orderId: string;
  initialStatus: string;
}) {
  const [status, setStatus] = useState(initialStatus);
  const [isUpdating, setIsUpdating] = useState(false);
  const updateInvoice = useUpdateInvoice();

  // Real-time status polling — useEffect for browser-only feature
  useEffect(() => {
    const interval = setInterval(async () => {
      const res = await fetch(`/api/orders/${orderId}/status`);
      if (res.ok) {
        const { status: newStatus } = await res.json();
        if (newStatus !== status) setStatus(newStatus);
      }
    }, 30_000); // Poll every 30 seconds

    return () => clearInterval(interval);
  }, [orderId, status]);

  async function markAsPaid() {
    setIsUpdating(true);
    try {
      await updateInvoice.mutateAsync({ id: orderId, status: "paid" });
      setStatus("paid");
    } finally {
      setIsUpdating(false);
    }
  }

  return (
    <div className="status-tracker">
      <span className={`status-badge status-${status}`}>{status}</span>
      {status !== "paid" && (
        <button onClick={markAsPaid} disabled={isUpdating}>
          {isUpdating ? "Updating..." : "Mark as Paid"}
        </button>
      )}
    </div>
  );
}
```

> 📖 **Docs**: [Next.js Server Components](https://nextjs.org/docs/app/building-your-application/routing/route-groups) · [Next.js Suspense](https://nextjs.org/docs/app/building-your-application/data-fetching/suspense)

## Route Groups — Layout Segregation

```mermaid
flowchart TD
    A["app/"] --> B["(marketing)/"]
    A --> C["(app)/"]
    A --> D["(auth)/"]

    B --> B1["layout.tsx — marketing nav"]
    B --> B2["page.tsx — landing page"]
    B --> B3["pricing/page.tsx"]

    C --> C1["layout.tsx — app nav + sidebar"]
    C --> C2["dashboard/page.tsx"]
    C --> C3["dashboard/orders/page.tsx"]

    D --> D1["layout.tsx — centered auth layout"]
    D --> D2["login/page.tsx"]
    D --> D3["register/page.tsx"]

    style B1 fill:#e3f2fd
    style C1 fill:#e8f5e9
    style D1 fill:#fff3e0
```

```typescript
// app/(marketing)/layout.tsx
/**
 * Route Group: (marketing)
 * Shared layout for marketing pages — no sidebar, full-width content.
 * Uses its own navigation (landing page nav).
 */
export default function MarketingLayout({ children }: { children: React.ReactNode }) {
  return (
    <div className="marketing-layout">
      <MarketingNav />
      <main>{children}</main>
      <Footer />
    </div>
  );
}
```

```typescript
// app/(app)/layout.tsx
/**
 * Route Group: (app)
 * Shared layout for authenticated app pages — sidebar, header with user menu.
 * Session is already validated in middleware — Server Components can read user here.
 */
import { cookies, headers } from "next/headers";

export default async function AppLayout({ children }: { children: React.ReactNode }) {
  const headersList = await headers();
  const userId = headersList.get("x-user-id");
  const userRole = headersList.get("x-user-role");

  const user = await db.user.findUnique({
    where: { id: userId },
    select: { name: true, email: true, avatarUrl: true },
  });

  return (
    <div className="app-layout">
      <AppSidebar userRole={userRole!} user={user!} />
      <div className="app-content">
        <AppHeader user={user!} />
        {children}
      </div>
    </div>
  );
}
```

### Route Group File Structure

```
app/
├── (marketing)/           ← Marketing pages
│   ├── layout.tsx         ← Marketing-only layout (landing nav)
│   ├── page.tsx           ← Landing page
│   └── pricing/
│       └── page.tsx       ← Pricing page
├── (app)/                 ← Authenticated app pages
│   ├── layout.tsx         ← App-only layout (sidebar + header)
│   ├── dashboard/
│   │   ├── page.tsx       ← /dashboard
│   │   └── orders/
│   │       └── page.tsx  ← /dashboard/orders
│   └── settings/
│       └── page.tsx       ← /settings
├── (auth)/                ← Auth pages (login, register)
│   ├── layout.tsx         ← Centered layout, no sidebar
│   ├── login/
│   │   └── page.tsx
│   └── register/
│       └── page.tsx
├── layout.tsx             ← Root layout (HTML, fonts, metadata)
└── not-found.tsx           ← 404 page
```

## Parallel Routes — @slot Pattern

```typescript
// app/dashboard/layout.tsx
/**
 * Parallel Routes: @users and @content render simultaneously.
 * URL: /dashboard — renders @users sidebar + @content main area
 * URL: /dashboard/users — renders @users list + @content user detail
 */
export default function DashboardLayout({
  children,
  users,
  content,
}: {
  children: React.ReactNode;
  users: React.ReactNode;   // @users slot
  content: React.ReactNode; // @content slot
}) {
  return (
    <div className="dashboard-layout">
      <aside className="dashboard-sidebar">
        {users}
      </aside>
      <main className="dashboard-main">
        {content ?? children}
      </main>
    </div>
  );
}
```

```typescript
// app/dashboard/users/page.tsx
// @users slot — renders in the sidebar
export default function UsersSlot() {
  return (
    <div className="users-list">
      <h2>Team Members</h2>
      {/* List of users — click navigates within @content slot */}
    </div>
  );
}
```

```typescript
// app/dashboard/users/[id]/page.tsx
// @content slot — renders in the main area
export default function UserDetailSlot() {
  return (
    <div className="user-detail">
      {/* Selected user details */}
    </div>
  );
}
```

> 📖 **Docs**: [Next.js Parallel Routes](https://nextjs.org/docs/app/building-your-application/routing/parallel-routes)

## Streaming — Suspense for Progressive Loading

```typescript
// app/dashboard/page.tsx
import { Suspense } from "react";

// Independent data fetches — can load in parallel
async function DashboardStats() {
  const stats = await fetchDashboardStats();
  return <StatsGrid stats={stats} />;
}

async function RecentOrders() {
  const orders = await fetchRecentOrders();
  return <OrderList orders={orders} />;
}

async function UserActivity() {
  const activity = await fetchUserActivity();
  return <ActivityFeed activity={activity} />;
}

// Streaming skeleton — shows immediately, data streams in
function DashboardSkeleton() {
  return (
    <div className="dashboard-skeleton">
      <div className="skeleton stats-grid" />
      <div className="skeleton order-list" />
      <div className="skeleton activity-feed" />
    </div>
  );
}

export default async function DashboardPage() {
  return (
    <div className="dashboard">
      <h1>Dashboard</h1>

      {/* Shell renders immediately, each section streams in independently */}
      <Suspense fallback={<DashboardSkeleton />}>
        {/* Stats loads from server — no loading spinner if fast */}
        <DashboardStats />
      </Suspense>

      <div className="grid-2">
        <Suspense fallback={<div className="skeleton" />}>
          <RecentOrders />
        </Suspense>
        <Suspense fallback={<div className="skeleton" />}>
          <UserActivity />
        </Suspense>
      </div>
    </div>
  );
}
```

> 📖 **Docs**: [Next.js Streaming](https://nextjs.org/docs/app/building-your-application/data-fetching/suspense)

## Server Actions — Full Implementation

```typescript
// app/actions.ts
"use server";

import { revalidatePath } from "next/cache";
import { headers, cookies } from "next/headers";
import { redirect } from "next/navigation";
import { z } from "zod";
import { db } from "@/lib/db";

/**
 * Server Actions — async functions that run on the server, callable from client.
 * They replace API routes for form submissions and data mutations.
 *
 * Security: Middleware validates auth, Server Action validates input.
 * Both layers are required — middleware for route access, action for data access.
 */

const createInvoiceSchema = z.object({
  clientId: z.string().uuid(),
  invoiceNumber: z.string().regex(/^INV-\d{6}$/),
  items: z.array(z.object({
    id: z.string().uuid(),
    description: z.string().min(5),
    quantity: z.number().int().positive(),
    unitPrice: z.number().positive(),
  })).min(1),
  dueDate: z.string().datetime(),
});

export async function createInvoice(formData: FormData) {
  // Auth check — user ID from middleware headers
  const headersList = await headers();
  const userId = headersList.get("x-user-id");
  if (!userId) throw new Error("Unauthorized");

  // Parse form data
  const rawInput = {
    clientId: formData.get("clientId") as string,
    invoiceNumber: formData.get("invoiceNumber") as string,
    items: JSON.parse(formData.get("items") as string ?? "[]"),
    dueDate: formData.get("dueDate") as string,
  };

  // Zod validation — reject invalid input
  const parsed = createInvoiceSchema.safeParse(rawInput);
  if (!parsed.success) {
    return {
      success: false,
      errors: parsed.error.flatten().fieldErrors,
    };
  }

  // Server-side price computation — never trust client-provided prices
  const computedTotal = await computeInvoiceTotal(parsed.data.items);

  // Database transaction — create invoice + update inventory atomically
  const invoice = await db.$transaction(async (tx) => {
    return tx.invoice.create({
      data: {
        ...parsed.data,
        totalAmount: computedTotal,
        userId,
        status: "draft",
      },
    });
  });

  // Revalidate dashboard so the new invoice appears immediately
  revalidatePath("/dashboard");

  return { success: true, invoiceId: invoice.id };
}

export async function deleteInvoice(invoiceId: string) {
  const headersList = await headers();
  const userId = headersList.get("x-user-id");
  const userRole = headersList.get("x-user-role");

  // Authorization check
  const invoice = await db.invoice.findUnique({ where: { id: invoiceId } });
  if (!invoice) return { success: false, error: "Not found" };
  if (invoice.userId !== userId && userRole !== "admin") {
    return { success: false, error: "Forbidden" };
  }

  await db.invoice.delete({ where: { id: invoiceId } });
  revalidatePath("/dashboard");

  return { success: true };
}
```

## Error Handling + notFound

```typescript
// app/dashboard/orders/[id]/page.tsx
export default async function OrderDetailPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;

  const order = await db.order.findUnique({
    where: { id },
    include: { items: true },
  });

  // Trigger 404 page — better UX than error boundary for missing resources
  if (!order) {
    notFound();
  }

  // For permission errors — throw to error boundary
  if (!order || order.userId !== getUserIdFromHeaders()) {
    throw new Error("Forbidden");
  }

  return <OrderDetail order={order} />;
}
```

```typescript
// app/not-found.tsx
/**
 * Custom 404 page — shown when notFound() is called or route doesn't exist.
 */
export default function NotFound() {
  return (
    <div className="not-found">
      <h1>404 — Page Not Found</h1>
      <p>The page you're looking for doesn't exist or has been moved.</p>
      <Link href="/dashboard">Return to Dashboard</Link>
    </div>
  );
}
```

> 📖 **Docs**: [Next.js notFound](https://nextjs.org/docs/app/api-reference/functions/not-found) · [Next.js Error Handling](https://nextjs.org/docs/app/building-your-application/routing/error-handling)

## Metadata — Dynamic SEO

```typescript
// app/products/[id]/page.tsx
import { Metadata } from "next";

interface PageProps {
  params: Promise<{ id: string }>;
}

// Dynamic metadata — generated per page for SEO
export async function generateMetadata({ params }: PageProps): Promise<Metadata> {
  const { id } = await params;
  const product = await db.product.findUnique({
    where: { id },
    select: { name: true, description: true, imageUrl: true },
  });

  if (!product) return { title: "Product Not Found" };

  return {
    title: `${product.name} | YourApp`,
    description: product.description.slice(0, 160),
    openGraph: {
      title: product.name,
      description: product.description,
      images: [{ url: product.imageUrl }],
    },
  };
}

export default async function ProductPage({ params }: PageProps) {
  const { id } = await params;
  const product = await db.product.findUnique({ where: { id } });
  if (!product) notFound();

  return <ProductDetail product={product} />;
}
```

## Key Insight

> **The App Router's default is Server Components — `use client` is the exception, not the rule. Every component you mark `use client` ships JavaScript to the browser; every Server Component is zero JS. If you reach for `use client` to make data fetching "easier," you're fighting the framework. Move data fetching to Server Components, use `use client` only for true interactivity, and your bundle will shrink dramatically.**

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| `use client` on data-fetching components | All data fetching happens in browser — slow, no caching, loading flashes | Fetch data in Server Components, pass to Client Components as props |
| `useEffect` for initial data | Runs after render — causes loading states, no SSR benefit | Use Server Component async data — renders with data on first pass |
| No loading.tsx — streaming without skeleton | Page jumps when data arrives — poor UX | Add loading.tsx or Suspense skeleton for every async page section |
| `useState` for form data instead of React Hook Form | Uncontrolled form state, manual validation, no Zod integration | Use React Hook Form + zodResolver — even in Client Components |
| Missing `generateMetadata` | Default title for all pages — bad SEO | Add `generateMetadata()` to every page that has dynamic content |
| Using `useRouter` instead of Server Actions for mutations | Extra API route needed, manual CSRF handling | Use Server Actions — they run on server, have auth context, no extra route |
| Not calling `notFound()` for missing resources | Empty page or error thrown instead of 404 | Call `notFound()` in Server Components when resource doesn't exist |
| `revalidatePath` missing after mutations | UI stale after data changes — user doesn't see updates | Call `revalidatePath()` after every mutation in Server Action |
| Large Client Components wrapping entire pages | Entire page becomes client-rendered — defeats SSR | Split: Server Component fetches data, Client Component handles interactivity |