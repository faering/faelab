# 0001. CD runs only after CI succeeds: one pipeline chained with needs
Status: Proposed (preferred option chosen by the user on 2026-12-13; proposed by the assistant after research). Date: 2026-12-13.

## Context
CI (continuous integration: the checks that prove a change is sound) and CD (continuous
delivery: building images and deploying them) are separate GitHub Actions workflows today:

- `ci.yml` runs on every pull request and push to `main`: lint, build, a Docker build of
  `api` and `frontend` (no push), commit checks and the Betterleaks secret scan. Its `ci-ok`
  job is the only check the `main` ruleset requires.
- `build.yml` ("Build & Push") also runs on every push to `main` (and on `v*` tags). It
  builds both images and pushes them to GHCR, in parallel with CI and without waiting for it.
- `deploy-staging.yml` starts through `workflow_run` when "Build & Push" completes on `main`,
  and deploys if the build succeeded.

The gap: staging deploys after a successful build **without looking at CI**. A commit whose
CI fails on `main` (for example after two pull requests that each passed alone are merged
one after the other) still reaches staging. Pull requests can't catch this, because
"Require branches to be up to date before merging" is off in the ruleset.

## Decision
**A. One workflow on `main`, chained with `needs`.** On a push to `main` one workflow runs
the CI jobs, then the build (`needs` the CI jobs), then the staging deploy (`needs` the
build). `needs` makes a job wait for the jobs it names and skips it when any of them
failed, so anything failing stops everything after it. Every job sees the same commit, so
there is nothing to match up between workflows. Pull requests keep running only the CI
jobs (the build and deploy jobs are limited to `main`), and `ci-ok` stays the one required
check.

"Require branches to be up to date" **stays off**, by the user's choice: with it on, every
merge forces every open pull request to update and re-run CI, which costs too much time for
a one-person project. CI on `main` is the safety net instead: a broken merge result fails
there and never reaches a deploy.

## Alternatives
- **B. Separate workflows chained by `workflow_run` (today's setup).** Each workflow starts
  when the previous one completes. Each must check that the previous one succeeded and that
  it acts on the same commit (`head_sha`), and a third workflow can only wait for one
  other, so "after CI and after the build" needs extra glue. Not chosen: it is the source of
  today's gap, and the chain is spread over three files that must agree.
- **C. GitHub merge queue.** A merge queue tests each pull request merged on top of the
  latest `main` (and the ones queued before it) before it lands, so `main` stays green. Not
  chosen: it isn't available for repositories owned by a personal account, and faelab is.
- **D. A separate CD tool such as Argo CD, Flux or Spinnaker.** These watch a registry or a
  git repository and roll changes out themselves. Not chosen: they are built for Kubernetes
  clusters or large multi-service setups, far too heavy for one VPS running Docker Compose.

## Consequences
- Nothing deploys unless every CI job passed on that exact commit.
- `build.yml` and `deploy-staging.yml` merge into the `main` pipeline. Production stays its
  own workflow, decided in ADR 0004.
- A failure late in the chain (the deploy) means re-running only that job, not the whole
  pipeline.
- CI on `main` runs once per merge, as it does today; nothing new runs on pull requests.

## Revisit when
The repository moves to an organization (a merge queue becomes available), several people
merge at once and `main` breaks often, or the deploy target outgrows one VPS.

## Sources
- [GitHub Docs: managing a merge queue](https://docs.github.com/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue)
- [GitHub Docs: using jobs in a workflow (`needs`)](https://docs.github.com/actions/using-jobs/using-jobs-in-a-workflow)
- [GitHub Docs: events that trigger workflows (`workflow_run`)](https://docs.github.com/actions/reference/events-that-trigger-workflows#workflow_run)
