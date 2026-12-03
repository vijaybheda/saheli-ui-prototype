# §10 Painting — happy path (§10.4)

```mermaid
flowchart TD
  provider[Select painting provider]
  text[Text instructions §10.2]
  imgs[Reference images]
  audio[Audio requirements §10.3]
  qty[Frames or bulk qty §10.2]
  submit[Submit request]
  seller[Seller review attachments §10.4]
  ok{Can fulfill?}
  quote[Custom quotation §10.5 no auto bulk discount]
  discuss[Order chat discussion]
  accQ{Buyer accepts quote?}
  pay([Payment before agree §10.5])
  fulfill[Fulfillment]

  provider --> text --> imgs --> audio --> qty --> submit --> seller --> ok
  ok -->|No| rej([Rejected])
  ok -->|Yes| quote --> discuss --> accQ
  accQ -->|Yes| pay --> fulfill
  accQ -->|No| close([Closed])
```