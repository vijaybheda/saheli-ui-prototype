# §23.9 Buyer navigation (§15)

```mermaid
flowchart LR
  auth[§15.1 Registration / OTP]
  home[§15.2 Home - 7 categories]
  search[§15.3 Search]
  providers[§15.4 Provider listing]
  listings[§15.5 Product listing]
  detail[§15.6 Details]
  cart[§15.7 Cart / checkout]
  orders[§15.8 Orders]
  track[§15.9 Tracking]
  chats[§15.10 Chats]
  meas[§15.11 Measurements]
  addr[§15.12 Addresses]
  cancel[§15.13 Cancel / return]
  rate[§15.14 Ratings]
  support[§15.15 Support]
  profile[§15.16 Profile]

  auth --> home
  home --> search
  home --> providers
  providers --> listings --> detail
  detail --> cart
  home --> orders --> track
  home --> chats
  home --> meas
  home --> addr
  orders --> cancel
  orders --> rate
  home --> support
  home --> profile
```