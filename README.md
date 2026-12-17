# SyncSpace

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/syncspace-crdt/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/syncspace-crdt/actions/workflows/ci.yml)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![WebSockets](https://img.shields.io/badge/Sync-WebSockets-141414)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

A collaborative infinite whiteboard in **TypeScript** where concurrent edits converge deterministically via a **Last-Write-Wins Element-Set CRDT** with Lamport timestamps, paired with **2D QuadTree** spatial indexing and WebSocket synchronization.

## Highlights

- **Conflict-free convergence** — concurrent draws, moves, and deletions resolve via LWW-Element-Set CRDT with Lamport logical clocks (`src/crdt/`).
- **Spatial viewport indexing** — 2D QuadTree partitions canvas objects for fast hit-testing and viewport queries (`src/spatial/`).
- **Real-time WebSocket sync** — broadcasts state deltas and live peer cursors (`src/server/server.ts`).
- **Bilingual canvas UI** — light theme default with dark toggle, EN/UK localization, Welcome / Вітаю splash, and offline/reconnecting indicators (`src/client/index.html`).

---

## Architecture

```mermaid
flowchart LR
    C1[Browser Client A] -->|WebSocket Delta| WS[WS Server src/server/server.ts]
    C2[Browser Client B] -->|WebSocket Delta| WS
    WS --> CRDT[LWW-Element-Set CRDT]
    CRDT --> QT[2D QuadTree Index]
```

## Project layout

```text
src/
  crdt/      # LWW-Element-Set CRDT and Lamport clock
  spatial/   # 2D QuadTree spatial index
  server/    # HTTP static host + WebSocket sync server
  client/    # Interactive HTML5 canvas whiteboard (EN/UK, light/dark)
tests/       # Vitest suites (crdt.test.ts, quadtree.test.ts, syncspace.test.ts)
```

## Quick start

```bash
npm install
npm run build
npm start
```

### Docker Compose

```bash
docker compose up --build
```

## Testing

```bash
npm test
npm run build
```

## License

[MIT](LICENSE)
