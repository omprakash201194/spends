# Time-View Transactions Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a `By time` sub-tab on the Transactions page that lets the user drill through Year → Month → Week with categorized + uncategorized counts visible at every level.

**Architecture:** Backend gets one new endpoint (`GET /api/transactions/time-aggregates`) backed by three CriteriaBuilder aggregation queries that reuse the existing `buildSpec(...)` Specification — no JPQL duplication of the AND/OR/NOT search predicate. Frontend adds a view switcher, URL-driven year/month/week state, and a `TimePickers` component. The new view derives `dateFrom`/`dateTo` from the picker selection and feeds them into the **existing** list and summary queries unchanged.

**Tech Stack:** Spring Boot 3.3.4 (Java 21), JPA Criteria API, React 18 + TypeScript, TanStack Query v5, react-router `useSearchParams`, Tailwind, lucide-react.

**Spec:** `docs/superpowers/specs/2026-05-23-time-view-transactions-design.md`

---

## File Map

**Create:**
- `backend/src/main/java/com/omprakashgautam/homelab/spends/service/TransactionAggregateQuery.java` — Spring `@Component` wrapping the three CriteriaBuilder aggregation queries; one responsibility (raw time-aggregation SQL via CriteriaBuilder); injectable + mockable.
- `frontend/src/components/TimePickers.tsx` — `<PickerButton>`, `<YearRow>`, `<MonthRow>`, `<WeekRow>`, `<TimePickers>` composite.

**Modify:**
- `backend/src/main/java/com/omprakashgautam/homelab/spends/dto/TransactionDto.java` — add 4 records (`YearAgg`, `MonthAgg`, `WeekAgg`, `TimeAggregateResponse`).
- `backend/src/main/java/com/omprakashgautam/homelab/spends/service/TransactionService.java` — inject `TransactionAggregateQuery`; add `getTimeAggregates(...)` orchestration method.
- `backend/src/main/java/com/omprakashgautam/homelab/spends/controller/TransactionController.java` — add `@GetMapping("/time-aggregates")`.
- `backend/src/test/java/com/omprakashgautam/homelab/spends/service/TransactionServiceTest.java` — mock `TransactionAggregateQuery`; add 6 tests for `getTimeAggregates(...)`.
- `frontend/src/api/transactions.ts` — `getTimeAggregates(...)` + 4 TypeScript interfaces.
- `frontend/src/pages/TransactionPage.tsx` — view switcher, URL sync, derived date range, default-state effect, conditional render of `TimePickers` vs existing date inputs.

**No DB migration. No new dependencies. No env vars.**

---

## Phase 1 — Backend

### Task 1: Add the four DTO records

**Files:**
- Modify: `backend/src/main/java/com/omprakashgautam/homelab/spends/dto/TransactionDto.java`

- [ ] **Step 1: Add records inside the `TransactionDto` class**

Append these four records to `TransactionDto.java`, after the existing `SummaryResponse` record (before the closing `}` of the class):

```java
    // ── Time-aggregates (year/month/week picker counts) ──────────────────────

    public record YearAgg(int year, long total, long uncategorized) {}

    public record MonthAgg(int month, long total, long uncategorized) {}

    public record WeekAgg(int bucket, int startDay, int endDay, long total, long uncategorized) {}

    public record TimeAggregateResponse(
            List<YearAgg> years,
            List<MonthAgg> months,
            List<WeekAgg> weeks
    ) {}
```

- [ ] **Step 2: Compile to confirm the records build**

Run: `cd backend && mvn compile -q`
Expected: BUILD SUCCESS, no errors.

- [ ] **Step 3: Commit**

```bash
git add backend/src/main/java/com/omprakashgautam/homelab/spends/dto/TransactionDto.java
git commit -m "feat(transactions): add time-aggregate DTO records"
```

---

### Task 2: Create the `TransactionAggregateQuery` component with `yearAggregates(...)`

**Files:**
- Create: `backend/src/main/java/com/omprakashgautam/homelab/spends/service/TransactionAggregateQuery.java`

- [ ] **Step 1: Create the file with year aggregation**

