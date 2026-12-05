# ADR-0003: Separate the React app and the JSON API

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The client and the server live in two folders (`client/` and `server/`), each with its own `package.json`. The client is a single page app that uses client-side routes such as `/orders`. The API lives under `/api`. `DEPLOY.md` deploys the two parts to different hosts. The server must therefore accept requests from a different origin, and the client needs the API address at build time.

## Decision
We build the client as a static single page app and serve it separately. The client calls the Express JSON API under `/api` with axios. The server sends no HTML.

## Alternatives Considered
### Alternative 1: Server-rendered pages from Express
- **Pros**: One host. No CORS setup.
- **Cons**: The server renders each page. Client-side cart and auth logic would be harder to keep.
- **Why not**: The repository does not say. (inferred)

### Alternative 2: Express serves the built client from the same host
- **Pros**: One deploy and one origin.
- **Cons**: The API and the static files share one process and one release cycle.
- **Why not**: The repository does not say why the split was chosen. (inferred) `DEPLOY.md` hosts the two parts on separate services.

## Consequences
### Positive
- Client and server can be deployed separately.
- The API can be used by other clients without change.

### Negative
- CORS must be set. `server/app.js` reads the allowed origin from `CLIENT_URL`.
- `VITE_API_URL` is fixed at build time. Changing the API address needs a new client build (`client/src/api/axiosClient.js`).

### Risks
- A wrong `CLIENT_URL` on the server blocks the browser from calling the API. `DEPLOY.md` tells the reader to set it last.
