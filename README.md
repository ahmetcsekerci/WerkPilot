# WerkPilot

## 🚀 [Live Demo — werkpilot.duckdns.org](https://werkpilot.duckdns.org/)

**Multi-tenant HR and IT service management, built with .NET 10 and React.**

WerkPilot brings employee requests, IT support tickets and approval chains into
one workspace. Tenant administrators can configure ticket fields, workflow
transitions, role permissions, grid layouts and translation overrides at runtime.

This is a personal portfolio project by
[Ahmet Sekerci](https://github.com/ahmetcsekerci), published for recruiters and
technical reviewers. It demonstrates backend domain modeling, authorization,
event-driven processing and a schema-driven React interface. The solution and
source namespaces retain the earlier internal name **OmniFlow**.

**[Review guide](docs/review-guide.md)** ·
**[Architecture](docs/architecture.md)** ·
**[Configuration](docs/configuration-secrets.md)**

## Try the demo

Sign in with `admin@werkpilot.com` / `Admin@123` for the broadest view. These
public demo credentials are also the defaults seeded into a fresh local database.

| Account | Seeded Identity roles | Password |
|---|---|---|
| `admin@werkpilot.com` | Administrator, HRAdmin, ITAgent, Requester, PlatformAdmin | `Admin@123` |
| `bob@omniflow.com` | ITAgent | `Demo@12345` |
| `charlie@omniflow.com` | HRAdmin | `Demo@12345` |
| `alice@omniflow.com` | Requester | `Demo@12345` |

Start with **Tickets**, open a ticket to inspect its workflow and audit trail,
then explore **Ticket Templates** and **Human Resources**.
The [review guide](docs/review-guide.md) includes direct routes and source links.
Use fictional data in the shared demo. Its deployed version may lag behind this
repository; the source describes the current implementation.

## Implemented capabilities

| Area | What the current implementation does |
|---|---|
| Ticketing | Template-defined fields, validated ticket creation, assignment, comments, attachments, state transitions and audit history. React Flow provides a visual workflow editor within the supported ticket states. |
| Approvals | Sequential chains for tickets and leave requests, with specific-user, role and manager resolution, plus delegation. |
| HR workspace | Employee directory and profiles, organization chart, leave, assets, expenses, onboarding checklists, personal goals, skills, certificates and training completion records. |
| Tenant administration | Tenant provisioning, role/permission and service-desk visibility matrices, grid presentation overrides and translation overrides. |
| AI-assisted triage | Advisory category/priority predictions, persisted separately from the ticket. Gemini is optional; unavailable calls fall back to keyword classification. |
| Notifications and scheduling | In-app notifications with SignalR, optional email/Telegram delivery, scheduled SLA breach checks and cron-based email summaries. |
| Analytics | Ticket status/priority distributions, volume trends, resolution and SLA indicators, and a ticket-status CSV endpoint. See the metric definitions in the review guide. |
| Identity and operations | OpenIddict password/refresh/custom grants, TOTP MFA and recovery codes, optional external OIDC/LDAP, structured logs, health endpoints and OpenTelemetry instrumentation. |

The reusable grid supports server-side paging, sorting, search and column
filters. Grouping and CSV export, where enabled, operate on the **current page**.
Some specialized screens use their own tables.

This is an engineering demonstration with implemented workflows and documented
boundaries, rather than a production-readiness claim. In particular, the separate
form-designer and SLA-matrix screens persist configuration that is not yet wired
into ticket creation and breach escalation. The template editor and base SLA
configuration drive those paths today. Details are in
[current scope and limitations](docs/review-guide.md#current-scope-and-limitations).

## Technology and structure

The backend is a layered monolith using Clean Architecture, CQRS handlers and
domain behavior. It uses EF Core with PostgreSQL 17/JSONB, MediatR,
FluentValidation, Stateless, ASP.NET Core Identity, OpenIddict, MassTransit and
Quartz. The frontend uses React 19, TypeScript, Vite 8, Ant Design 6 and React Flow.

| Directory | Responsibility |
|---|---|
| [`OmniFlow.Domain`](src/OmniFlow.Domain) | Entities, value objects, domain rules and event contracts; references MediatR.Contracts. |
| [`OmniFlow.Application`](src/OmniFlow.Application) | Commands, queries, handlers, validation and service interfaces. |
| [`OmniFlow.Infrastructure`](src/OmniFlow.Infrastructure) | EF Core, Identity, messaging, storage, scheduling and integrations. |
| [`OmniFlow.Api`](src/OmniFlow.Api) | HTTP endpoints, authentication, SignalR hubs and dependency composition. |
| [`omniflow-ui`](src/omniflow-ui) | React application, shared grid/form renderers and feature screens. |
| [`tests`](tests) | xUnit application tests and HTTP integration tests using Testcontainers/PostgreSQL. |

Tenant-owned entities derived from `AuditableEntity` receive tenant and
soft-delete query filters. Platform, Identity and infrastructure records have
different scopes; this is application-level isolation in a shared database.
See [architecture](docs/architecture.md) for the boundaries and tradeoffs.

## Run locally for evaluation

The [license](LICENSE) permits local evaluation, including cloning, building,
running and testing. Reuse and production use require separate permission.
No third-party service account is required for the core demo.

### Docker

Requires Docker with Compose v2.

```bash
git clone https://github.com/ahmetcsekerci/WerkPilot.git
cd WerkPilot
docker compose up --build
```

Startup applies database migrations and runs the demo seeder. The first build
downloads packages and container images; allow time for the API to initialize.

| Service | Local address |
|---|---|
| UI | <http://localhost:5173> |
| API Swagger UI (Development default) | <http://localhost:5226/swagger> |
| API readiness | <http://localhost:5226/health/ready> |
| Mailpit inbox | <http://localhost:8025> |
| RabbitMQ management | <http://localhost:15672> (`guest` / `guest`) |

Compose starts PostgreSQL, RabbitMQ, Mailpit, the API and the UI in Development
mode. Its published ports and demo credentials are intended for a trusted local
machine. The committed Development Gemini value is a placeholder: it can cause a
failed outbound AI request before fallback. For local triage without that call,
use the explicit empty-key override in the
[configuration guide](docs/configuration-secrets.md#gemini-and-local-only-triage).

To stop the stack, run `docker compose down`. To also delete its database and
upload volumes, run `docker compose down -v` **only when you want to discard the
local demo data**.

### .NET and Vite

Requires the **.NET 10 SDK**, **Node.js 24** (matching the frontend Docker build),
and PostgreSQL 17. Start the database, or supply your own connection string:

```bash
docker compose up -d postgres
```

In one terminal, from the repository root:

```bash
# Empty key keeps ticket triage local; Development selects InMemory messaging.
Gemini__ApiKey='' dotnet run --project src/OmniFlow.Api --launch-profile http
```

In another terminal:

```bash
cd src/omniflow-ui
npm ci
npm run dev
```

The default Development connection is `localhost:5432`, database `OmniFlowDb`,
user/password `postgres` / `postgres`. RabbitMQ is unnecessary for this path;
Quartz still uses PostgreSQL. Vite proxies `/api`, `/connect` and `/hubs` to
`http://localhost:5226`. Email delivery needs SMTP configuration or Mailpit.

## Build and tests

```bash
dotnet build OmniFlow.slnx
dotnet test tests/OmniFlow.Application.UnitTests/OmniFlow.Application.UnitTests.csproj

# Requires a running Docker daemon: starts disposable PostgreSQL containers.
dotnet test tests/OmniFlow.Api.IntegrationTests/OmniFlow.Api.IntegrationTests.csproj

cd src/omniflow-ui
npm ci
npm run build
npm run lint
```

Tests cover application validation, grid behavior, workflows and HR handlers,
plus HTTP authentication, permissions, tenant isolation, attachments,
notifications and admin configuration. Test discovery provides the current count;
no fixed count or coverage percentage is asserted here.

GitHub Actions workflow files have been removed. These are **manual local
checks**, not checks that currently run on every push. Dependabot configuration
remains in [`.github/dependabot.yml`](.github/dependabot.yml).

## Configuration and deployment

[Configuration and secrets](docs/configuration-secrets.md) documents the actual
defaults, optional integrations, storage, certificates and observability stack.
The provided Compose stack is for evaluation. The seeder runs in every
environment, so changing the environment name alone does not remove demo data
or public accounts.

## Author and development approach

**[Ahmet Sekerci](https://github.com/ahmetcsekerci)** — project direction,
architecture, domain modeling and implementation review.

Development used AI assistance, including Claude Code, for implementation,
scaffolding, tests and documentation. The repository is presented for review of
the resulting code and engineering decisions; AI assistance is part of the
development process, separate from the optional Gemini ticket-triage feature.

## License and feedback

Copyright © 2026 Ahmet Sekerci. This is a **proprietary portfolio project** with
limited local evaluation permission, not an open-source release. See
[LICENSE](LICENSE) for the full terms.

For feedback, see [CONTRIBUTING.md](CONTRIBUTING.md). Report security issues
privately as described in [SECURITY.md](SECURITY.md).
