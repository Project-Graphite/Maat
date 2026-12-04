# Ma'at

Ma'at is a distributed online judge for people practicing competitive programming and for anyone running a small contest. You write a solution in C++ or Python, submit it, and a few seconds later you see whether it was right. It is named after the Egyptian goddess of truth and justice.

The hard part of a judge is running code written by strangers without trusting it. Every compile and every test here runs in its own throwaway Docker container with no network, a read-only filesystem and strict limits on CPU, memory, processes and file size.

**Live at [maat.project-graphite.com](https://maat.project-graphite.com).**

![A problem in Ma'at, with the statement beside the editor](docs/screenshot.png)

## What it does

- Browse problems, search them by title and filter them by difficulty or topic
- Read the statement and write a solution in an in-browser editor with VS Code-style snippets and suggestions
- Submit C++17 or Python 3 code and get the verdict live, with the time of each test, without refreshing
- Open each test your submission ran, up to the one it failed, to see the full input, the expected output, and what your code printed there
- Get one of seven verdicts: Accepted, Wrong Answer, Time Limit Exceeded, Memory Limit Exceeded, Runtime Error, Compile Error, or Judge Error if the judge itself fails
- Join timed contests with ICPC-style scoring and a leaderboard that updates as submissions are judged
- See which problems you have solved or tried, in every problem list
- Upload a profile picture, which is re-encoded before it is stored
- Delete your account. It is kept for 30 days in case you change your mind, then removed with all its data
- Run code on a problem's examples before submitting, and format it with one click, wrapped to the width of the editor
- Share accepted solutions, and read other people's once a problem is no longer in a running contest
- See each problem's topics, such as greedy or graphs, once no contest that uses it is still to come or running
- Follow your progress on your profile: problems solved by difficulty and your latest submissions
- Switch between dark and light mode
- Manage problems, hidden test cases, contests and users from an admin area. A super admin also manages the admins

## How it works

```
                 ┌──────────┐   HTTP / WebSocket   ┌───────────┐
                 │ Frontend │ ◄──────────────────► │  Backend  │
                 └──────────┘                      │ (Express) │
                                                   └─────┬─────┘
                                      saves submission   │   enqueues job
                                  ┌──────────────────────┼──────────────┐
                                  ▼                      ▼              ▼
                            ┌──────────┐           ┌──────────┐   ┌──────────┐
                            │ MongoDB  │           │  Redis   │   │  MinIO   │
                            └────▲─────┘           │ queue +  │   │ profile  │
                                 │                 │ pub/sub  │   │ pictures │
                                 │ verdicts        └────┬─────┘   └──────────┘
                            ┌────┴─────┐  pulls jobs    │
                            │ Workers  │ ◄──────────────┘
                            └────┬─────┘
                                 │ docker run, one per test
                                 ▼
                          ┌─────────────┐
                          │   Sandbox   │
                          └─────────────┘
```

1. The backend validates the submission, saves it as `PENDING` and puts a job on a BullMQ queue. It answers right away with `202 Accepted`.
2. A worker takes the job, compiles the code if needed, then runs it against each test case in a fresh sandbox container.
3. The worker compares the output with the expected answer, saves the verdict to MongoDB and publishes it on a Redis channel.
4. The backend receives that message and pushes it to the browser over Socket.IO. If the socket drops, the frontend falls back to polling.

If no worker is running, submissions wait in the queue. `/health` reports how many workers are connected, and the problem page tells the user the judge is offline.

Because workers are stateless and only talk to the queue, more capacity is just more workers. Judging is CPU-bound, so throughput climbs with each worker until the host runs out of cores. [load-tests](load-tests) shows where that happens.

### One submission in detail

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant A as Backend
    participant M as MongoDB
    participant R as Redis
    participant W as Worker
    participant S as Sandbox

    Note over W: On startup: remove leftover sandboxes, measure container startup time, then wait on the queue
    B->>A: POST /api/v1/submissions (through nginx)
    A->>A: Rate limit, login check, validate language, size, problem and contest
    A->>M: Save submission as PENDING
    alt Redis is down
        A->>M: Delete the submission again
        A-->>B: 503, the judge is unavailable
    else Queued
        A->>R: Add a job holding only the submission ID to bull:judge:wait
        A-->>B: 202 Accepted, plus whether any worker is connected
    end
    B->>A: Socket.IO submission:watch
    A->>A: Check the user owns it, join the submission room
    Note over B,A: The browser also polls GET /submissions/ID as a backup
    W->>R: Take the next job, wait to active, and hold a lock on it
    W->>M: Load the submission, problem and hidden tests
    W->>M: Set status RUNNING
    loop Compile (C++ only), then each test in order, stopping at the first failure
        W->>S: docker run with no network, read-only, CPU, memory and process limits
        S-->>W: Output, time, exit code
    end
    alt Judged
        W->>M: Save verdict, per-test results, the failed test's output and judgedAt
        opt Contest submission
            W->>R: Lua script updates the user's score and the contest board sorted set
        end
        W->>R: PUBLISH the verdict on the verdicts channel
        W->>R: Mark the job completed
    else Failed twice (error, crash or stalled lock)
        W->>M: Save SYSTEM_ERROR (Judge Error), not scored in contests
        W->>R: PUBLISH the verdict on the verdicts channel
    end
    R-->>A: Verdict message
    A-->>B: submission:verdict to the submission room
    opt Contest submission
        A-->>B: contest:update, and the page reloads the standings
    end
    Note over B,M: A verdict missed by the socket is picked up by polling, since MongoDB is written before the publish
```

## Tech stack

| Part | Choice |
| :--- | :--- |
| Frontend | React, Vite, plain CSS, Monaco editor |
| API | Node.js, Express, Mongoose |
| Database | MongoDB |
| Queue and leaderboard | Redis, BullMQ, sorted sets |
| Live updates | Socket.IO |
| File storage | MinIO (S3 compatible) |
| Sandbox | Docker |
| Testing and linting | Vitest, Supertest, Playwright, k6, Prettier, oxlint |
| CI | Project Graphite's shared GitHub Actions workflows |
| Deployment | Docker Compose through Project Graphite's platform, Traefik, images on GHCR |

## Repository layout

| Folder | What it is |
| :--- | :--- |
| [frontend](frontend) | The React app |
| [backend](backend) | The REST API and the Socket.IO server |
| [worker](worker) | The judge: pulls jobs and runs code in sandboxes |
| [load-tests](load-tests) | k6 scripts and the recorded benchmarks |
| [infra](infra) | MinIO setup, and backup and restore scripts for the Compose stack |
| [compose.yaml](compose.yaml) | The whole stack, for running locally |
| [.env.example](.env.example) | The only settings file, for every service. Copy it to `.env` |

## Running it locally

You need Docker Engine 28 or newer, with Compose. Node.js 24 is only needed to run the tests or to work on one part outside Docker.

1. Copy `.env.example` to `.env` and fill in the five empty passwords and secrets at the top (`openssl rand -hex 32` makes a good one). Use hex, because some of them go inside URLs.
2. Build the two sandbox images: `docker compose --profile build build sandbox-cpp sandbox-python`
3. Start everything: `docker compose up -d --build --wait`
4. Add the example problems, a practice contest and the super admin account:
   `docker compose exec -e SEED_ADMIN_EMAIL=you@example.com -e SEED_ADMIN_PASSWORD=a-long-password backend node scripts/seed.js`
5. Open http://localhost:8080.

On Linux, also set `DOCKER_GID` in `.env` to the output of `stat -c %g /var/run/docker.sock`. The worker does not run as root and needs that group to reach Docker. Docker Desktop works without it.

### One settings file

The root `.env` is the only one. Compose reads it, and so do the backend, worker and frontend when you run them with npm, so there are no `.env` files in their folders. The database, Redis and MinIO addresses are not in it: Compose sets them inside Docker, and outside Docker each service builds them for `127.0.0.1` from the passwords.

### Settings

| Variable | Meaning |
| :--- | :--- |
| `MONGO_PASSWORD`, `REDIS_PASSWORD` | Database and queue passwords, in hex. `MONGO_PASSWORD` only takes effect on an empty database, so to change it later change it inside MongoDB first |
| `JWT_SECRET` | Signs sessions. Changing it logs everyone out |
| `MINIO_ROOT_USER`, `MINIO_ROOT_PASSWORD` | MinIO's admin, used only to set up the bucket |
| `S3_BUCKET`, `S3_ACCESS_KEY`, `S3_SECRET_KEY` | The bucket and the restricted account the API uses |
| `NODE_ENV` | `development` here. `production` hides error details and marks the cookie Secure |
| `FRONTEND_URL` | The site's address, and the only origin allowed to make changes |
| `VITE_SITE_URL`, `VITE_CONTACT_EMAIL` | Built into the frontend when it is built here |
| `IMAGE_TAG` | Tag of the app images. `local` for images built here |
| `DOCKER_GID` | Group of the Docker socket |
| `JWT_EXPIRES_IN`, `JWT_COOKIE_EXPIRES_IN` | Token lifetime, and cookie lifetime in days |
| `API_RATE_LIMIT` | Requests per IP per hour |
| `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_USERNAME`, `EMAIL_PASSWORD`, `EMAIL_FROM` | SMTP. With `EMAIL_HOST` empty in development, emails are printed to the backend's log |
| `WORKER_CONCURRENCY`, `SANDBOX_CPUSET` | Submissions judged at once, and the cores sandboxes may use |

### Backup and restore

For the Compose stack in this repository:

```sh
BACKUP_DIR=./backups bash infra/backup/backup.sh
bash infra/backup/restore.sh backups/<stamp> --yes
```

A backup holds MongoDB, Redis and MinIO, is checked as it is written, and is deleted after 14 days by a later run. Redis and MinIO pause for about a second while they are copied. A restore replaces all current data.

### Resource limits

Every service in `compose.yaml` has a CPU and memory cap that together model a small server of about 4 vCPU and 3 GB, and every long-running one also reserves memory. Due to limited resources, the load tests were run locally against this capped setup rather than on dedicated cloud machines, so the numbers in [load-tests](load-tests) describe that small server. Sandboxes are started by the worker outside Compose and carry their own limits: one CPU each and the problem's memory limit, or 512 MB to compile.

Each folder has its own README with the details.

## Deploying

Ma'at runs on the shared Project Graphite VPS and is deployed by [platform](https://github.com/Project-Graphite/platform), like the organisation's other projects. Its production Compose file, values and scripts are in [platform/deploy/maat](https://github.com/Project-Graphite/platform/tree/main/deploy/maat). The platform's Traefik provides HTTPS, and the platform owns the DNS record. The `compose.yaml` here is only for running locally.

### How it runs

| Service | Role |
| :--- | :--- |
| `frontend` | nginx: the site, and the proxy to the API and sockets. The only service Traefik reaches |
| `backend` | The API and Socket.IO |
| `worker` | The judge. Talks only to its own rootless Docker, never to the host's |
| `mongo`, `redis`, `minio` | Data, the queue and standings, and profile pictures |
| `mongo-backup`, `redis-backup` | Verified dumps every hour, for the platform's nightly backup |
| `minio-init` | Creates the bucket and the API's restricted account at each deploy |

The judge's Docker runs rootless under its own user, `maat-judge` (uid 1500), with its socket in `/srv/maat-judge/run` and job folders in `/srv/maat-judge/jobs`. Those two folders are the only host paths Ma'at may mount: the deploy agent allows them for Ma'at's worker alone. When the worker starts, it refuses a daemon that is not rootless or cannot enforce memory, swap, CPU, CPU set and process limits, then builds `maat-cpp` and `maat-python` there.

### Updates and rollbacks

A push to `main` whose checks pass publishes all three images as `sha-<short>`, writes that tag into `deploy/maat/values` in `platform`, and the platform deploys it. Nothing else is needed. When pushes come quickly, GitHub skips the waiting runs in between, so not every commit gets images.

To roll back, set `IMAGE_TAG` in `platform/deploy/maat/values` to an older tag, by pull request. Use `sha-a665a99` or newer: older worker images cannot start this judge. A rollback does not undo database changes. `ENABLED=false` there takes Ma'at down and keeps its data.

### Secrets

Entered in the console under `/maat/`, never committed. After changing one, press Redeploy on Ma'at's console page.

| Name | Value |
| :--- | :--- |
| `MONGO_PASSWORD`, `REDIS_PASSWORD` | Random hex, from `openssl rand -hex 32`. They go inside URLs. `MONGO_PASSWORD` cannot simply be changed later: MongoDB keeps the first one |
| `JWT_SECRET` | Random hex. Changing it logs everyone out |
| `MINIO_ROOT_PASSWORD`, `S3_SECRET_KEY` | Random hex |
| `EMAIL_HOST`, `EMAIL_USERNAME`, `EMAIL_PASSWORD`, `EMAIL_FROM` | SMTP for password reset emails. The port is 587, with STARTTLS: port 465 does not work |

### The first admin

Already done on the live site. On a new deployment, open the `backend` container's terminal in the console, or run `sudo docker exec -it maat-backend-1 sh` over SSH. Then paste these lines **one at a time**, answering each prompt before pasting the next:

```sh
read -rp "Admin email: " SEED_ADMIN_EMAIL
read -rsp "Admin password: " SEED_ADMIN_PASSWORD
export SEED_ADMIN_EMAIL SEED_ADMIN_PASSWORD
node scripts/seed.js
unset SEED_ADMIN_EMAIL SEED_ADMIN_PASSWORD
```

The password is not shown while you type it. Pasting all five lines at once would make the first prompt read the second line as the email.

The site is already public at that point, so the seed never promotes an existing account: use an email nobody has signed up with. If someone has, it stops without changing anything. Run it only once, because running it again resets the example problems.

### After a deploy

1. `https://maat.project-graphite.com/health` says `"status":"ok"` and `"workers":1`
2. One submission for each verdict, Memory Limit Exceeded included, judges correctly
3. A password reset email arrives
4. Over mobile data, the backend's log line for `/api/v1/problems?ipcheck=1` starts with the phone's public address, not a `172.x` address

### Backups

The platform archives Ma'at at 03:00 UTC and keeps 14 days, verified. It copies the `mongo-dump`, `redis-dump` and `minio-data` volumes. The two dump containers fill the first two with a verified `mongodump` and Redis snapshot at half past every hour, keeping the last three. The live database volumes are not archived, because copying the files of a running database is not safe. Either dump container turns unhealthy after 90 minutes without a good dump, which raises a console alert.

### Restore

The console's restore brings back the dumps and the pictures but does not load the databases. Finish by hand within two hours, before the hourly dumps rotate the restored files out:

1. Restore the archive on the console's Backups page
2. Stop `backend` and `worker`
3. In the `mongo-backup` container's terminal, run `bash /mongo-backup.sh list`, then `bash /mongo-backup.sh restore <dump>` with the newest dump older than the archive
4. In the `redis-backup` container's terminal, do the same with `sh /redis-backup.sh list` and `sh /redis-backup.sh restore <dump>`
5. Start `backend` and `worker`. The site can answer 502 for a few seconds while nginx finds their new addresses

### When something is wrong

| Symptom | Look at |
| :--- | :--- |
| The deploy says "may not use" | The deploy agent refused a host path. Only the judge's two folders are allowed, for the worker |
| The deploy says "waiting on secrets" | The console's Secrets page names the missing ones |
| Images fail to pull | The commit's image jobs failed |
| The worker keeps restarting | Its logs. `The judge will not start` names what the judge's Docker is missing. `Could not start` means a sandbox image is missing or `SANDBOX_CPUSET` names a core that does not exist |
| Submissions end as Judge Error | The worker's logs |
| Logins and submissions answer 403 | `FRONTEND_URL` in the platform's file does not match the address in the browser |
| Every visitor seems to share one rate limit | Someone set `PROXIED=true` or added an AAAA record. Ma'at must be DNS only, IPv4 |
| Anything else | The organisation's [troubleshooting guide](https://github.com/Project-Graphite/docs/blob/main/troubleshooting.md) |

## Tests

| Where | Command | What it covers |
| :--- | :--- | :--- |
| `backend`, `worker`, `frontend` | `npm run lint` | Formatting in the backend and worker, lint rules in the frontend |
| `backend` | `npm test` | The API, against an in-memory MongoDB |
| `worker` | `npm test` | Verdict rules and contest scoring (scoring needs Redis) |
| `worker` | `npm run ad` | Hostile programs against the real sandbox (needs Docker and the sandbox images) |
| `frontend` | `npm test` | Components and helpers |
| `frontend` | `npm run test:e2e` | The main user flows in a real browser, against the running stack |

CI runs lint, `npm test` and the build for every service, builds the images, and scans the history for secrets. It does not run the adversarial and browser suites, so run those before a release.

## Contributing

This repository follows the [Project Graphite conventions](https://github.com/Project-Graphite/docs/blob/main/reference/conventions.md). Branches are named `type/short-summary`, and pull request titles follow `type(scope): summary`. Titles become the commit on `main` and decide the next version, which the Main workflow releases once checks and images have passed. The Changelog workflow does the same by hand, without waiting for them.

## Security

Running other people's code is the main risk, so the design assumes every submission is hostile.

- Sandboxes run with no network, a read-only root filesystem, all Linux capabilities dropped, no privilege escalation, and limits on memory, CPU, process count, file size and captured output. Docker keeps no log of what they print
- Commands are started with argument arrays rather than shell strings, so nothing in a submission can inject a command
- The backend, worker and frontend run without root, and each container gets only the settings it uses
- Access to a Docker socket is as powerful as the user running that daemon, root by default, and containers share the host's kernel. So on the shared VPS the judge has its own rootless daemon, under a user with no other rights, and the worker refuses to start on any other kind
- The seed never turns an existing account into the super admin, so registering the admin's email first gains nothing
- Hidden test data is shown only to admins and to the author of a submission, for the tests that submission ran, and never to the author while a contest with the problem is still to come or running
- Users read only their own submissions, apart from solutions their authors chose to share. Sockets join only the rooms of submissions their user may read
- Uploaded images are decoded and rebuilt from raw pixels, so metadata and hidden payloads do not survive
- Requests are stripped of NoSQL operators, text fields are filtered for XSS, and changes are accepted only from the site's own origin
- Every IP has an hourly request budget, and logins, password checks, signups, reset emails, submissions and uploads have tighter limits of their own
- Password reset tokens are redacted from the backend and nginx access logs
- nginx serves the site with a strict Content Security Policy the usual security headers and HSTS. In production Traefik adds HTTPS

Report a vulnerability privately, as the [security policy](https://github.com/Project-Graphite/.github/blob/main/SECURITY.md) describes.

## License

Released under the terms of the [LICENSE](LICENSE) file.
