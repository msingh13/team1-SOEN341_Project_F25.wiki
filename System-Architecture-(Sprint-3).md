
```text
┌──────────────────────────┐
│       Frontend (React)   │
│ - Event List & Filters   │
│ - My Tickets + QR        │
│ - Analytics Dashboard    │
│ - Waitlist UI            │
└────────────┬─────────────┘
             │  REST API
             ▼
┌──────────────────────────┐
│   Backend (Node/Express) │
│ - Auth & RBAC Middleware │
│ - Ticket & QR Service    │
│ - Analytics & Moderation │
│ - Org / Role Management  │
└────────────┬─────────────┘
             │  SQL Queries
             ▼
┌──────────────────────────┐
│  Database (PostgreSQL)   │
│ users • events • tickets │
│ orgs • roles • audits    │
└────────────┬─────────────┘
             │  CI/CD
             ▼
┌──────────────────────────┐
│ GitHub Actions Pipeline  │
│ Build • Test • Deploy    │
└──────────────────────────┘
<img width="296" height="401" alt="Screenshot 2025-11-03 at 9 42 35 PM" src="https://github.com/user-attachments/assets/be2d33ed-be98-400c-bb46-51382f916a9f" />
