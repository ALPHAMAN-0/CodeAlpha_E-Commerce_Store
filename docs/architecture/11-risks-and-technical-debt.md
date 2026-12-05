# 11. Risks and technical debt

Each item below was seen in the code, the config files, or the guides. Severity is the author's judgement from reading the code.

| ID | Risk or debt | Evidence | Severity | Suggested mitigation |
|----|--------------|----------|----------|----------------------|
| R-01 | Environment files are not ignored by git | The root `.gitignore` has an empty "Env files" heading and no rule. `client/.gitignore` has no env rule. There is no `server/.gitignore`. | High | Add ignore rules for local env files, keep the example env files tracked, and run a secret scan before pushing |
| R-02 | Stock rollback is not transactional | `server/controllers/orderController.js` decrements each line and rolls back in separate writes | Medium | Use a MongoDB transaction (needs a replica set; inferred) or a compensating job that reconciles stock |
| R-03 | Seed script removes the whole catalog | `server/seed.js` calls `deleteMany` on products before inserting. `DEPLOY.md` tells the reader to run it against Atlas. | High | Require a flag or confirmation before deleting, or switch to upserts |
| R-04 | JWT kept in browser storage | `client/src/context/AuthContext.jsx` and `client/src/api/axiosClient.js` read the token from `localStorage`. Any script running in the page can read it. | Medium | Consider an HTTP-only cookie with CSRF protection (inferred) and keep a strict content security policy |
| R-05 | No check for `JWT_SECRET` at startup | `server/utils/generateToken.js` and `server/middleware/authGuard.js` use it without a check. A missing value fails only when a token is made or checked. | Medium | Check required variables in `server/server.js` before listening |
| R-06 | No automated tests | Neither `server/package.json` nor `client/package.json` has a test script. No test files exist. | High | Add API tests for auth and order rules, and a basic client test |
| R-07 | Order status never changes | `server/models/Order.js` has a status enum, but no route updates it | Low | Add a status update route with role checks when fulfilment is needed |
| R-08 | Payment section looks real but is not processed | `client/src/pages/CheckoutPage.jsx` shows card fields. Nothing is sent, and a note says so. | Medium | Keep the demo note, or remove the card fields before any real use |
| R-09 | Node version mismatch in the docs | `README.md` says Node.js 18+. Both `package.json` files say `20.x`. | Low | Make the README match the engines field |
| R-10 | No rate limiting or security headers | `server/package.json` has no rate limit or helmet package. `server/app.js` sets only CORS, JSON parsing and logging. | Medium | Add security headers and rate limits on the auth routes |
| R-11 | Phone number checked on the client only | `client/src/utils/validators.js` requires a phone number. `server/routes/orderRoutes.js` does not check it. | Low | Decide whether phone is required and check it on the server |
| R-12 | Order totals are only item totals | `server/controllers/orderController.js` sets `totalPrice` equal to `itemsPrice`. No tax or shipping cost exists in the code. | Low | Document this as a limit, or add tax and shipping rules |
| R-13 | Free hosting cold starts | `DEPLOY.md` notes about 50 seconds after about 15 minutes idle | Low | Accept for a demo, or use a paid tier |
| R-14 | Atlas network access open to all addresses | `DEPLOY.md` tells the reader to allow access from anywhere | Medium | Restrict access when a fixed host or private link is available |
| R-15 | Product images come from one external host | Seed data uses `picsum.photos` image URLs. Images fail if that host is down. | Low | Store images in the project or in object storage |
| R-16 | Order detail API has no page that calls it | `client/src/api/ordersApi.js` exports `fetchOrderById`, but no page calls it | Low | Add a detail view or remove the unused function |
| R-17 | Shopper-facing claim with no feature behind it | `client/src/pages/HomePage.jsx` shows "Free returns within 30 days". The code has no returns feature. | Low | Remove the text or add the process |
