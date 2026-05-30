# TanStack Query Enterprise Patterns

## What It Does

TanStack Query (formerly React Query) manages server state in React applications — fetching, caching, synchronizing, and updating data from APIs. This document covers enterprise patterns: query key factories for cache consistency, optimistic updates with rollback, prefetching on hover, stale time tuning, parallel queries, and infinite scroll. These patterns make server state management predictable and free from waterfalls.

## Why It Matters

```mermaid
flowchart LR
    A["Component mounts"] --> B["useQuery fetches /api/orders"]
    B --> C["Cache stores result keyed<br/>by queryKey: ['orders', { page: 1 }]"]
    C --> D["Another component needs orders"]
    D --> E["Same queryKey → cache hit → no network request"]
    E --> F["Cache updated via invalidateKey<br/>or setQueryData (optimistic)"]
    F --> B

    G["User mutates (POST/PUT/DELETE)"] --> H["Optimistic update → cache set immediately"]
    H --> I["UI updates before server responds"]
    I --> J{"Server responds?"}
    J -->|Success| K["Cache confirmed<br/>invalidate stale queries"]
    J -->|Error| L["Rollback to previous cache<br/>UI reverts, error shown"]
    K --> M["All subscribed components re-render<br/>with fresh data"]

    style H fill:#e8f5e9
    style L fill:#fff3e0
```

**Without TanStack Query:**
- Data fetched in `useEffect` → no caching → every mount = new request
- Loading states everywhere → different components load at different times
- Optimistic update without rollback → wrong UI state on failure
- No cache invalidation strategy → stale data after mutations

**With TanStack Query:**
- Query keys = cache keys → consistent data across components
- Stale-while-revalidate → instant renders, background refresh
- Optimistic mutations with rollback → fast UI + correct on failure
- `invalidateQueries` → automatic cache refresh after mutations

## Query Key Factory — Single Source of Truth

```typescript
// lib/queryKeys.ts
/**
 * Centralized query key factory — ensures all components
 * use the same query keys, making cache invalidation predictable.
 *
 * Rule: query keys are arrays, not strings.
 * Array format: [entity, operation, variables]
 * ['orders'] is vague; ['orders', { page: 1, status: 'paid' }] is precise.
 */
export const queryKeys = {
  // ── User ─────────────────────────────────────────────────────────────
  user: {
    all: ["users"] as const,
    list: (filters?: UserFilters) => ["users", "list", filters ?? {}] as const,
    detail: (id: string) => ["users", "detail", id] as const,
    permissions: (id: string) => ["users", "permissions", id] as const,
    sessions: (id: string) => ["users", "sessions", id] as const,
  },

  // ── Invoice ──────────────────────────────────────────────────────────
  invoice: {
    all: ["invoices"] as const,
    list: (filters?: InvoiceFilters) =>
      ["invoices", "list", filters ?? {}] as const,
    detail: (id: string) => ["invoices", "detail", id] as const,
    items: (invoiceId: string) => ["invoices", "items", invoiceId] as const,
    stats: () => ["invoices", "stats"] as const,
    recent: (limit = 5) => ["invoices", "recent", limit] as const,
  },

  // ── Client ───────────────────────────────────────────────────────────
  client: {
    all: ["clients"] as const,
    list: (filters?: ClientFilters) =>
      ["clients", "list", filters ?? {}] as const,
    detail: (id: string) => ["clients", "detail", id] as const,
    invoices: (clientId: string) => ["clients", "invoices", clientId] as const,
  },

  // ── Dashboard ────────────────────────────────────────────────────────
  dashboard: {
    stats: (period: "7d" | "30d" | "90d") =>
      ["dashboard", "stats", period] as const,
    recentOrders: () => ["dashboard", "recentOrders"] as const,
    activity: () => ["dashboard", "activity"] as const,
  },

  // ── Generic helpers ──────────────────────────────────────────────────
  /**
   * Generic key builder for simple entity lookups.
   * Use when you don't need a specific factory function.
   */
  entity: (entity: string, id: string) => [entity, "detail", id] as const,
};

/**
 * Query key array type — used for proper typing of useQuery's queryKey parameter.
 * Extending this when adding new entity types keeps the whole app type-safe.
 */
export type QueryKey = readonly [string, ...unknown[]];

export type UserFilters = {
  role?: "admin" | "editor" | "viewer";
  search?: string;
  page?: number;
  limit?: number;
};

export type InvoiceFilters = {
  clientId?: string;
  status?: "draft" | "sent" | "paid" | "overdue";
  fromDate?: string;
  toDate?: string;
  page?: number;
  limit?: number;
};

export type ClientFilters = {
  search?: string;
  hasOutstandingBalance?: boolean;
  page?: number;
};
```

