# ADR-0001: Self-hosted n8n with Docker Compose, pinned version

**English** · [Français](0001-self-hosted-n8n.fr.md)

- Status: Accepted
- Date: 2026-11-12

## Context

The workflow needs an n8n instance that costs nothing to run, can be rebuilt on any machine and behaves the same for every reviewer. n8n 3 dropped npm installs, and its Docker tags `latest` and `stable` moved to v3 in December 2026, an upgrade that cannot be rolled back.

## Options considered

n8n Cloud (14-day trial, then paid) · npm / npx · Docker alone · Docker Compose

## Decision

Run n8n with Docker Compose and pin the image to an exact version (`n8nio/n8n:2.48.6`), never `latest` or `stable`.

## Consequences

- One command starts the same instance everywhere: `docker compose up --detach`.
- Upgrades are deliberate: backup, migration report, then a new pinned version.
- The workflow lives in Git as exported JSON; credentials stay in n8n's encrypted store.
- Hosting, TLS and backups are the operator's job, not the vendor's.
