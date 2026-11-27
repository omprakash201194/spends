# Widget Account + Custom Date Range Filters Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add two orthogonal optional filters to dashboard widgets — bank account selector and custom date range — without touching existing widget behavior.

**Architecture:** New nullable columns (`account_id`, `custom_from`, `custom_to`) on `dashboard_widget`. WidgetService routes all aggregate queries through new `*ByAccount` repository variants that use the established CAST-null-safe accountId pattern. Custom date range overrides `periodMonths` when set; `customTo` defaults to `LocalDate.now()` when null. Frontend gains an Account dropdown (when accounts > 1) and a "Custom ▾" period pill that opens a date-range popover.

**Tech Stack:** Spring Boot 3 / Java 21 / JPA + Liquibase YAML migrations (backend); React 18 + TypeScript + TanStack Query + Recharts (frontend).

**Spec:** `docs/superpowers/specs/2026-05-03-widget-account-and-date-range-filters-design.md`

---

## File Structure

**Backend:**
- New: `backend/src/main/resources/db/changelog/changes/023-widget-account-and-date-range.yaml`
- Modify: `backend/src/main/resources/db/changelog/db.changelog-master.xml` (add include line)
- Modify: `backend/src/main/java/.../model/DashboardWidget.java` (add 3 fields)
- Modify: `backend/src/main/java/.../dto/WidgetDto.java` (add fields to 4 records)
- Modify: `backend/src/main/java/.../service/WidgetService.java` (time-window logic + route + validation)
- Modify: `backend/src/main/java/.../repository/TransactionRepository.java` (+8 ByAccount methods)
- Modify: `backend/src/test/java/.../service/WidgetServiceTest.java` (+7 new tests)

**Frontend:**
- Modify: `frontend/src/api/widgets.ts` (3 new fields on 4 interfaces)
- Modify: `frontend/src/components/WidgetForm.tsx` (account dropdown + Custom popover)
- Modify: `frontend/src/pages/DashboardDetailPage.tsx` (badge updates)

**No new dependencies. Backend tests run via Maven.**

---

## Task 1: Migration 023 — schema for new columns

**Files:**
- Create: `backend/src/main/resources/db/changelog/changes/023-widget-account-and-date-range.yaml`
- Modify: `backend/src/main/resources/db/changelog/db.changelog-master.xml`

- [ ] **Step 1: Create the migration YAML**

Write to `backend/src/main/resources/db/changelog/changes/023-widget-account-and-date-range.yaml`:

```yaml
databaseChangeLog:
  - changeSet:
      id: 023-widget-account-and-date-range
      author: omprakash
      changes:
        - addColumn:
            tableName: dashboard_widget
            columns:
              - column:
                  name: account_id
                  type: UUID
                  constraints:
                    nullable: true
                    foreignKeyName: fk_widget_account
                    references: bank_account(id)
                    deleteSetNull: true
              - column:
                  name: custom_from
                  type: DATE
                  constraints:
                    nullable: true
              - column:
                  name: custom_to
                  type: DATE
                  constraints:
                    nullable: true
        - sql:
            sql: |
              ALTER TABLE dashboard_widget
                ADD CONSTRAINT dashboard_widget_custom_range_chk CHECK (
                  (custom_from IS NULL AND custom_to IS NULL)
                  OR (custom_from IS NOT NULL AND (custom_to IS NULL OR custom_from <= custom_to))
                );
            rollback: |
              ALTER TABLE dashboard_widget DROP CONSTRAINT IF EXISTS dashboard_widget_custom_range_chk;
```

- [ ] **Step 2: Register migration in master changelog**

In `backend/src/main/resources/db/changelog/db.changelog-master.xml`, add a new line right after the line that includes `022-dashboards.yaml`:

```xml
    <include file="changes/023-widget-account-and-date-range.yaml" relativeToChangelogFile="true"/>
```

- [ ] **Step 3: Compile to verify nothing breaks (no DB run yet — happens at runtime)**

Run: `mvn -f f:/Development/home-lab/spends/backend/pom.xml compile`

Expected: BUILD SUCCESS.

- [ ] **Step 4: Commit**

```powershell
git -C f:/Development/home-lab/spends add backend/src/main/resources/db/changelog/changes/023-widget-account-and-date-range.yaml backend/src/main/resources/db/changelog/db.changelog-master.xml
git -C f:/Development/home-lab/spends commit -m "feat(db): migration 023 adds account_id and custom date range to dashboard_widget"
```

---

## Task 2: DashboardWidget entity + WidgetDto records

**Files:**
- Modify: `backend/src/main/java/com/omprakashgautam/homelab/spends/model/DashboardWidget.java`
- Modify: `backend/src/main/java/com/omprakashgautam/homelab/spends/dto/WidgetDto.java`

- [ ] **Step 1: Add 3 fields to DashboardWidget entity**

In `backend/src/main/java/com/omprakashgautam/homelab/spends/model/DashboardWidget.java`, add to imports:

```java
import java.time.LocalDate;
```

Add the new fields immediately after the existing `dashboard` field (around line 38):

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

- [ ] **Step 2: Update WidgetDto records to carry the new fields**

In `backend/src/main/java/com/omprakashgautam/homelab/spends/dto/WidgetDto.java`, add to imports:

```java
import java.time.LocalDate;
```

Replace the four record declarations:

```java
    public record CreateRequest(
            @NotBlank String title,
            @NotNull WidgetType widgetType,
            @NotNull FilterType filterType,
            String filterValue,
            @NotNull Metric metric,
            @Min(0) @Max(24) int periodMonths,   // 0 = all time
            @NotBlank String color,
            UUID accountId,                       // nullable
            LocalDate customFrom,                 // nullable
            LocalDate customTo                    // nullable; requires customFrom
    ) {}

    public record UpdateRequest(
            @NotBlank String title,
            @NotNull WidgetType widgetType,
            @NotNull FilterType filterType,
            String filterValue,
            @NotNull Metric metric,
            @Min(0) @Max(24) int periodMonths,   // 0 = all time
            @NotBlank String color,
            UUID accountId,
            LocalDate customFrom,
            LocalDate customTo
    ) {}

    public record PreviewRequest(
            @NotNull WidgetType widgetType,
            @NotNull FilterType filterType,
            String filterValue,
            @NotNull Metric metric,
            @Min(0) @Max(24) int periodMonths,
            String color,
            UUID accountId,
            LocalDate customFrom,
            LocalDate customTo
    ) {}

    public record WidgetResponse(
            UUID id,
            UUID dashboardId,
            String title,
            WidgetType widgetType,
            FilterType filterType,
            String filterValue,
            Metric metric,
            int periodMonths,
            String color,
            int position,
            UUID accountId,
            LocalDate customFrom,
            LocalDate customTo
    ) {}
```

- [ ] **Step 3: Compile to verify nothing breaks**

Run: `mvn -f f:/Development/home-lab/spends/backend/pom.xml compile`

Expected: compile failure on `WidgetService.toResponse` — the `WidgetResponse` constructor now needs three more args. We'll fix this in Task 4.

