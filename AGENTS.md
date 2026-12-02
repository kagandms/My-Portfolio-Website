# Agent Instructions — My Portfolio Website

## Environment & Dependencies
- Node.js 20 (`npm ci`, `package-lock.json`) + Python 3.12 (`python -m pip install -r requirements.txt`).
- Default / production branch: `главно`.

## Commands
| Task | Command |
|------|---------|
| Static site regression test | `npm test` |
| Syntax, security & JSON check | `npm run verify:syntax` |
| Full local CI check | `npm run verify` |
| Live site check | `npm run verify:live` |
| Full release verification | `npm run verify:release` |

## External References
| Need | File |
|------|------|
| Cloudflare Worker deploy guide | `CLOUDFLARE_DEPLOY.md` |
| Security policy | `SECURITY.md` |
| Growth & implementation docs | `docs/` |
| CI workflow | `.github/workflows/static-regression.yml` |

## Key Conventions & Invariants
- Static trilingual site (Turkish, English, Russian root `.html` files) served via Cloudflare Worker (`worker.js`, `wrangler.jsonc`) and Vercel (`vercel.json`).
- Keep security headers and CSP aligned across `vercel.json`, `worker.js`, and `patch_security.py`.
- Always run `npm run verify` before committing; CI enforces `npm run verify` on pushes and PRs.
- Keep localized page pairs (TR/EN/RU), `sitemap.xml`, `robots.txt`, and `CNAME` synchronized when adding or renaming routes.
- Do not commit secrets or unoptimized backup images.
