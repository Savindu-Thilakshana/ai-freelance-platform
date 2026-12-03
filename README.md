# AI Projects and Services Freelancing Platform
PUSL2019 Group Project, 2026/2027

## Tech stack
Next.js, TypeScript, Tailwind CSS, Microsoft SQL Server (SSMS 2022)

## Team
| Member | Name | GitHub | Area |
|---|---|---|---|
| 1 | | | User Management & Auth |
| 2 | | | Freelancer Profiles & Skills |
| 3 | | | Client & Project Management |
| 4 | | | Proposals & Assignments |
| 5 | | | Payments |
| 6 | | | Services, Reviews & Reports |

## Setup
1. Install Node.js (LTS) and SQL Server + SSMS 2022.
2. Clone the repo and run `npm install`.
3. In SSMS, run the scripts in `/database` in numeric order (01 to 07).
4. Copy `.env.example` to `.env.local` and fill in your database details.
5. Run `npm run dev` and open http://localhost:3000

## Demo accounts (fake data only)
| Role | Email | Password |
|---|---|---|
| Freelancer | | |
| Client | | |
| Admin | | |
| Manager | | |

## Database script order
01_create_database, 02_tables, 03_constraints_indexes, 04_sample_data, 05_views_functions, 06_procedures_triggers, 07_test_queries

Each member's own scripts are in `database/members/`.