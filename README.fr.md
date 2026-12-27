# AI Lead Intake & CRM (n8n)

[English](README.md) · **Français**

**Chaque prospect reçoit une réponse immédiate, une note de qualification, une fiche dans le CRM et une réponse personnelle que vous validez en un clic, puis une relance s'il ne répond pas.**

Conçu pour les petites entreprises de services qui perdent des prospects parce que personne ne répond assez vite.

## Ce que fait le workflow

1. **Il recueille** les demandes depuis un formulaire hébergé ou depuis n'importe quel site, par un webhook (adresse qui reçoit les données).
2. **Il filtre le spam** avec des règles simples d'abord, puis demande à Claude Haiku de classer l'intention, de noter le prospect (0 à 100), d'évaluer l'urgence, de détecter la langue et de rédiger un brouillon de réponse.
3. **Il répond tout de suite** par un e-mail de confirmation dans la langue du prospect (anglais ou français), avec un lien de prise de rendez-vous.
4. **Il enregistre** la demande dans Google Sheets et crée ou met à jour le contact dans HubSpot.
5. **Il garde un humain dans la boucle** : le responsable reçoit un résumé par e-mail et valide le brouillon depuis Slack avant tout envoi.
6. **Il relance** au bout de 2 jours si le contact est toujours au statut `NEW` dans HubSpot, puis le marque comme contacté.
7. **Il donne l'alarme** dans Slack si une étape échoue.

## Fonctionnement

```mermaid
flowchart LR
    A[Formulaire] --> C[Réglages + nettoyage]
    B[Webhook] --> C
    C --> D{Règles anti-spam}
    D -->|ok| E[Claude Haiku : intention, note, urgence, langue, brouillon]
    E --> F{Spam ?}
    F -->|non| G[E-mail de confirmation immédiat]
    G --> H[(Registre Google Sheets)]
    H --> I[(HubSpot : contact créé ou mis à jour, statut NEW)]
    I --> J[Résumé par e-mail au responsable]
    J --> K[Slack : validation du brouillon]
    K -->|validé| L[Envoi de la réponse personnelle]
    L --> M[Attente de 2 jours]
    M --> N{Toujours NEW dans HubSpot ?}
    N -->|oui| O[E-mail de relance]
    O --> P[(Marqué comme contacté)]
    X[Toute panne] --> Y[Alerte Slack]
```

## Outils

| Rôle | Outil |
|---|---|
| Orchestration | n8n 3.7.5, auto-hébergé avec Docker Compose |
| Qualification | Claude Haiku 5.5 (nœud Information Extractor, schéma JSON strict) |
| CRM | HubSpot (CRM gratuit, clé de service) |
| Registre | Google Sheets (compte de service) |
| Validation et alertes | Slack (envoi avec attente de validation) |
| E-mail | SMTP |

## Architecture et sécurité

### Choix de conception

