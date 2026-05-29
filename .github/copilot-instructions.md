## Purpose

This file gives concise, repo-specific guidance for AI coding agents (Copilot-style) so they can be immediately productive when editing or extending this project.

## Quick facts

- Language: Node.js (ESM modules, `"type": "module"` in `package.json`).
- Start scripts: `npm run dev` (nodemon) and `npm start` (node). Linting: `npm run lint`.
- Main entry: `src/server.js` (loads `src/app.js`).

## High-level architecture

- `src/app.js` wires global middleware (helmet, cors, body parsers), health check (`GET /health`), Swagger (`/api-docs`) and route registration:
  - `app.use('/api/', src/routes/tutorialRoutes.js)` — AI / quiz endpoints
  - `app.use('/api/users', src/routes/userRoutes.js)` — user preferences
- Controllers live in `src/controllers/*` (e.g. `geminiQuizController.js`, `userController.js`).
- Business logic / 3rd-party integration live in `src/services/*` (e.g. `geminiService.js`, `tutorialService.js`).
- Utilities and AI helpers: `src/utils/gemini/*` (prompt builder + sanitizer), `src/utils/cache.js` for NodeCache caching.

## Important conventions & patterns (project-specific)

- ESM only — use `import`/`export` and preserve existing file structure.
- Auth middleware (`src/middleware/auth.js`) will inject a dummy user `{ id: 'TEST_USER_ID' }` when no valid `Authorization: Bearer ...` header is present. This is intentional to simplify local development and tests. Do not remove unless you update callers/tests.
- Gemini integration:
  - Client initialized in `src/config/geminiConfig.js`; it throws if `GEMINI_API_KEY` is missing. Always check `.env` when working with AI endpoints.
  - Prompt construction: `src/utils/gemini/quizPromptBuilder.js` enforces a strict output contract: the model MUST return a JSON array only (no markdown or extra text). The prompt explicitly documents the expected question schema (questions array, options A..E, `isCorrect`, `feedback`). Follow and preserve this contract when changing prompts or parsers.
  - Sanitization/parsing: `src/utils/gemini/quizSanitizer.js` removes code fences and uses a safe parser returning a structured fallback when parsing fails. When changing the sanitizer, preserve its behavior of returning an array-shaped fallback.
- Tutorial content source: `src/services/tutorialService.js` first attempts an external API (if `EXTERNAL_API_BASE` is set), then falls back to `src/data/tutorials.json` local copy. Keep fallback behavior intact when modifying fetch logic.
- Caching: `src/utils/cache.js` uses `node-cache` with a 24h TTL. Controllers (e.g. `generateQuiz`) cache per `quiz_{userId}_{tutorialId}` keys — preserve key format when interoperating.
- Error handling: controllers should `next(err)` for unexpected errors; global handler in `src/middlewares/errorHandler.js` formats the JSON error response and conditionally includes stack traces in development.

## Integration & env vars

- GEMINI_API_KEY — required for Gemini client (`src/config/geminiConfig.js`). Missing key throws on import.
- EXTERNAL_API_BASE — optional base URL used by `src/services/tutorialService.js` to fetch remote tutorials.
- JWT_SECRET — used by `src/middleware/auth.js` when verifying tokens; absent tokens fall back to the dummy user.

## Common tasks / examples (concrete)

- Call AI endpoint (local dev):
  - POST /api/quiz/generate (body: `{ "tutorialId": 1001 }`) — protected by `auth` but will accept the dummy user.
  - Successful response shape (see `src/controllers/geminiQuizController.js`): `{ success: true, message, tutorial: { id, title }, meta: { totalQuestions,... }, quiz: [...] }`.
- When adding or changing prompts, update `src/utils/gemini/quizPromptBuilder.js` and ensure the sanitizer (`quizSanitizer.js`) can still extract valid JSON.
- To debug parsing failures: inspect logs printed by `safeJSONParse` (it logs raw AI output) and the prompt in `buildQuizPrompt`.

## Files to inspect when changing behavior

- Routing & wiring: `src/app.js`, `src/routes/*.js`
- Controllers: `src/controllers/*.js` (business response shape and error flow)
- AI client: `src/config/geminiConfig.js`
- Prompt & parsing: `src/utils/gemini/quizPromptBuilder.js`, `src/utils/gemini/quizSanitizer.js`
- Services: `src/services/*.js` (external API usage, caching, orchestration)
- Dev helpers: `src/middleware/auth.js` (dummy user behavior), `src/utils/cache.js` (cache keys/TTL)

## Linting / formatting

- Project uses ESLint (see `package.json` scripts). Run `npm run lint` before committing changes.

## Notes for AI agents

- Be conservative with changes to the AI prompt and parsers — they encode a fragile contract (JSON-only). When you update the prompt, also update `quizSanitizer.js` and add a short unit test or manual check to ensure parsing succeeds.
- Preserve the dummy auth fallback unless you intentionally change local dev workflow; many endpoints rely on `req.user.id` being present.
- Use the exact cache key pattern (`quiz_{userId}_{tutorialId}`) when interacting with stored quizzes.

---

If anything here is unclear or you'd like more examples (tests, sample requests/responses), tell me which section to expand and I'll iterate.