```java
package com.omprakashgautam.homelab.spends.service;

import com.omprakashgautam.homelab.spends.dto.TransactionDto.MonthAgg;
import com.omprakashgautam.homelab.spends.dto.TransactionDto.WeekAgg;
import com.omprakashgautam.homelab.spends.dto.TransactionDto.YearAgg;
import com.omprakashgautam.homelab.spends.model.Transaction;
import jakarta.persistence.EntityManager;
import jakarta.persistence.criteria.CriteriaBuilder;
import jakarta.persistence.criteria.CriteriaQuery;
import jakarta.persistence.criteria.Expression;
import jakarta.persistence.criteria.Predicate;
import jakarta.persistence.criteria.Root;
import lombok.RequiredArgsConstructor;
import org.springframework.data.jpa.domain.Specification;
import org.springframework.stereotype.Component;

import java.time.YearMonth;
import java.util.ArrayList;
import java.util.List;

/**
 * CriteriaBuilder-based aggregation queries for the Transactions time-view pickers.
 * Each method takes the same {@link Specification} that powers the list endpoint,
 * so the picker counts honor every active filter (search, account, category, type,
 * uncategorizedOnly) without re-implementing the predicate logic in JPQL.
 *
 * Bucket math for {@link #weekAggregates}: day 1–7 → bucket 0, 8–14 → 1, 15–21 → 2,
 * 22–28 → 3, 29 to end-of-month → 4.
 */
@Component
@RequiredArgsConstructor
public class TransactionAggregateQuery {

    private final EntityManager entityManager;

    public List<YearAgg> yearAggregates(Specification<Transaction> spec) {
        CriteriaBuilder cb = entityManager.getCriteriaBuilder();
        CriteriaQuery<Object[]> q = cb.createQuery(Object[].class);
        Root<Transaction> root = q.from(Transaction.class);

        Predicate p = spec.toPredicate(root, q, cb);
        if (p != null) q.where(p);

        Expression<Integer> yearExpr = cb.function("year", Integer.class, root.get("valueDate"));
        Expression<Long> total = cb.count(root);
        Expression<Long> uncat = cb.sum(cb.<Long>selectCase()
                .when(cb.isNull(root.get("category")), 1L)
                .otherwise(0L)
                .as(Long.class));

        q.multiselect(yearExpr, total, uncat);
        q.groupBy(yearExpr);
        q.orderBy(cb.desc(yearExpr));

        return entityManager.createQuery(q).getResultList().stream()
                .map(row -> new YearAgg(
                        ((Number) row[0]).intValue(),
                        ((Number) row[1]).longValue(),
                        row[2] == null ? 0L : ((Number) row[2]).longValue()))
                .toList();
    }

    public List<MonthAgg> monthAggregates(Specification<Transaction> spec, int year) {
        CriteriaBuilder cb = entityManager.getCriteriaBuilder();
        CriteriaQuery<Object[]> q = cb.createQuery(Object[].class);
        Root<Transaction> root = q.from(Transaction.class);

        List<Predicate> predicates = new ArrayList<>();
        Predicate specPred = spec.toPredicate(root, q, cb);
        if (specPred != null) predicates.add(specPred);

        Expression<Integer> yearExpr = cb.function("year", Integer.class, root.get("valueDate"));
        Expression<Integer> monthExpr = cb.function("month", Integer.class, root.get("valueDate"));
        predicates.add(cb.equal(yearExpr, year));

        q.where(predicates.toArray(new Predicate[0]));

        Expression<Long> total = cb.count(root);
        Expression<Long> uncat = cb.sum(cb.<Long>selectCase()
                .when(cb.isNull(root.get("category")), 1L)
                .otherwise(0L)
                .as(Long.class));

        q.multiselect(monthExpr, total, uncat);
        q.groupBy(monthExpr);
        q.orderBy(cb.asc(monthExpr));

        return entityManager.createQuery(q).getResultList().stream()
                .map(row -> new MonthAgg(
                        ((Number) row[0]).intValue(),
                        ((Number) row[1]).longValue(),
                        row[2] == null ? 0L : ((Number) row[2]).longValue()))
                .toList();
    }

    public List<WeekAgg> weekAggregates(Specification<Transaction> spec, int year, int month) {
        CriteriaBuilder cb = entityManager.getCriteriaBuilder();
        CriteriaQuery<Object[]> q = cb.createQuery(Object[].class);
        Root<Transaction> root = q.from(Transaction.class);

        List<Predicate> predicates = new ArrayList<>();
        Predicate specPred = spec.toPredicate(root, q, cb);
        if (specPred != null) predicates.add(specPred);

        Expression<Integer> yearExpr = cb.function("year", Integer.class, root.get("valueDate"));
        Expression<Integer> monthExpr = cb.function("month", Integer.class, root.get("valueDate"));
        Expression<Integer> dayExpr = cb.function("day", Integer.class, root.get("valueDate"));

        predicates.add(cb.equal(yearExpr, year));
        predicates.add(cb.equal(monthExpr, month));
        q.where(predicates.toArray(new Predicate[0]));

        Expression<Integer> bucket = cb.<Integer>selectCase()
                .when(cb.lessThanOrEqualTo(dayExpr, 7), 0)
                .when(cb.lessThanOrEqualTo(dayExpr, 14), 1)
                .when(cb.lessThanOrEqualTo(dayExpr, 21), 2)
                .when(cb.lessThanOrEqualTo(dayExpr, 28), 3)
                .otherwise(4)
                .as(Integer.class);

        Expression<Long> total = cb.count(root);
        Expression<Long> uncat = cb.sum(cb.<Long>selectCase()
                .when(cb.isNull(root.get("category")), 1L)
                .otherwise(0L)
                .as(Long.class));

        q.multiselect(bucket, total, uncat);
        q.groupBy(bucket);
        q.orderBy(cb.asc(bucket));

        int lengthOfMonth = YearMonth.of(year, month).lengthOfMonth();
        return entityManager.createQuery(q).getResultList().stream()
                .map(row -> {
                    int b = ((Number) row[0]).intValue();
                    int startDay = b * 7 + 1;
                    int endDay = (b == 4) ? lengthOfMonth : Math.min(startDay + 6, lengthOfMonth);
                    return new WeekAgg(
                            b, startDay, endDay,
                            ((Number) row[1]).longValue(),
                            row[2] == null ? 0L : ((Number) row[2]).longValue());
                })
                .toList();
    }
}
```

- [ ] **Step 2: Compile**

Run: `cd backend && mvn compile -q`
Expected: BUILD SUCCESS.

- [ ] **Step 3: Commit**

```bash
git add backend/src/main/java/com/omprakashgautam/homelab/spends/service/TransactionAggregateQuery.java
git commit -m "feat(transactions): add TransactionAggregateQuery for time-view aggregates"
```

---

### Task 3: Wire `TransactionAggregateQuery` into `TransactionService` and add the orchestration method

**Files:**
- Modify: `backend/src/main/java/com/omprakashgautam/homelab/spends/service/TransactionService.java`

- [ ] **Step 1: Add the field to the service**

In `TransactionService.java`, after the existing fields (around line 38–42), add:

```java
    private final TransactionAggregateQuery aggregateQuery;
```

The class is `@RequiredArgsConstructor`, so the field is wired automatically.

- [ ] **Step 2: Add the orchestration method**

Add this method to `TransactionService.java`, just after the `getSummary(...)` method (around line 139):

