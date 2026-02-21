# Probo Compliance Platform - Deployment Guide
> Deployed and documented by Adebowale Adesanya for Stack8s  
> Target: SOC2 Type 1 Compliance  
> URL: https://compliance.internal.stack8s.com  
> Server: Ubuntu 22.04 LTS (Contabo VPS)

---

## Table of Contents
1. [What is Probo?](#what-is-probo)
2. [Server Requirements](#server-requirements)
3. [Prerequisites](#prerequisites)
4. [Architecture Overview](#architecture-overview)
5. [Step-by-Step Deployment](#step-by-step-deployment)
6. [Nginx Reverse Proxy Setup](#nginx-reverse-proxy-setup)
7. [SSL Certificate Setup](#ssl-certificate-setup)
8. [Persistence & Auto-start](#persistence--auto-start)
9. [Fixing the PostgreSQL Password Issue](#fixing-the-postgresql-password-issue)
10. [Troubleshooting](#troubleshooting)
11. [Verification Checklist](#verification-checklist)

---

## What is Probo?

Probo is an open-source compliance platform built for startups to achieve SOC2 compliance. It is self-hostable and provides features including:

- Frameworks management (SOC2, ISO 27001, GDPR, etc.)
- Risk and measures tracking
- Vendor and asset management
- Document management
- Audit management
- People and access management
- Trust/compliance public page

> **Note:** Probo is in active early development. Features in the sidebar are dynamic — they appear based on what framework and data is configured for your organization. This is expected behavior, not a bug.

---

## Server Requirements

| Resource | Minimum | Our Server |
|----------|---------|------------|
| RAM | 4 GB | 11 GB |
| Disk | 20 GB | 181 GB free |
| CPU | 2 cores | 6 cores |
| OS | Ubuntu 20.04+ | Ubuntu 22.04 LTS |
| Docker | 20.10+ | 29.2.1 |
| Docker Compose | 2.0+ | 5.0.2 |

---

## Prerequisites

Verify Docker and Docker Compose are installed:

```bash
docker --version && docker compose version
```

Verify server resources:

```bash
free -h && df -h / && nproc
```

---

## Architecture Overview

```
User Browser (HTTPS 443)
        │
        ▼
   Nginx (Reverse Proxy)
        │ forwards to
        ▼
   Probo App (port 8080)
        │
        ├──► PostgreSQL (port 5432) - Database
        ├──► SeaweedFS (port 8333) - S3-compatible file storage
        └──► Chrome (port 9222) - PDF generation
```

> **Why SeaweedFS?** As of Probo v0.129.0, Probo migrated from MinIO to SeaweedFS for S3-compatible object storage. SeaweedFS is a lightweight, self-hosted distributed file storage system that speaks the S3 protocol. This means apps that talk to S3 work with it without code changes.

> **Why Nginx?** Nginx acts as a reverse proxy sitting in front of Probo. Users hit port 443 (HTTPS) on Nginx, and Nginx forwards the request internally to Probo on port 8080. Port 8080 is only accessible internally on the server — never exposed to the public directly.

---

## Step-by-Step Deployment

### 1. Download the Production Compose File

This downloads Probo's official production Docker Compose file which defines all the services:

```bash
curl -o compose.prod.yaml https://raw.githubusercontent.com/getprobo/probo/main/compose.prod.yaml
```

### 2. Clone the Repository for Config Files

The compose file requires supporting config files (SeaweedFS S3 config, PostgreSQL init scripts). These are not included in the compose file download, so we clone the repo to get them:

```bash
git clone --depth=1 https://github.com/getprobo/probo.git probo-config
```

Copy the required config files into the working directory:

```bash
cp -r probo-config/compose ./compose
```

Verify the files are in place:

```bash
ls compose/ && ls compose/seaweedfs/
```

Expected output should include: `grafana keycloak pebble postgres prometheus seaweedfs tempo`

### 3. Configure PostgreSQL for Trust Authentication

> **Why this is needed:** By default, PostgreSQL's `pg_hba.conf` uses `scram-sha-256` authentication for all network connections. When Probo (running in Docker) tries to connect to PostgreSQL (also in Docker), it connects over the Docker internal network. Without proper authentication configured, PostgreSQL rejects the connection causing Probo to panic and crash.
>
> The fix is to tell PostgreSQL to trust all connections coming from the Docker internal network range (`172.16.0.0/12`).

Create a custom `pg_hba.conf`:

```bash
nano compose/postgres/pg_hba.conf
```

Paste the following:

```
local   all             all                                     trust
host    all             all             127.0.0.1/32            trust
host    all             all             ::1/128                 trust
host    all             all             172.16.0.0/12           trust
local   replication     all                                     trust
host    replication     all             127.0.0.1/32            trust
host    replication     all             ::1/128                 trust
```

Save with `Ctrl+X`, `Y`, `Enter`.

### 4. Update the Compose File

Open the compose file for editing:

```bash
nano compose.prod.yaml
```

**a) Update the PostgreSQL service** to use the custom `pg_hba.conf` and set the password:

Find the `postgres` service and update `environment`, `volumes`, `command`, and `healthcheck` to look like this:

```yaml
postgres:
  image: "postgres:17.4"
  shm_size: "1g"
  command: >
    postgres -c "shared_buffers=4GB"
             -c "max_connections=200"
             -c "log_statement=all"
             -c "hba_file=/etc/postgresql/pg_hba.conf"
  environment:
    POSTGRES_USER: "postgres"
    POSTGRES_PASSWORD: "postgres"
    POSTGRES_DB: "probod"
  volumes:
    - "./compose/postgres:/docker-entrypoint-initdb.d:ro"
    - "./compose/postgres/pg_hba.conf:/etc/postgresql/pg_hba.conf:ro"
    - "postgres-data:/var/lib/postgresql/data:rw"
  healthcheck:
    test: ["CMD-SHELL", "pg_isready -U postgres"]
    interval: 5s
    timeout: 5s
    retries: 10
    start_period: 30s
```

**b) Update SMTP settings** to use environment variables instead of hardcoded placeholder values. Find the SMTP section under the `probo` service and update:

```yaml
SMTP_ADDR: ${SMTP_ADDR}
SMTP_USER: ${SMTP_USER}
SMTP_PASSWORD: ${SMTP_PASSWORD}
SMTP_TLS_REQUIRED: ${SMTP_TLS_REQUIRED}
MAILER_SENDER_NAME: "Probo"
MAILER_SENDER_EMAIL: ${MAILER_SENDER_EMAIL}
```

Save and exit.

### 5. Generate Secrets and Create the .env File

Generate cryptographically secure secrets. These are generated once and stored in the `.env` file:

```bash
export PROBOD_ENCRYPTION_KEY=$(openssl rand -base64 32)
export AUTH_COOKIE_SECRET=$(openssl rand -base64 32)
export AUTH_PASSWORD_PEPPER=$(openssl rand -base64 32)
export TRUST_AUTH_TOKEN_SECRET=$(openssl rand -base64 32)
```

**What each secret does:**
- `PROBOD_ENCRYPTION_KEY` — Master key that encrypts sensitive compliance data at rest in the database
- `AUTH_COOKIE_SECRET` — Signs session cookies so they cannot be tampered with or forged
- `AUTH_PASSWORD_PEPPER` — Added to all passwords before hashing (separate from per-user salts stored in DB). Even if the database is stolen, passwords cannot be cracked without this value
- `TRUST_AUTH_TOKEN_SECRET` — Signs tokens for the Trust Center (public compliance page) authentication

Create the `.env` file:

```bash
cat > .env << EOF
# Required secrets
PROBOD_ENCRYPTION_KEY=${PROBOD_ENCRYPTION_KEY}
AUTH_COOKIE_SECRET=${AUTH_COOKIE_SECRET}
AUTH_PASSWORD_PEPPER=${AUTH_PASSWORD_PEPPER}
TRUST_AUTH_TOKEN_SECRET=${TRUST_AUTH_TOKEN_SECRET}

# Application settings
PROBOD_BASE_URL=https://compliance.internal.stack8s.com
API_ADDR=0.0.0.0:8080
API_CORS_ALLOWED_ORIGINS=https://compliance.internal.stack8s.com

# Email settings (Google Workspace SMTP)
SMTP_ADDR=smtp.gmail.com:587
SMTP_USER=adebo@stack8s.com
SMTP_PASSWORD=YOUR_GOOGLE_APP_PASSWORD
SMTP_TLS_REQUIRED=true
MAILER_SENDER_EMAIL=adebo@stack8s.com
EOF
```

> **Google Workspace SMTP Note:** Regular Gmail passwords won't work for SMTP. You need to generate an **App Password**:
> 1. Go to https://myaccount.google.com
> 2. Enable 2-Step Verification if not already enabled
> 3. Go to https://myaccount.google.com/apppasswords
> 4. Create a new app password named "Probo"
> 5. Copy the 16-character password and remove any spaces before pasting it into the `.env` file

### 6. Start the Services

```bash
docker compose -f compose.prod.yaml up -d
```

Verify all 4 containers are running:

```bash
docker compose -f compose.prod.yaml ps
```

Expected output: `root-chrome-1`, `root-postgres-1` (healthy), `root-probo-1`, `root-seaweedfs-1` all showing `Up`.

Verify Probo is responding:

```bash
curl http://localhost:8080/health
```

Expected output: `{}`

---

## Nginx Reverse Proxy Setup

### Install Nginx

```bash
apt install nginx -y
```

### Create the Site Configuration

```bash
nano /etc/nginx/sites-available/probo
```

Paste the following:

```nginx
server {
    listen 80;
    server_name compliance.internal.stack8s.com;

    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Save and exit.

### Enable the Site

Create a symlink to enable the site:

```bash
ln -s /etc/nginx/sites-available/probo /etc/nginx/sites-enabled/
```

Test the configuration for syntax errors:

```bash
nginx -t
```

Reload Nginx to apply:

```bash
systemctl reload nginx
```

Test that Nginx is forwarding to Probo correctly:

```bash
curl -H "Host: compliance.internal.stack8s.com" http://localhost
```

You should see Probo's HTML response (not the default Nginx page).

---

## SSL Certificate Setup

We use **Let's Encrypt** via Certbot for free, auto-renewing SSL certificates.

> **Why Let's Encrypt?**
> - Free — no cost
> - Trusted by all major browsers — no security warnings
> - Auto-renews every 90 days via a background systemd timer — no manual intervention needed
> - For SOC2, having HTTPS demonstrates that data in transit is encrypted, which is a required control auditors check

### Install Certbot

```bash
apt install certbot python3-certbot-nginx -y
```

### Generate the SSL Certificate

```bash
certbot --nginx -d compliance.internal.stack8s.com
```

Follow the prompts:
- Enter your email address for renewal notifications
- Agree to the Terms of Service
- Certbot will automatically update the Nginx config to add SSL

Certbot will automatically:
- Obtain the certificate
- Update `/etc/nginx/sites-available/probo` to add SSL configuration
- Add an HTTP → HTTPS redirect
- Set up automatic renewal

### Verify HTTPS is Working

```bash
curl https://compliance.internal.stack8s.com/health
```

Expected output: `{}`

---

## Persistence & Auto-start

We use systemd to ensure Probo starts automatically after every reboot.

### Create the Systemd Service

```bash
nano /etc/systemd/system/probo.service
```

Paste the following:

```ini
[Unit]
Description=Probo Compliance Platform
Requires=docker.service
After=docker.service network-online.target
Wants=network-online.target

[Service]
WorkingDirectory=/root
ExecStartPre=/usr/bin/docker compose -f compose.prod.yaml down
ExecStart=/usr/bin/docker compose -f compose.prod.yaml up
ExecStop=/usr/bin/docker compose -f compose.prod.yaml down
Restart=always
RestartSec=30
TimeoutStartSec=120

[Install]
WantedBy=multi-user.target
```

**What each option does:**
- `After=docker.service network-online.target` — ensures Docker and networking are ready before starting Probo
- `ExecStartPre` — cleanly brings down any leftover containers before starting fresh
- `RestartSec=30` — waits 30 seconds before restarting, giving the database time to be ready
- `TimeoutStartSec=120` — allows 2 minutes for all services to fully initialize
- `Restart=always` — automatically restarts if the service crashes

Enable and start the service:

```bash
systemctl daemon-reload
systemctl enable probo
systemctl start probo
```

---

## Fixing the PostgreSQL Password Issue

> **This section documents the most challenging issue we encountered during deployment.**

### The Problem

After every restart, Probo would crash with:

```
panic: cannot migrate database schema: cannot acquire connection: 
failed SASL auth: FATAL: password authentication failed for user "postgres"
```

### Root Cause

PostgreSQL's default `pg_hba.conf` includes this line at the bottom:

```
host all all all scram-sha-256
```

This forces ALL network connections to authenticate with `scram-sha-256`. When Probo (in Docker) connects to PostgreSQL (also in Docker) over the Docker internal network, it gets rejected because:

1. PostgreSQL was initialized without an explicit password set
2. Even though `POSTGRES_PASSWORD=postgres` was in the compose file, this only takes effect on **first initialization of an empty volume**
3. Once the volume existed (even from a previous failed setup), the password was never properly set

### The Fix

The permanent fix was to:

1. Create a custom `pg_hba.conf` that trusts all connections from the Docker internal network range (`172.16.0.0/12`)
2. Mount it into the PostgreSQL container
3. Tell PostgreSQL to use it via the `-c hba_file` command option
4. Wipe the old PostgreSQL volume so it initializes fresh with the correct settings

This means PostgreSQL no longer requires password authentication for internal Docker network connections, eliminating the auth failure completely.

---

## Troubleshooting

### Checking Service Status

```bash
# Check all containers
docker compose -f compose.prod.yaml ps

# Check Probo logs
docker compose -f compose.prod.yaml logs --tail=50 probo

# Check only errors
docker compose -f compose.prod.yaml logs --tail=50 probo | grep -i error

# Check systemd service
systemctl status probo

# Check Nginx
systemctl status nginx
```

### Common Issues and Fixes

**502 Bad Gateway**
- Probo container is not running
- Run `docker compose -f compose.prod.yaml ps` to check
- If missing, run `docker compose -f compose.prod.yaml logs probo` to see why it crashed

**Database auth failure (SQLSTATE 28P01)**
- The `pg_hba.conf` fix should prevent this permanently
- If it recurs, check that the custom `pg_hba.conf` is correctly mounted:
```bash
docker compose -f compose.prod.yaml exec postgres cat /etc/postgresql/pg_hba.conf
```

**Registration failed: internal server error**
- Usually caused by database connection issues
- Check Probo logs for database errors

**OpenTelemetry errors (traces export connection refused)**
- These are harmless — Probo is trying to send monitoring data to a collector that isn't set up
- Does not affect functionality
- Can be silenced by setting `TRACING_ADDR=` (empty) in the compose file

**Site accessible but sidebar shows limited options**
- This is expected behavior — sidebar items appear dynamically based on your organization's configured framework
- Import a SOC2 framework under **Frameworks** to unlock all relevant menu items

### Manual Database Access

```bash
# Connect to the database
docker compose -f compose.prod.yaml exec postgres psql -U postgres -d probod

# List all tables
\dt

# Exit
\q
```

### Backup the Database

```bash
docker compose -f compose.prod.yaml exec postgres pg_dump -U postgres probod > backup_$(date +%Y%m%d).sql
```

### Restore the Database

```bash
docker compose -f compose.prod.yaml exec -T postgres psql -U postgres probod < backup.sql
```

---

## Verification Checklist

Run through these checks to confirm everything is working:

- [ ] All 4 containers running: `docker compose -f compose.prod.yaml ps`
- [ ] Health check passing: `curl https://compliance.internal.stack8s.com/health` returns `{}`
- [ ] HTTPS working in browser: https://compliance.internal.stack8s.com loads without warnings
- [ ] No database errors in logs: `docker compose -f compose.prod.yaml logs --tail=20 probo | grep -i error`
- [ ] Systemd service enabled: `systemctl is-enabled probo` returns `enabled`
- [ ] Nginx running: `systemctl status nginx` shows active
- [ ] SSL certificate valid: Browser shows padlock icon
- [ ] Persistent after reboot: VM reboots and all services come back automatically

---

## Important File Locations

| File | Location | Purpose |
|------|----------|---------|
| Docker Compose | `/root/compose.prod.yaml` | Defines all services |
| Environment variables | `/root/.env` | Secrets and configuration |
| SeaweedFS config | `/root/compose/seaweedfs/s3.json` | S3 storage configuration |
| PostgreSQL init | `/root/compose/postgres/` | Database initialization scripts |
| Custom pg_hba.conf | `/root/compose/postgres/pg_hba.conf` | PostgreSQL authentication config |
| Nginx site config | `/etc/nginx/sites-available/probo` | Reverse proxy configuration |
| SSL certificates | `/etc/letsencrypt/live/compliance.internal.stack8s.com/` | Let's Encrypt certificates |
| Systemd service | `/etc/systemd/system/probo.service` | Auto-start configuration |

---

*Deployed on Ubuntu 22.04 LTS | Probo v0.130.3 | February 2026*
