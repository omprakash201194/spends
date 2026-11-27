# Bank of Baroda Import Support — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add Bank of Baroda CSV statement import alongside existing ICICI XLS import, with a bank-selector dropdown on the Import page that gates the accepted file type and API endpoint.

**Architecture:** Extract shared `ParsedStatement`/`ParsedTransaction` records into a top-level class so both parsers can return the same types. `BobStatementParser` parses the BoB multi-column CSV format using Apache Commons CSV. `ImportService` exposes `importIciciFiles` and `importBobFiles` which share a private `importFilesWith` helper. `ImportController` adds a `/api/import/bob` endpoint. Frontend adds a bank dropdown; selecting ICICI shows `.xls/.xlsx` filter + calls `/import/icici`; selecting BoB shows `.csv` filter + calls `/import/bob`.

**Tech Stack:** Apache Commons CSV 1.11.0 (new), Spring Boot 3.3.4, React 18 + TypeScript, existing Axios client.

---

## BoB CSV Column Layout (0-indexed after Apache Commons CSV parsing)

```
Col  0 : TRAN DATE       (dd/MM/yyyy) — stored as transactionDate
Col  2 : VALUE DATE      (dd/MM/yyyy) — stored as valueDate
Col  4 : NARRATION       — stored as rawRemarks
Col  7 : CHQ.NO.         — stored as chequeNumber
Col  8 : WITHDRAWAL(DR)  — withdrawalAmount
Col 12 : DEPOSIT(CR)     — depositAmount
Col 14 : BALANCE(INR)    — balance; has " 1012.00Cr" format, strip non-numeric
```

Metadata rows (detected by content, not by fixed row index):
- `col[1]` contains `"Holder Name"` → parse name after `:`
- `col[0]` starts with `"Customer Id"` → `col[10]` = `"Account No:"`, `col[13]` = masked account number
- `col[0]` == `"TRAN DATE"` → next row is first transaction row

---

## File Structure

| Action | Path |
|--------|------|
| **Create** | `backend/src/main/java/com/omprakashgautam/homelab/spends/service/ParsedStatement.java` |
| **Modify** | `backend/src/main/java/com/omprakashgautam/homelab/spends/service/IciciStatementParser.java` |
| **Modify** | `backend/src/main/java/com/omprakashgautam/homelab/spends/service/ImportService.java` |
| **Create** | `backend/src/main/java/com/omprakashgautam/homelab/spends/service/BobStatementParser.java` |
| **Modify** | `backend/src/main/java/com/omprakashgautam/homelab/spends/controller/ImportController.java` |
| **Modify** | `backend/pom.xml` |
| **Create** | `backend/src/test/java/com/omprakashgautam/homelab/spends/service/BobStatementParserTest.java` |
| **Modify** | `backend/src/test/java/com/omprakashgautam/homelab/spends/service/ImportServiceTest.java` |
| **Modify** | `frontend/src/api/importStatements.ts` |
| **Modify** | `frontend/src/pages/ImportPage.tsx` |

---

## Task 1: Add Apache Commons CSV dependency

**Files:**
- Modify: `backend/pom.xml`

- [ ] **Step 1: Write the failing test** *(dependency validation — skip, verified at compile time)*

- [ ] **Step 2: Add the dependency**

In `backend/pom.xml`, inside `<dependencies>`, after the Apache POI block (around line 100):

```xml
<dependency>
    <groupId>org.apache.commons</groupId>
    <artifactId>commons-csv</artifactId>
    <version>1.11.0</version>
</dependency>
```

- [ ] **Step 3: Verify it resolves**

```bash
cd spends
mvn -f backend/pom.xml dependency:resolve -q
```

Expected: BUILD SUCCESS, no download errors.

- [ ] **Step 4: Commit**

```bash
git add backend/pom.xml
git commit -m "build: add Apache Commons CSV 1.11.0 for BoB statement parsing"
```

---

## Task 2: Extract shared ParsedStatement types

Currently `IciciStatementParser` has two inner records (`ParsedStatement`, `ParsedTransaction`) that `BobStatementParser` also needs. Extract them to a top-level class. Then update `IciciStatementParser` to use the top-level types.

**Files:**
- Create: `backend/src/main/java/com/omprakashgautam/homelab/spends/service/ParsedStatement.java`
- Modify: `backend/src/main/java/com/omprakashgautam/homelab/spends/service/IciciStatementParser.java`

- [ ] **Step 1: Create ParsedStatement.java**

```java
package com.omprakashgautam.homelab.spends.service;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.List;

public record ParsedStatement(
        String bankName,
        String accountNumberMasked,
        String accountHolderName,
        String accountType,
        List<ParsedTransaction> transactions
) {
    public record ParsedTransaction(
            LocalDate valueDate,
            LocalDate transactionDate,
            String chequeNumber,
            String rawRemarks,
            BigDecimal withdrawalAmount,
            BigDecimal depositAmount,
            BigDecimal balance
    ) {}
}
```

- [ ] **Step 2: Update IciciStatementParser to use top-level ParsedStatement**

Remove the two inner records from `IciciStatementParser` and update all references:

