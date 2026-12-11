# Verification

## Automated check: `playbooks/verify.yml`

Run after `aap_config.yml` or after a `vertical_stack_restart.yml` run:

```bash
# If appstack_hosts changed since the last CasC apply, regenerate first:
ansible-playbook playbooks/generate_local_inventory.yml

ansible-playbook playbooks/verify.yml \
  -i inventory.yml -e target_site=pa -e target_vertical=ext --vault-id @prompt
```

A passing run asserts, for the selected site/vertical:

- `nginx` and `php-fpm` are `running` on every app host (`service_facts`).
- The local application health endpoint (`/health`) returns HTTP 200.
- `mysqld` is `running` on every db host.
- `SHOW REPLICA STATUS` reports `Replica_IO_Running: Yes` and
  `Replica_SQL_Running: Yes`. The client runs as root and passes
  `--user` (`appstack_login_path_user`, the MySQL account, not the SSH user)
  so it reads `/root/.mylogin.cnf`.

## Restart methodology: full OS reboot on both tiers

Both tiers are restarted via a full OS reboot, matching the
literal instruction ("Riavvio dei server..."):

- **App host**: no authoritative documentation governs nginx/PHP-FPM
  restart semantics, so there is nothing to prefer over a full OS reboot
  instruction for this tier.
- **DB host**: this scenario simulates a restart performed after an OS
  patching activity, so the DB host is also genuinely rebooted at the OS
  level, not only service-bounced. This is a deliberate departure from
  the official Percona documentation on restarting a cluster node, which
  only requires a `mysqld` service bounce: "To restart a cluster node,
  shut down MySQL and restart it [...] the node should synchronize using
  IST"
  ([Restart the cluster nodes](https://docs.percona.com/percona-xtradb-cluster/8.0/restarting-nodes.html)).
  That guidance covers a routine config-change/upgrade restart, not a
  patching drill. Provisional: provisional; operators
  may still choose a service-only restart on the DB host instead.

## Terminology note: `SHOW SLAVE STATUS` vs `SHOW REPLICA STATUS`

MySQL 8.0.22+ introduced `SHOW REPLICA STATUS` / `Replica_IO_Running` /
`Replica_SQL_Running`, deprecating the legacy `SHOW SLAVE STATUS` /
`Slave_IO_Running` / `Slave_SQL_Running` form
([MySQL 8.0 Reference Manual](https://dev.mysql.com/doc/refman/8.0/en/show-replica-status.html)).
This artifact uses the modern, documented terminology throughout, even
though some environments still use the legacy form -- per the
preference for better-documented procedures
over their indicative, as-given commands.

## Manual checks

| Check | Command | Expected output |
|---|---|---|
| App service state | `systemctl status nginx php-fpm` on the app host | Both `active (running)` |
| App health endpoint | `curl -f http://localhost/health` on the app host | HTTP 200 |
| DB service state | `systemctl status mysqld` on the db host | `active (running)` |
| Replication health | `mysql --login-path=<host-minus-number> --user=<appstack_login_path_user> --socket=<appstack_mysql_socket> -e "SHOW REPLICA STATUS\G"` as root on the db host | `Replica_IO_Running: Yes`, `Replica_SQL_Running: Yes` |
| Login path reachability | `mysqladmin --login-path=<host-minus-number> --user=<appstack_login_path_user> --socket=<appstack_mysql_socket> ping` as root on the db host | `mysqld is alive` |

## References

- [[ansible.mysql]] -- collection reference (consulted; its modules do not
  support `--login-path`, which is why this artifact uses the CLI directly
  for every DB check -- see
  `roles/db_companion_restart/tasks/verify_replication.yml`).
  `mysql`/`mysqladmin --login-path=... --user=<appstack_login_path_user> --socket=...`
  runs as root so it reads `/root/.mylogin.cnf`. `--user` is the MySQL
  account and is independent of `adm_username`.
- [[host-configuration-patterns]] -- service management and handler
  conventions this artifact follows (with the documented handler
  exception for the deliberate stop/start maintenance sequence).
- [[workflow-templates]] -- approval node and workflow visualizer behavior
  referenced when building `WF - Vertical Application Stack Restart`.
