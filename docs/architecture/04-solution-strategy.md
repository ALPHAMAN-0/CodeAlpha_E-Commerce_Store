# 4. Solution strategy

| Area | Choice | Why (source) | ADR |
|------|--------|--------------|-----|
| Stack | MERN: React, Express, MongoDB, Node.js | README tech stack. One language on both sides (inferred). | [ADR-0002](../adr/0002-use-mern-stack.md) |
| Structure | Separate single page app and JSON API | Two packages with their own `package.json` and their own deploy target | [ADR-0003](../adr/0003-separate-spa-and-json-api.md) |
| Authentication | Stateless JWT with bcrypt password hashes | `jsonwebtoken` and `bcryptjs` in `server/package.json` | [ADR-0004](../adr/0004-jwt-bearer-auth-with-bcrypt.md) |
| Order integrity | Server reads prices and decrements stock with conditional updates, with best-effort rollback | Comments in `server/controllers/orderController.js` | [ADR-0005](../adr/0005-server-derived-prices-and-stock-rollback.md) |
| Deployment | Three hosted services, configured by environment variables | `DEPLOY.md` | [ADR-0006](../adr/0006-env-driven-deployment-atlas-render-vercel.md) |
| Client state | React Context for auth and cart, no state library | `client/src/context/` and `client/package.json` (no Redux or similar) | Not recorded as an ADR: a small, common choice |
| Styling | Tailwind CSS | `client/tailwind.config.js` and `client/package.json` | Not recorded as an ADR: a styling choice |

## How the choices fit together

- The client keeps all state it needs in Context. It sends the cart as product ids and quantities. The server recalculates prices.
- The server is built in layers: routes call controllers, controllers use models, and middleware runs in between. See [05-building-block-view.md](05-building-block-view.md).
- Errors flow to one handler. Async controllers are wrapped so that a rejected promise reaches Express error handling.
- Configuration is read from environment variables at the point of use. Nothing is hard-coded except local development defaults.
