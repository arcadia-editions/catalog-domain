# Catalog manager: products

What the catalog manager sees and does with a product, from its draft until it is retired.

## Create a product

It starts as a draft, and is not on sale.

```mermaid
eventmodeling

tf 01 ui CatalogManager.NewProduct
tf 02 cmd CatalogProducts.createProduct
tf 03 rmo CatalogProducts.Product ->> 02
tf 04 ui CatalogManager.ProductPage
```

## Change a product

A published product goes back to draft, so it has to be published again.

```mermaid
eventmodeling

tf 01 ui CatalogManager.ProductPage
tf 02 cmd CatalogProducts.updateProduct
tf 03 rmo CatalogProducts.Product ->> 02
tf 04 ui CatalogManager.ProductPage
```

## Publish it

It is on sale from its launch date.

```mermaid
eventmodeling

tf 01 ui CatalogManager.ProductPage
tf 02 cmd CatalogProducts.publishProduct
tf 03 evt CatalogProducts.ProductPublished ->> 02
tf 04 rmo CatalogProducts.Product ->> 02
tf 05 ui CatalogManager.ProductPage
```

## Retire it

A draft or a published product. There is no way back.

```mermaid
eventmodeling

tf 01 ui CatalogManager.ProductPage
tf 02 cmd CatalogProducts.retireProduct
tf 03 evt CatalogProducts.ProductRetired ->> 02
tf 04 rmo CatalogProducts.Product ->> 02
tf 05 ui CatalogManager.ProductPage
```
