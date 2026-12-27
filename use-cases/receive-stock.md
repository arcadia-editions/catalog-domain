# Receive stock

- **Actor:** Backoffice operator
- **Goal:** have the pieces that arrived available for the next orders
- **Ends:**
  - the pieces are added to the available stock of the edition
  - it is refused, because there would be more pieces than the edition has
- **Model:** [receiveStock](../../catalog-inventory-api/domain-model.zdl#InventoryBackofficeService.receiveStock), [backoffice operator: stock](../eventmodeling/backoffice-stock.md)
