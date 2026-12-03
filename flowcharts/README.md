# Flowcharts (Saheli marketplace PRD)

**Requirements source:** only [`../flowchart_requirement_note.md`](../flowchart_requirement_note.md).

## How to read

0. **[MASTER-end-to-end.md](./MASTER-end-to-end.md)** — **one linked flowchart** covering registration → all 7 categories → payment → fulfillment → chat → terminal  
1. [L0-platform-map.md](./L0-platform-map.md) — §23.1 overall architecture  
2. [L1-order-states/order-lifecycle-core.md](./L1-order-states/order-lifecycle-core.md) + [payment](./L1-payment/) — shared lifecycles  
3. [L2-categories/](./L2-categories/) — zoom detail per service (§23.3)  
4. [L3-exceptions/](./L3-exceptions/) — §22 failure domains (§23.12)  
5. [L3-navigation/](./L3-navigation/) — §23.9–23.11 screen/module maps  

Open [`../flowchart.html`](../flowchart.html) and pick **MASTER · End-to-end** first.

## §23 checklist

| ID | Artifact |
|----|----------|
| 23.1 | L0-platform-map.md |
| 23.2 | L1-registration.md |
| 23.3 | L2-categories/01–07 |
| 23.4 | L1-order-states/order-lifecycle-core.md |
| 23.5 | L1-payment/ |
| 23.6 | L1-booking.md + L2 03–04 |
| 23.7 | L1-chat.md |
| 23.8 | L1-delivery.md + delivery-personnel.md |
| 23.9 | L3-navigation/buyer.md |
| 23.10 | L3-navigation/seller.md |
| 23.11 | L3-navigation/admin.md |
| 23.12 | L3-exceptions/*.md |

Preview: open any `.md` in an editor or viewer that renders Mermaid (e.g. VS Code/Cursor preview).

## Working indexes

- [working/REQ-INDEX.md](./working/REQ-INDEX.md)  
- [working/DECISION-INDEX.md](./working/DECISION-INDEX.md)  
- [working/RULES-GATES.md](./working/RULES-GATES.md)  
- [working/NOTIFICATION-MATRIX.md](./working/NOTIFICATION-MATRIX.md)  
- [working/GAPS.md](./working/GAPS.md)  