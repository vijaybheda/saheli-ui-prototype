# Master end-to-end flowchart (linked platform journey)

**Purpose:** One connected flowchart covering the full marketplace lifecycle from [`flowchart_requirement_note.md`](../flowchart_requirement_note.md) — registration through category-specific order models, payment, fulfillment, chat, and terminal states.

**How to read:** Follow the spine top → bottom. Diamonds are shared gates. Category subgraphs are parallel branches that **rejoin** at payment / booking confirm.

Smaller files under L1–L3 remain detail zooms; this chart is the single linked overview.

```mermaid
flowchart TB
  start([Platform start])

  subgraph entry ["1. Entry and roles §1-§2"]
    role{Who is using the app?}
    buyerApp[Buyer app §15]
    sellerApp[Seller portal §16]
    adminApp[Admin portal §17]
    deliveryApp[Delivery personnel §2.6]
  end

  subgraph auth ["2. Registration / auth §18"]
    bReg[Buyer mobile + OTP §18.1]
    sReg[Seller docs + categories §18.2]
    admApprove{Admin approve vendor? §16.2}
    partial[Partial category approval]
    fullOk[Approved modules only §21.1]
    rejVend[Vendor rejected]
    bHome[Buyer home - 7 categories]
  end

  subgraph browse ["3. Discover §11 §15"]
    search[Search / browse / providers]
    eligible{Eligible seller for category? §1.1}
    product[Product or service detail]
  end

  subgraph routeCat ["4. Route by service category §3"]
    cat{Category?}
    stitch[Stitching §4]
    madh[Madh Work §5]
    parlour[Parlour §6]
    mehndi[Mehndi §7]
    moti[Moti Work §8]
    jute[Jute Bag §9]
    paint[Painting §10]
  end

  subgraph stitchPath ["Stitching models §4.2"]
    stType{Ready-made or custom?}
    stReady[Ready-made - cart path]
    stCustom[Custom + measurements §4.3-4.4]
    stSeller{Seller accept custom?}
  end

  subgraph madhPath ["Madh path §5.7"]
    mdQty[Qty + wholesale slab §5.4]
    mdBrand[Branding uploads §5.5]
    mdSeller{Seller accept?}
  end

  subgraph bookPath ["Parlour / Mehndi booking §6-§7"]
    bkMode{Instant or scheduled?}
    bkSlot[Pick pro + slot + services]
    bkFit{Services fit / slot free? §6.3 §6.6}
  end

  subgraph quotePath ["Quote-based Moti / Painting / Jute bulk §8-§10 §19"]
    qSubmit[Submit requirements + media]
    qChat[Create order chat §14.1]
    qSeller{Seller can fulfill?}
    qQuote[Seller quotation]
    qBuyer{Buyer accept quote? §21.9}
  end

  subgraph jutePath ["Jute fork §9"]
    jType{Direct/sample or bulk?}
    jDirect[Direct cart §9.2]
    jBulk[Bulk request §9.5]
  end

  subgraph cartPay ["5. Cart / payment gates §11-§12 §21.8-10"]
    cart[Cart validate stock price slots §11.3]
    payGate{Payment allowed?}
    payMethod{Online or UPI QR?}
    online[Gateway payment §12.1]
    upi[QR + screenshot verify §12.2]
    payOk{Payment verified?}
    orderConfirm[Order confirmed §13]
  end

  subgraph fulfill ["6. Fulfillment §13 §23.8"]
    process[Processing / production / service]
    fulfillOpt{Delivery or self-pickup? §11.1}
    assign[Assign seller delivery staff §16.10]
    deliver[Dispatch → out for delivery]
    pickup[Ready for pickup]
    delivered[Delivered]
    complete[Completed]
  end

  subgraph chatLife ["7. Chat lifecycle §14 - parallel"]
    chatActive[Order chat active]
    chatMod[Moderation §14.5]
    chatEnd[Inactive → archive ~15d]
  end

  subgraph terminal ["8. Terminal / recovery §13 §22"]
    cancel[Cancel / return / refund]
    rejectClose[Rejected → closed]
    rate[Ratings §15.14]
    archiveOrd[Archive order]
    endNode([End])
  end

  start --> role
  role -->|Buyer| buyerApp --> bReg --> bHome
  role -->|Seller| sellerApp --> sReg --> admApprove
  role -->|Admin| adminApp
  role -->|Delivery| deliveryApp
  admApprove -->|Full| fullOk
  admApprove -->|Partial| partial --> fullOk
  admApprove -->|Reject| rejVend
  fullOk --> sellerApp

  bHome --> search --> eligible
  eligible -->|No| search
  eligible -->|Yes| product --> cat

  cat -->|Stitching| stitch --> stType
  cat -->|Madh| madh --> mdQty
  cat -->|Parlour| parlour --> bkMode
  cat -->|Mehndi| mehndi --> bkSlot
  cat -->|Moti| moti --> qSubmit
  cat -->|Jute| jute --> jType
  cat -->|Painting| paint --> qSubmit

  stType -->|Ready| stReady --> cart
  stType -->|Custom| stCustom --> stSeller
  stSeller -->|Yes| payGate
  stSeller -->|No| rejectClose

  mdQty --> mdBrand --> mdSeller
  mdSeller -->|Yes| payGate
  mdSeller -->|No| rejectClose

  bkMode --> bkSlot --> bkFit
  bkFit -->|No| bkSlot
  bkFit -->|Yes| payGate

  jType -->|Direct| jDirect --> cart
  jType -->|Bulk| jBulk --> qSubmit

  qSubmit --> qChat --> qSeller
  qSeller -->|No| rejectClose
  qSeller -->|Yes| qQuote --> qBuyer
  qBuyer -->|Yes| payGate
  qBuyer -->|No| rejectClose

  cart --> payGate
  payGate -->|No - needs approval/quote| rejectClose
  payGate -->|Yes - direct or approved| payMethod
  payMethod -->|Online| online --> payOk
  payMethod -->|UPI| upi --> payOk
  payOk -->|No - retry/fail §22| payMethod
  payOk -->|Yes| orderConfirm

  orderConfirm --> process
  orderConfirm -.-> chatActive
  qChat -.-> chatActive
  chatActive --> chatMod --> chatActive

  process --> fulfillOpt
  fulfillOpt -->|Delivery| assign --> deliver --> delivered
  fulfillOpt -->|Self-pickup| pickup --> delivered
  delivered --> complete --> rate --> archiveOrd --> endNode

  process --> cancel
  cancel --> archiveOrd
  rejectClose --> chatEnd
  complete -.-> chatEnd
  chatEnd --> archiveOrd
  deliveryApp --> assign

  adminApp -.->|"Approvals orders support §17"| admApprove
  adminApp -.->|"Monitor orders"| process
```

## Covered in this single chart

| Area | Linked how |
|------|------------|
| Roles / apps | Entry diamond |
| Buyer + seller registration | Auth subgraph; partial approval |
| Browse gate §1.1 | Eligible seller check |
| All 7 categories | Category router |
| Direct / custom / booking / quote / bulk | Parallel model subgraphs rejoining at payment |
| Cart + online/UPI payment | Shared payment spine |
| Delivery vs self-pickup | Fulfillment |
| Chat create / moderate / archive | Parallel dotted path |
| Reject / cancel / rate / archive | Terminal |

## Intentionally zoomed elsewhere (same package)

Detail nodes (every §13 status, every §22 failure variant, every §15 screen) stay in L1–L3 files so this master chart stays readable. Use the side menu for zooms; this file is the **linked spine**.
