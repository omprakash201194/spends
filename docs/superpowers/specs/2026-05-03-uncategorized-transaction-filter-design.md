# Uncategorized Transaction Filter — Design

**Date:** 2026-05-03
**Page:** `TransactionPage` (`/transactions`)
**Status:** Approved for planning

## Goal

Let users filter the Transactions list to show only transactions whose `category` is `null` (uncategorized). Today the "All categories" dropdown filters by a specific category but offers no way to surface the uncategorized backlog, which exists since the "Remove Miscellaneous fallback" change made `category` nullable.

## Non-goals

- Filter persistence across sessions (no other filter persists either).
- Uncategorized-count badge on sidebar nav.
- Adding the same filter to Reports or other pages — out of scope; trivial follow-up if needed.

## Behavior

In the existing "All categories" `<select>` on `TransactionPage`, add one extra option at the top: `Uncategorized` with sentinel value `__UNCAT__`. Selecting it filters to transactions where `category IS NULL` and disables the regular `categoryId` path (the two are mutually exclusive).

A filter chip ("uncategorized × ") appears alongside the existing chips, removable the same way. The "Clear filters" button resets it. Pagination resets to page 0 on change, same as every other filter.

## Frontend

### State (`TransactionPage.tsx`)

Add one boolean: `uncategorizedOnly: boolean` (default `false`).

The `<select>` is a controlled component whose `value` is derived:
- `uncategorizedOnly === true` → `__UNCAT__`
- otherwise → `categoryId`

On change handler:
- `__UNCAT__` → `setUncategorizedOnly(true); setCategoryId(''); setPage(0)`
- any UUID → `setCategoryId(uuid); setUncategorizedOnly(false); setPage(0)`
- empty string → `setCategoryId(''); setUncategorizedOnly(false); setPage(0)`

`hasFilters` (line 181) gains `|| uncategorizedOnly`. Reset button (`setSearch(''); setCategoryId(''); setAccountId('')`) gains `setUncategorizedOnly(false)`.

The `filters` and `summaryFilters` objects gain `uncategorizedOnly: uncategorizedOnly || undefined`. The `enabled` guard on the summary query gains `|| uncategorizedOnly`.

### Filter chip

Mirror the existing `categoryId` chip pattern (line 445), with neutral gray styling (purple is reserved for the real-category chip):
```
{uncategorizedOnly && <span className="...bg-gray-100 dark:bg-gray-700 text-gray-700 dark:text-gray-300">uncategorized<button onClick={() => { setUncategorizedOnly(false); setPage(0) }}>×</button></span>}
```

### Dropdown rendering

Inside the `<select>`, after `<option value="">All categories</option>` and before the existing `renderCategoryOptions(buildCategoryTree(categories))` call:
```jsx
<option value="__UNCAT__">Uncategorized</option>
<option value="__SEP__" disabled>──────────</option>
```
The disabled separator option provides visual breathing room between the special filter and the real category tree.

### API client

In `frontend/src/api/transactions.ts`:
- `TransactionFilters` interface gains `uncategorizedOnly?: boolean`.
- The existing query-param strip predicate (`v !== undefined && v !== '' && v !== 'ALL'`) does NOT strip `false`, so a literal `false` would serialize as `?uncategorizedOnly=false`. Avoid this by sending the field as `uncategorizedOnly: uncategorizedOnly || undefined` from `TransactionPage` — the existing `v !== undefined` rule then strips it cleanly. Do not change the API-layer predicate (no need; safer to keep the strip rule the same for all callers).
- `downloadTransactionsCsv` (in `frontend/src/api/export.ts`) gets the same field added to its filter object, with the same query-param treatment.

## Backend

### Controller (`TransactionController.java`)

Three endpoints get a new optional param:

```java
@RequestParam(required = false) Boolean uncategorizedOnly
```

