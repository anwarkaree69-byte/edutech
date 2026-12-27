# EduTech Portal — deployment package

## Files
- `index.html` — portal UI, local persistence, cloud sync, and the sidebar announcement editor/card.
- `api/state.js` — Vercel serverless API for reading/writing the portal state.
- `schema.sql` — database table definition (the API also creates the table automatically).
- `package.json` — dependency declaration.
- `vercel.json` — SPA fallback rewrite. Vercel API functions take precedence over this rewrite.

## Deploy
1. Upload the contents of this folder to a Git repository and import it into Vercel.
2. In Vercel, create/connect a Postgres-compatible Vercel Storage database and connect it to this project.
3. Confirm the `POSTGRES_URL` environment variable is available to the deployment (Vercel Storage normally adds it when connected).
4. Deploy. Open the site and sign in as the admin, then open **จัดการ → จัดการบริบท/โลโก้** to edit the announcement card.
5. Test saving an announcement, then reload the page. The card should remain visible and the School Context panel should show Cloud Connected.

## Important security note
This is an existing client-side PIN/RBAC portal. Its PIN checks and user roles run in the browser and are not secure authentication. The API includes a same-origin/CSRF check, but that does not protect the database from a determined direct caller. Do not store confidential student data, real passwords, or sensitive records in this version. For a public production deployment, add server-side authentication and authorization before exposing write access.

## Media note
Small uploaded files are stored as data URLs in the portal state. The API rejects state payloads above 3.5 MB. For larger media, upload it to a proper object-storage service and paste its HTTPS URL into the announcement fields.
