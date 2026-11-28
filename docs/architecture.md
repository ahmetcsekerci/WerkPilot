# Architecture

WerkPilot is a layered monolith: one ASP.NET Core API, one React SPA, a shared
PostgreSQL database and optional integration services. `OmniFlow` is the internal
solution/namespace name. The Compose evaluation stack also runs RabbitMQ and
Mailpit; local .NET development uses in-memory transport instead of RabbitMQ.

## Project boundaries

| Project | Direct project reference | Responsibility |
|---|---|---|
| `OmniFlow.Domain` | None | Domain entities, value objects and events. It has a MediatR.Contracts package reference. |
| `OmniFlow.Application` | Domain | CQRS requests/handlers, FluentValidation, workflow validation, service interfaces and grid query helpers. |
| `OmniFlow.Infrastructure` | Application | EF Core, ASP.NET Core Identity, OpenIddict persistence, integrations, storage, scheduling and consumers. |
| `OmniFlow.Api` | Infrastructure | Controllers, token/authentication setup, middleware, hubs, built-in UI schemas and dependency composition. |
| `omniflow-ui` | No .NET project reference | React routes, state/context providers, feature screens and schema renderers over HTTP/SignalR. |

The dependency direction separates HTTP endpoints from the domain, but the
Application project does use EF Core query APIs and MassTransit abstractions.
CQRS here means separate request/handler types, not separate databases or event
sourcing. See [Program.cs](../src/OmniFlow.Api/Program.cs) for composition.

## Ticket lifecycle

1. The HTTP controller derives the acting user from authentication and dispatches
   a command through MediatR. Logging and validation behaviors wrap handlers.
2. `CreateTicketCommandHandler` loads the tenant-visible template and requester,
   resolves a deadline from base `SLAConfiguration` resolution targets and calls
   the ticket aggregate's creation method.
3. The aggregate validates template-defined data and creates an audit record.
   The handler stages the SLA schedule before saving; MassTransit's EF bus
   outbox uses the same DbContext.
4. After saving, MediatR publishes the ticket-created domain event. Notification
   and AI-triage handlers react; the advisory prediction is saved separately.
5. State transitions go through aggregate behavior and the configured Stateless
   workflow. Entering `WaitingForApproval` creates an approval chain, using the
   configured policy or an Administrator-role default.

Useful entry points:

- [Ticket aggregate](../src/OmniFlow.Domain/Entities/Ticket.cs)
- [Creation handler](../src/OmniFlow.Application/Tickets/Commands/CreateTicketCommandHandler.cs)
- [Transition handler](../src/OmniFlow.Application/Tickets/Commands/TransitionTicketCommandHandler.cs)
- [Approval builder](../src/OmniFlow.Application/Approvals/ApprovalRequestBuilder.cs)

## Tenant scope and authorization

`TenantService` resolves the authenticated `tenant_id` claim. An explicit scope
override supports seeding and consumers outside HTTP requests. The optional
`X-Tenant-Id` fallback is disabled by default; unresolved scope returns an empty
GUID rather than selecting the demo tenant.

`OmniFlowDbContext` installs a combined tenant/soft-delete filter on entities
derived from `AuditableEntity`. The save interceptor stamps tenant and audit
fields and converts deletion into soft deletion. This filter does not cover
every table: the tenant registry, Identity/OpenIddict records, SSO exchange
records and messaging infrastructure have separate roles and scopes.

A shared database plus application query filters is the isolation model; there
is no PostgreSQL row-level-security policy in this design. Platform provisioning
and selected background queries deliberately bypass filters and apply their own
scope. Those paths require review alongside ordinary filtered requests.

The permission catalog maps tenant roles to permission keys. A custom ASP.NET
Core policy provider/handler evaluates those permissions. Platform operations use
the separate `PlatformAdmin` Identity role; frontend route guards and menu
visibility complement the server checks.

- [Tenant resolution](../src/OmniFlow.Api/Services/TenantService.cs)
- [DbContext and filters](../src/OmniFlow.Infrastructure/Persistence/OmniFlowDbContext.cs)
- [Save interceptor](../src/OmniFlow.Infrastructure/Persistence/Interceptors/AuditableEntityInterceptor.cs)
- [Permission service](../src/OmniFlow.Infrastructure/Authorization/PermissionService.cs)
- [Tenant provisioning](../src/OmniFlow.Infrastructure/Identity/TenantProvisioningService.cs)

## Runtime customization

| Configuration | Persistence and behavior |
|---|---|
| Ticket fields/workflow | Tenant-scoped templates with JSON-backed definitions. Workflows use the compiled `TicketState` values. |
| Navigation | `AppMenu` records, interpreted by the frontend. |
| Interface text | Built-in language catalogs plus tenant translation overrides. This does not cover every hard-coded string. |
| Grid presentation | Built-in UI schemas plus tenant JSONB overrides; endpoints/actions/forms stay built-in for the current caller. |
| Permission/visibility matrices | Tenant-scoped mappings used by authorization and service-desk visibility logic. |

[UI schema customization](ui-schema-customization.md) explains the merge,
permission, caching and form boundaries. These mechanisms customize supported
behavior; they do not deploy arbitrary code or add new domain state values.

## Messaging, jobs and failure boundaries

MassTransit registers an EF Core transactional bus outbox, RabbitMQ or in-memory
transport, and consumers for approvals, leave, assets and SLA events. Quartz
uses PostgreSQL persistence with clustering unless explicitly configured for an
in-memory store. An SLA reconciliation job periodically checks overdue tickets;
a separate job dispatches due report summaries.

The outbox applies to bus messages staged in the saving unit of work. It does
not make all side effects atomic: MediatR domain-event handlers run after the
ticket save, AI calls are awaited within that request, and notification channels
have their own delivery/error handling. No exactly-once delivery guarantee is
claimed. In-memory transport is for local evaluation and tests.

AI predictions are advisory records. Missing/failed Gemini calls use a heuristic;
a persistence failure can leave a ticket without a prediction. A slow model call
can still increase ticket-creation latency because triage is awaited.

## Operations and tests

Serilog writes structured logs to the console and a database-backed log channel.
OpenTelemetry instruments HTTP, outbound HTTP and EF activity, with optional OTLP
export. `/metrics` is exposed separately; readiness checks database connectivity.
The non-root API image is chiseled; the UI uses unprivileged nginx.

The application test project exercises handlers, validators, workflow rules and
grid helpers. The HTTP integration suite boots the real API against disposable
PostgreSQL 17 via Testcontainers, including migrations and demo seeding. Its
factory substitutes in-memory transport/scheduling and raises rate limits.
The frontend has build/lint scripts, but no automated UI test script.

See [README](../README.md#build-and-tests) for commands and
[review guide](review-guide.md#current-scope-and-limitations) for implementation
limits. There are no committed GitHub Actions workflows at present.
