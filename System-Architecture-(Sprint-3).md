
<img width="296" height="401" alt="Screenshot 2025-11-03 at 9 42 35 PM 2" src="https://github.com/user-attachments/assets/6125c4ae-e911-4d80-b5f7-a5f1c0cfb595" />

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
