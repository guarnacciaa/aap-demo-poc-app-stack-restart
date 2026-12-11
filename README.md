![Status](https://img.shields.io/badge/Status-Ready-brightgreen)
![Red Hat AAP](https://img.shields.io/badge/AAP-2.6+-red)
![CasC](https://img.shields.io/badge/CasC-infra.aap__configuration-blue)
![Percona Server](https://img.shields.io/badge/Percona%20Server-8.0-blue)

# PoC: Vertical Application Stack Restart

Proof of Concept artifact automating a controlled, no-downtime
restart of a vertical application stack -- nginx and PHP-FPM on an
application host, together with its paired Percona Server database
companion -- orchestrated end to end from Ansible Automation Platform.

> Fill `appstack_hosts` and the
> [configuration checklist](docs/setup.md#configuration-checklist)
> (ADM username, MySQL login-path account, and related variables) in `demo_variables.yml` before any
> live run.

## How to run the demo

| Phase | What happens | Reference |
|---|---|---|
| 1. Configure | Copy `.example` files, fill in real values, apply CasC | [Quick start](#quick-start) |
| 2. Lab setup (optional) | Launch `WF - Lab Environment Setup` when `demo_manage_infrastructure=true` | [docs/setup.md](docs/setup.md) |
| 3. Validate environment | Launch `WF - Preflight Checks` | [docs/procedures.md](docs/procedures.md) |
| 4. Restart | Launch `WF - Vertical Application Stack Restart`, approve the gate | [docs/procedures.md](docs/procedures.md) |
| 5. Verify | Launch `Healthcheck - Vertical Application Stack` (or `playbooks/verify.yml`) | [docs/procedures.md](docs/procedures.md#healthcheck-before-and-after-operations) |

```bash
# 1. Install collections
ansible-galaxy collection install -r collections/requirements.yml -p collections

# 2. Configure secrets and variables (see docs/setup.md for full detail)
cp vault.yml.example vault.yml && ansible-vault encrypt vault.yml
cp group_vars/all/demo_variables.yml.example group_vars/all/demo_variables.yml

# 3. Apply Configuration as Code
ansible-playbook playbooks/aap_config.yml --vault-id @prompt
```

Then, from the Controller UI: launch **WF - Preflight Checks**, then
**WF - Vertical Application Stack Restart**, selecting the target site
(PA/PB) and vertical (EXT/INT) on each.

## Quick start

See the commands above and the full walkthrough in [docs/setup.md](docs/setup.md).

## Deployment modes

| Mode | Flag | CasC publishes | Target hosts |
|---|---|---|---|
| Lab / dev (default) | `demo_manage_infrastructure: true` | Scenario + lab setup/teardown | 4 BYO RHEL 8/9 VMs (`appstack_hosts.pa.ext`); Ansible installs nginx/PHP-FPM/Percona |
| Customer / PoC | `demo_manage_infrastructure: false` | Scenario + preflight only | Pre-existing stack (`appstack_hosts` FQDNs) |

**RHEL note:** Percona Server 8.0 supports RHEL 8 and RHEL 9 only -- not RHEL 10.

## Scenario overview

The application and database components of each "vertical" are managed as
a single logical stack and restarted together, one pair at a time:

1. Stop `mysqld` cleanly on the paired DB host.
2. Trigger an asynchronous (fire-and-forget) OS reboot of the DB host,
   immediately followed by an asynchronous OS reboot of the app host --
   both tiers reboot via a full OS reboot. These scenarios simulate a
   restart performed after an OS patching activity. This departs from the
   narrower official Percona documentation on restarting a cluster node,
   which only requires a `mysqld` service bounce ("shut down MySQL and
   restart it" --
   [Restart the cluster nodes](https://docs.percona.com/percona-xtradb-cluster/8.0/restarting-nodes.html));
   that guidance covers a routine config-change/upgrade restart, not a
   patching drill. Operators may later choose a service-only restart on
   the DB host instead of a full OS reboot.
3. Wait for the DB host to come back, ensure `mysqld` is running, and
   validate replication (`Replica_IO_Running`/`Replica_SQL_Running` both
   `Yes`). Both hosts' reboots proceed **concurrently** in the background
   to minimize service restoration time.
4. Wait for the app host to come back, ensure PHP-FPM then nginx are
   running, and confirm the local `/health` endpoint returns HTTP 200
   before moving to the next pair.

A single manual approval gate precedes the whole run (per the
documented governance preference), not a gate per pair or per site. The run
stops immediately if any pair fails validation, rather than continuing
against further pairs.

**Out of scope for this artifact**: upstream load balancing, other
middleware components (caches, ESB, and similar), and Galera/XtraDB
Cluster quorum-aware master restart logic.


## Architecture

```mermaid
flowchart TB
    subgraph AAP["Ansible Automation Platform"]
        WF["WF - Vertical Application Stack Restart"]
        AP["Approve Vertical Stack Restart (gate)"]
        JT["Vertical Application Stack Restart (Job Template)"]
        WF --> AP --> JT
    end

    subgraph Pair["One app/db pair (serial: 1)"]
        direction LR
        APP["App host\nnginx + PHP-FPM"]
        DB["DB host\nPercona Server (replica)"]
    end

    JT -- "1. stop mysqld (delegate_to)" --> DB
    JT -- "2. trigger OS reboot, async (delegate_to)" --> DB
    JT -- "3. trigger OS reboot, async" --> APP
    JT -- "4. wait + verify replication (delegate_to)" --> DB
    JT -- "5. wait + verify services + health check" --> APP
```

Steps 2 and 3 fire both hosts' OS reboots fire-and-forget, back to back,
so they proceed concurrently in the background; steps 4 and 5 then wait
on each host and validate it independently. Total downtime for the pair
is therefore roughly the slower of the two hosts' reboot times, not the
sum of the app and DB operations.

## Repository structure

| Path | Purpose |
|---|---|
| `group_vars/all/demo_variables.yml.example` | Includes `appstack_hosts` (single source of truth for FQDNs) |
| `inventory.yml` | Generated local inventory (gitignored); do not edit by hand |
| `group_vars/all/` | CasC including `*_infra.yml` lab templates |

| `playbooks/aap_config.yml` / `aap_cleanup.yml` | Apply / remove this artifact's AAP objects |
| `playbooks/setup/` | Ordered lab install playbooks (`01_` … `04_`) |
| `playbooks/teardown/` | Ordered lab uninstall playbooks |
| `playbooks/demo/vertical_stack_restart.yml` | Main scenario playbook |
| `playbooks/verify.yml` | Post-run / post-CasC smoke test |
| `playbooks/preflight/` | Read-only environment checks, run on demand |
| `roles/` | Restart roles plus lab setup roles |
| `docs/` | Setup, procedures, verification, testing log |

## Prerequisites

| Collection | Tier | Why |
|---|---|---|
| `infra.aap_configuration` | Validated | Configuration as Code for AAP objects |
| `ansible.controller` | Certified | `aap_cleanup.yml` deletes and the organization-deletion guard lookup |
| `ansible.mysql` | Certified | Referenced for MySQL/Percona module reference; actual DB checks use the CLI directly -- see `roles/db_companion_restart/tasks/verify_replication.yml` for why |
| `ansible.posix` | Certified | Service-state and host primitives |

- AAP 2.6 or later.
- RHEL 8 or 9 on target hosts. Lab mode installs nginx, PHP-FPM, and
  Percona Server; customer mode expects them already running with a working
  `mysql_config_editor` login-path.

## Step-by-step deployment

See [docs/setup.md](docs/setup.md) for the full walkthrough, including the
list of open items pending operator confirmation.

## Running the demo

See [docs/procedures.md](docs/procedures.md).

## Job templates and workflows

| Name | Type | Mode | Purpose |
|---|---|---|---|
| Vertical Application Stack Restart | Job Template | Always | Main scenario playbook |
| Healthcheck - Vertical Application Stack | Job Template | Always | App/DB steady-state check (before or after ops) |
| Preflight - Connectivity | Job Template | Always | SSH reachability to app/db hosts |
| Preflight - Credentials and Sudo | Job Template | Always | ADM account auth + NOPASSWD sudo |
| Preflight - MySQL Login Path | Job Template | Always | `mysqladmin --login-path` reachability |
| Setup - Host Prep / Install Nginx PHP / Install DB Companions / Configure Login Path | Job Template | Lab | Lab environment bring-up |
| Teardown - App / DB / Host Prep | Job Template | Lab | Lab uninstall |
| WF - Vertical Application Stack Restart | Workflow | Always | Approval gate -> main scenario |
| WF - Preflight Checks | Workflow | Always | All three preflight checks in parallel |
| WF - Lab Environment Setup | Workflow | Lab | Ordered setup chain |
| WF - Lab Environment Teardown | Workflow | Lab | Ordered teardown chain |

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `aap_config.yml` fails with "returned 2 items, expected 1" | A CasC object name collides with another artifact's object of the same name | Re-check every `*_name`/`*_credential_name` value and make sure each is unique to this artifact |
| `vertical_stack_restart.yml` fails resolving `{{ target_site }}_{{ target_vertical }}_app` | `target_site`/`target_vertical` not passed as extra_vars | Launch via the job template's survey, or pass `-e target_site=pa -e target_vertical=ext` on the CLI |
| `Setup - Install DB Companions` fails with `ERROR 1045` on the replication-user task | Root password never applied; often a weak vault password rejected by Percona `validate_password` (ERROR 1819), previously masked by a soft-fail set-password task | Set `vault_appstack_db_*_password` to a MEDIUM-policy value (e.g. `RedHat123!`), re-apply CasC so Setup JT `extra_vars` update, wipe/reinstall Percona on the companions (or clear `/var/lib/mysql`), then re-run Setup 03 |
| `Setup - Install DB Companions` stuck on `Replica_IO_Running: Connecting` | MySQL 8 `caching_sha2_password` without public key, firewall/bind-address, or peer `repl` user not ready yet | Ensure Setup 01 opened 3306; role now sets `bind-address=0.0.0.0`, `GET_SOURCE_PUBLIC_KEY=1`, and a short connect retry — re-run Setup 03 after project sync |
| `Setup - Install DB Companions` fails with "no temporary password found" | Leftover `/var/lib/mysql` after a failed/partial install; reinstall did not re-init root | Run `playbooks/teardown/02_teardown_db.yml` with `demo_teardown_confirm=true` (wipes datadir + log), then re-run Setup 03 |
| `Setup - Install DB Companions` fails set-root-password with `ERROR 1819` | Vault DB password does not meet Percona 8 `validate_password` MEDIUM policy | Use length >= 8 with mixed case, a digit, and a special character |
| `Setup - Configure Login Path` hangs or times out on Write the root login-path | `mysql_config_editor --password` reads `/dev/tty`, so shell pipes/`expect` under AAP never see the prompt | Sync project (role now uses `ansible.builtin.expect` + `python3-pexpect` so the child gets a controlling TTY), re-run Setup 04 |
| `Access denied for user 'root'@'localhost' (using password: NO)` | `mysql` did not read `/root/.mylogin.cnf`. The client ran as the SSH user, or that file has no password for `appstack_login_path_user` | MySQL tasks become `root` and pass `--user`. Re-sync the project, set `appstack_login_path_user`, re-run `aap_config.yml`, then re-run the job. In lab, re-run Setup - Configure Login Path so the file is written under `/root` |
| `db_companion_restart` fails on `mysqladmin --login-path=...` | Login-path missing or misnamed in `/root/.mylogin.cnf` | As root, confirm `mysql_config_editor list` shows a login-path matching the hostname minus its trailing number, and that `appstack_login_path_user` is the MySQL account stored there |
| `mysqladmin` / `mysql` fails with `Can't connect to local MySQL server through socket` | The client picked up a `[client]` socket from the host `my.cnf` (or a login-path) that is not the socket `mysqld` is listening on | Set `appstack_mysql_socket` (or `appstack_mysql_socket_by_host` for one DB FQDN) to the socket that exists on the host, re-run `aap_config.yml`, then re-run the job. Every client call passes `--socket` so the host `my.cnf` cannot override it |
| Replication assertion fails after restart | DB host took longer than `db_check_retries x db_check_delay` to catch up after rebooting | Increase `db_check_retries`/`db_check_delay` in `roles/db_companion_restart/defaults/main.yml` |
| `wait_for_connection` times out after the DB host's reboot trigger | DB host took longer than `db_reboot_timeout` to come back, or the reboot trigger never fired | Increase `db_reboot_timeout` in `roles/db_companion_restart/defaults/main.yml`; confirm the ADM account can run `shutdown -r now` with sudo |
| `wait_for_connection` times out after the app host's reboot trigger | App host took longer than `appstack_reboot_timeout` to come back, or the reboot trigger never fired | Increase `appstack_reboot_timeout` in `roles/app_stack_restart/defaults/main.yml`; confirm the ADM account can run `shutdown -r now` with sudo |

## Reset / teardown

```bash
ansible-playbook playbooks/aap_cleanup.yml -e demo_cleanup_confirm=true --vault-id @prompt
```

## References

- PoC scope document (Ansible Automation Platform Proof
  of Concept, Use Case 2 -- Vertical Application Stack Restart).
- `knowledge/best-practices/` and the workbench LLM Wiki, consulted while
  building this artifact (host configuration, Configuration as Code,
  workflow template, and job template patterns).
