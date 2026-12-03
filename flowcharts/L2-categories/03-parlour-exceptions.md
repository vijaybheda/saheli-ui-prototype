# §6 Parlour — exceptions (§22 Booking)

```mermaid
flowchart TD
  slotGone[Slot unavailable at checkout §22]
  conflict[Booking conflict §22]
  invalid[Services do not fit slot §6.6]
  cancel[Booking cancellation §22]

  slotGone --> pickAgain[Return to slot selection]
  conflict --> pickAgain
  invalid --> adjust[Adjust services or slot]
  cancel --> cancelled([Cancelled])
```