# §22 Orders (§23.12)

```mermaid
flowchart TD
  sellerRej[Seller rejects request]
  sellerSilent[Seller does not respond — TBD see GAPS.md]
  buyerCan[Buyer cancels]
  fulfillFail[Fulfillment fails]
  terminal[Order terminal state]

  sellerRej --> notify[Notify buyer]
  notify --> noPay[Payment disabled]
  noPay --> closed([Closed])

  buyerCan --> cancelFlow[Cancellation requested]
  cancelFlow --> cancelled([Cancelled])

  fulfillFail --> onHold[On hold / fail status]
  onHold --> refund[Refund pending per policy]

  closed --> terminal
  cancelled --> terminal
  terminal --> archive[Archive chat §14]
```