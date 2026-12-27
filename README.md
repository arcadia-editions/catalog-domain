# catalog-domain

> [!IMPORTANT]
> **The application was not built from the new specs.** This repository is one of them, and its first version is the tag `spec/2026-12`.
>
> `catalog-inventory-service-java` was built from `catalog-inventory-api` [`release/service-all/v0.2.1`](https://github.com/arcadia-editions/catalog-inventory-api/tree/release/service-all/v0.2.1) and the flow of `arcadia-editions-architecture` [`baseline/place-order-flow-5`](https://github.com/arcadia-editions/arcadia-editions-architecture/tree/baseline/place-order-flow-5). No microservice implements the products. The specs keep evolving, and the code is not rebuilt from them.

What the catalog manager and the backoffice do with the products and their stock.

It holds what belongs to the catalog domain and not to one service. A use case, an event model or a flow is here when its first command is one of a service of this domain.

## Contents

- [use-cases/](use-cases/): put a product on sale, retire it, receive stock, correct the stock
- [eventmodeling/catalog-manager-products.md](eventmodeling/catalog-manager-products.md)
- [eventmodeling/backoffice-stock.md](eventmodeling/backoffice-stock.md)

The ZDLs and the API contracts are in the `-api` repository of each service, which must be cloned next to this one. The modular monolith has its own copy in `arcadia-editions-modulith-api`.

## Open questions

The event models, and the use cases that did not exist, were worked out from the ZDLs on 2026-12-27. They wait for a review.

1. Who is the "backoffice operator"? The ZDL only says "backoffice". It may be the catalog manager.
2. There are no queries for products or stock: how does each person find the one to change?
3. A published product that is changed goes back to draft, and so is not on sale until it is published again. Is that wanted?
4. The goals of retiring a product, receiving stock and correcting it were written for this model: no other one says them.
