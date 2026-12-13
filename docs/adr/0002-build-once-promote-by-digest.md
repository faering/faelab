# 0002. Build once, promote the same image by digest
Status: Proposed (preferred option chosen by the user on 2026-12-13; proposed by the assistant after research). Date: 2026-12-13.

## Context
`build.yml` builds the `api` and `frontend` images twice for what should be one release:
once on a push to `main` (tags `main` and `sha-<short>`, deployed to staging) and again on
a `v*` tag (tags `1.2.3`, `1.2`, `1`, `latest`, `sha-<short>`, deployed to production by
`deploy-prod.yml`). So production runs a different build from the one staging tested.

The frontend image is also environment specific: Vite bakes `VITE_API_BASE_URL` into the
bundle at build time, and the build picks the staging or production URL by trigger. The
deploys refer to images by **tags**, which are names that can be moved to another image.

Two terms used below:
- **Digest:** the `sha256:...` hash of an image's content. It identifies exactly one image
  and can't be moved, unlike a tag.
- **Build provenance attestation:** a signed record, stored next to the image, of which
  workflow, commit and repository built it. A deploy can verify it before running the image.

## Decision
**A. Build once per commit on `main`, deploy by digest.** Each commit on `main` builds
`api` and `frontend` once, pushes them to GHCR and records their digests, with a signed
build provenance attestation. Staging deploys those exact digests, and production later
deploys the same digests that passed staging (ADR 0004). Tags stay for people to read; the
deploy never trusts them.

This needs an environment-neutral frontend image: the API base URL can't be baked in per
environment. Since nginx serves the API under the same origin (`/trpc`, `/auth`, `/api`,
`/uploads`), the frontend can call it with relative URLs, or read the base URL at runtime.

faering/jarvis already works this way: its deploy verifies the provenance and pins images by
digest (ADR 0006 there).

## Alternatives
- **B. Rebuild per environment (today).** Build again for production from the tag, with
  production settings. Not chosen: production runs an image nobody tested. A rebuild can
  pick up a newer base image or dependency and behave differently, and it costs a second
  build.
- **C. Deploy by mutable tags (`latest`, `1.2`, `main`).** The server pulls whatever the tag
  points to at that moment. Not chosen: a tag can move between the test and the deploy, two
  servers can pull different images under one name, and a rollback can't name "what ran
  before" with certainty.

## Consequences
- What staging tested is byte for byte what production runs.
- A rollback (ADR 0003) means redeploying a known digest, which always still exists.
- The frontend must stop baking the API URL per environment; `STAGING_API_BASE_URL` and
  `PROD_API_BASE_URL` go away.
- `build.yml` no longer builds on `v*` tags; a version tag marks what went to production
  (ADR 0004).
- The build job needs `id-token: write` and `attestations: write` permissions; the deploy
  verifies the attestation with `gh attestation verify` before pulling.
- GHCR keeps every pushed digest; old ones need a cleanup policy at some point.

## Revisit when
An environment truly needs a different build (a build-time setting that can't move to
runtime), or images start shipping to more than one registry.

## Sources
- [TO THE NEW: build once, deploy anywhere](https://www.tothenew.com/insights/article/build-once-deploy-anywhere-approach-application-promotion)
- [MinimumCD: immutable artifacts](https://beyond.minimumcd.org/docs/pipeline/immutable-artifacts/)
- [GitHub Docs: using artifact attestations](https://docs.github.com/actions/security-for-github-actions/using-artifact-attestations/using-artifact-attestations-to-establish-provenance-for-builds)
