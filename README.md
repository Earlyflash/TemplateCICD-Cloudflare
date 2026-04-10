# TemplateCICD-Cloudflare

A minimal static site template: one HTML **Hello World** page, ready for [Cloudflare Pages](https://developers.cloudflare.com/pages/). CI/CD is intended to run in the Cloudflare dashboard when you connect a Git repository. [Wrangler](https://developers.cloudflare.com/workers/wrangler/) is included so you can preview locally and deploy manually when needed.

## Prerequisites

- [Node.js](https://nodejs.org/) 18 or newer
- npm (bundled with Node)

## Local development

```bash
npm install
npm run dev
```

This runs `wrangler pages dev` against the `public` folder, which matches how Cloudflare Pages serves the site.

- **`npm run check`** — Verifies that `public/index.html` exists (useful as a lightweight CI step or pre-deploy guard).

## Cloudflare Pages (Git)

Create a Pages project in the [Cloudflare dashboard](https://dash.cloudflare.com/) and connect this repository.

Suggested settings for this template:

| Setting | Value |
|--------|--------|
| Build command | *(empty)* — or `npm run check` if you want a no-op gate |
| Build output directory | `public` |

Root directory can stay the repository root. Cloudflare will build and deploy on push according to your branch and preview rules.

The [`wrangler.toml`](wrangler.toml) file keeps the project name and `pages_build_output_dir` in sync with Wrangler; align the **project name** in the dashboard with `name` in that file if you want them to match exactly.

## Manual deploy (Wrangler)

For ad-hoc deploys from your machine:

```bash
npx wrangler login
npm run deploy
```

`npm run deploy` runs `wrangler pages deploy public`. Ensure the Cloudflare Pages project exists (or let Wrangler create/link it as prompted).

## Project layout

```
public/
  index.html    # Site entry (Hello World)
package.json    # Node scripts and Wrangler dev dependency
wrangler.toml   # Cloudflare / Pages + Wrangler configuration
```

## License

Use and modify as you like for your own projects.
