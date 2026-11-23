---
name: deployment-truth
description: Verifies that the exact intended artifact, database state, dependencies, and user path are healthy before and after promotion.
---

# Deployment Truth

Before promotion, record source commit, image tag/digest, environment, and
configuration fingerprint. Release-critical commands must fail on error:
never suppress migrations, image selection, health checks, smoke tests, or
identity checks with `|| true` or broad catches.

Verify Compose service names and target containers. Confirm applied migration
revision, exact running artifact identity, liveness, dependency readiness,
worker state, storage, and required external services.

Run a read-only meaningful smoke journey, check frontend asset integrity and
forbidden localhost/staging values, and scan deployment-window errors. If the
observer or health script is broken, the release is unverified. Promote only
the artifact that passed staging; do not rebuild a different checkout.

A config, secret, or image-version change to any service backed by a
persistent volume (database, cache, broker) is a migration, not a deploy:
redeploy the whole dependency graph that shares the changed value together,
never one named service, and require a tested migration step before the
change ships. A reverse proxy in front of a recreated backend must re-resolve
the backend address (container DNS, not a cached IP) — verify this with a
request that round-trips through the proxy, as a distinct check from the
backend's own health endpoint. A frontend-only change still requires a
rebuild and a served-asset identity check (content hash or build SHA in the
HTML) against the source commit; a healthy backend does not prove the
frontend bundle is current.
