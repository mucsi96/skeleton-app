# Skeleton App

Reference application for all future projects. Based on patterns from [learn-language](https://github.com/mucsi96/learn-language).

## Patterns Covered

- **CI/CD Pipeline** - GitHub Actions with E2E testing and image publishing
- **Deployment** - Docker multi-stage builds with Traefik reverse proxy
- **Client** - Angular 21 with Material UI dark theme
- **Server** - Spring Boot 4 with Java 21, compiled ahead of time into a GraalVM native image
- **Authentication** - Entra through stock oauth2-proxy ForwardAuth and HttpOnly sessions
- **Configuration** - Azure Key Vault + Spring profiles (prod/local/test)
- **AI Integration** - Anthropic Claude via Spring AI
- **AI Mocking** - Express mock server for testing
- **Database** - PostgreSQL with Spring Data JPA
- **Testing** - Playwright E2E tests
- **UI Components** - Material UI with custom dark theme
- **Fetching** - Angular resource API with HttpClient

## Authentication and deployment

See [static client deployment](docs/static-hosting.md) for the direct Node build,
Azure CLI publishing, permissions and browser checks.

The dedicated `static-client-app` Helm chart owns SPA document routing and inline runtime
configuration. Its Gateway document rule uses its own authentication middleware
before rewriting deep links to `/index.html`. Index HTML is authenticated before
Angular scripts are served; ordinary bundles remain public. Scripts, styles, fonts,
icons and manifests load directly from Azure Blob URLs with application-origin
CORS. nginx is only the local/E2E origin. Missing assets return 404.
There is no `/api/environment` endpoint or
configuration fetch before bootstrap.
There is no frontend auth service, auth interceptor, route guard or login/logout
UI. A read-only `/oauth2/userinfo` resource supplies the header profile menu.

The API keeps JWT audience/scope/role validation and uses Spring Security's built-in
SPA CSRF protection for unsafe requests, including proxy-injected bearer requests.
The initial API GET sets a Secure, host-only `__Host-XSRF-TOKEN` cookie at
`/`; Angular's built-in XSRF support sends its value as `X-XSRF-TOKEN` on same-origin
mutations. This is a CSRF token, not an OAuth credential. There is no custom filter
or auth interceptor, and no backend `BROWSER_ORIGIN` setting is needed.

Platform Terraform owns `hello-oauth2-proxy` and its Secrets. Publish the shared
app chart changes and provision the proxy reference/deploy permissions before
deploying this app. The platform must enable external static origins and provision
the client storage account before the first storage rollout.
`scripts/deploy.sh` fails early if the auth release or middleware-capable
charts are missing. It reads `.auth` from `forward-auth-config` in app Azure Key
Vault: the proxy Service, port and mode. It passes that object to
both charts' `auth` value; each chart creates its own middleware and policies.
Both upgrades reset Helm values and supply the intended configuration, removing
obsolete policy-list settings. New charts do not accept manual filter lists.
No generated filter lists are read or assembled. Faro's public app name and
same-origin collector path are compiled into the client bundle. Deployment omits
`runtimeConfig`; `--reset-values` removes the former index-config middleware.
The deploy identity has read access scoped to those deployment secrets. Backend
session/login URL variables are no longer consumed. The client chart keeps its
own route but creates no Deployment, environment Secret or probes in storage mode.
The proxy owns OAuth and session renewal; an
unrenewable session re-enters login on the next page load.
All apps use the host-only `__Host-session` cookie; separate hostnames keep browser
sessions separate. Hello is always hosted at `/`, including all nested UI routes.

The app tests use mock authentication. Playwright injects a mock-issued bearer
token into browser API requests and supplies profile data. Documents are served
without body rewriting. Backend JWT
validation and Spring CSRF checks stay enabled. Test pods run the app, database, mock OIDC/AI services
and routing, without oauth2-proxy or Redis. Playwright targets `http://localhost:8150`.

The build contains all public frontend configuration; there is no HTML bootstrap
marker, configuration fetch or response-body middleware. The gateway authenticates
documents and rewrites deep links to index, with no-store and credential stripping.

Faro uses the absolute same-origin URL `https://hello.<domain>/_telemetry/collect`.
The logging module owns that exact collector route, rewriting to `/collect` and
stripping app cookies/bearer/CSRF headers. Browser collection needs no cross-origin
preflight; the receiver keeps its explicit origin allowlist and rate limits.
Full Gateway/proxy integration lives in the shared chart regression.

## One image per Spring profile

The server is shipped as a GraalVM native executable. Bean definitions are
resolved during ahead-of-time processing at build time, so the active Spring
profile is baked into the executable and cannot be chosen at startup any more.
The server image is therefore built once per profile, via the `SPRING_PROFILE`
build argument:

```bash
podman build --build-arg SPRING_PROFILE=test -t skeleton-app-server:test server   # e2e pod
podman build --build-arg SPRING_PROFILE=prod -t skeleton-app-server:prod server   # published image
```

`SPRING_PROFILES_ACTIVE` is not read at runtime; the pipeline builds the test
image for the e2e job and the prod image when publishing to GHCR. Running
the server on a JVM for local development is unaffected - `mvn spring-boot:run
-Dspring-boot.run.profiles=local` still selects the profile the usual way.

## AI Pattern Sync

This repository publishes a diff of the last 2 weeks of changes to GitHub Pages. AI agents on other projects can fetch this diff to stay in sync with the latest patterns from skeleton-app.

- **Commits**: `https://mucsi96.github.io/skeleton-app/commits.txt`
- **Diff**: `https://mucsi96.github.io/skeleton-app/diff.patch` (or `https://mucsi96.github.io/skeleton-app/diff.txt` to view inline in browser)

The pages build runs on every push to main, weekly on Monday, and on manual dispatch.

## Backend API routing

The `spring-app` chart (38.0.0+) routes only `PathPrefix /api` to the server's
single port 8080 and does not rewrite the path. The server therefore serves its
public endpoints under `/api` itself: every controller writes the `/api`
prefix explicitly in its mapping (for example `@GetMapping("/api/greeting")`).
There is no central path-prefix configuration, no `server.servlet.context-path`,
no `basePath` chart value and no separate actuator port.

Actuator runs on the application port at `/actuator`, outside `/api`. The
Gateway never forwards it, so it is reachable only from inside the cluster or
pod. The kubelet probes call `/actuator/health/liveness` and
`/actuator/health/readiness` (`management.endpoint.health.probes.enabled`), and
Spring Security permits `/actuator/**` without a token. The test pod mirrors
this: Traefik forwards `/api` unchanged to the server, and the pod's probe calls
`/actuator/health/readiness` on the server port.

## Port Mapping

All host-exposed ports use the **xx50–xx59** range for their last two digits to avoid clashes with other local projects.

| Port | Service              | Context                             |
|------|----------------------|-------------------------------------|
| 3050 | Mock Anthropic API   | Test pod                            |
| 4250 | Angular dev server   | Local dev                           |
| 5450 | PostgreSQL           | Dev database                        |
| 5451 | PostgreSQL           | Test pod                            |
| 8050 | Mock OAuth2 provider | Test pod                            |
| 8053 | Spring Boot server   | Local dev (VSCode)                  |
| 8054 | Spring Boot server   | Test pod (internal, behind Traefik) |
| 8150 | Traefik (web)        | Test pod                            |
| 8151 | Traefik (admin)      | Test pod                            |

## Development Environment

System tooling (JDK 21, Maven, Node, jq, kubectl, helm, azure-cli) is provided by
a Nix flake dev shell:

```bash
nix develop          # enter the dev shell manually
# or, with direnv installed, `direnv allow` once and it loads automatically
```

Then install the per-project dependencies:

```bash
scripts/install_dependencies.sh
```

**Podman** is a distro-level prerequisite and is not managed by the flake
(rootless Podman needs setuid `newuidmap`/`newgidmap` helpers the Nix store
cannot provide). On WSL, enable `systemd=true` in `/etc/wsl.conf` and install it
via your distro, e.g. `apt install podman`.

## Quick Start

```bash
# Start test stack
scripts/pod_up.sh

# Run E2E tests
cd test && npm test
```
