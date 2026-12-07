---
title: "Robot Worlds: A Multiplayer Java Client-Server Game"
category: "Java & Systems"
tags: [Java 21, TCP, JSON, Javalin, SQLite, EoDSQL, GitLab CI, Docker]
summary: "A brownfield team project: a TCP game server grown over four iterations with tests, CI, persistence and a web API."
---
## What it is
A central server holds a grid world; clients connect over TCP and exchange JSON to launch, move and fight robots. We inherited the codebase and extended it without breaking existing behaviour, validating against a supplied reference server.

## Iterations
1. **Acceptance tests:** black-box tests against the reference server
2. **Build pipelines:** CLI world config (`-s`, `-o`, `-p`), a GitLab pipeline and a Dockerfile
3. **Persistence:** SQLite save/restore behind a repository interface, plus a client refactor guided by CodeScene
4. **Separation of concerns:** four layers (Domain, Transport, Data Access, Web API), a Javalin HTTP API sharing the same `CommandRouter`, and EoDSQL replacing raw JDBC

## What I learned
- Self-starting acceptance tests make CI reliable
- Keeping layers strictly downward-calling made swapping JDBC for an ORM touch one class
- Code-health metrics are most useful when they pick the next refactor
