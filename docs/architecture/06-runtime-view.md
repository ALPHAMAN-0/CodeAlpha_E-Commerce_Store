# 6. Runtime view

Four scenarios show the main flows. Each diagram follows the code in the source file named under it.

## Scenario 1: place an order

Source: `server/controllers/orderController.js`, `client/src/pages/CheckoutPage.jsx`, `client/src/api/ordersApi.js`.

```mermaid
sequenceDiagram
  participant U as "Shopper"
  participant C as "React client"
  participant A as "Express API"
  participant D as "MongoDB"
  U->>C: Press Place order
  C->>C: Validate shipping fields
  C->>A: POST /api/orders with productId, quantity and shippingAddress
  A->>A: authGuard loads user from token
  A->>A: Validate request body
  loop For each cart line
    A->>D: Find product with stock at least quantity and decrement it
    alt Product missing or stock too low
      A->>D: Add back stock of lines already decremented
      A-->>C: 404 or 409 with message
    end
  end
  A->>D: Create order with server prices
  alt Order save fails
    A->>D: Add back stock of all lines
    A-->>C: Error response
  else Saved
    A-->>C: 201 with order
    C->>C: Clear cart and go to order history
  end
```

Notes:

- The client sends only `productId` and `quantity` for each line. It does not send prices.
- The server sets `itemsPrice` and `totalPrice` to the same value. No tax or shipping is added.
- The stock rollback is a series of separate updates, not a database transaction. See [ADR-0005](../adr/0005-server-derived-prices-and-stock-rollback.md).

## Scenario 2: browse and search the catalog

Source: `client/src/pages/HomePage.jsx`, `server/controllers/productController.js`.

```mermaid
sequenceDiagram
  participant U as "Shopper"
  participant C as "Home page"
  participant A as "Product API"
  participant D as "MongoDB"
  U->>C: Types in the search box
  C->>C: Wait 400 ms (debounce) and update the URL query
  C->>A: GET /api/products with category, search, page and limit
  A->>D: Count matching products
  A->>D: Find one page, newest first
  A-->>C: products, page, pages, total and hasMore
  C-->>U: Show product grid
  U->>C: Press Load more
  C->>A: GET /api/products with page plus 1
  A-->>C: Next page
```

Notes:

- The search term is escaped before it is used in a case-insensitive regular expression on the product name.
- The page size defaults to 12 and is capped at 100 by the server.
- The category value `All` means no category filter.

## Scenario 3: restore the session on page load

Source: `client/src/context/AuthContext.jsx`, `server/controllers/authController.js`, `server/middleware/authGuard.js`.

```mermaid
sequenceDiagram
  participant B as "Browser storage"
  participant C as "Auth context"
  participant A as "Express API"
  participant D as "MongoDB"
  C->>B: Read token and user
  alt Token found
    C->>A: GET /api/auth/me with Bearer token
    A->>D: Find user by id from token
    alt User found
      A-->>C: 200 with user
      C->>B: Store refreshed user
    else Token invalid or user gone
      A-->>C: 401
      C->>B: Remove token and user
    end
  end
```

## Scenario 4: sign in

Source: `client/src/pages/AuthPage.jsx`, `server/controllers/authController.js`.

```mermaid
sequenceDiagram
  participant U as "Shopper"
  participant C as "Auth page"
  participant A as "Express API"
  participant D as "MongoDB"
  U->>C: Enter email and password
  C->>A: POST /api/auth/login
  A->>D: Find user by normalised email with password field
  A->>A: Compare password with bcrypt hash
  alt Match
    A-->>C: 200 with user and signed token
    C->>C: Store token and user, then go back to the page that asked
  else No match
    A-->>C: 401 Invalid email or password
  end
```