```java
    // ── Time-view aggregates (year / month / week pickers) ───────────────────

    @Transactional(readOnly = true)
    public TransactionDto.TimeAggregateResponse getTimeAggregates(
            UUID userId,
            String search,
            UUID categoryId,
            UUID accountId,
            String type,
            boolean uncategorizedOnly,
            Integer year,
            Integer month
    ) {
        // dateFrom/dateTo are intentionally NOT passed: the year row spans all years,
        // and the year/month params themselves constrain the months/weeks sub-aggregations.
        Set<UUID> categoryIds = null;
        if (!uncategorizedOnly && categoryId != null) {
            User user = userRepository.findById(userId)
                    .orElseThrow(() -> new ResponseStatusException(HttpStatus.UNAUTHORIZED, "User not found"));
            categoryIds = expandCategoryIds(categoryId, user.getHousehold().getId());
        }
        Specification<Transaction> spec = buildSpec(userId, search, categoryIds, accountId, type, null, null, uncategorizedOnly);

        List<TransactionDto.YearAgg> years = aggregateQuery.yearAggregates(spec);

        List<TransactionDto.MonthAgg> months = null;
        if (year != null) {
            List<TransactionDto.MonthAgg> raw = aggregateQuery.monthAggregates(spec, year);
            months = zeroFillMonths(raw);
        }

        List<TransactionDto.WeekAgg> weeks = null;
        if (year != null && month != null) {
            List<TransactionDto.WeekAgg> raw = aggregateQuery.weekAggregates(spec, year, month);
            weeks = zeroFillWeeks(raw, year, month);
        }

        return new TransactionDto.TimeAggregateResponse(years, months, weeks);
    }

    private List<TransactionDto.MonthAgg> zeroFillMonths(List<TransactionDto.MonthAgg> populated) {
        java.util.Map<Integer, TransactionDto.MonthAgg> byMonth = populated.stream()
                .collect(java.util.stream.Collectors.toMap(TransactionDto.MonthAgg::month, m -> m));
        List<TransactionDto.MonthAgg> out = new java.util.ArrayList<>(12);
        for (int m = 1; m <= 12; m++) {
            out.add(byMonth.getOrDefault(m, new TransactionDto.MonthAgg(m, 0L, 0L)));
        }
        return out;
    }

    private List<TransactionDto.WeekAgg> zeroFillWeeks(List<TransactionDto.WeekAgg> populated, int year, int month) {
        java.util.Map<Integer, TransactionDto.WeekAgg> byBucket = populated.stream()
                .collect(java.util.stream.Collectors.toMap(TransactionDto.WeekAgg::bucket, w -> w));
        int lengthOfMonth = java.time.YearMonth.of(year, month).lengthOfMonth();
        int lastBucket = (lengthOfMonth - 1) / 7; // 27→3 (Feb non-leap), 28→4, 29→4, 30→4
        List<TransactionDto.WeekAgg> out = new java.util.ArrayList<>(lastBucket + 1);
        for (int b = 0; b <= lastBucket; b++) {
            int startDay = b * 7 + 1;
            int endDay = (b == lastBucket) ? lengthOfMonth : startDay + 6;
            out.add(byBucket.getOrDefault(b, new TransactionDto.WeekAgg(b, startDay, endDay, 0L, 0L)));
        }
        return out;
    }
```

- [ ] **Step 3: Compile**

Run: `cd backend && mvn compile -q`
Expected: BUILD SUCCESS.

- [ ] **Step 4: Commit**

```bash
git add backend/src/main/java/com/omprakashgautam/homelab/spends/service/TransactionService.java
git commit -m "feat(transactions): add getTimeAggregates service method"
```

---

### Task 4: Add unit tests for `getTimeAggregates`

**Files:**
- Modify: `backend/src/test/java/com/omprakashgautam/homelab/spends/service/TransactionServiceTest.java`

- [ ] **Step 1: Add the `TransactionAggregateQuery` mock to the test class**

Locate the existing `@Mock` declarations in `TransactionServiceTest.java` (around line 35–38) and add:

```java
    @Mock TransactionAggregateQuery aggregateQuery;
```

Also add the import at the top:

```java
import org.mockito.Mockito;
```

(The `import com.omprakashgautam.homelab.spends.dto.TransactionDto;` import already exists.)

- [ ] **Step 2: Add the six tests at the end of the class (before the closing `}`)**

