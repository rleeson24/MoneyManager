# Banking Import Feature – Plan (editable)

Use this document as the single source of truth for the banking import feature.

---

## 1. Application structure (current)

- **API**: ASP.NET Core (net10), JWT + Microsoft Identity, `IResolveUserId`. Controllers under `MoneyManager.API.Controllers`.
- **Layers**: **MoneyManager.Core** (models, repository interfaces, use cases), **MoneyManager.Data** (repositories, mappers, SQL/InMemory), **MoneyManager.API** (controllers, auth).
- **Client**: React + Vite, `apiJson` + `USE_API` / `API_BASE`, routes in `App.tsx`, pages under `src/pages`.
- **Expenses**: Core model `Expense` has Expense_I, ExpenseDate, ExpenseDescription, Amount, PaymentMethod, Category, DatePaid, CreatedDateTime, ModifiedDateTime, IsSplit.  DB table `Expenses` matches.
- **CreateExpenseModel**: ExpenseDate, Expense, Amount, PaymentMethod, Category, DatePaid, IsSplit.
- **IExpenseRepository**: Get, ListForUser, ListForUserWithFilters, Create, Update, Patch, Delete, BulkUpdate, BulkDelete.
- **Client**: No `/import` route; no Import page; no Banking Import link on HomePage. Payment methods and categories are loaded via existing services.

Nothing in the codebase yet implements banking import, file parsing, or last-import-date display.

---

## 2. High-level approach (file-upload scope)

- **Single mechanism**: User downloads a transaction file from their bank (OFX, QFX, or CSV) and uploads it on the Import page.
- **Add to Expense** (and CreateExpenseModel / DbExpense / DB):
  - **CreatedBy**: set to user id as default, set to `"Import"` for file-imported expenses.
- **Last import dates**: Use the existing **PaymentMethod** column. The payment method selected at import is stored on each expense. To show “last import date” per account section, the app uses the payment method currently selected in that section’s dropdown: for Arvest / ABFCU Savings / ABFCU Checking / Discover Savings / Discover Checking show the most recent **ExpenseDate** for that payment method; for Discover Credit show the most recent **DatePaid** for that payment method.
- **New assembly or area**: File parsing (OFX/QFX and CSV) and import use case. Core defines interfaces and DTOs; implementation can live in **MoneyManager.Import** project.
- **Import page** (new): Three source cards — **Arvest**, **ABFCU**, **Discover**. ABFCU is split into sub-labels for Savings, Checking (like Discover for Savings, Checking, Credit). Each card or account section: file input (OFX/QFX/CSV), payment method dropdown (required; `Expenses.PaymentMethod` is NOT NULL), “Import” button. On load, show last import dates (see §8). On submit, POST file and show result (e.g. “Added X transactions, Y duplicates skipped”).
- **Sign rules**: Bank (checking/savings) → debits negative, credits positive. Credit card → purchases positive, credits/returns negative.
- **Deduplication**: Do not create an expense if the user already has an expense with the same **ExpenseDate** (date-only) and **Amount** (rounded to 2 decimals).

---

## 3. Provider items and file formats

| UI source | Description                                      | Supported file formats |
|-----------|--------------------------------------------------|-------------------------|
| Arvest    | Arvest Bank export                               | OFX, QFX, CSV           |
| ABFCU     | Arkansas Best FCU (savings, checking)            | OFX, QFX, CSV           |
| Discover  | Discover Bank/Card (savings, checking, credit)   | OFX, QFX, CSV           |

- **OFX / QFX**: Open Financial Exchange (QFX = Quicken variant). Parser must handle transaction elements (e.g. `<STMTTRN>`), date, amount, name/memo, and account type so sign rules (debits vs credit) can be applied.
- **CSV**: At least date, description, amount. Column mapping may be configurable or heuristic; account type can be inferred from the selected source (Arvest / ABFCU Savings / ABFCU Checking = [positive = depository, negative = debit]; Discover card = [negative = credit, positive = debit]) when the file does not specify it.
- **Source selection** is used for sign rules. The payment method chosen at import is stored on each expense (PaymentMethod column) and is used to show last import date per account section.

