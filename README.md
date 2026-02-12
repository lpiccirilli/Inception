# Inception

Lightweight Docker-based multi-service setup used for the Inception project .

## Overview

This repository contains a containerized environment (Docker + Docker Compose) for running the project services defined in `docker-compose.yml`. The layout includes service definitions and per-service build contexts under `requirements/` and runtime sources under `srcs/`.

## Prerequisites

- Docker (latest stable)
- Docker Compose (v2 recommended)
- Make (optional, if you want to use the provided `Makefile`)

## Quick start

From the repository root:

```bash
docker-compose up --build -d
```

To stop and remove containers and volumes:

```bash
docker-compose down -v
```

If a `Makefile` is present, run:

```bash
make
```

To rebuild a single service and bring it up:

```bash
docker-compose build <service-name>
docker-compose up -d <service-name>
```

## Repository layout

- `docker-compose.yml` — top-level composition of services
- `Makefile` — convenience targets
- `srcs/` — project/source files used by service images
- `requirements/` — per-service Dockerfiles and configuration

## Environment variables

- Copy the example file to create a local `.env` and customize values before running services:

```bash
cp srcs/.env.example srcs/.env
```

- The `srcs/.env.example` file contains randomized placeholder values (non-secret) to show expected variable names. Replace all passwords and any site-specific values before starting the stack.
- Keep your `.env` out of version control (add it to `.gitignore`) to avoid leaking secrets.

## Troubleshooting

- If you run into permissions or socket issues, ensure your user can access the Docker daemon (or run with `sudo`).
- Use `docker-compose logs <service>` to inspect service logs.
- Remove volumes with `docker-compose down -v` if you need a fresh state.

## Quick checklist before first run

- Ensure `srcs/.env` exists and contains real passwords and the correct `DOMAIN_NAME`.
- Build and start the environment with `docker-compose up --build -d`.
- Inspect logs with `docker-compose logs -f` if services fail to start.