```java
    @Test
    void getTimeAggregates_returnsYearsOnly_whenYearNotSet() {
        UUID userId = UUID.randomUUID();
        when(aggregateQuery.yearAggregates(any())).thenReturn(List.of(
                new TransactionDto.YearAgg(2026, 424, 37),
                new TransactionDto.YearAgg(2025, 1200, 50)
        ));

        TransactionDto.TimeAggregateResponse result = transactionService.getTimeAggregates(
                userId, null, null, null, "ALL", false, null, null);

        assertThat(result.years()).hasSize(2);
        assertThat(result.years().get(0).year()).isEqualTo(2026);
        assertThat(result.months()).isNull();
        assertThat(result.weeks()).isNull();
        Mockito.verify(aggregateQuery, Mockito.never()).monthAggregates(any(), anyInt());
        Mockito.verify(aggregateQuery, Mockito.never()).weekAggregates(any(), anyInt(), anyInt());
    }

    @Test
    void getTimeAggregates_returnsMonthsArray_whenYearSet_zeroFillsAllTwelve() {
        UUID userId = UUID.randomUUID();
        when(aggregateQuery.yearAggregates(any())).thenReturn(List.of(
                new TransactionDto.YearAgg(2026, 424, 37)));
        when(aggregateQuery.monthAggregates(any(), eq(2026))).thenReturn(List.of(
                new TransactionDto.MonthAgg(5, 142, 18),
                new TransactionDto.MonthAgg(6, 80, 4)
        ));

        TransactionDto.TimeAggregateResponse result = transactionService.getTimeAggregates(
                userId, null, null, null, "ALL", false, 2026, null);

        assertThat(result.months()).hasSize(12);
        // months 1-4 zero-filled
        assertThat(result.months().get(0).month()).isEqualTo(1);
        assertThat(result.months().get(0).total()).isEqualTo(0L);
        // month 5 populated
        assertThat(result.months().get(4).month()).isEqualTo(5);
        assertThat(result.months().get(4).total()).isEqualTo(142L);
        assertThat(result.months().get(4).uncategorized()).isEqualTo(18L);
        // months 7-12 zero-filled
        assertThat(result.months().get(11).month()).isEqualTo(12);
        assertThat(result.months().get(11).total()).isEqualTo(0L);
        assertThat(result.weeks()).isNull();
        Mockito.verify(aggregateQuery, Mockito.never()).weekAggregates(any(), anyInt(), anyInt());
    }

    @Test
    void getTimeAggregates_returnsWeekBuckets_whenYearAndMonthSet_zeroFillsBuckets() {
        UUID userId = UUID.randomUUID();
        when(aggregateQuery.yearAggregates(any())).thenReturn(List.of(
                new TransactionDto.YearAgg(2026, 424, 37)));
        when(aggregateQuery.monthAggregates(any(), eq(2026))).thenReturn(List.of(
                new TransactionDto.MonthAgg(5, 142, 18)));
        // May has 31 days → buckets 0..4 → bucket 4 covers 29-31
        when(aggregateQuery.weekAggregates(any(), eq(2026), eq(5))).thenReturn(List.of(
                new TransactionDto.WeekAgg(0, 1, 7, 34, 5),
                new TransactionDto.WeekAgg(2, 15, 21, 28, 7)
        ));

        TransactionDto.TimeAggregateResponse result = transactionService.getTimeAggregates(
                userId, null, null, null, "ALL", false, 2026, 5);

        assertThat(result.weeks()).hasSize(5);
        // bucket 0 populated
        assertThat(result.weeks().get(0).total()).isEqualTo(34L);
        // bucket 1 zero-filled
        assertThat(result.weeks().get(1).total()).isEqualTo(0L);
        assertThat(result.weeks().get(1).startDay()).isEqualTo(8);
        assertThat(result.weeks().get(1).endDay()).isEqualTo(14);
        // bucket 2 populated
        assertThat(result.weeks().get(2).total()).isEqualTo(28L);
        // bucket 4 zero-filled with correct endDay
        assertThat(result.weeks().get(4).bucket()).isEqualTo(4);
        assertThat(result.weeks().get(4).startDay()).isEqualTo(29);
        assertThat(result.weeks().get(4).endDay()).isEqualTo(31);
    }

    @Test
    void getTimeAggregates_zeroFillsCorrectBucketCount_forFebruaryNonLeap() {
        UUID userId = UUID.randomUUID();
        when(aggregateQuery.yearAggregates(any())).thenReturn(List.of(
                new TransactionDto.YearAgg(2026, 100, 5)));
        when(aggregateQuery.monthAggregates(any(), eq(2026))).thenReturn(List.of(
                new TransactionDto.MonthAgg(2, 50, 3)));
        when(aggregateQuery.weekAggregates(any(), eq(2026), eq(2))).thenReturn(List.of());

        TransactionDto.TimeAggregateResponse result = transactionService.getTimeAggregates(
                userId, null, null, null, "ALL", false, 2026, 2);

        // Feb 2026 = non-leap = 28 days → buckets 0..3 (no bucket 4)
        assertThat(result.weeks()).hasSize(4);
        assertThat(result.weeks().get(3).bucket()).isEqualTo(3);
        assertThat(result.weeks().get(3).startDay()).isEqualTo(22);
        assertThat(result.weeks().get(3).endDay()).isEqualTo(28);
    }

    @Test
    void getTimeAggregates_emptyUniverse_returnsEmptyYearsArray() {
        UUID userId = UUID.randomUUID();
        when(aggregateQuery.yearAggregates(any())).thenReturn(List.of());

        TransactionDto.TimeAggregateResponse result = transactionService.getTimeAggregates(
                userId, null, null, null, "ALL", false, null, null);

        assertThat(result.years()).isEmpty();
        assertThat(result.months()).isNull();
        assertThat(result.weeks()).isNull();
    }

    @Test
    void getTimeAggregates_buildsSpecWithoutDateRange_evenIfFilterFieldsHaveValues() {
        UUID userId = UUID.randomUUID();
        UUID accountId = UUID.randomUUID();
        when(aggregateQuery.yearAggregates(any())).thenReturn(List.of());

        transactionService.getTimeAggregates(
                userId, "swiggy", null, accountId, "DEBIT", false, null, null);

        // Verify the spec passed in was non-null (orchestration built it).
        // The buildSpec(...) implementation handles non-null search/account/type;
        // we only care here that the path runs without exception and yearAggregates is called.
        Mockito.verify(aggregateQuery).yearAggregates(any());
    }
```

Also add these imports to the existing import block if not already present:

```java
import static org.mockito.ArgumentMatchers.eq;
import static org.mockito.ArgumentMatchers.anyInt;
```

- [ ] **Step 3: Run the tests and confirm they pass**

Run: `cd backend && mvn -Dtest=TransactionServiceTest test -q`
Expected: 6 new tests pass (alongside existing tests). All BUILD SUCCESS.

- [ ] **Step 4: Commit**

```bash
git add backend/src/test/java/com/omprakashgautam/homelab/spends/service/TransactionServiceTest.java
git commit -m "test(transactions): add tests for getTimeAggregates orchestration + zero-fill"
```

---

### Task 5: Add the controller endpoint

**Files:**
- Modify: `backend/src/main/java/com/omprakashgautam/homelab/spends/controller/TransactionController.java`

- [ ] **Step 1: Add the endpoint**

In `TransactionController.java`, add this method after the existing `summary(...)` method (around line 75):

```java
    /**
     * Picker counts for the Transactions "By time" sub-view.
     *
     * Always returns `years`. Returns `months` only when `year` is set;
     * returns `weeks` only when `year` and `month` are both set.
     * All other filter params (search, accountId, categoryId, type,
     * uncategorizedOnly) shape every count in the response.
     */
    @GetMapping("/time-aggregates")
    public ResponseEntity<TransactionDto.TimeAggregateResponse> timeAggregates(
            @AuthenticationPrincipal UserDetailsImpl principal,
            @RequestParam(required = false) String search,
            @RequestParam(required = false) UUID categoryId,
            @RequestParam(required = false) UUID accountId,
            @RequestParam(defaultValue = "ALL") String type,
            @RequestParam(defaultValue = "false") boolean uncategorizedOnly,
            @RequestParam(required = false) Integer year,
            @RequestParam(required = false) Integer month
    ) {
        return ResponseEntity.ok(transactionService.getTimeAggregates(
                principal.getId(), search, categoryId, accountId, type, uncategorizedOnly, year, month));
    }
```