(This is fine — we'll commit Task 2 + Task 3 + Task 4 together once the chain compiles.)

- [ ] **Step 4: No commit yet — bundle with Task 4**

Continue to Task 3.

---

## Task 3: TransactionRepository — 8 new ByAccount methods

**Files:**
- Modify: `backend/src/main/java/com/omprakashgautam/homelab/spends/repository/TransactionRepository.java`

All methods follow the established CAST-null-safe pattern: when `accountId == null`, the predicate is true for all accounts; when set, it filters to that account.

- [ ] **Step 1: Add 6 categoryBreakdown ByAccount variants**

Locate the existing `categoryBreakdownAll` method (around line 553). Add these 6 new methods immediately above it (or anywhere in the file — placement doesn't matter for JPA):

```java
    // ── Widget: account-aware (null-safe) variants ──────────────────────────

    @Query("""
        SELECT t.category.id, t.category.name, t.category.color, COALESCE(SUM(t.withdrawalAmount), 0)
        FROM Transaction t
        WHERE t.bankAccount.user.id = :userId
          AND t.valueDate >= :from AND t.valueDate <= :to
          AND t.withdrawalAmount > 0
          AND t.category IS NOT NULL
          AND (CAST(:accountId AS uuid) IS NULL OR t.bankAccount.id = CAST(:accountId AS uuid))
        GROUP BY t.category.id, t.category.name, t.category.color
        ORDER BY SUM(t.withdrawalAmount) DESC
        """)
    List<Object[]> categoryBreakdownAllByAccount(@Param("userId") UUID userId,
                                                  @Param("from") LocalDate from,
                                                  @Param("to") LocalDate to,
                                                  @Param("accountId") UUID accountId);

    @Query("""
        SELECT t.category.id, t.category.name, t.category.color, COALESCE(SUM(t.depositAmount), 0)
        FROM Transaction t
        WHERE t.bankAccount.user.id = :userId
          AND t.valueDate >= :from AND t.valueDate <= :to
          AND t.depositAmount > 0
          AND t.category IS NOT NULL
          AND (CAST(:accountId AS uuid) IS NULL OR t.bankAccount.id = CAST(:accountId AS uuid))
        GROUP BY t.category.id, t.category.name, t.category.color
        ORDER BY SUM(t.depositAmount) DESC
        """)
    List<Object[]> categoryBreakdownAllIncomeByAccount(@Param("userId") UUID userId,
                                                        @Param("from") LocalDate from,
                                                        @Param("to") LocalDate to,
                                                        @Param("accountId") UUID accountId);

    @Query("""
        SELECT t.category.id, t.category.name, t.category.color, COUNT(t)
        FROM Transaction t
        WHERE t.bankAccount.user.id = :userId
          AND t.valueDate >= :from AND t.valueDate <= :to
          AND t.category IS NOT NULL
          AND (CAST(:accountId AS uuid) IS NULL OR t.bankAccount.id = CAST(:accountId AS uuid))
        GROUP BY t.category.id, t.category.name, t.category.color
        ORDER BY COUNT(t) DESC
        """)
    List<Object[]> categoryBreakdownAllCountByAccount(@Param("userId") UUID userId,
                                                       @Param("from") LocalDate from,
                                                       @Param("to") LocalDate to,
                                                       @Param("accountId") UUID accountId);

    @Query("""
        SELECT t.category.id, t.category.name, t.category.color, COALESCE(SUM(t.withdrawalAmount), 0)
        FROM Transaction t
        WHERE t.bankAccount.user.id = :userId
          AND t.valueDate >= :from AND t.valueDate <= :to
          AND t.withdrawalAmount > 0
          AND t.category.id IN :categoryIds
          AND (CAST(:accountId AS uuid) IS NULL OR t.bankAccount.id = CAST(:accountId AS uuid))
        GROUP BY t.category.id, t.category.name, t.category.color
        ORDER BY SUM(t.withdrawalAmount) DESC
        """)
    List<Object[]> categoryBreakdownForIdsByAccount(@Param("userId") UUID userId,
                                                     @Param("from") LocalDate from,
                                                     @Param("to") LocalDate to,
                                                     @Param("categoryIds") Collection<UUID> categoryIds,
                                                     @Param("accountId") UUID accountId);

    @Query("""
        SELECT t.category.id, t.category.name, t.category.color, COALESCE(SUM(t.depositAmount), 0)
        FROM Transaction t
        WHERE t.bankAccount.user.id = :userId
          AND t.valueDate >= :from AND t.valueDate <= :to
          AND t.depositAmount > 0
          AND t.category.id IN :categoryIds
          AND (CAST(:accountId AS uuid) IS NULL OR t.bankAccount.id = CAST(:accountId AS uuid))
        GROUP BY t.category.id, t.category.name, t.category.color
        ORDER BY SUM(t.depositAmount) DESC
        """)
    List<Object[]> categoryBreakdownForIdsIncomeByAccount(@Param("userId") UUID userId,
                                                           @Param("from") LocalDate from,
                                                           @Param("to") LocalDate to,
                                                           @Param("categoryIds") Collection<UUID> categoryIds,
                                                           @Param("accountId") UUID accountId);

    @Query("""
        SELECT t.category.id, t.category.name, t.category.color, COUNT(t)
        FROM Transaction t
        WHERE t.bankAccount.user.id = :userId
          AND t.valueDate >= :from AND t.valueDate <= :to
          AND t.category.id IN :categoryIds
          AND (CAST(:accountId AS uuid) IS NULL OR t.bankAccount.id = CAST(:accountId AS uuid))
        GROUP BY t.category.id, t.category.name, t.category.color
        ORDER BY COUNT(t) DESC
        """)
    List<Object[]> categoryBreakdownForIdsCountByAccount(@Param("userId") UUID userId,
                                                          @Param("from") LocalDate from,
                                                          @Param("to") LocalDate to,
                                                          @Param("categoryIds") Collection<UUID> categoryIds,
                                                          @Param("accountId") UUID accountId);
```

- [ ] **Step 2: Add 2 monthlyTrend ByAccount variants**

Add these immediately after the methods from Step 1:

```java
    @Query("""
        SELECT FUNCTION('TO_CHAR', t.valueDate, 'YYYY-MM'),
               COALESCE(SUM(t.withdrawalAmount), 0),
               COALESCE(SUM(t.depositAmount), 0),
               COUNT(t)
        FROM Transaction t
        WHERE t.bankAccount.user.id = :userId
          AND t.valueDate >= :from AND t.valueDate <= :to
          AND (CAST(:accountId AS uuid) IS NULL OR t.bankAccount.id = CAST(:accountId AS uuid))
        GROUP BY FUNCTION('TO_CHAR', t.valueDate, 'YYYY-MM')
        ORDER BY FUNCTION('TO_CHAR', t.valueDate, 'YYYY-MM') ASC
        """)
    List<Object[]> monthlyTrendAllByAccount(@Param("userId") UUID userId,
                                             @Param("from") LocalDate from,
                                             @Param("to") LocalDate to,
                                             @Param("accountId") UUID accountId);

    @Query("""
        SELECT FUNCTION('TO_CHAR', t.valueDate, 'YYYY-MM'),
               COALESCE(SUM(t.withdrawalAmount), 0),
               COALESCE(SUM(t.depositAmount), 0),
               COUNT(t)
        FROM Transaction t
        WHERE t.bankAccount.user.id = :userId
          AND t.valueDate >= :from AND t.valueDate <= :to
          AND t.category.id IN :categoryIds
          AND (CAST(:accountId AS uuid) IS NULL OR t.bankAccount.id = CAST(:accountId AS uuid))
        GROUP BY FUNCTION('TO_CHAR', t.valueDate, 'YYYY-MM')
        ORDER BY FUNCTION('TO_CHAR', t.valueDate, 'YYYY-MM') ASC
        """)
    List<Object[]> monthlyTrendForIdsByAccount(@Param("userId") UUID userId,
                                                @Param("from") LocalDate from,
                                                @Param("to") LocalDate to,
                                                @Param("categoryIds") Collection<UUID> categoryIds,
                                                @Param("accountId") UUID accountId);
```

- [ ] **Step 3: No commit yet — bundle with Task 4**

Repository changes don't affect compile until WidgetService starts calling them. Continue to Task 4.

---

## Task 4: WidgetService — wire new fields, route through ByAccount, time-window logic, validation (TDD)

**Files:**
- Modify: `backend/src/main/java/com/omprakashgautam/homelab/spends/service/WidgetService.java`
- Modify: `backend/src/test/java/com/omprakashgautam/homelab/spends/service/WidgetServiceTest.java`

This is the largest task — service logic + 7 new tests. Going TDD: write tests first, then implementation.

- [ ] **Step 1: Add 7 failing tests to WidgetServiceTest**

Open `backend/src/test/java/com/omprakashgautam/homelab/spends/service/WidgetServiceTest.java`. Look at the existing tests to understand the mock setup (BankAccount entity, mocked repos). Append these tests inside the class, immediately before the closing `}`:

```java
    @Test
    void getWidgetData_withCustomRange_usesProvidedDates() {
        UUID userId = UUID.randomUUID();
        UUID widgetId = UUID.randomUUID();
        UUID dashboardId = UUID.randomUUID();
        DashboardWidget widget = DashboardWidget.builder()
                .id(widgetId)
                .user(User.builder().id(userId).build())
                .dashboard(Dashboard.builder().id(dashboardId).build())
                .widgetType(DashboardWidget.WidgetType.PIE)
                .filterType(DashboardWidget.FilterType.ALL)
                .metric(DashboardWidget.Metric.SPEND)
                .periodMonths(6)
                .customFrom(java.time.LocalDate.of(2020, 1, 1))
                .customTo(java.time.LocalDate.of(2020, 12, 31))
                .color("#6366f1")
                .build();
        when(widgetRepo.findByIdAndUserId(widgetId, userId)).thenReturn(java.util.Optional.of(widget));
        when(txRepo.latestTransactionDate(userId)).thenReturn(java.time.LocalDate.of(2026, 4, 1));
        when(txRepo.categoryBreakdownAllByAccount(eq(userId),
                eq(java.time.LocalDate.of(2020, 1, 1)),
                eq(java.time.LocalDate.of(2020, 12, 31)),
                isNull()))
                .thenReturn(java.util.List.of());

        widgetService.getWidgetData(widgetId, userId);

        verify(txRepo).categoryBreakdownAllByAccount(userId,
                java.time.LocalDate.of(2020, 1, 1),
                java.time.LocalDate.of(2020, 12, 31),
                null);
    }

    @Test
    void getWidgetData_withCustomFromOnly_resolvesToToday() {
        UUID userId = UUID.randomUUID();
        UUID widgetId = UUID.randomUUID();
        java.time.LocalDate from = java.time.LocalDate.of(2024, 6, 1);
        DashboardWidget widget = DashboardWidget.builder()
                .id(widgetId)
                .user(User.builder().id(userId).build())
                .dashboard(Dashboard.builder().id(UUID.randomUUID()).build())
                .widgetType(DashboardWidget.WidgetType.PIE)
                .filterType(DashboardWidget.FilterType.ALL)
                .metric(DashboardWidget.Metric.SPEND)
                .periodMonths(6)
                .customFrom(from)
                .customTo(null)   // open-ended
                .color("#6366f1")
                .build();
        when(widgetRepo.findByIdAndUserId(widgetId, userId)).thenReturn(java.util.Optional.of(widget));
        when(txRepo.latestTransactionDate(userId)).thenReturn(java.time.LocalDate.of(2026, 4, 1));
        when(txRepo.categoryBreakdownAllByAccount(any(), any(), any(), any()))
                .thenReturn(java.util.List.of());

        widgetService.getWidgetData(widgetId, userId);

        // The to-date should resolve to today (LocalDate.now())
        org.mockito.ArgumentCaptor<java.time.LocalDate> toCaptor =
                org.mockito.ArgumentCaptor.forClass(java.time.LocalDate.class);
        verify(txRepo).categoryBreakdownAllByAccount(eq(userId), eq(from), toCaptor.capture(), isNull());
        assertThat(toCaptor.getValue()).isEqualTo(java.time.LocalDate.now());
    }

    @Test
    void getWidgetData_withCustomRangeAndAccount_filtersBoth() {
        UUID userId = UUID.randomUUID();
        UUID widgetId = UUID.randomUUID();
        UUID accountId = UUID.randomUUID();
        BankAccount account = BankAccount.builder().id(accountId).build();
        DashboardWidget widget = DashboardWidget.builder()
                .id(widgetId)
                .user(User.builder().id(userId).build())
                .dashboard(Dashboard.builder().id(UUID.randomUUID()).build())
                .widgetType(DashboardWidget.WidgetType.PIE)
                .filterType(DashboardWidget.FilterType.ALL)
                .metric(DashboardWidget.Metric.SPEND)
                .periodMonths(6)
                .customFrom(java.time.LocalDate.of(2022, 1, 1))
                .customTo(java.time.LocalDate.of(2022, 12, 31))
                .account(account)
                .color("#6366f1")
                .build();
        when(widgetRepo.findByIdAndUserId(widgetId, userId)).thenReturn(java.util.Optional.of(widget));
        when(txRepo.latestTransactionDate(userId)).thenReturn(java.time.LocalDate.of(2026, 4, 1));
        when(txRepo.categoryBreakdownAllByAccount(any(), any(), any(), any()))
                .thenReturn(java.util.List.of());

        widgetService.getWidgetData(widgetId, userId);

        verify(txRepo).categoryBreakdownAllByAccount(userId,
                java.time.LocalDate.of(2022, 1, 1),
                java.time.LocalDate.of(2022, 12, 31),
                accountId);
    }

    @Test
    void getWidgetData_withCustomRangeAndPeriodMonths_customRangeWins() {
        UUID userId = UUID.randomUUID();
        UUID widgetId = UUID.randomUUID();
        DashboardWidget widget = DashboardWidget.builder()
                .id(widgetId)
                .user(User.builder().id(userId).build())
                .dashboard(Dashboard.builder().id(UUID.randomUUID()).build())
                .widgetType(DashboardWidget.WidgetType.PIE)
                .filterType(DashboardWidget.FilterType.ALL)
                .metric(DashboardWidget.Metric.SPEND)
                .periodMonths(12)   // would normally take precedence
                .customFrom(java.time.LocalDate.of(2019, 3, 1))
                .customTo(java.time.LocalDate.of(2019, 9, 30))
                .color("#6366f1")
                .build();
        when(widgetRepo.findByIdAndUserId(widgetId, userId)).thenReturn(java.util.Optional.of(widget));
        when(txRepo.latestTransactionDate(userId)).thenReturn(java.time.LocalDate.of(2026, 4, 1));
        when(txRepo.categoryBreakdownAllByAccount(any(), any(), any(), any()))
                .thenReturn(java.util.List.of());

        widgetService.getWidgetData(widgetId, userId);

        verify(txRepo).categoryBreakdownAllByAccount(userId,
                java.time.LocalDate.of(2019, 3, 1),
                java.time.LocalDate.of(2019, 9, 30),
                null);
    }

    @Test
    void previewWidget_withCustomRangeAndAccount_routesCorrectly() {
        UUID userId = UUID.randomUUID();
        UUID accountId = UUID.randomUUID();
        WidgetDto.PreviewRequest req = new WidgetDto.PreviewRequest(
                DashboardWidget.WidgetType.PIE,
                DashboardWidget.FilterType.ALL,
                null,
                DashboardWidget.Metric.SPEND,
                6,
                "#6366f1",
                accountId,
                java.time.LocalDate.of(2023, 1, 1),
                java.time.LocalDate.of(2023, 12, 31));
        when(txRepo.latestTransactionDate(userId)).thenReturn(java.time.LocalDate.of(2026, 4, 1));
        when(txRepo.categoryBreakdownAllByAccount(any(), any(), any(), any()))
                .thenReturn(java.util.List.of());

        widgetService.previewWidget(userId, req);

        verify(txRepo).categoryBreakdownAllByAccount(userId,
                java.time.LocalDate.of(2023, 1, 1),
                java.time.LocalDate.of(2023, 12, 31),
                accountId);
    }

    @Test
    void createWidget_withCustomToOnly_throwsBadRequest() {
        UUID userId = UUID.randomUUID();
        UUID dashboardId = UUID.randomUUID();
        WidgetDto.CreateRequest req = new WidgetDto.CreateRequest(
                "Bad", DashboardWidget.WidgetType.PIE, DashboardWidget.FilterType.ALL, null,
                DashboardWidget.Metric.SPEND, 6, "#6366f1",
                null,
                null,                                       // customFrom = null
                java.time.LocalDate.of(2020, 12, 31));      // customTo set without customFrom
        when(dashboardRepo.findByIdAndUserId(dashboardId, userId))
                .thenReturn(java.util.Optional.of(Dashboard.builder().id(dashboardId).build()));

        assertThatThrownBy(() -> widgetService.createWidget(dashboardId, userId, req))
                .isInstanceOf(org.springframework.web.server.ResponseStatusException.class)
                .hasMessageContaining("400");
    }

    @Test
    void createWidget_withCustomFromAfterCustomTo_throwsBadRequest() {
        UUID userId = UUID.randomUUID();
        UUID dashboardId = UUID.randomUUID();
        WidgetDto.CreateRequest req = new WidgetDto.CreateRequest(
                "Bad", DashboardWidget.WidgetType.PIE, DashboardWidget.FilterType.ALL, null,
                DashboardWidget.Metric.SPEND, 6, "#6366f1",
                null,
                java.time.LocalDate.of(2020, 12, 31),
                java.time.LocalDate.of(2020, 1, 1));   // to before from
        when(dashboardRepo.findByIdAndUserId(dashboardId, userId))
                .thenReturn(java.util.Optional.of(Dashboard.builder().id(dashboardId).build()));

        assertThatThrownBy(() -> widgetService.createWidget(dashboardId, userId, req))
                .isInstanceOf(org.springframework.web.server.ResponseStatusException.class)
                .hasMessageContaining("400");
    }
```

Add the missing imports to the test file's import block (top of file):

```java
import com.omprakashgautam.homelab.spends.model.BankAccount;
import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.mockito.ArgumentMatchers.eq;
import static org.mockito.ArgumentMatchers.isNull;
```

(`assertThat`, `any`, `verify`, `when` should already be imported.)

- [ ] **Step 2: Run tests — verify compile failures**

Run: `mvn -f f:/Development/home-lab/spends/backend/pom.xml test -Dtest=WidgetServiceTest`

Expected: compile failures because (a) `WidgetResponse` constructor changed (Task 2), (b) `WidgetDto.PreviewRequest` constructor changed (Task 2), (c) `getCustomFrom`/`getCustomTo`/`getAccount` don't exist on the entity until Task 2 changes apply, (d) the `categoryBreakdownAllByAccount` method doesn't exist (Task 3 already added it). Confirm those failures appear before moving on.

- [ ] **Step 3: Update WidgetService — time-window logic + route through ByAccount**

In `backend/src/main/java/com/omprakashgautam/homelab/spends/service/WidgetService.java`, replace the `getWidgetData` method (around line 92):

```java
    @Transactional(readOnly = true)
    public WidgetDto.WidgetData getWidgetData(UUID id, UUID userId) {
        DashboardWidget widget = getOwned(id, userId);
        LocalDate anchor = txRepo.latestTransactionDate(userId);
        if (anchor == null && widget.getCustomFrom() == null) return emptyData(widget);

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

        return switch (widget.getWidgetType()) {
            case PIE, BAR -> buildSliceData(widget, userId, from, to);
            case LINE     -> buildLineData(widget, userId, from, to);
            case STAT     -> buildStatData(widget, userId, from, to);
        };
    }
```

Replace `previewWidget` (around line 109):

```java
    @Transactional(readOnly = true)
    public WidgetDto.WidgetData previewWidget(UUID userId, WidgetDto.PreviewRequest req) {
        LocalDate anchor = txRepo.latestTransactionDate(userId);
        DashboardWidget tmp = buildTempWidget(req);
        if (anchor == null && tmp.getCustomFrom() == null) return emptyData(tmp);

        LocalDate from, to;
        if (tmp.getCustomFrom() != null) {
            from = tmp.getCustomFrom();
            to   = tmp.getCustomTo() != null ? tmp.getCustomTo() : LocalDate.now();
        } else if (tmp.getPeriodMonths() == 0) {
            from = LocalDate.of(2000, 1, 1);
            to   = anchor;
        } else {
            from = anchor.minusMonths(tmp.getPeriodMonths()).withDayOfMonth(1);
            to   = anchor;
        }

        return switch (req.widgetType()) {
            case PIE, BAR -> buildSliceData(tmp, userId, from, to);
            case LINE     -> buildLineData(tmp, userId, from, to);
            case STAT     -> buildStatData(tmp, userId, from, to);
        };
    }
```

Replace `buildTempWidget` (around line 126) so the temp widget carries the new fields:

```java
    private DashboardWidget buildTempWidget(WidgetDto.PreviewRequest req) {
        BankAccount account = req.accountId() != null
                ? BankAccount.builder().id(req.accountId()).build()
                : null;
        return DashboardWidget.builder()
                .widgetType(req.widgetType())
                .filterType(req.filterType() != null ? req.filterType() : FilterType.ALL)
                .filterValue(req.filterValue())
                .metric(req.metric() != null ? req.metric() : DashboardWidget.Metric.SPEND)
                .periodMonths(req.periodMonths())
                .color(req.color() != null ? req.color() : "#6366f1")
                .account(account)
                .customFrom(req.customFrom())
                .customTo(req.customTo())
                .build();
    }
```

Replace `fetchBreakdown` (around line 191):

```java
    private List<Object[]> fetchBreakdown(DashboardWidget w, UUID userId,
                                           LocalDate from, LocalDate to) {
        DashboardWidget.Metric metric = w.getMetric() != null ? w.getMetric() : DashboardWidget.Metric.SPEND;
        UUID accountId = w.getAccount() != null ? w.getAccount().getId() : null;
        return switch (w.getFilterType()) {
            case ALL -> switch (metric) {
                case SPEND  -> txRepo.categoryBreakdownAllByAccount(userId, from, to, accountId);
                case INCOME -> txRepo.categoryBreakdownAllIncomeByAccount(userId, from, to, accountId);
                case COUNT  -> txRepo.categoryBreakdownAllCountByAccount(userId, from, to, accountId);
            };
            case CATEGORY -> {
                Set<UUID> ids = expandCategorySubtree(w.getFilterValue());
                if (ids.isEmpty()) yield List.of();
                yield switch (metric) {
                    case SPEND  -> txRepo.categoryBreakdownForIdsByAccount(userId, from, to, ids, accountId);
                    case INCOME -> txRepo.categoryBreakdownForIdsIncomeByAccount(userId, from, to, ids, accountId);
                    case COUNT  -> txRepo.categoryBreakdownForIdsCountByAccount(userId, from, to, ids, accountId);
                };
            }
            case TAG -> {
                BigDecimal total = accountId != null
                        ? txRepo.sumWithdrawalsFiltered(userId, from, to, accountId)
                        : txRepo.sumWithdrawals(userId, from, to);
                String tag = w.getFilterValue() != null ? w.getFilterValue() : "tag";
                yield Collections.singletonList(new Object[]{ null, tag, w.getColor(), total });
            }
        };
    }
```

Replace `fetchMonthlyTrend` (around line 218):

```java
    private List<Object[]> fetchMonthlyTrend(DashboardWidget w, UUID userId,
                                              LocalDate from, LocalDate to) {
        UUID accountId = w.getAccount() != null ? w.getAccount().getId() : null;
        return switch (w.getFilterType()) {
            case ALL, TAG -> txRepo.monthlyTrendAllByAccount(userId, from, to, accountId);
            case CATEGORY -> {
                Set<UUID> ids = expandCategorySubtree(w.getFilterValue());
                yield ids.isEmpty() ? List.of() : txRepo.monthlyTrendForIdsByAccount(userId, from, to, ids, accountId);
            }
        };
    }
```

Replace `fetchTotalSpend` (around line 230):

```java
    private BigDecimal fetchTotalSpend(DashboardWidget w, UUID userId,
                                        LocalDate from, LocalDate to) {
        UUID accountId = w.getAccount() != null ? w.getAccount().getId() : null;
        if (w.getFilterType() == FilterType.CATEGORY) {
            Set<UUID> ids = expandCategorySubtree(w.getFilterValue());
            if (ids.isEmpty()) return BigDecimal.ZERO;
            return txRepo.categoryBreakdownForIdsByAccount(userId, from, to, ids, accountId).stream()
                    .map(r -> (BigDecimal) r[3])
                    .reduce(BigDecimal.ZERO, BigDecimal::add);
        }
        return accountId != null
                ? txRepo.sumWithdrawalsFiltered(userId, from, to, accountId)
                : txRepo.sumWithdrawals(userId, from, to);
    }
```

Replace `buildStatData` (around line 177) — INCOME/COUNT branches need accountId branching:

```java
    private WidgetDto.WidgetData buildStatData(DashboardWidget w, UUID userId,
                                                LocalDate from, LocalDate to) {
        UUID accountId = w.getAccount() != null ? w.getAccount().getId() : null;
        BigDecimal value = switch (w.getMetric()) {
            case SPEND  -> fetchTotalSpend(w, userId, from, to);
            case INCOME -> accountId != null
                    ? txRepo.sumDepositsFiltered(userId, from, to, accountId)
                    : txRepo.sumDeposits(userId, from, to);
            case COUNT  -> accountId != null
                    ? BigDecimal.valueOf(txRepo.countInPeriodFiltered(userId, from, to, accountId))
                    : BigDecimal.valueOf(txRepo.countInPeriod(userId, from, to));
        };
        String label = w.getMetric().name().toLowerCase();
        return new WidgetDto.WidgetData(w.getWidgetType(), w.getMetric(), null, null,
                new WidgetDto.StatData(value, label));
    }
```

Update `createWidget` (around line 44) to thread the new fields and validate, and add a private validation helper:

```java
    @Transactional
    public WidgetDto.WidgetResponse createWidget(UUID dashboardId, UUID userId, WidgetDto.CreateRequest req) {
        Dashboard dashboard = verifyDashboardOwnership(dashboardId, userId);
        validateCustomRange(req.customFrom(), req.customTo());
        User user = userRepo.findById(userId)
                .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND));
        BankAccount account = req.accountId() != null
                ? BankAccount.builder().id(req.accountId()).build()
                : null;
        int nextPos = Objects.requireNonNullElse(widgetRepo.findMaxPositionInDashboard(dashboardId), -1) + 1;
        DashboardWidget widget = DashboardWidget.builder()
                .user(user)
                .dashboard(dashboard)
                .title(req.title())
                .widgetType(req.widgetType())
                .filterType(req.filterType())
                .filterValue(req.filterValue())
                .metric(req.metric())
                .periodMonths(req.periodMonths())
                .color(req.color())
                .position(nextPos)
                .account(account)
                .customFrom(req.customFrom())
                .customTo(req.customTo())
                .build();
        return toResponse(widgetRepo.save(widget));
    }
```

Update `updateWidget` (around line 64) — same shape:

```java
    @Transactional
    public WidgetDto.WidgetResponse updateWidget(UUID id, UUID userId, WidgetDto.UpdateRequest req) {
        validateCustomRange(req.customFrom(), req.customTo());
        DashboardWidget widget = getOwned(id, userId);
        widget.setTitle(req.title());
        widget.setWidgetType(req.widgetType());
        widget.setFilterType(req.filterType());
        widget.setFilterValue(req.filterValue());
        widget.setMetric(req.metric());
        widget.setPeriodMonths(req.periodMonths());
        widget.setColor(req.color());
        widget.setAccount(req.accountId() != null
                ? BankAccount.builder().id(req.accountId()).build()
                : null);
        widget.setCustomFrom(req.customFrom());
        widget.setCustomTo(req.customTo());
        return toResponse(widgetRepo.save(widget));
    }
```

Add the validation helper as a new private method anywhere in the class:

```java
    private void validateCustomRange(LocalDate from, LocalDate to) {
        if (to != null && from == null) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST,
                    "customTo requires customFrom");
        }
        if (from != null && to != null && from.isAfter(to)) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST,
                    "customFrom must be on or before customTo");
        }
    }
```

Update `previewWidget` to validate too — add at the very top of that method (before `LocalDate anchor = ...`):

```java
        validateCustomRange(req.customFrom(), req.customTo());
```

Update `toResponse` (around line 264) to include the new fields:

```java
    private WidgetDto.WidgetResponse toResponse(DashboardWidget w) {
        return new WidgetDto.WidgetResponse(
                w.getId(),
                w.getDashboard() != null ? w.getDashboard().getId() : null,
                w.getTitle(), w.getWidgetType(),
                w.getFilterType(), w.getFilterValue(), w.getMetric(),
                w.getPeriodMonths(), w.getColor(), w.getPosition(),
                w.getAccount() != null ? w.getAccount().getId() : null,
                w.getCustomFrom(),
                w.getCustomTo());
    }
```

Add `BankAccount` to imports at top of `WidgetService.java`:

```java
import com.omprakashgautam.homelab.spends.model.BankAccount;
```

- [ ] **Step 4: Update WidgetControllerTest for changed WidgetResponse / UpdateRequest constructors**

The existing `WidgetControllerTest` test at line 51 calls `new WidgetDto.UpdateRequest("Updated Title", WidgetType.LINE, FilterType.ALL, null, Metric.INCOME, 12, "#36a2eb")` and `new WidgetDto.WidgetResponse(widgetId, dashboardId, "Updated Title", WidgetType.LINE, FilterType.ALL, null, Metric.INCOME, 12, "#36a2eb", 0)`.

Both constructors now require trailing `null, null, null` (accountId, customFrom, customTo).

In `backend/src/test/java/.../controller/WidgetControllerTest.java`, replace ALL `new WidgetDto.UpdateRequest(...)` calls — append `, null, null, null` before the closing `)`. Same for ALL `new WidgetDto.WidgetResponse(...)` calls — append `, null, null, null`. Same for any `new WidgetDto.PreviewRequest(...)` and `new WidgetDto.CreateRequest(...)` calls in this file.

(Use grep to find all sites: `grep -n "WidgetDto\.\(UpdateRequest\|WidgetResponse\|PreviewRequest\|CreateRequest\)" backend/src/test/java/.../controller/WidgetControllerTest.java`. Update each by appending the three nulls.)

- [ ] **Step 5: Run all tests — verify everything compiles and passes**

Run: `mvn -f f:/Development/home-lab/spends/backend/pom.xml test`

Expected: BUILD SUCCESS. The 7 new tests pass; all 118 existing tests still pass (now 125 total).

If any test fails, fix the failure before committing — don't proceed.

- [ ] **Step 6: Commit Tasks 1–4 together**

Tasks 1, 2, 3, 4 must be committed together because they depend on each other (entity → DTO → repo → service). Since Task 1's commit was already separate (migration only, doesn't break compile), this commit covers Tasks 2, 3, 4.

```powershell
git -C f:/Development/home-lab/spends add backend/src/main/java/com/omprakashgautam/homelab/spends/model/DashboardWidget.java backend/src/main/java/com/omprakashgautam/homelab/spends/dto/WidgetDto.java backend/src/main/java/com/omprakashgautam/homelab/spends/repository/TransactionRepository.java backend/src/main/java/com/omprakashgautam/homelab/spends/service/WidgetService.java backend/src/test/java/com/omprakashgautam/homelab/spends/service/WidgetServiceTest.java backend/src/test/java/com/omprakashgautam/homelab/spends/controller/WidgetControllerTest.java
git -C f:/Development/home-lab/spends commit -m "feat(widgets): add account and custom date range filters to backend"
```

---

## Task 5: Frontend API client — add 3 new fields

**Files:**
- Modify: `frontend/src/api/widgets.ts`

- [ ] **Step 1: Add fields to all four interfaces**

In `frontend/src/api/widgets.ts`, update each interface to add the three new optional fields:

```typescript
export interface Widget {
  id: string
  dashboardId: string
  title: string
  widgetType: WidgetType
  filterType: FilterType
  filterValue: string | null
  metric: Metric
  periodMonths: number
  color: string
  position: number
  accountId: string | null
  customFrom: string | null    // ISO date YYYY-MM-DD
  customTo: string | null
}

export interface CreateWidgetRequest {
  title: string
  widgetType: WidgetType
  filterType: FilterType
  filterValue?: string
  metric: Metric
  periodMonths: number
  color: string
  accountId?: string
  customFrom?: string
  customTo?: string
}

export interface UpdateWidgetRequest {
  title: string
  widgetType: WidgetType
  filterType: FilterType
  filterValue?: string
  metric: Metric
  periodMonths: number
  color: string
  accountId?: string
  customFrom?: string
  customTo?: string
}

export interface PreviewRequest {
  widgetType: WidgetType
  filterType: FilterType
  filterValue?: string
  metric: Metric
  periodMonths: number
  color: string
  accountId?: string
  customFrom?: string
  customTo?: string
}
```

- [ ] **Step 2: No commit yet — bundle with Tasks 6 and 7**

---

## Task 6: WidgetForm — Account dropdown + Custom date range popover

**Files:**
- Modify: `frontend/src/components/WidgetForm.tsx`

- [ ] **Step 1: Add state and bank-accounts query**

At the top of `WidgetForm.tsx`, update the imports section. Add to the existing import line that pulls from `'../api/widgets'`:

```typescript
import {
  previewWidget,
  type CreateWidgetRequest, type FilterType, type Metric,
  type Widget, type WidgetData, type WidgetType, type UpdateWidgetRequest,
} from '../api/widgets'
import { getBankAccounts } from '../api/bankAccounts'
```

Inside the `WidgetForm` component (after the existing `const [color, ...] = useState(...)` line around line 58), add three new state declarations:

```typescript
  const [accountId, setAccountId] = useState(existing?.accountId ?? '')
  const [customFrom, setCustomFrom] = useState(existing?.customFrom ?? '')
  const [customTo, setCustomTo] = useState(existing?.customTo ?? '')
  const [customPopoverOpen, setCustomPopoverOpen] = useState(false)
  const [customError, setCustomError] = useState<string | null>(null)
```

Add the bank-accounts query immediately after the existing categories query (around line 67):

```typescript
  const { data: accounts = [] } = useQuery({
    queryKey: ['bank-accounts'],
    queryFn: getBankAccounts,
    staleTime: Infinity,
  })
```

- [ ] **Step 2: Update `runPreview` and the auto-refresh effect to include the new fields**

Replace the existing `runPreview` function (around line 73):

```typescript
  async function runPreview(wt: WidgetType, ft: FilterType, fv: string, m: Metric, pm: number, c: string,
                            acc: string, cf: string, ct: string) {
    setPreviewLoading(true)
    setPreviewError(null)
    try {
      const result = await previewWidget({
        widgetType: wt,
        filterType: ft,
        filterValue: ft !== 'ALL' ? fv || undefined : undefined,
        metric: m,
        periodMonths: pm,
        color: c,
        accountId: acc || undefined,
        customFrom: cf || undefined,
        customTo: ct || undefined,
      })
      setPreviewData(result)
    } catch {
      setPreviewError('Failed to load preview')
    } finally {
      setPreviewLoading(false)
    }
  }
```

Update the debounced auto-refresh effect (around line 94):

```typescript
  useEffect(() => {
    if (debounceRef.current) clearTimeout(debounceRef.current)
    debounceRef.current = setTimeout(() => {
      runPreview(previewWidgetType, filterType, filterValue, metric, periodMonths, color, accountId, customFrom, customTo)
    }, 600)
    return () => { if (debounceRef.current) clearTimeout(debounceRef.current) }
  // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [previewWidgetType, filterType, filterValue, metric, periodMonths, color, accountId, customFrom, customTo])
```

Update the manual refresh button onClick (search for `onClick={() => runPreview(previewWidgetType,` around line 279) — pass the same three new args:

```jsx
                  onClick={() => runPreview(previewWidgetType, filterType, filterValue, metric, periodMonths, color, accountId, customFrom, customTo)}
```

Update the retry button onClick the same way (around line 316).

- [ ] **Step 3: Update `handleSubmit` for the new fields and pre-validation**

Replace the existing `handleSubmit` function (around line 109):

```typescript
  function handleSubmit(e: React.FormEvent) {
    e.preventDefault()
    setCustomError(null)
    if (customTo && !customFrom) {
      setCustomError('Set a "From" date to use a custom range')
      return
    }
    if (customFrom && customTo && customFrom > customTo) {
      setCustomError('"From" must be on or before "To"')
      return
    }
    onSave({
      title,
      widgetType,
      filterType,
      filterValue: filterType !== 'ALL' ? filterValue || undefined : undefined,
      metric,
      periodMonths,
      color,
      accountId: accountId || undefined,
      customFrom: customFrom || undefined,
      customTo: customTo || undefined,
    })
  }
```

- [ ] **Step 4: Add the Account dropdown to the form (between Filter and Period sections)**

Find the `{/* Period */}` block (around line 230). Immediately above it, add the Account section (conditional on `accounts.length > 1`):

```jsx
            {/* Account */}
            {accounts.length > 1 && (
              <div>
                <label className="block text-xs font-medium text-gray-500 dark:text-gray-400 uppercase tracking-wide mb-1.5">Account</label>
                <select
                  value={accountId}
                  onChange={e => setAccountId(e.target.value)}
                  className="w-full border border-gray-300 dark:border-gray-600 rounded-lg px-3 py-2 text-sm bg-white dark:bg-gray-700 text-gray-900 dark:text-white"
                >
                  <option value="">All accounts</option>
                  {accounts.map(a => (
                    <option key={a.id} value={a.id}>{a.bankName} {a.accountNumberMasked ?? ''}</option>
                  ))}
                </select>
              </div>
            )}
```

- [ ] **Step 5: Replace the Period pill row with one that includes a Custom pill**

Find the Period section (around line 230 — `<label>Period</label>`). Replace the entire `<div className="flex gap-1.5">` block (lines ~232-247) with:

```jsx
              <div className="flex gap-1.5 flex-wrap relative">
                {PERIOD_PRESETS.map(p => (
                  <button
                    key={p.value}
                    type="button"
                    onClick={() => {
                      setPeriodMonths(p.value)
                      setCustomFrom('')
                      setCustomTo('')
                      setCustomPopoverOpen(false)
                    }}
                    className={`flex-1 min-w-[40px] py-1.5 text-xs rounded-lg border font-medium transition-colors ${
                      !customFrom && periodMonths === p.value
                        ? 'border-indigo-500 bg-indigo-50 dark:bg-indigo-950 text-indigo-700 dark:text-indigo-300'
                        : 'border-gray-200 dark:border-gray-600 text-gray-600 dark:text-gray-400 hover:border-gray-300'
                    }`}
                  >
                    {p.label}
                  </button>
                ))}
                <button
                  type="button"
                  onClick={() => setCustomPopoverOpen(!customPopoverOpen)}
                  className={`flex-1 min-w-[80px] py-1.5 text-xs rounded-lg border font-medium transition-colors ${
                    customFrom
                      ? 'border-indigo-500 bg-indigo-50 dark:bg-indigo-950 text-indigo-700 dark:text-indigo-300'
                      : 'border-gray-200 dark:border-gray-600 text-gray-600 dark:text-gray-400 hover:border-gray-300'
                  }`}
                >
                  {customFrom
                    ? `${customFrom} → ${customTo || 'today'}`
                    : 'Custom ▾'}
                </button>

                {customPopoverOpen && (
                  <div className="absolute top-full left-0 right-0 mt-2 z-10 p-3 bg-white dark:bg-gray-700 border border-gray-300 dark:border-gray-600 rounded-lg shadow-lg space-y-2">
                    <div>
                      <label className="block text-[10px] font-medium text-gray-500 dark:text-gray-400 uppercase mb-1">From</label>
                      <input
                        type="date"
                        value={customFrom}
                        onChange={e => setCustomFrom(e.target.value)}
                        className="w-full border border-gray-300 dark:border-gray-600 rounded px-2 py-1 text-xs bg-white dark:bg-gray-800 text-gray-900 dark:text-white"
                      />
                    </div>
                    <div>
                      <label className="block text-[10px] font-medium text-gray-500 dark:text-gray-400 uppercase mb-1">To (optional, defaults to today)</label>
                      <input
                        type="date"
                        value={customTo}
                        onChange={e => setCustomTo(e.target.value)}
                        className="w-full border border-gray-300 dark:border-gray-600 rounded px-2 py-1 text-xs bg-white dark:bg-gray-800 text-gray-900 dark:text-white"
                      />
                    </div>
                    <div className="flex gap-2 pt-1">
                      <button
                        type="button"
                        onClick={() => { setCustomFrom(''); setCustomTo(''); setCustomPopoverOpen(false) }}
                        className="flex-1 py-1 text-xs border border-gray-300 dark:border-gray-600 rounded hover:bg-gray-50 dark:hover:bg-gray-600"
                      >
                        Clear
                      </button>
                      <button
                        type="button"
                        disabled={!customFrom}
                        onClick={() => setCustomPopoverOpen(false)}
                        className="flex-1 py-1 text-xs bg-indigo-600 hover:bg-indigo-700 disabled:bg-gray-300 dark:disabled:bg-gray-600 text-white rounded"
                      >
                        Apply
                      </button>
                    </div>
                  </div>
                )}
              </div>
```

- [ ] **Step 6: Show inline custom-range error below the form footer**

Find the form footer's "Add widget" button (around line 357). Above the footer (just inside the `</form>` close, but the form has no enclosing visual wrapper — instead add between the form's last field "Color" block and the form closing tag, around line 267):