```java
package com.omprakashgautam.homelab.spends.service;

import lombok.extern.slf4j.Slf4j;
import org.apache.poi.hssf.usermodel.HSSFWorkbook;
import org.apache.poi.ss.usermodel.*;
import org.apache.poi.xssf.usermodel.XSSFWorkbook;
import org.springframework.stereotype.Component;
import org.springframework.web.multipart.MultipartFile;

import java.io.IOException;
import java.io.InputStream;
import java.math.BigDecimal;
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.util.ArrayList;
import java.util.List;

/**
 * Parses ICICI bank statement XLS files exported from internet banking.
 *
 * Actual column layout (0-indexed) — column 0 is always blank:
 *   0 – blank
 *   1 – S No.
 *   2 – Value Date        (dd/MM/yyyy)
 *   3 – Transaction Date  (dd/MM/yyyy)
 *   4 – Cheque Number
 *   5 – Transaction Remarks
 *   6 – Withdrawal Amount (INR)
 *   7 – Deposit Amount (INR)
 *   8 – Balance (INR)
 */
@Slf4j
@Component
public class IciciStatementParser {

    private static final int COL_VALUE_DATE = 2;
    private static final int COL_TX_DATE    = 3;
    private static final int COL_CHEQUE     = 4;
    private static final int COL_REMARKS    = 5;
    private static final int COL_WITHDRAWAL = 6;
    private static final int COL_DEPOSIT    = 7;
    private static final int COL_BALANCE    = 8;

    private static final List<DateTimeFormatter> DATE_FORMATS = List.of(
            DateTimeFormatter.ofPattern("dd/MM/yyyy"),
            DateTimeFormatter.ofPattern("d/MM/yyyy"),
            DateTimeFormatter.ofPattern("dd-MMM-yyyy"),
            DateTimeFormatter.ofPattern("d-MMM-yyyy"),
            DateTimeFormatter.ofPattern("dd-MM-yyyy"),
            DateTimeFormatter.ofPattern("yyyy-MM-dd")
    );

    public ParsedStatement parse(MultipartFile file) throws IOException {
        String filename = file.getOriginalFilename() == null ? "" : file.getOriginalFilename().toLowerCase();

        try (InputStream is = file.getInputStream();
             Workbook workbook = filename.endsWith(".xlsx")
                     ? new XSSFWorkbook(is)
                     : new HSSFWorkbook(is)) {

            Sheet sheet = workbook.getSheetAt(0);
            return parseSheet(sheet);
        }
    }

    private ParsedStatement parseSheet(Sheet sheet) {
        String accountNumber = null;
        String accountHolderName = null;

        for (int i = 0; i <= Math.min(15, sheet.getLastRowNum()); i++) {
            Row row = sheet.getRow(i);
            if (row == null) continue;

            String c1 = cellText(row, 1);
            String c3 = cellText(row, 3);

            if (c1.contains("Account Number") && !c3.isBlank()) {
                String[] parts = c3.split("-", 2);
                String rawAccNo = parts[0].replaceAll("[^0-9]", "").trim();
                accountNumber = maskAccountNumber(rawAccNo);
                if (parts.length > 1) {
                    accountHolderName = parts[1].trim();
                }
            }
        }

        int dataStartRow = detectDataStartRow(sheet);
        log.info("ICICI parser: data starts at row {} (0-based), account={}, holder={}",
                dataStartRow, accountNumber, accountHolderName);

        List<ParsedStatement.ParsedTransaction> transactions = new ArrayList<>();

        for (int i = dataStartRow; i <= sheet.getLastRowNum(); i++) {
            Row row = sheet.getRow(i);
            if (row == null) continue;

            if (isRowBlank(row)) {
                if (!transactions.isEmpty()) break;
                continue;
            }

            try {
                LocalDate valueDate       = parseDate(row, COL_VALUE_DATE);
                LocalDate transactionDate = parseDate(row, COL_TX_DATE);

                if (valueDate == null || transactionDate == null) {
                    log.debug("Skipping row {} — unparseable dates", i + 1);
                    continue;
                }

                String chequeNumber = cellText(row, COL_CHEQUE);
                String rawRemarks   = cellText(row, COL_REMARKS);
                BigDecimal withdrawal = parseMoney(row, COL_WITHDRAWAL);
                BigDecimal deposit    = parseMoney(row, COL_DEPOSIT);
                BigDecimal balance    = parseMoney(row, COL_BALANCE);

                transactions.add(new ParsedStatement.ParsedTransaction(
                        valueDate, transactionDate,
                        chequeNumber.isBlank() ? null : chequeNumber,
                        rawRemarks,
                        withdrawal, deposit, balance
                ));
            } catch (Exception e) {
                log.warn("Skipping row {} — parse error: {}", i + 1, e.getMessage());
            }
        }

        log.info("ICICI parser: parsed {} transactions", transactions.size());
        return new ParsedStatement(
                "ICICI Bank",
                accountNumber,
                accountHolderName,
                "Savings",
                transactions
        );
    }

    private int detectDataStartRow(Sheet sheet) {
        for (int i = 10; i <= Math.min(sheet.getLastRowNum(), 30); i++) {
            Row row = sheet.getRow(i);
            if (row == null) continue;
            LocalDate date = parseDate(row, COL_VALUE_DATE);
            if (date != null && date.getYear() >= 2000 && date.getYear() <= 2035) {
                return i;
            }
        }
        log.warn("Could not auto-detect data start row — falling back to index 13");
        return 13;
    }

    private boolean isRowBlank(Row row) {
        for (int c = 0; c <= COL_BALANCE; c++) {
            if (!cellText(row, c).isBlank()) return false;
        }
        return true;
    }

    private String cellText(Row row, int col) {
        Cell cell = row.getCell(col, Row.MissingCellPolicy.RETURN_BLANK_AS_NULL);
        if (cell == null) return "";
        return switch (cell.getCellType()) {
            case STRING  -> cell.getStringCellValue().trim();
            case NUMERIC -> {
                if (DateUtil.isCellDateFormatted(cell)) {
                    yield cell.getLocalDateTimeCellValue().toLocalDate().format(DATE_FORMATS.get(0));
                }
                double val = cell.getNumericCellValue();
                yield val == Math.floor(val) && !Double.isInfinite(val)
                        ? String.valueOf((long) val)
                        : String.valueOf(val);
            }
            case FORMULA -> {
                try { yield String.valueOf((long) cell.getNumericCellValue()); }
                catch (Exception e) { yield cell.getStringCellValue().trim(); }
            }
            default -> "";
        };
    }

    private LocalDate parseDate(Row row, int col) {
        Cell cell = row.getCell(col, Row.MissingCellPolicy.RETURN_BLANK_AS_NULL);
        if (cell == null) return null;

        if (cell.getCellType() == CellType.NUMERIC && DateUtil.isCellDateFormatted(cell)) {
            return cell.getLocalDateTimeCellValue().toLocalDate();
        }

        String text = cellText(row, col).trim();
        if (text.isBlank()) return null;

        for (DateTimeFormatter fmt : DATE_FORMATS) {
            try { return LocalDate.parse(text, fmt); }
            catch (DateTimeParseException ignored) {}
        }

        return null;
    }

    private BigDecimal parseMoney(Row row, int col) {
        Cell cell = row.getCell(col, Row.MissingCellPolicy.RETURN_BLANK_AS_NULL);
        if (cell == null) return BigDecimal.ZERO;
        try {
            if (cell.getCellType() == CellType.NUMERIC) {
                return BigDecimal.valueOf(cell.getNumericCellValue());
            }
            String text = cell.getStringCellValue().trim().replace(",", "");
            return text.isBlank() ? BigDecimal.ZERO : new BigDecimal(text);
        } catch (Exception e) {
            return BigDecimal.ZERO;
        }
    }

    private String maskAccountNumber(String raw) {
        if (raw == null || raw.isBlank()) return raw;
        if (raw.length() <= 4) return raw;
        return "X".repeat(raw.length() - 4) + raw.substring(raw.length() - 4);
    }
}
```

- [ ] **Step 3: Verify it compiles**

```bash
mvn -f backend/pom.xml compile -q
```

Expected: BUILD SUCCESS

- [ ] **Step 4: Commit**

```bash
git add backend/src/main/java/com/omprakashgautam/homelab/spends/service/ParsedStatement.java
git add backend/src/main/java/com/omprakashgautam/homelab/spends/service/IciciStatementParser.java
git commit -m "refactor: extract ParsedStatement to top-level class for multi-bank support"
```

---

## Task 3: Refactor ImportService to be parser-agnostic

`ImportService` currently hard-wires `IciciStatementParser` and has a public `importFiles` method. Rename to `importIciciFiles`, add `importBobFiles`, and extract the shared loop into `importFilesWith`.

**Files:**
- Modify: `backend/src/main/java/com/omprakashgautam/homelab/spends/service/ImportService.java`
- Modify: `backend/src/test/java/com/omprakashgautam/homelab/spends/service/ImportServiceTest.java`

- [ ] **Step 1: Write the failing test** (update ImportServiceTest to compile against new method names)

Replace the full content of `ImportServiceTest.java`:

