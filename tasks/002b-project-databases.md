# 002b: Let Connect reach a project's own database

## Goal
A project can have Debezium follow its Postgres, without moflik knowing that project's name, network or
password in any committed file.

## Context
- 002 only used a demo database on moflik's own network, with its password written in the connector.
- A real project's Postgres runs in its own compose project, on its own Docker network.
- **Connect joins the project's network, not the other way round.** If Postgres were attached to the
  `moflik` network and that network was recreated, Postgres could fail to start with "network not found".
  The database must not depend on the streaming platform.
- Connect shows connector settings to anyone who can reach port 8083. With a *config provider* the
  settings hold only a placeholder, `${env:NAME}`, which Connect fills in from its own environment.
- Tried on the laptop on 2027-01-01 with the images from 002: the placeholder works, the REST API shows
  the placeholder, and the password doesn't appear in Connect's log.

## Files
- `compose.yaml`, `compose.override.example.yaml` (new), `.env.example` (new), `.gitignore`, `README.md`

## Design

### `compose.yaml`, service `connect`
- `env_file` with `path: .env` and `required: false`, so that moflik still starts without one.
- Two more variables:
  - `CONNECT_CONFIG_PROVIDERS: env`
  - `CONNECT_CONFIG_PROVIDERS_ENV_CLASS: org.apache.kafka.common.config.provider.EnvVarConfigProvider`
- A comment that whoever can send a connector can read every variable of this container. So it holds only
  what connectors need, and 8083 stays on 127.0.0.1. That protects it from other machines, not from
  containers: every container on a network Connect joins can reach `connect:8083` without a login. So
  only join networks whose containers you trust.

### `.env.example`
One made-up entry, `SHOP_DB_PASSWORD=`, and comments: copy it to `.env`, mode 600; one line per project
database; letters and digits only, because Compose gives `$`, `#` and quotes a meaning; no names that
start with `CONNECT_`, because the image turns those into settings and prints them in the log. `.env` is
already ignored by git. Agents may be blocked from reading `.env*` files. Write this one without reading
any, don't work around the block, and report it: the human then checks the file.

### `compose.override.example.yaml`
Copied to `compose.override.yaml`, which Compose reads by itself next to `compose.yaml`. Add
`compose.override.yaml` to `.gitignore`: it names one machine's networks.

```yaml
services:
  connect:
    networks:
      - default     # moflik's own; listing any network drops it unless it is named too
      - shop
networks:
  shop:
    external: true
    name: shop_default
```

### `README.md`
A section "Connect a project's database", after "Try it: changes from a database". Short, in the existing
style; no comments inside command blocks, because zsh can't paste them:
1. What Postgres needs, in one list: `wal_level=logical`, a `max_slot_wal_keep_size`, a login user with
   `REPLICATION`, `SELECT` on the tables and `USAGE` on their schema (`public` already allows it), and a
   publication. The first needs a restart of Postgres.
   The project does all of it in its own repository.
2. Copy the two example files, fill them in, `docker compose up -d --wait`.
3. The connector, starting from `demo/connector.json`:
   - `"database.password": "${env:SHOP_DB_PASSWORD}"`
   - `database.hostname`: a name for the database that is unique on all of Connect's networks. Not plain
     `postgres`, which the demo's database answers to as well.
   - `"publication.autocreate.mode": "disabled"`, and `publication.name` set to the project's. The demo's
     `filtered` makes Debezium change the publication, which only its owner may do.
   - its own `database.user`, `database.dbname`, `topic.prefix`, `table.include.list` and `slot.name`;
     a slot name can be used only once per Postgres.

   Send it from a file with `--data @file`, as in the demo: typed inside double
   quotes, the shell would replace `${...}` itself.
4. A new or changed password needs `docker compose up -d --wait` again. That recreates Connect, which
   carries on where it was.
5. That network must now exist, or `docker compose up` fails, for Kafka too. So on a new machine start the
   project's database first. Without `compose.override.yaml`, moflik starts on its own again.

Also correct the two places that say Connect shows passwords ("Look inside" and "Connecting"): it shows
those written in a connector, but only the placeholder for one kept in `.env`.

## Acceptance checks
Ask the planner before using moflik's containers, and never touch the container `postgres` or its network.
Remove whatever you create, by name.
- [ ] `docker compose config -q` passes with neither `.env` nor `compose.override.yaml`, and with both
- [ ] With neither file, the README's demo still works: steps 1, 2 and 7
- [ ] With a throwaway `postgres:17.12` container on a throwaway network that only the override names, and
      its password only in `.env`, a user that isn't a superuser and has exactly the rights from README
      item 1, and a publication made beforehand by another user: a connector using the placeholder and its task are `RUNNING`, and an
      inserted row arrives in its topic
- [ ] For that connector, `GET /connectors/<name>/config` shows the placeholder. The password is not in
      that, `/status`, `/tasks`, the answer to `PUT /connector-plugins/PostgresConnector/config/validate`, or
      `docker logs connect`. If it is in any of them, stop and report it
- [ ] After `docker compose down` and `up -d --wait`, that connector and its task are `RUNNING` again
- [ ] `git status` is clean while both local files exist, and no committed file names a real project

## Out of scope
- Any real database, and the settings of a real connector
- Flink, metrics, and an alert for a failed task
