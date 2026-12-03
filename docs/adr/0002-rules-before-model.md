# ADR-0002: Cheap rules before any model call

**English** · [Français](0002-rules-before-model.fr.md)

- Status: Accepted
- Date: 2026-11-19

## Context

Public forms attract bots, link spam and empty messages. Sending all of them to a language model costs money on every call and exposes the model to hostile input.

## Options considered

Model on every message · rules only · rules first, then the model

## Decision

Filter first with deterministic rules (valid email, message of 10+ characters, fewer than 3 links, form bot protection), then let the model flag the remaining spam as an `intent`.

## Consequences

- Obvious junk never reaches the model: lower cost, smaller attack surface.
- The rules are readable and testable without any API key.
- A legitimate message with 3 or more links is rejected; the threshold is a setting to tune per client.
