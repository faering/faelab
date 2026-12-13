# 0004. Staging deploys automatically, production on the user's approval, same digest
Status: Proposed (preferred option chosen by the user on 2026-12-13; proposed by the assistant after research). Date: 2026-12-13.

## Context
Staging and production run as two Docker Compose stacks on the same VPS
(`staging.faelab.com` and `faelab.com`). Each has a GitHub **environment**: a named deploy
target in GitHub that holds its own secrets and variables and can carry protection rules,
such as required reviewers who must approve before a job that uses it runs.

Today staging deploys automatically after "Build & Push" on `main`. Production deploys from
`deploy-prod.yml`: push a `v1.2.3` tag (which builds new images), then start the workflow by
hand with the version, then approve it, since the `production` environment requires a
reviewer. So production needs three manual steps and runs a different build from staging
(ADR 0002).

## Decision
**A. Staging automatically, production on approval, the same digest.**

- Every green `main` (ADR 0001) deploys to staging automatically.
- Production is the `production` environment with the user as required reviewer. After
  staging succeeds, the pipeline waits for that approval and then deploys **the same
  digests** that passed staging, with the same health check and rollback (ADR 0003).
- A successful production deploy is marked with a version tag (`vX.Y.Z`) on the commit it
  came from, so the tags show what went to production. The tag no longer triggers a build.

## Alternatives
- **B. Fully automatic to production.** Every green `main` goes on to production without a
  person. Not chosen yet: there are no automated tests, and the rollback hasn't proven itself.
  It is the next step once both are true.
- **C. Everything manual.** Each deploy, staging included, is started by hand. Not chosen:
  staging should always show `main`, and manual steps get forgotten.

## Consequences
- Production gets one manual step (the approval) instead of three, and it runs exactly what
  was tested on staging.
- A pending approval waits on the workflow run; a newer `main` can replace it, since only one
  deploy per environment runs at a time (ADR 0003).
- Required reviewers on environments are available for public repositories on the user's
  plan; faelab is public. Making it private on a free plan would remove the gate.
- Version numbers stay a deliberate choice by a person (as in DEVLOG 0.1.0); how the number
  is entered (a workflow input, or a tag added after the deploy) is left to the implementation.

## Revisit when
Automated tests cover the main paths and the rollback has worked in practice: then consider
B (production without approval).

## Sources
- [GitHub Docs: deployments and environments](https://docs.github.com/actions/reference/workflows-and-actions/deployments-and-environments)
- [MinimumCD: immutable artifacts](https://beyond.minimumcd.org/docs/pipeline/immutable-artifacts/)
