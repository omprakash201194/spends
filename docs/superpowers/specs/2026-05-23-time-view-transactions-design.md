# Time-View Transactions — Design

**Date:** 2026-05-23
**Page:** `TransactionPage` (`/transactions`)
**Status:** Approved for planning

## Goal

Add a time-period drill-down view to the Transactions page so the user can browse and audit their transactions by year → month → week, with categorized and uncategorized counts visible at every level. The same view also makes it easy to chunk the uncategorized backlog into bite-sized periods ("clean up week 2 of May").

## Non-goals

- Replacing the existing flat-list Transactions view — the new view is a sibling, not a replacement.
- Calendar-day heatmap or day-level drill (week is the deepest unit).
- Changing the existing Reports page (`/reports`) — that page is a read-only monthly summary and stays as-is.
- Filter persistence across sessions (no filter persists today).

## Behavior

### View switcher

At the top of `TransactionPage`, just under the page title, add a two-pill tab:

```
[ List ]  [ By time ]
```

- `List` = existing behavior (flat paginated list with date inputs).
- `By time` = the new view (year/month/week pickers above the list).

Switching tabs preserves the shared filters (search, account, category including the upcoming "Uncategorized" option, type). Only the date-range mechanism differs between tabs.

URL: `/transactions?view=by-time&year=2026&month=5&week=2`. Omit any unset param. The URL is authoritative — page state is restored from search params on load, browser back/forward works.

### Default state

When first switching to `By time` (no `year`/`month`/`week` in URL):
- `year` defaults to the latest year with data in the current filter universe.
- `month` defaults to the latest month with data in that year.
- `week` is left unset (whole month is shown).

This matches the existing app convention used by Dashboard, Budget, Household (`latestTransactionDate` anchor).

### Picker rows

Three rows stacked above the transaction list, in order:

1. **Year row** — horizontal strip of buttons, one per year that has data in the filtered universe. Empty years are not shown.
2. **Month row** — 12 buttons (Jan–Dec), always visible when a year is selected. Months with zero matching transactions are rendered visible but dimmed and disabled.
3. **Week row** — visible only when a month is selected. 4–5 buttons sized to the month length:
   - bucket 0 → days 1–7
   - bucket 1 → days 8–14
   - bucket 2 → days 15–21
   - bucket 3 → days 22–28
   - bucket 4 → days 29 to end-of-month (28, 29, 30, or 31 depending on month + leap year)

   A small `All weeks` reset button on the right of the week row clears the week selection. Clicking the currently-selected week button also deselects it.

Each button shows `{label} · {total} ({uncategorized})`, e.g. `May · 142 (18)`, `1–7 · 34 (5)`.

**Selected state:** filled blue background (matches existing nav-active styling); unselected buttons use neutral border styling.

**Disabled state (zero count):** dimmed text, no hover, click is a no-op.

### Counts respect upstream filters

Picker counts reflect the current filter universe. Changing the account filter, category filter, search term, type filter, or the upcoming "uncategorized only" toggle recomputes every count on every picker button. The summary cards above the list (Credit / Debit / Net) also recompute for the selected period.

### Interaction with the existing date-range filter

The two date inputs and date chips visible in `List` view are hidden in `By time` view — the year/month/week pickers are the date mechanism. Switching from `List` back to `By time` clears any leftover dateFrom/dateTo coming from the list view (and vice versa) — the two date mechanisms don't bleed across tabs.

### Empty states

