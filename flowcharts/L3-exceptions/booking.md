# §22 Booking — slot unavailable at checkout (§23.12)

```mermaid
flowchart TD
  confirm[Confirm booking]
  reval{Slot still free? §6.3}
  ok([Confirmed])
  fail[Booking failure]
  pick[Return to slot selection]
  cancel[Booking cancelled §22]

  confirm --> reval
  reval -->|Yes| ok
  reval -->|No| fail --> pick
  fail --> cancel
```