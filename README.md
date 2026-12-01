# WiFiPass Kenya

**One internet pass. Many participating Wi-Fi locations.**

WiFiPass addresses a common Kenyan pain point: a household pays for home Wi-Fi, but the user must buy mobile bundles again when leaving home. WiFiPass is a roaming-access membership for a growing network of independently owned, participating hotspots.

## Non-negotiable product truth
WiFiPass cannot unlock arbitrary private Wi-Fi networks. Each hotspot owner must opt in, agree to commercial terms, and connect a compatible captive portal/router/RADIUS integration. The app must clearly show only verified participating hotspots as available.

## Monorepo structure
- `apps/web` — responsive customer/provider web app prototype
- `apps/api` — Node.js API
- `database` — PostgreSQL schema
- `docs` — architecture, provider onboarding, security and launch checklist

## MVP sequence
1. Register users and providers; verify phone numbers.
2. Provider onboarding, hotspot registration and manual approval.
3. M-Pesa Daraja STK Push with signed/verified callback processing and idempotency.
4. Pass entitlement and expiry enforcement.
5. Router integration: MikroTik Hotspot / RADIUS, per-provider credentials, session accounting.
6. Hotspot map with live status and coverage disclaimer.
7. Android/iOS client, accessibility and production testing.

## Status
Early development scaffold. No live hotspots, payment collection, or internet access is connected yet. Sample hotspot data is explicitly marked as demo data. Do not market a plan as usable until at least one provider integration and end-to-end test are verified.

## Local API
```sh
cd apps/api
npm install
cp .env.example .env
npm start
```
Health endpoint: `/health`.