- **Des règles avant le modèle.** Un filtre anti-spam (e-mail valide, message d'au moins 10 caractères, moins de 3 liens) passe avant tout appel au modèle : moins de coût et moins d'exposition aux contenus parasites.
- **Une sortie structurée.** Le modèle doit renvoyer un schéma JSON fixe (`intent`, `score`, `urgency`, `language`, `summary`, `replyDraft`) : chaque étape suivante lit des champs typés, pas du texte libre.
- **Rien de personnalisé n'est envoyé sans validation.** La réponse immédiate est un modèle fixe ; le brouillon du modèle ne part qu'après validation dans Slack (double confirmation, expiration après 24 h).
- **Un seul endroit pour les réglages.** Nom de l'entreprise, e-mails, lien de rendez-vous, canal Slack, identifiant du classeur et délai de relance sont regroupés dans le nœud `Settings`.

### Sécurité

- **Aucun secret dans le dépôt.** Le workflow exporté ne cite les identifiants que par leur nom ; les clés restent dans le coffre chiffré de n8n (`N8N_ENCRYPTION_KEY`, défini dans `.env`, jamais versionné).
- **Droits minimaux.** Clé HubSpot limitée à `crm.objects.contacts.read`, `crm.objects.contacts.write` et `crm.schemas.contacts.read` ; bot Slack limité à `chat:write` et `channels:read` ; le compte de service Google ne peut modifier qu'un seul classeur.
- **Protection contre l'injection d'instructions.** Le modèle doit s'en tenir au contenu du message, choisir la note la plus prudente en cas de doute, et son brouillon ne peut contenir ni lien ni prix.
- **Protection contre les robots.** Le formulaire hébergé ignore les robots connus.
- **Données personnelles.** Nom, e-mail, entreprise et message sont stockés dans HubSpot et Google Sheets. La démo n'utilise que des données fictives ; un déploiement chez un client demande une durée de conservation écrite et un contrat de sous-traitance (RGPD).

### Décisions d'architecture

Chaque décision est consignée dans un ADR (enregistrement de décision d'architecture) dans [docs/adr](docs/adr), en anglais et en français.

1. [ADR-0001 : n8n auto-hébergé avec Docker Compose, version figée](docs/adr/0001-self-hosted-n8n.fr.md)
2. [ADR-0002 : des règles simples avant tout appel au modèle](docs/adr/0002-rules-before-model.fr.md)
3. [ADR-0003 : une qualification structurée avec un petit modèle](docs/adr/0003-structured-qualification.fr.md)
4. [ADR-0004 : une validation humaine avant toute réponse rédigée](docs/adr/0004-human-approval.fr.md)
5. [ADR-0005 : HubSpot comme référence pour les relances](docs/adr/0005-hubspot-source-of-truth.fr.md)

### Limites connues

- Le webhook n'est pas encore authentifié : ajouter l'authentification par en-tête (Header Auth) de n8n avant de l'exposer publiquement.
- Les boutons de validation Slack ouvrent l'adresse de l'instance n8n : ils ne marchent hors du réseau local qu'avec un tunnel ou un domaine public.
- L'alarme de panne ne se déclenche que sur les exécutions de production, pas pendant un test manuel.

## Lancer en local

1. Copier `.env.example` en `.env` et définir `N8N_ENCRYPTION_KEY` (par exemple avec `openssl rand -hex 32`).
2. Démarrer n8n : `docker compose -f docker-compose.example.yml up --detach`, puis ouvrir `http://localhost:5678`.
3. Importer `workflow/ai-lead-intake-crm.json` (Workflows > Import from file).
4. Créer les identifiants et remplir le nœud `Settings` : voir [docs/setup.fr.md](docs/setup.fr.md).
5. Publier le workflow et envoyer une demande de test par l'adresse du formulaire.

## Captures d'écran

Réception : formulaire, règles anti-spam, qualification par Claude Haiku, réponse immédiate, registre, HubSpot et e-mail au responsable.

![Partie réception du workflow](docs/screenshots/02-workflow-intake.png)

Validation et relance : la réponse ne part qu'après un clic dans Slack, puis une relance après 2 jours sans réponse.

![Partie validation et relance du workflow](docs/screenshots/03-workflow-approval-follow-up.png)

Ce que le responsable voit dans Slack : score, urgence, intention, résumé et brouillon de réponse (prospect fictif).

![Message de validation dans Slack](docs/screenshots/04-slack-approval.png)

## Testé

- Test de bout en bout sur n8n 3.7.5 (auto-hébergé, Docker) le 27/12/2026, après le passage depuis la 2.48.6 : formulaire, réponse immédiate, Google Sheets, HubSpot, e-mail au responsable, validation Slack et réponse validée, avec des données fictives. Le résumé au responsable (score 82/100) est arrivé 9 secondes après l'envoi du formulaire.
- Premier test de bout en bout sur n8n 2.48.6 (auto-hébergé, Docker) le 21/11/2026 : formulaire, réponse immédiate, Google Sheets, HubSpot, e-mail au responsable, validation Slack et réponse validée, avec des données fictives.
- La réponse immédiate est arrivée 6 secondes après l'envoi du formulaire ; la relance a été testée avec un délai de 2 minutes, puis remise à 2 jours.

## Feuille de route

- Authentification du webhook.
- Test de l'alarme de panne en production.
- Indicateurs publiés : délai de première réponse, taux de validation, coût pour 100 prospects.
