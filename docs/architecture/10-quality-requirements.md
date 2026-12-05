# 10. Quality requirements

## Quality tree

```mermaid
flowchart LR
  q["Quality of the store"] --> sec["Security"]
  q --> rel["Reliability"]
  q --> dep["Deployability"]
  q --> perf["Performance"]
  q --> maint["Maintainability"]
  sec --> sec1["Prices come from the database"]
  sec --> sec2["Passwords are hashed"]
  sec --> sec3["Query input is checked"]
  rel --> rel1["No stock lost on a failed order, best effort"]
  rel --> rel2["Clean shutdown on SIGINT and SIGTERM"]
  rel --> rel3["Startup fails fast without database settings"]
  dep --> dep1["Configuration through environment variables"]
  dep --> dep2["Deep links work on the hosted client"]
  perf --> perf1["Paged product list, at most 100 per page"]
  perf --> perf2["Indexes on user email, product fields and order user"]
  maint --> maint1["Layers for routes, controllers, models"]
  maint --> maint2["Architecture docs and ADRs"]
```

The tree is inferred from the code. The repository does not define a quality model.

## Quality scenarios

No targets (response times, availability, or volumes) are written in the repository. The measures below say so. None of the scenarios is covered by an automated test.

| ID | Quality | Stimulus | Response seen in code | Measure | Source |
|----|---------|----------|-----------------------|---------|--------|
| QS-01 | Security | A client sends an order with its own price | The server reads the price from the product document and ignores price fields in the body | Not documented | `server/controllers/orderController.js` |
| QS-02 | Reliability | Two orders for the last units of a product arrive at once | Each line uses a conditional update that only succeeds when stock is enough | Not documented | `server/controllers/orderController.js` |
| QS-03 | Reliability | A later line in an order has no stock | Stock already taken for earlier lines is put back, and the request returns 409 | Not documented | `server/controllers/orderController.js` |
| QS-04 | Reliability | The server starts without `MONGODB_URI` | The process logs an error and exits with code 1 | Not documented | `server/config/db.js` |
| QS-05 | Reliability | The process gets SIGINT or SIGTERM | The HTTP server closes, then the process exits with code 0 | Not documented | `server/server.js` |
| QS-06 | Performance | A client asks for 500 products in one page | The server caps the page size at 100 | Limit: 100 per page | `server/controllers/productController.js` |
| QS-07 | Deployability | The client is built with no `VITE_API_URL` | The production build fails with a clear message | Not documented | `client/src/api/axiosClient.js` |
| QS-08 | Usability | A shopper refreshes the page on the checkout or order pages | The session is restored from storage, and the cart is kept | Not documented | `client/src/context/AuthContext.jsx`, `client/src/context/CartContext.jsx` |

## Known gaps against these qualities

- Stock rollback is best effort. A crash between steps can leave stock lower than it should be. See [11-risks-and-technical-debt.md](11-risks-and-technical-debt.md).
- No automated tests check any scenario above.
