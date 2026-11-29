# sroksmart-backend

Backend repository for **SROKSMART** (local-service discovery platform, Phnom Penh).

## Tech Stack (Architecture Spec)
- **Java 21** · **Spring Boot 3.3.6** · **Maven**
- **PostgreSQL 16** (+ Flyway migrations & pgvector)
- **Redis** caching
- **OAuth2 Resource Server** (Keycloak / Auth0)
- **Spring AI** (Gemini) & **MinIO** object storage

## Team Git Workflow (Sameth & Panha)
To avoid push conflicts and accidental overwrites:
- `main` — **Protected** (Pull Requests only; direct pushes and force pushes are blocked).
- `dev` — Shared integration branch.
- `sameth` — Sameth's working branch (branched from `dev`).
- `panha` — Panha's working branch (branched from `dev`).

### Daily Flow
1. Pull latest `dev` before starting or pushing:
   ```bash
   git fetch origin
   git merge origin/dev
   ```
2. Push only to your own branch (`git push origin sameth` or `git push origin panha`).
3. Open a **Pull Request** on GitHub from your branch into `dev` (and from `dev` into `main` once tested).