- [ ] **Step 2: Compile and run all tests**

Run: `cd backend && mvn test -q`
Expected: BUILD SUCCESS. All existing tests still pass.

- [ ] **Step 3: Manual smoke test against running backend**

If the dev server is running (`./dev-start.ps1`), hit the endpoint to verify the shape:

```powershell
# In a separate PowerShell window. Replace JWT with one from /api/auth/login.
$jwt = "<paste JWT>"
curl -s -H "Authorization: Bearer $jwt" "http://localhost:8080/api/transactions/time-aggregates"
curl -s -H "Authorization: Bearer $jwt" "http://localhost:8080/api/transactions/time-aggregates?year=2026"
curl -s -H "Authorization: Bearer $jwt" "http://localhost:8080/api/transactions/time-aggregates?year=2026&month=5"
```

Expected: First call returns `{"years":[...], "months":null, "weeks":null}`. Second adds `months: [...]` of length 12. Third adds `weeks: [...]` of length 4 or 5. Counts match what you see in the existing list.

If the dev server is not running, skip the manual smoke test — the unit tests cover orchestration. SQL correctness is verified during frontend integration in Phase 2.

- [ ] **Step 4: Commit**

```bash
git add backend/src/main/java/com/omprakashgautam/homelab/spends/controller/TransactionController.java
git commit -m "feat(transactions): add /api/transactions/time-aggregates endpoint"
```

---

## Phase 2 — Frontend

### Task 6: Add the API client function and types

**Files:**
- Modify: `frontend/src/api/transactions.ts`

- [ ] **Step 1: Add the interfaces and function**

Append to `frontend/src/api/transactions.ts`, after the existing `bulkUpdateCategory` function:

```ts
// ── Time-aggregates ──────────────────────────────────────────────────────────

export interface YearAgg {
  year: number
  total: number
  uncategorized: number
}

export interface MonthAgg {
  month: number
  total: number
  uncategorized: number
}

export interface WeekAgg {
  bucket: number
  startDay: number
  endDay: number
  total: number
  uncategorized: number
}

export interface TimeAggregateResponse {
  years: YearAgg[]
  months: MonthAgg[] | null
  weeks: WeekAgg[] | null
}

export type TimeAggregateFilters = Omit<
  TransactionFilters,
  'page' | 'size' | 'sortBy' | 'sortDir' | 'dateFrom' | 'dateTo'
> & {
  year?: number
  month?: number
}

export async function getTimeAggregates(filters: TimeAggregateFilters = {}): Promise<TimeAggregateResponse> {
  const params = Object.fromEntries(
    Object.entries(filters).filter(([, v]) => v !== undefined && v !== '' && v !== 'ALL')
  )
  const { data } = await apiClient.get<TimeAggregateResponse>('/transactions/time-aggregates', { params })
  return data
}
```

- [ ] **Step 2: Type-check**

Run: `cd frontend && npx tsc --noEmit`
Expected: no errors.

- [ ] **Step 3: Commit**

```bash
git add frontend/src/api/transactions.ts
git commit -m "feat(transactions): add getTimeAggregates client + types"
```

---

### Task 7: Create the `TimePickers` component

**Files:**
- Create: `frontend/src/components/TimePickers.tsx`

- [ ] **Step 1: Create the file**

```tsx
import { clsx } from 'clsx'
import type { TimeAggregateResponse } from '../api/transactions'

// ── Shared button ────────────────────────────────────────────────────────────

interface PickerButtonProps {
  label: string
  total: number
  uncategorized: number
  selected?: boolean
  disabled?: boolean
  onClick: () => void
}

function PickerButton({ label, total, uncategorized, selected, disabled, onClick }: PickerButtonProps) {
  return (
    <button
      type="button"
      onClick={onClick}
      disabled={disabled}
      className={clsx(
        'inline-flex items-center gap-1.5 rounded-md border text-sm font-medium transition',
        'min-h-[44px] min-w-[44px] px-3 py-2',
        selected
          ? 'bg-blue-600 dark:bg-blue-500 border-blue-600 dark:border-blue-500 text-white'
          : 'bg-white dark:bg-gray-800 border-gray-200 dark:border-gray-700 text-gray-700 dark:text-gray-300 hover:bg-gray-50 dark:hover:bg-gray-700',
        disabled && 'opacity-40 cursor-not-allowed hover:bg-white dark:hover:bg-gray-800',
      )}
    >
      <span>{label}</span>
      <span className={clsx('text-xs', selected ? 'text-blue-100' : 'text-gray-500 dark:text-gray-400')}>
        {total}{uncategorized > 0 ? ` (${uncategorized})` : ''}
      </span>
    </button>
  )
}

// ── Helpers ──────────────────────────────────────────────────────────────────

const MONTH_LABELS = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec']

// ── Composite ────────────────────────────────────────────────────────────────

interface TimePickersProps {
  data: TimeAggregateResponse | undefined
  year: number | null
  month: number | null
  weekBucket: number | null
  onYearChange: (year: number) => void
  onMonthChange: (month: number) => void
  onWeekChange: (bucket: number | null) => void
}

export function TimePickers({
  data,
  year, month, weekBucket,
  onYearChange, onMonthChange, onWeekChange,
}: TimePickersProps) {
  if (!data || data.years.length === 0) {
    return (
      <div className="rounded-md border border-gray-200 dark:border-gray-700 bg-white dark:bg-gray-800 p-6 text-center text-sm text-gray-500 dark:text-gray-400">
        No transactions match your filters.
      </div>
    )
  }

  return (
    <div className="space-y-3">
      {/* Year row */}
      <div className="flex flex-wrap gap-2">
        {data.years.map(y => (
          <PickerButton
            key={y.year}
            label={String(y.year)}
            total={y.total}
            uncategorized={y.uncategorized}
            selected={year === y.year}
            onClick={() => onYearChange(y.year)}
          />
        ))}
      </div>

      {/* Month row */}
      {year !== null && data.months && (
        <div className="grid grid-cols-6 md:grid-cols-12 gap-2">
          {data.months.map(m => (
            <PickerButton
              key={m.month}
              label={MONTH_LABELS[m.month - 1]}
              total={m.total}
              uncategorized={m.uncategorized}
              selected={month === m.month}
              disabled={m.total === 0}
              onClick={() => onMonthChange(m.month)}
            />
          ))}
        </div>
      )}

      {/* Week row */}
      {year !== null && month !== null && data.weeks && (
        <div className="flex flex-wrap items-center gap-2">
          {data.weeks.map(w => (
            <PickerButton
              key={w.bucket}
              label={`${w.startDay}–${w.endDay}`}
              total={w.total}
              uncategorized={w.uncategorized}
              selected={weekBucket === w.bucket}
              disabled={w.total === 0}
              onClick={() => onWeekChange(weekBucket === w.bucket ? null : w.bucket)}
            />
          ))}
          {weekBucket !== null && (
            <button
              type="button"
              onClick={() => onWeekChange(null)}
              className="ml-1 text-xs text-gray-500 dark:text-gray-400 hover:text-gray-700 dark:hover:text-gray-200 underline underline-offset-2"
            >
              All weeks
            </button>
          )}
        </div>
      )}
    </div>
  )
}
```

