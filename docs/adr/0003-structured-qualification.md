# ADR-0003: Structured qualification with a small model

**English** · [Français](0003-structured-qualification.fr.md)

- Status: Accepted
- Date: 2026-11-19

## Context

Each lead needs an intent, a score, an urgency, a language, a one-line summary and a reply draft. Later steps (CRM, Slack, email) must read these values reliably, and the cost per lead must stay low.

## Options considered

Claude Haiku 5.5 · Gemini (free tier) · OpenAI · Mistral

## Decision

Use Claude Haiku 5.5 through n8n's Information Extractor node with a strict JSON schema (`intent`, `score`, `urgency`, `language`, `summary`, `replyDraft`). The model only uses what the message says and picks the more conservative score when unsure.

## Consequences

- Every later node reads typed fields instead of parsing free text.
- A small, fast model keeps the cost per lead low.
- The model sits behind one node: swapping provider is a planned v2 change, not a rewrite.
