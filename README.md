# CNG SmartBook

**A multi-tenant SaaS for CNG three-wheeler dealers in Bangladesh to sell vehicles on installments (কিস্তি) and track every payment.**

Designed, built, deployed and operated end to end by [Md. Mizanur Rahman](https://github.com/mizannrb). It is in production use by a real dealer.

> **About this repository.** This is the public showcase: what the product does, how it is built and how it was tested. The source code is proprietary and lives in two private repositories (`cng-smartbook-api`, `cng-smartbook-ui`). Access can be given to recruiters and reviewers on request.

## The problem

Small CNG dealers in Bangladesh sell on monthly installments and track them in paper ledgers or spreadsheets. Dues get missed, partial payments get lost, interest is argued over, and the owner cannot safely delegate daily collection to staff. CNG SmartBook replaces that with one system that is simple enough for a shop counter and strict enough to audit.

## Features

- **Customers, vehicles and loans** with EMI schedule generation.
- **Payment collection** with partial and excess payments allocated across installments, and cancellation with an audit trail.
- **Loan restructure and early close** with a clear interest rule: closing on the day the loan was created costs nothing; later, whole months are charged.
- **Customer ledger and statements** with running balance, exported to PDF (Bangla), Excel and Word.
- **Maker-checker approvals.** Staff do the daily work, but risky actions (loan close, restructure, deleting a customer or vehicle) become requests that only run after the dealer approves. The dealer gets a pop-up, and staff are told the decision.
- **Three roles:** `super_admin` (the SaaS operator), `admin` (a dealer) and `staff` (a dealer's employee).
- **Packages and subscriptions** with per-dealer user limits and license expiry, managed by the operator.
- **Bilingual UI** (Bangla and English) that works on desktop and phone.

## Architecture

```mermaid
flowchart LR
    U[Dealer / Staff browser] -->|HTTPS| UI[React + Vite SPA]
    UI -->|REST + Sanctum token| API[Laravel API]
    API --> DB[(PostgreSQL)]
    API --> FS[Signed-URL file storage]
    API --> EX[PDF / Excel / Word exports]
    SA[Super admin] --> UI
```

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite, React Router, Tailwind CSS 4, Axios, i18next |
| Backend | PHP 8.3+, Laravel, Laravel Sanctum |
| Database | PostgreSQL |
| Documents | mPDF (Bangla PDFs), PhpSpreadsheet, PhpWord, spatie/medialibrary |
| Hosting | Shared hosting with separate app and API domains, HTTPS everywhere |

## Security and testing

- **Tenant isolation.** Every record is scoped to one dealer. Cross-tenant reads, edits, exports and payments return 404. A role and isolation test run on the live system (inside a rolled-back transaction, so no data was left behind) passed **47 of 47** checks, covering customers, vehicles, loans, installments, approvals, signed media and mass-assignment of `admin_id`.
- **Role enforcement.** Staff and dealers are blocked (403) from approval, staff-management and operator endpoints, and the operator is blocked from dealer data.
- **Authentication.** Short-lived tokens (2 days), login lockout with rate limiting, forced password change on first login, and emailed temporary passwords.
- **Data safety.** Signed URLs for uploaded documents with type and size validation, an activity log of sensitive actions, security headers on the API, and no secrets in source control.

## What this project shows

Product design for a real business, multi-tenant data modelling, financial logic (allocation, restructure, interest), a maker-checker workflow, bilingual UI work, PDF/Excel/Word reporting, deployment and security testing on production hosting.

## Contact

Open to software engineering opportunities. Reach out through my [GitHub profile](https://github.com/mizannrb).

---
Copyright (c) 2026 Md. Mizanur Rahman. All rights reserved.
