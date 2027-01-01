# moflik

A small streaming platform in Docker, for one home server and for learning how such systems are run.
Built step by step: **Kafka** and **Kafka Connect** (with Debezium) are here; Flink, metrics, dashboards
and alerts come next.

## Start and stop

| Command | Does |
|---|---|
| `docker compose up -d --wait` | start, and wait until it is healthy |
| `docker compose logs -f kafka` | show what it is doing (Ctrl-C to leave) |
| `docker compose down` | stop; the messages are kept |

`docker compose down -v` also **deletes all messages**.

## Try it

A topic is a named log that messages are added to. This one has 3 partitions: the log is split in
three, so that up to three readers can share the work.

```bash
./kafka topics --create --topic hello --partitions 3
./kafka topics --describe --topic hello
```

Write some messages: one per line, Ctrl-D to stop.

```bash
./kafka console-producer --topic hello
```

Read them, from the beginning. Ctrl-C to stop. Leave it open and write more in a second terminal to
see them arrive.

```bash
./kafka console-consumer --topic hello --from-beginning
```

Reading doesn't remove a message. Kafka instead remembers how far each *consumer group* has read. Read
as a group, stop, write some more, and read again: you only get the new ones.

```bash
./kafka console-consumer --topic hello --group me --from-beginning
./kafka consumer-groups --describe --group me
```

`LAG` is the number of messages the group hasn't read yet.

Clean up:

```bash
./kafka topics --delete --topic hello
```

## Try it: changes from a database

**Debezium** is a plugin for **Kafka Connect**. It reads Postgres's write-ahead log (WAL), where every
change is written down, and turns each changed row into a message. Here it watches a demo database that
you delete afterwards. Run these from the repository root, with Kafka and Connect started.

**1. A database with one table and one row.**

```bash
docker compose -f demo/compose.yaml up -d --wait
docker exec demo-postgres psql -U postgres -d demo -c "create table goals (player text primary key, goals int); insert into goals values ('Ann', 1);"
```

**2. Tell Connect to watch it,** then ask how it went.

```bash
curl -s -X PUT -H 'Content-Type: application/json' --data @demo/connector.json localhost:8083/connectors/demo/config
curl -s localhost:8083/connectors/demo/status
```

