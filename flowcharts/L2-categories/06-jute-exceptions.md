# §9 Jute — exceptions

```mermaid
flowchart TD
  rej[Seller rejects bulk §9.5]
  rej --> notify[Notify buyer]
  notify --> resub{Resubmission per config}
  resub -->|Yes| bulkAgain[New bulk request]
  resub -->|No| closed([Closed])
```