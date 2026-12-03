# §22 Authentication

```mermaid
flowchart TD
  mob{Valid mobile?}
  otpSend[Send OTP]
  deliver{OTP delivered?}
  otp{Valid OTP?}
  expired{Expired?}
  attempts{Too many attempts?}
  deactivated{Account deactivated?}
  ok([Session / home])
  err([Error + recovery path])

  mob -->|No| err
  mob -->|Yes| otpSend --> deliver
  deliver -->|No| err
  deliver -->|Yes| otp
  otp --> expired
  expired -->|Yes| err
  otp --> attempts
  attempts -->|Yes| err
  otp --> deactivated
  deactivated -->|Yes| err
  otp -->|Valid| ok
```