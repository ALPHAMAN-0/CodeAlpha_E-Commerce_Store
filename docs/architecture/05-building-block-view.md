# 5. Building block view

## Level 1: system

```mermaid
flowchart TD
  client["Client single page app client"] -->|"JSON API calls under api"| server["API server server"]
  server -->|"Mongoose models"| db["MongoDB database"]
  seed["Seed script server seed.js"] -->|"deleteMany and insertMany"| db
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Client single page app | Renders pages, keeps cart and session, calls the API | `client/` |
| API server | Validates requests, applies business rules, reads and writes data | `server/` |
| Database | Stores users, products and orders | Not in the repo: MongoDB 7 locally (`docker-compose.yml`), MongoDB Atlas in production (`DEPLOY.md`) |
| Seed script | Replaces the product catalog with the seed data | `server/seed.js`, `server/data/products.seed.js` |

## Level 2: server

```mermaid
flowchart TD
  bootstrap["Bootstrap server.js"] --> app["Express app app.js"]
  bootstrap --> dbconn["Database connection db.js"]
  app --> authR["Auth routes authRoutes.js"]
  app --> prodR["Product routes productRoutes.js"]
  app --> ordR["Order routes orderRoutes.js"]
  ordR --> guard["Auth guard authGuard.js"]
  authR --> guard
  authR --> authC["Auth controller authController.js"]
  prodR --> prodC["Product controller productController.js"]
  ordR --> ordC["Order controller orderController.js"]
  authC --> userM["User model User.js"]
  guard --> userM
  prodC --> prodM["Product model Product.js"]
  ordC --> prodM
  ordC --> orderM["Order model Order.js"]
  authC --> tokenU["Token helper generateToken.js"]
  app --> errH["Error handler errorHandler.js"]
  app --> notF["Not found handler notFound.js"]
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Bootstrap | Loads environment, connects to the database, starts listening, handles shutdown | `server/server.js` |
| Express app | Sets CORS, JSON parsing, logging, health routes, mounts the routers | `server/app.js` |
| Database connection | Connects with `MONGODB_URI`, exits the process on failure | `server/config/db.js` |
| Auth routes | POST /api/auth/register, POST /api/auth/login, GET /api/auth/me | `server/routes/authRoutes.js` |
| Product routes | GET /api/products, GET /api/products/categories, GET /api/products/:id | `server/routes/productRoutes.js` |
| Order routes | POST /api/orders, GET /api/orders/mine, GET /api/orders/:id, all behind the auth guard | `server/routes/orderRoutes.js` |
| Auth controller | Registration, login, current user | `server/controllers/authController.js` |
| Product controller | Filtered and paginated product list, categories, product by id | `server/controllers/productController.js` |
| Order controller | Creates orders, decrements stock, lists and reads orders | `server/controllers/orderController.js` |
| Auth guard | Checks the Bearer token and loads the user | `server/middleware/authGuard.js` |
| Error handler and not found | JSON error responses; 404 for unknown routes | `server/middleware/errorHandler.js`, `server/middleware/notFound.js` |
| Models | Mongoose schemas for users, products and orders | `server/models/` |
| Utilities | Token signing and async error wrapper | `server/utils/generateToken.js`, `server/utils/asyncHandler.js` |

## Level 2: client

```mermaid
flowchart TD
  main["Entry main.jsx"] --> providers["Auth and cart providers"]
  providers --> app["Routes App.jsx"]
  app --> pages["Pages client src pages"]
  pages --> comps["Components client src components"]
  pages --> hooks["Hooks client src hooks"]
  hooks --> ctx["Context client src context"]
  pages --> api["API modules client src api"]
  ctx --> api
  api --> axios["Shared axios client axiosClient.js"]
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Entry and routes | Mounts the router and providers, defines the six app routes and the catch-all route | `client/src/main.jsx`, `client/src/App.jsx` |
| Pages | Home (catalog), product detail, cart, checkout, sign in and register, order history, not found | `client/src/pages/` |
| Components | Layout (navbar, footer, route guard), product list parts, cart rows, order cards, shared UI | `client/src/components/` |
| Context | Auth session and cart state | `client/src/context/AuthContext.jsx`, `client/src/context/CartContext.jsx` |
| Hooks | Thin wrappers for context, and a debounce hook | `client/src/hooks/` |
| API modules | One module per API area, plus the shared axios instance | `client/src/api/` |
| Utilities | Form validators, currency formatting, image fallback | `client/src/utils/` |

Routes in the client: /, /products/:id, /cart, /checkout (signed-in only), /auth, /orders (signed-in only), and a catch-all page for other paths.

## Level 3

Not applicable: the blocks above are small enough to describe in one level for a single developer.
