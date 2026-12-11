# Setup

## Environment requirements

- Ansible Automation Platform 2.6 or later (Platform Gateway authentication).
- **RHEL 8 or RHEL 9** on every app and db host (Percona Server 8.0 does
  not support RHEL 10).
- Network path from AAP to every managed host for SSH, HTTP health checks,
  and MySQL administration.

## Deployment modes

| Mode | `demo_manage_infrastructure` | What CasC creates | Target host state |
|---|---|---|---|
| Lab / dev (default) | `true` | Scenario + lab setup/teardown | BYO RHEL VMs; Ansible installs nginx/PHP-FPM/Percona |
| Customer / PoC | `false` | Scenario + preflight only | Stack already installed |

## Supporting dependencies

| Dependency | Lab mode (`true`) | Customer mode (`false`) |
|---|---|---|
| nginx, PHP-FPM | Installed by `Setup - Install Nginx PHP` | Pre-existing |
| Percona Server (db companion) | Installed by `Setup - Install DB Companions` | Pre-existing |
| `mysql_config_editor` login-path under `/root/.mylogin.cnf` for `appstack_login_path_user` | Created by `Setup - Configure Login Path` | Pre-existing |
| `/health` HTTP endpoint | Deployed with lab nginx config | Pre-existing |
| RHEL base OS, SSH, sudo | Operator provides BYO VMs | Operator provides |

## Lab topology (four BYO VMs)

Fill **`appstack_hosts.pa.ext`** in `demo_variables.yml` (leave other
site/vertical slots as `CHANGE_ME_*` until needed):

| Inventory group | Count | Role |
|---|---|---|
| `pa_ext_app` | 2 | nginx + PHP-FPM |
| `pa_ext_db` | 2 | Percona Server companions (circular async replication) |

Always launch lab setup with `target_site=pa` and `target_vertical=ext`.

`appstack_hosts` is the single source of truth. CasC creates the Controller
inventory from it; `inventory.yml` is generated for local CLI runs (do not
edit it by hand).

## Configuration checklist

| # | Item | Where | Mode |
|---|---|---|---|
| 1 | ADM account username | `demo_variables.yml` | Always |
| 2 | AAP hostname / SCM URL | `demo_variables.yml` | Always |
| 3 | ADM password (**default**) or SSH private key | `vault.yml` (`vault_adm_password` or `vault_adm_ssh_private_key`) | Always |
| 4 | DB root / repl / login-path passwords (Percona `validate_password` MEDIUM: length >= 8, mixed case, digit, special char) | `vault.yml` | Lab only |
| 5 | `demo_manage_infrastructure` | `demo_variables.yml` | Always |
| 6 | Host FQDNs (`appstack_hosts`, lab needs `pa.ext`) | `demo_variables.yml` | Always |
| 7 | Health-check path | `appstack_health_check_path` (default `/health`) | Always |
| 8 | DB companion systemd unit (INT / EXT) | `appstack_int_db_service_name`, `appstack_ext_db_service_name` | Always (default `mysqld`) |
| 9 | MySQL account for `mysql` / `mysqladmin` | `appstack_login_path_user` (not `adm_username`) | Always |
| 10 | Login-path name overrides (optional) | `appstack_login_path_by_host` (FQDN → name; empty = hostname convention) | Always |
| 11 | MySQL client socket | `appstack_mysql_socket` (environment default) and optional `appstack_mysql_socket_by_host` (DB FQDN → path; empty = the default) | Always |

## Installing dependencies

```bash
ansible-galaxy collection install -r collections/requirements.yml -p collections
```

## Configuring the artifact

```bash
cp ansible.cfg.example ansible.cfg
cp vault.yml.example vault.yml
cp group_vars/all/demo_variables.yml.example group_vars/all/demo_variables.yml

# Edit vault.yml (Controller + ADM password by default; optionally ADM
# SSH key instead; lab also needs DB passwords), then encrypt it:
ansible-vault encrypt vault.yml

# Edit demo_variables.yml: aap_hostname, demo_project_scm_url, adm_username,
# appstack_login_path_user (MySQL account, not the SSH user),
# demo_manage_infrastructure, appstack_hosts (lab: fill pa.ext FQDNs), and
# appstack_int_db_service_name / appstack_ext_db_service_name when INT and
# EXT use different MySQL systemd units, appstack_login_path_by_host
# when login-path names are non-standard, and appstack_mysql_socket
# (plus appstack_mysql_socket_by_host) when the Unix socket is not
# /var/lib/mysql/mysql.sock.
# inventory.yml is generated from appstack_hosts by aap_config.yml (or
# playbooks/generate_local_inventory.yml) -- do not edit it by hand.

# Optional: regenerate local inventory.yml before any CLI run that needs -i
ansible-playbook playbooks/generate_local_inventory.yml
```

ADM Machine credential: set **one** of `vault_adm_password` (default) or
`vault_adm_ssh_private_key` in `vault.yml`. CasC omits the unset field so
the Controller credential receives only the chosen auth method. NOPASSWD
sudo is still expected for privilege escalation.

**Gitignore reminder:** `vault.yml` and `demo_variables.yml` never reach
AAP execution nodes. Secrets and config used by job templates must be
delivered either as AAP Credentials (ADM Machine credential above) or as
job template `extra_vars` baked at CasC-apply time (lab DB passwords and
scenario flags in `job_templates*.yml`).

Customer/PoC note: when `demo_manage_infrastructure` is `false`, omit the
`[LAB/DEV ONLY]` vault secrets; CasC will not publish setup/teardown
templates. `aap_config.yml` does not fail if those three keys are still
`CHANGE_ME` or omitted. Lab setup is different: fill them and re-run
`aap_config.yml` before `WF - Lab Environment Setup`, because that apply
copies the passwords into the Setup job templates.

## Applying Configuration as Code

```bash
ansible-playbook playbooks/aap_config.yml --vault-id @prompt
```

## Lab environment bring-up

```bash
ansible-playbook playbooks/setup/01_host_prep.yml -i inventory.yml \
  -e target_site=pa -e target_vertical=ext --vault-id @prompt
ansible-playbook playbooks/setup/02_install_nginx_php.yml -i inventory.yml \
  -e target_site=pa -e target_vertical=ext --vault-id @prompt
ansible-playbook playbooks/setup/03_install_db_companions.yml -i inventory.yml \
  -e target_site=pa -e target_vertical=ext --vault-id @prompt
ansible-playbook playbooks/setup/04_configure_login_path.yml -i inventory.yml \
  -e target_site=pa -e target_vertical=ext --vault-id @prompt
```

Or launch **WF - Lab Environment Setup** from the Controller UI.

## Resetting / tearing down AAP objects

```bash
ansible-playbook playbooks/aap_cleanup.yml -e demo_cleanup_confirm=true --vault-id @prompt
```
