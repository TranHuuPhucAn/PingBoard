# PingBoard

PingBoard monitors HTTP endpoints on a schedule. Sign in with GitHub, add a URL, and open its monitor to see when each check ran, which HTTP status code came back, and how long the response took.

## How checks work

- Each monitor runs every 1–60 minutes. The default interval is 5 minutes.
- A worker sends an HTTP GET and follows redirects. A final 2xx response counts as **UP**. Other status codes, connection errors, and timeouts after 10 seconds count as **DOWN**.
- After three consecutive failed checks, the worker opens an alert. Further failures leave the existing alert open. The authenticated `GET /alerts` endpoint lists open alerts for the signed-in user.

The Next.js dashboard lives in [apps/web](apps/web). The [Express API](apps/api) runs the BullMQ worker in the same process. PostgreSQL stores monitors, check history, and alerts. Redis backs the job queue and caches the latest result for each monitor for five minutes.

## Run locally

Use Node.js 22.12 or later in the 22.x series, pnpm 9, and Docker Compose. Run the commands below from the repository root.

### 1. Start PostgreSQL and Redis

```sh
docker compose up -d --wait
pnpm install
cp .env.example apps/api/.env
```

The example database and Redis URLs match the services in [docker-compose.yml](docker-compose.yml).

### 2. Configure GitHub sign-in

For local development, register a GitHub OAuth app with `http://localhost:3000` as the homepage and `http://localhost:3001/auth/github/callback` as the authorization callback URL.

Add the following settings to `apps/api/.env`. Fill in the OAuth app credentials and generate a separate random value for each signing secret with `openssl rand -hex 32`.

```dotenv
API_URL=http://localhost:3001
GITHUB_CLIENT_ID=<your-client-id>
GITHUB_CLIENT_SECRET=<your-client-secret>
JWT_SECRET=<random-value>
SESSION_SECRET=<another-random-value>
```

Create `apps/web/.env.local` with this line so the dashboard can reach the API and start the sign-in flow.

```dotenv
NEXT_PUBLIC_API_URL=http://localhost:3001
```

**For a deployment**, set `API_URL` and `NEXT_PUBLIC_API_URL` to the API’s public HTTPS address. GitHub redirects the user’s browser back to the API, and `localhost` points to that user’s own machine. For example, if `API_URL=https://api.example.com`, set the GitHub OAuth app’s authorization callback URL to `https://api.example.com/auth/github/callback`. Set `FRONTEND_URL` and the OAuth app’s homepage to the public dashboard URL.

### 3. Start the API and dashboard

```sh
pnpm --filter api exec prisma generate
pnpm --filter api exec prisma migrate deploy
pnpm dev
```

In a second terminal, start the dashboard.

```sh
pnpm --filter web dev
```

Open [PingBoard](http://localhost:3000), sign in with GitHub, and choose **New monitor**. To try a check, enter a URL you control and select a one-minute interval. Refresh the monitor page after the first interval to see the result. You can also check the API directly at its [health endpoint](http://localhost:3001/health).

## Development

| Command | Purpose |
| --- | --- |
| `pnpm build` | Compile the TypeScript API |
| `pnpm --filter web build` | Build the Next.js dashboard |
| `pnpm --filter web lint` | Lint the dashboard |
| `pnpm test` | Run the API worker and integration tests |

The tests run database migrations and clear test records. Before running them locally, create a dedicated database with `docker compose exec postgres createdb -U pingboard pingboard_test`. Copy `apps/api/.env` to `apps/api/.env.test` and set its `DATABASE_URL` to `postgresql://pingboard:pingboard@localhost:5432/pingboard_test`. The [CI workflow](.github/workflows/ci.yml) includes a working test configuration with dummy OAuth credentials.
