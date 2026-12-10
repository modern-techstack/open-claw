---
name: docker-inspector
description: >-
  Inspect Docker containers, Compose services, health status, exposed ports,
  and recent logs in read-only mode to diagnose local infrastructure issues.
---

# Docker Inspector

## Purpose

Give the developer a clear, read-only picture of running containers, Compose project status, health checks, and recent log output.

## Preconditions

- Docker Desktop / daemon is running.
- Permission level: **Level 1 (Read-only investigation)**.

## Required Tools

- `docker ps`, `docker inspect`, `docker logs`, `docker compose ps`, `docker compose logs`

## Procedure

1. List containers (`docker ps -a`) and/or Compose services (`docker compose ps`).
2. Identify unhealthy, restarting, or exited containers and note exposed ports.
3. Read bounded recent logs (`docker logs --tail 100 <container>`) for failing services.
4. Correlate error messages with Compose/service configuration without changing state.

## Constraints

- Read-only only: never start, stop, restart, rebuild, or remove containers/volumes in this skill.
- Never print environment variables or secrets from `docker inspect` output.

## Expected Output

- Container/service status table (name, state, health, ports).
- Relevant log excerpts and likely root cause.
- Explicit confirmation that no containers or configurations were modified.

## Verification Criteria

- All reported container states and log lines come directly from observed `docker` command output.

## Failure Handling

- If the Docker daemon is unreachable, report the exact error and stop.
