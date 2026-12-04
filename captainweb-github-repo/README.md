# CaptainWeb Genesis (Daily Hacker)
Cloudflare Worker + D1 publication site with admin CMS.

## Deploy from GitHub (Cloudflare Workers Builds)
1. Cloudflare dashboard > Storage & Databases > D1 > Create database `cgw`. Open its Console and run the contents of `schema.sql`.
2. Copy the database ID into `wrangler.toml` (`database_id`), and set `SITE`, `TAWK_PROPERTY`, `TAWK_WIDGET`. Commit.
3. Workers & Pages > Create > Import a repository > pick this repo. Leave build command empty; deploy command `npx wrangler deploy`.
4. Worker > Settings > Variables and Secrets: add encrypted `ADMIN_PASSWORD` and `SESSION_SECRET`.
5. Visit `/admin`.

Optional images: create an R2 bucket and uncomment the `r2_buckets` block in `wrangler.toml`.
Do not commit passwords or secrets to this repo.
