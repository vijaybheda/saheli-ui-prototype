# §13.1 §23.4 Order lifecycle (core states)

Not every status applies to every category (§13.1). See [order-by-model-overlays.md](./order-by-model-overlays.md).

```mermaid
stateDiagram-v2
  direction LR

  [*] --> Draft

  Draft --> RequestSubmitted: buyer submits
  RequestSubmitted --> PendingSellerApproval: route to seller
  RequestSubmitted --> QuotationPending: quote required

  PendingSellerApproval --> Accepted: seller accepts
  PendingSellerApproval --> Rejected: seller rejects

  QuotationPending --> QuotationSubmitted: seller quotes
  QuotationSubmitted --> QuotationAccepted: buyer accepts
  QuotationSubmitted --> QuotationRejected: buyer rejects

  Accepted --> AwaitingPayment: approval complete
  QuotationAccepted --> AwaitingPayment

  AwaitingPayment --> PaymentPending: buyer pays
  PaymentPending --> PaymentVerificationPending: UPI screenshot
  PaymentPending --> PaymentCompleted: online success
  PaymentVerificationPending --> PaymentCompleted: verified
  PaymentVerificationPending --> PaymentRejected: verify fail

  PaymentCompleted --> OrderConfirmed

  OrderConfirmed --> Processing
  Processing --> InProduction
  Processing --> ServiceInProgress
  InProduction --> ReadyForDispatch
  InProduction --> ReadyForPickup
  ServiceInProgress --> ReadyForPickup
  ReadyForDispatch --> AssignedToDelivery
  AssignedToDelivery --> Dispatched
  Dispatched --> OutForDelivery
  OutForDelivery --> Delivered
  ReadyForPickup --> Delivered: self-pickup

  Delivered --> Completed
  Completed --> Closed
  Closed --> Archived

  RequestSubmitted --> CancellationRequested
  CancellationRequested --> Cancelled
  Completed --> ReturnRequested
  ReturnRequested --> ReturnApproved
  ReturnRequested --> ReturnRejected
  ReturnApproved --> RefundPending
  RefundPending --> Refunded

  Processing --> OnHold
  Processing --> FulfillmentFailed
  Rejected --> Closed
  Cancelled --> Closed
  QuotationRejected --> Closed
```