Find `</form>` after the Color section. Immediately above it, add:

```jsx
            {customError && (
              <div className="text-xs text-red-500">{customError}</div>
            )}
```

- [ ] **Step 7: No commit yet — bundle with Task 7**

---

## Task 7: DashboardDetailPage — badge updates

**Files:**
- Modify: `frontend/src/pages/DashboardDetailPage.tsx`

- [ ] **Step 1: Update the badges row to show date range and account chips**

Find the badge row (around line 56–68 — the `<div className="mt-2 flex gap-1.5 flex-wrap">` block). Replace the entire block with:

```jsx
      <div className="mt-2 flex gap-1.5 flex-wrap">
        <span className="text-xs px-2 py-0.5 rounded-full bg-gray-100 dark:bg-gray-700 text-gray-500 dark:text-gray-400">
          {widget.widgetType}
        </span>
        <span className="text-xs px-2 py-0.5 rounded-full bg-gray-100 dark:bg-gray-700 text-gray-500 dark:text-gray-400">
          {widget.customFrom
            ? `${widget.customFrom} → ${widget.customTo || 'today'}`
            : widget.periodMonths === 0
              ? 'All time'
              : `${widget.periodMonths}m`}
        </span>
        {widget.filterType !== 'ALL' && (
          <span className="text-xs px-2 py-0.5 rounded-full bg-indigo-100 dark:bg-indigo-950 text-indigo-600 dark:text-indigo-300">
            {widget.filterType}
          </span>
        )}
        {widget.accountId && (
          <span className="text-xs px-2 py-0.5 rounded-full bg-blue-100 dark:bg-blue-950 text-blue-600 dark:text-blue-300">
            account
          </span>
        )}
      </div>
```

