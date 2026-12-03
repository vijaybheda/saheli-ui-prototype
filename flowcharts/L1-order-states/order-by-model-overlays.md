# Which order statuses apply per model (§13.1)

| Model | Typical path (subset of §13.1) |
|-------|--------------------------------|
| STITCH-READY | Draft → cart/checkout → Payment* → OrderConfirmed → Processing → Ready* → Delivered/Completed |
| STITCH-CUSTOM | RequestSubmitted → PendingSellerApproval → Accepted → Payment* → … |
| MADH-CUSTOM | Same as custom approval; wholesale calc before submit §5.7 |
| PARLOUR-INSTANT / SCHEDULED | Booking confirm → Payment* → ServiceInProgress → Completed (delivery N/A often) |
| MEHNDI-BOOK | Same scheduling spine as Parlour §7 |
| MOTI-QUOTE | Quotation* states mandatory §8 |
| JUTE-DIRECT | Cart path like STITCH-READY §9.2 |
| JUTE-BULK | RequestSubmitted → approval → Payment* → InProduction → … |
| PAINT-QUOTE | Quotation* + audio §10; no auto bulk discount §10.5 |