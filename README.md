# JCSafeScan

Emergency QR code platform (Car / Dog / Luggage / Other) — scan a QR to securely call the
owner or an emergency contact without ever exposing a real phone number.

This repo currently contains **Phase 1: the backend API**. The Flutter mobile app is Phase 2,
built in a follow-up pass once this API is verified working.

## Stack

Node.js + Express + TypeScript, PostgreSQL via Prisma, Stripe (one-time $5 QR payment), Twilio
Voice + SMS (masked calling, no exposed numbers), Socket.IO (in-house notifications — no
Firebase), Swagger/OpenAPI docs, Docker.

## Getting started

```bash
cd backend
cp .env.example .env      # fill in real Stripe/Twilio keys when you have them
npm install
npx prisma migrate dev    # requires a running Postgres (see docker-compose.yml)
npm run seed               # optional demo user + demo Car QR at /scan/demo-car-qr
npm run dev
```

API runs at `http://localhost:4000`. Swagger docs at `http://localhost:4000/api/docs`.

### With Docker

```bash
cd backend
docker-compose up --build
```

## Where to plug in real credentials

All third-party integrations are wired against placeholder env vars in `.env.example` and work
end-to-end once you drop in real keys — no code changes needed:

- **Stripe**: `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`. Point a Stripe CLI/dashboard webhook
  at `POST /api/payments/webhook` listening for `checkout.session.completed`.
- **Twilio**: `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_API_KEY_SID`/`SECRET` (for Voice
  access tokens), `TWILIO_TWIML_APP_SID` (create a TwiML App whose Voice Request URL is
  `POST {APP_BASE_URL}/api/calls/voice-webhook`), `TWILIO_CALLER_ID_NUMBER`,
  `TWILIO_MESSAGING_FROM_NUMBER`.

## Architecture notes / tradeoffs (read before extending)

- **Auth is mobile-number-only, no OTP**, exactly as specified. This means knowledge of a phone
  number is sufficient to log in as that user. `src/modules/auth/auth.service.ts` is written with
  a clean seam to add Twilio Verify OTP later — recommended before any real production rollout.
- **Secure calling** uses the Twilio Voice JS SDK (Twilio Client) in the public scan page instead
  of asking anonymous callers for their phone number: the browser calls into a TwiML App, the
  voice webhook resolves the real destination server-side and `<Dial>`s it with Twilio's own
  caller ID. Neither side ever sees the other's real number.
- **Notifications are in-house** (Socket.IO + a `Notification` table), per explicit request to
  skip Firebase. This only delivers in real time while the app has a live socket connection —
  there is no way to push to a fully killed app without FCM/APNs. The REST list/read endpoints
  cover catch-up on reconnect.
- **Blocked callers** are matched by an IP+browser+device fingerprint (no login exists on the
  public scan page), exposed as `blockIdentifier` on scan/call log entries so an owner can block
  directly from history.

## Project structure

```
backend/
  src/
    config/       env, db (Prisma), stripe, twilio, socket.io
    modules/       auth, qr, emergencyContacts, payments, scan, calls,
                   blockedCallers, notifications (one folder per domain: validation,
                   service, controller, routes)
    common/        middlewares (auth, error, rate limit, validation, Twilio signature),
                   utils (masking, device parsing, JWT, phone/address validation, QR image gen)
  prisma/          schema.prisma (11 tables), seed.ts
  public/scan/     the public "SCAN & CALL" web page (served for every QR scan)
  swagger/         OpenAPI spec config
```
