# 1. Introduction and goals

## Purpose

The store is a full-stack e-commerce app. It was built for the CodeAlpha Full Stack Development internship (Task 1), according to the [README](../../README.md). A shopper can browse a product catalog, filter and search it, add items to a cart, check out, and view past orders.

## Key features

- Product catalog with category filter, name search, and pagination (load more).
- Product detail pages.
- Shopping cart that survives a page refresh (stored in the browser).
- User registration and login with email and password.
- Checkout with shipping details. Stock is decremented and the order is saved. No payment gateway is used; the payment section is for display only.
- Order history for each signed-in user.

Out of scope, as the README states: password reset and email verification.

## Quality goals

The top goals below are inferred from the code and the README. The repository does not rank them.

| Priority | Goal | Evidence in the repo |
|----------|------|----------------------|
| 1 | Orders use trusted prices and stock | `server/controllers/orderController.js` reads price and name from the database, not from the client |
| 2 | Accounts are protected | `server/models/User.js` stores bcrypt hashes; `server/middleware/authGuard.js` checks a JWT on protected routes |
| 3 | Easy to deploy from configuration | `DEPLOY.md` and the example env files in `server/` and `client/` show that the API URL, CORS origin, database URI and JWT secret come from environment variables |
| 4 | Clear, layered code that a student can follow | `ARCHITECTURE.md` and the folder layout under `server/` and `client/src/` |

## Stakeholders

| Role | Interest |
|------|----------|
| Shopper (end user) | Finds products, checks out, and tracks orders |
| Developer and maintainer | Runs the app locally, changes features, deploys |
| Internship program (CodeAlpha) | Assesses the project; the README names it as the reason the project exists |

No named people or teams are recorded in the repository.
