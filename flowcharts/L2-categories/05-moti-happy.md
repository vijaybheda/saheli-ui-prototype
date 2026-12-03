# §8 Moti Work — happy path (§8.3)

```mermaid
flowchart TD
  browse[Browse Moti services]
  pick[Select provider and service]
  ref[Reference images and instructions §8.2]
  submit[Submit request]
  review[Seller review §8.3]
  fulfillQ{Can fulfill?}
  quote[Provide price quotation]
  buyerQ[Buyer reviews quotation]
  acceptQ{Accept quote?}
  pay([Payment])
  life[Order lifecycle continues]

  browse --> pick --> ref --> submit --> review --> fulfillQ
  fulfillQ -->|No| reject([Rejected])
  fulfillQ -->|Yes| quote --> buyerQ --> acceptQ
  acceptQ -->|Yes| pay --> life
  acceptQ -->|No| close([Closure per config §19])
```