(For now we render a simple "account" pill; lookup of the account name/masked number would require fetching `bank-accounts` in this component, which is YAGNI — the user knows which account they picked because they configured the widget. Can enhance later if requested.)

- [ ] **Step 2: Build the frontend to verify type-checking**

Run: `npm --prefix f:/Development/home-lab/spends/frontend run build`

Expected: BUILD SUCCESS. New optional fields type-check cleanly.

- [ ] **Step 3: Commit Tasks 5, 6, and 7 together**

```powershell
git -C f:/Development/home-lab/spends add frontend/src/api/widgets.ts frontend/src/components/WidgetForm.tsx frontend/src/pages/DashboardDetailPage.tsx
git -C f:/Development/home-lab/spends commit -m "feat(widgets): add account dropdown and Custom date range pill to WidgetForm"
```

---

## Task 8: Manual smoke test

The project has no frontend test harness. Verify end-to-end through the dev server.

- [ ] **Step 1: Start the dev environment**

Run from `f:/Development/home-lab/spends`:

```powershell
.\dev-start.ps1
```

Wait for the browser to open and log in. Migration 023 will run on backend startup (Liquibase).

- [ ] **Step 2: Verify migration applied**

Open a Postgres shell or use kubectl exec on the db pod and run:

```sql
\d dashboard_widget
```

