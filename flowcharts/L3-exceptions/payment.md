# §22 Payment fails (§23.12)

```mermaid
flowchart TD
  pay[Payment attempt]
  meth{Method}
  gw{Gateway OK?}
  shot{Screenshot valid?}
  ver{Verified?}

  pay --> meth
  meth -->|Online| gw
  gw -->|No| fail[Payment failed]
  gw -->|Yes| success([Success])
  meth -->|UPI| shot
  shot -->|No| reject[Payment rejected]
  shot -->|Yes| ver
  ver -->|No| reject
  ver -->|Yes| success
  fail --> retry{Retry?}
  reject --> retry
  retry -->|Yes| pay
  retry -->|No| terminal([Terminal / cancel order per policy])
```