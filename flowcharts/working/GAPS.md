# GAPS — ambiguous or undefined in PRD (§25.13)

Do not treat these as resolved flows; use **per config** or **TBD** nodes in diagrams.

| Topic | PRD reference | Impact |
|-------|---------------|--------|
| Seller does not respond | §22 Orders | No timeout status or escalation steps defined |
| Quotation expiration | §22 Customization (if configured) | TTL not specified |
| OTP retry / lockout limits | §18.1, §22 Authentication | "Configured limits" only |
| Revised request after seller reject | §4.4, §9.5 | "If business rules allow" / resubmission process |
| Delivery retry / reassignment rules | §23.8, §22 Orders | "Where permitted" not detailed |
| Financial reporting formulas | §16.11 | "Defined separately" |
| Mehndi instant vs scheduled detail | §7 | Shorter workflow than Parlour; reuse Parlour rules per §7 |