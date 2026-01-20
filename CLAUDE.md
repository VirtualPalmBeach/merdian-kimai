# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

**On initialization:** Do not read README.md or search for Cursor/Copilot rules. This file is the single source of truth for this repository.

## Table of Contents

- [Commands](#commands)
- [Diagnostic Discipline](#diagnostic-discipline)
- [Environment Variables](#environment-variables)
- [Stack](#stack)
- [Database](#database)
- [Project Structure](#project-structure)
- [Integration Architecture](#integration-architecture)
- [API](#api)
- [Service Management](#service-management)
- [Key Files](#key-files)
- [Upgrade Procedure](#upgrade-procedure)
- [Backups](#backups)
- [Monitoring](#monitoring)

## Commands

**Required:** PHP 8.1+, Composer 2.x

```bash
bin/console kimai:version              # Check Kimai version
bin/console cache:clear                # Clear Symfony cache
bin/console cache:warmup               # Warm cache after changes
bin/console doctrine:migrations:status # Check migration status
bin/console doctrine:migrations:migrate # Run pending migrations
bin/console lint:container             # Validate service container
composer install --no-dev --optimize-autoloader  # Install production deps
```

**Service management:**
```bash
sudo systemctl restart php8.1-fpm      # Restart PHP-FPM (applies code changes)
sudo systemctl status php8.1-fpm       # Check PHP-FPM status
sudo systemctl restart nginx           # Restart nginx if needed
```

**Prohibited:** Never run `composer update` without explicit direction. Updates should follow the upgrade procedure.

## Diagnostic Discipline

When a task involves investigating, verifying, or diagnosing system behavior—observe and report only. Do not modify data, patch code, or take corrective action unless explicitly instructed. Altering state during diagnostic work can invalidate the investigation and mask the actual system behavior. If you identify a problem, report it and wait for direction.

## Environment Variables

Configuration in `/srv/kimai/.env`:

```bash
DATABASE_URL                    # MariaDB connection string
APP_ENV                         # Environment (prod)
APP_SECRET                      # Symfony secret key
MAILER_URL                      # Email configuration
MAILER_FROM                     # Default sender address
TRUSTED_HOSTS                   # Allowed hostnames (kimai.selah.pro)
CORS_ALLOW_ORIGIN               # CORS origins for API access
```

**Current database connection:**
```
mysql://kimai_admin:<password>@127.0.0.1:3306/kimai_db?charset=utf8mb4&serverVersion=10.6
```

## Stack

- Kimai 2.46.0 (Time Tracking)
- Symfony 6.4.x (PHP Framework)
- MariaDB 10.6 (Database)
- PHP 8.1.2 (Runtime)
- nginx (Web Server)
- PHP-FPM (Process Manager)

## Database

**Server:** vae-chapel (192.168.5.215)
**Port:** 3306
**Database:** kimai_db
**User:** kimai_admin

### Network Configuration

**Bind address:** `0.0.0.0` (all interfaces)
**Config file:** `/etc/mysql/mariadb.conf.d/50-server.cnf`

MariaDB listens on all interfaces to support:
- Local connections (127.0.0.1) — Kimai application, Meridian Provisioner
- Remote connections (192.168.5.x) — Grafana on webthree

### User Grants

| User | Host | Privileges |
|------|------|------------|
| kimai_admin | localhost | Full access |
| kimai_admin | 192.168.5.76 | SELECT only (Grafana) |

### Key Tables

| Table | Purpose |
|-------|---------|
| `kimai2_timesheet` | Time entries (start, end, duration) |
| `kimai2_projects` | Project definitions |
| `kimai2_customers` | Customer/workspace containers |
| `kimai2_users` | User accounts |
| `kimai2_activities` | Activity types |
| `kimai2_access_token` | API tokens for integrations |

## Project Structure

```
/srv/kimai/
├── .env                    # Environment configuration
├── bin/console             # Symfony CLI
├── config/                 # Symfony configuration
│   └── packages/
│       ├── doctrine.yaml   # Database config
│       └── kimai.yaml      # Kimai settings
├── public/                 # Web root (nginx points here)
├── src/                    # Application source
├── templates/              # Twig templates
├── translations/           # i18n files
├── var/
│   ├── cache/              # Symfony cache
│   └── log/                # Application logs
└── vendor/                 # Composer dependencies
```

## Integration Architecture

Kimai integrates with Plane (project management) via the Meridian system for time tracking.

### Components

| Component | Location | Connection Method |
|-----------|----------|-------------------|
| **Kimai** | /srv/kimai | Direct MariaDB |
| **Atlas** | /srv/plane/meridian/atlas | Kimai REST API |
| **Provisioner** | /srv/plane/meridian/provisioner | Direct MariaDB |

### Data Flow

```
Plane Frontend (Time Entry Modal)
        │
        ▼
Atlas Service (FastAPI on 127.0.0.1:8500)
        │
        ├──► PostgreSQL (Plane DB) — User/Project lookup
        │
        └──► Kimai REST API — Time entry submission
                │
                ▼
        MariaDB (kimai_db)
```

### Authentication Flow

1. Provisioner creates Kimai user account
2. Provisioner generates API token → `kimai2_access_token`
3. Atlas uses token for Bearer auth in API calls
4. Token name: "Atlas Integration"

### Service Account

- User: `SAdmin` (plane@selah.group, user_id=2)
- Purpose: Integration operations
- Token: Stored in `kimai2_access_token`

## API

**Base URL:** `https://kimai.selah.pro/api`

### Authentication

Bearer token in Authorization header:
```
Authorization: Bearer <api_token>
```

### Key Endpoints

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | /api/ping | Health check |
| GET | /api/timesheets | List time entries |
| POST | /api/timesheets | Create time entry |
| GET | /api/projects | List projects |
| GET | /api/activities | List activities |
| GET | /api/customers | List customers |

### Timesheet Entry Format

```json
{
  "project": 1,
  "activity": 1,
  "begin": "2026-01-20T09:00:00-0600",
  "end": "2026-01-20T17:00:00-0600",
  "description": "Task description"
}
```

## Service Management

### Systemd Services

| Service | Purpose | Status |
|---------|---------|--------|
| `php8.1-fpm` | PHP process manager | Required |
| `nginx` | Web server | Required |
| `mariadb` | Database | Required |
| `atlas.service` | Plane→Kimai bridge | Integration |

### Health Checks

```bash
# Check Kimai version
bin/console kimai:version

# Validate container
bin/console lint:container

# Test database connection
mysql -u kimai_admin -p -h 127.0.0.1 kimai_db -e "SELECT COUNT(*) FROM kimai2_users;"

# Test API
curl -s https://kimai.selah.pro/api/ping
```

## Key Files

| File | Purpose |
|------|---------|
| `/srv/kimai/.env` | Environment configuration |
| `/srv/kimai/config/packages/kimai.yaml` | Kimai settings |
| `/srv/kimai/config/packages/doctrine.yaml` | Database configuration |
| `/etc/mysql/mariadb.conf.d/50-server.cnf` | MariaDB bind address |
| `/etc/nginx/sites-available/kimai.selah.pro` | nginx vhost |
| `/etc/systemd/system/atlas.service` | Atlas integration service |
| `/srv/plane/meridian/atlas/.env` | Atlas configuration |
| `/srv/plane/meridian/provisioner/.env` | Provisioner configuration |

## Upgrade Procedure

**Reference:** VEC26X1-79 upgrade documentation

1. Create backups (database + files)
   ```bash
   mysqldump -u kimai_admin -p kimai_db > /var/backups/kimai/kimai_db_backup_$(date +%Y%m%d_%H%M%S).sql
   tar -czf /var/backups/kimai/kimai_files_backup_$(date +%Y%m%d_%H%M%S).tar.gz /srv/kimai
   ```

2. Fetch upstream tags
   ```bash
   git fetch upstream --tags
   ```

3. Create upgrade branch
   ```bash
   git checkout -b upgrade-X.XX.X X.XX.X
   ```

4. Install dependencies
   ```bash
   composer install --no-dev --optimize-autoloader
   ```

5. Run migrations
   ```bash
   bin/console doctrine:migrations:migrate --no-interaction
   ```

6. Clear and warm cache
   ```bash
   bin/console cache:clear && bin/console cache:warmup
   ```

7. Fix permissions
   ```bash
   chown -R design:design /srv/kimai/var
   ```

8. Restart PHP-FPM
   ```bash
   sudo systemctl restart php8.1-fpm
   ```

9. Validate
   ```bash
   bin/console kimai:version
   bin/console lint:container
   ```

## Backups

**Schedule:** Daily at 02:30 via systemd timer
**Location:** `/mnt/nas/minio/meridian-backups/mariadb/`
**Retention:** 7 days

### Manual Backup

```bash
/home/design/Desktop/backUp-scripts/backup-mariadb.sh
```

### Verify Backups

```bash
ls -lh /mnt/nas/minio/meridian-backups/mariadb/ | tail -5
```

### Restore

```bash
gunzip -c /mnt/nas/minio/meridian-backups/mariadb/kimai_db_YYYYMMDD_HHMMSS.sql.gz | mysql -u kimai_admin -p kimai_db
```

**Full documentation:** [Database Backup Configuration](/home/design/Documents/Infra/app-servers/chapel-PROD/Canon/Backups/Database%20Backup%20Configuration.md)

## Monitoring

### Grafana Integration

**Data Source:** MySQL on vae-chapel
- Host: 192.168.5.215:3306
- Database: kimai_db
- User: kimai_admin (SELECT only from 192.168.5.76)

**Dashboard:** Grafana on webthree (192.168.5.76)
- URL: https://grafana.selah.pro

### Sample Queries

**Hours by project (last 30 days):**
```sql
SELECT
  p.name as project,
  SUM(t.duration) / 3600 as hours
FROM kimai2_timesheet t
JOIN kimai2_projects p ON t.project_id = p.id
WHERE t.start_time >= DATE_SUB(CURDATE(), INTERVAL 30 DAY)
GROUP BY p.id
ORDER BY hours DESC
```

**Daily time entries:**
```sql
SELECT
  DATE(start_time) as date,
  SUM(duration) / 3600 as hours
FROM kimai2_timesheet
WHERE start_time >= DATE_SUB(CURDATE(), INTERVAL 30 DAY)
GROUP BY DATE(start_time)
ORDER BY date
```

---

## Related Documentation

- [REV2601-24 - MariaDB Remote Access for Grafana](/home/design/Documents/Infra/app-servers/chapel-PROD/Canon/MariaDB/REV2601-24%20-%20MariaDB%20Remote%20Access%20for%20Grafana.md)
- [VEC26X1-79 - Kimai Upgrade v2.44.0 to v2.46.0](/home/design/Documents/Infra/app-servers/chapel-PROD/Canon/KimAI/VEC26X1-79%20-%20KimAI%20upgrade%20v2.44.0%20to%202.46.0%20prod%20success.md)
- [Meridian Operations Runbook](/home/design/Documents/Infra/app-servers/chapel-dev/Workspace%20-%20Atlas/Project%20-%20Vector/Meridian/Manifest/Canon/Meridian%20Operations%20Runbook.md)

---

*Document created: 2026-01-20 | vae-chapel production environment*