Both the connector **and its task** must say `RUNNING`: the connector can while the task has `FAILED`.
Right after sending it you can get "No status found" or an empty list of tasks, and for about 15 seconds after Connect starts
the call fails or says `UNASSIGNED`; either way, ask again. If the task failed
(because the table didn't exist yet, say), fix the cause and restart it:

```bash
curl -s -X POST 'localhost:8083/connectors/demo/restart?includeTasks=true&onlyFailed=true'
```

**3. Watch the changes.** Leave this running in one terminal:

```bash
./kafka console-consumer --topic demo.public.goals --from-beginning
```

and change rows in another:

```bash
docker exec demo-postgres psql -U postgres -d demo -c "insert into goals values ('Bo', 0);"
docker exec demo-postgres psql -U postgres -d demo -c "update goals set goals = 2 where player = 'Ann';"
docker exec demo-postgres psql -U postgres -d demo -c "delete from goals where player = 'Bo';"
```

`op` says what happened: `r` is a row read during the first copy of the table, `c` an insert, `u` an update,
`d` a delete. `after` is the row as it is now. `before` is mostly empty because Postgres by default only logs
which row changed, not its old values (a delete shows the key, `player`, and nothing else of use). After the
delete comes one more message with no value, printed as `null`: in a *compacted* topic, which keeps only the
newest message per key, it lets Kafka drop the older ones for that row.

**4. A change that changes nothing** still sends a message:

```bash
docker exec demo-postgres psql -U postgres -d demo -c "update goals set goals = 2 where player = 'Ann';"
```

**5. Stop Debezium, and keep writing.**

```bash
docker compose stop connect
docker exec demo-postgres psql -U postgres -d demo -c "insert into goals values ('Cy', 5);"
docker exec demo-postgres psql -U postgres -d demo -c "select slot_name, active, wal_status, pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), confirmed_flush_lsn)) as not_yet_read from pg_replication_slots;"
```

The *replication slot* is Postgres's bookmark for this reader. It is not `active`, and Postgres keeps the
WAL the reader hasn't had yet. Start Connect again, and `Cy` arrives in the first terminal:

```bash
docker compose start connect
```

**6. The cap.** The demo database keeps at most 64 MB of WAL for a stopped reader (`max_slot_wal_keep_size`),
so that the reader can't fill the disk. Past that, Postgres drops the WAL, the slot becomes `lost` and the
task fails. Postgres itself stays healthy, but the changes made in between are gone from the stream.

**7. Clean up,** in this order. Stop the consumer with Ctrl-C first. Connect remembers how far it has read
under the name `demo`; without deleting that, the task fails on a second try, because a new database doesn't
have that position.

```bash
curl -s -X PUT localhost:8083/connectors/demo/stop
curl -s -X DELETE localhost:8083/connectors/demo/offsets
curl -s -X DELETE localhost:8083/connectors/demo
./kafka topics --delete --topic demo.public.goals
docker compose -f demo/compose.yaml down -v
```

Here `-v` deletes only the demo database: that file is a project of its own.

**Order:** before Kafka's `docker compose down`, remove the demo database with
`docker compose -f demo/compose.yaml down`; without `-v` its data is kept. If it is still running, Docker keeps
the network and says "Resource is still in use", which is harmless. If it was only stopped, it can then fail to
start with "network not found": the same `down`, and `up -d --wait` again, fix that.

## Connect a project's database

Debezium can follow a project's own Postgres, running in its own compose project. Connect joins that
project's Docker network, not the other way round, so the database never depends on moflik. The password
stays in `.env`, and the connector only names it.

**1. What Postgres needs.** The project does all of this in its own repository:

- `wal_level=logical`, which needs a restart of Postgres
- a `max_slot_wal_keep_size`, so that a stopped reader can't fill the disk
- a login user with `REPLICATION`, `SELECT` on the tables, and `USAGE` on their schema if it isn't `public`
- a publication of those tables

**2. Give Connect the network and the password.** Copy the two example files:

```bash
cp .env.example .env
chmod 600 .env
cp compose.override.example.yaml compose.override.yaml
```

In `.env`, write the password. In `compose.override.yaml`, put the name of the project's network
(`docker network ls` shows them) in place of `shop_default`. Both files stay out of git. Then:

```bash
docker compose up -d --wait
```

**3. The connector.** Start from `demo/connector.json`, and change:

- `"database.password": "${env:SHOP_DB_PASSWORD}"`, with the variable's name from `.env`
- `database.hostname`: a name for the database that is unique on all of Connect's networks. Not plain
  `postgres`, which the demo's database answers to as well.
- `"publication.autocreate.mode": "disabled"`, and `publication.name` set to the project's. The demo's
  `filtered` makes Debezium change the publication, which only its owner may do.
- its own `database.user`, `database.dbname`, `topic.prefix`, `table.include.list` and `slot.name`; a slot
  name can be used only once per Postgres

Send it from a file with `--data @file`, as in the demo: typed inside double quotes, the shell would
replace `${...}` itself.

**4. A new or changed password** needs `docker compose up -d --wait` again. That recreates Connect, which
carries on where it was.

**5. That network must now exist,** or `docker compose up` fails, for Kafka too. So on a new machine start
the project's database first. Without `compose.override.yaml`, moflik starts on its own again.

## Look inside

Commands for seeing what is going on. They only read, except where it says otherwise. Run them from the
repository root on the machine where Kafka runs. Replace `TOPIC`, `GROUP` and `CONNECTOR` with real names.

Kafka has no HTTP API: `./kafka` runs Kafka's own tools, a few seconds each. Kafka Connect has one, so there it
is `curl`. `| python3 -m json.tool` only makes the JSON readable.

**Is everything up?**

| Command | Shows |
|---|---|
| `docker compose ps` | both should say "healthy" |
| `docker stats --no-stream kafka connect` | memory and CPU now, against the limit |
| `docker compose logs --since 1h kafka` | what Kafka did in the last hour; or `connect` |

**Topics**

| Command | Shows |
|---|---|
| `./kafka topics --list` | the names; `__consumer_offsets` and `connect-...` are internal |
| `./kafka topics --describe --topic TOPIC` | partitions and settings |
| `./kafka get-offsets --topic TOPIC` | `topic:partition:next offset`, so how far each partition has got |
| `./kafka log-dirs --describe --topic-list TOPIC` | `size` is bytes on disk, per partition |

**Messages.** Reading doesn't remove anything. Ctrl-C to stop.

| Command | Shows |
|---|---|
| `./kafka console-consumer --topic TOPIC` | only new ones, as they arrive |
| `./kafka console-consumer --topic TOPIC --from-beginning` | everything, then new ones |
| `./kafka console-consumer --topic TOPIC --from-beginning --max-messages 5` | five, then stops |
| `./kafka console-consumer --topic TOPIC --partition 0 --offset 0 --max-messages 1` | exactly one, at that offset; waits if it doesn't exist yet |

With the time, partition, offset and key in front of each message:

```bash
./kafka console-consumer --topic TOPIC --from-beginning \
    --formatter-property print.timestamp=true --formatter-property print.partition=true \
    --formatter-property print.offset=true --formatter-property print.key=true
```

One JSON message, spread over lines (Debezium's are long):

```bash
./kafka console-consumer --topic TOPIC --from-beginning --max-messages 1 | python3 -m json.tool --json-lines
```

Don't add `--group` with the name of a real reader: you would take its messages and move its position.

**Is a reader falling behind?**

```bash
./kafka consumer-groups --list
./kafka consumer-groups --describe --all-groups
```

For one group, use `--group GROUP` instead of `--all-groups`.

`CURRENT-OFFSET` is how far the group has read, `LOG-END-OFFSET` where the partition ends, and `LAG` the
difference: messages not read yet. Some lag is normal; lag that keeps growing means the reader is too slow or
stopped. "No active members" means nobody is reading as that group now. `console-consumer-…` groups are left
over from the commands above and can be ignored.

**Connectors**

All of them, with their state:

```bash
curl -s 'localhost:8083/connectors?expand=status' | python3 -m json.tool
```

One of them:

```bash
curl -s localhost:8083/connectors/CONNECTOR/status | python3 -m json.tool
```

In place of `status`: `topics` (the topics it writes to), `offsets` (how far it has read) or `config` (its
settings: a password written in the connector **is shown**; for one kept in `.env`, only the placeholder).

Look at `state` under `tasks`, not only the connector's own. If a task says `FAILED`, its `trace` says why;
the last `Caused by:` is usually the real reason. Fix that, then restart what failed (this one changes something):

```bash
curl -s -X POST 'localhost:8083/connectors/CONNECTOR/restart?includeTasks=true&onlyFailed=true'
```

**`RUNNING` doesn't prove that changes arrive.** When Debezium can't reach its database it keeps retrying, and
still says `RUNNING`. If nothing new comes in, look for warnings:

```bash
docker compose logs --since 10m connect | grep -E 'WARN|ERROR'
```

## Connecting

| From | Kafka | Kafka Connect's REST API |
|---|---|---|
| a container on the Docker network `moflik` | `kafka:19092` | `connect:8083` |
| a program on the same machine | `localhost:9092` | `localhost:8083` |
| another machine, through `ssh -N -L 9092:127.0.0.1:9092 -L 8083:127.0.0.1:8083 <server>` | `localhost:9092` | `localhost:8083` |

There is no login, so both ports are open on 127.0.0.1 only; Connect's also shows connector settings,
including any password written in a connector (for one kept in `.env`, only the placeholder). Docker versions
before 28 don't fully enforce that against devices on the same network (moby/moby#45610).
