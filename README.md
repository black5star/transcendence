# Pongline / Transcendence

This repository implements a full-stack multiplayer Pong-style game experience named **Pongline** with social features (chat, friends), user management, and a containerized microservices architecture.

## 🚀 Project Overview

- **Game**: Real-time ping-pong (Pong) in three modes (local vs local, bot, remote multiplayer via WebSockets).  
- **Auth**: JWT/cookie-based authentication with 42 intra integration, 2FA support, guest flow, register/login/logout, plus online presence updates.  
- **Profile & stats**: Match history, wins/losses, active tournaments, username/avatar settings.  
- **Chat**: Private and global messaging, notifications, friend-based contacts and block logic.  
- **Service architecture**: `api-gateway`, `auth-service`, `chat-service`, `game-service`, `user-management-service`, `frontend` in Docker Compose.

## 🧱 Concepts & Tech Stack

### Frontend

- `frontend/src/main.ts`: app bootstrap, router handling, auth initialization, and socket connection.  
- `frontend/src/core/`: minimal SPA framework with `Router`, `Store`, `Client` API wrapper.  
- `frontend/src/features/`: page components for auth (`LoginPage`, `registerFlow`, `terminalUI`), game (`Menu`, `Game`, `Render`), chat, profile, settings, and utility pages.
- Rendering uses `<canvas>` in `frontend/src/features/game/Render.ts` with direct 2D drawing (`drawCourt`, `drawPaddles`, `drawBall`, scores, winner overlay).  
- Game loop runs with `requestAnimationFrame`, handles key events (`W/S` and `ArrowUp/ArrowDown`), and updates game state per mode.

### Game modes in `frontend/src/features/game/Render.ts`

- `local`: both paddles controlled locally with keyboard.  
- `bot`: left paddle AI mirrors ball movement in a prescribed zone.  
- `remote`: player input emitted via `socket.io`, state synchronized from server using `gameState` events.

### Backend game server

- `services/game-service/src/index.ts`: Fastify HTTP routes and Socket.IO server.  
- `services/game-service/src/game/gameLogic.ts`: shared authoritative physics loop with ball movement, wall bounce, paddle collision, score, win condition (first to 5), and room lifecycle.  
- `services/game-service/src/game/database.ts`: room creation, match result persistence to Prisma DB + tournament progression (upsert player, record matches, notify on final).  
- WebSocket events: `joinGame`, `playerInput`, `disconnect`, and emits `gameState`, `gameStart`, `gameOver`, `gameFull`, `playerDisconnected`, `gameNotFound`.

### Auth & user management

- `services/auth-service`: Fastify auth endpoints for register/login/guest, 2FA and validation. Uses Prisma to store users and userAuth.  
- `services/user-management-service`: account details, friends, blocks, online status, avatars, search, etc.  
- Authentication cookie: `access_token` with role (`warrior`, `guest`) used by the router and guards.

### Chat service

- `services/chat-service`: message history, chat friends (with block filtering), notifications, unread counters.  
- Real-time updates with WS `activeUsers` map + notification push.

### API Gateway

- `api-gateway/nginx.conf`: reverse proxy and path-based routing to microservices.  
- Docker Compose gateway mapping on `8443` for external access.

## 🔧 Key flows

1. User hits frontend (`/`) → landing page.  
2. Login/register/guest and token setup in cookie.  
3. Auth checks via `/api/auth/validate`; user metadata stored in `appStore`.  
4. Play game from Profile > Ping Pong menu: choose `local`, `bot` or `remote`.  
5. Remote game uses `game-service` socket rooms: create/join room, sync state every ~16ms with `updateRoom`.  
6. Match end persists to DB and updates player stats.
7. Tournament creation/join flow uses tournament API plus `game-service` automated updates; once tournament final is played, winners are auto-notified via chat-service `notify`.  
8. In-app chat uses `chat-service` to fetch friend list, dynamic online presence from user management service, and stores conversation history persistently.

## 🧹 Run & development (inferred)

From project root, use Docker Compose:

```bash
docker compose up --build
```

Or start individual services using `npm`/`pnpm` within each `/services/*` and `frontend` if preferred.  
Set `.env` with required service URLs (`VITE_API_GATEWAY_URL`, `VITE_WSSURL`, `AUTH_SERVICE_URL`, `USER_SERVICE_URL`, `CHAT_SERVICE_URL`, etc.).

## 🧩 Structure breakdown

- `frontend/`: Vite TS SPA, components mimic terminal UI aesthetics, retro neon style.  
- `services/auth-service/`: auth + session + passport / 42 OAuth + 2FA.  
- `services/chat-service/`: messaging + notification persistence.  
- `services/game-service/`: real-time multiplayer game logic, rooms and matches.  
- `services/user-management-service/`: user graph (friends/blocks) and profile data.

## 💡 Notes

- The game logic is intentionally simple classic Pong.  
- `'remote'` mode uses server-authoritative state with a one-directional sync (server → clients), while player commands are transmitted by each player client.  
- Room IDs are generated as UUID slices.

## 🎯 What Pongline is about

Pongline is a retro-inspired multiplayer arcade platform that combines:

- fast, low-latency competitive gameplay (first-to-5 scoring),  
- social match tracking and leaderboards,  
- chat and user presence,  
- tournament promotion (auto finalization and notifications).  

It’s designed as a “kubernetes-native” microservices playground for authentication, persistence, WS game state and responsive browser-based play.
