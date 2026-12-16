# SyncSpace CRDT

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/syncspace-crdt/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/syncspace-crdt/actions)

Спільне нескінченне полотно в реальному часі на базі Last-Write-Wins Element-Set CRDT, логічних годинників Лампорта, просторового індексу QuadTree та синхронізації через WebSocket.

![Демо SyncSpace CRDT](assets/demo.gif)

## Архітектура

- **CRDT-рушій (`src/crdt/engine.ts`)**: Last-Write-Wins Element-Set із годинниками Лампорта (`counter`, `peerId`), валідацією атрибутів та очищенням tombstone-записів.
- **Просторовий індекс (`src/spatial/quadtree.ts`)**: 2D QuadTree для швидкого пошуку елементів у межах області перегляду.
- **WebSocket-сервер (`src/server/room.ts`, `src/server/server.ts`)**: Розсилає дельта-операції та надсилає знімок стану новим клієнтам.
- **Вебклієнт (`src/client/index.html`)**: HTML5 Canvas клієнт із підтримкою англійської (`en`) та української (`uk`) мов, світлої й темної тем і статусом підключення.

## Швидкий запуск

```bash
npm install
npm run build
npm start
# відкрийте http://localhost:3000 у кількох вкладках
```

Або через Docker Compose:

```bash
docker compose up --build
```

## Тести

```bash
npm test
```

## Ліцензія

[MIT](LICENSE)
