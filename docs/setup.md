# Setup guide

**English** · [Français](setup.fr.md)

One account at a time. Every key goes into your password manager, then into n8n's credential store. Never paste a key into a file of this repository.

## 1. Import the workflow

1. n8n > Workflows > Import from file > `workflow/ai-lead-intake-crm.json`.
2. Save. Nodes with a red warning are waiting for a credential.

## 2. HubSpot (free CRM)

1. Create a free HubSpot account.
2. Development > Keys > Service keys > Create service key, named "n8n lead intake".
3. Scopes: `crm.objects.contacts.read`, `crm.objects.contacts.write`, `crm.schemas.contacts.read`. Create, then copy the key.
4. n8n > Credentials > Create > "HubSpot Service Key" > paste > Save.

## 3. Slack (approval and alerts)

1. Create a free workspace and a `#leads` channel.
2. api.slack.com/apps > Create New App > From scratch > "Lead Intake".
3. OAuth & Permissions > Bot Token Scopes: `chat:write`, `channels:read` > Install to Workspace > copy the Bot User OAuth Token (`xoxb-...`).
4. In `#leads`, type `/invite @Lead Intake`. The channel ID (starts with `C`) is at the bottom of the channel details.
5. n8n > Credentials > "Slack API" > paste the token > Save.

## 4. Google Sheets (registry)

1. Google Cloud console > new project > APIs & Services > enable "Google Sheets API".
2. IAM > Service accounts > Create > Keys > Add key > JSON.
3. n8n > Credentials > "Google Service Account API" > service account email + private key from the JSON file > Save.
4. Create a spreadsheet with a `Leads` tab and this header row: `email, name, company, intent, score, urgency, summary, receivedAt, replySentAt, responseSeconds, status`.
5. Share the spreadsheet with the service account email (Editor). The spreadsheet ID is in the URL, between `/d/` and `/edit`.

## 5. Sending email (SMTP)

1. Turn on two-step verification on the sending Google account.
2. Create an app password for "n8n".
3. n8n > Credentials > "SMTP": user = sending address, password = app password, host `smtp.gmail.com`, port `465`, SSL/TLS on > Save.

## 6. Anthropic

1. Create an API key in the Anthropic Console.
2. n8n > Credentials > "Anthropic" > paste > Save.

## 7. Settings and first test

1. `Settings` node: business name, owner and sender emails, booking link, Slack channel ID, spreadsheet ID. To test the follow-up quickly, set `followUpMinutes` to `2` (default `2880` = 2 days).
2. `Alert on Slack` node: same channel ID.
3. Publish, open the production URL of the `Lead form` node and send a lead from an address other than the sender's.