```java
package com.omprakashgautam.homelab.spends.service;

import com.omprakashgautam.homelab.spends.dto.ImportBatchDto;
import com.omprakashgautam.homelab.spends.dto.ImportResultDto;
import com.omprakashgautam.homelab.spends.model.BankAccount;
import com.omprakashgautam.homelab.spends.model.Category;
import com.omprakashgautam.homelab.spends.model.ImportBatch;
import com.omprakashgautam.homelab.spends.repository.ImportBatchRepository;
import com.omprakashgautam.homelab.spends.repository.TransactionRepository;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InOrder;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import org.springframework.http.HttpStatus;
import org.springframework.mock.web.MockMultipartFile;
import org.springframework.web.multipart.MultipartFile;
import org.springframework.web.server.ResponseStatusException;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.List;
import java.util.UUID;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class ImportServiceTest {

    @Mock ImportBatchRepository importBatchRepository;
    @Mock TransactionRepository transactionRepository;
    @Mock IciciStatementParser iciciParser;
    @Mock BobStatementParser bobParser;
    @Mock BankAccountService bankAccountService;
    @Mock CategorizationService categorizationService;
    @Mock MerchantExtractor merchantExtractor;

    @InjectMocks ImportService importService;

    private static final UUID USER_ID  = UUID.randomUUID();
    private static final UUID BATCH_ID = UUID.randomUUID();

    private ImportBatch buildBatch(UUID id) {
        BankAccount acct = new BankAccount();
        acct.setId(UUID.randomUUID());
        acct.setBankName("ICICI");
        acct.setAccountNumberMasked("XXXX1234");
        return ImportBatch.builder()
                .id(id)
                .bankAccount(acct)
                .originalFilename("statement.xls")
                .importedAt(LocalDateTime.of(2026, 1, 15, 10, 0))
                .transactionCount(42)
                .duplicateCount(3)
                .build();
    }

    @Test
    void getHistory_returnsMappedBatchEntries() {
        ImportBatch batch = buildBatch(BATCH_ID);
        when(importBatchRepository.findByUserIdWithAccount(USER_ID)).thenReturn(List.of(batch));

        ImportBatchDto.HistoryResponse response = importService.getHistory(USER_ID);

        assertThat(response.batches()).hasSize(1);
        ImportBatchDto.BatchEntry entry = response.batches().get(0);
        assertThat(entry.id()).isEqualTo(BATCH_ID);
        assertThat(entry.filename()).isEqualTo("statement.xls");
        assertThat(entry.bankName()).isEqualTo("ICICI");
        assertThat(entry.transactionCount()).isEqualTo(42);
        assertThat(entry.duplicateCount()).isEqualTo(3);
    }

    @Test
    void getHistory_returnsEmptyListWhenNoBatches() {
        when(importBatchRepository.findByUserIdWithAccount(USER_ID)).thenReturn(List.of());

        ImportBatchDto.HistoryResponse response = importService.getHistory(USER_ID);

        assertThat(response.batches()).isEmpty();
    }

    @Test
    void deleteBatch_throwsNotFoundWhenBatchDoesNotBelongToUser() {
        when(importBatchRepository.existsByIdAndUserId(BATCH_ID, USER_ID)).thenReturn(false);

        assertThatThrownBy(() -> importService.deleteBatch(USER_ID, BATCH_ID))
                .isInstanceOf(ResponseStatusException.class)
                .satisfies(ex -> assertThat(((ResponseStatusException) ex).getStatusCode())
                        .isEqualTo(HttpStatus.NOT_FOUND));

        verify(importBatchRepository, never()).deleteById(any());
    }

    @Test
    void deleteBatch_deletesWhenBatchBelongsToUser() {
        when(importBatchRepository.existsByIdAndUserId(BATCH_ID, USER_ID)).thenReturn(true);

        importService.deleteBatch(USER_ID, BATCH_ID);

        verify(importBatchRepository).deleteById(BATCH_ID);
    }

    @Test
    void deleteAll_deletesTransactionsThenBatches() {
        InOrder order = inOrder(transactionRepository, importBatchRepository);

        importService.deleteAll(USER_ID);

        order.verify(transactionRepository).deleteAllByUserId(USER_ID);
        order.verify(importBatchRepository).deleteAllByUserId(USER_ID);
    }

    // ── Confidence score tests ─────────────────────────────────────────────────

    @Test
    void importIciciFiles_confidenceScore_twoCategorizeTwoMisc() throws Exception {
        BankAccount account = new BankAccount();
        account.setId(UUID.randomUUID());
        account.setBankName("ICICI");
        account.setAccountNumberMasked("XXXX5678");

        Category food = Category.builder().id(UUID.randomUUID()).name("Food & Dining").build();
        Category misc = Category.builder().id(UUID.randomUUID()).name("Miscellaneous").build();

        ParsedStatement.ParsedTransaction tx1 = new ParsedStatement.ParsedTransaction(
                LocalDate.of(2026, 1, 10), LocalDate.of(2026, 1, 10), null,
                "SWIGGY ORDER 123", BigDecimal.TEN, BigDecimal.ZERO, BigDecimal.valueOf(1000));
        ParsedStatement.ParsedTransaction tx2 = new ParsedStatement.ParsedTransaction(
                LocalDate.of(2026, 1, 11), LocalDate.of(2026, 1, 11), null,
                "ZOMATO DELIVERY", BigDecimal.TEN, BigDecimal.ZERO, BigDecimal.valueOf(990));
        ParsedStatement.ParsedTransaction tx3 = new ParsedStatement.ParsedTransaction(
                LocalDate.of(2026, 1, 12), LocalDate.of(2026, 1, 12), null,
                "UNKNOWN MERCHANT XYZ", BigDecimal.TEN, BigDecimal.ZERO, BigDecimal.valueOf(980));
        ParsedStatement.ParsedTransaction tx4 = new ParsedStatement.ParsedTransaction(
                LocalDate.of(2026, 1, 13), LocalDate.of(2026, 1, 13), null,
                "RANDOM PAYMENT ABC", BigDecimal.TEN, BigDecimal.ZERO, BigDecimal.valueOf(970));

        ParsedStatement statement = new ParsedStatement(
                "ICICI", "XXXX5678", "OMPRAKASH HARISH", "SAVINGS",
                List.of(tx1, tx2, tx3, tx4));

        MultipartFile file = new MockMultipartFile(
                "files", "statement.xls", "application/vnd.ms-excel", new byte[]{1, 2, 3});

        ImportBatch savedBatch = buildBatch(BATCH_ID);

        when(iciciParser.parse(file)).thenReturn(statement);
        when(bankAccountService.findOrCreate(any(), any(), any(), any())).thenReturn(account);
        when(importBatchRepository.save(any())).thenReturn(savedBatch);
        when(transactionRepository.existsByImportHash(any())).thenReturn(false);
        when(categorizationService.categorize(any(), eq("SWIGGY ORDER 123"))).thenReturn(food);
        when(categorizationService.categorize(any(), eq("ZOMATO DELIVERY"))).thenReturn(food);
        when(categorizationService.categorize(any(), eq("UNKNOWN MERCHANT XYZ"))).thenReturn(misc);
        when(categorizationService.categorize(any(), eq("RANDOM PAYMENT ABC"))).thenReturn(misc);
        when(merchantExtractor.extract(any())).thenReturn("Merchant");

        ImportResultDto.Response response = importService.importIciciFiles(USER_ID, List.of(file));

        assertThat(response.totalImported()).isEqualTo(4);
        ImportResultDto.FileSummary summary = response.files().get(0);
        assertThat(summary.categorized()).isEqualTo(2);
        assertThat(summary.misc()).isEqualTo(2);
        assertThat(summary.categorizationPct()).isEqualTo(50);
    }

    @Test
    void importIciciFiles_confidenceScore_allCategorized() throws Exception {
        BankAccount account = new BankAccount();
        account.setId(UUID.randomUUID());
        account.setBankName("ICICI");
        account.setAccountNumberMasked("XXXX9999");

        Category transport = Category.builder().id(UUID.randomUUID()).name("Transport").build();

        ParsedStatement.ParsedTransaction tx = new ParsedStatement.ParsedTransaction(
                LocalDate.of(2026, 2, 1), LocalDate.of(2026, 2, 1), null,
                "OLA CAB BOOKING", BigDecimal.TEN, BigDecimal.ZERO, BigDecimal.valueOf(500));

        ParsedStatement statement = new ParsedStatement(
                "ICICI", "XXXX9999", "OMPRAKASH HARISH", "SAVINGS", List.of(tx));

        MultipartFile file = new MockMultipartFile(
                "files", "statement2.xls", "application/vnd.ms-excel", new byte[]{1, 2, 3});

        ImportBatch savedBatch = buildBatch(BATCH_ID);

        when(iciciParser.parse(file)).thenReturn(statement);
        when(bankAccountService.findOrCreate(any(), any(), any(), any())).thenReturn(account);
        when(importBatchRepository.save(any())).thenReturn(savedBatch);
        when(transactionRepository.existsByImportHash(any())).thenReturn(false);
        when(categorizationService.categorize(any(), any())).thenReturn(transport);
        when(merchantExtractor.extract(any())).thenReturn("Ola");

        ImportResultDto.Response response = importService.importIciciFiles(USER_ID, List.of(file));

        ImportResultDto.FileSummary summary = response.files().get(0);
        assertThat(summary.categorized()).isEqualTo(1);
        assertThat(summary.misc()).isEqualTo(0);
        assertThat(summary.categorizationPct()).isEqualTo(100);
    }

    @Test
    void importIciciFiles_confidenceScore_zeroTransactions() throws Exception {
        BankAccount account = new BankAccount();
        account.setId(UUID.randomUUID());
        account.setBankName("ICICI");
        account.setAccountNumberMasked("XXXX0000");

        ParsedStatement statement = new ParsedStatement(
                "ICICI", "XXXX0000", "OMPRAKASH HARISH", "SAVINGS", List.of());

        MultipartFile file = new MockMultipartFile(
                "files", "empty.xls", "application/vnd.ms-excel", new byte[]{1, 2, 3});

        ImportBatch savedBatch = buildBatch(BATCH_ID);

        when(iciciParser.parse(file)).thenReturn(statement);
        when(bankAccountService.findOrCreate(any(), any(), any(), any())).thenReturn(account);
        when(importBatchRepository.save(any())).thenReturn(savedBatch);

        ImportResultDto.Response response = importService.importIciciFiles(USER_ID, List.of(file));

        ImportResultDto.FileSummary summary = response.files().get(0);
        assertThat(summary.categorized()).isEqualTo(0);
        assertThat(summary.misc()).isEqualTo(0);
        assertThat(summary.categorizationPct()).isEqualTo(0);
    }
}
```

