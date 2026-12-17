# minho — Haikus for Codespaces

A small Node.js sample app that serves a page of haikus with Express and EJS.
It started from the [Azure Node.js hello-world sample](https://github.com/Azure-Samples/nodejs-docs-hello-world)
and the GitHub Codespaces quickstart template, and is kept as a lightweight
reference / sandbox repository. No release is published for this repo.

## Run locally

```bash
npm install
npm start
```

Then open http://localhost:3000 — the home page renders the haikus in
`haikus.json` through `views/index.ejs`.

For development with auto-reload:

```bash
npm run dev
```

## Structure

- `index.js` — Express server (static files from `public/`, EJS views)
- `haikus.json` — haiku data shown on the home page
- `views/` — EJS templates
- `public/` — static assets
- `web.config` / `process.json` — Azure App Service / process-manager config from the original sample

## License

MIT — see [LICENSE](LICENSE).
