---
title: "GridWatch: Community Power Outage Detection"
category: "Backend & Cloud"
tags: [Java 21, Spring Boot, PostgreSQL, Docker, Render, Leaflet]
summary: "Residents and simulated IoT sensors report power status; GridWatch clusters the reports and shows who is affected on a live map."
live: https://gridwatch-cktr.onrender.com
repo: https://github.com/ofentsechiloane/GridWatch
---
## Problem
Power cuts in South Africa are frequent and unpredictable. When the lights go off, nobody can quickly tell whether it is their breaker or the whole area, and utility fault lines rarely give area-level information.

## Solution
A REST API plus a web dashboard. Anyone submits an ON, OFF, UNSTABLE or RESTORED report with coordinates. GridWatch groups reports within 1 km and 30 minutes into an outage and scores confidence.

| Stage | Rule |
|---|---|
| POSSIBLE | 2+ reports |
| LIKELY | 3+ reports |
| CONFIRMED | 5+ reports |
| Restored | 2+ ON/RESTORED reports nearby |
| Auto-close | no activity for 180 min |

An "Is It Just Me?" check compares your location against nearby reports to say whether the fault is local or widespread.

## How it's built
- **Backend:** Spring Boot 3.5 (Web, Data JPA, Validation, Security, Actuator) on Java 21
- **Data:** PostgreSQL 16, with H2 for the local profile
- **Frontend:** HTML, CSS, JavaScript and Leaflet on GitHub Pages
- **Ops:** Docker, Render with managed PostgreSQL, GitHub Actions CI, Prometheus metrics and JSON logs
- **Jobs:** `OutageExpiryJob` runs every 5 minutes and closes stale outages
- **Security:** devices authenticate with their own API key; the prod profile refuses to start without `ADMIN_KEY`

## Status and next steps
Simulated devices work; an ESP32 prototype is still pending. Next up are history, reliability stats and prediction.
