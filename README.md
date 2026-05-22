# Vaktir

**Real-time aurora-borealis alerts for hotel guests.**
A PWA that wakes guests up the moment the Northern Lights are visible — by push notification, WhatsApp, and email.

🌐 **Live:** [vaktir.com](https://vaktir.com)

> Source is in a private repository. This page is a public overview for portfolio and discussion. Reach out at [nikmankyr@gmail.com](mailto:nikmankyr@gmail.com) for a code walkthrough.

---

## The problem

You travel to the Arctic to see the Northern Lights. You're asleep when they appear. The hotel staff knows, but there's no good way to wake the right guests at 2 AM — only the ones who actually want to be woken — without disturbing everyone else.

## The solution

Guests scan a QR code at check-in, pick which channels they want to be notified on (Web Push, WhatsApp, email), and the moment hotel staff confirm the aurora is visible, every opted-in guest gets a personal alert across all their selected channels — in seconds.

## Features

- **Multi-channel delivery** — Web Push (VAPID), WhatsApp (Twilio), email (Resend) — guest picks any combination
- **Guest self-registration** — QR code → web form → consent → preferences. No friction at the front desk.
- **Hotel dashboard** — one-click trigger, guest list, alert history, settings
- **Multi-hotel** — every hotel has its own dashboard, guest pool, and settings
- **NOAA Kp-index monitoring** — live aurora-forecast polling
- **Timezone-aware dark hours** — accounts for the hotel's location when deciding what counts as nighttime
- **Polar-night handling** — correct behavior in locations with no sunrise/sunset
- **GDPR compliant** — explicit consent, one-click unsubscribe per channel
- **Installable PWA** — Android, desktop, iOS 16.4+ via Add to Home Screen
- **Admin panel** — cross-hotel monitoring

## Architecture

```
┌──────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Guest PWA  │────▶│  Express API    │────▶│   PostgreSQL    │
│ (React+Vite) │     │  (TypeScript)   │     │   (Supabase)    │
└──────────────┘     └─────────────────┘     └─────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
   ┌─────────┐         ┌──────────┐        ┌─────────┐
   │ Web Push│         │ Twilio   │        │ Resend  │
   │ (VAPID) │         │ WhatsApp │        │ (email) │
   └─────────┘         └──────────┘        └─────────┘

   NOAA Kp-index API ──▶ background poller ──▶ alert eligibility
```

## Tech stack

| Layer | Tech |
|-------|------|
| Frontend | React, Vite, PWA with service worker |
| Backend | Node.js, Express, TypeScript |
| Database | PostgreSQL (Supabase) |
| Push | Web Push (VAPID) |
| WhatsApp | Twilio WhatsApp API |
| Email | Resend |
| Forecast | NOAA SWPC Kp-index |
| Hosting | PM2 on Netcup VPS, Cloudflare |

## Engineering notes

A few things that turned out to be harder than they sounded:

- **iOS Web Push** — only works on iOS 16.4+, and only when the PWA is installed via Add to Home Screen. Service worker must be loaded from the same origin as the manifest. Required testing on a real device against a production-style HTTPS preview build, not dev server.
- **Dark hours calculation** — sunrise/sunset libraries blow up at polar latitudes (Tromsø, Reykjavík, Murmansk). Had to handle the "no sunrise today" case and define a fallback dark window.
- **WhatsApp template approval** — Twilio's WhatsApp templates need Meta business verification and template approval. Built a fallback to SMS for cases where the template hasn't been approved for that country yet.
- **Multi-tenant isolation** — every hotel has its own VAPID keys, Twilio sender, and admin account. Designed the data model around `hotel_id` from day one — no retrofitting.

## Status

Live with paying hotels in Norway and Iceland. Active development.

---

*Built by [@nikmankyr](https://github.com/nikmankyr). For more projects see [my profile](https://github.com/nikmankyr).*
