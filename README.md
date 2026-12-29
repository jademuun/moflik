# moflik

A small streaming platform in Docker, for one home server and for learning how such systems are run.
Built step by step: **Kafka** is here; Flink, metrics, dashboards and alerts come next.

## Start and stop

```bash
docker compose up -d --wait     # start, and wait until it is healthy
docker compose logs -f kafka    # what it is doing (Ctrl-C to leave)
docker compose down             # stop; the messages are kept
```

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
./kafka consumer-groups --describe --group me     # LAG = messages the group hasn't read yet
```

Clean up:

```bash
./kafka topics --delete --topic hello
```

## Connecting

| From | Address |
|---|---|
| a container on the Docker network `moflik` | `kafka:19092` |
| a program on the same machine | `localhost:9092` |
| another machine | `localhost:9092`, through `ssh -N -L 9092:127.0.0.1:9092 <server>` |

There is no login, so the port is open on 127.0.0.1 only. Docker versions before 28 don't fully enforce
that against devices on the same network (moby/moby#45610).
