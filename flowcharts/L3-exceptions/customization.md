# §22 Customization and quotation (§23.12)

```mermaid
flowchart TD
  sub[Submit customization]
  valid{Mandatory fields?}
  up{Uploads OK?}
  sellerDec{Seller accepts?}
  quote[Quotation issued]
  buyerDec{Buyer accepts quote?}

  sub --> valid
  valid -->|No| fix[Return to form]
  valid -->|Yes| up
  up -->|No| uploadFail[Upload failure retry]
  up -->|Yes| sellerDec
  sellerDec -->|No| rejectPath[Seller rejects — no payment §23.12]
  sellerDec -->|Yes| quote --> buyerDec
  buyerDec -->|No| qRej[Quotation rejected — closure/revision per config §23.12]
  buyerDec -->|Yes| pay([Payment enabled])
```