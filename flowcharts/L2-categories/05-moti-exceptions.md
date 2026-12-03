# §8 Moti — exceptions

```mermaid
flowchart TD
  miss[Mandatory info missing §22]
  upload[Image upload failure §22]
  qRej[Quotation rejected §22]
  miss --> fix[Fix and resubmit]
  upload --> retry[Retry upload]
  qRej --> close([Closed or revision per config])
```