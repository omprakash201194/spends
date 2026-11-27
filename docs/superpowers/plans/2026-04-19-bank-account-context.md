# Bank Account Context Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Show which bank account each transaction belongs to and allow filtering by bank account consistently across the Transaction list, Dashboard, and Views.

**Architecture:** Three independent concerns handled in order of complexity. (1) TransactionPage already has `tx.account.bankName` in the DTO — just render it. (2) ViewDto.TransactionItem is missing bankName — add it to the DTO/service/frontend. (3) Dashboard and Views gain an optional `accountId` query param; Dashboard uses new `*Filtered` repo variants to avoid changing 9 existing service callers; Views adds an optional WHERE clause to its existing pagination query.

**Tech Stack:** Spring Boot 3.3 / Java 21 / JPA JPQL, React 18 / TypeScript / TanStack Query v5

---

## File Structure

**Backend — modified:**
- `TransactionRepository.java` — 7 new `*Filtered` methods (sumWithdrawals, sumDeposits, countInPeriod, categoryBreakdown, monthlyTrend, topMerchants, latestTransactionDate) with optional `(:accountId IS NULL OR t.bankAccount.id = :accountId)` clause
- `DashboardService.java` — `getSummary(userId, accountId)`, all 9 repo calls replaced with `*Filtered` variants
- `DashboardController.java` — `@RequestParam(required=false) UUID accountId`
- `ViewDto.java` — `TransactionItem` gains `String bankName`
- `ViewService.java` — `toTransactionItem` adds `tx.getBankAccount().getBankName()`; `getTransactions(userId, viewId, page, size, accountId)`
- `ViewController.java` — `@RequestParam(required=false) UUID accountId` on `/{id}/transactions`
- `ViewTransactionLinkRepository.java` — `findTransactionsByViewIdFiltered(viewId, accountId, pageable)`

**Frontend — modified:**
- `TransactionPage.tsx` — render `tx.account.bankName` badge in the merchant cell
- `api/views.ts` — `ViewTransactionItem` gains `bankName`; `getViewTransactions` gains `accountId?`
- `ViewDetailPage.tsx` — bank name in list rows; account selector state + filter in `ListTab`
- `api/dashboard.ts` — `getDashboardSummary(accountId?: string)`
- `DashboardPage.tsx` — account selector dropdown; accountId in queryKey + passed to queryFn

---

### Task 1: Bank account badge in TransactionPage

**Files:**
- Modify: `frontend/src/pages/TransactionPage.tsx` (merchant cell in `TxRow`, lines 915–956)

- [ ] **Step 1: Write the failing snapshot / visual check**

No automated test for visual elements. Manually confirm: after the change, each transaction row should show the bank name as a small pill under the merchant name.

- [ ] **Step 2: Add bank name badge to merchant cell**

In `TxRow` in `frontend/src/pages/TransactionPage.tsx`, immediately after the existing tags `<div>` (around line 954), add:

```tsx
{/* Bank account badge */}
<p className="text-[10px] text-gray-400 dark:text-gray-500 mt-0.5">
  {tx.account.bankName}
  {tx.account.accountNumberMasked ? ` · ${tx.account.accountNumberMasked}` : ''}
</p>
```

The full merchant cell (lines 915–956) should look like:

