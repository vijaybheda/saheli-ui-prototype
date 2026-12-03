# §4 Stitching — exceptions

```mermaid
flowchart TD
  reject[Seller rejects §4.4]
  notify[Notify buyer]
  noPay[Payment blocked]
  revise{Resubmit allowed? per config}
  revise -->|Yes| resubmit[Revised request]
  revise -->|No| closed([Closed])

  reject --> notify --> noPay --> revise
```