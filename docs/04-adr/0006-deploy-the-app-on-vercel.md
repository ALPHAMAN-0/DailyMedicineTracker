---
status: accepted
date: 2026-09-20
decision-makers: project maintainers
---

# Deploy the app on Vercel

## Context and Problem Statement

The app is a Next.js project with server code that holds secrets. The README says it is deployed on Vercel, and it lists the steps: connect the repository or run `vercel` from the folder, then set the environment variables in the Vercel project. Where should the app run in production?

## Decision Drivers

* Secrets are set as environment variables, not in the code
* The app must not rely on files kept between requests (see ADR-0002)
* Little to run and maintain

## Considered Options

* Vercel, the hosting platform for Next.js apps
* A self-hosted Node.js server (inferred alternative; not in the repository)
* A container on a server, with a Dockerfile (inferred alternative; the repository has no Dockerfile)

## Decision Outcome

Chosen option: "Vercel", because the README sets it as the target and its steps need no server to run (inferred). The environment variables are set in the Vercel project.

### Consequences

* Good, because environment variables are set in the Vercel project, not in the repository.
* Good, because there is no server to patch or run (inferred).
* Bad, because the repository has no `vercel.json`, so build and runtime settings live in the Vercel project, not in the code (see [arc42 §7](../02-arc42/07-deployment-view.md)).
* Bad, because the deployment depends on one hosting platform.

### Confirmation

The README section "Deploying to Vercel" lists the steps. The repository has no `vercel.json`, Dockerfile or CI workflow. The deployment itself cannot be checked from the code, so the [RTM](../05-rtm/README.md) marks NFR-05 as `Unverified`.

## Pros and Cons of the Options

### A self-hosted Node.js server (inferred alternative)

* Good, because the owner controls the machine and the network.
* Bad, because the owner must keep the server running, patched and secured (inferred).

### A container on a server, with a Dockerfile (inferred alternative)

* Good, because the same image runs in any place that runs containers.
* Bad, because the repository has no Dockerfile, and the owner would need to build and run one (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `README.md` (section "Deploying to Vercel"), `src/app/api/auth/route.ts` (the cookie is `secure` when `NODE_ENV` is production). The original reasoning was not recorded; points marked (inferred) are reconstructed.
