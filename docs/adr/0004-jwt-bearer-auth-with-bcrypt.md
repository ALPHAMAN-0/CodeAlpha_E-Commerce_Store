# ADR-0004: Use JWT bearer tokens with bcrypt passwords

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
Shoppers register and sign in with an email and a password. Checkout and order history need a signed-in user. The API is on a different origin from the client. The README lists "JWT + bcrypt" for auth. The server signs tokens with `JWT_SECRET` and sets their lifetime with `JWT_EXPIRES_IN`.

## Decision
We store passwords as bcrypt hashes with 10 salt rounds. Login returns a JWT that carries the user id and expires after `JWT_EXPIRES_IN` (default 7 days). The client keeps the token in `localStorage` and sends it as a Bearer token. `authGuard` verifies the token and loads the user on each protected request.

## Alternatives Considered
### Alternative 1: Server-side sessions with a session cookie
- **Pros**: The server can end a session at once.
- **Cons**: The server must store sessions. Cross-origin cookies need extra setup.
- **Why not**: The repository has no session store package and no cookie code. (inferred)

### Alternative 2: JWT in an HTTP-only cookie
- **Pros**: Scripts on the page cannot read the token.
- **Cons**: Needs cookie settings for cross-origin use and protection against cross-site request forgery.
- **Why not**: The repository does not say. The cookie option is not in the code. (inferred)

### Alternative 3: Third-party sign-in provider
- **Pros**: Less password handling.
- **Cons**: Needs a provider account and configuration.
- **Why not**: Not in the repository. The README lists email and password only.

## Consequences
### Positive
- The API holds no session state, so each request can be served by any instance.
- Passwords are never stored in plain text. The `password` field is hidden from normal queries.

### Negative
- A token stays valid until it expires. The code has no way to revoke one early.
- A token in `localStorage` can be read by any script that runs on the page.

### Risks
- `JWT_SECRET` is not checked at startup. A missing secret fails only when a token is used.
- The API has no rate limit on login, so password guessing is not slowed down. See [11-risks-and-technical-debt.md](../architecture/11-risks-and-technical-debt.md).
