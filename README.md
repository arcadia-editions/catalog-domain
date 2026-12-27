# catalog-domain

> [!IMPORTANT]
> **The application was not built from the new specs.** This repository is one of them: `main` is the current spec, and `spec/2026-12` its first version.
>
> Which code corresponds to which tag of the specs is in the README of each service: [catalog-inventory-service-java](https://github.com/arcadia-editions/catalog-inventory-service-java). No code corresponds to this spec: the microservices stay at the original one. The implementation that is adapted to the new specs is [arcadia-editions-modulith-service-kotlin](https://github.com/arcadia-editions/arcadia-editions-modulith-service-kotlin), from `arcadia-editions-modulith-api`.

What the catalog manager and the backoffice do with the products and their stock.

It holds what belongs to the catalog domain and not to one service. A use case, an event model or a flow is here when its first command is one of a service of this domain.

## Contents

- [use-cases/](use-cases/): put a product on sale, retire it, receive stock, correct the stock
- [eventmodeling/catalog-manager-products.md](eventmodeling/catalog-manager-products.md)
- [eventmodeling/backoffice-stock.md](eventmodeling/backoffice-stock.md)

The ZDLs and the API contracts are in the `-api` repository of each service, which must be cloned next to this one. The modular monolith has its own copy in `arcadia-editions-modulith-api`.

`spec/2026-12` was written against [catalog-inventory-api 0.3.0](https://github.com/arcadia-editions/catalog-inventory-api/tree/release/service-all/v0.3.0), [catalog-products-api 0.2.0](https://github.com/arcadia-editions/catalog-products-api/tree/release/service-all/v0.2.0).

To see the models, open them in VS Code with the [ZenWave Platform](https://marketplace.visualstudio.com/items?itemName=ZenWave360.zenwave-platform) extension. The event models are Mermaid, so GitHub draws them too.

## Open questions

The event models, and the use cases that did not exist, were worked out from the ZDLs on 2026-12-27. They wait for a review.

1. Who is the "backoffice operator"? The ZDL only says "backoffice". It may be the catalog manager.
2. There are no queries for products or stock: how does each person find the one to change?
3. A published product that is changed goes back to draft, and so is not on sale until it is published again. Is that wanted?
4. The goals of retiring a product, receiving stock and correcting it were written for this model: no other one says them.
