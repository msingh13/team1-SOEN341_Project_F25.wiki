# 📝 Team1 – Sprint 2 Meeting Minutes

---

## 🧩 Meeting 1 (2025-09-30)

**Attendees:**  
Mandeep Singh, Yazan Al Lahham, Nabil Khan, Michael Santella, Giuseppe Ippolito, Juliano Di Michele, Karim Mellouk  

**Time:** 7:30 PM – 9:30 PM  
**Location/Platform:** Discord  

### Agenda
- Separate and clarify Sprint 2 tasks  
- Explain how to start backend, frontend, and database environments  
- Confirm development workflow (branches, commits, and PRs)  

### Discussion Notes
- Reviewed task distribution: every member will complete **2 frontend, 2 backend, 2 database, and 2 QA** tasks.  
- Discussed setup for all environments:  
  - **Frontend:** React project runs successfully with `npm run dev`.  
  - **Backend:** Node.js/Express server connected to PostgreSQL.  
  - **Database:** schema and migration folders prepared under `/server/db`.  
- Verified `.env` file configuration and local connection to Postgres.  
- Reconfirmed branch naming convention: `feature/<member>-<task>`.  
- Agreed that CI/CD setup with empty tests will be completed before Sprint 3.  

### Decisions
- Everyone will contribute evenly across all task types (FE, BE, DB, QA).  
- No testing deliverables required until Sprint 3.  
- Development branches must merge into `dev` via PR with two approvals.  

### Action Items
| Task | Assigned To | Deadline |
|------|--------------|-----------|
| Ensure local backend/frontend setup works | All members | 2025-09-30 |
| Review and confirm DB connection | All members | 2025-09-30 |
| Begin Sprint 2 development tasks | All members | Ongoing |

---

## 🧩 Meeting 2 (2025-10-02)

**Attendees:**  
Mandeep Singh, Yazan Al Lahham, Nabil Khan, Michael Santella, Giuseppe Ippolito, Juliano Di Michele, Karim Mellouk  

**Time:** 7:00 PM – 9:00 PM  
**Location/Platform:** Discord  

### Agenda
- Check progress on Sprint 2 tasks  
- Identify blockers and integration issues  
- Verify progress on Student features from Sprint 1  

### Discussion Notes
- Reviewed current progress on Student Experience user stories.  
- Frontend and backend integration for `/events` and `/tickets` endpoints is underway.  
- Database schema working correctly; data seeding tested locally.  
- Discussed minor issues with Git merges and resolved branch conflicts on `dev`.  

### Decisions
- Continue work on Student Tasks until all endpoints and UI are connected.  
- Keep using GitHub Issues to track progress and blockers.  
- Maintain consistent PR reviews (2 approvals minimum).  

### Action Items
| Task | Assigned To | Deadline |
|------|--------------|-----------|
| Continue implementation of assigned tasks | All members | Ongoing |
| Fix and document merge conflicts | All members | 2025-10-03 |
| Push progress updates to GitHub Issues | All members | Ongoing |

---

## 🧩 Meeting 3 (2025-10-07)

**Attendees:**  
Mandeep Singh, Yazan Al Lahham, Nabil Khan, Michael Santella, Giuseppe Ippolito, Juliano Di Michele, Karim Mellouk  

**Time:** 8:30 PM – 10:00 PM  
**Location/Platform:** Discord  

### Agenda
- Discuss any technical difficulties  
- Review GitHub Issues and Pull Request process  
- Prepare for Sprint 3 transition  

### Discussion Notes
- Discussed difficulties connecting frontend to backend APIs (CORS, local ports).  
- Reviewed proper procedure for creating, linking, and closing GitHub Issues.  
- Explained PR workflow and review requirements.  
- Confirmed that automated tests will be developed in Sprint 3.  
- Briefly planned next Sprint focus (Organizer features).  

### Decisions
- All members understand GitHub PR workflow and issue tracking.  
- Branch protection rules verified for `main` and `dev`.  
- Testing setup postponed to Sprint 3 as planned.  

### Action Items
| Task | Assigned To | Deadline |
|------|--------------|-----------|
| Resolve local setup issues | All members | 2025-10-08 |
| Continue open tasks for Sprint 2 | All members | Ongoing |
| Begin preparation for Sprint 3 planning | All members | Next meeting |
