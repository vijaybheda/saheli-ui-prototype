# §23.8 Delivery and self-pickup

```mermaid
flowchart LR
  checkout[Fulfillment choice §11.1]
  checkout --> delivery{Delivery or self-pickup?}

  delivery -->|Self-pickup| readyPickup[Ready for pickup]
  readyPickup --> buyerPickup[Buyer collects]
  buyerPickup --> done([Delivered])

  delivery -->|Delivery| assign[Seller assigns personnel §16.10]
  assign --> accept[Assignment to delivery personnel §2.6]
  accept --> pickup[Pickup from seller]
  pickup --> dispatch[Dispatched]
  dispatch --> out[Out for delivery]
  out --> attempt{Delivery success?}
  attempt -->|Yes| confirm[Confirm delivery]
  confirm --> done
  attempt -->|No| retry[Retry or reassign per config §23.8]
  retry --> assign
```