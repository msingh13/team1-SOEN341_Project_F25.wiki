![alt](url)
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
![
<img width="296" height="401" alt="Screenshot 2025-11-03 at 9 42 35 PM" src="https://github.com/user-attachments/assets/9bf0a244-61f7-4a34-8fc0-8d017ddff505" />
alt](url)
