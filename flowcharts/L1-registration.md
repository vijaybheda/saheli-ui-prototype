# §18 §23.2 Registration and authentication

## Buyer (§18.1)

```mermaid
flowchart TD
  bStart([Buyer opens app])
  bMob[Enter mobile number]
  bOtp[Send OTP]
  bEnter[Enter OTP]
  bValid{OTP valid?}
  bErr[Show error / retry per config]
  bHome([Buyer home §15.2])

  bStart --> bMob --> bOtp --> bEnter --> bValid
  bValid -->|No| bErr --> bEnter
  bValid -->|Yes| bHome
```

## Seller (§18.2, §16.2)

```mermaid
flowchart TD
  sStart([Seller registration])
  sData[Personal and business info]
  sDocs[Upload verification documents]
  sCat[Select service categories]
  sSubmit[Submit application]
  sPending[(Pending vendor)]
  adm[Admin review §16.2]
  admDec{Approve vendor?}
  partial[Partial category approval]
  sFull[Full approval]
  sRej[Rejection with reason]
  sAccess([Access approved modules only])

  sStart --> sData --> sDocs --> sCat --> sSubmit --> sPending --> adm --> admDec
  admDec -->|Partial| partial --> sAccess
  admDec -->|Full| sFull --> sAccess
  admDec -->|Reject| sRej
```