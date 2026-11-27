# Widget Account + Custom Date Range Filters — Design

**Date:** 2026-05-03
**Component:** Custom Dashboard widgets (`/dashboards/{id}`)
**Status:** Approved for planning

## Goal

Let users scope a dashboard widget to (a) a specific bank account and/or (b) a custom date range. Today the widget filter is one-of `ALL`/`CATEGORY`/`TAG` with no account dimension at all, and the time window is purely relative (`periodMonths: 3/6/12/24/0`). Both new dimensions are orthogonal to the existing filter and to each other — a widget can be "Food in Bank X from 2020-01-01 to today."

## Non-goals

- Multi-account selection (one account or all)
- "To without From" semantics ("everything before X")
- Custom day-of-week / month-of-year / quarter pickers
- Backfilling existing widgets — they default to `accountId=null, customFrom=null, customTo=null` and behave identically

## Behavior

### Account filter

A new optional `accountId` dimension on every widget, orthogonal to the existing `FilterType` (so a widget can be "Category=Food AND Account=Bank X"). When set, all aggregate queries restrict to transactions from that account. When null, all accounts are included (current behavior).

In the Widget form, an "Account" dropdown appears between Filter and Period sections — but only when the user has more than one bank account (matching the Dashboard pattern). Single-account users see no extra UI and never send the field.

### Custom date range

Two new nullable date columns: `customFrom` and `customTo`. When `customFrom` is set, the widget's time window becomes `[customFrom, customTo ?? LocalDate.now()]` and the relative `periodMonths` is ignored. When `customFrom` is null, behavior is unchanged (relative window from latest-tx anchor).

DB-level constraint: `customTo` cannot be set without `customFrom`. When both are set, `customFrom <= customTo`.

In the Widget form, the period row gains a 6th "Custom ▾" pill alongside the existing `3m / 6m / 12m / 24m / All`. Clicking it expands a popover with two `<input type="date">` inputs (From, To) and an "Apply" button. From is required; To is optional (placeholder text: "today"). Selecting any non-Custom pill clears `customFrom`/`customTo`. When the widget has a custom range, the pill displays as `"2012-01-01 → 2014-12-31"` (both set) or `"2020-01-01 → today"` (only from set).

## Schema (migration 023)

```sql
ALTER TABLE dashboard_widget
    ADD COLUMN account_id  UUID NULL REFERENCES bank_account(id) ON DELETE SET NULL,
    ADD COLUMN custom_from DATE NULL,
    ADD COLUMN custom_to   DATE NULL,
    ADD CONSTRAINT dashboard_widget_custom_range_chk CHECK (
        (custom_from IS NULL AND custom_to IS NULL)
        OR (custom_from IS NOT NULL AND (custom_to IS NULL OR custom_from <= custom_to))
    );
```

`ON DELETE SET NULL` on `account_id`: if the user deletes a bank account that a widget references, the widget silently reverts to "all accounts" rather than disappearing or erroring.

## Entity / DTO

`DashboardWidget` entity gains:
```java
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "account_id")
@ToString.Exclude
private BankAccount account;

@Column(name = "custom_from")
private LocalDate customFrom;

@Column(name = "custom_to")
private LocalDate customTo;
```

`WidgetDto` records (`CreateRequest`, `UpdateRequest`, `PreviewRequest`, `WidgetResponse`) gain:
```java
UUID accountId,            // nullable
LocalDate customFrom,      // nullable
LocalDate customTo         // nullable; only valid if customFrom is also set
```

DTO-level validation (controller throws `ResponseStatusException(BAD_REQUEST)`):
- If `customTo != null && customFrom == null` → 400 "customTo requires customFrom"
- If `customFrom != null && customTo != null && customFrom.isAfter(customTo)` → 400 "customFrom must be on or before customTo"
- `accountId` ownership check: if non-null, must belong to the current user (404 otherwise)

## Service logic

`WidgetService.getWidgetData` and `previewWidget` — time-window resolution becomes:

```java
LocalDate from, to;
if (widget.getCustomFrom() != null) {
    from = widget.getCustomFrom();
    to   = widget.getCustomTo() != null ? widget.getCustomTo() : LocalDate.now();
} else if (widget.getPeriodMonths() == 0) {
    from = LocalDate.of(2000, 1, 1);
    to   = anchor;
} else {
    from = anchor.minusMonths(widget.getPeriodMonths()).withDayOfMonth(1);
    to   = anchor;
}
```