---

## 4. Backend: file parsing and import (to add)

- **Core (MoneyManager.Core)** — add:
  - **BankTransaction** (DTO): Date, Amount, Description, AccountType (for sign rules).
  - **ImportResult**: Created count, SkippedDuplicates count, Errors list.
  - **ITransactionFileParser**: `Parse(Stream fileContent, string format)` → `IReadOnlyList<BankTransaction>`, with format `"OFX"`, `"QFX"`, or `"CSV"`.
  - **ImportDuplicateFilter** (helper): given existing expenses and parsed transactions, return the subset of transactions that do not already exist (match on date-only and amount rounded to 2 decimals).
  - **ImportFromFileUseCase**: inputs — userId, file content, format, source key (Arvest | ABFCU Savings | ABFCU Checking | Discover), paymentMethodId. Steps: (1) Parse file → list of BankTransaction. apply sign rules given account type (2) Resolve account type from source key for sign rules. (3) Get existing expenses in the date range of parsed transactions (requires **ListForUserInDateRange** on IExpenseRepository). (4) Remove duplicates via ImportDuplicateFilter. (5) For each remaining transaction: build CreateExpenseModel (including CreatedBy `"Import"`, PaymentMethod from request) → Create via IExpenseRepository. (6) Return ImportResult.
- **Data (MoneyManager.Data)** — add:
  - **ListForUserInDateRange(userId, fromDate, toDate)** on IExpenseRepository and implementations (SQL and InMemory), used for duplicate detection.
  - **GetLastImportDates(userId, paymentMethodIds)** on IExpenseRepository: for each given payment method ID, return the latest ExpenseDate and the latest DatePaid among expenses with that PaymentMethod. Used by GET last-import-dates so each account section can show the date for its selected payment method.
- **Parsers** (Import project): Implement ITransactionFileParser — OFX/QFX parser and CSV parser; map to BankTransaction, applying amount signing logic. One for each source key (6).

---

## 5. Database (changes to add)

- **Expenses table** — add one optional column (migration):
  - **CreatedBy** (e.g. NVARCHAR(100) NULL): set to `"Import"` for file-imported expenses.
- **PaymentMethod** (existing): Used as the source identifier for last-import dates; no new column. Each account section’s “last import date” is derived from expenses with that section’s selected payment method.
- No new tables.

---

## 6. Core use cases (to add)

- **ImportFromFileUseCase**:
  - **Input**: userId, file content (stream/bytes), format (OFX | QFX | CSV), sourceKey (Arvest | ABFCU Savings | ABFCU Checking | Discover), paymentMethodId.
  - **Steps**: Parse → get existing expenses in date range (ListForUserInDateRange) → RemoveDuplicates → Create with CreatedBy and the selected PaymentMethod → return ImportResult.
- **GetLastImportDates** (use case): **Input**: userId, list of payment method IDs (one per account section). **Returns**: for each payment method ID, latest ExpenseDate and latest DatePaid among expenses with that PaymentMethod. Import page uses this to show “most recent transaction” (ExpenseDate) or “most recent DatePaid” (for Discover Credit) per account section based on that section’s selected payment method.

---

## 7. API surface (to add)

- **Base route**: `/api/import`.
- **POST /api/import/file**: Multipart form — `file` (OFX/QFX/CSV), `format`, `sourceKey` (Arvest | ABFCU Savings | ABFCU Checking | Discover), `paymentMethodId`. Returns `{ created, skippedDuplicates, errors }`.
- **GET /api/import/last-import-dates**: Query `paymentMethodIds` (one per account section). Returns latest ExpenseDate and latest DatePaid per payment method ID. Used by Import page on load to show “Most recent transaction” or “Most recent DatePaid (Discover Credit)” per section.

All endpoints use existing auth and `IResolveUserId`.

---

## 8. Frontend: Import page (to add)

