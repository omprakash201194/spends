# Uncategorized Transaction Filter Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a filter on `TransactionPage` that shows only transactions whose `category` is `null` (uncategorized).

**Architecture:** Single new boolean (`uncategorizedOnly`) threaded through the existing filter pipeline. UI integrates as a sentinel option (`__UNCAT__`) in the existing "All categories" dropdown — mutually exclusive with `categoryId` by construction. Backend adds an `IS NULL` predicate branch in `TransactionService.buildSpec`. CSV export honors the same filter.

**Tech Stack:** Spring Boot 3 / Java 21 / JPA Specifications (backend); React 18 + TypeScript + TanStack Query (frontend).

**Spec:** `docs/superpowers/specs/2026-05-03-uncategorized-transaction-filter-design.md`

---

## File Structure

**Backend (Spring Boot):**
- Modify: `backend/src/main/java/com/omprakashgautam/homelab/spends/service/TransactionService.java`
  — adds `uncategorizedOnly` param to `list`, `listAll`, `getSummary`, `buildSpec`; new branch in spec
- Modify: `backend/src/main/java/com/omprakashgautam/homelab/spends/controller/TransactionController.java`
  — adds `@RequestParam Boolean uncategorizedOnly` to `list` and `summary` endpoints
- Modify: `backend/src/main/java/com/omprakashgautam/homelab/spends/service/ExportService.java`
  — threads new param through to `transactionService.listAll`
- Modify: `backend/src/main/java/com/omprakashgautam/homelab/spends/controller/ExportController.java`
  — adds `@RequestParam Boolean uncategorizedOnly` to export endpoint
- Modify: `backend/src/test/java/com/omprakashgautam/homelab/spends/service/TransactionServiceTest.java`
  — fix existing `list_withCategoryFilter_expandsToIncludeDescendants` for new signature; add 3 new tests
- Modify: `backend/src/test/java/com/omprakashgautam/homelab/spends/service/ExportServiceTest.java`
  — fix existing 4 `transactionService.listAll` mocks for new signature

**Frontend (React):**
- Modify: `frontend/src/api/transactions.ts`
  — add `uncategorizedOnly?: boolean` to `TransactionFilters` interface
- Modify: `frontend/src/api/export.ts`
  — add `uncategorizedOnly?: boolean` to `TransactionExportParams`; emit query param
- Modify: `frontend/src/pages/TransactionPage.tsx`
  — add `uncategorizedOnly` state; add `__UNCAT__` option + separator in `<select>`; derived value/onChange logic; filter chip; reset/`hasFilters` updates

**No DB migration. No new dependencies. No env vars.**

---

## Task 1: Backend — TransactionService gains uncategorizedOnly parameter (TDD)

**Files:**
- Modify: `backend/src/main/java/com/omprakashgautam/homelab/spends/service/TransactionService.java`
- Modify: `backend/src/test/java/com/omprakashgautam/homelab/spends/service/TransactionServiceTest.java`

The existing `list_withCategoryFilter_expandsToIncludeDescendants` test calls `transactionService.list(userId, null, foodId, null, null, null, null, 0, 25, null, null)` — that signature will change. We update it as part of this task.

- [ ] **Step 1: Add three failing tests for the new behavior**

Append to `backend/src/test/java/com/omprakashgautam/homelab/spends/service/TransactionServiceTest.java` (immediately before the closing `}` of the class):

