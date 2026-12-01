# Architecture and product rules

## Customer journey
Sign up with Kenyan mobile number → select an available pass → pay through M-Pesa → backend verifies Daraja callback → activate entitlement → locate an approved participating hotspot → captive portal authenticates entitlement → router reports session usage → pass expires or is revoked.

## Network model
This is a federation/roaming product, not a universal Wi-Fi password. Each ISP, venue or hotspot owner must participate and install/configure a supported gateway. Initial target integration: MikroTik Hotspot with RADIUS accounting; design adapters so other router vendors can be added. Do not expose router admin credentials to the mobile client.

## Payment safety
Use Daraja sandbox first. Never activate access from the phone's success screen alone. Verify callback authenticity/transaction details, match amount and phone/order, enforce unique receipt/checkout IDs, process callbacks idempotently, and record audit events. Store secrets only in deployment secret storage.

## Privacy/security
Minimise personal data; protect phone numbers; use HTTPS; hash passwords; use short-lived access tokens and refresh-token rotation; rate-limit OTP/payment endpoints; isolate provider data; log administrative actions; provide account deletion and privacy notice before launch.