```tsx
{/* Merchant + remarks + tag chips + bank label */}
<td className="px-4 py-3 max-w-xs">
  <p className="font-medium text-gray-900 dark:text-white truncate">
    {tx.merchantName ?? tx.rawRemarks?.substring(0, 40)}
  </p>
  {tx.merchantName && (
    <p className="text-xs text-gray-400 dark:text-gray-500 truncate">{tx.rawRemarks?.substring(0, 60)}</p>
  )}
  {(() => {
    const tags = extractTags(tx.rawRemarks).slice(0, 5)
    if (tags.length === 0) return null
    return (
      <div className="flex flex-wrap gap-1 mt-1">
        {tags.map(tag => (
          <div key={tag} className="relative flex items-center">
            <button
              onClick={() => onTagClick(tag)}
              className="text-[10px] font-mono px-1.5 py-0.5 rounded bg-gray-100 dark:bg-gray-700 text-gray-500 dark:text-gray-400 hover:bg-blue-100 dark:hover:bg-blue-900 hover:text-blue-700 dark:hover:text-blue-300 transition-colors"
            >
              {tag}
            </button>
            <button
              onClick={() => setTagPickerTag(tagPickerTag === tag ? null : tag)}
              className="ml-0.5 text-gray-300 dark:text-gray-600 hover:text-blue-500 dark:hover:text-blue-400 transition-colors"
              title={`Assign "${tag}" to category`}
            >
              <Plus className="w-2.5 h-2.5" />
            </button>
            {tagPickerTag === tag && (
              <CategoryRulePicker
                tag={tag}
                categories={categories}
                onClose={() => setTagPickerTag(null)}
                onApplied={() => setTagPickerTag(null)}
              />
            )}
          </div>
        ))}
      </div>
    )
  })()}
  <p className="text-[10px] text-gray-400 dark:text-gray-500 mt-0.5">
    {tx.account.bankName}
    {tx.account.accountNumberMasked ? ` · ${tx.account.accountNumberMasked}` : ''}
  </p>
</td>
```

- [ ] **Step 3: Verify in dev server**

Open `http://localhost:5173/transactions`. Confirm each row shows e.g. `ICICI · XXXX5678` in small text below the merchant name. Confirm dark mode looks correct.

- [ ] **Step 4: Commit**

```bash
git add frontend/src/pages/TransactionPage.tsx
git commit -m "feat: show bank account label under each transaction row"
```

---

### Task 2: Bank name in View transaction rows

**Files:**
- Modify: `backend/src/main/java/com/omprakashgautam/homelab/spends/dto/ViewDto.java` (line 82)
- Modify: `backend/src/main/java/com/omprakashgautam/homelab/spends/service/ViewService.java` (line 274)
- Modify: `frontend/src/api/views.ts` (ViewTransactionItem interface)
- Modify: `frontend/src/pages/ViewDetailPage.tsx` (ListTab merchant cell)

- [ ] **Step 1: Add bankName to ViewDto.TransactionItem**

In `ViewDto.java`, replace the `TransactionItem` record (lines 81–92):

```java
/** Outbound: one transaction row (List + Board tabs) */
public record TransactionItem(
        UUID id,
        String merchantName,
        String rawRemarks,
        LocalDate valueDate,
        BigDecimal withdrawalAmount,
        BigDecimal depositAmount,
        String categoryName,
        String categoryColor,
        String memberName,
        String bankName
) {}
```

- [ ] **Step 2: Populate bankName in ViewService.toTransactionItem**

In `ViewService.java`, replace `toTransactionItem` (lines 274–285):

```java
private ViewDto.TransactionItem toTransactionItem(Transaction tx) {
    return new ViewDto.TransactionItem(
            tx.getId(),
            tx.getMerchantName(),
            tx.getRawRemarks(),
            tx.getValueDate(),
            tx.getWithdrawalAmount(),
            tx.getDepositAmount(),
            tx.getCategory() != null ? tx.getCategory().getName() : null,
            tx.getCategory() != null ? tx.getCategory().getColor() : null,
            tx.getBankAccount().getUser().getDisplayName(),
            tx.getBankAccount().getBankName()
    );
}
```

- [ ] **Step 3: Run backend tests to verify no regressions**

```bash
mvn -f backend/pom.xml test
```

Expected: BUILD SUCCESS. (No existing ViewService tests touch `TransactionItem` record component count, but compilation will catch mismatches.)

- [ ] **Step 4: Add bankName to frontend ViewTransactionItem**

In `frontend/src/api/views.ts`, add `bankName` to the interface:

```typescript
export interface ViewTransactionItem {
  id: string
  merchantName: string | null
  rawRemarks: string
  valueDate: string
  withdrawalAmount: number
  depositAmount: number
  categoryName: string | null
  categoryColor: string | null
  memberName: string
  bankName: string
}
```

- [ ] **Step 5: Show bank name in ViewDetailPage ListTab**

In `frontend/src/pages/ViewDetailPage.tsx`, find the merchant cell in `ListTab` (around line 75–78). Replace:

