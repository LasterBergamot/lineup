# References

Where to read more about everything this project is built on: the libraries and tools we run,
the services we deploy to, the specs we follow and the regulations we have to respect. New to
the project? Read [[Newcomer Guide]] first, then come here when you want the official docs for
something it mentions.

**How this page is kept up to date.** The *Libraries, images and actions* section is
**generated** from the files that declare them (`backend/pyproject.toml`,
`frontend/package.json`, `backend/Dockerfile`, `.github/workflows/`) by
`scripts/docs_references.py`. Run `task docs:references` after changing a dependency; CI
(`task docs:check`) fails if you forget. Version numbers are left out on purpose (Dependabot bumps
them weekly); look them up in `uv.lock` / `pnpm-lock.yaml` / the `Dockerfile`. Every other section is handwritten: when you adopt a
new service, tool, spec or regulation, add a row in the matching table in the same PR.

## Core technologies

| Name | What it is here | Link |
|---|---|---|
| Python | Backend language (3.13) | [docs.python.org](https://docs.python.org/3/) |
| FastAPI | Web framework; generates the OpenAPI docs at `/docs` | [fastapi.tiangolo.com](https://fastapi.tiangolo.com/) |
| Pydantic | Request/response validation (`schemas.py`, `models.py`) | [docs.pydantic.dev](https://docs.pydantic.dev/) |
| Uvicorn | ASGI server that runs the FastAPI app | [uvicorn.org](https://www.uvicorn.org/) |
| SQLAlchemy (async) | ORM and database access | [docs.sqlalchemy.org](https://docs.sqlalchemy.org/) |
| Alembic | Database migrations | [alembic.sqlalchemy.org](https://alembic.sqlalchemy.org/) |
| python-docx | Fills the `.docx` lineup template | [python-docx.readthedocs.io](https://python-docx.readthedocs.io/) |
| LibreOffice (headless) | Converts the `.docx` to PDF inside the container | [libreoffice.org](https://www.libreoffice.org/) |
| SQLite | Local/test database | [sqlite.org](https://www.sqlite.org/docs.html) |
| PostgreSQL | Hosted database (via Supabase); row-level security | [postgresql.org/docs](https://www.postgresql.org/docs/current/) · [RLS](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) |

## Frontend (see [[Current State: Frontend]])

| Name | What it is for | Link |
|---|---|---|
| React + TypeScript | UI framework and language | [react.dev](https://react.dev/) · [typescriptlang.org](https://www.typescriptlang.org/docs/) |
| Vite | Dev server (with the `/api` proxy) and bundler | [vite.dev](https://vite.dev/) |
| Tailwind CSS | Styling; the design tokens are CSS variables in `src/index.css` | [tailwindcss.com](https://tailwindcss.com/) |
| shadcn/ui | Component conventions (token contract, see `frontend/DESIGN.md`) | [ui.shadcn.com](https://ui.shadcn.com/) |
| Radix UI | Accessible primitives under shadcn components (`Slot` for `asChild`) | [radix-ui.com](https://www.radix-ui.com/primitives) |
| React Router | Client-side routes and the navigation links | [reactrouter.com](https://reactrouter.com/) |
| React Hook Form, Zod | Form state and the validation schema that mirrors the API's limits | [react-hook-form.com](https://react-hook-form.com/) · [zod.dev](https://zod.dev/) |
| i18next, react-i18next, i18next-browser-languagedetector | Hungarian / English UI texts, the `t()` hook and the stored language choice (`lineup-lang`) | [i18next.com](https://www.i18next.com/) · [react.i18next.com](https://react.i18next.com/) · [detector](https://github.com/i18next/i18next-browser-languageDetector) |
| eslint-plugin-i18next | `no-literal-string` rule: fails lint on a hard-coded UI string | [github.com/edvardchen/eslint-plugin-i18next](https://github.com/edvardchen/eslint-plugin-i18next) |
| TanStack Query | Data fetching, caching, retries (cold-start handling) | [tanstack.com/query](https://tanstack.com/query) |
| openapi-typescript, openapi-fetch | Generate the typed API client from the backend's OpenAPI spec | [openapi-ts.dev](https://openapi-ts.dev/) |
| Fontsource (Google Sans Flex) | The app font, served from our own origin (no Google Fonts request) | [fontsource.org](https://fontsource.org/) |
| Lucide | Icons | [lucide.dev](https://lucide.dev/) |
| pdf.js | In-page PDF previews (planned) | [mozilla.github.io/pdf.js](https://mozilla.github.io/pdf.js/) |
| Vitest, Testing Library | Unit and component tests (`@vitest/coverage-v8` adds the coverage report and the 100 % gate) | [vitest.dev](https://vitest.dev/) · [testing-library.com](https://testing-library.com/docs/react-testing-library/intro/) |
| Playwright, axe-core | Browser tests at phone and desktop size, with accessibility checks (`task fe:e2e`) | [playwright.dev](https://playwright.dev/) · [dequeuniversity.com/rules/axe](https://dequeuniversity.com/rules/axe/) |

## Developer tooling

| Name | What it is for | Link |
|---|---|---|
| uv | Python dependency and environment manager (`uv.lock`) | [docs.astral.sh/uv](https://docs.astral.sh/uv/) |
| pnpm | Frontend package manager (`pnpm-lock.yaml`, frozen in CI) | [pnpm.io](https://pnpm.io/) |
| ESLint, Prettier | Frontend linting and formatting | [eslint.org](https://eslint.org/docs/latest/) · [prettier.io](https://prettier.io/docs/) |
| Task (`Taskfile.yml`) | Command runner behind every `task …` command | [taskfile.dev](https://taskfile.dev/) |
| Ruff | Linter and formatter (including the flake8-bandit `S` security rules) | [docs.astral.sh/ruff](https://docs.astral.sh/ruff/) |
| pytest, pytest-cov | Test runner and coverage (100% required) | [docs.pytest.org](https://docs.pytest.org/) · [pytest-cov](https://pytest-cov.readthedocs.io/) |
| tini | Minimal init process (PID 1) that reaps LibreOffice's child processes | [github.com/krallin/tini](https://github.com/krallin/tini) |
| Docker, Docker Compose | Container image and local run | [docs.docker.com](https://docs.docker.com/) · [Compose](https://docs.docker.com/compose/) |
| Mermaid | Diagrams in these wiki pages | [mermaid.js.org](https://mermaid.js.org/) |
| Claude Code | AI assistant used on this repo (`CLAUDE.md`, `.claude/rules/`, `.claude/context/`, `.claude/skills/`) | [docs.claude.com/claude-code](https://docs.claude.com/en/docs/claude-code/overview) |
| APM (Agent Package Manager) | Installs the generic skills and agents from the `ai-common` repo at a pinned tag (`apm.yml`, `apm.lock.yaml`); CI runs `apm audit` to check for drift | [github.com/microsoft/apm](https://github.com/microsoft/apm) · [docs](https://microsoft.github.io/apm/) |
| Claude Code memory (`CLAUDE.md`, `.claude/rules/` with `paths:`) | How project instructions are loaded; the reason `CLAUDE.md` is a router | [code.claude.com/docs/en/memory](https://code.claude.com/docs/en/memory) |

## CI/CD and security tooling

| Name | What it is for | Link |
|---|---|---|
| GitHub Actions | CI (`ci.yml`, `docs-check.yml`) and wiki sync (`wiki-sync.yml`) | [docs.github.com/actions](https://docs.github.com/actions) |
| Dependabot | Weekly dependency update PRs and security alerts | [docs.github.com/code-security/dependabot](https://docs.github.com/code-security/dependabot) |
| GitHub secret scanning + push protection | Blocks committed credentials | [docs.github.com/code-security/secret-scanning](https://docs.github.com/code-security/secret-scanning) |
| Trivy | Container image vulnerability scan in CI (report-only) | [trivy.dev](https://trivy.dev/) |

## Hosted services

| Service | Role | Link |
|---|---|---|
| Supabase | Postgres database and Auth (Google sign-in) | [supabase.com/docs](https://supabase.com/docs) · [signing keys](https://supabase.com/docs/guides/auth/signing-keys) · [API keys](https://supabase.com/docs/guides/api/api-keys) · [Studio / SQL editor](https://supabase.com/docs/guides/database/overview) · [managing users](https://supabase.com/docs/guides/auth/managing-user-data) · [backups](https://supabase.com/docs/guides/platform/backups) · our own runbook: [[Supabase Admin Guide]] |
| Fly.io | API hosting (dev app `lineup-dev-lb`, scale to zero) | [fly.io/docs](https://fly.io/docs/) · [fly.toml reference](https://fly.io/docs/reference/configuration/) · [legal / DPA](https://fly.io/legal) |
| Cloudflare Pages | Frontend hosting (dev site) | [developers.cloudflare.com/pages](https://developers.cloudflare.com/pages/) · [`_headers`](https://developers.cloudflare.com/pages/configuration/headers/) · [SPA routing](https://developers.cloudflare.com/pages/configuration/serving-pages/#single-page-application-spa-rendering) · [DPA](https://www.cloudflare.com/cloudflare-customer-dpa/) |
| Sentry | Error monitoring (errors only, opt-in via `SENTRY_DSN`) | [docs.sentry.io](https://docs.sentry.io/) · [sensitive data](https://docs.sentry.io/platforms/python/data-management/sensitive-data/) |
| Google Identity (OAuth 2.0) | Sign-in provider behind Supabase Auth | [developers.google.com/identity](https://developers.google.com/identity/protocols/oauth2) |
| Supabase Auth (self-hosted, `supabase/gotrue`) | The sign-in server of the optional self-hosted stack (`selfhost/`), Google sign-in only, on plain Postgres | [github.com/supabase/auth](https://github.com/supabase/auth) · [self-hosting Auth](https://supabase.com/docs/guides/self-hosting/auth/config) · [image](https://hub.docker.com/r/supabase/gotrue) |
| Caddy | Web server in the web image (`frontend/docker/Caddyfile`): serves the app and proxies `/api` and the allow-listed Auth paths | [caddyserver.com/docs](https://caddyserver.com/docs/) · [Caddyfile](https://caddyserver.com/docs/caddyfile) · [image](https://hub.docker.com/_/caddy) |
| Cloudflare Tunnel (`cloudflared`) | The only way into the self-hosted stack: it dials out to Cloudflare, so the machine opens no port | [developers.cloudflare.com/cloudflare-one](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/) · [run with a token](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/configure-tunnels/remote-tunnel-permissions/) · [image](https://hub.docker.com/r/cloudflare/cloudflared) |
| Postgres image (`postgres:17`) | The database of the self-hosted stack: the `lineup` and `auth` databases, initialised from `selfhost/postgres-init/` | [hub.docker.com/_/postgres](https://hub.docker.com/_/postgres) · [initialization scripts](https://github.com/docker-library/docs/blob/master/postgres/README.md#initialization-scripts) |

## Specs and standards

| Spec | Why it matters here | Link |
|---|---|---|
| RFC 6266 (Content-Disposition) | The `filename*=UTF-8''…` download header, so `ő`/`ű` in file names work | [rfc-editor.org/rfc/rfc6266](https://www.rfc-editor.org/rfc/rfc6266) |
| OpenAPI | The API description FastAPI publishes at `/openapi.json`; the frontend client is generated from it | [spec.openapis.org](https://spec.openapis.org/oas/latest.html) |
| OAuth 2.0 (RFC 6749) | What "Sign in with Google" is built on | [rfc-editor.org/rfc/rfc6749](https://www.rfc-editor.org/rfc/rfc6749) |
| PKCE (RFC 7636) | The OAuth variant the web app uses, so the redirect carries a one-time code instead of tokens | [rfc-editor.org/rfc/rfc7636](https://www.rfc-editor.org/rfc/rfc7636) |
| JWT (RFC 7519) and JWKS (RFC 7517) | The API validates the Supabase access token against the project's public keys | [RFC 7519](https://www.rfc-editor.org/rfc/rfc7519) · [RFC 7517](https://www.rfc-editor.org/rfc/rfc7517) |
| HTTP semantics (RFC 9110) | Status codes used by the API (404, 409, 422, 503, 504, …) | [rfc-editor.org/rfc/rfc9110](https://www.rfc-editor.org/rfc/rfc9110) |

## Regulations and security baselines

Not legal advice. The checkable requirements derived from these (IDs G1–G14, S1–S15, H1–H4) live
in `.claude/skills/compliance-audit/requirements.md`, tracked by epic #92.

| Source | What it covers | Link |
|---|---|---|
| GDPR (Regulation (EU) 2016/679) | Personal-data rules for players, staff and user accounts; clubs are controllers, we are their processor | [eur-lex.europa.eu](https://eur-lex.europa.eu/eli/reg/2016/679/oj) |
| EDPB guidelines | Legitimate interest, DPIA, ePrivacy storage access | [edpb.europa.eu](https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-22023-technical-scope-art-53-eprivacy-directive_en) |
| NAIH (Hungarian data-protection authority) | Supervisory authority, breach reporting, recommendations | [naih.hu](https://naih.hu/) · [breach reporting](https://naih.hu/adatvedelmi-incidensbejelento-rendszer) |
| Infotv. (Act CXII of 2011) | Hungarian data-protection act | [naih.hu](https://naih.hu/) |
| EU–US Data Privacy Framework | Basis for transfers to certified US providers (Fly.io, Cloudflare, Sentry, Google); standard contractual clauses are the fallback | [dataprivacyframework.gov](https://www.dataprivacyframework.gov/) |
| Provider DPAs | Processor agreements we rely on | [Supabase](https://supabase.com/legal/dpa) · [Cloudflare](https://www.cloudflare.com/cloudflare-customer-dpa/) · [Fly.io](https://fly.io/legal) · [Sentry](https://sentry.io/legal/dpa/) |
| Our own privacy documents | Data inventory, notices, terms and processor agreement, Art. 30 records, LIA, DPIA screening, breach runbook | [[Privacy and Security]] |
| OWASP Top 10 | Baseline list of web application risks | [owasp.org/Top10](https://owasp.org/Top10/) |
| OWASP ASVS | Verification standard the security requirements map to | [owasp.org/ASVS](https://owasp.org/www-project-application-security-verification-standard/) |
| OWASP API Security Top 10 | API-specific risks (object-level authorization, resource limits) | [owasp.org/API-Security](https://owasp.org/API-Security/) |

## Libraries, images and actions (generated)

<!-- BEGIN GENERATED: dependencies (edit via `task docs:references`, not by hand) -->

### Python packages

Direct dependencies from `backend/pyproject.toml`. Exact versions are pinned in `backend/uv.lock`.

| Package | Group | Link |
|---|---|---|
| `aiosqlite` | runtime | [PyPI](https://pypi.org/project/aiosqlite/) |
| `alembic` | runtime | [PyPI](https://pypi.org/project/alembic/) |
| `asyncpg` | runtime | [PyPI](https://pypi.org/project/asyncpg/) |
| `fastapi` | runtime | [PyPI](https://pypi.org/project/fastapi/) |
| `httpx` | runtime | [PyPI](https://pypi.org/project/httpx/) |
| `pdfplumber` | dev | [PyPI](https://pypi.org/project/pdfplumber/) |
| `pyjwt` | runtime | [PyPI](https://pypi.org/project/pyjwt/) |
| `pytest` | dev | [PyPI](https://pypi.org/project/pytest/) |
| `pytest-asyncio` | dev | [PyPI](https://pypi.org/project/pytest-asyncio/) |
| `pytest-cov` | dev | [PyPI](https://pypi.org/project/pytest-cov/) |
| `python-docx` | runtime | [PyPI](https://pypi.org/project/python-docx/) |
| `ruff` | dev | [PyPI](https://pypi.org/project/ruff/) |
| `sentry-sdk` | runtime | [PyPI](https://pypi.org/project/sentry-sdk/) |
| `sqlalchemy` | runtime | [PyPI](https://pypi.org/project/sqlalchemy/) |
| `uvicorn` | runtime | [PyPI](https://pypi.org/project/uvicorn/) |

### npm packages

Direct dependencies from `frontend/package.json`.

| Package | Group | Link |
|---|---|---|
| `@axe-core/playwright` | dev | [npm](https://www.npmjs.com/package/@axe-core/playwright) |
| `@eslint/js` | dev | [npm](https://www.npmjs.com/package/@eslint/js) |
| `@fontsource-variable/google-sans-flex` | runtime | [npm](https://www.npmjs.com/package/@fontsource-variable/google-sans-flex) |
| `@hookform/resolvers` | runtime | [npm](https://www.npmjs.com/package/@hookform/resolvers) |
| `@playwright/test` | dev | [npm](https://www.npmjs.com/package/@playwright/test) |
| `@radix-ui/react-slot` | runtime | [npm](https://www.npmjs.com/package/@radix-ui/react-slot) |
| `@supabase/supabase-js` | runtime | [npm](https://www.npmjs.com/package/@supabase/supabase-js) |
| `@tailwindcss/vite` | dev | [npm](https://www.npmjs.com/package/@tailwindcss/vite) |
| `@tanstack/react-query` | runtime | [npm](https://www.npmjs.com/package/@tanstack/react-query) |
| `@testing-library/jest-dom` | dev | [npm](https://www.npmjs.com/package/@testing-library/jest-dom) |
| `@testing-library/react` | dev | [npm](https://www.npmjs.com/package/@testing-library/react) |
| `@testing-library/user-event` | dev | [npm](https://www.npmjs.com/package/@testing-library/user-event) |
| `@types/node` | dev | [npm](https://www.npmjs.com/package/@types/node) |
| `@types/react` | dev | [npm](https://www.npmjs.com/package/@types/react) |
| `@types/react-dom` | dev | [npm](https://www.npmjs.com/package/@types/react-dom) |
| `@vitejs/plugin-react` | dev | [npm](https://www.npmjs.com/package/@vitejs/plugin-react) |
| `@vitest/coverage-v8` | dev | [npm](https://www.npmjs.com/package/@vitest/coverage-v8) |
| `class-variance-authority` | runtime | [npm](https://www.npmjs.com/package/class-variance-authority) |
| `clsx` | runtime | [npm](https://www.npmjs.com/package/clsx) |
| `eslint` | dev | [npm](https://www.npmjs.com/package/eslint) |
| `eslint-plugin-i18next` | dev | [npm](https://www.npmjs.com/package/eslint-plugin-i18next) |
| `eslint-plugin-react-hooks` | dev | [npm](https://www.npmjs.com/package/eslint-plugin-react-hooks) |
| `eslint-plugin-react-refresh` | dev | [npm](https://www.npmjs.com/package/eslint-plugin-react-refresh) |
| `globals` | dev | [npm](https://www.npmjs.com/package/globals) |
| `i18next` | runtime | [npm](https://www.npmjs.com/package/i18next) |
| `i18next-browser-languagedetector` | runtime | [npm](https://www.npmjs.com/package/i18next-browser-languagedetector) |
| `jsdom` | dev | [npm](https://www.npmjs.com/package/jsdom) |
| `lucide-react` | runtime | [npm](https://www.npmjs.com/package/lucide-react) |
| `openapi-fetch` | runtime | [npm](https://www.npmjs.com/package/openapi-fetch) |
| `openapi-typescript` | dev | [npm](https://www.npmjs.com/package/openapi-typescript) |
| `pdfjs-dist` | runtime | [npm](https://www.npmjs.com/package/pdfjs-dist) |
| `prettier` | dev | [npm](https://www.npmjs.com/package/prettier) |
| `react` | runtime | [npm](https://www.npmjs.com/package/react) |
| `react-dom` | runtime | [npm](https://www.npmjs.com/package/react-dom) |
| `react-hook-form` | runtime | [npm](https://www.npmjs.com/package/react-hook-form) |
| `react-i18next` | runtime | [npm](https://www.npmjs.com/package/react-i18next) |
| `react-router` | runtime | [npm](https://www.npmjs.com/package/react-router) |
| `tailwind-merge` | runtime | [npm](https://www.npmjs.com/package/tailwind-merge) |
| `tailwindcss` | dev | [npm](https://www.npmjs.com/package/tailwindcss) |
| `typescript` | dev | [npm](https://www.npmjs.com/package/typescript) |
| `typescript-eslint` | dev | [npm](https://www.npmjs.com/package/typescript-eslint) |
| `vite` | dev | [npm](https://www.npmjs.com/package/vite) |
| `vitest` | dev | [npm](https://www.npmjs.com/package/vitest) |
| `zod` | runtime | [npm](https://www.npmjs.com/package/zod) |

### Container image

From `backend/Dockerfile` (tags and digests are in the file).

| Image | Link |
|---|---|
| `ghcr.io/astral-sh/uv` | [github.com/astral-sh/uv](https://github.com/astral-sh/uv) |
| `python` | [hub.docker.com/_/python](https://hub.docker.com/_/python) |

| Debian package (`apt`) | Link |
|---|---|
| `fonts-crosextra-caladea` | [packages.debian.org](https://packages.debian.org/search?keywords=fonts-crosextra-caladea&searchon=names) |
| `fonts-crosextra-carlito` | [packages.debian.org](https://packages.debian.org/search?keywords=fonts-crosextra-carlito&searchon=names) |
| `fonts-liberation2` | [packages.debian.org](https://packages.debian.org/search?keywords=fonts-liberation2&searchon=names) |
| `libreoffice-writer-nogui` | [packages.debian.org](https://packages.debian.org/search?keywords=libreoffice-writer-nogui&searchon=names) |
| `tini` | [packages.debian.org](https://packages.debian.org/search?keywords=tini&searchon=names) |

### GitHub Actions

Third-party actions used in `.github/workflows/`.

| Action | Link |
|---|---|
| `actions/checkout` | [GitHub](https://github.com/actions/checkout) |
| `actions/setup-node` | [GitHub](https://github.com/actions/setup-node) |
| `actions/upload-artifact` | [GitHub](https://github.com/actions/upload-artifact) |
| `aquasecurity/trivy-action` | [GitHub](https://github.com/aquasecurity/trivy-action) |
| `arduino/setup-task` | [GitHub](https://github.com/arduino/setup-task) |
| `astral-sh/setup-uv` | [GitHub](https://github.com/astral-sh/setup-uv) |
| `github/codeql-action` | [GitHub](https://github.com/github/codeql-action) |
| `microsoft/apm-action` | [GitHub](https://github.com/microsoft/apm-action) |
| `pnpm/action-setup` | [GitHub](https://github.com/pnpm/action-setup) |
| `superfly/flyctl-actions` | [GitHub](https://github.com/superfly/flyctl-actions) |

<!-- END GENERATED: dependencies -->
