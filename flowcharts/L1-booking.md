# §23.6 Booking and availability (Parlour §6, Mehndi §7)

## Parlour instant booking (§6.3)

```mermaid
flowchart TD
  pStart([Select parlour])
  pros[Load available professionals]
  pickPro[Buyer selects professional]
  slots[Show available slots]
  pickSlot[Select slot]
  services[Select services §6.6]
  fit{Services fit slot? §6.6}
  cart[Booking cart summary]
  reval{Slot still free? §6.3}
  pay[Payment and confirm §6.7]
  ok([Booking confirmed])

  pStart --> pros --> pickPro --> slots --> pickSlot --> services --> fit
  fit -->|No| slots
  fit -->|Yes| cart --> reval
  reval -->|No| failSlot([Booking failure §22])
  reval -->|Yes| pay --> ok
```

## Parlour scheduled (§6.4)

```mermaid
flowchart TD
  sStart([Select parlour])
  date[Select future date]
  avail[Check pro availability]
  sRest[Same as instant from pro pick onward]
  sStart --> date --> avail --> sRest
```