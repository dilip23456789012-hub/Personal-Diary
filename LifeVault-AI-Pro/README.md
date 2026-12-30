# LifeVault AI Pro

A polished personal knowledge workspace with notes, collections, search, pinning, and a responsive dashboard.

## Run locally
1. Install Node.js 18+.
2. Open a terminal in `backend`.
3. Run `npm install`.
4. Copy `.env.example` to `.env` and optionally add `MONGODB_URI`.
5. Run `npm run dev`.
6. Open http://localhost:5000.

Without MongoDB configured, the app uses temporary in-memory storage (data resets when the server restarts).

## Stack
HTML, CSS, JavaScript, Node.js, Express, MongoDB/Mongoose.

## API
GET `/api/notes?q=...`, POST `/api/notes`, PATCH `/api/notes/:id/pin`, DELETE `/api/notes/:id`, GET `/api/health`.

## Next milestones
Authentication, AI summaries, attachments, tests, and deployment. Commit meaningful completed work; do not manufacture commits.
