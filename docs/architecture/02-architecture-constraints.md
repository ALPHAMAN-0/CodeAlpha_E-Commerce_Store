# 2. Architecture constraints

## Technical constraints

| Constraint | Detail | Source |
|------------|--------|--------|
| JavaScript with ES modules | Both packages set `"type": "module"`, so all files use `import` and `export` | `server/package.json`, `client/package.json` |
| Node.js version | Engines say `20.x`. The README prerequisites say `Node.js 18+`. The two do not match. | `server/package.json`, `client/package.json`, `README.md` |
| MongoDB version in dev | The local database image is `mongo:7` | `docker-compose.yml` |
| Mongoose version | Mongoose 8 is the object model layer | `server/package.json` |
| Browser storage | The cart, the JWT and the user record live in browser `localStorage` | `client/src/context/CartContext.jsx`, `client/src/context/AuthContext.jsx` |
| Dotenv load order | `import 'dotenv/config'` must be the first import in `server/server.js` and `server/seed.js`, so that environment variables exist before other modules read them | `server/server.js`, `server/seed.js` (code comments) |
| Build-time API URL | `VITE_API_URL` is inlined when the client is built. A production build without it fails on purpose. | `client/src/api/axiosClient.js` |
| No payment gateway | The checkout payment section is display only and nothing in it is sent to the server | `README.md`, `client/src/pages/CheckoutPage.jsx` |
| No automated tests | Neither `package.json` file has a test script, and the repository has no test files | `server/package.json`, `client/package.json` |

## Organisational constraints

Not applicable: the repository does not record team size, process, or review rules. It is an internship project. (inferred from the README)

## Hosting constraints

The hosting guide assumes free tiers:

- MongoDB Atlas free M0 cluster.
- Render free web service. The first request after about 15 minutes idle takes about 50 seconds (the guide's own estimate).
- Vercel for the static client build.

Source: `DEPLOY.md`.

## Convention constraints

- Page components are named `*Page.jsx` and live in `client/src/pages/`.
- API routes are mounted under /api in `server/app.js`.
- Route handlers are split into `routes/`, `controllers/`, `models/`, and `middleware/` folders under `server/`.
