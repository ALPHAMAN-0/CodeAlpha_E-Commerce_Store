# Requirements traceability matrix

Date of this matrix: 2026-12-05. It was reconstructed from the code and the repository documents. No automated tests exist in the repository, so no requirement has a test link.

## Where the requirements come from

- `README.md`: the features list and the notes section. These requirements have the source `README.md`.
- `DEPLOY.md`: hosting and configuration behaviour. These have the source `DEPLOY.md`.
- Inferred from code: behaviour that the code shows but no document states. These have the source `Inferred from code`.

## Status legend

| Status | Meaning |
|--------|---------|
| Implemented | The code does what the requirement says, as far as static reading shows |
| Partial | Some of the requirement is in the code, and some is missing or best effort |
| Not implemented | Described in a document but missing from the code |
| Unverified | Cannot be decided by reading the code alone |

## Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Shopper can browse the product catalog | README.md | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md) | `server/controllers/productController.js`, `client/src/pages/HomePage.jsx`, `client/src/api/productsApi.js` | None (no automated test) | Implemented |
| FR-02 | Shopper can filter products by category | README.md | [§6](../architecture/06-runtime-view.md) | `server/controllers/productController.js`, `client/src/components/product/CategoryFilter.jsx` | None (no automated test) | Implemented |
| FR-03 | Shopper can search products by name | README.md | [§6](../architecture/06-runtime-view.md) | `server/controllers/productController.js`, `client/src/components/product/SearchBar.jsx`, `client/src/hooks/useDebounce.js` | None (no automated test) | Implemented |
| FR-04 | Shopper can load more products in pages | README.md | [§6](../architecture/06-runtime-view.md) | `server/controllers/productController.js`, `client/src/components/product/LoadMoreButton.jsx` | None (no automated test) | Implemented |
| FR-05 | Shopper can open a product detail page | README.md | [§5](../architecture/05-building-block-view.md) | `client/src/pages/ProductDetailPage.jsx`, `server/controllers/productController.js` | None (no automated test) | Implemented |
| FR-06 | Cart is kept across page refreshes | README.md | [§8](../architecture/08-crosscutting-concepts.md) | `client/src/context/CartContext.jsx`, `client/src/hooks/useCart.js` | None (no automated test) | Implemented |
| FR-07 | Shopper can change cart quantities and remove items, within stock | Inferred from code | [§5](../architecture/05-building-block-view.md) | `client/src/context/CartContext.jsx`, `client/src/components/cart/CartItemRow.jsx` | None (no automated test) | Implemented |
| FR-08 | Shopper can register with name, email and password | README.md | [§6](../architecture/06-runtime-view.md), [ADR-0004](../adr/0004-jwt-bearer-auth-with-bcrypt.md) | `server/controllers/authController.js`, `server/routes/authRoutes.js`, `client/src/pages/AuthPage.jsx` | None (no automated test) | Implemented |
| FR-09 | Shopper can sign in and sign out | README.md | [§6](../architecture/06-runtime-view.md), [ADR-0004](../adr/0004-jwt-bearer-auth-with-bcrypt.md) | `server/controllers/authController.js`, `client/src/context/AuthContext.jsx` | None (no automated test) | Implemented |
| FR-10 | A signed-in session is restored when the page loads | Inferred from code | [§6](../architecture/06-runtime-view.md) | `server/controllers/authController.js`, `client/src/context/AuthContext.jsx` | None (no automated test) | Implemented |
| FR-11 | Checkout and order history need a signed-in user | Inferred from code | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-jwt-bearer-auth-with-bcrypt.md) | `client/src/components/layout/ProtectedRoute.jsx`, `server/routes/orderRoutes.js`, `server/middleware/authGuard.js` | None (no automated test) | Implemented |
| FR-12 | Shopper enters a shipping address at checkout | README.md | [§6](../architecture/06-runtime-view.md) | `client/src/pages/CheckoutPage.jsx`, `client/src/utils/validators.js`, `server/routes/orderRoutes.js` | None (no automated test) | Implemented |
| FR-13 | Placing an order saves it and decrements stock | README.md | [§6](../architecture/06-runtime-view.md), [ADR-0005](../adr/0005-server-derived-prices-and-stock-rollback.md) | `server/controllers/orderController.js`, `server/models/Order.js` | None (no automated test) | Implemented |
| FR-14 | An order larger than the available stock is refused | Inferred from code | [ADR-0005](../adr/0005-server-derived-prices-and-stock-rollback.md) | `server/controllers/orderController.js` | None (no automated test) | Implemented |
| FR-15 | Shopper sees their own orders, newest first | README.md | [§6](../architecture/06-runtime-view.md) | `server/controllers/orderController.js`, `client/src/pages/OrderHistoryPage.jsx`, `client/src/components/orders/OrderCard.jsx` | None (no automated test) | Implemented |
| FR-16 | An order can be read by its owner only | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `server/controllers/orderController.js` | None (no automated test) | Partial |
| FR-17 | Checkout shows a payment section that is not processed | README.md | [§2](../architecture/02-architecture-constraints.md) | `client/src/pages/CheckoutPage.jsx` | None (no automated test) | Implemented |
| FR-18 | An order moves through statuses from pending to delivered | Inferred from code | [§11](../architecture/11-risks-and-technical-debt.md) | `server/models/Order.js` | None (no automated test) | Partial |
| FR-19 | The product catalog can be loaded with sample data | README.md | [§7](../architecture/07-deployment-view.md) | `server/seed.js`, `server/data/products.seed.js` | None (no automated test) | Implemented |
| FR-20 | The API has a health check for hosting | DEPLOY.md | [§7](../architecture/07-deployment-view.md) | `server/app.js` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | Passwords are stored only as bcrypt hashes | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0004](../adr/0004-jwt-bearer-auth-with-bcrypt.md) | `server/models/User.js` | None (no automated test) | Implemented |
| NFR-02 | Order prices and names come from the database, never from the client | Inferred from code | [QS-01](../architecture/10-quality-requirements.md), [ADR-0005](../adr/0005-server-derived-prices-and-stock-rollback.md) | `server/controllers/orderController.js`, `client/src/api/ordersApi.js` | None (no automated test) | Implemented |
| NFR-03 | Search and filter input cannot inject query operators or break the regular expression | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `server/controllers/productController.js` | None (no automated test) | Implemented |
| NFR-04 | Stock is not lost when an order fails part way | Inferred from code | [QS-03](../architecture/10-quality-requirements.md), [ADR-0005](../adr/0005-server-derived-prices-and-stock-rollback.md) | `server/controllers/orderController.js` | None (no automated test) | Partial |
| NFR-05 | Environment-specific settings come from environment variables | DEPLOY.md | [§7](../architecture/07-deployment-view.md), [ADR-0006](../adr/0006-env-driven-deployment-atlas-render-vercel.md) | `server/config/db.js`, `server/app.js`, `client/src/api/axiosClient.js`, `server/.env.example`, `client/.env.example` | None (no automated test) | Implemented |
| NFR-06 | The server shuts down cleanly on SIGINT and SIGTERM | Inferred from code | [QS-05](../architecture/10-quality-requirements.md) | `server/server.js` | None (no automated test) | Implemented |
| NFR-07 | Refreshing a deep link on the hosted client shows the app, not a 404 | DEPLOY.md | [§7](../architecture/07-deployment-view.md) | `client/vercel.json` | None (no automated test) | Implemented |
| NFR-08 | The product list returns at most 100 items per page | Inferred from code | [QS-06](../architecture/10-quality-requirements.md) | `server/controllers/productController.js` | None (no automated test) | Implemented |