Added to:
1. `list(...)` — line ~42 (GET `/api/transactions`)
2. `summary(...)` — line ~62 (GET `/api/transactions/summary`)
3. The CSV export endpoint in `ExportController` (`GET /api/export/transactions`)

Forwarded into the corresponding service method.

### Service (`TransactionService.java`)

Add `boolean uncategorizedOnly` parameter to:
- `list(...)` (line 47)
- `listAll(...)` (line 92)
- `getSummary(...)` (line 106)

Forwarded into `buildSpec(...)`. When `uncategorizedOnly == true`, skip the `expandCategoryIds` call entirely (no point expanding a category that won't be used).

### Spec change

In `buildSpec` (line ~193), replace the existing category branch with:

```java
if (uncategorizedOnly) {
    predicates.add(cb.isNull(root.get("category")));
} else if (categoryIds != null && !categoryIds.isEmpty()) {
    predicates.add(root.get("category").get("id").in(categoryIds));
}
```

Resolution rule: if `uncategorizedOnly == true`, the `categoryId` param is ignored even if also sent. Defensive against bad clients — UI guarantees they're never both set.

### `ExportService`

`ExportService.export(...)` already calls `transactionService.listAll(...)` — pass the new `uncategorizedOnly` boolean through.

## Data flow summary

```
User selects "Uncategorized" in dropdown
  → setUncategorizedOnly(true), setCategoryId(''), setPage(0)
  → React-Query refetches with new filters object
  → GET /api/transactions?uncategorizedOnly=true
  → TransactionController.list passes through to TransactionService.list
  → buildSpec adds cb.isNull(category) predicate, skips category-IN predicate
  → JPA returns only rows where category_id IS NULL
  → list re-renders, filter chip appears
```

## Edge cases

- **Bulk update** — selecting all uncategorized rows then assigning a category works unchanged; the bulk-update endpoint changes `categoryId` on the selected IDs, doesn't touch the filter. After mutation, the `transactions` query invalidates → list refetches → updated rows disappear from the filtered view. Desired behavior: visual confirmation rows got categorized.
- **Hierarchical category subtree expansion** — does not apply when `uncategorizedOnly=true`. Service skips `expandCategoryIds` entirely.
- **Reviewed flag** — orthogonal; an uncategorized transaction can still be reviewed/unreviewed.
- **Empty result with filter active** — handled by existing empty-state UI; no new code needed.
- **Both `categoryId` and `uncategorizedOnly=true` sent (e.g., curl)** — `uncategorizedOnly` wins; `categoryId` is silently ignored. Documented in the controller's existing Javadoc.

## Tests

Backend (`TransactionServiceTest` — extend if exists, create if not):
- `list_uncategorizedOnly_returnsOnlyTransactionsWithNullCategory` — seeds 2 categorized + 2 uncategorized, asserts list returns only the 2 uncategorized.
- `list_uncategorizedOnlyAndCategoryId_uncategorizedWins` — sends both params, asserts result matches uncategorized-only behavior.
- `getSummary_uncategorizedOnly_aggregatesOnlyNullCategoryRows` — verifies summary aggregation honors the filter.

Existing tests must continue to pass without modification — new param is optional and defaults to `false`.

No frontend tests; project has no frontend test harness.

## Files touched

**Backend:**
- `backend/src/main/java/.../controller/TransactionController.java`
- `backend/src/main/java/.../controller/ExportController.java`
- `backend/src/main/java/.../service/TransactionService.java`
- `backend/src/main/java/.../service/ExportService.java`
- `backend/src/test/java/.../service/TransactionServiceTest.java` (new or extended)

**Frontend:**
- `frontend/src/pages/TransactionPage.tsx`
- `frontend/src/api/transactions.ts`
- `frontend/src/api/export.ts`

No DB migration. No new dependencies. No env vars.

## Risk

Low. Single boolean threaded through existing filter pipeline. The mutually-exclusive UI design and backend defense prevent any ambiguous state. Existing categoryId behavior is untouched.
