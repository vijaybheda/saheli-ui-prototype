# §22 Product and service management

```mermaid
flowchart TD
  browse[Buyer browses]
  gate{Provider eligible for category? §1.1}
  stock{Available stock?}
  catOk{Seller category approved? §21.1}
  priceOk{Price config valid?}

  browse --> gate
  gate -->|No| blockA([Cannot place request])
  gate -->|Yes| catOk
  catOk -->|No| blockB([Listing unavailable])
  catOk -->|Yes| stock
  stock -->|No| blockC([Product unavailable])
  stock -->|Yes| priceOk
  priceOk -->|No| blockD([Config error])
  priceOk -->|Yes| continue([Continue purchase flow])
```