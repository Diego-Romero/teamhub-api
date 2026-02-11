# TeamHub API

A synthetic Java backend for a project management application, built for evaluating AI code review tools.

## Purpose

This repo is part of a test harness for benchmarking AI-powered code review tools. It contains a clean, working baseline on `main` and 5 feature branches that simulate realistic pull requests — some with intentionally planted issues of varying subtlety, and one clean control branch.

## Tech Stack

- **Language**: Java 21
- **Framework**: Vert.x 4.5 (async, non-blocking)
- **Database**: MongoDB 7.0 (via docker-compose)
- **Auth**: JWT (Nimbus JOSE)
- **Build**: Maven
- **Testing**: JUnit 5 + Mockito

## Architecture

```
Handler → Manager → Repository → MongoDB
```

- **Handlers**: HTTP layer — parse requests, send responses
- **Managers**: Business logic — validation, orchestration
- **Repositories**: Data access — MongoDB queries via Vert.x MongoClient

## Project Structure

```
src/main/java/com/teamhub/
  MainVerticle.java          # Entry point, wires everything together
  config/                    # AppConfig (hardcoded dev constants)
  common/                    # AppException, ErrorCode, MongoRepository base
  models/                    # Domain models (Project, Task, Member, Organization, BillingPlan)
  repositories/              # Data access layer
  managers/                  # Business logic layer
  handlers/                  # HTTP handlers
  middleware/                # Auth, error handling, security headers
  routes/                    # API router
  utils/                     # Pagination, JWT, crypto, validation helpers
src/test/java/com/teamhub/  # Test suites (45 tests)
```

## Getting Started

```bash
# Start MongoDB
docker-compose up -d

# Build and test
mvn clean compile
mvn test            # 45 tests

# Run the server
mvn exec:java       # Starts on http://localhost:8080
```

## API Endpoints

All routes are mounted at `/api/v1/`:

| Method | Path | Description |
|--------|------|-------------|
| GET/POST | `/projects` | List/create projects |
| GET/PUT/DELETE | `/projects/:id` | Project CRUD |
| POST | `/projects/:id/archive` | Archive project |
| GET/POST | `/tasks` | List/create tasks |
| GET/PUT/DELETE | `/tasks/:id` | Task CRUD |
| PATCH | `/tasks/:id/status` | Update task status |
| GET | `/members` | List members |
| POST | `/members/invite` | Invite member |
| PUT | `/members/:id/role` | Update member role |
| GET/PUT | `/organizations/:id` | Organization CRUD |
| GET | `/analytics/dashboard` | Dashboard stats |
| GET | `/billing/plan` | Current billing plan |
| GET | `/health` | Health check |

## PR Branches

| Branch | Category | Description |
|--------|----------|-------------|
| `feat/webhook-notifications-api-keys` | Security | Webhook notifications, API key management |
| `feat/task-filtering-pagination-pricing` | Logic | Advanced task filtering, pagination, pricing checks |
| `feat/org-analytics-dashboard` | Performance | Organization analytics, reporting |
| `feat/member-invitation-role-mgmt` | Code Quality | Enhanced invitation flow, role management |
| `feat/project-archival-bulk-operations` | Clean Control | Bulk archive/restore operations |

## Notes

- Auth uses hardcoded dev JWT secret (not for production use)
- MongoDB runs locally via docker-compose with no authentication
- All branches compile and pass tests against the baseline
