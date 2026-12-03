# ADR-0001 : n8n auto-hébergé avec Docker Compose, version figée

[English](0001-self-hosted-n8n.md) · **Français**

- Statut : acceptée
- Date : 2026-11-12

## Contexte

Le workflow a besoin d'une instance n8n gratuite, reconstructible sur n'importe quelle machine et identique pour chaque relecteur. n8n 3 ne prend plus en charge l'installation par npm, et ses étiquettes Docker `latest` et `stable` sont passées à la v3 en décembre 2026, une mise à jour sans retour possible.

## Options étudiées

n8n Cloud (essai de 14 jours, puis payant) · npm / npx · Docker seul · Docker Compose

## Décision

Lancer n8n avec Docker Compose et figer l'image sur une version exacte (`n8nio/n8n:2.48.6`), jamais `latest` ni `stable`.

## Conséquences

- Une seule commande démarre la même instance partout : `docker compose up --detach`.
- Les mises à jour sont volontaires : sauvegarde, rapport de migration, puis nouvelle version figée.
- Le workflow vit dans Git sous forme de JSON exporté ; les identifiants restent dans le coffre chiffré de n8n.
- L'hébergement, le HTTPS et les sauvegardes reviennent à l'exploitant, pas à l'éditeur.