```tsx
<td className="py-2 pr-4 max-w-[180px]">
  <p className="truncate font-medium text-gray-800 dark:text-gray-100">{tx.merchantName ?? '—'}</p>
  <p className="truncate text-xs text-gray-400 dark:text-gray-500">{tx.rawRemarks}</p>
</td>
```

With:

```tsx
<td className="py-2 pr-4 max-w-[180px]">
  <p className="truncate font-medium text-gray-800 dark:text-gray-100">{tx.merchantName ?? '—'}</p>
  <p className="truncate text-xs text-gray-400 dark:text-gray-500">{tx.rawRemarks}</p>
  <p className="text-[10px] text-gray-400 dark:text-gray-500 mt-0.5">{tx.bankName}</p>
</td>
```

- [ ] **Step 6: Commit**

```bash
git add backend/src/main/java/com/omprakashgautam/homelab/spends/dto/ViewDto.java \
        backend/src/main/java/com/omprakashgautam/homelab/spends/service/ViewService.java \
        frontend/src/api/views.ts \
        frontend/src/pages/ViewDetailPage.tsx
git commit -m "feat: show bank account name in view transaction rows"
```

---

### Task 3: Dashboard account filter — backend

**Files:**
- Modify: `backend/src/main/java/com/omprakashgautam/homelab/spends/repository/TransactionRepository.java`
- Modify: `backend/src/main/java/com/omprakashgautam/homelab/spends/service/DashboardService.java`
- Modify: `backend/src/main/java/com/omprakashgautam/homelab/spends/controller/DashboardController.java`
- Modify: `backend/src/test/java/com/omprakashgautam/homelab/spends/service/DashboardServiceTest.java`

- [ ] **Step 1: Write the failing test**

In `DashboardServiceTest.java`, add a new test (after the existing tests):

```java
@Test
void getSummary_withAccountId_passesAccountIdToAllQueries() {
    UUID accountId = UUID.randomUUID();

    when(transactionRepository.latestTransactionDateFiltered(USER_ID, accountId))
            .thenReturn(LocalDate.of(2026, 3, 15));
    when(transactionRepository.sumWithdrawalsFiltered(eq(USER_ID), any(), any(), eq(accountId)))
            .thenReturn(BigDecimal.valueOf(5000));
    when(transactionRepository.sumDepositsFiltered(eq(USER_ID), any(), any(), eq(accountId)))
            .thenReturn(BigDecimal.valueOf(8000));
    when(transactionRepository.countInPeriodFiltered(eq(USER_ID), any(), any(), eq(accountId)))
            .thenReturn(10L);
    when(transactionRepository.categoryBreakdownFiltered(eq(USER_ID), any(), any(), eq(accountId)))
            .thenReturn(List.of());
    when(transactionRepository.monthlyTrendFiltered(eq(USER_ID), any(), eq(accountId)))
            .thenReturn(List.of());
    when(transactionRepository.topMerchantsFiltered(eq(USER_ID), any(), any(), eq(accountId)))
            .thenReturn(List.of());
    when(userRepository.findById(USER_ID)).thenReturn(Optional.of(mockUser()));
    when(categoryRepository.findBySystemTrueOrHouseholdId(any())).thenReturn(List.of());

    DashboardDto.Summary summary = dashboardService.getSummary(USER_ID, accountId);

    assertThat(summary.totalSpent()).isEqualByComparingTo(BigDecimal.valueOf(5000));
    verify(transactionRepository).latestTransactionDateFiltered(USER_ID, accountId);
    verify(transactionRepository, never()).latestTransactionDate(any());
}
```

Also update the existing `getSummary_noData_returnsZeros` and `getSummary_returnsCorrectComparisons` tests to call `getSummary(USER_ID, null)` instead of `getSummary(USER_ID)`.

Add helper at bottom of test class:

```java
private User mockUser() {
    Household h = new Household();
    h.setId(UUID.randomUUID());
    User u = new User();
    u.setId(USER_ID);
    u.setHousehold(h);
    return u;
}
```

- [ ] **Step 2: Run the test to confirm it fails**

```bash
mvn -f backend/pom.xml test -pl . -Dtest=DashboardServiceTest -q 2>&1 | grep -E "FAIL|ERROR|BUILD"
```

