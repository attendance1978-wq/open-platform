# Open Platform

A modular, extensible server platform with a plugin marketplace, AI integration, and JWT authentication — built on Node.js and Express.

## Features

- **Plugin System** — Load, sandbox, and manage plugins dynamically at runtime
- **Plugin Marketplace** — Browse, install, and auto-update plugins from a registry
- **AI Integration** — Chat, completions, and streaming via Anthropic Claude
- **JWT Authentication** — Register, login, refresh tokens, and role-based access control
- **User Management** — Full CRUD with pagination, roles, and login lockout protection
- **Plugin Sandbox** — Isolate plugin execution with `vm` module and permission system
- **Structured Logging** — Winston-based logging with file rotation
- **CLI** — Manage the server from the command line

---

## Quick Start

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment

```bash
cp .env .env.local
# Edit .env.local with your settings
```

At minimum, set:
- `DATABASE_URI` — your MongoDB connection string
- `JWT_SECRET` — a long random secret
- `ANTHROPIC_API_KEY` — your Anthropic API key (for AI features)

### 3. Start the server

```bash
# Development (with auto-reload)
npm run dev

# Production
npm start

# CLI
node bin/openplatform.js start --port 3000
```

---

## CLI Usage

```bash
# Start server
openplatform start --port 3000

# Install a plugin
openplatform install weather

# Remove a plugin
openplatform remove weather

# Update all plugins
openplatform update

# List installed plugins
openplatform list
```

---

## API Overview

| Route | Description |
|-------|-------------|
| `GET /health` | Health check |
| `POST /api/auth/register` | Register new user |
| `POST /api/auth/login` | Login |
| `GET /api/auth/me` | Get own profile |
| `GET /api/users` | List users (admin) |
| `POST /api/ai/chat` | AI chat |
| `POST /api/ai/stream` | Streaming AI chat |
| `GET /api/marketplace/plugins` | Browse plugins |
| `GET /api/plugins/weather/current` | Weather (plugin) |
| `GET /api/plugins/chat/rooms` | Chat rooms (plugin) |

See [`docs/api.md`](docs/api.md) for full documentation.

---

## Project Structure

```
open-platform/
├── bin/            CLI entry point
├── src/
│   ├── config/     App config and database connection
│   ├── core/       Plugin loader, sandbox, updater, permissions
│   ├── modules/    Auth, Users, AI, Marketplace modules
│   ├── plugins/    Bundled plugins (weather, chat)
│   ├── marketplace/ Plugin registry JSON
│   ├── middleware/ Global auth and error handlers
│   └── utils/      Version checker, file downloader, validator
├── scripts/        Install/remove/update plugin scripts
├── tests/          Jest test suites
└── docs/           API and plugin development docs
```

---

## Plugin Development

Create a new plugin in `src/plugins/my-plugin/`:

**`plugin.json`**
```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "description": "My awesome plugin",
  "permissions": []
}
```

**`index.js`**
```js
module.exports = {
  async init() { console.log('Plugin started'); },
  handleRequest(req, res) {
    if (req.method === 'GET' && req.pluginPath === '/hello') {
      return res.json({ hello: 'world' });
    }
    res.status(404).json({ error: 'Not found' });
  },
};
```

Plugins are auto-loaded on server start. See [`docs/plugin-development.md`](docs/plugin-development.md) for the full guide.

---

## Testing

```bash
# Run all tests
npm test

# With coverage
npm run test:coverage
```

---

## Environment Variables

See [`.env`](.env) for all available options with descriptions.

---

## Requirements

- Node.js >= 18
- MongoDB >= 6
- (Optional) Redis for token blacklisting

---

## License

MIT