```java
    @Test
    void list_uncategorizedOnly_skipsCategoryExpansion() {
        UUID userId = UUID.randomUUID();
        when(transactionRepository.findAll(any(org.springframework.data.jpa.domain.Specification.class),
                any(org.springframework.data.domain.Pageable.class)))
                .thenReturn(org.springframework.data.domain.Page.empty());

        // uncategorizedOnly=true with no categoryId — must NOT touch userRepository or categoryRepository
        transactionService.list(userId, null, null, null, null, null, null, 0, 25, null, null, true);

        verify(transactionRepository).findAll(
                any(org.springframework.data.jpa.domain.Specification.class),
                any(org.springframework.data.domain.Pageable.class));
        org.mockito.Mockito.verifyNoInteractions(userRepository);
        org.mockito.Mockito.verifyNoInteractions(categoryRepository);
    }

    @Test
    void list_uncategorizedOnlyWithCategoryId_uncategorizedWinsAndCategoryIsIgnored() {
        UUID userId = UUID.randomUUID();
        UUID someCategoryId = UUID.randomUUID();

        when(transactionRepository.findAll(any(org.springframework.data.jpa.domain.Specification.class),
                any(org.springframework.data.domain.Pageable.class)))
                .thenReturn(org.springframework.data.domain.Page.empty());

        // Both params sent — uncategorizedOnly must win, so no category lookup happens
        transactionService.list(userId, null, someCategoryId, null, null, null, null, 0, 25, null, null, true);

        verify(transactionRepository).findAll(
                any(org.springframework.data.jpa.domain.Specification.class),
                any(org.springframework.data.domain.Pageable.class));
        org.mockito.Mockito.verifyNoInteractions(userRepository);
        org.mockito.Mockito.verifyNoInteractions(categoryRepository);
    }

    @Test
    void getSummary_uncategorizedOnly_skipsCategoryExpansion() {
        UUID userId = UUID.randomUUID();

        // We don't stub the EntityManager path here; the test's purpose is to prove that
        // when uncategorizedOnly=true, the service does NOT look up the user/categories.
        // The EntityManager call will throw NPE, which we catch as expected.
        try {
            transactionService.getSummary(userId, null, null, null, null, null, null, true);
        } catch (NullPointerException expected) {
            // EntityManager is not mocked — fine, we only care that user/category lookups didn't happen
        }

        org.mockito.Mockito.verifyNoInteractions(userRepository);
        org.mockito.Mockito.verifyNoInteractions(categoryRepository);
    }
```

Also fix the existing `list_withCategoryFilter_expandsToIncludeDescendants` at line 142 — the signature gains a trailing `false`:

```java
        // Filter by parent "foodId" — should expand to include swiggyId
        transactionService.list(userId, null, foodId, null, null, null, null, 0, 25, null, null, false);
```

- [ ] **Step 2: Run the tests — verify 3 new tests fail with compile error**

Run: `mvn -f backend/pom.xml test -Dtest=TransactionServiceTest`

Expected: compile failure — `list` and `getSummary` don't accept the extra boolean yet.

- [ ] **Step 3: Update TransactionService signatures and spec**

In `backend/src/main/java/com/omprakashgautam/homelab/spends/service/TransactionService.java`:

**3a. Change `list` signature (around line 47–84) to add a final `boolean uncategorizedOnly` param and skip category expansion when true:**

```java
    @Transactional(readOnly = true)
    public TransactionDto.PagedResponse list(
            UUID userId,
            String search,
            UUID categoryId,
            UUID accountId,
            String type,           // DEBIT | CREDIT | ALL
            LocalDate dateFrom,
            LocalDate dateTo,
            int page,
            int size,
            String sortBy,
            String sortDir,
            boolean uncategorizedOnly
    ) {
        Sort sort = buildSort(sortBy, sortDir);
        PageRequest pageable = PageRequest.of(page, size, sort);

        Set<UUID> categoryIds = null;
        if (!uncategorizedOnly && categoryId != null) {
            User user = userRepository.findById(userId)
                    .orElseThrow(() -> new ResponseStatusException(HttpStatus.UNAUTHORIZED, "User not found"));
            categoryIds = expandCategoryIds(categoryId, user.getHousehold().getId());
        }
        Specification<Transaction> spec = buildSpec(userId, search, categoryIds, accountId, type, dateFrom, dateTo, uncategorizedOnly);
        Page<Transaction> result = transactionRepository.findAll(spec, pageable);

        List<TransactionDto.Response> content = result.getContent()
                .stream()
                .map(TransactionDto.Response::from)
                .toList();

        return new TransactionDto.PagedResponse(
                content,
                result.getNumber(),
                result.getSize(),
                result.getTotalElements(),
                result.getTotalPages()
        );
    }
```

