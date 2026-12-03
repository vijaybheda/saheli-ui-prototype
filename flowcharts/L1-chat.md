# §23.7 Chat lifecycle

```mermaid
flowchart TD
  trig{Request type §14.1}
  create[Auto-create order chat]
  active[Active conversation]
  msg[Text / image / PDF / audio §14.4]
  mod{Moderation §14.5}
  block[Block or flag message]
  orderEnd{Order terminal?}
  inactive[Mark inactive §14.3]
  retain[Retention period configurable ~15d]
  archive[Archive §14.3]
  store[(Backend retention)]

  trig -->|Order / bulk / custom / quote| create --> active
  active --> msg --> mod
  mod -->|Fail| block
  mod -->|Pass| active
  active --> orderEnd
  orderEnd -->|Yes| inactive --> retain --> archive --> store
```