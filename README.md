# Open Platform v1.2.0

A modular, extensible server platform with a plugin marketplace, real-time WebSockets, AI integration, Redis caching, audit logging, and JWT authentication — built on Node.js and Express.

## What's New in 1.2.0

| Feature | Details |
|---------|---------|
| 📡 **WebSockets** | Socket.io attached at startup; plugins get namespaces |
| 💬 **Real-time chat** | Chat plugin upgraded with WS room messaging + typing indicators |
| 🔴 **Redis cache** | Token blacklisting, in-memory fallback, cache flush API |
| 🔒 **Logout revocation** | Tokens are blacklisted on logout — no reuse possible |
| 📊 **Admin dashboard** | Stats, audit log, plugin config, cache management |
| 🔍 **Audit log** | Persistent MongoDB log of all security + platform events |
| ⚙️ **Plugin config** | Per-plugin settings persisted to DB with enable/disable toggle |
| 🆔 **Request IDs** | Every request gets a `X-Request-ID` for distributed tracing |
| 📈 **Metrics** | In-process counters: RPS, status codes, routes, memory |
| 📖 **API Docs** | Swagger UI at `/api/docs` |

See [CHANGELOG.md](CHANGELOG.md) for the full diff.

---

## Quick Start

```bash
npm install
cp .env .env.local   # edit DATABASE_URI, JWT_SECRET, ANTHROPIC_API_KEY
npm run dev
```

Server starts at:
- **REST API** → `http://localhost:3000/api`
- **WebSocket** → `ws://localhost:3000`
- **API Docs** → `http://localhost:3000/api/docs`
- **Health** → `http://localhost:3000/health`

---

## WebSocket Usage

Connect to the chat plugin namespace:

```javascript
import { io } from 'socket.io-client';

const socket = io('http://localhost:3000/plugins/chat', {
  auth: { token: '<your_jwt>' }
});

// Join a room
socket.emit('room:join', { roomId: 'general' });

// Send a message
socket.emit('message:send', { roomId: 'general', content: 'Hello!' });

// Receive messages
socket.on('message:new', (msg) => console.log(msg));

// Typing indicator
socket.emit('user:typing', { roomId: 'general' });
socket.on('user:typing', ({ userId }) => console.log(`${userId} is typing...`));
```

---

## API Overview

| Route | Description |
|-------|-------------|
| `GET /health` | Health + service status |
| `GET /api/docs` | Swagger UI |
| `POST /api/auth/register` | Register |
| `POST /api/auth/login` | Login |
| `POST /api/auth/logout` 🔒 | Logout (blacklists token) |
| `GET /api/auth/me` 🔒 | Own profile |
| `GET /api/users` 🔒 | List users |
| `POST /api/ai/chat` 🔒 | AI chat |
| `POST /api/ai/stream` 🔒 | Streaming AI |
| `GET /api/marketplace/plugins` | Browse marketplace |
| `GET /api/admin/stats` 🔒👑 | Dashboard stats |
| `GET /api/admin/audit` 🔒👑 | Audit log |
| `GET /api/plugins/weather/current` 🔒 | Live weather |
| `GET /api/plugins/chat/rooms` 🔒 | Chat rooms (REST) |

🔒 = auth required · 👑 = admin role required

---

## CLI

```bash
openplatform start --port 3000
openplatform install analytics
openplatform remove analytics
openplatform update
openplatform list
npm run audit:report -- --days 7 --category auth
```

---

## Project Structure

```
open-platform/
├── src/
│   ├── core/
│   │   ├── cache.js          ← Redis / in-memory cache
│   │   ├── eventBus.js       ← Plugin pub/sub event bus  [NEW]
│   │   ├── auditLog.js       ← Persistent audit logging  [NEW]
│   │   ├── pluginConfig.js   ← Per-plugin config store   [NEW]
│   │   ├── wsManager.js      ← Socket.io manager         [NEW]
│   │   ├── pluginLoader.js
│   │   ├── pluginSandbox.js
│   │   ├── pluginUpdater.js
│   │   ├── permissionManager.js
│   │   └── logger.js
│   ├── middleware/
│   │   ├── requestId.js      ← X-Request-ID injection    [NEW]
│   │   ├── metricsMiddleware.js ← In-process metrics     [NEW]
│   │   ├── authMiddleware.js
│   │   └── errorHandler.js
│   ├── modules/
│   │   ├── admin/            ← Admin dashboard API       [NEW]
│   │   ├── auth/
│   │   ├── users/
│   │   ├── ai/
│   │   └── marketplace/
│   └── plugins/
│       ├── weather/
│       └── chat/             ← WebSocket upgraded        [NEW]
├── scripts/
│   └── auditReport.js        ← Audit report CLI          [NEW]
├── CHANGELOG.md              ← Full diff                 [NEW]
└── docs/
    ├── api.md
    └── plugin-development.md
```

---

## Requirements

- Node.js >= 18
- MongoDB >= 6
- Redis (optional — falls back to in-memory if unavailable)

---

## License

MIT