**3b. Change `listAll` signature (around line 92–103):**

```java
    @Transactional(readOnly = true)
    public List<Transaction> listAll(UUID userId, String search, UUID categoryId,
                                     UUID accountId, String type,
                                     LocalDate dateFrom, LocalDate dateTo,
                                     boolean uncategorizedOnly) {
        Set<UUID> categoryIds = null;
        if (!uncategorizedOnly && categoryId != null) {
            User user = userRepository.findById(userId)
                    .orElseThrow(() -> new ResponseStatusException(HttpStatus.UNAUTHORIZED, "User not found"));
            categoryIds = expandCategoryIds(categoryId, user.getHousehold().getId());
        }
        Specification<Transaction> spec = buildSpec(userId, search, categoryIds, accountId, type, dateFrom, dateTo, uncategorizedOnly);
        return transactionRepository.findAll(spec, Sort.by("valueDate").descending());
    }
```

**3c. Change `getSummary` signature (around line 105–136):**

```java
    @Transactional(readOnly = true)
    public TransactionDto.SummaryResponse getSummary(
            UUID userId, String search, UUID categoryId,
            UUID accountId, String type, LocalDate dateFrom, LocalDate dateTo,
            boolean uncategorizedOnly
    ) {
        Set<UUID> categoryIds = null;
        if (!uncategorizedOnly && categoryId != null) {
            User user = userRepository.findById(userId)
                    .orElseThrow(() -> new ResponseStatusException(HttpStatus.UNAUTHORIZED, "User not found"));
            categoryIds = expandCategoryIds(categoryId, user.getHousehold().getId());
        }
        Specification<Transaction> spec = buildSpec(userId, search, categoryIds, accountId, type, dateFrom, dateTo, uncategorizedOnly);

        CriteriaBuilder cb = entityManager.getCriteriaBuilder();
        CriteriaQuery<Object[]> q = cb.createQuery(Object[].class);
        Root<Transaction> root = q.from(Transaction.class);

        Predicate predicate = spec.toPredicate(root, q, cb);
        if (predicate != null) q.where(predicate);

        q.multiselect(
                cb.coalesce(cb.sum(root.get("depositAmount")), BigDecimal.ZERO),
                cb.coalesce(cb.sum(root.get("withdrawalAmount")), BigDecimal.ZERO),
                cb.count(root)
        );

        Object[] row = entityManager.createQuery(q).getSingleResult();
        BigDecimal credit = (BigDecimal) row[0];
        BigDecimal debit  = (BigDecimal) row[1];
        long count        = (Long) row[2];
        return new TransactionDto.SummaryResponse(credit, debit, credit.subtract(debit), count);
    }
```

**3d. Change `buildSpec` signature (around line 138–222) to add the new param and the `IS NULL` branch:**

Replace the method declaration:

```java
    private Specification<Transaction> buildSpec(
            UUID userId,
            String search,
            Set<UUID> categoryIds,
            UUID accountId,
            String type,
            LocalDate dateFrom,
            LocalDate dateTo,
            boolean uncategorizedOnly
    ) {
```

Replace the existing category-IN block (currently lines 193–195):

```java
            if (uncategorizedOnly) {
                predicates.add(cb.isNull(root.get("category")));
            } else if (categoryIds != null && !categoryIds.isEmpty()) {
                predicates.add(root.get("category").get("id").in(categoryIds));
            }
```

- [ ] **Step 4: Run the tests — verify all 4 list/summary tests pass**

Run: `mvn -f backend/pom.xml test -Dtest=TransactionServiceTest`

Expected: all tests pass (existing `updateNote_*`, `bulkUpdateCategory_*`, `list_withCategoryFilter_expandsToIncludeDescendants`, plus the 3 new ones).

- [ ] **Step 5: Commit**

```powershell
git -C f:/Development/home-lab/spends add backend/src/main/java/com/omprakashgautam/homelab/spends/service/TransactionService.java backend/src/test/java/com/omprakashgautam/homelab/spends/service/TransactionServiceTest.java
git -C f:/Development/home-lab/spends commit -m "feat(transactions): add uncategorizedOnly filter to TransactionService"
```

