# §11.3 §15.7 Cart and checkout

```mermaid
flowchart TD
  cart[Cart contents]
  val{Validate §11.3}
  valStock[Availability and stock]
  valPrice[Pricing and slabs]
  valSlot[Booking slots if applicable]
  valMeas[Measurements if applicable]
  addr[Delivery address or self-pickup §11.1]
  total[Final payable amount]
  pay([Payment §12])

  cart --> val
  val --> valStock
  val --> valPrice
  val --> valSlot
  val --> valMeas
  valStock & valPrice & valSlot & valMeas --> valOk{All valid?}
  valOk -->|No| cart
  valOk -->|Yes| addr --> total --> pay
```