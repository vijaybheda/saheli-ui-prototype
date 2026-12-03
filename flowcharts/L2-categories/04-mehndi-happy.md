# §7 Mehndi — happy path (§7.2)

```mermaid
flowchart TD
  cat[Select Mehndi Work]
  providers[Browse providers]
  pick[Select provider]
  svc[Select service category]
  slot[Date time and slot §7.2]
  review[Review booking]
  pay([Payment §7.2])
  confirmed([Booking confirmed])

  cat --> providers --> pick --> svc --> slot --> review --> pay --> confirmed
```