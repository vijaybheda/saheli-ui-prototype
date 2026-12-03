# §23.10 Seller navigation (§16)

```mermaid
flowchart TD
  reg[§16.1 Registration]
  dash[§16.3 Dashboard]
  listings[§16.4 Product listing mgmt]
  config[§16.5 Category configs x7]
  orders[§16.6 Order management]
  chat[§16.7 Chat]
  ratings[§16.8 Ratings]
  profile[§16.9 Business profile]
  delivery[§16.10 Delivery personnel]
  stats[§16.11 Statistics]
  support[§16.12 Support]

  reg --> dash
  dash --> listings
  dash --> config
  dash --> orders
  dash --> chat
  dash --> ratings
  dash --> profile
  dash --> delivery
  dash --> stats
  dash --> support
```