Expected: `account_id` (uuid, nullable), `custom_from` (date, nullable), `custom_to` (date, nullable), and a CHECK constraint named `dashboard_widget_custom_range_chk`. If the migration didn't apply, check Liquibase logs in the backend pod.

- [ ] **Step 3: Verify Account dropdown appears only when applicable**

Navigate to `/dashboards/{any-dashboard-id}` and click "Add Widget".

If you have only one bank account: confirm there's no "Account" section in the form.

If you have more than one bank account: confirm the dropdown appears between "Filter" and "Period" with "All accounts" + each account.

- [ ] **Step 4: Verify Custom date range UI**

In the Add Widget form, find the Period row. Click "Custom ▾".

Expected: a popover opens below with two date inputs (From, To), Clear and Apply buttons. Apply is disabled until From is set.

Pick a from-date (e.g., 2020-01-01), leave To empty, click Apply. Confirm:
- Popover closes
- Custom pill now shows "2020-01-01 → today"
- Preview chart refreshes with data from that range

Pick a to-date too, click Apply. Confirm:
- Pill shows "2020-01-01 → 2020-12-31" (or whatever you picked)
- Preview reflects the narrower window

Click any other period pill (e.g., "6m"). Confirm:
- Custom pill resets to "Custom ▾"
- customFrom and customTo cleared