Custom-range widgets always end at `LocalDate.now()` when `customTo` is null — they extend automatically as time passes ("From 2020-01-01" gains coverage each day).

For the empty-data short-circuit: when `anchor == null` (user has zero transactions), return `emptyData(widget)` regardless of the time-window mode.

## Repository — account-filtered query variants

Reuse the established `CAST(:accountId AS uuid) IS NULL OR t.bankAccount.id = CAST(:accountId AS uuid)` pattern from the Bank Account Context phase (already used by 7 dashboard methods).

Add 8 new methods to `TransactionRepository`:
- `categoryBreakdownAllByAccount(userId, from, to, accountId)`
- `categoryBreakdownAllIncomeByAccount(userId, from, to, accountId)`
- `categoryBreakdownAllCountByAccount(userId, from, to, accountId)`
- `categoryBreakdownForIdsByAccount(userId, from, to, ids, accountId)`
- `categoryBreakdownForIdsIncomeByAccount(userId, from, to, ids, accountId)`
- `categoryBreakdownForIdsCountByAccount(userId, from, to, ids, accountId)`
- `monthlyTrendAllByAccount(userId, from, to, accountId)`
- `monthlyTrendForIdsByAccount(userId, from, to, ids, accountId)`

Reuse existing `*Filtered` methods (introduced in Bank Account Context phase) for stat data:
- `sumWithdrawalsFiltered(userId, from, to, accountId)`
- `sumDepositsFiltered(userId, from, to, accountId)`
- `countInPeriodFiltered(userId, from, to, accountId)`

`WidgetService.fetchBreakdown`, `fetchMonthlyTrend`, `fetchTotalSpend`, `buildStatData` route through the new `*ByAccount` (or existing `*Filtered`) variants always, passing `widget.getAccount() != null ? widget.getAccount().getId() : null`. The CAST-null-safe predicate makes the unfiltered case a no-op so we don't duplicate code paths.

## Frontend

### API client (`api/widgets.ts`)
`Widget`, `CreateWidgetRequest`, `UpdateWidgetRequest`, `PreviewWidgetRequest` interfaces gain:
```typescript
accountId?: string | null
customFrom?: string | null    // ISO date YYYY-MM-DD
customTo?: string | null      // ISO date YYYY-MM-DD
```

### `WidgetForm.tsx`

**State:**
- `accountId: string` — defaults to `existing?.accountId ?? ''`
- `customFrom: string` — defaults to `existing?.customFrom ?? ''`
- `customTo: string` — defaults to `existing?.customTo ?? ''`
- `customPopoverOpen: boolean` — for the "Custom" pill

**Bank accounts query:**
```typescript
const { data: accounts = [] } = useQuery({
  queryKey: ['bank-accounts'],
  queryFn: getBankAccounts,
  staleTime: Infinity,
})
```

**Account dropdown** (between existing Filter and Period sections, conditional on `accounts.length > 1`):
```jsx
<select value={accountId} onChange={e => setAccountId(e.target.value)}>
  <option value="">All accounts</option>
  {accounts.map(a => <option key={a.id} value={a.id}>{a.bankName} {a.accountNumberMasked ?? ''}</option>)}
</select>
```

**Period row** — gains a 6th pill:
```jsx
<button onClick={() => setCustomPopoverOpen(!customPopoverOpen)} className={...active when customFrom is set...}>
  {customFrom ? formatRange(customFrom, customTo) : 'Custom ▾'}
</button>
```

`formatRange(from, to)` displays `"2012-01-01 → 2014-12-31"` when both set, `"2012-01-01 → today"` when only `from`. (Plain text — no special "all full years" condensing for now; YAGNI.)

**Custom popover** (anchored under the Custom pill):
- Two date inputs: From (required), To (optional, placeholder "today")
- "Apply" button (disabled until From is filled)
- "Clear" button — sets both to '' and closes
- On Apply: closes popover; if `from` is set, period section visually marks Custom pill active

Selecting any other period pill (3m/6m/12m/24m/All) clears `customFrom` and `customTo`.

