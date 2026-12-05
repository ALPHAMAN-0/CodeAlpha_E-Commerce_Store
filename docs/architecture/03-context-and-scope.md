# 3. Context and scope

## Business context

| Partner | Input to the system | Output from the system |
|---------|---------------------|------------------------|
| Shopper | Searches, product choices, registration, login, shipping details | Product pages, cart, order confirmation, order history |
| Developer or operator | Seed command, environment variables, deploy steps | Seeded catalog, running API and client |

## Technical context

| Channel | Protocol or format | Endpoint or detail |
|---------|--------------------|--------------------|
| Browser to React client | HTTPS, HTML, JavaScript | Client build served by Vercel in production, or Vite on port 5173 in development |
| React client to Express API | HTTP, JSON, Bearer token in the `Authorization` header | Base URL from `VITE_API_URL`; API served on port 5001 by default |
| Express API to MongoDB | MongoDB wire protocol through Mongoose | Connection string from `MONGODB_URI` |
| Browser to image host | HTTPS | Product images come from `picsum.photos` (URLs stored in the seed data) |
| Seed command to MongoDB | MongoDB wire protocol | `server/seed.js` writes the catalog directly, without the API |
| Browser to API (CORS) | Cross-origin requests | Allowed origin read from `CLIENT_URL` |

## Context diagram

```mermaid
flowchart LR
  shopper["Shopper in a web browser"] -->|"pages and assets"| spa["React single page app"]
  spa -->|"JSON over HTTP with Bearer token"| api["Express JSON API"]
  api -->|"Mongoose queries"| db["MongoDB database"]
  operator["Developer or operator"] -->|"npm run seed"| db
  spa -->|"product images"| images["picsum.photos image host"]
```

## Scope

In scope: the catalog, cart, checkout (order creation with stock update), authentication, and order history.

Out of scope: payment processing, email, password reset, admin tools (there are no admin endpoints), and order fulfilment. The order status can be set in the database, but no route changes it.
