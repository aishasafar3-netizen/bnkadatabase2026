# Yarani Quran Platform

## Structure
- `index.html` — Frontend application
- `functions/api/sync.js` — Cloudflare Pages Function API
- `migrations/0001_init_yarani.sql` — Cloudflare D1 database schema
- `.github/workflows/deploy.yml` — GitHub Actions deployment workflow
- `docs/yarani_users_credentials.csv` — Reference credentials (keep private in production)

## Cloudflare Pages & D1 Setup
1. Push this repository to GitHub (`main` branch).
2. In Cloudflare Dashboard, create a **Pages** project connected to the GitHub repository.
3. Create/verify your **D1 Database** and bind it in **Pages -> Settings -> Bindings** (e.g., `DB`).
4. Add required GitHub Secrets (`CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`) if using GitHub Actions.
