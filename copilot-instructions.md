## Project
ASP.NET Core, Clean Architecture (API / Application / Core / Infrastructure layers).
Tea plantation management system. Backend only for now — digitizes harvest tracking,
land cleaning tasks, and payroll. Frontend (React) not started yet, ignore UI folder.

## Roles
- Admin: full read/write (assigns tasks, runs payroll)
- Owner: same visibility as Admin, read-only, no write access
- Checker: enters harvest weight only, no other access
- Employee: read-only, own data only (salary, tasks, attendance)

## Domain rules
- Harvest assignment (employee <-> land block) is recurring/default, set rarely
- Cleaning task assignment is ad-hoc, set per-task by Admin every time
- Every LandBlock tracks last-cleaned date + full cleaning history (who, when)
- EPF: 8% employee / 12% employer. ETF: 3% employer only. Keep both configurable
  in settings, never hardcoded.

## Architecture
- Core: entities and domain logic only. No dependency on other layers.
- Application: use cases (CQRS commands/queries) and interfaces.
- Infrastructure: EF Core, external services. Implements Application interfaces.
- API: controllers, dependency injection wiring, host.

## Adding a new entity (follow this order)
1. Entity class in Core/Entities
2. Commands/queries in Application/Features/{EntityName}
3. EF Core configuration + migration in Infrastructure
4. Controller endpoint in API

## Commands
- Build: `dotnet build` from solution root
- Test: `dotnet test` from solution root
- Run API: `dotnet run --project src/API`

## Conventions
- Match existing naming and folder patterns in each layer before adding new code
- Never put secrets in appsettings.json — use dotnet user-secrets locally