## Coverage summary

- Requirements: 28 in total, 20 functional (FR) and 8 non-functional (NFR).
- With automated tests: 0 of 28.
- Implemented: 25 (18 functional, 7 non-functional).
- Partial: 3 (FR-16, FR-18, NFR-04).
- Not implemented: 0.
- Unverified: 0.

## Gaps

### Requirements without automated tests

All 28 requirements have no automated test. The repository has no test files and no test script (see R-06 in [11-risks-and-technical-debt.md](../architecture/11-risks-and-technical-debt.md)).

### Partial requirements

- FR-16: The API endpoint GET /api/orders/:id checks ownership. No page calls it. The client function `fetchOrderById` in `client/src/api/ordersApi.js` is exported but not used.
- FR-18: `server/models/Order.js` lists the statuses. No route or page changes an order's status. Every order is created as `pending`.
- NFR-04: The stock rollback is a series of separate writes, not a transaction. See [ADR-0005](../adr/0005-server-derived-prices-and-stock-rollback.md).

### Documented or shown features with no code behind them

- The README describes the checkout as "shipping details + order confirmation". The code shows a success message and redirects to order history. No separate confirmation page exists.
- `client/src/pages/HomePage.jsx` shows the text "Free returns within 30 days". No returns feature exists in the code.
- `README.md` says the payment section is illustrative only. This matches the code (FR-17), so it is not a gap.
