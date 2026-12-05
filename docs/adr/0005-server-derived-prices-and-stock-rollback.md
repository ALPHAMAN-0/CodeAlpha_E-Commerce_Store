# ADR-0005: Derive prices on the server and roll back stock on failure

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
A cart lives in the browser, so its prices can be changed by the shopper. The store must not sell a product below its price or sell more units than are in stock. An order has several lines, and any line can fail after earlier lines are already reduced. The code comments in `server/controllers/orderController.js` describe these concerns.

## Decision
The client sends only `productId` and `quantity` for each line. The server reads each product's name and price from the database. For each line it runs one update that lowers stock only if enough stock exists. If a later line fails, or the order cannot be saved, the server adds back the stock already taken, using separate updates. The order keeps the name and price copied at purchase time.

## Alternatives Considered
### Alternative 1: Trust the client's prices
- **Pros**: Less work on the server.
- **Cons**: A shopper can change a price in the request.
- **Why not**: Rejected in the code. `client/src/api/ordersApi.js` states that prices are never sent, and the controller reads only `items` and `shippingAddress`.

### Alternative 2: One database transaction for the whole order
- **Pros**: All stock changes and the order are saved together or not at all.
- **Cons**: MongoDB transactions need a replica set. The local database in `docker-compose.yml` is one container.
- **Why not**: The repository does not say. (inferred) The compensating updates work with a single node.

### Alternative 3: Check stock first, then update in a separate step
- **Pros**: Simple to read.
- **Cons**: Two requests can both pass the check and both sell the last unit.
- **Why not**: The code uses a single conditional update to avoid this, as its comment says.

## Consequences
### Positive
- Two orders cannot both take the last unit of a product.
- Prices in old orders do not change when a product price changes.

### Negative
- Stock is updated line by line, so the rollback is not atomic.
- `totalPrice` equals `itemsPrice`. No tax, shipping or discount is calculated.

### Risks
- If the process stops between a stock update and the rollback, stock stays lower than it should be. This is the open risk R-02 in [11-risks-and-technical-debt.md](../architecture/11-risks-and-technical-debt.md).
