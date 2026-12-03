# §23.1 Overall system architecture

Source: `flowchart_requirement_note.md` only.

```mermaid
flowchart TB
  subgraph roles ["User roles §2"]
    buyer[Buyer / Customer]
    seller[Seller / Vendor]
    admin[Admin]
    projHead[Project Head]
    teamLead[Team Leader]
    delivery[Delivery Personnel]
  end

  subgraph surfaces ["Applications"]
    buyerApp[Buyer mobile app §15]
    sellerApp[Seller app or portal §16]
    adminWeb[Admin web portal §17]
  end

  subgraph shared ["Shared platform capabilities §23.1"]
    auth[Registration and OTP §18]
    orders[Order management §13]
    pay[Payment §12]
    chat[Order chat §14]
    notify[Notifications §20]
    search[Search and catalog §11]
  end

  buyer --> buyerApp
  seller --> sellerApp
  admin --> adminWeb
  projHead --> adminWeb
  teamLead --> adminWeb
  delivery --> sellerApp

  buyerApp --> auth
  buyerApp --> orders
  buyerApp --> pay
  buyerApp --> chat
  buyerApp --> search
  sellerApp --> orders
  sellerApp --> pay
  sellerApp --> chat
  sellerApp --> notify
  adminWeb --> orders
  adminWeb --> notify
  orders --> notify
  pay --> notify
  chat --> notify

  delivery --> orders

  style shared fill:#C2E5FF,stroke:#3DADFF
```