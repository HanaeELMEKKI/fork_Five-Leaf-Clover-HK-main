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

The deployable stack has three services:

- `frontend`: public nginx service serving the Vite production build and proxying API requests to the backend
- `backend`: Spring Boot API
- `db`: PostgreSQL 17 with a named volume

Push to the repository's default branch to publish `linux/amd64` images with [publish-demo-images.yml](.github/workflows/publish-demo-images.yml). The platform compose file is [demo/compose.yaml](demo/compose.yaml).

The local demo accounts are:

| Role | Email | Password |
|---|---|---|
| Customer | `customer@careeats.com` | `Customer123!` |
| Restaurant | `restaurant@careeats.com` | `Restaurant123!` |
| Courier | `courier@careeats.com` | `Courier123!` |
| Operator | `operator@careeats.com` | `Operator123!` |

## Commit Guides
- To be able to log time per member, submit commit comment with the time allocated for that task.
- Every merge to main must be approved by 2 other members.
