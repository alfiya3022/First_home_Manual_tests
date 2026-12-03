# First Home Fintech Solutions — Manual QA Portfolio

Manual QA portfolio for **First Home Fintech Solutions** (`www.firsthomefintech.ae`), a UAE mortgage-financing web application and internal staff case-management portal built with React, TypeScript, FastAPI, PostgreSQL, and Nginx.

## Repository Contents

- `README.md` — Project overview, scope, tools, responsibilities, and key outcomes
- `test-cases/Test_Cases.xlsx` — Functional, API, database, security, and specialised test suite with execution records
- `traceability/RTM.xlsx` — Requirements Traceability Matrix mapping requirements to scenarios and source references
- `defect-management/Defect_Register.xlsx` — Defect lifecycle tracking, root causes, fixes, retest results, and observations
- `reports/Test_Execution_Summary.pdf` — Concise summary of testing approach, activities, resolved defects, and limitations

## Testing Scope

Testing covered the public marketing website (`/`, `/about`, `/privacy-policy`, `/terms-and-conditions`, `/disclaimer`), the non-rate Mortgage Calculator, contact/lead capture, staff authentication (`/login`), and role-based internal case-management workflows (`/dashboard`, leads, cases, and document checklists).

All testing was conducted in an isolated, disposable local Docker Compose environment using synthetic test data. Benchmark-linked pricing features and live production systems were excluded.

## QA Responsibilities & Testing Types

- **Test Planning & Design:** Authored the test strategy, test plan, requirements traceability matrix, and manual test suite using Equivalence Partitioning, Boundary Value Analysis, Decision Tables, and State-Transition techniques.
- **Functional & Exploratory Testing:** Verified public navigation, mortgage calculator synchronisation and validation, lead submission, case creation, and status workflows.
- **API, Database & Security Testing:** Validated REST API contracts, PostgreSQL schema/migrations, concurrent case-reference generation, transaction rollbacks, Argon2id password hashing, RBAC (`401`/`403`), rate limiting, honeypot protection, XSS escaping, and Nginx security headers.
- **Specialised Checks:** Executed multi-viewport responsive checks, WCAG 2.2 AA accessibility checks on the homepage, controlled baseline/load measurements, and disposable `pg_dump`/`pg_restore` backup recovery verification.
- **Defect Lifecycle & Regression:** Investigated, documented, and retested defects after fixes, followed by targeted regression testing.

## Tools Used

- **Environment & Database:** Docker, Docker Compose, PostgreSQL 17 (`psql`, `pg_dump`, `pg_restore`), Alembic
- **Browser & API Testing:** Playwright (Chromium), Python (`urllib`, FastAPI `TestClient`), `openpyxl`

## Key Outcomes & Limitations

- **Resolved Defects:** Identified and verified fixes for an Nginx SPA routing issue causing HTTP 404 responses on direct route navigation (`FH-DEF-001`), an application-level 404 fallback, and a narrow-mobile (`320x568`) horizontal layout overflow (`FH-DEF-002`).
- **Limitations:** Some Microsoft Graph email notification and SharePoint document upload/download integration scenarios could not be executed because of test environment limitations (no isolated test tenant credentials or local mock server available). Native non-Chromium browsers (Firefox/Safari) and high-concurrency stress tests were also outside the local host scope.
