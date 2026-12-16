# Disaster Response Management Information System

A role-based information system for coordinating emergency response: incident reporting and approval, rescue team dispatch, warehouse inventory and resource allocation, hospital capacity, finance and a full audit trail. The data layer is a SQL Server schema with triggers, views and indexes; a FastAPI service exposes it behind JWT authentication; a Next.js dashboard sits on top.

![FastAPI](https://img.shields.io/badge/FastAPI-0E374E?style=flat-square&logo=fastapi&logoColor=white) ![SQL Server](https://img.shields.io/badge/SQL_Server-0E374E?style=flat-square&logo=microsoftsqlserver&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-0E374E?style=flat-square&logo=nextdotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-0E374E?style=flat-square&logo=typescript&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0E374E?style=flat-square&logo=tailwindcss&logoColor=white)

## What it does

- **Incident lifecycle**: citizens report incidents through a public form; operators approve them, assign a rescue team and resolve them.
- **Resources and inventory**: warehouse stock, resource allocation to incidents, low-stock alerts, and an approval queue for requests.
- **Hospitals**: bed capacity per hospital and patient admission and discharge, with beds kept consistent by database triggers.
- **Finance**: donation and expense transactions with a per-transaction audit view.
- **Analytics**: incident summary, resource utilisation, financial balance and response-time reports with charts.
- **Audit log**: every sensitive change is recorded with user, table and timestamp.
- **Role-based access**: five roles, each limited to the screens and endpoints it needs.

| Role | Can do |
| --- | --- |
| Administrator | everything, including user roles, teams and hospitals |
| Emergency Operator | incidents, dispatch, team view |
| Field Officer | team status and assignments |
| Warehouse Manager | inventory, allocations, resources |
| Finance Officer | transactions and financial reports |

## Architecture

```text
Next.js dashboard  ──►  FastAPI (JWT, role checks)  ──►  SQL Server
  (App Router, Recharts)       40+ REST endpoints        16 tables · 7 triggers · 7 views · 19 indexes
```

### Database design (`DB Querires/table_Creation_Insertion.sql`)

- **16 tables** with foreign keys and unique constraints (users and roles, locations, emergency reports, rescue teams and assignments, warehouses, resources, inventory, allocations, hospitals, patient admissions, financial transactions, approval requests, audit logs, stock alerts).
- **7 triggers** keep related data consistent: team status on assignment and completion, inventory deduction on allocation (with rollback when stock is short), bed counts on admission and discharge, and an audit entry for each financial transaction.
- **7 views** back the dashboards: active emergencies, inventory status, financial summary, team status and hospital capacity.
- **19 indexes** on the columns used for filtering (disaster type, severity, status, dates, resource and warehouse). Two endpoints, `/api/performance/test-view` and `/api/performance/test-index`, exist to compare queries with and without them.
- Multi-step operations run in transactions and roll back on error.

### API (`backend/main.py`)

Authentication (`/register`, `/login`, `/api/users/me`), incidents (`/api/incidents`, approve, assign a team, resolve, allocate a resource), teams and hospitals, inventory and allocations, approvals, financial transactions with audit, reports, audit logs, and public endpoints for citizen reports. Interactive docs are served at `/docs` when the API is running.

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js (App Router), React, TypeScript, Tailwind CSS, Radix UI, Recharts, React Hook Form with Zod, Framer Motion |
| Backend | Python, FastAPI, Pydantic, `python-jose` (JWT), `pyodbc` |
| Database | Microsoft SQL Server (T-SQL triggers, views, indexes) |

## Run it locally

**1. Database.** Create a database named `DisasterMIS` in SQL Server and run `DB Querires/table_Creation_Insertion.sql`. It creates the schema, objects and sample data.

**2. Backend.**

```bash
cd backend
python -m venv venv && venv\Scripts\activate     # source venv/bin/activate on macOS/Linux
pip install -r requirements.txt
cp .env.example .env                               # set DB_CONN_STR and SECRET_KEY
uvicorn main:app --reload                          # http://127.0.0.1:8000
```

**3. Frontend.**

```bash
cd frontend
npm install
npm run dev                                        # http://localhost:3000
```

The frontend calls the API at `http://127.0.0.1:8000` (see `frontend/src/lib/api.ts`).

## Known limitations and next steps

- Passwords are hashed with SHA-256. Moving to bcrypt or Argon2 with a per-user salt is the next security step.
- The frontend API base URL is fixed in code; it should come from an environment variable.
- Automated tests and a Docker setup are not in place yet.

## Author

Built by **Mannan Jaffery**: [Portfolio](https://mannan.is-a.dev) · [LinkedIn](https://www.linkedin.com/in/mannan-jaffery) · [GitHub](https://github.com/MannanJaffery)
