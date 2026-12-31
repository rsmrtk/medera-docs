# ADR-0004: ingress through Gateway API (Envoy Gateway)

Status: accepted (2026-12-28).

## Options
- ingress-nginx: according to the project README, best-effort support lasted until March 2026, with no releases or security fixes after that. Rejected.
- Envoy Gateway: Gateway API, rate limits, headers, Coraza WAF as a dynamic module.
- Traefik from k3s: supports Gateway API, but a WAF only through third-party plugins.

## Decision
Envoy Gateway. HTTPRoutes replace the upstream `gateway` container (nginx with a root master process that writes to `conf.d`): `/openmrs/spa/` goes to the frontend, `/openmrs` to the backend, `/` redirects to `/openmrs/spa/home`. CSP, HSTS and other headers from `gateway/default.conf.template` are set in the route. Envoy proxies have an HPA and a PDB.

A WAF (Coraza with OWASP CRS) is optional and separate: the module has the tag `0.6.0-dev` and needs image volumes (Kubernetes 1.35+).

## Cost
The topology differs from upstream, so security headers have to be reviewed on every upstream update.
