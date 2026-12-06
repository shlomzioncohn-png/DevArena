# DevArena

Competitive programming platform for practice and live contests: sandboxed multi-language code execution in Docker, automated judging and scoring, real-time leaderboards (SignalR) and AI-powered hints.

> **Status:** 🚧 In development – Stage 0 (project setup)

## Features (MVP)

- **Challenges** – browse, filter and solve programming challenges with sample and hidden test cases.
- **Isolated code execution** – every submission runs in a disposable Docker container (no network, CPU / memory / process limits).
- **Automated judging** – verdicts (Accepted, Wrong Answer, Time Limit, Memory Limit, Runtime Error) with CPU time and memory usage.
- **Live contests** – automatic start/finish, scoring by correctness, solve speed and code efficiency.
- **Real-time leaderboard** – updates pushed to all participants via SignalR.
- **AI hints** – graded hints (direction → algorithm → pseudo-code), never a full solution; blocked during active contests.

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | C# / ASP.NET Core 9, Entity Framework Core, SQL Server |
| Frontend | Angular, Angular Material, Monaco Editor |
| Real-time | SignalR |
| Code execution | Separate Worker service + Docker sandbox per submission |
| Architecture | Modular Monolith, Clean Architecture per module, Outbox pattern |
| Testing | xUnit, Testcontainers, NetArchTest |

## Architecture

```mermaid
flowchart LR
  SPA[Angular] -- REST + JWT --> API
  SPA <-- SignalR --> API
  API[DevArena.Api] --> DB[(SQL Server)]
  W[DevArena.Worker] --> DB
  W -- docker run --> SB[[Sandbox container]]
```

## Documentation

- [Product & Technical Specification (Hebrew)](docs/DevArena-Specification.md)
- [Work Plan (Hebrew)](docs/DevArena-Work-Plan.md)

## Roadmap

- [ ] Stage 1 – Infrastructure & authentication
- [ ] Stage 2 – Challenges & code workspace
- [ ] Stage 3 – Code execution engine
- [ ] Stage 4 – Events & real-time updates
- [ ] Stage 5 – Competitions
- [ ] Stage 6 – Scoring & leaderboard
- [ ] Stage 7 – AI hints
- [ ] Stage 8 – Hardening, tests & deployment

## Author

Shlomzion Cohn
