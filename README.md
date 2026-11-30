# Five-Leaf-Clover_HK


## System Name: CARE Eats (Customized Allergy and Restriction Engine)
## Team Leader: Noorjahan Kazi
## Members (6):
- Noorjahan Kazi
- Selma Bédoui
- Chahd Hamada
- Wijdane Khamali
- Serena Zafari
- Sarah El Mzouri

## Languages:
- Java (Backend)

## Database
- Shared PostgreSQL/Supabase setup, isolated local development, migrations and optional demo data: [backend/DATABASE.md](backend/DATABASE.md).

## Demo platform

The demo uses only local containers and synthetic data. The public `web` service serves the Vite
production build on port 80 and proxies `/api`, `/login`, and `/logout` to the Spring Boot backend.
The backend uses Postgres 17 and loads the repository migrations and idempotent demo seed.

Demo logins:

| Role | Email | Password |
|---|---|---|
| Customer | `customer@careeats.com` | `Customer123!` |
| Restaurant | `restaurant@careeats.com` | `Restaurant123!` |
| Courier | `courier@careeats.com` | `Courier123!` |
| Operator | `operator@careeats.com` | `Operator123!` |

## Commit Guides
- To be able to log time per member, submit commit comment with the time allocated for that task.
- Every merge to main must be approved by 2 other members.