Expected: compilation error (methods don't exist yet) or test failure.

- [ ] **Step 3: Add 7 filtered queries to TransactionRepository**

In `TransactionRepository.java`, add these 7 new methods after the existing dashboard queries (after line 151, the `latestTransactionDate` method):

```java
// ── Dashboard: account-filtered variants ──────────────────────────────────

@Query("""
    SELECT COALESCE(SUM(t.withdrawalAmount), 0)
    FROM Transaction t
    WHERE t.bankAccount.user.id = :userId
      AND t.valueDate >= :from AND t.valueDate <= :to
      AND (:accountId IS NULL OR t.bankAccount.id = :accountId)
    """)
BigDecimal sumWithdrawalsFiltered(@Param("userId") UUID userId,
                                  @Param("from") LocalDate from,
                                  @Param("to") LocalDate to,
                                  @Param("accountId") UUID accountId);

@Query("""
    SELECT COALESCE(SUM(t.depositAmount), 0)
    FROM Transaction t
    WHERE t.bankAccount.user.id = :userId
      AND t.valueDate >= :from AND t.valueDate <= :to
      AND (:accountId IS NULL OR t.bankAccount.id = :accountId)
    """)
BigDecimal sumDepositsFiltered(@Param("userId") UUID userId,
                               @Param("from") LocalDate from,
                               @Param("to") LocalDate to,
                               @Param("accountId") UUID accountId);

@Query("""
    SELECT COUNT(t)
    FROM Transaction t
    WHERE t.bankAccount.user.id = :userId
      AND t.valueDate >= :from AND t.valueDate <= :to
      AND (:accountId IS NULL OR t.bankAccount.id = :accountId)
    """)
long countInPeriodFiltered(@Param("userId") UUID userId,
                           @Param("from") LocalDate from,
                           @Param("to") LocalDate to,
                           @Param("accountId") UUID accountId);

@Query("""
    SELECT t.category.id, t.category.name, t.category.color, COALESCE(SUM(t.withdrawalAmount), 0)
    FROM Transaction t
    WHERE t.bankAccount.user.id = :userId
      AND t.valueDate >= :from AND t.valueDate <= :to
      AND t.withdrawalAmount > 0
      AND t.category IS NOT NULL
      AND (:accountId IS NULL OR t.bankAccount.id = :accountId)
    GROUP BY t.category.id, t.category.name, t.category.color
    ORDER BY SUM(t.withdrawalAmount) DESC
    """)
List<Object[]> categoryBreakdownFiltered(@Param("userId") UUID userId,
                                          @Param("from") LocalDate from,
                                          @Param("to") LocalDate to,
                                          @Param("accountId") UUID accountId);

@Query("""
    SELECT FUNCTION('TO_CHAR', t.valueDate, 'YYYY-MM'),
           COALESCE(SUM(t.withdrawalAmount), 0),
           COALESCE(SUM(t.depositAmount), 0)
    FROM Transaction t
    WHERE t.bankAccount.user.id = :userId
      AND t.valueDate >= :from
      AND (:accountId IS NULL OR t.bankAccount.id = :accountId)
    GROUP BY FUNCTION('TO_CHAR', t.valueDate, 'YYYY-MM')
    ORDER BY FUNCTION('TO_CHAR', t.valueDate, 'YYYY-MM') ASC
    """)
List<Object[]> monthlyTrendFiltered(@Param("userId") UUID userId,
                                     @Param("from") LocalDate from,
                                     @Param("accountId") UUID accountId);

@Query("""
    SELECT t.merchantName, COALESCE(SUM(t.withdrawalAmount), 0), COUNT(t)
    FROM Transaction t
    WHERE t.bankAccount.user.id = :userId
      AND t.valueDate >= :from AND t.valueDate <= :to
      AND t.withdrawalAmount > 0
      AND t.merchantName IS NOT NULL
      AND (:accountId IS NULL OR t.bankAccount.id = :accountId)
    GROUP BY t.merchantName
    ORDER BY SUM(t.withdrawalAmount) DESC
    LIMIT 8
    """)
List<Object[]> topMerchantsFiltered(@Param("userId") UUID userId,
                                     @Param("from") LocalDate from,
                                     @Param("to") LocalDate to,
                                     @Param("accountId") UUID accountId);

@Query("""
    SELECT MAX(t.valueDate)
    FROM Transaction t
    WHERE t.bankAccount.user.id = :userId
      AND (:accountId IS NULL OR t.bankAccount.id = :accountId)
    """)
LocalDate latestTransactionDateFiltered(@Param("userId") UUID userId,
                                         @Param("accountId") UUID accountId);
```

- [ ] **Step 4: Update DashboardService to accept accountId**

Replace the full `DashboardService.java` file content. Change `getSummary(UUID userId)` → `getSummary(UUID userId, UUID accountId)` and replace all 9 repo calls with `*Filtered` variants:

```java
@Transactional(readOnly = true)
public DashboardDto.Summary getSummary(UUID userId, UUID accountId) {
    LocalDate anchor  = resolveAnchorMonth(userId, accountId);
    LocalDate from    = anchor.withDayOfMonth(1);
    LocalDate to      = anchor.withDayOfMonth(anchor.lengthOfMonth());
    LocalDate trend12 = anchor.minusMonths(11).withDayOfMonth(1);

    BigDecimal spent  = transactionRepository.sumWithdrawalsFiltered(userId, from, to, accountId);
    BigDecimal income = transactionRepository.sumDepositsFiltered(userId, from, to, accountId);
    long count        = transactionRepository.countInPeriodFiltered(userId, from, to, accountId);
    BigDecimal net    = income.subtract(spent);

    LocalDate prevMonthDate = anchor.minusMonths(1);
    LocalDate prevMonthFrom = prevMonthDate.withDayOfMonth(1);
    LocalDate prevMonthTo   = prevMonthDate.withDayOfMonth(prevMonthDate.lengthOfMonth());
    DashboardDto.Comparison prevMonth = new DashboardDto.Comparison(
            transactionRepository.sumWithdrawalsFiltered(userId, prevMonthFrom, prevMonthTo, accountId),
            transactionRepository.sumDepositsFiltered(userId, prevMonthFrom, prevMonthTo, accountId),
            transactionRepository.countInPeriodFiltered(userId, prevMonthFrom, prevMonthTo, accountId)
    );

    LocalDate prevYearDate = anchor.minusYears(1);
    LocalDate prevYearFrom = prevYearDate.withDayOfMonth(1);
    LocalDate prevYearTo   = prevYearDate.withDayOfMonth(prevYearDate.lengthOfMonth());
    DashboardDto.Comparison prevYear = new DashboardDto.Comparison(
            transactionRepository.sumWithdrawalsFiltered(userId, prevYearFrom, prevYearTo, accountId),
            transactionRepository.sumDepositsFiltered(userId, prevYearFrom, prevYearTo, accountId),
            transactionRepository.countInPeriodFiltered(userId, prevYearFrom, prevYearTo, accountId)
    );

    User user = userRepository.findById(userId)
            .orElseThrow(() -> new ResponseStatusException(HttpStatus.INTERNAL_SERVER_ERROR, "User not found"));
    List<Category> allCats = categoryRepository.findBySystemTrueOrHouseholdId(user.getHousehold().getId());

    List<CategorySpendRow> rawRows = transactionRepository.categoryBreakdownFiltered(userId, from, to, accountId)
            .stream()
            .map(row -> new CategorySpendRow((UUID) row[0], (String) row[1], (String) row[2], (BigDecimal) row[3]))
            .toList();

    List<DashboardDto.CategoryStat> categories = rollupToRoots(rawRows, allCats)
            .stream()
            .map(r -> new DashboardDto.CategoryStat(r.name(), r.color(), r.spent()))
            .toList();

    List<DashboardDto.MonthlyTrend> trend = buildTrend(
            transactionRepository.monthlyTrendFiltered(userId, trend12, accountId),
            trend12, anchor
    );

    List<DashboardDto.MerchantStat> merchants = transactionRepository
            .topMerchantsFiltered(userId, from, to, accountId)
            .stream()
            .map(row -> new DashboardDto.MerchantStat(
                    (String) row[0],
                    (BigDecimal) row[1],
                    (Long) row[2]
            ))
            .toList();

    return new DashboardDto.Summary(
            anchor.format(MONTH_HEADER),
            spent, income, net, count,
            categories, trend, merchants,
            prevMonth, prevYear
    );
}

private LocalDate resolveAnchorMonth(UUID userId, UUID accountId) {
    LocalDate latest = transactionRepository.latestTransactionDateFiltered(userId, accountId);
    return latest != null ? latest : LocalDate.now();
}
```

Keep `buildTrend` and `rollupToRoots` unchanged.

- [ ] **Step 5: Update DashboardController**

Replace `DashboardController.java`:

```java
package com.omprakashgautam.homelab.spends.controller;

import com.omprakashgautam.homelab.spends.dto.DashboardDto;
import com.omprakashgautam.homelab.spends.security.UserDetailsImpl;
import com.omprakashgautam.homelab.spends.service.DashboardService;
import lombok.RequiredArgsConstructor;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import java.util.UUID;

@RestController
@RequestMapping("/api/dashboard")
@RequiredArgsConstructor
public class DashboardController {

    private final DashboardService dashboardService;

    @GetMapping("/summary")
    public ResponseEntity<DashboardDto.Summary> summary(
            @AuthenticationPrincipal UserDetailsImpl principal,
            @RequestParam(required = false) UUID accountId) {
        return ResponseEntity.ok(dashboardService.getSummary(principal.getId(), accountId));
    }
}
```

- [ ] **Step 6: Run backend tests**

```bash
mvn -f backend/pom.xml test
```

Expected: BUILD SUCCESS, all tests pass including the new DashboardServiceTest.

- [ ] **Step 7: Commit**

```bash
git add backend/src/main/java/com/omprakashgautam/homelab/spends/repository/TransactionRepository.java \
        backend/src/main/java/com/omprakashgautam/homelab/spends/service/DashboardService.java \
        backend/src/main/java/com/omprakashgautam/homelab/spends/controller/DashboardController.java \
        backend/src/test/java/com/omprakashgautam/homelab/spends/service/DashboardServiceTest.java
git commit -m "feat: add optional accountId filter to dashboard summary endpoint"
```

---

### Task 4: Dashboard account filter — frontend

**Files:**
- Modify: `frontend/src/api/dashboard.ts`
- Modify: `frontend/src/pages/DashboardPage.tsx`

- [ ] **Step 1: Update getDashboardSummary to accept accountId**

In `frontend/src/api/dashboard.ts`, update `getDashboardSummary`:

```typescript
export async function getDashboardSummary(accountId?: string): Promise<DashboardSummary> {
  const params = accountId ? { accountId } : {}
  const { data } = await apiClient.get<DashboardSummary>('/dashboard/summary', { params })
  return data
}
```

- [ ] **Step 2: Add account selector state and import to DashboardPage**

In `frontend/src/pages/DashboardPage.tsx`, add import for bank accounts at the top:

```tsx
import { getBankAccounts } from '../api/bankAccounts'
import type { BankAccount } from '../types'
```

Add state inside `DashboardPage()`, before the `useQuery` calls:

```tsx
const [accountId, setAccountId] = useState<string | undefined>(undefined)
```

Update the `useQuery` for dashboard to include `accountId` in the queryKey and pass it to `getDashboardSummary`:

```tsx
const { data, isLoading, isError } = useQuery({
  queryKey: ['dashboard', accountId],
  queryFn: () => getDashboardSummary(accountId),
  staleTime: 60_000,
})
```

Add a query for bank accounts:

```tsx
const { data: accounts } = useQuery<BankAccount[]>({
  queryKey: ['bank-accounts'],
  queryFn: getBankAccounts,
  staleTime: 5 * 60_000,
})
```

- [ ] **Step 3: Render account selector in DashboardPage header**

Find the user greeting / page header section in `DashboardPage.tsx` (near the top of the returned JSX). Add the account selector immediately before the stat cards section. Look for the `<div>` that wraps the greeting, and add after it:

```tsx
{/* Account selector */}
{accounts && accounts.length > 1 && (
  <div className="mb-4">
    <select
      value={accountId ?? ''}
      onChange={e => setAccountId(e.target.value || undefined)}
      className="text-sm border border-gray-200 dark:border-gray-700 rounded-lg px-3 py-1.5 bg-white dark:bg-gray-800 text-gray-700 dark:text-gray-200 focus:outline-none focus:ring-2 focus:ring-blue-500"
    >
      <option value="">All accounts</option>
      {accounts.map(a => (
        <option key={a.id} value={a.id}>
          {a.bankName}{a.accountNumberMasked ? ` · ${a.accountNumberMasked}` : ''}
        </option>
      ))}
    </select>
  </div>
)}
```

Also add `useState` to the import from 'react' if not already present.

- [ ] **Step 4: Verify in dev server**

Open `http://localhost:5173/`. If there are multiple bank accounts, a dropdown appears below the greeting. Selecting an account re-fetches the dashboard showing only that account's data.

- [ ] **Step 5: Commit**

```bash
git add frontend/src/api/dashboard.ts frontend/src/pages/DashboardPage.tsx
git commit -m "feat: account filter on Dashboard page"
```

---

### Task 5: View transactions account filter — backend

**Files:**
- Modify: `backend/src/main/java/com/omprakashgautam/homelab/spends/repository/ViewTransactionLinkRepository.java`
- Modify: `backend/src/main/java/com/omprakashgautam/homelab/spends/service/ViewService.java`
- Modify: `backend/src/main/java/com/omprakashgautam/homelab/spends/controller/ViewController.java`

- [ ] **Step 1: Add filtered pagination query to ViewTransactionLinkRepository**

In `ViewTransactionLinkRepository.java`, add after `findTransactionsByViewId`:

```java
@Query(value = """
    SELECT vtl.transaction
    FROM ViewTransactionLink vtl
    JOIN FETCH vtl.transaction.bankAccount ba
    JOIN FETCH ba.user
    WHERE vtl.view.id = :viewId
      AND (:accountId IS NULL OR vtl.transaction.bankAccount.id = :accountId)
    ORDER BY vtl.transaction.valueDate DESC
    """,
    countQuery = """
    SELECT COUNT(vtl)
    FROM ViewTransactionLink vtl
    WHERE vtl.view.id = :viewId
      AND (:accountId IS NULL OR vtl.transaction.bankAccount.id = :accountId)
    """)
Page<Transaction> findTransactionsByViewIdFiltered(
        @Param("viewId") UUID viewId,
        @Param("accountId") UUID accountId,
        Pageable pageable);
```

- [ ] **Step 2: Update ViewService.getTransactions to accept accountId**

In `ViewService.java`, replace `getTransactions`:

```java
@Transactional(readOnly = true)
public ViewDto.TransactionPage getTransactions(UUID userId, UUID viewId, int page, int size, UUID accountId) {
    resolveView(userId, viewId);
    Page<Transaction> txPage = linkRepository
            .findTransactionsByViewIdFiltered(viewId, accountId, PageRequest.of(page, size));
    return new ViewDto.TransactionPage(
            txPage.getContent().stream().map(this::toTransactionItem).toList(),
            page, size,
            txPage.getTotalElements(),
            txPage.getTotalPages()
    );
}
```

- [ ] **Step 3: Update ViewController to pass accountId**

In `ViewController.java`, replace the `getTransactions` endpoint:

```java
@GetMapping("/{id}/transactions")
public ResponseEntity<ViewDto.TransactionPage> getTransactions(
        @AuthenticationPrincipal UserDetailsImpl principal,
        @PathVariable UUID id,
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "25") int size,
        @RequestParam(required = false) UUID accountId) {
    return ResponseEntity.ok(viewService.getTransactions(principal.getId(), id, page, size, accountId));
}
```

- [ ] **Step 4: Run backend tests**

```bash
mvn -f backend/pom.xml test
```

Expected: BUILD SUCCESS.

- [ ] **Step 5: Commit**

```bash
git add backend/src/main/java/com/omprakashgautam/homelab/spends/repository/ViewTransactionLinkRepository.java \
        backend/src/main/java/com/omprakashgautam/homelab/spends/service/ViewService.java \
        backend/src/main/java/com/omprakashgautam/homelab/spends/controller/ViewController.java
git commit -m "feat: add optional accountId filter to view transactions endpoint"
```

---

### Task 6: View transactions account filter — frontend

**Files:**
- Modify: `frontend/src/api/views.ts`
- Modify: `frontend/src/pages/ViewDetailPage.tsx`

- [ ] **Step 1: Update getViewTransactions to accept accountId**

In `frontend/src/api/views.ts`, update `getViewTransactions`:

```typescript
export async function getViewTransactions(
  id: string,
  page = 0,
  size = 25,
  accountId?: string,
): Promise<ViewTransactionPage> {
  const params: Record<string, string | number> = { page, size }
  if (accountId) params.accountId = accountId
  const { data } = await apiClient.get<ViewTransactionPage>(`/views/${id}/transactions`, { params })
  return data
}
```

- [ ] **Step 2: Add account selector state to ListTab**

In `frontend/src/pages/ViewDetailPage.tsx`, update `ListTab` to add account filter. The `ListTab` component currently starts at line 35. Add the necessary imports at the top of the file:

```tsx
import { getBankAccounts } from '../api/bankAccounts'
import type { BankAccount } from '../types'
```

Inside the `ListTab` function, add state and accounts query:

```tsx
function ListTab({ viewId }: { viewId: string }) {
  const qc = useQueryClient()
  const [page, setPage] = useState(0)
  const [removingId, setRemovingId] = useState<string | null>(null)
  const [accountId, setAccountId] = useState<string | undefined>(undefined)

  const { data: accounts } = useQuery<BankAccount[]>({
    queryKey: ['bank-accounts'],
    queryFn: getBankAccounts,
    staleTime: 5 * 60_000,
  })

  const { data, isPending } = useQuery({
    queryKey: ['view-transactions', viewId, page, accountId],
    queryFn: () => getViewTransactions(viewId, page, 25, accountId),
  })
  // ... rest of component
```

- [ ] **Step 3: Render account selector above the table in ListTab**

In `ListTab`, just before the `<div className="overflow-x-auto">` (around line 59), add:

```tsx
{/* Account filter */}
{accounts && accounts.length > 1 && (
  <div className="mb-3 flex items-center gap-2">
    <select
      value={accountId ?? ''}
      onChange={e => { setAccountId(e.target.value || undefined); setPage(0) }}
      className="text-sm border border-gray-200 dark:border-gray-700 rounded-lg px-3 py-1.5 bg-white dark:bg-gray-800 text-gray-700 dark:text-gray-200 focus:outline-none focus:ring-2 focus:ring-blue-500"
    >
      <option value="">All accounts</option>
      {accounts.map(a => (
        <option key={a.id} value={a.id}>
          {a.bankName}{a.accountNumberMasked ? ` · ${a.accountNumberMasked}` : ''}
        </option>
      ))}
    </select>
  </div>
)}
```

- [ ] **Step 4: Verify in dev server**

Open a View detail page. On the List tab, if multiple bank accounts exist, the dropdown appears above the table. Selecting an account filters transactions to only that account.

- [ ] **Step 5: Commit**

```bash
git add frontend/src/api/views.ts frontend/src/pages/ViewDetailPage.tsx
git commit -m "feat: account filter on View detail transactions list"
```

---

## Self-Review

### Spec coverage

| Requirement | Covered by |
|---|---|
| Bank account visible under each transaction row (TransactionPage) | Task 1 |
| Bank account visible in View transactions | Task 2 |
| Dashboard filterable by bank account | Tasks 3 + 4 |
| View transactions filterable by bank account | Tasks 5 + 6 |
| Consistent across Dashboards, Views | All tasks |

### Placeholder scan

No TBD or placeholder steps. Each step has exact code or exact bash commands.

### Type consistency

- `accountId` is always `UUID` (backend) / `string | undefined` (frontend)
- `bankName` is always `String` (backend DTO) / `string` (frontend interface)
- `*Filtered` query methods all follow same naming convention
- `getDashboardSummary(accountId?: string)` matches the usage in `DashboardPage`
- `getViewTransactions(id, page, size, accountId?)` matches the call in `ListTab`
