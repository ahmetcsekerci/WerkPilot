# Security policy

## Reporting a vulnerability

Report security issues privately to **ahmetcemaleddin@gmail.com** with the
affected commit, a description and, where possible, reproduction steps. If
private vulnerability reporting is enabled, you can also use
[GitHub's private reporting page](https://github.com/ahmetcsekerci/WerkPilot/security/advisories/new).
Do not post credentials or exploit details in public issues.

Please allow time to investigate before public disclosure. This is a personal
portfolio project; there is no published support SLA or security certification.

## Evaluation and deployment scope

The hosted demo is a shared evaluation workspace. Use fictional data only.
The repository intentionally includes public demo logins, local database/broker
passwords and Development cryptographic material. These are public defaults,
not credentials suitable for protecting a real deployment.

Startup applies migrations and runs the demo seeder **in every environment**.
The default admin receives all seeded roles, including PlatformAdmin. Setting
`ASPNETCORE_ENVIRONMENT=Production` does not disable seeding. The included
Compose files expose local service ports and, in the optional observability
stack, anonymous Grafana administration. They are evaluation configurations.

The code includes authorization policies, tenant query filters, MFA, rate
limiting, attachment restrictions and security headers. Their presence is not
a guarantee that the application has no vulnerabilities. Tenant isolation is
implemented in application code over a shared database, rather than database
row-level security.

## Credentials and configuration

Supply real credentials through environment variables, .NET user-secrets or a
deployment secret store. Do not commit them. See
[configuration and secrets](docs/configuration-secrets.md) for precedence and
setting names. This policy makes no claim that the entire Git history has been
certified free of secrets.

If a credential is exposed, revoke or rotate it first, then assess affected
systems and remove the exposed value from active files. History cleanup, where
needed, is a separate coordinated operation; rewriting commits does not revoke
credentials or remove other people's copies.

## Automated checks

There are currently **no committed GitHub Actions workflows** for builds, tests,
Trivy, gitleaks or CodeQL. Do not infer a passing security scan from this policy.

[Dependabot](.github/dependabot.yml) is configured for weekly NuGet, npm and
GitHub Actions dependency updates. The Actions entry remains in that file even
though workflow files have been removed. This configuration is separate from
build/test execution and does not certify dependency safety.

Manual build and test commands are in the [README](README.md#build-and-tests).
