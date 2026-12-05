# arc42 architecture documentation

This is the architecture documentation for the CodeAlpha E-Commerce Store. It follows the arc42 template (https://arc42.org) and has one file per section.

The store is a full-stack MERN application. A React single page app (in `client/`) calls a JSON API built with Express (in `server/`). The API stores data in MongoDB through Mongoose. Shoppers browse a product catalog, add items to a cart, check out, and view their order history. The checkout takes shipping details only. No real payment is processed.

## Sections

1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Crosscutting concepts](08-crosscutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)

The decisions behind the design are recorded in the [ADR folder](../adr/README.md).
