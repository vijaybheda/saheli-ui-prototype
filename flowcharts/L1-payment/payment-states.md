# §12 Payment statuses

```mermaid
stateDiagram-v2
  direction LR
  [*] --> PaymentPending

  PaymentPending --> PaymentFailed: gateway fail
  PaymentPending --> PaymentCancelled: user cancel
  PaymentPending --> PaymentScreenshotSubmitted: UPI path
  PaymentPending --> PaymentVerified: online success

  PaymentScreenshotSubmitted --> PaymentVerificationPending
  PaymentVerificationPending --> PaymentVerified: approve
  PaymentVerificationPending --> PaymentRejected: invalid screenshot

  PaymentVerified --> PaymentCompleted: sync order

  PaymentCompleted --> PaymentRefunded: refund
  PaymentRejected --> PaymentPending: retry
  PaymentFailed --> PaymentPending: retry
```