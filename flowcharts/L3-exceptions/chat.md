# §22 Chat

```mermaid
flowchart TD
  send[Send message]
  inactive{Conversation active?}
  phone{Phone detected? §14.5}
  abuse{Abusive content?}
  upOk{Attachment OK?}

  send --> inactive
  inactive -->|No| archived[Archived access blocked §22]
  inactive -->|Yes| phone
  phone -->|Yes| blockNum[Block / flag]
  phone -->|No| abuse
  abuse -->|Yes| blockAbuse[Block / flag]
  abuse -->|No| upOk
  upOk -->|No| uploadFail[Retry upload]
  upOk -->|Yes| delivered([Message delivered])
```