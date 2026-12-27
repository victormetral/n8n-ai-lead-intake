# AI Lead Intake & CRM (n8n)

**English** · [Français](README.fr.md)

**Every inbound lead gets an instant reply, a qualification score, a CRM record and a personal answer you approve in one click, plus a follow-up if they go quiet.**

Built for small service businesses that lose leads because nobody answers fast enough.

## What it does

1. **Captures** leads from a hosted form or any website through a webhook.
2. **Filters spam** with cheap rules first, then asks Claude Haiku to classify intent, score the lead (0-100), rate urgency, detect the language and draft a reply.
3. **Answers instantly** with a confirmation email in the lead's language (English or French) and a booking link.
4. **Records** the lead in Google Sheets and creates or updates the contact in HubSpot.
5. **Keeps a human in the loop**: the owner gets an email summary and approves the drafted reply from Slack before it is sent.
6. **Follows up** after 2 days if the contact is still marked `NEW` in HubSpot, then marks it as contacted.
7. **Raises an alarm** in Slack if any step fails.

## How it works

```mermaid
flowchart LR
    A[Web form] --> C[Settings + normalize]
    B[Webhook] --> C
    C --> D{Spam rules}
    D -->|pass| E[Claude Haiku: intent, score, urgency, language, draft]
    E --> F{Spam?}
    F -->|no| G[Instant confirmation email]
    G --> H[(Google Sheets registry)]
    H --> I[(HubSpot upsert, status NEW)]
    I --> J[Email summary to owner]
    J --> K[Slack: approve the draft]
    K -->|approved| L[Send personal reply]
    L --> M[Wait 2 days]
    M --> N{Still NEW in HubSpot?}
    N -->|yes| O[Follow-up email]
    O --> P[(Mark as contacted)]
    X[Any failure] --> Y[Slack alert]
```

## Stack

| Layer | Tool |
|---|---|
| Orchestration | n8n 3.7.5, self-hosted with Docker Compose |
| Qualification | Claude Haiku 5.5 (Information Extractor node, strict JSON schema) |
| CRM | HubSpot (free CRM, service key) |
| Registry | Google Sheets (service account) |
| Approval and alerts | Slack (send-and-wait approval) |
| Email | SMTP |

## Architecture & Security

### Design choices

- **Rules before the model.** A spam filter (valid email, message of 10+ characters, fewer than 3 links) runs before any model call, which cuts cost and exposure to junk input.
- **Structured output.** The model must return a fixed JSON schema (`intent`, `score`, `urgency`, `language`, `summary`, `replyDraft`), so every later step reads typed fields instead of free text.
- **Nothing personal is sent without approval.** The instant reply is a fixed template; the model's draft only goes out after a Slack approval (double confirmation, expires after 24 h).
- **One place for settings.** Business name, emails, booking link, Slack channel, sheet ID and follow-up delay live in a single `Settings` node.

### Security

- **No secrets in the repository.** The exported workflow only references credentials by name; keys live in n8n's encrypted credential store (`N8N_ENCRYPTION_KEY`, set in `.env`, never committed).
- **Least privilege.** HubSpot service key limited to `crm.objects.contacts.read`, `crm.objects.contacts.write` and `crm.schemas.contacts.read`; Slack bot limited to `chat:write` and `channels:read`; the Google service account can edit one sheet only.
- **Prompt-injection guardrails.** The model is told to use only what the message says, to give the more conservative score when unsure, and its draft may not contain links or prices.
- **Bot protection.** The hosted form ignores known bots.
- **Personal data.** Name, email, company and message are stored in HubSpot and Google Sheets. The demo uses fictitious data only; a client deployment needs a written retention period and a data processing agreement.

### Architecture decisions

Each decision is recorded as an ADR (architecture decision record) in [docs/adr](docs/adr), in English and French.

1. [ADR-0001: Self-hosted n8n with Docker Compose, pinned version](docs/adr/0001-self-hosted-n8n.md)
2. [ADR-0002: Cheap rules before any model call](docs/adr/0002-rules-before-model.md)
3. [ADR-0003: Structured qualification with a small model](docs/adr/0003-structured-qualification.md)
4. [ADR-0004: Human approval before any drafted reply](docs/adr/0004-human-approval.md)
5. [ADR-0005: HubSpot as the source of truth for follow-ups](docs/adr/0005-hubspot-source-of-truth.md)

### Known limitations

- The webhook entry point has no authentication yet: add n8n Header Auth before exposing it publicly.
- The Slack approval buttons open the n8n instance URL, so they only work from outside the local network once n8n sits behind a tunnel or a public domain.
- The error alarm only fires on production executions, not on manual test runs.

## Run it locally

1. Copy `.env.example` to `.env` and set `N8N_ENCRYPTION_KEY` (for example `openssl rand -hex 32`).
2. Start n8n: `docker compose -f docker-compose.example.yml up --detach`, then open `http://localhost:5678`.
3. Import `workflow/ai-lead-intake-crm.json` (Workflows > Import from file).
4. Create the credentials and fill the `Settings` node: see [docs/setup.md](docs/setup.md).
5. Publish the workflow and send a test lead through the form URL.

## Screenshots

Intake: form, spam rules, Claude Haiku qualification, instant reply, registry, HubSpot and owner email.

![Intake part of the workflow](docs/screenshots/02-workflow-intake.png)

Approval and follow-up: the reply only goes out after a click in Slack, then a follow-up after 2 days without an answer.

![Approval and follow-up part of the workflow](docs/screenshots/03-workflow-approval-follow-up.png)

What the owner sees in Slack: score, urgency, intent, summary and the drafted reply (fictitious lead).

![Slack approval message](docs/screenshots/04-slack-approval.png)

## Tested

- End-to-end run on n8n 3.7.5 (self-hosted, Docker) on 27 Dec 2026, after the move from 2.48.6: form, instant reply, Google Sheets, HubSpot, owner email, Slack approval and approved reply, with fictitious data. The owner summary (score 82/100) arrived 9 seconds after the form was submitted.
- First end-to-end run on n8n 2.48.6 (self-hosted, Docker) on 21 Nov 2026: form, instant reply, Google Sheets, HubSpot, owner email, Slack approval and approved reply, all with fictitious data.
- The instant reply reached the test inbox 6 seconds after the form was submitted; the follow-up was tested with a 2-minute delay, then set back to 2 days.

## Roadmap

- Header authentication on the webhook.
- Production test of the error alarm.
- Published metrics: time to first reply, approval rate, cost per 100 leads.
