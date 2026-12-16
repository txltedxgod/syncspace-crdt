# SyncSpace CRDT

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/syncspace-crdt/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/syncspace-crdt/actions)

A real-time collaborative infinite canvas built with a Last-Write-Wins Element-Set CRDT, Lamport logical clocks, 2D QuadTree spatial indexing, and WebSocket state synchronization.

![SyncSpace CRDT Demo](assets/demo.gif)

## Architecture

- **CRDT engine (`src/crdt/engine.ts`)**: Last-Write-Wins Element-Set with Lamport clocks (`counter`, `peerId`), sanitized payload updates, and tombstone garbage collection.
- **Spatial index (`src/spatial/quadtree.ts`)**: 2D QuadTree for bounding-box queries across canvas elements.
- **WebSocket room server (`src/server/room.ts`, `src/server/server.ts`)**: Broadcasts delta operations and sends snapshots to newly connected peers.
- **Browser client (`src/client/index.html`)**: HTML5 Canvas client with English (`en`) and Ukrainian (`uk`) UI, light and dark themes, and live sync status.

## Quick start

```bash
npm install
npm run build
npm start
# open http://localhost:3000 in multiple tabs
```

Or with Docker Compose:

```bash
docker compose up --build
```

## Tests

```bash
npm test
```

## License

[MIT](LICENSE)
