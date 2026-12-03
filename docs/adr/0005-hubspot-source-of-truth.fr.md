# ADR-0005 : HubSpot comme référence pour les relances

[English](0005-hubspot-source-of-truth.md) · **Français**

- Statut : acceptée
- Date : 2026-11-19

## Contexte

Une relance doit s'arrêter dès que le responsable a parlé au prospect, où que ce soit. Le workflow ne voit ni la boîte e-mail du responsable ni ses appels.

## Options étudiées

Relancer sur simple minuterie · vérifier un statut dans Google Sheets · vérifier le statut du prospect dans HubSpot

## Décision

Créer ou mettre à jour le contact dans HubSpot avec le statut `NEW`. Au bout de 2 jours, relire le contact et n'envoyer la relance que si le statut est toujours `NEW`, puis le marquer comme contacté. Google Sheets garde un registre en ajout seul, pour l'audit.

## Conséquences

- Le responsable arrête une relance en changeant un seul champ dans le CRM qu'il utilise déjà.
- Pas de relance en double : HubSpot crée ou met à jour le contact selon l'e-mail.
- Le nœud HubSpot de n8n appelle encore l'API v1 des contacts ; elle marche avec une clé de service (testé) mais son abandon est à surveiller.
