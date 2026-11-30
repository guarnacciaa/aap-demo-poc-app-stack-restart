# Testing log

Tracks testing progress for this demo. Update after each session. For procedural verification steps, see [verification.md](verification.md).

**Status values:** `Not tested` · `Pass` · `Partial` · `Fail` · `Blocked`

## Status summary

### Entry playbooks

| Component | Status | Last tested | Notes |
|---|---|---|---|
| CasC apply (`aap_config.yml`) | Pass | 2026-11-11 | Includes Project pre-sync before JT create |
| CasC cleanup (`aap_cleanup.yml`) | Pass | 2026-11-11 | |
| Smoke test (`verify.yml`) | Pass | 2026-11-11 | |

### Roles

| Component | Status | Last tested | Notes |
|---|---|---|---|
| `app_stack_restart` | Pass | 2026-11-11 | Via Vertical Application Stack Restart #355 |
| `db_companion_restart` | Pass | 2026-11-11 | Via Vertical Application Stack Restart #355 |
| `appstack_host_prep` | Pass | 2026-11-11 | Setup - Host Prep #297 |
| `appstack_nginx_php` | Pass | 2026-11-11 | Setup - Install Nginx PHP #299 |
| `appstack_percona_companion` | Pass | 2026-11-11 | Setup - Install DB Companions #320 |
| `appstack_login_path` | Pass | 2026-11-11 | Setup - Configure Login Path #329 |

### Inventories

| Component | Status | Last tested | Notes |
|---|---|---|---|
| `appstack_hosts` → CasC hosts/groups + generated `inventory.yml` | Pass | 2026-11-11 | Lab `pa.ext`: 2 app + 2 db |

### Job templates

| Component | Status | Last tested | Notes |
|---|---|---|---|
| Vertical Application Stack Restart | Pass | 2026-11-11 | #355 Success |
| Healthcheck - Vertical Application Stack | Pass | 2026-11-11 | #353 Success |
| Preflight - Connectivity | Pass | 2026-11-11 | #290 Success |
| Preflight - Credentials and Sudo | Pass | 2026-11-11 | #292 Success |
| Preflight - MySQL Login Path | Pass | 2026-11-11 | |
| Setup - Host Prep | Pass | 2026-11-11 | #297 Success |
| Setup - Install Nginx PHP | Pass | 2026-11-11 | #299 Success |
| Setup - Install DB Companions | Pass | 2026-11-11 | #320 Success |
| Setup - Configure Login Path | Pass | 2026-11-11 | #329 Success |
| Teardown - DB | Pass | 2026-11-11 | #307 / #314 Success |
| Teardown - App | Pass | 2026-11-11 | |
| Teardown - Host Prep | Pass | 2026-11-11 | |

### Workflows

| Component | Status | Last tested | Notes |
|---|---|---|---|
| WF - Vertical Application Stack Restart | Pass | 2026-11-11 | |
| WF - Preflight Checks | Pass | 2026-11-11 | |
| WF - Lab Environment Setup | Pass | 2026-11-11 | |
| WF - Lab Environment Teardown | Pass | 2026-11-11 | |

## Open issues

- None
