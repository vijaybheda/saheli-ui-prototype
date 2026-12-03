# §4 Stitching — happy path

```mermaid
flowchart TD
  browse[Browse stitching listings]
  detail[Product details §4.5]
  type{Ready-made or custom? §4.2}

  browse --> detail --> type
  type -->|Ready-made| qty[Select quantity]
  qty --> cart[Cart §11.3]
  cart --> checkout[Checkout]
  checkout --> pay([Payment])
  pay --> fulfill[Fulfillment §13]

  type -->|Custom| opts[Product options]
  opts --> meas[Measurements §4.3]
  meas --> customReq[Requirements + images]
  customReq --> submit[Submit customization §4.4]
  submit --> chat[Order chat §14]
  submit --> sellerRev[Seller review]
  sellerRev --> acc{Accepted?}
  acc -->|Yes| payCustom([Payment enabled §21.8])
  payCustom --> fulfill
```