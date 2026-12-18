# PTCG-sim Classic

**PTCG-sim Classic** is the original open-source, vanilla-JavaScript Pokémon Trading Card Game tabletop simulator (v1) built with Node.js, Express, Socket.IO, and SQLite — with **zero build step**.

It supports solo testing, online two-player rooms, spectators, deck importing, built-in deck building, and shareable game-state URLs.

## Quick Start

Requires **Node.js 18+**.

```bash
git clone https://github.com/xxmichaellong/ptcg-sim-classic.git
cd ptcg-sim-classic
npm install
npm start
```

Open **http://localhost:4000** in your browser.

- The SQLite database (`server/database/db.sqlite`) is created automatically on startup.
- For auto-reloading during development, run `npm run dev`.
- Run deck-builder unit tests with `npm test`.
- Run ESLint with `npm run lint`.

## Architecture

- **`server/server.js`** — Single-file Express + EJS + Socket.IO server that relays room events, serves the static client, and stores exported game-state snapshots in SQLite.
- **`client/`** — Static vanilla ES modules (`client/src/front-end.js`), `index.ejs`, two playmat iframes (`self-containers.html`, `opp-containers.html`), CSS, and static assets.

## Configuration

All environment variables are optional (see [`.env.example`](.env.example)):

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | `4000` | HTTP / Socket.IO server port |
| `CORS_ORIGIN` | *(same-origin)* | Optional comma-separated allowed Socket.IO origins |
| `DB_PATH` | `server/database/db.sqlite` | SQLite database path for `/import?key=...` links |
| `ADMIN_PASSWORD` | *(disabled)* | Sets Basic Auth password (`admin`) to enable `@socket.io/admin-ui` |
| `CF_ANALYTICS_TOKEN` | *(disabled)* | Optional Cloudflare Web Analytics beacon token |
| `BETA_BANNER_URL` | `https://beta.ptcgsim.online` | Top CTA banner URL (set to `off` to hide on self-hosted instances) |

## Credits & Acknowledgments

- Created by **Xiao Xiao Long (`xxmichaellong`)** with contributions from **Cealgair**, **Tish**, **arielle**, **Sidney Carr**, and **Joe Myerscough** (logo and card back art).
- Card artwork and deck/search data use community APIs and CDNs including Limitless TCG, TCGdex, and Pokémon TCG API.

## Disclaimer

PTCG-sim Classic is an unofficial, non-commercial fan project and is not affiliated with, endorsed, or sponsored by The Pokémon Company, Nintendo, Creatures Inc., or GAME FREAK Inc. All Pokémon trademarks, names, and card artwork belong to their respective owners.

## License

MIT — see [LICENSE](LICENSE).
