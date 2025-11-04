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

<p align="center">
  <img width="650" alt="Sprint 3 Architecture Diagram" src="https://github.com/user-attachments/assets/27327f5d-27e3-43d1-8ade-cd6b9a1abe4f" />
</p>
<p align="center"><b>Figure 1:</b> Sprint 3 System Architecture Block Diagram</p>