**Submit logic** (`handleSubmit`):
- Send `accountId: accountId || undefined`
- Send `customFrom: customFrom || undefined`, `customTo: customTo || undefined`
- Frontend pre-validation (mirrors backend): if `customTo && !customFrom` → block submit with inline error; if `customFrom > customTo` → block.

**Preview** — `previewWidget()` request body includes the three new fields. Debounced refresh logic (existing 600ms `useEffect`) gains `accountId`, `customFrom`, `customTo` to the dep array.

### `DashboardDetailPage.tsx` widget card

The existing badge ("6m", "All time") gains:
- When `customFrom` is set: badge shows `"2012-01-01 → today"` (or full range)
- When `accountId` is set: small bank-icon chip beside the period badge with the account's masked number

Both can appear simultaneously.

## Edge cases

- **Account deleted while referenced** — DB sets `account_id = NULL` via `ON DELETE SET NULL`; widget silently reverts to "all accounts" on next render.
- **Single-account user** — Account dropdown hidden. If a widget was somehow saved with an `accountId` that's now the sole account, behavior is unchanged (the filter is a no-op when only one account exists). No data migration needed.
- **Custom range with no transactions** — falls through to existing empty-state UI (`WidgetRenderer` already handles `slices: []`/`points: []`).
- **`customTo` in the future** — allowed; widget shows whatever data falls before today (no clamping needed since the query just returns rows ≤ to-date).
- **Validation** — backend rejects `to-without-from` and `from > to` with HTTP 400. Frontend mirrors this to prevent confusing API errors.
- **Migration on existing widgets** — new columns default to NULL; all existing widgets behave identically.
- **Preview vs save** — preview already builds a temp widget; the temp widget builder gains `accountId`/`customFrom`/`customTo` so preview honors them.

## Tests

Backend (`WidgetServiceTest`) — 5 new tests:
- `getWidgetData_withCustomRange_usesProvidedDates` — widget with from=2020-01-01, to=2020-12-31; assert those exact dates flow into the breakdown query (ArgumentCaptor on the new `*ByAccount` method).
- `getWidgetData_withCustomFromOnly_resolvesToToday` — widget with only customFrom set; assert query receives `to=LocalDate.now()`.
- `getWidgetData_withCustomRangeAndAccount_filtersBoth` — widget with both custom range + accountId; assert both flow through.
- `getWidgetData_withCustomRangeAndPeriodMonths_customRangeWins` — both set; time window matches custom range.
- `previewWidget_withCustomRangeAndAccount_routesCorrectly` — same for preview path (verify temp widget carries the fields).

Backend (`WidgetControllerTest`) — 2 new tests:
- `createWidget_withCustomToOnly_returns400` — `customTo` set without `customFrom`.
- `createWidget_withCustomFromAfterCustomTo_returns400` — `customFrom > customTo`.

Existing tests must continue to pass without modification — all new fields are optional with safe defaults.

No frontend tests (no harness).

## Files touched

**Backend:**
- New: `backend/src/main/resources/db/changelog/changes/023-widget-account-and-date-range.yaml` (Liquibase YAML, matching the project's existing convention — see 022-dashboards.yaml)
- Modify: `backend/src/main/java/.../model/DashboardWidget.java`
- Modify: `backend/src/main/java/.../dto/WidgetDto.java`
- Modify: `backend/src/main/java/.../service/WidgetService.java`
- Modify: `backend/src/main/java/.../controller/WidgetController.java` (validation in create/update)
- Modify: `backend/src/main/java/.../repository/TransactionRepository.java` (8 new JPQL methods)
- Modify: `backend/src/test/java/.../service/WidgetServiceTest.java`
- Modify: `backend/src/test/java/.../controller/WidgetControllerTest.java`

**Frontend:**
- Modify: `frontend/src/api/widgets.ts`
- Modify: `frontend/src/components/WidgetForm.tsx`
- Modify: `frontend/src/pages/DashboardDetailPage.tsx` (badge updates)

## Risk

Low to moderate. New columns are nullable with safe defaults; existing widgets are untouched. The biggest surface area is the 8 new repository methods, but they all follow the established CAST-null-safe pattern from Bank Account Context. The frontend popover is new UI but uses native `<input type="date">` and standard React state — no new libraries.