---

## Task 2: Backend — Wire uncategorizedOnly through TransactionController

**Files:**
- Modify: `backend/src/main/java/com/omprakashgautam/homelab/spends/controller/TransactionController.java`

- [ ] **Step 1: Update list endpoint (around lines 39–57)**

Add a new `@RequestParam` and pass it through:

```java
    @GetMapping
    public ResponseEntity<TransactionDto.PagedResponse> list(
            @AuthenticationPrincipal UserDetailsImpl principal,
            @RequestParam(required = false) String search,
            @RequestParam(required = false) UUID categoryId,
            @RequestParam(required = false) UUID accountId,
            @RequestParam(defaultValue = "ALL") String type,
            @RequestParam(required = false) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate dateFrom,
            @RequestParam(required = false) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate dateTo,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "25") int size,
            @RequestParam(defaultValue = "valueDate") String sortBy,
            @RequestParam(defaultValue = "desc") String sortDir,
            @RequestParam(defaultValue = "false") boolean uncategorizedOnly
    ) {
        return ResponseEntity.ok(transactionService.list(
                principal.getId(), search, categoryId, accountId,
                type, dateFrom, dateTo, page, size, sortBy, sortDir, uncategorizedOnly
        ));
    }
```

Also update the Javadoc block above (line 27–37) — add one line:

```
 *   uncategorizedOnly – if true, return only transactions where category IS NULL (overrides categoryId)
```

- [ ] **Step 2: Update summary endpoint (around lines 59–72)**

```java
    @GetMapping("/summary")
    public ResponseEntity<TransactionDto.SummaryResponse> summary(
            @AuthenticationPrincipal UserDetailsImpl principal,
            @RequestParam(required = false) String search,
            @RequestParam(required = false) UUID categoryId,
            @RequestParam(required = false) UUID accountId,
            @RequestParam(defaultValue = "ALL") String type,
            @RequestParam(required = false) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate dateFrom,
            @RequestParam(required = false) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate dateTo,
            @RequestParam(defaultValue = "false") boolean uncategorizedOnly
    ) {
        return ResponseEntity.ok(transactionService.getSummary(
                principal.getId(), search, categoryId, accountId, type, dateFrom, dateTo, uncategorizedOnly
        ));
    }
```

- [ ] **Step 3: Compile to confirm wiring**

Run: `mvn -f backend/pom.xml compile`

Expected: BUILD SUCCESS.

- [ ] **Step 4: Commit**

```powershell
git -C f:/Development/home-lab/spends add backend/src/main/java/com/omprakashgautam/homelab/spends/controller/TransactionController.java
git -C f:/Development/home-lab/spends commit -m "feat(transactions): expose uncategorizedOnly query param on list and summary endpoints"
```

---

## Task 3: Backend — Thread uncategorizedOnly through ExportService and ExportController

**Files:**
- Modify: `backend/src/main/java/com/omprakashgautam/homelab/spends/service/ExportService.java`
- Modify: `backend/src/main/java/com/omprakashgautam/homelab/spends/controller/ExportController.java`
- Modify: `backend/src/test/java/com/omprakashgautam/homelab/spends/service/ExportServiceTest.java`

- [ ] **Step 1: Update existing ExportServiceTest mocks for the new listAll signature**

In `backend/src/test/java/com/omprakashgautam/homelab/spends/service/ExportServiceTest.java`:

**1a. Add the missing import** near the other `org.mockito.ArgumentMatchers.*` imports:

```java
import static org.mockito.ArgumentMatchers.anyBoolean;
```

**1b. Replace the 2 `isNull(), isNull()))` mock setups (lines 67 and 80):**

Replace:
```java
        when(transactionService.listAll(any(), isNull(), isNull(), isNull(), isNull(), isNull(), isNull()))
```
With:
```java
        when(transactionService.listAll(any(), isNull(), isNull(), isNull(), isNull(), isNull(), isNull(), anyBoolean()))
```

