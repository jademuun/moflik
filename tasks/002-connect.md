# 002: Kafka Connect and Debezium, on a throwaway Postgres

## Goal
Change a row in a Postgres table and see the change arrive in a Kafka topic. Stop Debezium, change more
rows, start it again, and see that nothing was missed. All on a demo database that can be deleted.

## Context
- **Debezium** reads Postgres's write-ahead log (WAL) and turns every row change into a message (change
  data capture). It is a plugin of **Kafka Connect**, a service that runs such plugins and stores their
  settings and position in Kafka topics.
- A **replication slot** is Postgres's bookmark for one reader: it keeps WAL until that reader has it.
  A stopped reader would fill the disk, so the size is capped.
- Decided with the human: Connect comes before Flink, and a throwaway Postgres before any real one.
- The settings below were tried together on the laptop (arm64), with a smaller broker of the same version.

## Files
- `compose.yaml` (add `connect`), `demo/compose.yaml`, `demo/connector.json`, `README.md`, and the first
  paragraph of `CLAUDE.md` (the order: Connect and Debezium now come before Flink)

## Design

### `connect`, in `compose.yaml`
- `quay.io/debezium/connect:3.8.0.Final` (amd64 and arm64). It carries Connect 4.4.0; the broker stays 4.3.2.
- `container_name: connect`, `restart: unless-stopped`, starts after `kafka` is healthy, same log
  rotation and `cpu_shares` as `kafka`.
- `mem_limit: 1536m`, `HEAP_OPTS: -Xms256m -Xmx512m`. It used 580 to 790 MB when idle, but the review saw
  it fill a 1 GB limit: the heap grows to its 512 MB, and Java needs 300 MB or more around it.
- Port `127.0.0.1:8083:8083`: Connect's REST API, through which connectors are managed. It has no login
  and shows connector settings, passwords included.
- Environment:
  - `BOOTSTRAP_SERVERS: kafka:19092`, `GROUP_ID: connect`
  - `CONFIG_STORAGE_TOPIC: connect-configs`, `OFFSET_STORAGE_TOPIC: connect-offsets`,
    `STATUS_STORAGE_TOPIC: connect-status`. Connect creates them itself, compacted, although the broker
    doesn't create topics automatically.
  - `CONNECT_{CONFIG,OFFSET,STATUS}_STORAGE_REPLICATION_FACTOR: 1` (three variables): the default is 3,
    and there is one broker.
  - `REST_HOST_NAME: 0.0.0.0`, `ADVERTISED_HOST_NAME: connect`: the image otherwise listens only on the
    container's own IP address, which the health check on `localhost` can't reach.
  - `CONNECT_KEY_CONVERTER_SCHEMAS_ENABLE` and `CONNECT_VALUE_CONVERTER_SCHEMAS_ENABLE: "false"`:
    otherwise every message carries a full description of the table.
- `tmpfs` for `/kafka/config`, `/kafka/data`, `/kafka/logs`: the image declares them as volumes, and
  nothing in them needs keeping, because Connect's state is in Kafka.
- Health check opens port 8083, with the same timings as `kafka`. It only says that Connect is up. A
  failed connector doesn't show there; that takes the status call below.

### The demo database, in `demo/compose.yaml`
- Its own compose project, `name: moflik-demo`, so it can be deleted without touching Kafka.
- `postgres:17.12`, container `demo-postgres`, joined to the external network `moflik`, no published port,
  `mem_limit: 256m`, `cpu_shares: 256`, same log rotation, no `restart`, a named volume `demo-pgdata`.
- Health check: `pg_isready -h 127.0.0.1 -U postgres`. Without `-h` it can succeed while the image is
  still setting up its first database.
- `POSTGRES_PASSWORD: demo`, `POSTGRES_DB: demo`. In the file on purpose: it holds nothing and can't be
  reached from outside Docker's network.
- `command: postgres -c wal_level=logical -c max_slot_wal_keep_size=64MB`. The first writes enough detail
  to the WAL for Debezium; the second is the cap.

