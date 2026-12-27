# Correct the stock

- **Actor:** Backoffice operator
- **Goal:** make the stock say what there is, when pieces are damaged, lost, found or returned
- **Ends:**
  - the available stock is corrected, and the reason is kept
  - it is refused, because there would be fewer pieces than none, or more than the edition has
- **Model:** [adjustStock](../../catalog-inventory-api/domain-model.zdl#InventoryBackofficeService.adjustStock), [backoffice operator: stock](../eventmodeling/backoffice-stock.md)