> 📖 **Docs**: [TanStack Query Keys](https://tanstack.com/query/latest/docs/framework/react/guides/query-keys)

## Query Key Factory — Usage in Hooks

```typescript
// hooks/useInvoices.ts
import { useQuery, useInfiniteQuery } from "@tanstack/react-query";
import { queryKeys } from "@/lib/queryKeys";
import type { InvoiceFilters } from "@/lib/queryKeys";

async function fetchInvoices(filters: InvoiceFilters): Promise<InvoiceListResponse> {
  const params = new URLSearchParams();
  if (filters.status) params.set("status", filters.status);
  if (filters.clientId) params.set("clientId", filters.clientId);
  if (filters.page) params.set("page", String(filters.page));

  const response = await fetch(`/api/invoices?${params}`);
  if (!response.ok) throw new Error("Failed to fetch invoices");
  return response.json();
}

// ── Paginated Query ──────────────────────────────────────────────────────
export function useInvoices(filters: InvoiceFilters = {}) {
  return useQuery({
    queryKey: queryKeys.invoice.list(filters),
    queryFn: () => fetchInvoices(filters),
    // staleTime: data stays fresh for 5 minutes — no background refetch during this window
    // Reduces API load, instant renders on navigation back
    staleTime: 5 * 60 * 1000,
    // gcTime: keep unused data in cache for 10 minutes
    // If user navigates away and back, cache is still valid (no spinner)
    gcTime: 10 * 60 * 1000,
    // Refetch on reconnect — user's internet came back, data might be stale
    refetchOnReconnect: true,
    // Don't refetch on window focus if data is still fresh
    refetchOnWindowFocus: false,
  });
}

// ── Detail Query — Single Invoice ──────────────────────────────────────
export function useInvoice(id: string) {
  return useQuery({
    queryKey: queryKeys.invoice.detail(id),
    queryFn: () => fetch(`/api/invoices/${id}`).then((r) => r.json()),
    // Single invoice changes frequently — shorter stale time
    staleTime: 60 * 1000, // 1 minute
    // Don't show stale data for single-record views
    // If you want "real-time" feel, poll every 30s via refetchInterval
  });
}

// ── Stats Query — Shared Across Dashboard Pages ─────────────────────────
export function useDashboardStats(period: "7d" | "30d" | "90d" = "30d") {
  return useQuery({
    queryKey: queryKeys.dashboard.stats(period),
    queryFn: () =>
      fetch(`/api/dashboard/stats?period=${period}`).then((r) => r.json()),
    staleTime: 5 * 60 * 1000,
    // Another component can query the same key → both share the result
    // No double-fetch — first caller triggers fetch, second waits for same result
  });
}
```

> 📖 **Docs**: [TanStack useQuery](https://tanstack.com/query/latest/docs/framework/react/reference/useQuery) · [TanStack staleTime](https://tanstack.com/query/latest/docs/framework/react/guides/caching)

## Prefetching — Load Data Before User Needs It

```typescript
// hooks/usePrefetchOnHover.ts
import { useQueryClient } from "@tanstack/react-query";
import { queryKeys } from "@/lib/queryKeys";
import { useNavigate } from "next/navigation";

/**
 * Prefetch invoice details when user hovers over a link.
 * When they click, data is already in cache — no loading spinner.
 * Uses React's onMouseEnter + nextTick to avoid triggering on quick passes.
 */
export function usePrefetchInvoiceOnHover() {
  const queryClient = useQueryClient();

  function prefetch(invoiceId: string) {
    queryClient.prefetchQuery({
      queryKey: queryKeys.invoice.detail(invoiceId),
      queryFn: () => fetch(`/api/invoices/${invoiceId}`).then((r) => r.json()),
      // Stale time shorter for prefetched data — doesn't matter if it's slightly old
      staleTime: 30 * 1000,
    });
  }

  return prefetch;
}

// Usage in component
function InvoiceRow({ invoice }: { invoice: { id: string; number: string } }) {
  const prefetch = usePrefetchInvoiceOnHover();

  return (
    <Link
      href={`/dashboard/invoices/${invoice.id}`}
      onMouseEnter={() => prefetch(invoice.id)}
    >
      {invoice.number}
    </Link>
  );
}
```

### Prefetch on Navigation

```typescript
// components/InvoiceList.tsx
import { useQueryClient } from "@tanstack/react-query";
import { queryKeys } from "@/lib/queryKeys";

export function InvoiceList({ invoices }: { invoices: Invoice[] }) {
  const queryClient = useQueryClient();

  async function prefetchAndNavigate(invoiceId: string) {
    // Prefetch the next invoice while current one is being clicked
    // The actual fetch will be instant if already in cache
    await queryClient.prefetchQuery({
      queryKey: queryKeys.invoice.detail(invoiceId),
      queryFn: () => fetch(`/api/invoices/${invoiceId}`).then((r) => r.json()),
    });

    // Prefetch related data — line items
    queryClient.prefetchQuery({
      queryKey: queryKeys.invoice.items(invoiceId),
      queryFn: () => fetch(`/api/invoices/${invoiceId}/items`).then((r) => r.json()),
    });

    // Navigate — user sees zero loading state
    window.location.href = `/dashboard/invoices/${invoiceId}`;
  }

  return (
    <div>
      {invoices.map((inv) => (
        <button key={inv.id} onClick={() => prefetchAndNavigate(inv.id)}>
          {inv.number}
        </button>
      ))}
    </div>
  );
}
```

> 📖 **Docs**: [TanStack Prefetching](https://tanstack.com/query/latest/docs/framework/react/guides/prefetching)

## Optimistic Updates with Rollback — Complete Pattern

```typescript
// hooks/useOptimisticMutation.ts
import { useMutation, useQueryClient } from "@tanstack/react-query";
import { queryKeys } from "@/lib/queryKeys";
import type { Invoice, InvoiceItem } from "@/types/invoice";
import toast from "react-hot-toast";

/**
 * Optimistic update for marking an invoice as paid.
 * UI updates immediately (no waiting for server).
 * If server rejects, cache is rolled back to previous state.
 */
export function useMarkInvoicePaid() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: async (invoiceId: string) => {
      const response = await fetch(`/api/invoices/${invoiceId}/pay`, {
        method: "POST",
      });
      if (!response.ok) {
        const error = await response.json();
        throw new Error(error.message ?? "Payment failed");
      }
      return response.json() as Promise<Invoice>;
    },

    // Step 1: Cancel outgoing refetches — prevent race condition
    // If another query is fetching the same data, cancel it
    // We want to optimistically update without it being overwritten
    onMutate: async (invoiceId: string) => {
      await queryClient.cancelQueries({ queryKey: queryKeys.invoice.detail(invoiceId) });

      // Step 2: Snapshot the current cache — for rollback
      const previousInvoice = queryClient.getQueryData<Invoice>(
        queryKeys.invoice.detail(invoiceId)
      );

      // Step 3: Optimistically update the cache
      // Immediately show "paid" status — user doesn't wait for server
      queryClient.setQueryData<Invoice>(
        queryKeys.invoice.detail(invoiceId),
        (old) => old ? { ...old, status: "paid", paidAt: new Date().toISOString() } : old
      );

      // Also update the list — "paid" filter now includes this invoice
      queryClient.setQueryData(
        queryKeys.invoice.list(),
        (old: Invoice[] | undefined) =>
          old?.map((inv) =>
            inv.id === invoiceId ? { ...inv, status: "paid" } : inv
          )
      );

      // Return context — contains the snapshot for rollback
      return { previousInvoice };
    },

    // Step 4: Rollback on error
    onError: (err, invoiceId, context) => {
      if (context?.previousInvoice) {
        // Restore the snapshot — UI reverts to previous state
        queryClient.setQueryData(
          queryKeys.invoice.detail(invoiceId),
          context.previousInvoice
        );
        queryClient.setQueryData(
          queryKeys.invoice.list(),
          (old: Invoice[] | undefined) =>
            old?.map((inv) =>
              inv.id === invoiceId ? context.previousInvoice! : inv
            )
        );
      }
      toast.error(`Failed to mark invoice as paid: ${err.message}`);
    },

    // Step 5: Sync cache on success
    onSuccess: (updatedInvoice) => {
      // Replace optimistic data with real server response
      queryClient.setQueryData(
        queryKeys.invoice.detail(updatedInvoice.id),
        updatedInvoice
      );
      queryClient.setQueryData(
        queryKeys.invoice.list(),
        (old: Invoice[] | undefined) =>
          old?.map((inv) => inv.id === updatedInvoice.id ? updatedInvoice : inv)
      );

      // Also invalidate stats — dashboard stats changed
      queryClient.invalidateQueries({ queryKey: queryKeys.dashboard.stats("30d") });

      toast.success("Invoice marked as paid");
    },
  });
}
```

> 📖 **Docs**: [TanStack Optimistic Updates](https://tanstack.com/query/latest/docs/framework/react/guides/optimistic-updates) · [TanStack useMutation](https://tanstack.com/query/latest/docs/framework/react/reference/useMutation)

## Parallel Queries + Dependent Queries

```typescript
// hooks/useDashboardData.ts
import { useQueries } from "@tanstack/react-query";

/**
 * Parallel queries — all fetch simultaneously, not sequentially.
 * Dashboard loads in ~200ms instead of ~800ms (4 sequential queries).
 */
export function useDashboardData() {
  const results = useQueries({
    queries: [
      {
        queryKey: queryKeys.dashboard.stats("30d"),
        queryFn: () => fetch("/api/dashboard/stats?period=30d").then((r) => r.json()),
        staleTime: 5 * 60 * 1000,
      },
      {
        queryKey: queryKeys.dashboard.recentOrders(),
        queryFn: () => fetch("/api/dashboard/recent-orders").then((r) => r.json()),
        staleTime: 60 * 1000,
      },
      {
        queryKey: queryKeys.dashboard.activity(),
        queryFn: () => fetch("/api/dashboard/activity").then((r) => r.json()),
        staleTime: 60 * 1000,
      },
      {
        queryKey: queryKeys.invoice.stats(),
        queryFn: () => fetch("/api/invoices/stats").then((r) => r.json()),
        staleTime: 5 * 60 * 1000,
      },
    ],
  });

  return {
    stats: results[0].data,
    recentOrders: results[1].data,
    activity: results[2].data,
    invoiceStats: results[3].data,
    isLoading: results.some((r) => r.isLoading),
    isError: results.some((r) => r.isError),
  };
}
```

### Dependent Query — Wait for Parent Data First

```typescript
// hooks/useClientInvoices.ts
import { useQuery } from "@tanstack/react-query";
import { queryKeys } from "@/lib/queryKeys";

/**
 * Dependent query — only runs after clientId is available.
 * The `enabled` option prevents the query from running with null/undefined.
 */
export function useClientInvoices(clientId: string | null) {
  return useQuery({
    queryKey: queryKeys.client.invoices(clientId ?? ""),
    queryFn: () => fetch(`/api/clients/${clientId}/invoices`).then((r) => r.json()),
    // Query only runs if clientId is truthy
    // When clientId changes, query re-runs automatically
    enabled: Boolean(clientId),
    staleTime: 2 * 60 * 1000,
  });
}

// Usage in component:
// const clientId = selectedClient?.id;
// const { data: invoices } = useClientInvoices(clientId);
```

## Infinite Scroll — useInfiniteQuery

```typescript
// hooks/useInfiniteInvoices.ts
import { useInfiniteQuery } from "@tanstack/react-query";
import { queryKeys } from "@/lib/queryKeys";

async function fetchInfiniteInvoices({
  pageParam = 0,
  queryKey,
}: {
  pageParam: number;
  queryKey: readonly [string, string, Record<string, unknown>];
}): Promise<InfiniteQueryPages> {
  const [, , filters] = queryKey as [string, string, { limit?: number }];
  const limit = filters?.limit ?? 20;

  const response = await fetch(
    `/api/invoices?cursor=${pageParam}&limit=${limit}`
  );
  const data = await response.json();

  return {
    items: data.items,
    nextCursor: data.nextCursor ?? undefined,
    totalCount: data.totalCount,
  };
}

export function useInfiniteInvoices(filters: { status?: string } = {}) {
  return useInfiniteQuery({
    queryKey: queryKeys.invoice.list(filters),
    queryFn: fetchInfiniteInvoices,
    initialPageParam: 0,
    getNextPageParam: (lastPage) => lastPage.nextCursor ?? undefined,
    // Keep previous pages when fetching more — don't reset on new fetch
   gcTime: 30 * 60 * 1000,
  });
}
```

### Infinite Scroll Component

```typescript
// components/InvoiceInfiniteList.tsx
"use client";

import { useInfiniteQuery } from "@tanstack/react-query";
import { useInvoices } from "@/hooks/useInfiniteInvoices";
import { useRef, useEffect } from "react";

export function InvoiceInfiniteList() {
  const {
    data,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage,
    isLoading,
  } = useInfiniteInvoices({ status: "paid" });

  // Intersection Observer — load more when bottom sentinel is visible
  const loadMoreRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    const observer = new IntersectionObserver(
      (entries) => {
        if (entries[0].isIntersecting && hasNextPage && !isFetchingNextPage) {
          fetchNextPage();
        }
      },
      { threshold: 0.1 }
    );

    if (loadMoreRef.current) {
      observer.observe(loadMoreRef.current);
    }

    return () => observer.disconnect();
  }, [hasNextPage, isFetchingNextPage, fetchNextPage]);

  if (isLoading) return <InvoiceSkeleton />;

  return (
    <div className="invoice-list">
      {data?.pages.flatMap((page) =>
        page.items.map((invoice) => (
          <InvoiceRow key={invoice.id} invoice={invoice} />
        ))
      )}

      {/* Sentinel element — triggers fetchNextPage when visible */}
      <div ref={loadMoreRef} className="load-more-sentinel">
        {isFetchingNextPage ? <Spinner /> : null}
      </div>
    </div>
  );
}
```

> 📖 **Docs**: [TanStack Infinite Queries](https://tanstack.com/query/latest/docs/framework/react/guides/infinite-queries)

## Stale Time vs GC Time — Tuning Guide

```typescript
// Default configuration for different data types
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      // staleTime: how long data is considered fresh (no background refetch)
      // gcTime: how long unused data stays in cache before garbage collected
      staleTime: 60 * 1000,        // Most queries: 1 minute
      gcTime: 10 * 60 * 1000,      // Keep cache for 10 minutes

      // Retry failed requests 3 times with exponential backoff
      retry: 3,
      retryDelay: (attemptIndex) => Math.min(1000 * 2 ** attemptIndex, 30_000),

      // Don't refetch on mount if data exists in cache
      refetchOnMount: false,
      // Don't refetch on window focus if data is fresh
      refetchOnWindowFocus: false,
    },
  },
});

// Per-query tuning
const queriesConfig = {
  // Real-time data: short staleTime, polling enabled
  notifications: {
    staleTime: 10 * 1000,           // 10 seconds
    refetchInterval: 30 * 1000,     // Poll every 30 seconds
  },

  // Dashboard stats: medium staleTime, no polling
  dashboardStats: {
    staleTime: 5 * 60 * 1000,       // 5 minutes
    gcTime: 10 * 60 * 1000,
  },

  // User-generated content: medium staleTime, refetch on focus
  invoiceList: {
    staleTime: 2 * 60 * 1000,       // 2 minutes
    refetchOnWindowFocus: true,     // Refresh when user returns to tab
  },

  // Reference data (rarely changes): long staleTime
  countriesList: {
    staleTime: 60 * 60 * 1000,      // 1 hour
    gcTime: 24 * 60 * 60 * 1000,   // Keep in cache all day
  },

  // User profile: medium staleTime
  userProfile: {
    staleTime: 5 * 60 * 1000,
    gcTime: 30 * 60 * 1000,
  },
};
```

> 📖 **Docs**: [TanStack Query Configuration](https://tanstack.com/query/latest/docs/framework/react/reference/queryClient) · [TanStack Caching](https://tanstack.com/query/latest/docs/framework/react/guides/caching)

## Key Insight

> **TanStack Query is not just a data fetching library — it's a server state cache. Once you understand that `queryKey` is the cache key, `staleTime` is the freshness window, and `invalidateQueries` is the cache invalidation mechanism, your entire approach to server state changes. Stop thinking about "how do I fetch this data" and start thinking "how do I keep this cache consistent with the server."**

## Anti-Patterns

| Anti-Pattern | Problem | Solution |
|---|---|---|
| Query key as string: `queryKey: "users"` | Can't pass filters, can't invalidate granularly | Use array format: `queryKey: ["users", { role: "admin" }]` |
| No `staleTime` — refetches on every mount | Loading spinner on every page visit, increased API load | Set `staleTime` based on data change frequency |
| No rollback in optimistic mutation | Server rejects change → UI shows wrong state | Always implement `onError` → `setQueryData` to previous snapshot |
| `useEffect` for data fetching | No caching, no deduplication, re-fetches on render | Use `useQuery` — handles cache, dedup, background refresh |
| Not invalidating after mutation | Cache shows stale data after create/update/delete | Call `queryClient.invalidateQueries` after mutation `onSuccess` |
| `gcTime: Infinity` — cache grows forever | Memory leak in long-running SPAs | Set `gcTime` to reasonable limits (30–60 min for typical apps) |
| Query key changing on every render (object literal) | `queryKey: [{ page: currentPage }]` — new object each render = infinite loop | Define query keys in factory function, memoize filters |
| Not using `enabled` for dependent queries | Dependent query runs with undefined and fails | `enabled: Boolean(parentId)` — only runs when parent is set |
| Mutating the cached data directly | `queryClient.getQueryData().push(newItem)` — breaks reactivity | Use `queryClient.setQueryData` with immutable update pattern |
| No `select` for partial data | Re-render when any part of cached object changes | `select: (data) => data.items` — only re-render when items change |