### The connector, in `demo/connector.json`
Sent with `PUT /connectors/demo/config`, which creates or updates it. Repeating it is harmless, but it
doesn't revive a failed task; that takes the restart call in the README section.

```json
{
  "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
  "tasks.max": "1",
  "plugin.name": "pgoutput",
  "database.hostname": "demo-postgres",
  "database.port": "5432",
  "database.user": "postgres",
  "database.password": "demo",
  "database.dbname": "demo",
  "topic.prefix": "demo",
  "table.include.list": "public.goals",
  "slot.name": "demo",
  "publication.name": "demo",
  "publication.autocreate.mode": "filtered",
  "topic.creation.default.replication.factor": "1",
  "topic.creation.default.partitions": "1"
}
```

The `topic.creation` lines let Connect create `demo.public.goals`; the broker itself refuses to.

### `README.md`: a section "Try it: changes from a database"
Short, in the style of the existing "Try it", each command runnable as written from the repository root:
1. Start the demo database; create `goals (player text primary key, goals int)` with one row.
2. Send the connector, then check `curl -s localhost:8083/connectors/demo/status`. Say that both the
   connector **and its task** must be `RUNNING`: the connector can be while the task has failed.
   Connect needs about 15 seconds after a start: until then the call fails or says `UNASSIGNED`. A failed
   task, for example because the table didn't exist yet, is restarted after fixing the cause with
   `POST /connectors/demo/restart?includeTasks=true&onlyFailed=true`.
3. Read `demo.public.goals` with `./kafka console-consumer` in one terminal, and insert, update and delete
   in another. Explain `op` (`r` first copy, `c`, `u`, `d`), why `before` is mostly empty, and the empty
   message after a delete (it lets Kafka drop the old ones in a compacted topic).
4. Update a row to the value it already has: a message arrives anyway.
5. `docker compose stop connect`, insert a row, look at `pg_replication_slots`, start it again: the row
   arrives.
6. What the cap does: past it, Postgres drops the WAL, the slot is `lost` and the task fails. Postgres
   stays healthy, but changes made in between are gone from the stream. Explain only; no commands.
7. Clean up, in this order:
   1. `PUT /connectors/demo/stop`
   2. `DELETE /connectors/demo/offsets`: Connect remembers the position under the name `demo`. Otherwise the
      task fails on a second try, because the new database doesn't have that position.
   3. `DELETE /connectors/demo`
   4. delete the topic `demo.public.goals`
   5. `docker compose -f demo/compose.yaml down -v`. Say that this `-v` deletes only the demo database.
8. One line on order: remove the demo database (`down` without `-v`, not `stop`) before Kafka's
   `docker compose down`. While it runs, Docker
   keeps the network and says "Resource is still in use", which is harmless. If it was stopped but not
   removed, it can fail to start with "network not found"; `docker compose -f demo/compose.yaml down`
   (without `-v`) and `up` should fix that and keep the data. Confirm this before writing it down.

Also add Connect to the README's first paragraph and to its "Connecting" table.

## Acceptance checks
The implementer may run `down -v` on the project `moflik-demo`, and on no other.
- [ ] `docker compose up -d --wait` starts both services, and `./kafka` still works
- [ ] Every command of the new README section works as written, and gives what the text says
- [ ] The row inserted while Connect was stopped arrives after it starts, without a new first copy (no
      further `op: r`)
- [ ] After `docker compose down` and `up -d --wait`, the connector **and its task** are `RUNNING`
      again without being resent, and a newly inserted row arrives
- [ ] After the clean-up, going through the section a second time gives an `op: r` message again
- [ ] 8083 is bound to 127.0.0.1, `demo-postgres` publishes no port, memory limits are set
- [ ] `down` leaves no unnamed volumes

## Out of scope
- Any real database, its replication user, and keeping its password out of the connector's settings
- Running this on the server, Flink, metrics, and an alert for a failed task
