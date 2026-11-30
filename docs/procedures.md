# Procedures

## Lab path (bring-your-own RHEL hosts)

Use when `demo_manage_infrastructure` is `true`.

1. Fill four `pa.ext` hosts in `demo_variables.yml` `appstack_hosts`
   (RHEL 8/9, SSH + sudo).
2. Apply CasC (`playbooks/aap_config.yml`) -- this also writes `inventory.yml`
   for local CLI runs.
3. Launch **WF - Lab Environment Setup** with `target_site=pa` and
   `target_vertical=ext` (or run `playbooks/setup/01_` … `04_` in order).
4. Launch **WF - Preflight Checks**, then **WF - Vertical Application Stack Restart**.
5. Optional: **WF - Lab Environment Teardown** with confirmation `true`.

## Customer / PoC path (pre-existing stack)

Use when `demo_manage_infrastructure` is `false`. Apply CasC, then run
preflight and the restart workflow only.

## Running the preflight suite (recommended before every restart)

From the Controller UI, launch **WF - Preflight Checks**, selecting the
target site (PA/PB) and vertical (EXT/INT). All three checks run in
parallel; a passing run shows every node green with no failed assertions.

Equivalently, from the CLI against a local checkout:

```bash
ansible-playbook playbooks/generate_local_inventory.yml
ansible-playbook playbooks/preflight/site.yml \
  -i inventory.yml -e target_site=pa -e target_vertical=ext --vault-id @prompt
```

## Healthcheck before and after operations

Launch **Healthcheck - Vertical Application Stack** from the Controller UI
(same site/vertical survey) to confirm the selected vertical is healthy
without changing anything: app services and local HTTP health on every
app host; mysqld, login-path auth, and replication threads on every DB
companion. Use it before a restart, after Lab Setup, and again after the
restart workflow completes.

```bash
ansible-playbook playbooks/healthcheck/vertical_stack.yml \
  -i inventory.yml -e target_site=pa -e target_vertical=ext --vault-id @prompt
```

## Running the vertical stack restart

From the Controller UI, launch **WF - Vertical Application Stack Restart**,
selecting the target site and vertical. The workflow pauses at the
**Approve Vertical Stack Restart** gate -- confirm the agreed approval
timeout and approver list on that node in the Controller UI (not
expressible via CasC survey fields) before relying on it live. Once
approved, the restart proceeds one app/db pair at a time.

Equivalently, from the CLI:

```bash
ansible-playbook playbooks/demo/vertical_stack_restart.yml \
  -i inventory.yml -e target_site=pa -e target_vertical=ext --vault-id @prompt
```

Expected behavior per pair: `mysqld` is stopped cleanly on the paired DB
host, then both the DB host and the app host have an OS reboot triggered
back to back (see
[verification.md](verification.md#restart-methodology-full-os-reboot-on-both-tiers)
for why both tiers use a full reboot) so the two reboots proceed
CONCURRENTLY in the background (per the documented requirement
to minimize total downtime). Each host is then waited on and validated
independently -- nginx/PHP-FPM running plus a passing local health check
on the app host, and healthy replication (`Replica_IO_Running`/
`Replica_SQL_Running` both `Yes`) on the DB host -- before the playbook
moves to the next pair. A failure at any step stops the whole run
(`any_errors_fatal: true`) rather than continuing against further pairs.

## Verifying steady state after a run

```bash
ansible-playbook playbooks/verify.yml \
  -i inventory.yml -e target_site=pa -e target_vertical=ext --vault-id @prompt
```

## Resetting AAP objects

See [setup.md](setup.md#resetting--tearing-down-aap-objects).