- **Route**: `/import`; add route in `App.tsx` and a “Banking Import” (or similar) link on HomePage.
- **Layout**: Three source cards — **Arvest**, **ABFCU**, **Discover**. ABFCU is split into sub-labels for Savings, Checking; Discover is split into sub-labels for Savings, Checking, Credit.
  - Each card (or each account section within ABFCU/Discover): heading, **file input** (accept `.ofx,.qfx,.csv`), **payment method** dropdown (required), **“Import”** button.
  - On file selected, automatically submit
  - On submit: POST file + format + sourceKey + paymentMethodId to `POST /api/import/file`. Show result (e.g. “Added X transactions, Y duplicates skipped”) and any errors.
- **On page load — last import dates**: Call **GET /api/import/last-import-dates** with the payment method ID currently selected in each account section (or default IDs). Display per section:
  - **Arvest; ABFCU Savings; ABFCU Checking; Discover Savings; Discover Checking**: most recent **ExpenseDate** for that section’s payment method.
  - **Discover Credit**: most recent **DatePaid** for that section’s payment method.
  - Show “No import yet” when the corresponding date is null.
- **State**: Load payment methods once for dropdowns.

---

## 9. Implementation order (suggested)

1. **Core**: Add BankTransaction, ImportResult, ImportDuplicateFilter. Add **CreatedBy** to Expense and CreateExpenseModel. Add **ListForUserInDateRange** and **GetLastImportDates(userId, paymentMethodIds)** to IExpenseRepository. Add ITransactionFileParser and ImportFromFileUseCase.
2. **Data**: Add CreatedBy to DbExpense, mappers, and repository implementations (including INSERT). Add migration in CreateTables.sql for CreatedBy. Implement ListForUserInDateRange and GetLastImportDates by PaymentMethod.
3. **Parsers**: Add project/assembly MoneyManager.Import; implement OFX/QFX and CSV parsers (ITransactionFileParser); register in DI.
4. **API**: Add ImportController with POST /api/import/file and GET /api/import/last-import-dates; wire use case and parser; enforce file size and validation.
5. **Client**: Add Import page (three cards: Arvest, ABFCU, Discover; ABFCU and Discover have sub-sections for multiple accounts); add importService (e.g. importFromFile, getLastImportDates); on load call getLastImportDates and display dates per account section; add `/import` route and HomePage link.
6. **Polish**: Error handling, file size limits, validation messages for format/parse errors.

---

## 10. Security and configuration

- **File upload**: Max file size (e.g. 5–10 MB); validate format and extension.
- **UserId**: All created expenses scoped by `IResolveUserId`.

---

## 11. Summary table

| Area | What (all to add) |
|------|-------------------|
| **Scope** | File-based import (OFX/QFX/CSV). |
| **Formats** | OFX, QFX, CSV |
| **Source keys** | Arvest, ABFCU Savings, ABFCU Checking, Discover (sign rules only) |
| **Core** | BankTransaction, ImportResult, ImportDuplicateFilter, ITransactionFileParser, ImportFromFileUseCase; CreatedBy on Expense/CreateExpenseModel; ListForUserInDateRange, GetLastImportDates(userId, paymentMethodIds) on IExpenseRepository |
| **Data** | CreatedBy on DbExpense and DB migration; ListForUserInDateRange, GetLastImportDates (by PaymentMethod) implementations |
| **API** | POST /api/import/file (multipart), GET /api/import/last-import-dates?paymentMethodIds=... |
| **Client** | Import page: 3 cards (Arvest, ABFCU, Discover); ABFCU and Discover have sub-labels for multiple accounts (Savings, Checking and Savings, Checking, Credit). Each section: file upload + payment method + Import; on load show last import date per section using PaymentMethod (ExpenseDate for Arvest/ABFCU Savings/ABFCU Checking/Discover Savings/Discover Checking; DatePaid for Discover Credit) |
| **Sign rules** | Bank: debits −, credits +. Credit card: purchases +, returns −. |
| **Deduplication** | Skip create when expense with same (ExpenseDate, Amount) exists for user. |

---

*End of plan. Edit this document in place as the feature evolves.*
