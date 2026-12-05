# 12. Glossary

| Term | Meaning in this project |
|------|-------------------------|
| API | The Express JSON service under /api (`server/`) |
| arc42 | The architecture documentation template used in this folder (https://arc42.org) |
| ADR | Architecture Decision Record. See the [ADR index](../adr/README.md). |
| Atlas | MongoDB Atlas, the hosted database in production. The free tier is M0. |
| authGuard | Express middleware that checks the Bearer token and loads the user (`server/middleware/authGuard.js`) |
| Bearer token | The JWT sent in the `Authorization` header as `Bearer` followed by the token |
| bcrypt | Password hashing function, used through the `bcryptjs` package |
| CORS | Browser rule for requests across origins. The server allows the origin in `CLIENT_URL`. |
| Cart | Items the shopper intends to buy. Stored in the browser under a local storage key. |
| Context (React) | Shared state provider. The app has an auth context and a cart context. |
| Controller | Function that handles one request after routing (`server/controllers/`) |
| Debounce | Waits for typing to pause before searching (`client/src/hooks/useDebounce.js`) |
| Deep link | A URL that opens a page directly, such as /orders. Vercel rewrites them to the app. |
| ESM | ECMAScript modules: `import` and `export` syntax. Both packages use it. |
| Express | Node.js web framework used for the API |
| Mongoose | Object model library for MongoDB, version 8 |
| MERN | MongoDB, Express, React and Node.js |
| Model | Mongoose schema and model for one collection (`server/models/`) |
| ObjectId | MongoDB identifier type used for document ids |
| Order | A saved purchase with a copy of items, prices, shipping address and status |
| Outpost Goods | The brand name shown on the sign-in page. The API and the README use the name CodeAlpha E-Commerce Store. |
| Product | A catalog item with name, description, price, image, category and stock |
| Protected route | A client route that needs a signed-in user (/checkout and /orders) |
| Render | Hosting service for the API in the deployment guide |
| Seed | Replace the product catalog with the data in `server/data/products.seed.js` |
| SPA | Single page app. The React client that loads one HTML page and changes views in the browser. |
| Stock | Number of units available for a product. Decremented when an order is placed. |
| VITE_API_URL | Build-time variable with the API base URL for the client |
| Vercel | Hosting service for the static client build in the deployment guide |
| Vite | Build tool and dev server for the client |
