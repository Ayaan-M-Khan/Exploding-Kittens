# Exploding Kittens Browser Prototype

A fan-made browser card game experiment with an interactive tabletop, multiplayer rooms, and bot players.

[Source release v0.1.0](https://github.com/Ayaan-M-Khan/Exploding-Kittens/releases/tag/v0.1.0) · [Package metadata](package.json)

## Run locally

```sh
npm install
npm start
```

Use a current Node.js LTS release, then open `http://localhost:3000`. The Express server hosts the browser client and handles real-time play through Socket.IO.

Run `npm run build` to check the server file for syntax errors.

The served game is in [public/index.html](public/index.html). Express serves that page and the Socket.IO endpoint from [server.js](server.js).