- [ ] **Step 2: Run the test to verify it fails**

```bash
mvn -f backend/pom.xml test -pl . -Dtest=ImportServiceTest -q 2>&1 | tail -10
```

Expected: compilation error — `importIciciFiles` not found on `ImportService`.

- [ ] **Step 3: Refactor ImportService**

Replace the full content of `ImportService.java`:

```java
package com.omprakashgautam.homelab.spends.service;

import com.omprakashgautam.homelab.spends.dto.ImportBatchDto;
import com.omprakashgautam.homelab.spends.dto.ImportResultDto;
import com.omprakashgautam.homelab.spends.model.BankAccount;
import com.omprakashgautam.homelab.spends.model.Category;
import com.omprakashgautam.homelab.spends.model.ImportBatch;
import com.omprakashgautam.homelab.spends.model.Transaction;
import com.omprakashgautam.homelab.spends.repository.ImportBatchRepository;
import com.omprakashgautam.homelab.spends.repository.TransactionRepository;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpStatus;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.web.multipart.MultipartFile;
import org.springframework.web.server.ResponseStatusException;

import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.time.format.DateTimeFormatter;
import java.util.ArrayList;
import java.util.HexFormat;
import java.util.List;
import java.util.UUID;

@Slf4j
@Service
@RequiredArgsConstructor
public class ImportService {

    @FunctionalInterface
    interface StatementParserFn {
        ParsedStatement parse(MultipartFile file) throws Exception;
    }

    private final IciciStatementParser iciciParser;
    private final BobStatementParser bobParser;
    private final BankAccountService bankAccountService;
    private final CategorizationService categorizationService;
    private final MerchantExtractor merchantExtractor;
    private final TransactionRepository transactionRepository;
    private final ImportBatchRepository importBatchRepository;

    @Transactional
    public ImportResultDto.Response importIciciFiles(UUID userId, List<MultipartFile> files) {
        return importFilesWith(userId, files, iciciParser::parse);
    }

    @Transactional
    public ImportResultDto.Response importBobFiles(UUID userId, List<MultipartFile> files) {
        return importFilesWith(userId, files, bobParser::parse);
    }

    private ImportResultDto.Response importFilesWith(UUID userId, List<MultipartFile> files,
                                                     StatementParserFn parserFn) {
        List<ImportResultDto.FileSummary> summaries = new ArrayList<>();
        int totalImported = 0;
        int totalDuplicates = 0;
        int totalErrors = 0;

        for (MultipartFile file : files) {
            ImportResultDto.FileSummary summary = importSingleFile(userId, file, parserFn);
            summaries.add(summary);
            totalImported   += summary.imported();
            totalDuplicates += summary.duplicates();
            totalErrors     += summary.errors();
        }

        return new ImportResultDto.Response(totalImported, totalDuplicates, totalErrors, summaries);
    }

    private ImportResultDto.FileSummary importSingleFile(UUID userId, MultipartFile file,
                                                          StatementParserFn parserFn) {
        String fileName = file.getOriginalFilename() == null ? "unknown" : file.getOriginalFilename();
        int imported = 0;
        int categorized = 0;
        BankAccount bankAccount = null;
        ImportBatch batch = null;
        List<ImportResultDto.DuplicateEntry> duplicateRows = new ArrayList<>();
        List<ImportResultDto.ErrorEntry> errorRows = new ArrayList<>();

        try {
            ParsedStatement statement = parserFn.parse(file);

            bankAccount = bankAccountService.findOrCreate(
                    userId,
                    statement.bankName(),
                    statement.accountNumberMasked(),
                    statement.accountType()
            );

            batch = importBatchRepository.save(ImportBatch.builder()
                    .bankAccount(bankAccount)
                    .originalFilename(fileName)
                    .transactionCount(0)
                    .duplicateCount(0)
                    .build());

            for (ParsedStatement.ParsedTransaction tx : statement.transactions()) {
                try {
                    String hash = computeImportHash(
                            bankAccount.getId(),
                            tx.valueDate().toString(),
                            tx.withdrawalAmount().toPlainString(),
                            tx.depositAmount().toPlainString(),
                            tx.rawRemarks()
                    );

                    if (transactionRepository.existsByImportHash(hash)) {
                        duplicateRows.add(new ImportResultDto.DuplicateEntry(
                                tx.valueDate(), tx.withdrawalAmount(), tx.depositAmount(), tx.rawRemarks()));
                        continue;
                    }

                    Category category = categorizationService.categorize(userId, tx.rawRemarks());
                    String merchantName = merchantExtractor.extract(tx.rawRemarks());

                    Transaction transaction = Transaction.builder()
                            .bankAccount(bankAccount)
                            .importBatch(batch)
                            .valueDate(tx.valueDate())
                            .transactionDate(tx.transactionDate())
                            .chequeNumber(tx.chequeNumber())
                            .rawRemarks(tx.rawRemarks())
                            .merchantName(merchantName)
                            .withdrawalAmount(tx.withdrawalAmount())
                            .depositAmount(tx.depositAmount())
                            .balance(tx.balance())
                            .category(category)
                            .importHash(hash)
                            .build();

                    transactionRepository.save(transaction);
                    imported++;
                    if (category != null && !"Miscellaneous".equals(category.getName())) {
                        categorized++;
                    }
                } catch (Exception e) {
                    log.warn("Error saving transaction from file {}: {}", fileName, e.getMessage());
                    errorRows.add(new ImportResultDto.ErrorEntry(tx.rawRemarks(), e.getMessage()));
                }
            }

            batch.setTransactionCount(imported);
            batch.setDuplicateCount(duplicateRows.size());
            importBatchRepository.save(batch);

        } catch (Exception e) {
            log.error("Failed to parse file {}: {}", fileName, e.getMessage(), e);
            errorRows.add(new ImportResultDto.ErrorEntry(null, e.getMessage()));
        }

        int misc = imported - categorized;
        int pct = imported > 0 ? (categorized * 100 / imported) : 0;

        return new ImportResultDto.FileSummary(
                fileName,
                bankAccount != null ? bankAccount.getBankName() : "Unknown",
                bankAccount != null ? bankAccount.getAccountNumberMasked() : null,
                bankAccount != null ? bankAccount.getId() : null,
                imported,
                duplicateRows.size(),
                errorRows.size(),
                categorized,
                misc,
                pct,
                duplicateRows,
                errorRows
        );
    }

    // ── History & delete ──────────────────────────────────────────────────────

    public ImportBatchDto.HistoryResponse getHistory(UUID userId) {
        List<ImportBatch> batches = importBatchRepository.findByUserIdWithAccount(userId);
        List<ImportBatchDto.BatchEntry> entries = batches.stream()
                .map(b -> new ImportBatchDto.BatchEntry(
                        b.getId(),
                        b.getOriginalFilename(),
                        b.getBankAccount().getBankName(),
                        b.getBankAccount().getAccountNumberMasked(),
                        b.getBankAccount().getId(),
                        b.getImportedAt().format(DateTimeFormatter.ISO_LOCAL_DATE_TIME),
                        b.getTransactionCount(),
                        b.getDuplicateCount()
                ))
                .toList();
        return new ImportBatchDto.HistoryResponse(entries);
    }

    @Transactional
    public void deleteBatch(UUID userId, UUID batchId) {
        if (!importBatchRepository.existsByIdAndUserId(batchId, userId)) {
            throw new ResponseStatusException(HttpStatus.NOT_FOUND, "Import batch not found");
        }
        importBatchRepository.deleteById(batchId);
    }

    @Transactional
    public void deleteAll(UUID userId) {
        transactionRepository.deleteAllByUserId(userId);
        importBatchRepository.deleteAllByUserId(userId);
    }

    // ── Helpers ───────────────────────────────────────────────────────────────

    private String computeImportHash(UUID bankAccountId, String date,
                                     String withdrawal, String deposit, String remarks) {
        try {
            String raw = bankAccountId + "|" + date + "|" + withdrawal + "|" + deposit + "|" + remarks;
            MessageDigest digest = MessageDigest.getInstance("SHA-256");
            byte[] hash = digest.digest(raw.getBytes(StandardCharsets.UTF_8));
            return HexFormat.of().formatHex(hash);
        } catch (Exception e) {
            throw new RuntimeException("Failed to compute import hash", e);
        }
    }
}
```

