# §19 §23.4 Quotation and approval-based requests

Applies to: custom stitching, Madh customization, Moti, Painting, Jute bulk (§19).

```mermaid
flowchart LR
  subgraph buyerLane ["Buyer"]
    sel[Select product/service]
    req[Enter requirements + uploads]
    sub[Submit request]
    revQ[Review quotation]
    accQ{Accept quote?}
  end

  subgraph sellerLane ["Seller"]
    notif[Receive notification]
    rev[Review request]
    dec{Accept request?}
    quote[Submit quotation]
  end

  subgraph systemLane ["System"]
    ord[(Order record)]
    chat[Create order chat §14.1]
    payGate{Payment allowed? §21.8-9}
    pay([Payment flow])
    close([Closed / reject path])
  end

  sel --> req --> sub --> ord
  sub --> chat
  sub --> notif --> rev --> dec
  dec -->|No| close
  dec -->|Yes| quote --> revQ --> accQ
  accQ -->|No| close
  accQ -->|Yes| payGate
  payGate -->|Yes| pay
  payGate -->|No| close
```