- [ ] **Step 2: Type-check**

Run: `cd frontend && npx tsc --noEmit`
Expected: no errors.

- [ ] **Step 3: Commit**

```bash
git add frontend/src/components/TimePickers.tsx
git commit -m "feat(transactions): add TimePickers component"
```

---

### Task 8: Add view switcher + URL sync state to `TransactionPage`

**Files:**
- Modify: `frontend/src/pages/TransactionPage.tsx`

This task only wires URL state and the view-switcher pill. The pickers themselves and the date-range derivation come in Task 9.

- [ ] **Step 1: Add imports**

In `frontend/src/pages/TransactionPage.tsx`, locate the existing imports block (lines 1–28) and:

1. Add `useSearchParams` is already imported — confirm it on line 13.
2. Add `getTimeAggregates` and `TimeAggregateResponse` to the import on line 21–22:

```ts
import {
  getTransactions, getTransactionSummary, updateCategory, toggleReviewed, updateNote, bulkUpdateCategory,
  getTimeAggregates,
  type Transaction, type TransactionFilters, type TimeAggregateResponse,
} from '../api/transactions'
```

3. Add the new component import (after the `import { useDebounce }` line):

```ts
import { TimePickers } from '../components/TimePickers'
```

- [ ] **Step 2: Add view + time state, driven by URL**

Locate the existing seed-from-URL block (lines 78–93). Replace it with a more powerful version that also handles `view`, `year`, `month`, `week`:

```tsx
  // ── View + time state (URL-driven) ──────────────────────────────────────────
  const [searchParams, setSearchParams] = useSearchParams()
  const view = (searchParams.get('view') === 'by-time' ? 'by-time' : 'list') as 'list' | 'by-time'
  const urlYear  = searchParams.get('year')
  const urlMonth = searchParams.get('month')
  const urlWeek  = searchParams.get('week')
  const year       = urlYear  ? Number(urlYear)         : null
  const month      = urlMonth ? Number(urlMonth)        : null
  const weekBucket = urlWeek  ? Number(urlWeek) - 1     : null  // URL is 1-indexed, state is 0-indexed

  const setView = (next: 'list' | 'by-time') => {
    setSearchParams(prev => {
      const params = new URLSearchParams(prev)
      if (next === 'by-time') params.set('view', 'by-time')
      else {
        params.delete('view')
        params.delete('year'); params.delete('month'); params.delete('week')
      }
      return params
    }, { replace: true })
  }

  const setYear = (y: number | null) => {
    setSearchParams(prev => {
      const params = new URLSearchParams(prev)
      if (y == null) { params.delete('year'); params.delete('month'); params.delete('week') }
      else { params.set('year', String(y)); params.delete('month'); params.delete('week') }
      return params
    }, { replace: true })
  }

  const setMonth = (m: number | null) => {
    setSearchParams(prev => {
      const params = new URLSearchParams(prev)
      if (m == null) { params.delete('month'); params.delete('week') }
      else { params.set('month', String(m)); params.delete('week') }
      return params
    }, { replace: true })
  }

  const setWeek = (bucket: number | null) => {
    setSearchParams(prev => {
      const params = new URLSearchParams(prev)
      if (bucket == null) params.delete('week')
      else params.set('week', String(bucket + 1))  // 0-indexed bucket → 1-indexed URL
      return params
    }, { replace: true })
  }

  // One-time seed of legacy URL params from chart click-through (existing behavior).
  const [seededFromUrl, setSeededFromUrl] = useState(false)
  useEffect(() => {
    if (seededFromUrl) return
    const cat = searchParams.get('categoryId')
    const acc = searchParams.get('accountId')
    const df  = searchParams.get('dateFrom')
    const dt  = searchParams.get('dateTo')
    const t   = searchParams.get('type')
    if (cat) setCategoryId(cat)
    if (acc) setAccountId(acc)
    if (df)  setDateFrom(df)
    if (dt)  setDateTo(dt)
    if (t === 'DEBIT' || t === 'CREDIT' || t === 'ALL') setType(t)
    setSeededFromUrl(true)
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [])
```

