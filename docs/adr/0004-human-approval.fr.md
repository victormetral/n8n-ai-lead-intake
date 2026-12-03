# ADR-0004 : une validation humaine avant toute réponse rédigée

[English](0004-human-approval.md) · **Français**

- Statut : acceptée
- Date : 2026-11-19

## Contexte

La rapidité gagne des prospects, mais une réponse fausse ou inventée envoyée au nom du responsable coûte la confiance. Le responsable doit aussi être prévenu des nouveaux prospects et des pannes là où il travaille déjà.

## Options étudiées

Envoyer la réponse du modèle automatiquement · valider dans Slack · valider par e-mail. Alertes : Slack + e-mail · Telegram

## Décision

Envoyer tout de suite un modèle de confirmation fixe (objectif : moins de 60 secondes). N'envoyer le brouillon personnalisé qu'après une validation Slack avec double confirmation, qui expire au bout de 24 heures. Les alertes passent par Slack et par e-mail.

## Conséquences

- Le prospect reçoit une réponse en quelques secondes (6 s mesurées en test) sans aucun texte généré non relu.
- Le responsable valide en un clic depuis Slack, sur ordinateur ou téléphone.
- Les boutons de validation exigent une adresse publique pour l'instance n8n hors du réseau local.
