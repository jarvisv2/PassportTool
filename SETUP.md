# Passport tool: login setup (add these files to your repo, change nothing else)

1. Add `wrangler.jsonc` (repo root) and `worker/index.js` to the repo.
2. Delete `.github/workflows/deploy.yml` (it publishes a public copy on GitHub Pages) and turn off Pages in repo Settings > Pages.
3. Cloudflare > Workers & Pages > passporttool > Settings > Builds > Build configuration:
   Build command `npm run build`, Deploy command `npx wrangler deploy` (remove any --assets flag).
4. Same Settings page > "Runtime variables and secrets" (top card): add Secret `OWNER_EMAIL` and Secret `SESSION_SECRET`.
5. Google Cloud > Clients > Card Maker Pro: add https://passporttool.jv7.workers.dev to Authorised JavaScript origins.
