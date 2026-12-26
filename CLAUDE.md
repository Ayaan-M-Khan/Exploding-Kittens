# Exploding Kittens Browser Prototype

A fan-made browser card game with multiplayer rooms and bots, served by Express and Socket.IO.

## Commands

Run from the root unless noted. These worked when this file was written, except where it says "not run" or "fails".

| What | Command | Notes |
|---|---|---|
| Install | `bun install --frozen-lockfile` | The README's `npm install` fails with ERESOLVE |
| Run | `npm start` | `http://localhost:3000`, or set `PORT` |
| Syntax check | `npm run build` | Only checks `server.js`. `lint` does the same |

## Where things are

| Path | What it is |
|---|---|
| `public/index.html` | The game people play: page, styles and script in one file of about 3,400 lines |
| `server.js` | Rooms, rules, bots and Socket.IO events |
| `src/` | A React version that is not served. Changing it does not change the game |

## Rules

- A rule change usually needs both `server.js` and `public/index.html`.
- There are no automated tests. Try a change with two browser sessions in one room.
- This is a fan project. Keep the README's wording about that, and don't add official art, logos or audio.
- `.env.example` lists `GEMINI_API_KEY`, but no code reads it. The game runs without any keys.
- The version is in `package.json`, and the README links to that release. Change both together, and only for a release.
