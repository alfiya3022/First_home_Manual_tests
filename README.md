# First Home Fintech Solutions — Manual QA Portfolio

This repository contains the Manual QA portfolio deliverables for **First Home Fintech Solutions** (`www.firsthomefintech.ae`), a UAE mortgage-financing web application and internal staff case-management portal (React 19, TypeScript, Tailwind CSS 4, FastAPI, SQLAlchemy 2, PostgreSQL 17, Nginx).

---

## Repository Structure

```text
First_home_Manual_tests/
├── README.md
├── test-cases/
│   └── Test_Cases.xlsx
├── traceability/
│   └── RTM.xlsx
├── defect-management/
│   └── Defect_Register.xlsx
└── reports/
    └── Test_Execution_Summary.pdf
```

---

## Testing Scope

Testing covered **12 in-scope functional modules** plus **3 cross-cutting areas** (`Infrastructure/Nginx`, `Database/Migrations`, and `Disposable Backup & Recovery`):

- **Public Website Routes (5):** `/`, `/about`, `/privacy-policy`, `/terms-and-conditions`, `/disclaimer`
- **Internal Staff Login Route (1):** `/login`
- **Protected Internal Portal Routes (5):** `/dashboard`, `/dashboard/leads`, `/dashboard/leads/:id`, `/dashboard/cases`, `/dashboard/cases/:id`
- **Unknown / Invalid Routes:** Application-level `404 Page Not Found`
- **Mortgage Calculator:** Non-rate functionality only (purchase price, residency status, minimum down-payment percentages, loan period, two-way synchronisation, validation, and reset).

Benchmark-linked pricing functionality and live production systems were strictly excluded. All testing was executed in an isolated, disposable local Docker Compose environment using synthetic test data.

---

## Tools & Techniques Used

- **Test Design:** Equivalence Partitioning, Boundary Value Analysis, Decision Tables, State-Transition, Negative, Security, Accessibility (WCAG 2.2 AA), and Exploratory testing
- **Environment & Database:** Docker `29.9.3`, Docker Compose `v5.7.1`, PostgreSQL 17 (`psql`, `pg_dump`, `pg_restore`), Alembic
- **Browser & API Verification:** Playwright (`Chromium 156.0.8078.4`), Python (`urllib`, FastAPI `TestClient`), `openpyxl`

---

## Execution Summary

### Cycle 1 Baseline (Preserved)
| Status | Count | Percentage (of 84) |
| --- | ---: | ---: |
| **Passed** | 53 | 63.1% |
| **Failed** | 4 | 4.8% |
| **Blocked** | 27 | 32.1% |
| **Not Executed** | 0 | 0.0% |
| **Total Core Cases** | **84** | **100.0%** |

### Cycle 2 Cumulative Results (After Authorised Fixes & Retesting)
| Status | Count | Percentage (of 84) | Notes |
| --- | ---: | ---: | --- |
| **Passed** | 73 | 86.9% | 53 Cycle 1 + 4 failed retested + 16 `FH-DEF-001`-blocked retested |
| **Failed** | 0 | 0.0% | `FH-DEF-001` and `FH-DEF-002` resolved and verified (`Retest Passed`) |
| **Blocked** | 11 | 13.1% | Microsoft Graph / SharePoint containerised integration cases |
| **Not Executed** | 0 | 0.0% | All 84 core cases accounted for |

- **Specialised Testing Highlights:** `10`-viewport responsive check (`1920x1080` down to `320x568`), WCAG 2.2 AA checks on `/`, controlled baseline (`p95=34.56 ms`) & 10-VU load (`p95=126.79 ms`), real `61.0s` IP rate-limit expiry recovery, and disposable `pg_dump`/`pg_restore` verification (`278 ms`, exact row/constraint parity).

---

## Defects Identified & Resolved

1. **`FH-DEF-001` (High / P0 — Closed / Retest Passed):** Frontend `nginx:alpine` container lacked SPA `try_files` fallback and `App.tsx` silently rendered `Home` for unknown routes. Fixed and verified across all public, protected, and 404 routes.
2. **`FH-DEF-002` (Low / P2 — Closed / Retest Passed):** `9px` horizontal overflow on `#calculator` at `320x568` viewport (`scrollWidth=329`). Fixed and verified (`scrollWidth=320`, `0px` overflow across all 10 viewports).

---

## Limitations & Remaining Blockers

- **Microsoft Graph & SharePoint Integration (`11` Blocked Cases):** Containerised Microsoft Graph email notification and SharePoint document upload/download integration tests remain **Blocked** and were **not completed**, as no isolated test-only Microsoft 365 credentials/library were injected into the disposable environment and no containerised mock server exists.
- **Browser & Load Coverage:** Native Firefox, macOS Safari (`WebKit`), and physical mobile devices were unavailable on the Windows test host; high-concurrency stress/spike/soak profiles (`PRF-003`–`PRF-005`) and full `900s` email rate-limit expiry wait (`PRF-006A`) were not executed.
- **Observations:** Homepage initial load transfers `~50.0 MB` (`~49.3 MB` across `32` images); `About.tsx` contains a duplicate `<h1>` semantic finding (`FH-ABT-ACC-001`).
