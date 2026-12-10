# UptimeLens

A small, self-hosted dashboard that shows how healthy your server is at a glance: disk, memory and open alerts, with automatic alerting. It's a lightweight take on what tools like Datadog do, built to learn cloud and DevOps by running it on a real AWS EC2 server.

![UptimeLens dashboard](docs/dashboard.png)

## What it does

- Reads the server's **disk usage, memory usage and uptime** every minute
- Shows the latest numbers as colour-coded cards (green, amber, red)
- **Opens an alert automatically** when disk reaches 85% or memory reaches 90%, and **resolves it automatically** after 3 clean readings in a row (about 3 minutes), so it doesn't flap on and off
- Refreshes itself every minute, with no page reload
- Only accepts readings from a script that holds a secret key

## How it works

```
 Server (EC2)
 ┌──────────────────────────────────────────────────────┐
 │  cron (every minute)                                 │
 │     └─ send-stats.sh  reads df / free / uptime       │
 │            │  POST /stats  + x-api-key header        │
 │            ▼                                         │
 │  Express app (Docker)  ──►  PostgreSQL (Docker)      │
 │     │  checks limits, opens/resolves alerts          │
 │     ▼                                                │
 │  GET /stats, GET /alerts                             │
 └──────────────────────────────────────────────────────┘
            ▲
            │  fetches every minute
        Browser dashboard (public/index.html)
```

## Tech

Node.js, Express, PostgreSQL, Docker and Docker Compose, Bash and cron, GitHub Actions (CI builds the image, runs Trivy and npm audit), Amazon ECR, AWS SNS and IAM for email alerts.

## API

| Route | Needs API key | What it does |
|---|---|---|
| `GET /stats` | No | Latest readings |
| `POST /stats` | Yes | Save a reading and check alert limits |
| `GET /alerts` | No | Latest alerts |
| `POST /alerts` | Yes | Create an alert by hand |
| `PATCH /alerts/:id` | Yes | Mark an alert resolved |

## Run it on your own server

You need Docker, Docker Compose and git on the machine you want to monitor.

1. Clone the repo:

   ```bash
   git clone https://github.com/Arthur-cloud1/UptimeLens.git
   cd UptimeLens
   ```

2. Create a `.env` file with your own secrets (this file is git-ignored, never commit it):

   ```bash
   DB_PASSWORD=choose-a-strong-password
   API_KEY=$(openssl rand -hex 16)
   SNS_TOPIC_ARN=arn:aws:sns:REGION:ACCOUNT_ID:YOUR_TOPIC_NAME
   ```

   Run `openssl rand -hex 16` yourself and paste the result after `API_KEY=`. `SNS_TOPIC_ARN` is the address of your own AWS SNS topic, which sends the alert emails. Create the topic in AWS first and replace the placeholder values with your own.

3. Start the app and the database:

   ```bash
   docker compose up -d --build
   ```

4. Create the tables:

   ```bash
   docker compose exec -T db psql -U uptimelens -d uptimelens < schema.sql
   ```

5. Make the script runnable and schedule it. `send-stats.sh` reads the key from your `.env`, so edit the path inside it if your folder is not `/home/ubuntu/UptimeLens`.

   ```bash
   chmod +x send-stats.sh
   crontab -e
   ```

   Add this line:

   ```
   * * * * * /home/ubuntu/UptimeLens/send-stats.sh >> /home/ubuntu/send-stats.log 2>&1
   ```

6. In your AWS security group, add an inbound rule for **port 3000** with the source set to **My IP**. Then open `http://YOUR_SERVER_IP:3000`. Readings appear within a minute. If the page times out, your IP address may have changed, so set the rule to **My IP** again.

## Security notes

- Write routes require an `x-api-key` header. Without the right key the server answers `401 Unauthorized`.
- Secrets live in `.env`, passed into the container by Docker Compose. They are not in the code or in GitHub.
- The database is not published to the internet, only the app container can reach it.
- On the cloud server, SSH is restricted to my own IP in the AWS security group, and unused ports are closed.
- The server's IAM role can only publish to one SNS topic, nothing else.

## Known limitations

- The dashboard has no login, so anyone who can reach port 3000 can read the numbers. Writes are protected, reads are not.
- The API key travels over plain HTTP. For real use, put the app behind HTTPS.
- Alert limits (85% disk, 90% memory) are fixed in `index.js`.
- Alert notifications are email only (AWS SNS). Slack or Discord are not built.
- The `container_status` and `deploy_log` tables exist but nothing writes to them yet.

## Roadmap

- An uptime card on the dashboard (the data is already collected)
- Restrict port 3000 in the security group
- HTTPS and a login for the dashboard

## About

Built as a hands-on cloud security and DevOps learning project, with AI-assisted guidance along the way. I ran it on a real AWS EC2 instance, broke it a few times (full disk, locked-out SSH, a diverged git history), and fixed it each time.

## Security scanning

UptimeLens images are scanned with [Trivy](https://trivy.dev) on every push to `main`, using GitHub Actions. The build fails if the image has a fixable HIGH or CRITICAL vulnerability in its operating system layer.

**What I did**
- Moved the base image from `node:20` to `node:24-slim`, which cut the image from about 1.6GB to about 370MB and removed a lot of unused packages.
- Added `apt-get upgrade` to the Dockerfile so the image picks up Debian security patches at build time.
- Cleared the 2 vulnerabilities in the app's own dependencies with `npm audit fix`.
- Added an `npm audit` step to CI that checks the app's own packages.

**Known and accepted**
- One CRITICAL finding in `zlib1g` (CVE-2023-45853) has no patch: Debian has marked it `will_not_fix`. It affects a zip-creation function this app doesn't use.
- Several HIGH findings sit in the packages bundled inside npm itself, not in the app. They are not covered by the CI check yet.

**Not done yet**
- Moving to a minimal base image.

I'm learning this with guidance, so treat it as a learning project, not a production-hardened system.

## Container registry (Amazon ECR)

The Docker image is stored in a private Amazon ECR repository (`uptimelens`, eu-west-1).

- Image built from the Dockerfile, tagged `v1`, and pushed with the AWS CLI.
- Docker logs in to ECR with a short-lived token from `aws ecr get-login-password`.
- ECR's own scan of the image found 18 issues: 0 Critical, 6 High, 7 Medium, 5 Low. All are Debian system packages (glibc, util-linux), none are in the app's own code.
- CI also runs Trivy, which fails the build on fixable HIGH/CRITICAL findings.
- The push is manual for now. It is not part of CI yet.