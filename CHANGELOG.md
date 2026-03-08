# Changelog

All notable changes to this project will be documented in this file.
Follows [Semantic Versioning](https://semver.org/).

---

## [1.2.0] — 2025-03-08

### Added

- **WebSocket support** — Socket.io attached to the HTTP server at startup. Plugins now receive a `wsManager` reference in `init()` and can create dedicated namespaces (`/plugins/<name>`).
- **Chat plugin WebSocket upgrade** — Real-time events via Socket.io namespace `/plugins/chat`:
  - `room:join` / `room:leave` — join and leave rooms
  - `message:send` → `message:new` — broadcast messages to all room members
  - `user:typing` — typing indicator relay
  - `room:created` — broadcasts new rooms to all connected clients
- **Redis cache layer** (`src/core/cache.js`) — wraps `ioredis` with a transparent in-memory fallback. Used for rate limiting, session caching, and token blacklisting.
- **Token blacklisting on logout** — `POST /api/auth/logout` now adds the JWT to the cache blacklist; all subsequent requests with that token return `401 TOKEN_REVOKED`. Auth middleware checks the blacklist on every request.
- **Plugin Event Bus** (`src/core/eventBus.js`) — `EventEmitter`-based pub/sub for inter-plugin and platform communication. Plugins subscribe via `pluginOn()` and all listeners are auto-removed on plugin unload.
  - Built-in platform events: `platform:startup`, `platform:shutdown`, `platform:request`, `platform:broadcast`
- **Admin module** (`src/modules/admin/`) — new endpoints (admin role required):
  - `GET /api/admin/stats` — users, plugins, WebSocket connections, server metrics, event counts
  - `GET /api/admin/audit` — paginated audit log with filters (category, action, userId, date range)
  - `GET /api/admin/audit/summary` — aggregated audit summary (last N days)
  - `GET /api/admin/plugins/configs` — list all plugin configurations
  - `GET /api/admin/plugins/:name/config` — get per-plugin config
  - `PUT /api/admin/plugins/:name/config` — update per-plugin config and enable/disable flag
  - `DELETE /api/admin/cache` — flush cache (full or by prefix)
  - `GET /api/admin/events` — event bus stats and subscriptions
  - `PUT /api/admin/users/:id/role` — change user role
- **Audit log** (`src/core/auditLog.js`) — persists security and platform events to MongoDB with buffering before DB is ready. Records: auth events, plugin installs, admin actions.
- **Per-plugin config persistence** (`src/core/pluginConfig.js`) — store and retrieve plugin settings from MongoDB with in-memory cache. Supports `get`, `set`, `merge`, `isEnabled`, `setEnabled`, `delete`.
- **Request ID middleware** (`src/middleware/requestId.js`) — injects a `uuid v4` into `req.id` and `X-Request-ID` response header; honours incoming `X-Request-ID` from upstream gateways.
- **Metrics middleware** (`src/middleware/metricsMiddleware.js`) — lightweight in-process counters: total requests, by method, by status code, by normalised route, error rate, RPS, memory usage.
- **Swagger/OpenAPI docs** — served at `GET /api/docs` via `swagger-ui-express`.
- **Health check upgrades** — `GET /health` now reports database status, cache type, loaded plugin names, and uptime.
- **Audit report CLI** — `npm run audit:report` (or `node scripts/auditReport.js --days 7 --category auth`) prints a formatted summary.
- **New test suite** `tests/v120.test.js` — covers cache CRUD, blacklisting, event bus, metrics middleware, WebSocket manager, and request ID middleware.

### Changed

- `src/server.js` — now creates an `http.Server` explicitly (required for Socket.io), initialises cache before starting, and passes `{ wsManager, eventBus, cache }` to `pluginLoader.loadAll()`.
- `src/app.js` — added Swagger UI, request ID middleware, metrics middleware, per-user rate limit key, and admin routes.
- `src/core/pluginLoader.js` — `loadAll(platformServices)` now accepts a services bag and passes it to each plugin's `init()` call.
- `src/modules/auth/authMiddleware.js` — added async token blacklist check on every authenticated request.
- `src/modules/auth/authService.js` — `logout()` now blacklists the token via cache.
- `src/plugins/chat/plugin.json` — bumped to `2.1.0`.
- `src/config/config.js` — added `websocket` config block; updated default AI model to `claude-sonnet-4-5`.
- `.env` — added `WS_ENABLED`, `WS_PING_INTERVAL`, `WS_PING_TIMEOUT`, `AUDIT_LOG_ENABLED`, `AUDIT_LOG_RETENTION_DAYS`.
- `package.json` — version `1.2.0`; added `socket.io`, `ioredis`, `uuid`, `swagger-ui-express`, `yamljs`; added `audit:report` script.

### Fixed

- Graceful shutdown now properly cleans up WebSocket namespaces and emits `platform:shutdown` event before closing the HTTP server.
- Plugin event listeners are now fully removed when a plugin is unloaded, preventing memory leaks.

---

## [1.0.0] — 2025-01-01

### Added
- Initial release
- Express server with Helmet, CORS, rate limiting, compression
- JWT authentication (register, login, refresh, forgot/reset password)
- Mongoose user model with roles and login lockout
- Plugin system with VM sandbox and permission manager
- Plugin auto-updater
- Marketplace registry browser with install/uninstall
- AI module with Anthropic Claude chat, completion, and SSE streaming
- Weather plugin (Open-Meteo, no API key required)
- Chat plugin (REST API with in-memory store)
- Winston structured logging with file rotation
- CLI (`openplatform start|install|remove|update|list`)
- Jest test suites for auth and plugins
- API and plugin development documentation