(The exact same line appears twice — apply to both.)

**1c. Replace the 2 `any(), any())` mock setups (lines 92 and 104):**

Replace:
```java
        when(transactionService.listAll(any(), any(), any(), any(), any(), any(), any()))
```
With:
```java
        when(transactionService.listAll(any(), any(), any(), any(), any(), any(), any(), anyBoolean()))
```

(Same line appears twice.)

**1d. Replace the 4 service-call lines (lines 71, 84, 96, 108) — all identical:**

Replace each occurrence of:
```java
                UUID.randomUUID(), null, null, null, null, null, null);
```
With:
```java
                UUID.randomUUID(), null, null, null, null, null, null, false);
```

- [ ] **Step 2: Run the test — verify it fails with compile error (signature mismatch)**

Run: `mvn -f backend/pom.xml test -Dtest=ExportServiceTest`

Expected: compile failure on `ExportService.exportTransactionsCsv` (it doesn't accept the 8th arg yet).

- [ ] **Step 3: Update ExportService signature**

In `backend/src/main/java/com/omprakashgautam/homelab/spends/service/ExportService.java`, change `exportTransactionsCsv` (around line 22):

```java
    public String exportTransactionsCsv(UUID userId, String search, UUID categoryId,
                                        UUID accountId, String type,
                                        LocalDate dateFrom, LocalDate dateTo,
                                        boolean uncategorizedOnly) {
        List<Transaction> transactions = transactionService.listAll(
                userId, search, categoryId, accountId, type, dateFrom, dateTo, uncategorizedOnly);
```

- [ ] **Step 4: Update ExportController to expose the param**

In `backend/src/main/java/com/omprakashgautam/homelab/spends/controller/ExportController.java`, update `exportTransactions` (around lines 26–45):

```java
    @GetMapping("/transactions")
    public ResponseEntity<byte[]> exportTransactions(
            @AuthenticationPrincipal UserDetailsImpl principal,
            @RequestParam(required = false) String search,
            @RequestParam(required = false) UUID categoryId,
            @RequestParam(required = false) UUID accountId,
            @RequestParam(required = false) String type,
            @RequestParam(required = false) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate dateFrom,
            @RequestParam(required = false) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate dateTo,
            @RequestParam(defaultValue = "false") boolean uncategorizedOnly) {

        String csv = exportService.exportTransactionsCsv(
                principal.getId(), search, categoryId, accountId, type, dateFrom, dateTo, uncategorizedOnly);
        byte[] bytes = csv.getBytes(StandardCharsets.UTF_8);
        String filename = "transactions-" + LocalDate.now() + ".csv";

        return ResponseEntity.ok()
                .header("Content-Disposition", "attachment; filename=\"" + filename + "\"")
                .header("Content-Type", "text/csv; charset=UTF-8")
                .body(bytes);
    }
```

- [ ] **Step 5: Run all backend tests — verify the full suite passes**

Run: `mvn -f backend/pom.xml test`

Expected: BUILD SUCCESS, all tests pass.

- [ ] **Step 6: Commit**

```powershell
git -C f:/Development/home-lab/spends add backend/src/main/java/com/omprakashgautam/homelab/spends/service/ExportService.java backend/src/main/java/com/omprakashgautam/homelab/spends/controller/ExportController.java backend/src/test/java/com/omprakashgautam/homelab/spends/service/ExportServiceTest.java
git -C f:/Development/home-lab/spends commit -m "feat(export): honor uncategorizedOnly filter in CSV export"
```

---

## Task 4: Frontend — Add uncategorizedOnly to API client types

**Files:**
- Modify: `frontend/src/api/transactions.ts`
- Modify: `frontend/src/api/export.ts`

- [ ] **Step 1: Update `TransactionFilters` interface in transactions.ts**

In `frontend/src/api/transactions.ts`, add the new field to the interface (around line 41):

```typescript
export interface TransactionFilters {
  search?: string
  categoryId?: string
  accountId?: string
  type?: 'ALL' | 'DEBIT' | 'CREDIT'
  dateFrom?: string
  dateTo?: string
  page?: number
  size?: number
  sortBy?: string
  sortDir?: 'asc' | 'desc'
  uncategorizedOnly?: boolean
}
```

The existing `getTransactions` filter predicate (`v !== undefined && v !== '' && v !== 'ALL'`) does NOT strip `false`. We rely on the page sending `uncategorizedOnly: uncategorizedOnly || undefined` so that `false` becomes `undefined` and gets stripped. No code change in `getTransactions`/`getTransactionSummary`.

- [ ] **Step 2: Update `TransactionExportParams` and add the query param in export.ts**

In `frontend/src/api/export.ts`:

```typescript
export interface TransactionExportParams {
  search?: string
  categoryId?: string
  accountId?: string
  type?: string
  dateFrom?: string
  dateTo?: string
  uncategorizedOnly?: boolean
}
```

Inside `downloadTransactionsCsv`, add a line after the existing `dateTo` line (after line 26):

```typescript
  if (params.uncategorizedOnly)               url.searchParams.set('uncategorizedOnly', 'true')
```

- [ ] **Step 3: Type-check the frontend**

Run: `npm --prefix f:/Development/home-lab/spends/frontend run build`

Expected: build succeeds (no TypeScript errors from the new field — it's optional).

- [ ] **Step 4: Commit**

```powershell
git -C f:/Development/home-lab/spends add frontend/src/api/transactions.ts frontend/src/api/export.ts
git -C f:/Development/home-lab/spends commit -m "feat(transactions): add uncategorizedOnly to API filter types"
```

---

## Task 5: Frontend — Wire the dropdown, state, and filter chip in TransactionPage

**Files:**
- Modify: `frontend/src/pages/TransactionPage.tsx`

- [ ] **Step 1: Add `uncategorizedOnly` state**

In `frontend/src/pages/TransactionPage.tsx`, just below the existing `categoryId` state (line 61):

```typescript
  const [categoryId, setCategoryId]     = useState('')
  const [uncategorizedOnly, setUncategorizedOnly] = useState(false)
```

- [ ] **Step 2: Pass it through to filters and summary**

Update the `filters` object (around line 76):

```typescript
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

Update `summaryFilters` (around line 96):

```typescript
  const summaryFilters = { search: debouncedSearch || undefined, categoryId: categoryId || undefined, accountId: accountId || undefined, type, dateFrom: dateFrom || undefined, dateTo: dateTo || undefined, uncategorizedOnly: uncategorizedOnly || undefined }
```

Update the `enabled` guard on the summary query (around line 100):

```typescript
    enabled: !!(debouncedSearch || categoryId || accountId || type !== 'ALL' || dateFrom || dateTo || uncategorizedOnly),
```

- [ ] **Step 3: Update the reset/`hasFilters` logic**

Find the reset handler (around line 177) and the `hasFilters` line (around line 181):

```typescript
    setSearch(''); setCategoryId(''); setAccountId(''); setUncategorizedOnly(false)
```

```typescript
  const hasFilters = search || categoryId || accountId || type !== 'ALL' || dateFrom || dateTo || uncategorizedOnly
```

- [ ] **Step 4: Update the dropdown — add `__UNCAT__` option, separator, and derived value/onChange**

Find the category `<select>` (around lines 357–365). Replace it:

```jsx
        <select
          className="..."  // keep existing className
          value={uncategorizedOnly ? '__UNCAT__' : categoryId}
          onChange={(e) => {
            const v = e.target.value
            if (v === '__UNCAT__') {
              setUncategorizedOnly(true); setCategoryId(''); setPage(0)
            } else {
              setUncategorizedOnly(false); setCategoryId(v); setPage(0)
            }
          }}
        >
          <option value="">All categories</option>
          <option value="__UNCAT__">Uncategorized</option>
          <option value="__SEP__" disabled>──────────</option>
          {renderCategoryOptions(buildCategoryTree(categories))}
        </select>
```

(Keep the original `className` value — copy it from the existing select. Do not remove the existing `renderCategoryOptions(...)` call.)

- [ ] **Step 5: Add the filter chip**

Find the existing category chip (around line 445). Add a new chip immediately after it (or before — any placement in the chip row is fine):

```jsx
{uncategorizedOnly && <span className="inline-flex items-center gap-1 text-xs px-2 py-0.5 rounded-full bg-gray-100 dark:bg-gray-700 text-gray-700 dark:text-gray-300">uncategorized<button onClick={() => { setUncategorizedOnly(false); setPage(0) }} className="opacity-60 hover:opacity-100">×</button></span>}
```

- [ ] **Step 6: Update the CSV export call to forward the flag**

Find the `downloadTransactionsCsv(...)` call in `TransactionPage.tsx` (search for `downloadTransactionsCsv`). Add `uncategorizedOnly` to the params object passed in:

```typescript
downloadTransactionsCsv({
  search: debouncedSearch || undefined,
  categoryId: categoryId || undefined,
  accountId: accountId || undefined,
  type: type !== 'ALL' ? type : undefined,
  dateFrom: dateFrom || undefined,
  dateTo: dateTo || undefined,
  uncategorizedOnly: uncategorizedOnly || undefined,
})
```

(Match the existing call structure — only add the new field; don't restructure other fields.)

- [ ] **Step 7: Type-check and build**

Run: `npm --prefix f:/Development/home-lab/spends/frontend run build`

Expected: build succeeds.

- [ ] **Step 8: Commit**

```powershell
git -C f:/Development/home-lab/spends add frontend/src/pages/TransactionPage.tsx
git -C f:/Development/home-lab/spends commit -m "feat(transactions): add Uncategorized option to category filter dropdown"
```

---

## Task 6: Manual smoke test

The project has no frontend test harness. Verify end-to-end through the dev server.

- [ ] **Step 1: Start the dev environment**

Run from `f:/Development/home-lab/spends`:

```powershell
.\dev-start.ps1
```

Wait until the browser opens and you can log in.

- [ ] **Step 2: Verify the dropdown UI**

Navigate to `/transactions`. Open the "All categories" dropdown.

Expected:
- First option: `All categories`
- Second option: `Uncategorized`
- Third option: `──────────` (visually present, not selectable)
- Then the existing category tree

- [ ] **Step 3: Verify filtering works**

Select `Uncategorized`.

Expected:
- List refreshes; only transactions whose category badge is "Uncategorized" (or absent) appear
- A `uncategorized × ` chip appears in the chip row
- Pagination resets to page 1
- The "All accounts", search, type, and date filters still work in combination

- [ ] **Step 4: Verify the chip and clear behavior**

Click the `×` on the uncategorized chip.

Expected: chip disappears, list returns to showing all transactions.

Repeat: select `Uncategorized` again, then choose a real category from the same dropdown.

Expected: dropdown switches cleanly, the uncategorized filter is dropped, and only the chosen category's transactions appear.

- [ ] **Step 5: Verify CSV export honors the filter**

With `Uncategorized` selected, click `Export CSV`.

Expected: downloaded file contains only rows where the `Category` column is empty.

- [ ] **Step 6: Verify bulk-categorize flow**

Select `Uncategorized`. Tick a few rows. Use the bulk-update bar to assign them to a category.

Expected: rows disappear from the list (they're no longer uncategorized). Open the picked category from the dropdown and confirm those rows are now there.

- [ ] **Step 7: Stop the dev server**

```powershell
.\dev-start.ps1 -Stop
```

- [ ] **Step 8: No commit needed for manual verification**

If any smoke step failed, stop and triage before declaring done.

---

## Acceptance criteria (recap from spec)

- ✅ Selecting `Uncategorized` filters to `category IS NULL` rows only
- ✅ Mutually exclusive with selecting a real category
- ✅ Filter chip appears and is removable
- ✅ Pagination resets on change
- ✅ CSV export honors the filter
- ✅ Existing categoryId filter behavior unchanged
- ✅ Backend defends against both params being sent (uncategorizedOnly wins)
- ✅ All existing backend tests still pass
