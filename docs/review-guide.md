# Reviewer guide

WerkPilot is a personal engineering portfolio project. This guide helps a
recruiter understand the product quickly and gives a technical reviewer direct
paths into the implementation. Start with the [README](../README.md) for demo
access, local setup and evaluation terms.

## A short product walkthrough

Use `admin@werkpilot.com` / `Admin@123`. The shared hosted demo can run an older
build; local evaluation follows the repository version. Avoid changing shared
permissions, templates or tenant status while others are reviewing the demo.

| Step | Route after sign-in | What to inspect |
|---|---|---|
| 1 | `/tickets` | Seeded requests, filtering, sorting and paging; open a ticket for comments, attachments, transitions and audit history. |
| 2 | `/templates` | Template fields and the workflow editor at `/templates/{id}/workflow`. |
| 3 | `/approvals` | The current user's pending approval steps; a fresh approval may need to be created locally. |
| 4 | `/directory`, `/orgchart`, `/hr/center` | Employee records, reporting structure and self-service HR. |
| 5 | `/hr/okrs`, `/hr/skills`, `/hr/trainings` | Goals, skills/certificates and training completion tracking. |
| 6 | `/settings/permissions`, `/settings/visibility`, `/settings/layouts` | Role mappings, service-desk visibility and bounded grid customization. |
| 7 | `/analytics/dashboard`, `/admin/logs`, `/platform/tenants` | Operational summaries, application logs and tenant provisioning surfaces. |

For role comparisons, use the Requester, ITAgent and HRAdmin accounts listed in
the README. Role-dependent menus are intentional. For isolated experiments,
use a local database rather than changing the shared demo's administration.

## Suggested technical reading order

| Topic | Entry points | What to assess |
|---|---|---|
| Composition and runtime | [Program.cs](../src/OmniFlow.Api/Program.cs), [architecture](architecture.md) | Project boundaries, authentication, service registrations, middleware and startup behavior. |
| Domain behavior | [Ticket.cs](../src/OmniFlow.Domain/Entities/Ticket.cs), [creation handler](../src/OmniFlow.Application/Tickets/Commands/CreateTicketCommandHandler.cs) | Dynamic-field validation, state changes, audits and persistence boundaries. |
| Workflows and approvals | [WorkflowValidator](../src/OmniFlow.Application/Tickets/Workflow/WorkflowValidator.cs), [ApprovalRequestBuilder](../src/OmniFlow.Application/Approvals/ApprovalRequestBuilder.cs) | Supported transitions, approval resolution and invariants. |
| Tenant isolation | [DbContext](../src/OmniFlow.Infrastructure/Persistence/OmniFlowDbContext.cs), [TenantService](../src/OmniFlow.Api/Services/TenantService.cs), [CriticalPathTests](../tests/OmniFlow.Api.IntegrationTests/CriticalPathTests.cs) | Filter scope, claims, deliberate filter bypasses and cross-tenant rejection tests. |
| Authorization | [PermissionService](../src/OmniFlow.Infrastructure/Authorization/PermissionService.cs), [PermissionMatrixTests](../tests/OmniFlow.Api.IntegrationTests/PermissionMatrixTests.cs) | Tenant role mappings and server policy enforcement. |
| Dynamic UI | [UiSchemaController](../src/OmniFlow.Api/Controllers/UiSchemaController.cs), [DynamicPage](../src/omniflow-ui/src/shared/components/dynamic/DynamicPage.tsx), [schema guide](ui-schema-customization.md) | Presentation overrides, protected schema parts and shared rendering. |
| Integration boundaries | [AiTriageService](../src/OmniFlow.Infrastructure/Services/AiTriageService.cs), [SLA consumer](../src/OmniFlow.Infrastructure/Messaging/Consumers/TicketSlaBreachConsumer.cs) | Advisory model results, fallback behavior and background tenant scope. |
| Verification | [application tests](../tests/OmniFlow.Application.UnitTests), [HTTP tests](../tests/OmniFlow.Api.IntegrationTests) | Assertions and test setup, rather than a badge or fixed test count. |

## Current scope and limitations

These are boundaries of the current source, not promises of completed features.

| Area | Current boundary |
|---|---|
| Workflow configuration | Transitions and policies are configurable within compiled `TicketState` values; arbitrary new domain states need a code change. |
| UI layout editor | Changes grid presentation. It does not replace endpoints, actions, forms, widgets or server authorization. Its cache is per process. |
| Separate form designer | Persists `TicketFormSchema` records, but ticket creation uses `TicketTemplate.Fields`. The separate records are not connected to the ticket renderer. |
| SLA escalation matrix | Persists `SlaPolicyRule` records. Creation currently uses base `SLAConfiguration` resolution targets, and breach notifications target the assignee; the matrix's escalation levels are not consumed by that path. |
| Grid | Server-side paging/sorting/filtering on shared-grid endpoints; some localized projections are materialized before those operations. Grouping and enabled CSV export cover the loaded page. Specialized screens vary. |
| Executive metrics | The indicator labeled “First-time Resolution” is the share of resolved/closed tickets without a recorded SLA-breach notification. It does not measure repeat contacts. Breach rate uses recorded breach notifications, not an independent historical SLA reconstruction. |
| Scheduled reports | Cron schedules dispatch HTML ticket summaries by email. The saved `Format` field does not change the dispatcher into a PDF/CSV export engine. The separate ticket-status CSV endpoint is not a universal analytics export. |
| HR and training | Record-management and self-service workflows. Training records store completion and submitted scores; this is not a course-content platform or an independently scored assessment engine. Payroll-related model types do not imply a complete payroll product. |
| AI triage | Optional Gemini call or keyword fallback, stored as advice. The request awaits triage after saving the ticket; failures are tolerated, but latency can affect the response. |
| Localization | English, Turkish and German catalogs with tenant overrides for catalogued keys; some interface text remains hard-coded in English. |
| Identity | The SPA currently uses password/refresh grants plus optional external identity/MFA flows; it is not a demonstration of a SPA authorization-code-with-PKCE flow. |
| Deployment | Startup always seeds demo data/accounts. Compose publishes local services and optional Grafana anonymous admin access. The demo setup is not a hardened production baseline. |
| Verification | Backend test suites and frontend build/lint exist. No frontend automated-test script or committed GitHub Actions workflows are present. |

## Development process

Ahmet Sekerci directed architecture and domain modeling, with AI-assisted
implementation, scaffolding, tests and documentation, including Claude Code.
Assess the code, tests and tradeoffs directly. AI-assisted development and the
optional in-product Gemini integration are separate aspects of this project.
