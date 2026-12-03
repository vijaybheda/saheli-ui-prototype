# §21 General System Rules → diagram guards

| # | Rule | Guard label |
|---|------|-------------|
| 1 | Seller only approved categories | `categoryApproved?` |
| 2 | Seller may have multiple approved categories | (listing scope) |
| 3 | Buyer multi-seller purchases | (separate orders) |
| 4 | Order has buyer, seller, unique ID | `createOrder` |
| 5 | Chat group per order | `createOrderChat` |
| 6 | Chat tied to order | (lifecycle) |
| 7 | Category-specific order data | `attachOrderConfig` |
| 8 | No payment before customization approval | **blocks payment** |
| 9 | No payment before quotation accepted | **blocks payment** |
| 10 | Direct purchase when configured | skip approval |
| 11 | Wholesale from seller slabs | `calcWholesale` |
| 12 | Appointment slots validated | `slotValid?` |
| 13 | No double booking | `slotStillFree?` |
| 14 | Delivery personnel scoped to seller | `assignDelivery` |
| 15–16 | Buyer/seller own data only | RBAC |
| 17 | Admin RBAC | RBAC |
| 18–19 | Archived chat hidden, retained | chat state |
| 20 | Actions by order status | `allowedAction?` |
| 21 | Payment verify ≠ payment submit | parallel states |
| 22 | Audit status changes | system log |