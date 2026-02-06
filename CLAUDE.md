# CLAUDE.md

## Project Overview

**Haikus for Codespaces** — A minimal Node.js web application that displays haikus with associated images. Originally created as a GitHub Codespaces demo, based on the [Azure node sample](https://github.com/Azure-Samples/nodejs-docs-hello-world).

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Express.js v4.18.1
- **Templating:** EJS v3.1.8
- **Dev tooling:** Nodemon v2.0.19

## Project Structure

```
index.js            # Express app entry point (single GET / route)
haikus.json         # Data file: array of {text, image} objects
process.json        # PM2 process manager config
web.config          # IIS/Azure App Service deployment config
views/
  index.ejs         # Main HTML template (loops through haikus)
public/
  css/main.css      # Dark-theme styling, flexbox layout, responsive
  images/           # Haiku-associated images (octocat variants)
```

## Commands

```bash
npm start       # Run the app (node index.js), serves on PORT env var or 3000
npm run dev     # Run with nodemon for auto-restart on file changes
npm install     # Install dependencies
```

## Architecture

- Single-route MVC app: `GET /` renders `views/index.ejs` with data from `haikus.json`
- Static files served from `/public`
- EJS template iterates over haikus array, rendering image + text for each
- No database — data is a flat JSON file

## Key Conventions

- No build step required — runs directly with Node.js
- No test framework or linting tools are configured
- No CI/CD pipelines
- CSS uses a dark theme (`#2a2b2f` background) with flexbox centering and a 600px responsive breakpoint

## Deployment

- **Azure/IIS:** Configured via `web.config` (iisnode handler)
- **PM2:** Configured via `process.json` (single instance, file watching enabled)
- Port is read from `process.env.PORT`, defaulting to `3000`
