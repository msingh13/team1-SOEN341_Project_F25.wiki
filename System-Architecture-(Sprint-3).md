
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
