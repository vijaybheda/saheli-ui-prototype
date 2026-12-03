# Delivery personnel (§2.6, §16.10, §23.8)

```mermaid
flowchart LR
  assign[Receive assignment from seller]
  view[View order and address]
  pickup[Confirm pickup]
  transit[Update dispatch / out for delivery]
  attempt[Delivery attempt]
  ok{Success?}
  done[Confirm completion]
  fail[Report failure §22]

  assign --> view --> pickup --> transit --> attempt --> ok
  ok -->|Yes| done
  ok -->|No| fail
```