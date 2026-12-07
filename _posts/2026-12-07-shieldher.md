---
title: "ShieldHer: Fast Help for People Facing Online Harassment"
category: "Backend & Cloud"
tags: [Java, Spring Boot, JWT, PostgreSQL, Hackathon]
summary: "An FNB Hackathon web app with an SOS button, trusted contacts and a safe-reporting guide."
live: https://shieldher-wjq4.onrender.com/
---
## Problem
Online harassment can escalate into stalking and real-world violence, yet many survivors don't know where to report or how to ask for help quickly and quietly.

## Solution
- **SOS button:** one tap sends the user's message, and location if permitted, to all trusted contacts
- **Trusted contacts:** add, edit and remove emergency contacts
- **Support hub:** helplines, reporting steps and safety tips

## How it's built
Spring Boot REST API with JWT auth and BCrypt-hashed passwords, a PostgreSQL schema of `users`, `emergency_contacts`, `alerts` and `support_resources`, and a mobile-first static frontend.

```
SOS tap → sos.js gets location → POST /api/alerts
  → AlertService saves → NotificationService messages contacts
  → status SENT / FAILED → UI confirmation
```

## Design principles
Minimal clicks, a calm tone, privacy by default, and location shared only with consent. ShieldHer does not replace emergency services.

## Next
SMS/WhatsApp delivery, a quick-exit mode, an evidence log and partnerships with GBV organisations.
