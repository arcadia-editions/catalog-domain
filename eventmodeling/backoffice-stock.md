# Backoffice operator: stock

What the backoffice operator sees and does to keep the stock of each edition right. Orders move the stock by themselves.

## Open the stock of a product

Once for each SKU, with its first quantity.

```mermaid
eventmodeling

tf 01 ui BackofficeOperator.NewStockPosition
tf 02 cmd CatalogInventory.createInventoryPosition
tf 03 rmo CatalogInventory.InventoryPosition ->> 02
tf 04 ui BackofficeOperator.StockPage
```

## Receive stock

```mermaid
eventmodeling

tf 01 ui BackofficeOperator.StockPage
tf 02 cmd CatalogInventory.receiveStock
tf 03 evt CatalogInventory.StockReceived ->> 02
tf 04 rmo CatalogInventory.InventoryPosition ->> 02
tf 05 ui BackofficeOperator.StockPage
```

## Correct the stock

Always with a reason: damaged, lost, found, returned or a manual correction.

```mermaid
eventmodeling

tf 01 ui BackofficeOperator.StockPage
tf 02 cmd CatalogInventory.adjustStock
tf 03 evt CatalogInventory.StockAdjusted ->> 02
tf 04 rmo CatalogInventory.InventoryPosition ->> 02
tf 05 ui BackofficeOperator.StockPage
```
