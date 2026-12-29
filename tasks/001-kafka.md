# 001: Kafka in Docker

## Goal
One command starts a Kafka broker on the home server, and we can create a topic, write to it and read
from it by hand. The first step of moflik; Flink and monitoring come later, each as its own step.

## Context
- A separate, public project: no server names, passwords or project data in the repository. Projects
  that use moflik keep their own topics and jobs in their own repository.
- The server has 4 CPU threads and 15 GB RAM, and also runs Postgres and timers that must not suffer.
- One broker means no replication: losing the disk loses the topics. Acceptable, because they can be
  filled again. Kafka is never the only copy of anything.

## Files
- `compose.yaml`, `kafka` (a small wrapper for Kafka's own tools), `README.md`

## Design
- `apache/kafka:4.3.2`, unchanged. KRaft mode: one process is broker and controller.
- Setting any `KAFKA_*` variable replaces the image's default config, so the full list is set.
- Containers reach it at `kafka:19092` on the Docker network `moflik`, programs on the host at
  `localhost:9092`. Published on 127.0.0.1 only.
- Data on a named volume; the default folder is under `/tmp`.
- No automatic topic creation: a typo should be an error. Retention 7 days and about 1 GB per partition.
- 1 GB heap, 1.5 GB container limit, low CPU weight, rotated logs, a health check that only opens the port.
- `./kafka` runs each of Kafka's tools in its own throwaway container: inside the broker's they would share
  its memory limit, and a reader stopped with Ctrl-C while piped would live on and keep its group's messages.

## Acceptance checks
- [ ] `docker compose up -d --wait` succeeds from a fresh clone
- [ ] Every command in the README's "Try it" works as written
- [ ] Messages and a consumer group's position survive `docker compose down` and `up`
- [ ] Writing to a topic that doesn't exist fails
- [ ] Port 9092 is bound to 127.0.0.1, the memory limit is set, `down` leaves no unnamed volumes
- [ ] A program on the host can reach `localhost:9092`

## Out of scope
- Flink, metrics, dashboards, alerts, Debezium: later steps
- Logins and encryption. Until the server has Docker 28, a determined device on the same network could
  reach the port (moby/moby#45610), so only test data goes in before that
