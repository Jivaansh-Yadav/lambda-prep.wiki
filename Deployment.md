# Deployment

Canonical production: **https://lambda.pages.dev**, a Cloudflare Pages project built from `main` of this repository.

## Two build shapes

The codebase produces two different Nitro outputs; pick the one that matches the host.

| Command | Nitro preset | Output | Host |
| --- | --- | --- | --- |
| `bun run build` | `cloudflare-module` | `.output/public` + `.output/server/index.mjs` | Workers with static assets, or any preview host |
| `bun run build:pages` | `cloudflare-pages` | `dist/` (`_worker.js/`, static assets, `_routes.json`, `_headers`, `_redirects`) | Cloudflare **Pages** project |

`build:pages` simply sets `LAMBDA_BUILD_TARGET=pages`, which `vite.config.ts` reads to pass `nitro: { preset: "cloudflare-pages" }` to the config wrapper. Everything else — plugins, aliases, SSR entry — is identical, so there is exactly one application, not two.

The Pages build also emits `dist/_worker.js/wrangler.json`:

```json
{
  "compatibility_date": "…",
  "pages_build_output_dir": "..",
  "name": "lambda",
  "compatibility_flags": ["nodejs_compat"]
}
```

`name` comes from `package.json` → `name: "lambda"`, so `npx wrangler pages deploy dist` picks the right project.

## Cloudflare Pages project settings

| Setting | Value |
| --- | --- |
| Production branch | `main` |
| Build command | `npm install && npm run build:pages` |
| Output directory | `dist` |
| Root directory | *(repository root)* |
| Environment variable | `NODE_VERSION = 22` |
| Build environment variable | `LAMBDA_BUILD_TARGET = pages` is *not needed* — the script sets it. Set it anyway if you switch the build command to a bare `vite build`. |
| Compatibility flag | `nodejs_compat` (required: SSR + Neon driver) |
| Environment variable (secret) | `DATABASE_URL` — Neon connection string, encrypted |

Notes that have bitten before:

- **Node 22, not the image default.** Vite 8 refuses to run on the older default image Node.
- **`nodejs_compat` is not optional.** Without it the worker fails at import time with a node-builtin error and Pages shows a 500 on every route with no useful log line.
- **Output directory is `dist`, not `.output`.** The Pages preset writes to `dist`; pointing the project at `.output` produces a “no `_worker.js`” error.
- **`public/_headers` and `public/_redirects` are copied into `dist` by Nitro**, then Pages applies them at the edge. Nitro also appends a fallback rule to `_headers` for unmatched routes.
- **Do not add Netlify's `!` force syntax to `_redirects`.** Cloudflare Pages does not understand a trailing `!`; it ends up parsed as part of the path or as a malformed status and the rule silently never matches. Plain `302` is correct here.
- **Bun is not available in the Pages build image.** Install with `npm`; `bun.lock` is for local development, and npm resolves the same versions from `package.json`.

## Environment variables

| Name | Where | Required | Purpose |
| --- | --- | --- | --- |
| `DATABASE_URL` | Pages env (secret) | for counters/admin | Neon Postgres |
| `SERVICE_ACCOUNT` | GitHub Actions secret | for the weekly run | Drive service-account JSON, written to `scripts/drive-crawl/service-account.json` |
| `NODE_VERSION` | Pages env | yes | `22` |

No other secret is read from `process.env`. Drive, GitHub and Cloudflare credentials are rows in the database, set through `/admin` — that is deliberate: rotating them must not require a redeploy.

**Never** put a credential in a `VITE_*` variable. Those are compiled into the client bundle.

## Deploy

Push to `main`. `.github/workflows/deploy-pages.yml` builds the Pages target and uploads `dist/` with Wrangler, so the deploy uses exactly the same command a developer runs locally and needs no build configuration in the dashboard. `lambda.pages.dev` is aliased to the newest successful deployment.

Two repository secrets drive it (Settings → Secrets and variables → Actions):

| Secret | Value |
| --- | --- |
| `CLOUDFLARE_API_TOKEN` | Token with **Account · Cloudflare Pages · Edit** |
| `CLOUDFLARE_ACCOUNT_ID` | The account that owns the `lambda` project |

The workflow creates the Pages project on first run if it doesn't exist, so a fresh clone can be deployed without touching the dashboard. R2/S3 tokens from the account's *Account API tokens* page cannot be used here — Pages rejects them.

Manual deploy, same output:

```bash
bun run build:pages
npx wrangler pages deploy dist --project-name lambda --branch main
```

`wrangler` needs `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` in the environment; never commit them.

## Rollback

1. Cloudflare dashboard → Pages → `lambda` → **Deployments**.
2. Pick the last known-good deployment, **Rollback to this deployment**. Alias flips immediately; no rebuild.
3. Fix forward on `main` afterwards — a rollback is a stopgap, not a state to live in.

Because datasets are committed by the pipeline, a bad dataset ships as a normal commit. To undo one: `git revert <chore commit>` and push; Pages rebuilds with the previous JSON. There is no need to re-run the crawl.

## Custom domain

If a custom domain replaces `lambda.pages.dev`:

1. Pages → Custom domains → add the domain, follow the DNS instructions.
2. Change `SITE_URL` in `src/lib/lambda.ts`.
3. `https://lambda.pages.dev` in `public/robots.txt` (the `Sitemap:` line).
4. Redeploy, then confirm `canonical`, `og:url` and every `<loc>` in `/sitemap.xml` use the new origin.

Keeping the origin in one exported constant is what makes this a three-line change; do not scatter literals back in.

## The old host

`https://project-3354c0eb.eazo.dev` (Vercel, project `prj_MuurzSuGrQ9otvBWWoBwaFxmjSXF`) was the previous production. Once `lambda.pages.dev` is the canonical origin it should be retired or redirected; leaving two live origins with one canonical tag is how duplicate content and stale links accumulate.

To deploy this codebase to a non-Cloudflare host, override the preset instead of forking the config:

```ts
nitro: { preset: "vercel" } // or "node-server", "netlify", …
```

## Verifying a deploy

```bash
curl -sI https://lambda.pages.dev/            | head -3   # 200, content-security-policy present
curl -s  https://lambda.pages.dev/ | grep -o '<link rel="canonical"[^>]*>'
curl -sI https://lambda.pages.dev/drive       | grep -i location,http
curl -sI https://lambda.pages.dev/github      | grep -i location,http
curl -s  https://lambda.pages.dev/sitemap.xml | head -5
```

Then open `/doxxmarks?class=icse-10&subject=Biology&chapter=0&note=0` and confirm the revision-note PDF loads from `storage.googleapis.com` — that single check exercises the dataset, the signed links and the CSP `frame-src` rule at once.
