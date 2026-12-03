# §6 Parlour — happy path

See also [L1-booking.md](../L1-booking.md).

```mermaid
flowchart TD
  mode{Instant or scheduled? §6.1}
  instant[Instant flow §6.3]
  sched[Scheduled flow §6.4]
  tree[Service category tree §6.5]
  multi[Multiple services §6.6]
  confirm[Booking confirmation §6.7]
  pay([Payment])
  book([Confirmed booking])

  mode -->|Instant| instant --> tree
  mode -->|Scheduled| sched --> tree
  tree --> multi --> confirm --> pay --> book
```