- [ ] **Step 4: Run the tests**

```bash
mvn -f backend/pom.xml test -Dtest=ImportServiceTest -q 2>&1 | tail -10
```

Expected: `Tests run: 8, Failures: 0, Errors: 0`

- [ ] **Step 5: Commit**

```bash
git add backend/src/main/java/com/omprakashgautam/homelab/spends/service/ImportService.java
git add backend/src/test/java/com/omprakashgautam/homelab/spends/service/ImportServiceTest.java
git commit -m "refactor: make ImportService parser-agnostic, add importBobFiles entry point"
```

---

## Task 4: Create BobStatementParser with tests

**Files:**
- Create: `backend/src/main/java/com/omprakashgautam/homelab/spends/service/BobStatementParser.java`
- Create: `backend/src/test/java/com/omprakashgautam/homelab/spends/service/BobStatementParserTest.java`

- [ ] **Step 1: Write the failing test**

Create `BobStatementParserTest.java`:

```java
package com.omprakashgautam.homelab.spends.service;

import org.junit.jupiter.api.Test;
import org.springframework.mock.web.MockMultipartFile;

import java.math.BigDecimal;
import java.nio.charset.StandardCharsets;
import java.time.LocalDate;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

class BobStatementParserTest {

    private final BobStatementParser parser = new BobStatementParser();

    private static final String SAMPLE_CSV =
            ",Main Account  Holder Name  :OMPRAKASH GAUTAM,,,,,,,,Address : ,,,,,,\n" +
            "Customer Id:,,,065937386,,,,,,,Account No:,,,368XXXXXXXX803,,\n" +
            "Branch Name:,,,\"MANPADA ROAD, DOMBIVALI (EAST)\",,,,,,,MICR Code:,,,400012167,,\n" +
            "IFSC Code:,,,BARB0MANPAD,,,,,,,Nominee Reg:,,,Yes,,\n" +
            "Your Account Statement as on 18/04/2026,,,,,,,,,,,,,,,\n" +
            "OMPRAKASH GAUTAM,,,,,,,,,,,Savings Account - 368XXXXXXXX803,,,,\n" +
            "TRAN DATE,,VALUE DATE,,NARRATION,,,CHQ.NO.,WITHDRAWAL(DR),,,,DEPOSIT(CR),,BALANCE(INR),\n" +
            "05/11/2012,,01/11/2012,,Int.:17-07-2012 To 31-10-2012,,,,,,,,12.00,, 1012.00Cr,\n" +
            "17/07/2012,,17/07/2012,,BY CASH,,,,,,,,1000.00,, 1000.00Cr,\n" +
            "18/04/2026 23:24,,,,,,Contact-Us@18005700,,,,,,,,Page 1 of, 1\n";

    @Test
    void parse_extractsAccountHolderName() throws Exception {
        MockMultipartFile file = csv("statement.csv", SAMPLE_CSV);

        ParsedStatement result = parser.parse(file);

        assertThat(result.accountHolderName()).isEqualTo("OMPRAKASH GAUTAM");
    }

    @Test
    void parse_extractsAccountNumber() throws Exception {
        MockMultipartFile file = csv("statement.csv", SAMPLE_CSV);

        ParsedStatement result = parser.parse(file);

        assertThat(result.accountNumberMasked()).isEqualTo("368XXXXXXXX803");
    }

    @Test
    void parse_setsBankName() throws Exception {
        MockMultipartFile file = csv("statement.csv", SAMPLE_CSV);

        ParsedStatement result = parser.parse(file);

        assertThat(result.bankName()).isEqualTo("Bank of Baroda");
        assertThat(result.accountType()).isEqualTo("Savings");
    }

    @Test
    void parse_parsesTwoTransactions() throws Exception {
        MockMultipartFile file = csv("statement.csv", SAMPLE_CSV);

        ParsedStatement result = parser.parse(file);

        assertThat(result.transactions()).hasSize(2);
    }

    @Test
    void parse_firstTransactionIsInterestCredit() throws Exception {
        MockMultipartFile file = csv("statement.csv", SAMPLE_CSV);

        ParsedStatement.ParsedTransaction tx = parser.parse(file).transactions().get(0);

        assertThat(tx.transactionDate()).isEqualTo(LocalDate.of(2012, 11, 5));
        assertThat(tx.valueDate()).isEqualTo(LocalDate.of(2012, 11, 1));
        assertThat(tx.rawRemarks()).isEqualTo("Int.:17-07-2012 To 31-10-2012");
        assertThat(tx.withdrawalAmount()).isEqualByComparingTo(BigDecimal.ZERO);
        assertThat(tx.depositAmount()).isEqualByComparingTo(new BigDecimal("12.00"));
        assertThat(tx.balance()).isEqualByComparingTo(new BigDecimal("1012.00"));
        assertThat(tx.chequeNumber()).isNull();
    }

    @Test
    void parse_secondTransactionIsCashDeposit() throws Exception {
        MockMultipartFile file = csv("statement.csv", SAMPLE_CSV);

        ParsedStatement.ParsedTransaction tx = parser.parse(file).transactions().get(1);

        assertThat(tx.transactionDate()).isEqualTo(LocalDate.of(2012, 7, 17));
        assertThat(tx.valueDate()).isEqualTo(LocalDate.of(2012, 7, 17));
        assertThat(tx.rawRemarks()).isEqualTo("BY CASH");
        assertThat(tx.withdrawalAmount()).isEqualByComparingTo(BigDecimal.ZERO);
        assertThat(tx.depositAmount()).isEqualByComparingTo(new BigDecimal("1000.00"));
        assertThat(tx.balance()).isEqualByComparingTo(new BigDecimal("1000.00"));
    }

    @Test
    void parse_throwsWhenNoHeaderRowFound() {
        String badCsv = "some,random,data\nno,header,here\n";
        MockMultipartFile file = csv("bad.csv", badCsv);

        assertThatThrownBy(() -> parser.parse(file))
                .isInstanceOf(IllegalStateException.class)
                .hasMessageContaining("Could not find transaction header row");
    }

    private MockMultipartFile csv(String filename, String content) {
        return new MockMultipartFile("files", filename, "text/csv",
                content.getBytes(StandardCharsets.UTF_8));
    }
}
```

