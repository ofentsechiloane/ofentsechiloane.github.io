---
title: "HealthSafe: Hospital Ward Services, REST to Message Queues"
category: "Java & Systems"
tags: [Java, Javalin, ActiveMQ, Maven, Microservices]
summary: "Five small services for ward status and emergency staffing, evolving from direct HTTP calls to async messaging."
---
## Overview
HealthSafe is a set of independent services in one flat package, built in stages.

| Service | Port | Role |
|---|---|---|
| ingestion | 7030 | cleans the legacy `wards-outdated.csv` |
| ward | 7031 | wards and departments |
| alert-level | 7032 | emergency status (0 to 8) |
| staffing | 7033 | on-call schedules |
| equipment-alert | 7034 | guaranteed delivery of equipment failure alerts |

## Design progression
1. Clean the messy CSV and expose it over REST
2. Services call each other synchronously over HTTP
3. Replace one call with an ActiveMQ topic (`staffing-events-topic`) to decouple services
4. Use a queue (`equipment-failure-queue`) where delivery must be guaranteed

The core lesson is choosing between a direct call, a topic and a queue.
