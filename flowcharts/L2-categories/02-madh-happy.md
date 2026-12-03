# §5 Madh Work — happy path (§5.7)

```mermaid
flowchart TD
  pick[Select Madh product]
  qty[Choose quantity]
  slab[Select wholesale slab §5.4]
  price[System calc price]
  brand[Branding uploads §5.5]
  notes[Notes and requirements]
  fulfillOpt[Delivery or self-pickup]
  submit[Submit request]
  seller[Seller review §5.7]
  acc{Accept?}
  pay([Payment])
  prod[Fulfillment]

  pick --> qty --> slab --> price --> brand --> notes --> fulfillOpt --> submit --> seller --> acc
  acc -->|Yes| pay --> prod
```