- [ ] **Step 2: Run the test to verify it fails**

```bash
mvn -f backend/pom.xml test -Dtest=BobStatementParserTest -q 2>&1 | tail -10
```

Expected: compilation error — `BobStatementParser` not found.

- [ ] **Step 3: Implement BobStatementParser**

Create `BobStatementParser.java`:

```java
package com.omprakashgautam.homelab.spends.service;

import lombok.extern.slf4j.Slf4j;
import org.apache.commons.csv.CSVFormat;
import org.apache.commons.csv.CSVRecord;
import org.springframework.stereotype.Component;
import org.springframework.web.multipart.MultipartFile;

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.math.BigDecimal;
import java.nio.charset.StandardCharsets;
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.util.ArrayList;
import java.util.List;

/**
 * Parses Bank of Baroda account statement CSV files exported from internet banking.
 *
 * Column layout (0-indexed, after Apache Commons CSV parsing):
 *   0  – TRAN DATE       (dd/MM/yyyy) → transactionDate
 *   2  – VALUE DATE      (dd/MM/yyyy) → valueDate
 *   4  – NARRATION       → rawRemarks
 *   7  – CHQ.NO.         → chequeNumber
 *   8  – WITHDRAWAL(DR)  → withdrawalAmount
 *   12 – DEPOSIT(CR)     → depositAmount
 *   14 – BALANCE(INR)    → balance (may have " 1012.00Cr" format — suffix stripped)
 *
 * Metadata detection:
 *   col[1] contains "Holder Name" → account holder name follows ":"
 *   col[0] starts with "Customer Id" → col[10]="Account No:", col[13]=masked account number
 *   col[0] == "TRAN DATE" → next row is first transaction row
 */
@Slf4j
@Component
public class BobStatementParser {

    private static final int COL_TX_DATE    = 0;
    private static final int COL_VALUE_DATE = 2;
    private static final int COL_NARRATION  = 4;
    private static final int COL_CHEQUE     = 7;
    private static final int COL_WITHDRAWAL = 8;
    private static final int COL_DEPOSIT    = 12;
    private static final int COL_BALANCE    = 14;

    private static final List<DateTimeFormatter> DATE_FORMATS = List.of(
            DateTimeFormatter.ofPattern("dd/MM/yyyy"),
            DateTimeFormatter.ofPattern("d/MM/yyyy"),
            DateTimeFormatter.ofPattern("d/M/yyyy")
    );

    public ParsedStatement parse(MultipartFile file) throws IOException {
        try (BufferedReader reader = new BufferedReader(
                new InputStreamReader(file.getInputStream(), StandardCharsets.UTF_8))) {

            List<CSVRecord> records = CSVFormat.DEFAULT.parse(reader).getRecords();
            return parseRecords(records);
        }
    }

    private ParsedStatement parseRecords(List<CSVRecord> records) {
        String accountHolderName = null;
        String accountNumber = null;
        int dataStartIdx = -1;

        for (int i = 0; i < records.size(); i++) {
            CSVRecord rec = records.get(i);
            String col0 = get(rec, 0);
            String col1 = get(rec, 1);

            // "Main Account  Holder Name  :OMPRAKASH GAUTAM" is in col 1
            if (col1.contains("Holder Name") && col1.contains(":")) {
                accountHolderName = col1.substring(col1.indexOf(':') + 1).trim();
            }

            // "Customer Id:,,,065937386,,,,,,,Account No:,,,368XXXXXXXX803,,"
            if (col0.startsWith("Customer Id")) {
                String acctLabel = get(rec, 10);
                if (acctLabel.contains("Account No")) {
                    accountNumber = get(rec, 13).trim();
                }
            }

            // Header row: col 0 == "TRAN DATE" marks the last header row
            if ("TRAN DATE".equalsIgnoreCase(col0.trim())) {
                dataStartIdx = i + 1;
                break;
            }
        }

        if (dataStartIdx == -1) {
            throw new IllegalStateException(
                    "Could not find transaction header row in Bank of Baroda CSV");
        }

        log.info("BoB parser: data starts at index {}, account={}, holder={}",
                dataStartIdx, accountNumber, accountHolderName);

        List<ParsedStatement.ParsedTransaction> transactions = new ArrayList<>();

        for (int i = dataStartIdx; i < records.size(); i++) {
            CSVRecord rec = records.get(i);
            String col0 = get(rec, 0).trim();

            if (col0.isBlank()) continue;

            // Footer rows start with a date-time stamp (e.g. "18/04/2026 23:24") or
            // non-date text — stop when col0 cannot be parsed as a plain date
            if (!looksLikeDate(col0)) break;

            try {
                LocalDate txDate    = parseDate(col0);
                LocalDate valueDate = parseDate(get(rec, COL_VALUE_DATE));

                if (txDate == null || valueDate == null) {
                    log.debug("Skipping BoB row {}: unparseable dates col0='{}'", i, col0);
                    continue;
                }

                String cheque    = get(rec, COL_CHEQUE).trim();
                String narration = get(rec, COL_NARRATION).trim();
                BigDecimal withdrawal = parseMoney(get(rec, COL_WITHDRAWAL));
                BigDecimal deposit    = parseMoney(get(rec, COL_DEPOSIT));
                BigDecimal balance    = parseBalance(get(rec, COL_BALANCE));

                transactions.add(new ParsedStatement.ParsedTransaction(
                        valueDate, txDate,
                        cheque.isBlank() ? null : cheque,
                        narration,
                        withdrawal, deposit, balance
                ));
            } catch (Exception e) {
                log.warn("Skipping BoB row {}: {}", i, e.getMessage());
            }
        }

        log.info("BoB parser: parsed {} transactions", transactions.size());
        return new ParsedStatement(
                "Bank of Baroda",
                accountNumber,
                accountHolderName,
                "Savings",
                transactions
        );
    }

    /** Returns true only if the string looks like a plain date (no time component). */
    private boolean looksLikeDate(String s) {
        // Dates are "dd/MM/yyyy" or "d/MM/yyyy" — exactly 8 or 10 chars, has slashes at known spots
        if (s.length() < 8 || s.length() > 10) return false;
        // Must contain at least two slashes
        return s.indexOf('/') != -1 && s.indexOf('/', s.indexOf('/') + 1) != -1
                && !s.contains(" "); // "18/04/2026 23:24" footer has a space
    }

    private String get(CSVRecord rec, int col) {
        return col < rec.size() ? rec.get(col) : "";
    }

    private LocalDate parseDate(String text) {
        if (text == null || text.isBlank()) return null;
        String trimmed = text.trim();
        for (DateTimeFormatter fmt : DATE_FORMATS) {
            try { return LocalDate.parse(trimmed, fmt); }
            catch (DateTimeParseException ignored) {}
        }
        return null;
    }

    private BigDecimal parseMoney(String text) {
        if (text == null || text.isBlank()) return BigDecimal.ZERO;
        String clean = text.trim().replace(",", "");
        if (clean.isBlank()) return BigDecimal.ZERO;
        try { return new BigDecimal(clean); }
        catch (NumberFormatException e) { return BigDecimal.ZERO; }
    }

    private BigDecimal parseBalance(String text) {
        if (text == null || text.isBlank()) return BigDecimal.ZERO;
        // Strip "Cr" / "Dr" suffix and any non-numeric characters except "."
        String clean = text.trim().replaceAll("[^0-9.]", "");
        if (clean.isBlank()) return BigDecimal.ZERO;
        try { return new BigDecimal(clean); }
        catch (NumberFormatException e) { return BigDecimal.ZERO; }
    }
}
```

