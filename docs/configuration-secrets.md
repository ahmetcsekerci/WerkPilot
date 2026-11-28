# Configuration and secrets

This guide describes the committed configuration and startup code. Public demo
accounts and local infrastructure passwords are intentional evaluation defaults.
Keep real service credentials out of committed files.

## Configuration precedence

The API uses `WebApplication.CreateBuilder(args)` without replacing its default
application configuration providers. For ordinary application settings, later
sources override earlier sources:

1. `appsettings.json`
2. `appsettings.{Environment}.json`
3. .NET user-secrets in Development
4. Environment variables
5. Command-line arguments

Environment variables use `__` for nested keys: `Gemini:ApiKey` becomes
`Gemini__ApiKey`. User-secrets do not override an environment variable with the
same key. Compose's `environment` entries are container environment variables.

From the repository root:

```bash
dotnet user-secrets set 'Gemini:ApiKey' '<your-key>' --project src/OmniFlow.Api
```

The API project already declares a `UserSecretsId`. User-secrets stay outside
the repository and are intended for local development; use a deployment secret
store for a real hosted environment.

## Actual defaults

| Setting | Base configuration | Development / root Compose |
|---|---|---|
| `ConnectionStrings:DefaultConnection` | Empty; startup requires a value. | Development: localhost PostgreSQL, `OmniFlowDb`, `postgres` / `postgres`. Compose: host `postgres`. |
| `Messaging:Transport` | `RabbitMq` | Development: `InMemory`. Compose explicitly selects `RabbitMq`, host `rabbitmq`. |
| `Quartz:UseInMemoryStore` | `false` | PostgreSQL job store remains enabled. Integration tests override it to `true`. |
| `Storage:Provider` / `Storage:Root` | `Local` / `storage/uploads` | Compose mounts `uploads` at `/app/storage`. |
| `Gemini:ApiKey` | Empty | Development contains `[GCP_API_KEY]`, a non-empty placeholder; see below. |
| `Email:Host` | Empty; email is logged rather than sent. | Compose: `mailpit:1025`, STARTTLS disabled. |
| `Sso:Oidc:Enabled` / `Ldap:Enabled` | `false` | Remain disabled unless overridden. |
| `Telegram:BotToken` / `Otlp:Endpoint` | Empty | No Telegram client/webhook registration or OTLP exporter unless configured. |
| `Multitenancy:AllowHeaderFallback` | `false` | Remains disabled; tenant normally comes from the authenticated claim. |
| `Swagger:Enabled` | Not present in JSON | Code default: enabled in Development, disabled otherwise. |

See the source [base settings](../src/OmniFlow.Api/appsettings.json),
[Development settings](../src/OmniFlow.Api/appsettings.Development.json),
[Compose file](../docker-compose.yml) and
[startup code](../src/OmniFlow.Api/Program.cs).

## Gemini and local-only triage

`AiTriageService` checks whether the key is empty, not whether it is a placeholder.
The committed Development placeholder can therefore trigger an outbound request
to Google before the service falls back to keyword classification. Supplying a
real key sends ticket titles and descriptions to the configured Gemini model.
Predictions remain advisory and do not change ticket priority or category.

For local keyword triage, explicitly override the key with an empty value:

```bash
Gemini__ApiKey='' dotnet run --project src/OmniFlow.Api --launch-profile http
```

For Compose, merge an override into the API service. Run from the repository root:

```bash
docker compose -f docker-compose.yml -f - up --build <<'YAML'
services:
  api:
    environment:
      Gemini__ApiKey: ""
YAML
```

Setting a host shell variable alone does not pass it through to a container
unless the Compose definition references or forwards it. The override above
sets the container variable directly. Image/package downloads are still needed
for a first build; this setting only disables the Gemini request.

## Optional integrations

| Integration | Settings |
|---|---|
| Gemini | `Gemini:ApiKey`, optionally `Gemini:Model`. |
| SMTP | `Email:Host`, `Port`, `UseSsl`, `UseStartTls`, `Username`, `Password`, `FromAddress`, `FromName`. |
| External OIDC | `Sso:Oidc:Enabled`, `Authority`, `ClientId`, `ClientSecret`, optional provisioning settings, and `Sso:SpaCallbackUrl`. |
| LDAP | `Ldap:Enabled`, host, port, TLS, bind and search settings in the committed `Ldap` section. |
| Telegram | `Telegram:BotToken`, `WebhookUrl`, `WebhookSecret`; recipient accounts also need a linked chat. |
| RabbitMQ | `Messaging:Transport=RabbitMq` and `RabbitMq:Host`, `VirtualHost`, `Username`, `Password`. |
| OTLP | `Otlp:Endpoint`; `/metrics` remains available even without an exporter. |
| S3-compatible attachments | `Storage:Provider=S3` and the `Storage:S3` section. |