- [ ] **Step 5: Verify validation errors**

Open Custom popover, set To without From, click Apply (which won't fire since Apply is disabled). Then try to submit the form anyway by typing into the To input directly (or use browser devtools to remove the disabled attribute).

Submit the form. Expected: red inline error "Set a 'From' date to use a custom range".

Set both From and To with From after To, submit. Expected: red inline error "'From' must be on or before 'To'".

- [ ] **Step 6: Verify combined account + date range**

Save a widget with both an Account picked AND a custom date range. Confirm:
- The card shows three pills: chart-type, date range, account
- The data reflects both filters (only that account, only that date range)

- [ ] **Step 7: Verify backend validation rejects bad input**

In a terminal, with the dev server running, try:

```powershell
curl -X POST -H "Content-Type: application/json" -H "Authorization: Bearer <jwt>" `
  -d '{"title":"X","widgetType":"PIE","filterType":"ALL","metric":"SPEND","periodMonths":6,"color":"#6366f1","customTo":"2020-01-01"}' `
  http://localhost:8080/api/dashboards/{dashboardId}/widgets
```

Expected: HTTP 400 with body containing "customTo requires customFrom".

- [ ] **Step 8: Verify existing widgets unchanged**

Visit any pre-existing widget. Confirm:
- It renders identically to before (same period, same data)
- Edit it without touching the new fields, save — still renders identically

- [ ] **Step 9: Stop the dev server**

```powershell
.\dev-start.ps1 -Stop
```

- [ ] **Step 10: No commit needed for manual verification**

If any smoke step failed, stop and triage before declaring done.

---

## Acceptance criteria (recap from spec)

- ✅ Account dropdown shown only when accounts > 1
- ✅ Custom date range overrides periodMonths when customFrom is set
- ✅ customTo defaults to LocalDate.now() when null
- ✅ Validation: customTo without customFrom → 400; customFrom > customTo → 400
- ✅ Account + custom range combine freely
- ✅ Existing widgets unchanged (all new fields default to null)
- ✅ Account deletion sets account_id to null on referencing widgets (graceful)
- ✅ All existing backend tests still pass; 7 new tests pass
- ✅ Frontend type-checks and builds
