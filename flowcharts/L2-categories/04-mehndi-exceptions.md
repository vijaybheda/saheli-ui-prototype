# §7 Mehndi — exceptions

Reuse Parlour booking failure patterns (§7: same scheduling principles).

```mermaid
flowchart TD
  unavail[Professional or slot unavailable §22]
  unavail --> retry[Select another slot or provider]
  checkoutLost[Slot lost during checkout]
  checkoutLost --> retry
```