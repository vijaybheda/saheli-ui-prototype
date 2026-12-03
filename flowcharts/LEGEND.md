# Legend

Source: PRD §25.14 and §23.12.

| Symbol in Mermaid | Meaning |
|-------------------|---------|
| `([text])` | Start or end |
| `[text]` | Process step |
| `{text}` | Decision |
| `[(text)]` | Persisted record |
| `subgraph` | Swimlane or phase |

| Edge | Meaning |
|------|---------|
| Solid | Primary path |
| Label on edge | Branch outcome |

**Swimlanes:** Buyer, Seller, Admin, Delivery personnel, System.

**Dotted "per config":** Behavior defined by admin/seller configuration — see [working/GAPS.md](./working/GAPS.md) when PRD is silent.