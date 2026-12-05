# 7. Deployment view

## Local development

Source: `README.md`, `docker-compose.yml`, `server/.env.example`, `client/.env.example`.

```mermaid
flowchart LR
  browser["Browser"] -->|"http localhost 5173"| vite["Vite dev server client"]
  vite -->|"http localhost 5001 api"| node["Node dev server nodemon server.js"]
  node -->|"mongodb localhost 27017"| mongo["MongoDB 7 in Docker"]
```

Steps, as the README gives them:

1. Start the database with Docker Compose. The compose file runs a single `mongo:7` container on port 27017.
2. In `server/`, copy the example env file (`server/.env.example`) to a local env file, install packages, run the seed script, and start the dev server on port 5001.
3. In `client/`, copy the example env file (`client/.env.example`) to a local env file, install packages, and start Vite on port 5173.

## Production

Source: `DEPLOY.md`, `client/vercel.json`.

```mermaid
flowchart TD
  user["Shopper browser"] -->|"HTTPS static files"| vercel["Vercel static client from client folder"]
  user -->|"HTTPS JSON under api"| render["Render web service from server folder"]
  render -->|"TLS connection"| atlas["MongoDB Atlas M0 cluster"]
  vercel -.->|"VITE_API_URL is set at build time"| render
  render -.->|"CLIENT_URL sets CORS origin"| vercel
```

| Service | Root folder | Build | Start | Notes |
|---------|-------------|-------|-------|-------|
| Vercel | `client/` | `npm run build` (Vite), output `dist` | Static files | `client/vercel.json` rewrites all paths to `index.html` |
| Render | `server/` | `npm install` | `npm start` (runs `node server.js`) | Free tier, cold start after idle |
| MongoDB Atlas | Not in the repo | Not applicable: managed service | Not applicable: managed service | Free M0 cluster; the guide allows access from any IP address |

Order of work, from `DEPLOY.md`: database, seed, backend, frontend, then set the backend `CLIENT_URL` to the frontend URL.

## Container images

Not applicable: the repository has no Dockerfile. Docker Compose runs only the database.

## Environment variable names

| Where | Names | Purpose |
|-------|-------|---------|
| Server | `PORT`, `MONGODB_URI`, `JWT_SECRET`, `JWT_EXPIRES_IN`, `CLIENT_URL`, `NODE_ENV` | Port, database, token signing and expiry, CORS origin, environment mode |
| Seed script | `MONGODB_URI` | Database that the catalog is written to |
| Client build | `VITE_API_URL` | Base URL of the API, read at build time |

Values are not recorded in this document. Set them in the local env files or in the hosting dashboards.

## CI pipelines

Not applicable: no CI workflow file is in the repository.
