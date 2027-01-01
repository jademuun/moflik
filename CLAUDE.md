# moflik: project instructions

Loaded into every session and every subagent, so it stays short.

## What this project is
A small streaming platform in Docker for one home server: Kafka first, then Kafka Connect with Debezium,
then Flink, metrics, dashboards and alerts. It is also for learning how such systems are run. moflik knows
nothing about the projects that use it: their topics, Flink jobs and connector settings live in their own
repositories.

## Rules
- **One step at a time.** Build only what the current spec asks for, even when the next step is obvious.
  The human tries each step before the next one starts.
- **This repository is public.** No server names, passwords, personal names or local paths. Secrets go
  in `.env` (gitignored), with an `.env.example` beside it.
- **Publish ports on 127.0.0.1 only.** Nothing here has a login, and Flink's web page runs any code it
  is given. Other machines use an ssh tunnel. The server needs Docker 28 or newer.
- **The server is small and shared** (4 CPU threads, 15 GB RAM, with Postgres and timers that must not
  suffer): every container gets a memory limit and a low CPU weight.
- **Pin exact versions**, and check that an image exists for amd64 (server) and arm64 (laptop).
- **Kafka is never the only copy of anything:** there is one broker and no replication.
- Never run `docker compose down -v`, `docker system prune` or `docker volume prune` without asking.
  Other projects' containers and volumes, `postgres` above all, are off limits.
- Look settings and metric names up in the official docs or the running container; don't guess them.
- Comments say *why* a setting is there.

## Commands
```bash
docker compose config -q        # is the file valid?
docker compose up -d --wait     # start, and wait until healthy
./kafka topics --list           # Kafka's own tools, with a small heap
docker compose down             # stop, keep the data
```

## How work gets done
The human talks to the **planner**, which is the main session. The planner discusses, writes specs, starts
the subagents, checks their work and explains it. Subagents report to the planner, never to the human.

| Role | Model | Does | Never does |
|---|---|---|---|
| planner (main session) | the session's | talks with the human, writes specs, opens PRs | skip the review |
| `researcher` | Haiku | answers a factual question about the repo, an image or the docs | edit |
| `spec-critic` | Opus | looks for mistakes in a spec before it is built | edit |
| `implementer` | Sonnet | builds one spec, runs its checks, commits | push, open a PR |
| `reviewer` | Sonnet | checks the result against the spec, runs the checks | edit |

1. Agree on the step with the human, write `tasks/NNN-name.md`, have the `spec-critic` check it.
2. Commit the spec on branch `task/NNN-name`, build it, have it reviewed.
3. Show the result, let the human try it, and open the PR only after their go. Never commit to `master`.

Task state and ideas live on a private board, not in the repository.
