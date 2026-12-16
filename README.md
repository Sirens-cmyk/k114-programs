# K114

Persian RTL public lookup for 37 Quranic programs with an Appwrite-backed manager portal.

## Stack
- Static HTML/CSS/JavaScript
- Appwrite Auth, Teams, TablesDB
- Vercel static deployment

## Access model
- Public visitors can read the programs table.
- New manager accounts sign up with email verification and submit an approval request.
- Only the team owner can review requests and send Appwrite team invitations.
- Managers receive the `admin` team role; the primary manager retains `owner`.
- Password recovery is handled by Appwrite email recovery.

## Configuration
Appwrite project, database, tables and team identifiers are configured in `index.html`. Never put an Appwrite API key or server secret in the browser bundle.

The `admin_requests` table must allow public create, owner-only read/update/delete. The `programs` table should allow public read and team-only writes.
