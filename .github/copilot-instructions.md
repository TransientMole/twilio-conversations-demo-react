## Copilot / AI Agent Instructions — twilio-conversations-demo-react

Purpose: provide concise, actionable context so an AI coding agent can be immediately productive in this repository.

- Project type: React (Create React App / react-scripts) + TypeScript. UI uses Twilio Paste components. State is managed with Redux + redux-thunk.
- Primary SDK: @twilio/conversations (see `package.json` for version). Push notifications optionally integrate with Firebase.

Quick start (what humans normally run):
- Install deps: `yarn`
- Build: `yarn build` (also downloads/makes ready Twilio SDK assets)
- Run locally: `yarn start`
- Docker: `docker compose up --build`
- Tests: `yarn test` (unit), E2E tests live under `AutomationTests` (see `AutomationTests/wdio.conf.js` and scripts `AutomationTests/package.json`).

Key files and what they show (use these as primary references):
- `src/index.tsx` — app bootstrap: React, Redux `Provider`, Paste `Theme.Provider` and root `App` component.
- `src/components/App.tsx` — top-level authentication flow: reads `username`/`password` from `localStorage`, calls `getToken()` and dispatches `login(token)`.
- `src/api.ts` — Twilio integration utilities: token fetching (`getToken`), Conversation CRUD helpers (e.g., `addConversation`, `addChatParticipant`), message status helpers. Reference this for any SDK usage pattern.
- `src/store` — Redux wiring and exported actionCreators. Follow existing action-creators / reducers when adding state changes.
- `public/firebase-config.example` — example for FCM push; the code expects a `firebase-config.js` in `public` if push notifications are used.
- `AutomationTests/` — WebdriverIO functional tests. If changing UI flows, update or add tests here.

Important patterns and conventions (do not invent alternatives unless repository requires):
- Authentication flow: UI expects `localStorage.username` + `localStorage.password`. The `App` component auto-logins using `getToken(username,password)` (see `src/components/App.tsx`). When adding new auth code, keep this pattern.
- Token retrieval: `getToken` reads `process.env.REACT_APP_ACCESS_TOKEN_SERVICE_URL` and expects a GET with `identity` and `password` query params; non-200/401 responses are handled as errors. See `src/api.ts` for error behavior.
- Notifications: `helpers.successNotification` and `helpers.unexpectedErrorNotification` are used across `src/api.ts` and other modules — reuse these for consistent UI messages.
- Message status: message delivery/read aggregation logic lives in `src/api.ts` (functions `getMessageStatus`, `getFinalMessageStatus`) — changes to message UI should keep consistency with these helpers.
- UI components: located under `src/components/*`. Keep presentational vs container boundaries as-is (e.g., `ConversationsContainer` vs `ConversationsList`).

Environment and integration notes (explicit):
- REACT_APP_ACCESS_TOKEN_SERVICE_URL — required for login. Format: `$REACT_APP_ACCESS_TOKEN_SERVICE_URL?identity=<username>&password=<password>`. The README documents creating a Twilio Functions token service.
- Optional: PUSH_CREDENTIAL_SID + Firebase config for push notifications. Replace `public/firebase-config.example` with `firebase-config.js` for local testing.
- Twilio Conversations SDK is used directly in `src/api.ts` (Client, Conversation, Message, Participant). Use the SDK methods there as primary examples when interacting with backend Conversations features.

Build / tests / CI notes for code changes:
- Local dev: `yarn start` (CRA dev server). Keep hot-reload-friendly edits (avoid heavy sync tasks in module top-level code).
- Linting: `yarn lint` (ESLint configured over `src`), `yarn lint:fix` to auto-fix.
- End-to-end tests: `AutomationTests` requires `npm install` inside that folder then `npm run wdio` (or `yarn test:wdio` from project root).
- CircleCI config helper: `scripts/generateCircleConfig` uses `tools/circle-config-generator`.

When editing code, prefer small, focused changes and include:
- One-line summary of intent in the commit message (conventional commits are supported via commitlint). Keep changes small so `AutomationTests` can be adapted easily.
- Update or add an `AutomationTests` spec when changing major flows (login, conversation creation, messaging).

Examples to copy/paste (small snippets referencing real code):
- Use token helper:
  const token = await getToken(username, password); // from src/api.ts — returns JWT string
- Dispatch login:
  import { actionCreators } from "src/store"; // root export
  dispatch(actionCreators.login(token));

If unsure where to change: search for the pattern you want to modify (e.g. `getToken(`, `login(`, `createConversation`) — these point to the canonical helpers in `src/api.ts` and redux action-creators.

Questions for maintainers (ask these when the repo owner is available):
- Preferred policy for storing demo credentials vs clearing them from localStorage in CI/E2E? (current behavior: app resets on 401)
- Any additional environment files expected in CI beyond `REACT_APP_ACCESS_TOKEN_SERVICE_URL` and optional push creds?

End — ask me to iterate if you want this expanded into a contributor-facing README section or to include codeowners/labels to prioritize tasks.
