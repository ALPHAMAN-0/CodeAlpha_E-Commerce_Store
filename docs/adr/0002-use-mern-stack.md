# ADR-0002: Use the MERN stack

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The project is an internship task for a full-stack e-commerce store. It needs a browser UI with a catalog, a cart and a checkout, plus a JSON API and a database. The README lists the stack: React with Vite and Tailwind CSS on the client, Node.js with Express on the server, and MongoDB with Mongoose for data. Both packages are plain JavaScript using ES modules.

## Decision
We use the MERN stack: React (built with Vite) for the client, Node.js with Express 4 for the API, and MongoDB with Mongoose 8 for storage.

## Alternatives Considered
### Alternative 1: A full-stack framework such as Next.js
- **Pros**: One project and one deploy for pages and API.
- **Cons**: More framework concepts to learn. Server rendering rules add complexity.
- **Why not**: The repository does not say. (inferred) The code keeps the client and the API separate.

### Alternative 2: A relational database such as PostgreSQL
- **Pros**: Stronger rules for orders and stock, including transactions on a single server.
- **Cons**: Needs a schema and migrations. More setup for a local course project.
- **Why not**: The repository does not say. (inferred) The code and README use MongoDB throughout.

### Alternative 3: TypeScript on both sides
- **Pros**: Type checks at build time.
- **Cons**: More configuration.
- **Why not**: The code is JavaScript. The repository does not explain the choice. (inferred)

## Consequences
### Positive
- One language on both sides, and one package manager.
- Mongoose schemas document the shape of each collection in code.
- Docker Compose runs the database with one command.

### Negative
- No compile-time type checks.
- A document database needs care for changes across several documents. See [ADR-0005](0005-server-derived-prices-and-stock-rollback.md).

### Risks
- The local database is a single MongoDB 7 container (`docker-compose.yml`). Behaviour that depends on a replica set may not show up in local tests.
