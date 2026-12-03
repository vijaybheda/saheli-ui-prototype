# §5 Madh — exceptions

```mermaid
flowchart TD
  rej[Seller rejects §5.7]
  notify[Notify buyer]
  block[No payment §21.8]
  rej --> notify --> block --> closed([Closed])
```