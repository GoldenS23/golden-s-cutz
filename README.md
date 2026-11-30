# Golden S Cutz Cloudflare starter

This is an independent Cloudflare Workers + D1 migration starter, not yet deployed. It includes basic registration/login, barber listing/profile/service editing, customer booking requests, and barber approval/rejection. It is intentionally separate from the AppDeploy app.

## Deploy
1. Create a Cloudflare D1 database named `golden-s-cutz-db` in Cloudflare dashboard.
2. Copy its database ID into `wrangler.toml`.
3. Run `npx wrangler d1 execute golden-s-cutz-db --file=schema.sql` to create tables.
4. Run `npm install`, `npm run build`, then `npx wrangler deploy`.

## Important limitations in this starter
- No data has been migrated from the AppDeploy database. AppDeploy media and records are not automatically exported.
- Password hashes are SHA-256 in this starter, for prototype use only; replace with a proper password hashing scheme (PBKDF2/scrypt/bcrypt) before production.
- Profile image uploads, OAuth, password reset, stronger session expiration, notifications, Google Calendar automation, conflict prevention/availability management, and hardened security are not implemented yet.