- **Empty universe** (no transactions match the active filters at all): the year row is empty; show a single empty-state message in the time view ("No transactions match your filters") instead of empty picker rows. The transaction list and summary cards inherit the existing empty state from `List` view.
- **Year selected but year has zero data** (e.g., bookmarked URL with a year that's been wiped): year row may not show that year as a button; selected `year` simply has no highlight. Month row renders 12 disabled buttons. List is empty.
- **Month selected but month has zero data**: week row renders 4–5 disabled buttons.

### `uncategorizedOnly` filter active

When the upcoming `uncategorizedOnly` filter is on, every aggregate row has `total === uncategorized`. Buttons display both numbers (e.g. `May · 18 (18)`). No special-case rendering.

## Backend

### New endpoint

```
GET /api/transactions/time-aggregates
```

**Query params (all optional except where noted):**
- `search`, `accountId`, `categoryId`, `uncategorizedOnly`, `type` — pass-through from existing list endpoint filters.
- `year` — when present, response includes the `months` array for this year.
- `month` — when present (requires `year`), response includes the `weeks` array.

**Response (JSON):**

```json
{
  "years":  [{"year": 2024, "total": 1200, "uncategorized": 12}, ...],
  "months": [{"month": 1, "total": 0, "uncategorized": 0}, ..., {"month": 12, ...}],
  "weeks":  [{"bucket": 0, "startDay": 1, "endDay": 7, "total": 34, "uncategorized": 5}, ...]
}
```

- `years` is always returned (one row per year that has data — empty years omitted).
- `months` is present only when `year` is set. Always 12 entries (Jan–Dec); zero-count months included with `total: 0`.
- `weeks` is present only when `year` and `month` are both set. 4 or 5 entries depending on `YearMonth.lengthOfMonth`.

### Repository queries

Three new JPQL queries on `TransactionRepository`. All four existing pass-through filters (`accountId`, `categoryId`, `uncategorizedOnly`, `type`, `search`) are applied via the same CAST null-safe pattern already used by Dashboard's `*Filtered` methods.

```java
@Query("""
  SELECT YEAR(t.valueDate) AS y,
         COUNT(t) AS total,
         SUM(CASE WHEN t.category IS NULL THEN 1 ELSE 0 END) AS uncat
  FROM Transaction t
  WHERE t.bankAccount.user.id = :userId
    AND (CAST(:accountId AS uuid) IS NULL OR t.bankAccount.id = CAST(:accountId AS uuid))
    AND (:categoryId IS NULL OR t.category.id = :categoryId)
    AND (:uncategorizedOnly = false OR t.category IS NULL)
    AND (:type IS NULL OR ...) -- existing type predicate
    AND (:search IS NULL OR ...) -- existing search predicate
  GROUP BY YEAR(t.valueDate)
  ORDER BY YEAR(t.valueDate) DESC
""")
List<Object[]> findYearAggregates(...);
```

`findMonthAggregates(...)` — same shape, adds `AND YEAR(t.valueDate) = :year`, groups by `MONTH(t.valueDate)`.

`findDayBucketAggregates(...)` — same shape, adds `AND YEAR(t.valueDate) = :year AND MONTH(t.valueDate) = :month`, groups by `FLOOR((DAY(t.valueDate) - 1) / 7)`. Bucket math: day 1–7 → 0, day 8–14 → 1, day 15–21 → 2, day 22–28 → 3, day 29–31 → 4.

Each row returned as `Object[3]`: `[bucketValue (Integer), total (Long), uncategorized (Long)]`. The service casts these into the DTO records.

**Search predicate:** mirror the existing `buildSpec` predicate (ILIKE on merchantName + remarks). Keeping it in JPQL means it has to be duplicated from the Specification — acceptable cost since the aggregation queries can't easily share a Specification.

**Note:** the existing `idx_txn_bank_account_value_date` composite index (added in migration 018) covers the WHERE predicate. No new index needed.

### Service

`TransactionService.getTimeAggregates(userId, filters, year, month)` orchestrates:
1. Always call `findYearAggregates(...)`, populate `years`.
2. If `year != null`, call `findMonthAggregates(...)`, populate `months` (zero-fill missing months 1–12).
3. If `year != null && month != null`, call `findDayBucketAggregates(...)`, populate `weeks` (zero-fill missing buckets up to `YearMonth.lengthOfMonth - 1` / 7).

### Controller

`TransactionController.timeAggregates(...)` — `@GetMapping("/api/transactions/time-aggregates")`. Accepts the same `@RequestParam`s as `list(...)` plus `year` and `month`. Returns `TimeAggregateResponse`.

### DTOs

In `TransactionDto.java`:

```java
public record YearAgg(int year, long total, long uncategorized) {}
public record MonthAgg(int month, long total, long uncategorized) {}
public record WeekAgg(int bucket, int startDay, int endDay, long total, long uncategorized) {}
public record TimeAggregateResponse(List<YearAgg> years, List<MonthAgg> months, List<WeekAgg> weeks) {}
```

The `weeks` field is null (not empty list) when no month is selected; same for `months`.

### List endpoint

Unchanged. The frontend derives `dateFrom` / `dateTo` from the selected year/month/week and passes them into the existing `/api/transactions` and `/api/transactions/summary` endpoints. No backend change to list / summary logic.

## Frontend

### State (`TransactionPage.tsx`)

Add four new state values, all driven by `useSearchParams`:

- `view: 'list' | 'by-time'` (default `'list'`).
- `year: number | null`.
- `month: number | null` (1–12).
- `weekBucket: number | null` (0–4).

URL params: `view`, `year`, `month`, `week`. Omit any null.

**URL `week` is 1-indexed for human readability** (`week=1` = days 1–7, `week=5` = days 29–end). State `weekBucket` is 0-indexed for array math. Conversion: `weekBucket = urlWeek - 1`, `urlWeek = weekBucket + 1`. The setter pair `setWeekBucket(0)` ↔ URL `week=1` is the canonical mapping.

### Derived date range (when `view === 'by-time'`)

Replace the existing `dateFrom` / `dateTo` state with a computed value:

```ts
const { from, to } = useMemo(() => {
  if (view !== 'by-time' || year == null) return { from: dateFrom, to: dateTo }
  if (month == null) return { from: `${year}-01-01`, to: `${year}-12-31` }
  const ym = YearMonth.of(year, month)
  if (weekBucket == null) return { from: ym.atDay(1), to: ym.atEndOfMonth() }
  const startDay = weekBucket * 7 + 1
  const endDay = Math.min(startDay + 6, ym.lengthOfMonth())
  return { from: ym.atDay(startDay), to: ym.atDay(endDay) }
}, [view, year, month, weekBucket, dateFrom, dateTo])
```

(Use a tiny `YearMonth`-like helper or `dayjs`/`date-fns` if already present — match existing code style. Don't introduce a new dependency.)

The computed `from` / `to` flow into the existing `filters` object. The list and summary queries don't change.

### Default-state effect

```ts
useEffect(() => {
  if (view !== 'by-time' || !timeAggregates) return
  if (year == null && timeAggregates.years.length > 0) {
    const latestYear = timeAggregates.years[0].year // already sorted DESC
    setYear(latestYear)
    return // month effect fires on next render after months load
  }
  if (year != null && month == null && timeAggregates.months) {
    const latestMonth = [...timeAggregates.months]
      .filter(m => m.total > 0)
      .pop()
    if (latestMonth) setMonth(latestMonth.month)
  }
}, [view, timeAggregates, year, month])
```

Runs only when state is null (one-shot default). User-driven changes are URL-authoritative and won't be overwritten.

### Components

In `frontend/src/components/TimePickers.tsx` (new):

- `<PickerButton>` — shared chip showing `{label} · {total} ({uncat})`. Props: `label`, `total`, `uncategorized`, `selected`, `onClick`, `disabled`. Three visual states (selected blue / neutral / disabled gray).
- `<YearRow>` — horizontal scrollable strip.
- `<MonthRow>` — 12 buttons; wraps on mobile to 6×2. Renders disabled `<PickerButton>` for months with zero counts.
- `<WeekRow>` — 4–5 buttons + `All weeks` reset; visible only when month set.
- `<TimePickers>` — composes the three rows; takes `timeAggregates`, `year`, `month`, `weekBucket`, callbacks.

`<ViewSwitcher>` — small inline component in `TransactionPage`. Two pills, blue when active.

### API client

In `frontend/src/api/transactions.ts`:

```ts
export interface YearAgg { year: number; total: number; uncategorized: number }
export interface MonthAgg { month: number; total: number; uncategorized: number }
export interface WeekAgg { bucket: number; startDay: number; endDay: number; total: number; uncategorized: number }
export interface TimeAggregateResponse {
  years: YearAgg[]
  months: MonthAgg[] | null
  weeks: WeekAgg[] | null
}

export async function getTimeAggregates(
  filters: TransactionFilters,
  year?: number,
  month?: number,
): Promise<TimeAggregateResponse> {
  // GET /api/transactions/time-aggregates with filters + year + month
}
```

The filter object strips `undefined` / `''` / `'ALL'` the same way as existing calls.

### Query keys

- `['transactions', 'time-aggregates', filters, year, month]` — drives picker counts.
- `['transactions', filters]` — drives list (already exists; `filters` now includes the derived `dateFrom` / `dateTo`).
- `['transactions-summary', filters]` — drives Credit/Debit/Net cards (already exists).

Cache invalidation behaves automatically — changing any filter recomputes its query key.

### Mobile

- Month row wraps 6×2.
- Week row wraps when needed; on small phones, often stays one row.
- All `<PickerButton>` instances have `min-height: 44px` and `min-width: 44px` (iOS touch target).
- Pill tab and pickers fit inside the existing `p-4 sm:p-6` page padding.

### Dark mode

Use the established dark-mode classes:
- Selected button: `bg-blue-600 dark:bg-blue-500 text-white`
- Unselected: `bg-white dark:bg-gray-800 border-gray-200 dark:border-gray-700 text-gray-700 dark:text-gray-300 hover:bg-gray-50 dark:hover:bg-gray-700`
- Disabled: `opacity-40 cursor-not-allowed`

## Data flow summary

```
User clicks "By time" pill
  → setView('by-time'); URL becomes ?view=by-time
  → default-state useEffect waits on time-aggregates query
  → getTimeAggregates(filters) fires
  → response.years populated → setYear(latestYear) → URL ?view=by-time&year=2026
  → getTimeAggregates(filters, year) fires (months now present)
  → response.months populated → setMonth(latestNonEmptyMonth) → URL ?...&month=5
  → getTimeAggregates(filters, year, month) fires (weeks now present)
  → derived dateFrom/dateTo = first/last day of May 2026
  → existing /api/transactions and /api/transactions/summary refetch
  → list + summary cards render for May 2026

User clicks week button "1–7"
  → setWeekBucket(0) → URL ?...&week=1
  → derived dateFrom = 2026-05-01, dateTo = 2026-05-07
  → list + summary cards refetch and re-render
  → time-aggregates query key is unchanged (year+month same) — picker counts don't refetch
```

## Edge cases

- **No transactions at all** → year row empty → render "No transactions match your filters" instead of pickers. Switching back to `List` view restores the regular empty state.
- **Filters narrow the universe to zero in `By time`** → same as above; pickers replaced by empty-state message. User can change filters to recover.
- **Year selected but year now has no data after filter change** (e.g., user picked 2024, then switched account to one that has no 2024 data) → keep year selected (URL-driven), month row renders 12 disabled buttons, list is empty. User can click a different year.
- **Bookmarked URL with invalid year/month/week** → params still applied; pickers / list render empty. No special validation needed.
- **`uncategorizedOnly` filter on** → every aggregate row has `total === uncategorized`; buttons display both (e.g. `May · 18 (18)`). No special rendering.
- **Bulk-update from `By time` view** → existing bulk-category endpoint and confirmation flow work unchanged. After mutation, `['transactions', 'time-aggregates', ...]` is invalidated alongside `['transactions', ...]`, so the picker counts update.
- **Tab navigation persistence** → switching `List` → `By time` → `List` preserves the shared filters (search/account/category/type) but each tab keeps its own date mechanism. Switching from `List` (with dateFrom 2026-03-01) to `By time` does NOT auto-derive year=2026, month=3; the `By time` view starts from its own default (latest year + month).
- **Resetting filters via "Clear all" chip** → resets all shared filters (search, account, category, type) but does NOT switch tabs and does NOT clear year/month/week (those are the date mechanism in `By time`).

## Tests

Backend (`TransactionServiceTest`):
1. `getTimeAggregates_returnsYearsOnly_whenYearNotSet` — seeds transactions across 3 years; asserts response has `years.length == 3`, `months == null`, `weeks == null`.
2. `getTimeAggregates_returnsMonthsArray_whenYearSet` — asserts `months.length == 12`, zero-fills missing months, sums match.
3. `getTimeAggregates_returnsWeekBuckets_whenYearAndMonthSet` — asserts week bucket math: day 1 → bucket 0, day 8 → bucket 1, day 29 → bucket 4; verifies 5 buckets for 31-day month, 4 buckets for Feb non-leap.
4. `getTimeAggregates_appliesAccountFilter` — seeds two accounts, sends `accountId`, asserts only one account's transactions are aggregated.
5. `getTimeAggregates_uncategorizedColumnCountsNullCategoryOnly` — seeds 3 categorized + 2 uncategorized; asserts `total == 5`, `uncategorized == 2`.
6. `getTimeAggregates_emptyUniverse_returnsEmptyYearsArray` — no data → `years.length == 0`.

No frontend tests (project has no frontend test harness).

## Files touched

**Backend:**
- `backend/src/main/java/com/omprakashgautam/homelab/spends/repository/TransactionRepository.java` — 3 new aggregation queries.
- `backend/src/main/java/com/omprakashgautam/homelab/spends/service/TransactionService.java` — new `getTimeAggregates(...)` method.
- `backend/src/main/java/com/omprakashgautam/homelab/spends/controller/TransactionController.java` — new `@GetMapping("/time-aggregates")`.
- `backend/src/main/java/com/omprakashgautam/homelab/spends/dto/TransactionDto.java` — 4 new records (`YearAgg`, `MonthAgg`, `WeekAgg`, `TimeAggregateResponse`).
- `backend/src/test/java/.../service/TransactionServiceTest.java` — 6 new tests.

**Frontend:**
- `frontend/src/pages/TransactionPage.tsx` — view switcher, URL sync, derived date range, conditional picker render.
- `frontend/src/components/TimePickers.tsx` (new) — `PickerButton`, `YearRow`, `MonthRow`, `WeekRow`, `TimePickers`.
- `frontend/src/api/transactions.ts` — `TimeAggregateResponse` interface + `getTimeAggregates(...)` function.

No DB migration. No new dependencies. No env vars. Reuses existing `idx_txn_bank_account_value_date` index.

## Risk

Low.

- Backend changes are additive (new endpoint, no changes to list/summary).
- Frontend additions live behind the `view=by-time` toggle — `view=list` is the default and identical to today.
- Filter pipeline reuses the established `*Filtered` CAST-null pattern from Dashboard.
- No data migration, no schema change.
- Largest risk is the 3 new JPQL aggregation queries duplicating filter predicates from `buildSpec` — but they only need to mirror simple equality filters, not the search predicate's full ILIKE behavior (which is a single shared SQL fragment). Drift risk is small and caught by the test suite.