- [ ] **Step 4: Run the tests**

```bash
mvn -f backend/pom.xml test -Dtest=BobStatementParserTest -q 2>&1 | tail -10
```

Expected: `Tests run: 7, Failures: 0, Errors: 0`

- [ ] **Step 5: Run all tests**

```bash
mvn -f backend/pom.xml test -q 2>&1 | grep -E "Tests run:|BUILD" | tail -5
```

Expected: `Tests run: 103, Failures: 0, Errors: 0` and `BUILD SUCCESS`

- [ ] **Step 6: Commit**

```bash
git add backend/src/main/java/com/omprakashgautam/homelab/spends/service/BobStatementParser.java
git add backend/src/test/java/com/omprakashgautam/homelab/spends/service/BobStatementParserTest.java
git commit -m "feat: add BobStatementParser for Bank of Baroda CSV statements"
```

---

## Task 5: Add /api/import/bob endpoint to ImportController

**Files:**
- Modify: `backend/src/main/java/com/omprakashgautam/homelab/spends/controller/ImportController.java`

- [ ] **Step 1: Update ImportController**

Replace the full content of `ImportController.java`:

```java
package com.omprakashgautam.homelab.spends.controller;

import com.omprakashgautam.homelab.spends.dto.ImportBatchDto;
import com.omprakashgautam.homelab.spends.dto.ImportResultDto;
import com.omprakashgautam.homelab.spends.security.UserDetailsImpl;
import com.omprakashgautam.homelab.spends.service.ImportService;
import lombok.RequiredArgsConstructor;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.multipart.MultipartFile;

import java.util.List;
import java.util.UUID;

@RestController
@RequestMapping("/api/import")
@RequiredArgsConstructor
public class ImportController {

    private final ImportService importService;

    /** Upload one or more ICICI bank statement XLS/XLSX files. */
    @PostMapping(value = "/icici", consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    public ResponseEntity<ImportResultDto.Response> importIcici(
            @AuthenticationPrincipal UserDetailsImpl principal,
            @RequestPart("files") List<MultipartFile> files) {

        if (files == null || files.isEmpty()) {
            return ResponseEntity.badRequest().build();
        }

        return ResponseEntity.ok(importService.importIciciFiles(principal.getId(), files));
    }

    /** Upload one or more Bank of Baroda account statement CSV files. */
    @PostMapping(value = "/bob", consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    public ResponseEntity<ImportResultDto.Response> importBob(
            @AuthenticationPrincipal UserDetailsImpl principal,
            @RequestPart("files") List<MultipartFile> files) {

        if (files == null || files.isEmpty()) {
            return ResponseEntity.badRequest().build();
        }

        return ResponseEntity.ok(importService.importBobFiles(principal.getId(), files));
    }

    /** Returns all import batches for the current user, newest first. */
    @GetMapping("/history")
    public ResponseEntity<ImportBatchDto.HistoryResponse> getHistory(
            @AuthenticationPrincipal UserDetailsImpl principal) {
        return ResponseEntity.ok(importService.getHistory(principal.getId()));
    }

    /** Deletes a specific import batch and all its transactions (via DB cascade). */
    @DeleteMapping("/batches/{batchId}")
    public ResponseEntity<Void> deleteBatch(
            @AuthenticationPrincipal UserDetailsImpl principal,
            @PathVariable UUID batchId) {
        importService.deleteBatch(principal.getId(), batchId);
        return ResponseEntity.noContent().build();
    }

    /** Deletes ALL transactions for the current user. Irreversible. */
    @DeleteMapping("/all")
    public ResponseEntity<Void> deleteAll(
            @AuthenticationPrincipal UserDetailsImpl principal) {
        importService.deleteAll(principal.getId());
        return ResponseEntity.noContent().build();
    }
}
```

- [ ] **Step 2: Compile and run all tests**

```bash
mvn -f backend/pom.xml test -q 2>&1 | grep -E "Tests run:|BUILD" | tail -5
```

Expected: `BUILD SUCCESS`

- [ ] **Step 3: Commit**

```bash
git add backend/src/main/java/com/omprakashgautam/homelab/spends/controller/ImportController.java
git commit -m "feat: add POST /api/import/bob endpoint for Bank of Baroda CSV files"
```

---

## Task 6: Frontend — add importBobFiles API function

**Files:**
- Modify: `frontend/src/api/importStatements.ts`

- [ ] **Step 1: Add importBobFiles to importStatements.ts**

Append after `importIciciFiles`:

```ts
export async function importBobFiles(files: File[]): Promise<ImportResult> {
  const form = new FormData()
  files.forEach((f) => form.append('files', f))
  const { data } = await apiClient.post<ImportResult>('/import/bob', form, {
    headers: { 'Content-Type': 'multipart/form-data' },
  })
  return data
}
```

The full updated `importStatements.ts`:

```ts
import apiClient from './client'

export interface DuplicateEntry {
  date: string
  withdrawal: number
  deposit: number
  remarks: string
}

export interface ErrorEntry {
  remarks: string | null
  reason: string | null
}

export interface FileSummary {
  fileName: string
  bankName: string
  accountNumberMasked: string | null
  bankAccountId: string | null
  imported: number
  duplicates: number
  errors: number
  categorized: number
  misc: number
  categorizationPct: number
  duplicateRows: DuplicateEntry[]
  errorRows: ErrorEntry[]
}

export interface ImportResult {
  totalImported: number
  totalDuplicates: number
  totalErrors: number
  files: FileSummary[]
}

export async function importIciciFiles(files: File[]): Promise<ImportResult> {
  const form = new FormData()
  files.forEach((f) => form.append('files', f))
  const { data } = await apiClient.post<ImportResult>('/import/icici', form, {
    headers: { 'Content-Type': 'multipart/form-data' },
  })
  return data
}

export async function importBobFiles(files: File[]): Promise<ImportResult> {
  const form = new FormData()
  files.forEach((f) => form.append('files', f))
  const { data } = await apiClient.post<ImportResult>('/import/bob', form, {
    headers: { 'Content-Type': 'multipart/form-data' },
  })
  return data
}

export interface BatchEntry {
  id: string
  filename: string
  bankName: string
  accountNumberMasked: string | null
  bankAccountId: string
  importedAt: string
  transactionCount: number
  duplicateCount: number
}

export async function getImportHistory(): Promise<BatchEntry[]> {
  const { data } = await apiClient.get<{ batches: BatchEntry[] }>('/import/history')
  return data.batches
}

export async function deleteImportBatch(batchId: string): Promise<void> {
  await apiClient.delete(`/import/batches/${batchId}`)
}

export async function deleteAllTransactions(): Promise<void> {
  await apiClient.delete('/import/all')
}
```