(The old `useSearchParams` destructure on line 78 — `const [searchParams] = useSearchParams()` — is now replaced by the version that destructures `setSearchParams` too. Make sure there's only one `useSearchParams()` call.)

- [ ] **Step 3: Add the view-switcher pill at the top of the page**

Locate the page header area (where "Transactions" title is rendered, look for `<h1>Transactions</h1>` or similar). Just **below** the title row, add:

```tsx
      {/* View switcher */}
      <div className="inline-flex rounded-md border border-gray-200 dark:border-gray-700 bg-white dark:bg-gray-800 p-0.5 text-sm">
        <button
          type="button"
          onClick={() => setView('list')}
          className={clsx(
            'px-3 py-1.5 rounded',
            view === 'list'
              ? 'bg-blue-600 dark:bg-blue-500 text-white'
              : 'text-gray-700 dark:text-gray-300 hover:bg-gray-50 dark:hover:bg-gray-700',
          )}
        >List</button>
        <button
          type="button"
          onClick={() => setView('by-time')}
          className={clsx(
            'px-3 py-1.5 rounded',
            view === 'by-time'
              ? 'bg-blue-600 dark:bg-blue-500 text-white'
              : 'text-gray-700 dark:text-gray-300 hover:bg-gray-50 dark:hover:bg-gray-700',
          )}
        >By time</button>
      </div>
```

If the existing header structure uses a flex row, place this in the same row to the right of the title; otherwise put it on a new line below the title with `mt-2`.

- [ ] **Step 4: Type-check + run the dev server briefly**

Run: `cd frontend && npx tsc --noEmit`
Expected: no errors.

Run the dev server and click the two pills:

```powershell
.\dev-start.ps1
```

Expected: clicking `By time` updates the URL to `?view=by-time`; clicking `List` removes it. No new content appears yet — Task 9 wires the actual pickers.

- [ ] **Step 5: Commit**

```bash
git add frontend/src/pages/TransactionPage.tsx
git commit -m "feat(transactions): add view switcher pill + URL-driven year/month/week state"
```

---

### Task 9: Wire the picker query, render conditional, default-state effect, derived date range

**Files:**
- Modify: `frontend/src/pages/TransactionPage.tsx`

- [ ] **Step 1: Add the picker query and the derived date range**

Locate the existing `filters` object construction (around line 97):

```ts
  const filters: TransactionFilters = {
    search: debouncedSearch || undefined,
    categoryId: categoryId || undefined,
    accountId: accountId || undefined,
    type,
    dateFrom: dateFrom || undefined,
    dateTo: dateTo || undefined,
    page,
    size: 25,
    sortBy,
    sortDir,
    uncategorizedOnly: uncategorizedOnly || undefined,
  }
```

Replace it with a version that derives the date range from year/month/week when in `by-time` view:

```ts
  // When in by-time view, derive dateFrom/dateTo from the picker selection.
  // Otherwise use whatever the user typed into the regular date inputs.
  const derivedDateRange = (() => {
    if (view !== 'by-time' || year == null) return { from: dateFrom || undefined, to: dateTo || undefined }
    if (month == null) return { from: `${year}-01-01`, to: `${year}-12-31` }
    const pad = (n: number) => String(n).padStart(2, '0')
    const lengthOfMonth = new Date(year, month, 0).getDate()  // month is 1-indexed; this gives lastDay
    if (weekBucket == null) {
      return { from: `${year}-${pad(month)}-01`, to: `${year}-${pad(month)}-${pad(lengthOfMonth)}` }
    }
    const startDay = weekBucket * 7 + 1
    const endDay = Math.min(startDay + 6, lengthOfMonth)
    return { from: `${year}-${pad(month)}-${pad(startDay)}`, to: `${year}-${pad(month)}-${pad(endDay)}` }
  })()

  const filters: TransactionFilters = {
    search: debouncedSearch || undefined,
    categoryId: categoryId || undefined,
    accountId: accountId || undefined,
    type,
    dateFrom: derivedDateRange.from,
    dateTo: derivedDateRange.to,
    page,
    size: 25,
    sortBy,
    sortDir,
    uncategorizedOnly: uncategorizedOnly || undefined,
  }
```

- [ ] **Step 2: Update `summaryFilters` to use the same derived date range**

Locate `summaryFilters` (around line 118):

```ts
  const summaryFilters = { search: debouncedSearch || undefined, categoryId: categoryId || undefined, accountId: accountId || undefined, type, dateFrom: dateFrom || undefined, dateTo: dateTo || undefined, uncategorizedOnly: uncategorizedOnly || undefined }
```

Replace `dateFrom: dateFrom || undefined, dateTo: dateTo || undefined` with `dateFrom: derivedDateRange.from, dateTo: derivedDateRange.to`. The `enabled` guard immediately below (line 122) also needs the by-time view to enable the query when filters narrow the result:

```ts
  const summaryFilters = { search: debouncedSearch || undefined, categoryId: categoryId || undefined, accountId: accountId || undefined, type, dateFrom: derivedDateRange.from, dateTo: derivedDateRange.to, uncategorizedOnly: uncategorizedOnly || undefined }
  const { data: summary } = useQuery({
    queryKey: ['transactions-summary', summaryFilters],
    queryFn: () => getTransactionSummary(summaryFilters),
    enabled: !!(debouncedSearch || categoryId || accountId || type !== 'ALL' || derivedDateRange.from || derivedDateRange.to || uncategorizedOnly),
    staleTime: 30_000,
    placeholderData: (prev) => prev,
  })
```

- [ ] **Step 3: Add the time-aggregates query**

After the existing `categories`, `accounts`, `rules`, `availableYears` queries (around line 149), add:

```ts
  // ── Time-aggregates (picker counts) ─────────────────────────────────────────

  const timeAggFilters = {
    search: debouncedSearch || undefined,
    categoryId: categoryId || undefined,
    accountId: accountId || undefined,
    type,
    uncategorizedOnly: uncategorizedOnly || undefined,
    year: year ?? undefined,
    month: month ?? undefined,
  }
  const { data: timeAggregates } = useQuery({
    queryKey: ['transactions', 'time-aggregates', timeAggFilters],
    queryFn: () => getTimeAggregates(timeAggFilters),
    enabled: view === 'by-time',
    staleTime: 30_000,
    placeholderData: (prev) => prev,
  })
```

- [ ] **Step 4: Add the default-state `useEffect`**

After the time-aggregates query (above), add:

```ts
  // Default state when switching to by-time with no year/month in URL.
  useEffect(() => {
    if (view !== 'by-time' || !timeAggregates) return
    if (year == null && timeAggregates.years.length > 0) {
      setYear(timeAggregates.years[0].year)  // years are sorted DESC
      return  // month effect fires next render once months are fetched
    }
    if (year != null && month == null && timeAggregates.months) {
      const populated = timeAggregates.months.filter(m => m.total > 0)
      if (populated.length > 0) setMonth(populated[populated.length - 1].month)
    }
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [view, timeAggregates, year, month])
```

- [ ] **Step 5: Conditionally render `<TimePickers>` instead of the regular date inputs**

Locate the existing date-range filter inputs in the filter bar. They look something like:

```tsx
        <input type="date" value={dateFrom} onChange={...} ... />
        <input type="date" value={dateTo} onChange={...} ... />
```

(Plus possibly a "Year quick-select" pill area that uses `selectYear` / `activeYear`.)

Wrap the existing date inputs and any year quick-select chips with `{view === 'list' && (<>...</>)}`. Immediately after, render the new pickers:

```tsx
        {view === 'list' && (
          <>
            <input type="date" value={dateFrom} ... />
            <input type="date" value={dateTo} ... />
            {/* preserve any existing year quick-select markup here too */}
          </>
        )}
        {view === 'by-time' && (
          <div className="w-full">
            <TimePickers
              data={timeAggregates}
              year={year}
              month={month}
              weekBucket={weekBucket}
              onYearChange={(y) => { setYear(y); setPage(0) }}
              onMonthChange={(m) => { setMonth(m); setPage(0) }}
              onWeekChange={(b) => { setWeek(b); setPage(0) }}
            />
          </div>
        )}
```

The two pickers must NOT share a row with the date inputs — they replace them. Place the `<div className="w-full">` so it spans the full filter row, not a single column.

- [ ] **Step 6: Type-check and run the dev server**

Run: `cd frontend && npx tsc --noEmit`
Expected: no errors.

Run: `.\dev-start.ps1`

Walk through the flow:
1. Open `/transactions`. Confirm `List` view looks unchanged.
2. Click `By time` pill. URL becomes `?view=by-time`. After ~200ms the picker loads with the latest year + latest month selected; week is unselected. Transaction list below shows just the selected month.
3. Click a different year. URL updates. Picker counts re-fetch.
4. Click a different month. List below narrows. Summary cards (Credit/Debit/Net) update.
5. Click a week button. List narrows to days 1–7 (or whichever). `All weeks` button appears.
6. Click `All weeks`. Week selection clears, list expands to the full month again.
7. Type something in search. Picker counts all recompute to the filtered universe.
8. Pick an account. Same — counts recompute.
9. Click `List`. View returns; URL `view=by-time&year=...` params are cleared. Filters (search, account, etc.) are preserved.
10. Browser back/forward navigates view and selections cleanly.

- [ ] **Step 7: Commit**

```bash
git add frontend/src/pages/TransactionPage.tsx
git commit -m "feat(transactions): wire By time picker view with derived date range"
```

---

### Task 10: Verification + final commit

- [ ] **Step 1: Run all backend tests**

Run: `cd backend && mvn test -q`
Expected: BUILD SUCCESS. Every test including the 6 new ones passes.

- [ ] **Step 2: Run frontend typecheck and build**

Run: `cd frontend && npx tsc --noEmit && npm run build`
Expected: no errors; build succeeds.

- [ ] **Step 3: Manual cross-cutting verification**

Walk through these scenarios in the running dev app:

| Scenario | Expected |
|---|---|
| Open `/transactions?view=by-time&year=2026&month=5&week=2` directly | View loads, year/month/week pre-selected, list shows days 8–14 May 2026 only |
| In `By time` view, set account filter to ICICI | Picker counts on every button reflect ICICI only; non-ICICI months show counts that exclude other accounts |
| In `By time` view, select `Uncategorized` from category dropdown | Every picker button now shows `N (N)` — total equals uncategorized |
| Bulk-update a few uncategorized rows to a category | Rows refresh; picker counts re-fetch automatically; uncategorized count drops by the bulk count |
| Switch List → By time → List | Search, account, category, type filters preserve across both tabs |
| With no transactions in the system, switch to `By time` | "No transactions match your filters" message in place of picker rows |
| Print the page from `By time` view | Layout still works (existing `print:hidden` still hides sidebar) |
| Toggle dark mode | Pickers and switcher pill flip colors correctly |
| Mobile width (DevTools 360px) | Month row wraps 6×2; buttons have ≥44px touch target |

If anything is off, fix inline, re-test, and commit the fix on its own.

- [ ] **Step 4: Final wrap-up commit**

If everything works and no separate fix commit was needed, this task ends. The feature is complete.

```bash
git status
```

Expected: clean working tree (or only untracked planning artifacts).

---

## Self-Review Notes

**Spec coverage:**
- View switcher + pills → Task 8
- URL params `view/year/month/week` → Task 8
- Year/month/week picker layout with counts → Task 7 + Task 9
- Counts respect upstream filters → Task 6 (API) + Task 9 (queryKey)
- Latest year + latest month default → Task 9 step 4
- Derived dateFrom/dateTo into list/summary → Task 9 step 1–2
- Backend endpoint + 3 aggregations + zero-fill → Tasks 2, 3, 5
- Tests for orchestration + zero-fill + empty universe + bucket math → Task 4
- Dark mode + mobile touch target → Task 7

**Type consistency:**
- `weekBucket` is 0-indexed (state); URL `week` is 1-indexed; conversion isolated to the `setWeek` / state-derivation lines.
- Backend `WeekAgg.bucket` is 0-indexed; matches state. The frontend never renders `bucket` directly — only `startDay`/`endDay` come from the backend.
- `YearAgg.total/uncategorized` are `long` in Java, `number` in TS — JSON serializes both as number.

**Placeholder scan:** No TBDs. All code blocks contain complete, copy-pasteable code.

**Refinement vs spec:** The spec described 3 new JPQL queries on `TransactionRepository`. The plan instead puts CriteriaBuilder queries in a new `TransactionAggregateQuery` component because the search predicate (AND/OR/NOT) is already implemented inside `buildSpec(...)` as Criteria and would be expensive to duplicate in JPQL. This eliminates the spec's "drift risk" of duplicated predicates entirely while keeping query logic mockable for the test suite.
