# Multiplayer Globe

> A Cloudflare Worker that shows website visitor locations in real time on an interactive 3D globe.

![Multiplayer Globe Template Preview](https://imagedelivery.net/wSMYJvS3Xw-n339CbDyDIA/43100bd9-8e11-4c20-cc00-3bec86253f00/public)

## Overview

Multiplayer Globe is a Cloudflare Workers template that renders every active visitor as a dot on a spinning 3D globe. Each visitor opens a WebSocket connection to a single Durable Object that tracks live presence; when someone joins or leaves, the change is broadcast to everyone else and reflected on the globe instantly. Visitor positions come from the geographic location Cloudflare attaches to the incoming request, so no manual location input or persistent storage is required.

## Features

- Real-time presence: visitors appear and disappear on the globe as WebSocket connections open and close.
- Geolocation from the edge: latitude/longitude are read from Cloudflare's request properties (`request.cf`) — no IP database or storage needed.
- Single shared Durable Object (`Globe`) synchronizes all connections and broadcasts add/remove marker events.
- Animated 3D globe rendered client-side with [cobe](https://github.com/shuding/cobe).
- Live connected-visitor counter in the UI.
- State is ephemeral by design: the Durable Object holds presence only in memory for the lifetime of its connections.

## Tech stack

- **Language:** TypeScript
- **Runtime:** Cloudflare Workers with Durable Objects
- **Realtime:** [PartyServer](https://github.com/cloudflare/partyserver) (`partyserver` on the server, `partysocket` on the client) over WebSockets
- **Client UI:** React 18 + ReactDOM, [cobe](https://github.com/shuding/cobe) for the globe
- **Bundler:** esbuild (client) — invoked by the Wrangler build step
- **Tooling:** Wrangler, `tsc`

## Architecture

- `src/server/index.ts` — the Worker entry point. Exports the `Globe` Durable Object (extends PartyServer's `Server`) and a `fetch` handler that routes PartyKit requests via `routePartykitRequest`. On connect it reads the visitor's location from `ctx.request.cf`, stores it on the connection state, sends the full current state to the new connection, and broadcasts the new marker to everyone else. On close/error it broadcasts a remove-marker message.
- `src/client/index.tsx` — the React app. Connects to the `globe` party with `usePartySocket`, maintains a map of marker positions, and feeds them to `cobe`'s `onRender` callback each animation frame.
- `src/shared.ts` — shared TypeScript types (`Position`, `OutgoingMessage`) used by both client and server.
- `public/` — static assets (`index.html`, `normalize.css`); the esbuild-bundled client is emitted to `public/dist`.
- `wrangler.json` — Worker config: `main`, the `Globe` Durable Object binding and migration, the static assets directory, and the esbuild `build.command`.

## Getting started

### Prerequisites

- [Node.js](https://nodejs.org/) (with npm)
- A [Cloudflare account](https://dash.cloudflare.com/) for deployment
- Wrangler is installed as a dev dependency; no global install required

### Installation

```bash
npm install
```

### Configuration

No `.env` file or secrets are required. Runtime configuration lives in `wrangler.json`:

| Setting | Purpose |
| --- | --- |
| `name` | Worker name used on deploy. |
| `main` | Worker entry point (`src/server/index.ts`). |
| `durable_objects.bindings` | Binds the `Globe` Durable Object class. |
| `migrations` | Declares the `Globe` class (tag `v1`). |
| `assets.directory` | Static assets served from `public`. |
| `build.command` | esbuild command that bundles the client into `public/dist`. |

Visitor coordinates are derived at runtime from Cloudflare's `request.cf.latitude` / `request.cf.longitude` request properties — no configuration needed.

### Running

Start a local development server with Wrangler:

```bash
npm run dev
```

Generate Worker type definitions:

```bash
npm run types
```

## Usage

The Worker serves the static client and accepts WebSocket connections at the PartyKit route for the `globe` party (room `default`). The client opens that connection on load; markers are managed via two message types defined in `src/shared.ts`:

- `add-marker` — `{ type, position: { lat, lng, id } }`
- `remove-marker` — `{ type, id }`

Open the deployed (or local dev) URL in multiple browsers/locations to see additional markers appear on the globe in real time.

## Testing

No automated test suite is included. Use the `check` script to type-check both client and server and validate the Worker build:

```bash
npm run check
```

## Deployment

Deploy to your Cloudflare account with Wrangler:

```bash
npm run deploy
```

The `build.command` in `wrangler.json` bundles the client with esbuild before upload.

## Project structure

```
.
├── public/              # Static assets (index.html, normalize.css); client bundle output → public/dist
├── src/
│   ├── client/          # React client (index.tsx, styles.css, tsconfig)
│   ├── server/          # Worker + Globe Durable Object (index.ts, tsconfig, worker types)
│   └── shared.ts        # Shared message/position types
├── wrangler.json        # Worker, Durable Object, assets, and build config
├── tsconfig.json
└── package.json
```

## Status

Working template / example. The real-time globe, WebSocket presence, and Cloudflare-based geolocation are all implemented and functional. Presence state is intentionally in-memory only (not persisted) — for example, an all-time visitor count would require the Durable Object Storage API, which this template does not use.

## License

No license specified.
