# ADR-0006: Deploy with environment variables to Atlas, Render and Vercel

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The app has three parts: a database, an API and a static client. `DEPLOY.md` says the project should run on free tiers. The API address, the allowed origin, the database address and the token secret all differ between a laptop and a hosted setup. The guide says that deploying is "configuration, not code changes".

## Decision
We host the database on MongoDB Atlas (free M0 cluster), the API on a Render web service with `server/` as its root folder, and the client on Vercel with `client/` as its root folder. Every environment-specific value is read from an environment variable. The guide sets the deploy order: database, seed, API, client, then the API `CLIENT_URL`.

## Alternatives Considered
### Alternative 1: One container image run on a single host
- **Pros**: One artifact and one place to run it.
- **Cons**: Needs a container build and a host that runs containers.
- **Why not**: The repository has no Dockerfile. Docker Compose is used only for the local database. (inferred: the free tiers named in the guide)

### Alternative 2: A managed platform for the whole app
- **Pros**: Fewer services to manage.
- **Cons**: Not named in the repository. Pricing and free-tier limits would need checking.
- **Why not**: The repository does not say. (inferred) The guide was written around free tiers.

### Alternative 3: Hard-coded deployment addresses
- **Pros**: Nothing to set.
- **Cons**: Code changes for every host.
- **Why not**: The code reads `CLIENT_URL`, `VITE_API_URL` and `MONGODB_URI` from the environment, so this was not chosen.

## Consequences
### Positive
- Local and hosted setups use the same code.
- Each part can be moved to a different host by changing settings.

### Negative
- `VITE_API_URL` is set at build time, so a change to the API address needs a new client build.
- Free tiers have cold starts. `DEPLOY.md` says the first request can take about 50 seconds after idle.

### Risks
- `DEPLOY.md` tells the reader to allow database access from any IP address. This is a wide opening.
- `npm run seed` removes all products before it inserts the seed data. `DEPLOY.md` runs it against the hosted database. See R-03 in [11-risks-and-technical-debt.md](../architecture/11-risks-and-technical-debt.md).
