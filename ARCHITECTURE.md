# Krikbuzz Live: Architecture

```mermaid
flowchart LR
  Browser[Browser app and PWA] -- REST --> API[Express API]
  Browser <-- WebSocket /ws --> Hub[WebSocket hub]
  Simulator[Single match simulator] --> DB[(PostgreSQL on Neon)]
  API --> DB
  Simulator --> Hub
  API --> Groq[Groq API, optional]
  Simulator --> Groq
  Hub <-. optional pub/sub .-> Redis[(Redis)]
```

The Express API, WebSocket hub, and simulator run in one Node.js process. PostgreSQL is the system of record for accounts, match deliveries, predictions, and chat. Redis is optional and only shares live messages between instances.

## Startup and match lifecycle

Startup creates the required tables if they do not exist and adds the `commentary` and `dismissal` columns to `balls` when needed. The simulator creates or updates the `demo` match record. When enabled, it rebuilds its current innings state from stored deliveries and adds a simulated ball about every two seconds. It advances between innings at a target chase, 20 overs, or 10 wickets. It continues cycling through the India vs Australia demo teams. Australia's simulated XI is Jake Fraser-McGurk, Mitchell Marsh, Tim David, Sam Harper, Mitchell Owen, Jack Edwards, Nikhil Chaudhary, Joel Davies, Xavier Bartlett, Nathan Ellis, and Adam Zampa; it is not an official match lineup.

The database is not pre-populated with accounts or deliveries. On an empty database, the first simulated delivery is stored after the service starts. The UI headline and interface are presentation changes: **“Cricket never sleeps”**, a charcoal background, emerald accents, and gold score highlights. They do not change the API or match rules.

## Ball and live-event flow

1. The simulator generates a delivery and inserts it with the next sequence number. `(match_id, seq)` is the primary key, so duplicate sequence numbers cannot be stored.
2. After the insert succeeds, the simulator updates its in-memory innings state and broadcasts the ball.
3. AI commentary, wicket notifications, and innings-summary work run after the ball broadcast; a slow optional service does not delay the score event.
4. The browser updates its score, over strip, player cards, and related panels from stored deliveries and live events.

On reconnect, the browser supplies its last sequence number. The hub joins the socket to the room before loading missed deliveries, buffers messages arriving during replay, then sends the replay followed by the buffer. Ball sequence checks prevent duplicate delivery to that socket. A connection without `since` receives live events only.

## Main data tables

| Table | Data and relationship |
|---|---|
| `users` | Email, password hash, display name, role, and creation time |
| `matches` | Match ID and team names; simulator uses `demo` |
| `balls` | Ordered deliveries, innings/over, players, runs, extras, wickets, commentary, and dismissal; references `matches` |
| `predictions` | One prediction per user, match, innings, and over; references `users` and `matches` |
| `chat_messages` | Accepted fan messages and author display name; references `users` and `matches` |
| `summaries` | Latest generated summary and highlights for each innings |
| `push_subs` | Browser push subscription by endpoint |

Leaderboard points are calculated from completed-over predictions and stored deliveries when requested. There is no separate leaderboard table to drift out of sync.

## Authentication and roles

Passwords are hashed with bcrypt. Login returns a seven-day JWT signed with `JWT_SECRET`; protected routes verify the bearer token. New registrations always receive the `fan` role, regardless of request data. There are no built-in or seeded admin credentials. An operator with Neon access can promote a verified account by updating its `users.role`, then the account must log in again to receive a token with the updated role. The admin-only simulate endpoint also returns not found when `RUN_SIMULATOR=false`.

SQL statements use parameters for user-provided values. The app requires `JWT_SECRET` at startup. Database credentials and API keys belong in environment variables, not committed files.

## Browser application

The client is plain JavaScript served from `server/public`, with no bundler.

| File | Responsibility |
|---|---|
| `index.html` | Base app markup, auth controls, and initial API/WebSocket setup |
| `board.js` | Ball history, score rendering, player cards, and over strip |
| `theme.js`, `theme.css` | Dashboard navigation, layout, search, and charcoal/emerald visual theme |
| `teams.js` | Team/player visuals and umpire signals |
| `scorecard.js` | Batting and bowling scorecards |
| `extras.js` | PWA registration, push setup, voice questions, offline score snapshot, and summary card |
| `pro.js`, `pro.css` | Chase tracker, innings comparison, accessibility fallbacks, and final presentation layer |
| `sw.js`, `manifest.json`, `icon.svg` | Offline shell, push event handling, install metadata, and app icon |

The cumulative charts and scorecard figures are calculated from delivery data in the browser. Voice questions require a supported browser speech API. Push alerts require HTTPS, browser permission, and both VAPID keys.

## AI behavior and fallbacks

- **Commentary:** Groq can generate a batch of short lines and, when viewers are connected, a fresh line. The app rejects generated lines containing digits. A local line bank is used when Groq is not configured or rate-limited.
- **Ask the match:** deterministic intent matching and code-derived statistics handle supported questions. Groq helps classify broader supported cricket questions; it does not provide match facts.
- **Innings summaries:** a summary and three highlights are built from stored deliveries. Groq can phrase a two-sentence version using only those facts; the code checks any numbers in the response.
- **Chat moderation:** a local word check runs first. When configured, Groq can moderate messages too. If Groq fails, only the local check remains.

Groq is optional. Missing keys, quota limits, and network errors reduce AI features but do not stop the simulated score stream.

## Redis and deployment

Without `REDIS_URL`, the hub broadcasts to WebSocket clients connected to the current process. With Redis configured, instances publish and subscribe to the shared `live` channel. Run the simulator on exactly one instance; set `RUN_SIMULATOR=false` on additional instances. Redis does not coordinate simulator state.

For Render, the repository root is the service root, `npm install` is the build command, and `node server/server.js` is the start command. Set `DATABASE_URL` and a unique `JWT_SECRET` in Render Environment settings. Set optional Groq, VAPID, or Redis values there as well. Use a Neon connection string for the intended project and branch. Keep the original/reference deployment on its own service and database.

At higher connection counts, a single-process WebSocket fan-out and replay queries are the first scaling limits. Follow-up architecture work would separate the simulator worker, add a cache of recent deliveries, and scale WebSocket hubs behind Redis.

## Design trade-offs and limits

| Choice | Benefit | Limit |
|---|---|---|
| One Node.js process | Simple local and single-service deployment | Limited fan-out; simulator must run on one instance |
| Plain JavaScript client | No build step and quick static delivery | Several scripts extend shared browser state |
| Points calculated from event data | No separately maintained score totals | Leaderboard queries read delivery and prediction data |
| Rules calculate facts; AI words or classifies them | Match answers stay grounded in stored data | Unsupported questions receive a fallback response |
| Optional third-party services | Core match stream can run without Groq or Redis | AI, cross-instance broadcast, and push need configuration |

Chat rate limiting is in memory per process, and login attempts are not rate limited. A service restart clears the in-memory chat rate-limit counters.