Frontend `VITE_*` variables are public build-time settings, not secrets. See the
[frontend README](../src/omniflow-ui/README.md) for endpoint/proxy configuration.

## Storage

The Local provider resolves `Storage:Root` relative to the process working
directory. With the API Docker image it is `/app/storage/uploads`; root Compose
mounts the parent `/app/storage` as a named volume. Uploaded files are not served
as public static files; the API handles attachment requests.

To try S3-compatible storage, `docker compose --profile s3 up --build` also starts
MinIO. **That profile does not switch the API's storage provider.** Supply these
container environment settings through an additional Compose override or your
deployment configuration:

```text
Storage__Provider=S3
Storage__S3__ServiceUrl=http://minio:9000
Storage__S3__BucketName=werkpilot-uploads
Storage__S3__AccessKey=minioadmin
Storage__S3__SecretKey=minioadmin
Storage__S3__ForcePathStyle=true
```

These keys match the local MinIO service only. For AWS, omit `ServiceUrl`, set
`Region` and supply suitable credentials. The implementation creates the bucket
if absent, so its credentials need the relevant permissions.

## Certificates and hosted environments

Outside Development, startup requires paths to signing and encryption PFX
certificates. The helper creates a self-signed pair for evaluation:

```bash
CERT_PASSWORD='<evaluation-password>' bash scripts/generate-certs.sh ./certs
```

Set both paths and passwords, mounting the certificate directory when needed:

```text
OpenIddict__SigningCertificate__Path=/certs/signing.pfx
OpenIddict__SigningCertificate__Password=<evaluation-password>
OpenIddict__EncryptionCertificate__Path=/certs/encryption.pfx
OpenIddict__EncryptionCertificate__Password=<evaluation-password>
```

The helper's default password is `changeit` if `CERT_PASSWORD` is omitted.
Keep generated certificates private. Configuring these certificates is necessary
for non-Development startup; it does not make the demo production-ready.

The API **always** applies migrations and invokes `DatabaseSeeder`; there is no
environment guard or documented switch to disable demo seeding. Seed account
passwords are set when missing accounts are created, and the admin's seeded
roles are reconciled on startup. Account management alone should not be treated
as disabling this behavior.

For a hosted deployment, review the seeding behavior, HTTPS/reverse-proxy setup,
real credentials, `App:SpaBaseUrl`, `Sso:SpaCallbackUrl`, `Cors:AllowedOrigins`,
storage persistence and exposed infrastructure endpoints. The included Compose
files are evaluation configurations, not a deployment-hardening procedure.

## Health and observability

Both application images run as non-root and listen on container port 8080.
The UI image has a Docker `HEALTHCHECK`. The chiseled API image does **not**
contain a Docker health-check command; an orchestrator can probe its HTTP routes:

| API route | Meaning |
|---|---|
| `/health/live` | Process liveness; no dependency check. |
| `/health/ready` | Database connectivity; does not check every integration. |
| `/metrics` | Anonymous Prometheus scrape endpoint. |

These routes are reachable through the API port; the UI nginx configuration
only proxies `/api`, `/connect` and `/hubs`.

```bash
docker compose -f docker-compose.yml -f docker-compose.observability.yml up --build
```

The optional stack adds an OpenTelemetry collector, Tempo, Prometheus and
Grafana, and sets `Otlp:Endpoint` for the API. Grafana is at
<http://localhost:3000> with **anonymous admin access** for local evaluation.
Other published ports and data-source configuration are in the
[observability Compose file](../docker-compose.observability.yml).

## Exposed credentials

Revoke or rotate an exposed credential first. Remove it from active files,
assess its use, and coordinate any necessary Git history cleanup separately.
Do not put secret values into shell command history or public issue reports.
See [SECURITY.md](../SECURITY.md) for private reporting.
