# UI schema customization

**Status: implemented for grid presentation.** The earlier proposal to move
UI schemas into the database has been superseded by the implementation below.
Forms, endpoints and actions remain controlled by shipped code or ticket templates.

## Runtime behavior

[`BuiltInUiSchemas`](../src/OmniFlow.Api/UiSchemas/BuiltInUiSchemas.cs) supplies
the default schema for each supported entity and the caller's role.
[`UiSchemaController`](../src/OmniFlow.Api/Controllers/UiSchemaController.cs)
loads the tenant override through
[`UiSchemaService`](../src/OmniFlow.Infrastructure/UiSchemas/UiSchemaService.cs)
and overlays presentation values.

| Schema part | Source of the effective response |
|---|---|
| Grid title and columns | Tenant override when present; built-in defaults otherwise. |
| Grid endpoint, toolbar actions and row actions | Built-in schema for the current caller. |
| Form and widgets | Built-in schema for the current caller. |

The editor at `/settings/layouts` supports column visibility, order, width,
sorting and filter flags. It does not introduce new backend fields or arbitrary
forms. Writes require the `uischema.manage` permission.

Overrides are JSONB records keyed uniquely by `(TenantId, EntityType)`.
The service caches the tenant's overrides in process for ten minutes and
invalidates its local cache on writes. Revert soft-deletes the override;
customizing again restores that record. A malformed JSON override falls back
to the built-in schema on the normal read path.

The normal merge always restores endpoints, actions, forms and widgets from the
built-in schema. Backend authorization remains responsible for access checks;
changing presentation does not grant an API permission. Cache invalidation is
local to the API process, so other instances can retain cached values until expiry.

## Endpoints

| Method and path | Purpose |
|---|---|
| `GET /api/uischema/{entityType}` | Effective schema for the caller. |
| `GET /api/uischema/admin/customizable` | Supported types and customization status. |
| `GET /api/uischema/admin/{entityType}` | Default plus raw tenant override for editing. |
| `PUT /api/uischema/admin/{entityType}` | Save an override. |
| `DELETE /api/uischema/admin/{entityType}` | Revert to the default. |

## Separate form mechanisms

Ticket creation obtains its fields from `TicketTemplate.Fields` through
`GET /api/uischema/forms/tickets/{templateId}`. The template editor configures
those fields, and the ticket aggregate validates submitted values.

The separate `/settings/form-designer` page stores service-desk
`TicketFormSchema` records through `/api/forms/schemas`. Those records are
editable and persisted, but are not consumed by the current ticket-creation
renderer. They should not be described as replacing template-driven forms.

## Verification

[`UiSchemaOverrideTests`](../tests/OmniFlow.Api.IntegrationTests/UiSchemaOverrideTests.cs)
checks defaults, override/revert behavior, permission restrictions, tenant scope
and restoration of security-sensitive schema parts. It uses the real HTTP host
and disposable PostgreSQL, so execution requires Docker.
