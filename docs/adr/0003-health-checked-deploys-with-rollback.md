# 0003. Health-checked deploys with automatic rollback
Status: Proposed (preferred option chosen by the user on 2026-12-13; proposed by the assistant after research). Date: 2026-12-13.

## Context
Both deploy workflows SSH into the VPS, run `docker compose pull` and `docker compose up -d`
for the `faelab-staging` or `faelab-prod` stack, then prune old images. Nothing checks that
the new version works. If the API crashes on start or nginx can't reach it, the workflow
still goes green and the broken version stays live until someone notices.

There is nothing to check against yet: the services have no Docker healthchecks and the API
has no health endpoint. Two deploys to the same environment can also run at once.

Terms used below:
- **Health check:** an automatic test that a running service works, such as a URL that
  answers `200 OK` only when the service and its database are reachable.
- **Rollback:** putting the previous, working version back.
- **Blue/green:** running the new version beside the old one and switching traffic over
  only once the new one is healthy.
- **Canary:** sending a small share of real traffic to the new version first and widening it
  if its error rates stay normal.

## Decision
**B. Health-checked deploy with automatic rollback.** Each deploy:

1. Records the image digests currently running (ADR 0002 makes them exact).
2. Deploys the new digests.
3. Checks health for a bounded time (a few minutes at most): every service's compose
   healthcheck reports healthy, the API's health endpoint answers, and a few smoke requests
   (quick requests that prove the main paths work) pass through nginx.
4. On failure, redeploys the recorded digests, checks that they are healthy again, and fails
   the workflow so the failure is visible.

Only one deploy per environment runs at a time (a workflow `concurrency` group per
environment, without cancelling a deploy in progress).

## Alternatives
- **A. Plain pull and restart (today).** Not chosen: a broken version stays live with a
  green workflow. MinimumCD lists deploys without health checks as an anti-pattern.
- **C. Blue/green behind nginx.** Start the new version beside the old one, switch nginx's
  upstream to it once healthy, keep the old one for an instant switch back. Zero downtime
  and instant rollback, but it needs two copies of each stack on the VPS, an nginx config
  that can be switched safely and care with the shared database and uploads volume. Not
  chosen now: a few seconds of downtime during a restart is acceptable today. **This is the
  option to revisit** whenever CI/CD is revisited or those seconds start to matter.
- **D. Canary.** Not chosen: it needs enough real traffic to tell a healthy version from a
  broken one, which a personal site doesn't have, and it also needs two versions running.

## Consequences
- A broken deploy puts the previous version back on its own and turns the workflow red.
- The API needs a health endpoint, and the compose files need healthchecks for `api`,
  `frontend` and `nginx`.
- The compose files and nginx config on the VPS come from a clone that the deploy doesn't
  update today, so the healthchecks only take effect once that clone is updated (by hand or
  by the deploy).
- Database migrations are outside the rollback: a migration that the previous version can't
  work with breaks the rollback. Migrations need to stay backward compatible.
- A restart still causes a few seconds of downtime (option C removes it).

## Revisit when
CI/CD is revisited, a few seconds of downtime during deploys start to matter, or real
traffic makes a canary meaningful. Blue/green (option C) comes first.

## Sources
- [MinimumCD: no deployment health checks (anti-pattern)](https://migration.minimumcd.org/docs/anti-patterns/pipeline/no-deployment-health-checks/)
- [Ragan McGill: automated rollbacks](https://www.raganmcgill.co.uk/c4e/engineering-excellence/Practice/practice-automated-rollbacks)
- [arXiv 2608.20513](https://arxiv.org/html/2608.20513v1)
- [GitHub Docs: control the concurrency of workflows and jobs](https://docs.github.com/actions/writing-workflows/choosing-what-your-workflow-does/control-the-concurrency-of-workflows-and-jobs)
