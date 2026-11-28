# WerkPilot frontend

React 19 + TypeScript + Vite 8 + Ant Design 6. `omniflow-ui` is the internal
package name; the product is **WerkPilot**. See the root
[README](../../README.md) for demo credentials, backend setup and license terms.

## Run and verify

Use Node.js 24, matching the Docker build. With the API running on port 5226:

```bash
npm ci
npm run dev
```

Open <http://localhost:5173>. Available commands:

| Command | Purpose |
|---|---|
| `npm run dev` | Vite development server with HMR and backend proxies. |
| `npm run build` | TypeScript project build followed by the production Vite bundle in `dist/`. |
| `npm run lint` | Oxlint using `.oxlintrc.json`; warnings are distinct from errors. |
| `npm run preview` | Preview the built static bundle; it does not provide the development API proxy. |

There is no frontend unit-test or browser-test script in `package.json`.
The backend HTTP test suite is documented in the root README.

## Backend connections

[`src/core/config.ts`](src/core/config.ts) defaults to same-origin `/api`,
`/connect` and `/hubs`. [`vite.config.ts`](vite.config.ts) proxies those paths
to `http://localhost:5226` during development. `VITE_API_TARGET` changes the
development proxy target.

`VITE_API_URL`, `VITE_CONNECT_URL` and `VITE_HUBS_URL` override the frontend
paths at build time. These values are public browser configuration, not secrets.
When using `npm run preview` or deploying static files, supply a suitable
reverse proxy or explicit reachable URLs; the Vite development proxy is absent.

The Docker image serves the bundle through unprivileged nginx on container port
8080. Its nginx configuration proxies those paths to `api:8080`; root Compose
maps host port 5173 to the UI container.

## Code map

| Path | Responsibility |
|---|---|
| [`src/App.tsx`](src/App.tsx) | Routes, lazy-loaded feature screens and route guards. |
| [`src/core`](src/core) | Authentication/token refresh, permissions, theme, language, API client and schema types. |
| [`src/shared/components/dynamic`](src/shared/components/dynamic) | API-schema-driven pages, forms and detail views. |
| [`src/shared/components/datagrid/EnterpriseDataGrid.tsx`](src/shared/components/datagrid/EnterpriseDataGrid.tsx) | Paging, sorting, search, column filters, current-page grouping and opt-in CSV export. |
| [`src/features`](src/features) | Tickets, HR, admin, approvals, analytics and platform screens. |
| [`src/services/schema.service.ts`](src/services/schema.service.ts) | UI and form schema requests. |

Permission-aware navigation complements server authorization; route guards are
not the authorization boundary. Translation catalogs and tenant overrides cover
catalogued text; some screens, including sign-in, also contain English literals.

See [UI schema customization](../../docs/ui-schema-customization.md) for the
distinction between grid overrides, template fields and the separate form editor.
