# §23.5 Payment process

```mermaid
flowchart LR
  start([Order awaiting payment])
  method{Payment method?}

  start --> method
  method -->|Online| gateway[Payment gateway]
  method -->|UPI QR| showQr[Show seller QR]
  showQr --> scan[Buyer pays via UPI]
  scan --> screenshot[Upload screenshot]
  screenshot --> verifyPending[Verification pending]

  gateway --> gatewayOk{Success?}
  gatewayOk -->|Yes| verified[Payment verified]
  gatewayOk -->|No| fail[Payment failed]
  fail --> retry{Retry?}
  retry -->|Yes| method
  retry -->|No| endFail([Terminal fail])

  verifyPending --> review[Seller or admin review]
  review --> verifyOk{Approved?}
  verifyOk -->|Yes| verified
  verifyOk -->|No| reject[Payment rejected]
  reject --> retry

  verified --> sync[Update order status]
  sync --> confirmed([Payment completed])
```