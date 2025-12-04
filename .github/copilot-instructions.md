Project: BookLover App (backend)

This file contains concise, actionable guidelines for AI coding agents working on the BookLover backend. The app is a Node/Express + MongoDB backend with a (currently empty) mobile folder in the repo root.

High level architecture
- Backend: Node 18+/ES modules ("type": "module" in `backend/package.json`). Entry point: `backend/src/index.js`.
- DB: MongoDB via Mongoose. Connection helper: `backend/src/lib/db.js`. The `MONGO_URI` is loaded from `backend/.env` via `dotenv`.
- Models: Mongoose models live under `backend/src/models/` (example: `User` at `backend/src/models/User.js`). Use default exports.
- Routes: Express routers live under `backend/src/routes/` and are mounted in `index.js`. Example: `app.use('/api/auth', authRoutes)`.
- Mobile: `mobile/` (currently empty); it calls backend APIs over HTTP.

Key project conventions and patterns
- Use ES modules (import/export) everywhere — don’t mix with CommonJS `require()`.
- Files often export a default (models & routers); follow the existing pattern.
- Routes use `express.Router()` and are mounted in the main `index.js` using a path prefix (e.g., `/api/auth`).
- DB connection uses `connectDb()` in `backend/src/lib/db.js` and reads `process.env.MONGO_URI` from `backend/.env`.
- Models use Mongoose schema and validations (see `User.js` for required fields and a default `profileImage` string).
- Passwords and authentication: deps are present — `bcryptjs` for hashing, `jsonwebtoken` for token creation. Implementations are not complete yet (see `authRoutes.js`).
- Cloudinary is included in dependencies; image upload logic (not present in code) should store the public URL in the `profileImage` field.

Startup and developer workflows
- Install & run (from repo root):
  - Open a terminal and change into the backend folder:
    ```powershell
    cd backend
    npm ci # or npm install
    npm run dev
    ```
  - `npm run dev` starts `nodemon src/index.js` per `package.json`.
  - Defaults: port 3000 (process.env.PORT), default DB URI from `backend/.env`.
- Debugging:
  - Use VS Code breakpoints or run `node --inspect --inspect-brk src/index.js` for Node debugging in dev shell.
  - For quick API testing, use Postman, cURL, or similar (endpoints mount under `/api/...`, currently `/api/auth`).

API surface (current / discoverable)
- `POST /api/auth/register` — endpoint exists but is a stub; it expects body with `email, username, password` (see `authRoutes.js`).
- `POST /api/auth/login` — endpoint exists but returns `login` stub string.

Security & environment
- Secrets: `backend/.env` contains `MONGO_URI` and must not be committed (avoid adding `.env` to git). If you add or change env variables, update README or developer docs if present.
- Avoid re-checking or leaking secrets into source or logs.

Code guidance for AI agent actions
- Keep changes small and local: update `backend` files, follow naming/exports conventions.
- When adding new endpoints, update `backend/src/routes` and mount them in `index.js` under the `/api/*` prefix.
- Use Mongoose models from `backend/src/models/` for DB access; default exports are used.
- Use `bcryptjs` for password hashing: `const hash = await bcrypt.hash(password, 10)`; `const isValid = await bcrypt.compare(password, user.password)`.
- Use `jsonwebtoken` for tokens and store their creation/verification consistently. Follow established patterns if added elsewhere; only add tokens if you also update route responses to include them.
- Cloudinary: add helper utilities and store uploaded image URL in `User.profileImage` (string).

Formatting and PR suggestions
- Preserve ES module style and file conventions; add new scripts to `package.json` only when needed.
- Add clear comments for TODOs (e.g., `// TODO: implement register logic`), since the project uses comments sparingly.
- Avoid refactors that change project structure or style unless the entire repo is updated consistently.

Examples (pattern to follow)
- Registration route (high level): read json body => validate `email/username/password` => hash password => create Mongoose User => return sanitized response and optional JWT.
- Database connect: `import { connectDb } from './lib/db.js'; connectDb();` (done from `index.js` already).

If you need more context
- Look in: `backend/src/index.js`, `backend/src/lib/db.js`, `backend/src/models/User.js`, `backend/src/routes/authRoutes.js`, and `backend/package.json`.
- Check `backend/.env` for environment variables (do not commit). Use `process.env.*` to reference them.

If something is unclear, please ask for the intended behavior or desired API contract (e.g., token fields, profile image flow) before implementing full logic.

End of instructions.
