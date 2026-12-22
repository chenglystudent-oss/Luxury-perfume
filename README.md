# Luxury perfume
Note: the "#" in the folder name breaks Vite. Rename the folder (remove "#") before running locally.

1. Copy `.env.example` to `.env`; add your MongoDB Atlas URI, a JWT secret and your admin email.
2. `npm install && npm run dev` (API, port 5000).
3. In another terminal: `cd client && npm install && npm run dev`.

## Vercel
Push this folder's contents to GitHub, import it in Vercel, add the three variables, deploy.
In Atlas, allow Vercel to connect under Network Access.
Register with ADMIN_EMAIL right after deploying to claim the admin account.