- [ ] **Step 2: Check TypeScript compiles**

```bash
cd spends/frontend && npx tsc --noEmit 2>&1 | head -20
```

Expected: no output (no errors).

- [ ] **Step 3: Commit**

```bash
git add frontend/src/api/importStatements.ts
git commit -m "feat: add importBobFiles API function for Bank of Baroda endpoint"
```

---

## Task 7: Frontend — bank-selector dropdown on ImportPage

The bank dropdown gates: (a) which file extensions are accepted in the drop zone, and (b) which API function is called on import. ICICI → `.xls/.xlsx`; Bank of Baroda → `.csv`.

**Files:**
- Modify: `frontend/src/pages/ImportPage.tsx`

- [ ] **Step 1: Update ImportPage.tsx**

Add `importBobFiles` to imports at the top, add `selectedBank` state, update `addFiles` filter, update `handleImport` to branch on bank, update the description text and `<input accept>` attribute. The `<select>` sits above the drop zone.

Apply these changes to `ImportPage.tsx`:

**Change 1** — update the API import line (line ~6):
```ts
// before:
  importIciciFiles,
// after:
  importIciciFiles,
  importBobFiles,
```

**Change 2** — add `selectedBank` state after `const [files, setFiles]` (line ~31):
```ts
  const [selectedBank, setSelectedBank] = useState<'ICICI' | 'BOB'>('ICICI')
```

**Change 3** — update `importMut.mutationFn` (line ~51):
```ts
// before:
    mutationFn: importIciciFiles,
// after:
    mutationFn: (files: File[]) =>
      selectedBank === 'ICICI' ? importIciciFiles(files) : importBobFiles(files),
```

**Change 4** — update `addFiles` file-type filter (line ~103–109):
```ts
// before:
    const xlsFiles = incoming.filter(
      (f) => f.name.endsWith('.xls') || f.name.endsWith('.xlsx')
    )
// after:
    const accepted = incoming.filter((f) => {
      if (selectedBank === 'BOB') return f.name.endsWith('.csv')
      return f.name.endsWith('.xls') || f.name.endsWith('.xlsx')
    })
```

Also rename `xlsFiles` → `accepted` in the rest of `addFiles`:
```ts
    setFiles((prev) => {
      const names = new Set(prev.map((f) => f.name))
      return [...prev, ...accepted.filter((f) => !names.has(f.name))]
    })
```

**Change 5** — add bank selector above the drop zone (before `{/* Drop zone */}`, line ~148):
```tsx
      {/* Bank selector */}
      <div className="mb-4">
        <label className="block text-sm font-medium text-gray-700 dark:text-gray-300 mb-1">
          Bank
        </label>
        <select
          value={selectedBank}
          onChange={(e) => {
            setSelectedBank(e.target.value as 'ICICI' | 'BOB')
            setFiles([])
            setResult(null)
          }}
          className="w-full sm:w-64 px-3 py-2 border border-gray-300 dark:border-gray-600 rounded-lg text-sm bg-white dark:bg-gray-800 text-gray-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-blue-500"
        >
          <option value="ICICI">ICICI Bank</option>
          <option value="BOB">Bank of Baroda</option>
        </select>
      </div>
```

**Change 6** — update the description paragraph (line ~144–147):
```tsx
// before:
        <p className="text-sm text-gray-500 dark:text-gray-400 mt-1">
          Upload ICICI bank statement XLS/XLSX files. Duplicates are automatically skipped.
        </p>
// after:
        <p className="text-sm text-gray-500 dark:text-gray-400 mt-1">
          {selectedBank === 'ICICI'
            ? 'Upload ICICI bank statement XLS/XLSX files. Duplicates are automatically skipped.'
            : 'Upload Bank of Baroda account statement CSV files. Duplicates are automatically skipped.'}
        </p>
```

**Change 7** — update the hidden `<input>` accept attribute. Find the `<input type="file"` element and change its `accept` prop:
```tsx
// before:
          accept=".xls,.xlsx"
// after:
          accept={selectedBank === 'BOB' ? '.csv' : '.xls,.xlsx'}
```

**Change 8** — update the drop zone helper text (the "XLS or XLSX" label inside the drop zone). Find the text node that says "XLS or XLSX" and change to:
```tsx
{selectedBank === 'BOB' ? 'CSV' : 'XLS or XLSX'}
```

- [ ] **Step 2: Check TypeScript compiles**

```bash
cd spends/frontend && npx tsc --noEmit 2>&1 | head -20
```

Expected: no errors.

- [ ] **Step 3: Verify the frontend builds**

```bash
cd spends/frontend && npm run build 2>&1 | tail -5
```

Expected: `✓ built in` with no errors.

- [ ] **Step 4: Commit**

```bash
git add frontend/src/pages/ImportPage.tsx
git commit -m "feat: add bank-selector dropdown to Import page; support Bank of Baroda CSV"
```

---

## Task 8: End-to-end smoke test + final push

- [ ] **Step 1: Run full backend test suite**

```bash
mvn -f backend/pom.xml test 2>&1 | grep -E "Tests run:|BUILD" | tail -5
```

Expected: all tests pass, BUILD SUCCESS.

- [ ] **Step 2: Manual smoke test**

Start backend + frontend locally:
```powershell
.\dev-start.ps1
```

1. Navigate to `/import`
2. Confirm "ICICI Bank" is selected by default
3. Drop zone says "XLS or XLSX", accept attribute is `.xls,.xlsx`
4. Switch to "Bank of Baroda" — drop zone says "CSV", accept attribute is `.csv`
5. Upload the sample CSV from the user's BoB account
6. Verify the import result shows the correct bank name ("Bank of Baroda"), account number, and transaction counts
7. Switch back to ICICI — files list clears (bank change resets state)

- [ ] **Step 3: Push**

```bash
git push origin main
```

---

## Self-Review

**Spec coverage:**
- ✅ BoB CSV parser (BobStatementParser) — Task 4
- ✅ Shared ParsedStatement types so both parsers return the same shape — Task 2
- ✅ ImportService routes to correct parser — Task 3
- ✅ `/api/import/bob` endpoint — Task 5
- ✅ Frontend bank dropdown — Task 7
- ✅ File type filter gates by selected bank — Task 7
- ✅ Existing ICICI flow untouched (backwards compatible) — Tasks 2–3

**Placeholder scan:** No TBD/TODO found. All code blocks are complete.

**Type consistency:**
- `ParsedStatement.ParsedTransaction` used in `IciciStatementParser`, `BobStatementParser`, `ImportService`, `ImportServiceTest` — all consistent.
- `importIciciFiles` / `importBobFiles` method names match across `ImportService`, `ImportController`, `importStatements.ts`.
- `selectedBank === 'BOB'` guard used consistently in all 3 places in `ImportPage.tsx`.
