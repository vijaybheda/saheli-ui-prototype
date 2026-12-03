# §10 Painting — exceptions

```mermaid
flowchart TD
  audioFail[Audio upload or record fail §22]
  qExp[Quotation expired if configured §22]
  audioFail --> retry[Retry]
  qExp --> newQuote[New quotation per config]
```