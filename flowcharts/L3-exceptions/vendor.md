# §22 Vendor registration — partial approval (§23.12)

```mermaid
flowchart TD
  submit[Registration submitted]
  docs{Docs valid?}
  admin[Admin review §16.2]
  dec{Decision}
  full[All categories approved]
  part[Partial category approval]
  rej[Vendor rejected]
  access[Seller sees approved modules only]

  submit --> docs
  docs -->|No| missing[Missing / invalid docs §22]
  docs -->|Yes| admin --> dec
  dec --> full --> access
  dec --> part --> access
  dec --> rej
  suspend[Suspension §22] --> suspendEnd[No operate until lifted]
```