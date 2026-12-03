# Guide d'installation

[English](setup.md) · **Français**

Un compte à la fois. Chaque clé va dans votre gestionnaire de mots de passe, puis dans le coffre d'identifiants de n8n. Ne collez jamais une clé dans un fichier de ce dépôt.

## 1. Importer le workflow

1. n8n > Workflows > Import from file > `workflow/ai-lead-intake-crm.json`.
2. Enregistrer. Les nœuds marqués en rouge attendent un identifiant.

## 2. HubSpot (CRM gratuit)

1. Créer un compte HubSpot gratuit.
2. Development > Keys > Service keys > Create service key, nommée "n8n lead intake".
3. Droits : `crm.objects.contacts.read`, `crm.objects.contacts.write`, `crm.schemas.contacts.read`. Créer, puis copier la clé.
4. n8n > Credentials > Create > "HubSpot Service Key" > coller > Save.

## 3. Slack (validation et alertes)

1. Créer un espace de travail gratuit et un canal `#leads`.
2. api.slack.com/apps > Create New App > From scratch > "Lead Intake".
3. OAuth & Permissions > Bot Token Scopes : `chat:write`, `channels:read` > Install to Workspace > copier le Bot User OAuth Token (`xoxb-...`).
4. Dans `#leads`, taper `/invite @Lead Intake`. L'identifiant du canal (commence par `C`) est en bas des détails du canal.
5. n8n > Credentials > "Slack API" > coller le jeton > Save.

## 4. Google Sheets (registre)

1. Console Google Cloud > nouveau projet > APIs & Services > activer "Google Sheets API".
2. IAM > Service accounts > Create > Keys > Add key > JSON.
3. n8n > Credentials > "Google Service Account API" > e-mail du compte de service + clé privée du fichier JSON > Save.
4. Créer un classeur avec un onglet `Leads` et cette ligne d'en-tête : `email, name, company, intent, score, urgency, summary, receivedAt, replySentAt, responseSeconds, status`.
5. Partager le classeur avec l'e-mail du compte de service (Éditeur). L'identifiant du classeur est dans l'adresse, entre `/d/` et `/edit`.

## 5. Envoi des e-mails (SMTP)

1. Activer la validation en deux étapes sur le compte Google d'envoi.
2. Créer un mot de passe d'application "n8n".
3. n8n > Credentials > "SMTP" : utilisateur = adresse d'envoi, mot de passe = mot de passe d'application, hôte `smtp.gmail.com`, port `465`, SSL/TLS activé > Save.

## 6. Anthropic

1. Créer une clé d'API dans la console Anthropic.
2. n8n > Credentials > "Anthropic" > coller > Save.

## 7. Réglages et premier test

1. Nœud `Settings` : nom de l'entreprise, e-mails du responsable et d'envoi, lien de rendez-vous, identifiant du canal Slack, identifiant du classeur. Pour tester la relance rapidement, mettre `followUpMinutes` à `2` (par défaut `2880` = 2 jours).
2. Nœud `Alert on Slack` : même identifiant de canal.
3. Publier, ouvrir l'adresse de production du nœud `Lead form` et envoyer une demande depuis une autre adresse que celle d'envoi.
