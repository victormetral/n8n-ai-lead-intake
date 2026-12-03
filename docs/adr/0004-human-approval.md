# ADR-0004: Human approval before any drafted reply

**English** · [Français](0004-human-approval.fr.md)

- Status: Accepted
- Date: 2026-11-19

## Context

Speed wins leads, but a wrong or invented answer sent in the owner's name costs trust. The owner also needs to be told about new leads and failures where they already work.

## Options considered

Send the model's reply automatically · approve in Slack · approve by email. Alerts: Slack + email · Telegram

## Decision

Send a fixed confirmation template at once (target under 60 seconds). Send the personalised draft only after a Slack approval with double confirmation, which expires after 24 hours. Alerts go to Slack and email.

## Consequences

- The lead gets an answer in seconds (6 s measured in testing) without any unreviewed generated text.
- The owner approves in one click from Slack, on desktop or phone.
- Approval buttons need a public URL for the n8n instance to work from outside the local network.
