# SyncSpace

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/syncspace-crdt/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/syncspace-crdt/actions/workflows/ci.yml)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![WebSockets](https://img.shields.io/badge/Sync-WebSockets-141414)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Спільне нескінченне полотно (whiteboard) на **TypeScript**, де одночасні правки детерміновано зводяться через **LWW-Element-Set CRDT** із логічним годинником Лампорта, просторовим індексом **2D QuadTree** та синхронізацією через WebSocket.

## Ключові особливості

- **Безконфліктна синхронізація** — одночасні малювання, переміщення та видалення зводяться через LWW-Element-Set CRDT із годинником Лампорта (`src/crdt/`).
- **Просторовий індекс** — 2D QuadTree індексує об’єкти полотна для швидкого пошуку у видимій області (`src/spatial/`).
- **WebSocket у реальному часі** — розсилає дельти стану та курсори інших учасників (`src/server/server.ts`).
- **Двомовний інтерфейс** — світла тема за замовчуванням із перемикачем на темну, локалізація EN/UK, заставка Вітаю / Welcome та індикатор підключення (`src/client/index.html`).

---

## Архітектура

```mermaid
flowchart LR
    C1[Клієнт A] -->|WebSocket Delta| WS[WS-сервер src/server/server.ts]
    C2[Клієнт B] -->|WebSocket Delta| WS
    WS --> CRDT[LWW-Element-Set CRDT]
    CRDT --> QT[2D QuadTree Індекс]
```

## Структура проєкту

```text
src/
  crdt/      # LWW-Element-Set CRDT та годинник Лампорта
  spatial/   # Просторовий індекс 2D QuadTree
  server/    # HTTP-сервер статики та WebSocket-синхронізація
  client/    # Інтерактивне полотно HTML5 Canvas (EN/UK, light/dark)
tests/       # Тести Vitest (crdt.test.ts, quadtree.test.ts, syncspace.test.ts)
```

## Швидкий старт

```bash
npm install
npm run build
npm start
```

### Docker Compose

```bash
docker compose up --build
```

## Тестування

```bash
npm test
npm run build
```

## Ліцензія

[MIT](LICENSE)
