# §9 Jute Bag — happy paths

## Direct / sample (§9.2)

```mermaid
flowchart LR
  browse[Browse products]
  sample[Select 1-2 or sample qty]
  cart[Add to cart §11.3]
  checkout[Checkout]
  pay([Direct payment])
  fulfill[Fulfillment]

  browse --> sample --> cart --> checkout --> pay --> fulfill
```

## Bulk request (§9.5)

```mermaid
flowchart TD
  bulk[Select bulk purchase]
  qty[Enter quantity]
  slab[Wholesale slabs §9.4]
  logos[Logos and images §9.3]
  audio[Audio notes optional]
  submit[Submit bulk request]
  seller[Seller review §9.5]
  acc{Accept?}
  pay([Payment])
  prod[Production lifecycle]

  bulk --> qty --> slab --> logos --> audio --> submit --> seller --> acc
  acc -->|Yes| pay --> prod
```