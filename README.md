# Social Autopilot

**Plan, schedule and measure social media posts from one calendar, on your own server.**

> [!IMPORTANT]
> Social Autopilot is a rebranded copy of **[Postiz](https://github.com/gitroomhq/postiz-app)** (v1.47.0), made by the Postiz team and licensed under [AGPL-3.0](LICENSE). The core product, its features and its architecture are their work. For support, documentation and the hosted version, please use [postiz.com](https://postiz.com) and [docs.postiz.com](https://docs.postiz.com).

**Contents:** [How it works](#how-it-works) · [Features](#features) · [Architecture](#architecture) · [Run it](#run-it) · [Project structure](#project-structure) · [License](#license)

## How it works

```mermaid
flowchart LR
  W[Write a post] --> C[Calendar] --> Q[Workflow waits<br/>until the right time] --> P[Published to<br/>the chosen channels] --> A[Analytics]
```

## Features

- Schedule to 28+ channels, including Facebook, Instagram, LinkedIn, X, TikTok, YouTube, Reddit and Discord
- Calendar view and media library
- Analytics
- Teams: invite people to write, comment and schedule
- AI help for writing, plus a public API for tools such as n8n and Make

## Architecture

```mermaid
flowchart TD
  U[Browser] --> F[Frontend<br/>React]
  X[Browser extension] --> B
  F --> B[Backend API<br/>NestJS]
  B <--> D[(PostgreSQL)]
  B <--> R[(Redis)]
  B --> T[Temporal<br/>workflow engine]
  T --> O[Orchestrator<br/>background jobs]
  O --> S[Social networks]
```

A post becomes a Temporal workflow. If the server restarts, the workflow continues instead of losing the post.

## Run it

You need Docker, Node.js and pnpm.

```bash
git clone https://github.com/TanimSec/Social-Autopilot.git
cd Social-Autopilot
pnpm install
pnpm run dev:docker       # databases and Temporal
pnpm run prisma-db-push   # create the tables
pnpm run dev              # all apps
```

The [Postiz documentation](https://docs.postiz.com) lists the environment variables and the keys each social network needs.

| Compose file | Use |
|---|---|
| `docker-compose.dev.yaml` | Services for local development |
| `docker-compose.yaml` | Full stack |
| `docker-compose.dokploy.yaml` | Deployment on Dokploy |

Replace every example password and secret in these files before going online.

## Project structure

```text
apps/
  frontend/       interface
  backend/        API
  orchestrator/   scheduled jobs
  extension/      browser extension
  commands/  sdk/
libraries/        code shared between the apps
```

## License

[AGPL-3.0](LICENSE), the same as Postiz. If you run a changed version for others over a network, you must offer them its source code.
