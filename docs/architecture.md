# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

- Presentation tier decision: Add React route components for Activities, Teams, Leaderboard, and Workout Suggestions. Use `src/api/client.ts` to construct API URLs and perform fetches, and render accessible loading, empty, success, and error states. Keep API response rendering in components and HTTP details in the shared client.
- Logic tier decision: Implement Express route handlers under `/api/*` and keep data lookup, validation, calculations, and aggregation in explicit service functions. Return descriptive 400 or 404 responses for invalid requests and unknown records rather than allowing Mongoose cast or missing-record errors to become 500 responses.
- Data tier decision: Enforce required fields and relationships in Mongoose schemas. Use upserts for stable demo records, preserve unrelated collections and records, and reconcile an existing seeded user's previous team membership when it changes.
- Activity tracking approach: Validate `userId` and `teamId` as well-formed ObjectIds and confirm that both referenced records exist before creating an activity. Compute `points` from the submitted activity, persist `occurredAt`, and expose both `POST` and `GET` through the service and route layers.
- Team management approach: Require a team name and mascot at the model and API boundaries, default `members` to an empty array, and expose normalized member ObjectId strings in API responses.
- Leaderboard approach: Aggregate activity points by team, sort descending, attach the team name, and add 1-based ranks after sorting.
- Workout suggestions approach: Resolve the user by email, determine the user's goal or recent activity focus, select matching workouts, and add a human-readable reason to the first suggestion. Return a 404 for an unknown email.

## Test plan

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`
  - Baseline: 4 failures and 1 pass.
  - Meaning: Required Mongoose validation is missing for User, Team, Activity, and Workout fields. The seed/idempotency contract passes and should remain protected while model validation is added.
- API command: `npm run test:api --prefix octofit-tracker/backend`
  - Baseline: 4 failures.
  - Meaning: Activities and teams are not implemented behind deliberate validation responses, leaderboard aggregation is missing, and workout suggestions need an explanatory `reason`.
- Frontend command: `npm test --prefix octofit-tracker/frontend`
  - Baseline: 15 failures.
  - Meaning: The four routes remain placeholders; loading, empty, success, and accessible error behavior has not been connected to the API client.
- Backend build command: `npm run build --prefix octofit-tracker/backend`
  - Baseline: passes.
  - Meaning: Existing TypeScript structure compiles, so failures are expected implementation behavior gaps rather than a build blocker.
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`
  - Baseline: passes.
  - Meaning: Existing TypeScript and Vite structure compiles, so failures are expected route and API behavior gaps.

Implementation order: add or repair Mongoose models and validation first, verify seed stability, implement API routes/services, then connect the React routes to the shared API client. Run the smallest applicable tier suite after each change, then rerun builds and all three contract suites as the final verification.
