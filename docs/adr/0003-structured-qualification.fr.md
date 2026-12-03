# ADR-0003 : une qualification structurée avec un petit modèle

[English](0003-structured-qualification.md) · **Français**

- Statut : acceptée
- Date : 2026-11-19

## Contexte

Chaque prospect a besoin d'une intention, d'une note, d'une urgence, d'une langue, d'un résumé d'une ligne et d'un brouillon de réponse. Les étapes suivantes (CRM, Slack, e-mail) doivent lire ces valeurs de façon fiable, et le coût par prospect doit rester bas.

## Options étudiées

Claude Haiku 5.5 · Gemini (offre gratuite) · OpenAI · Mistral

## Décision

Utiliser Claude Haiku 5.5 par le nœud Information Extractor de n8n avec un schéma JSON strict (`intent`, `score`, `urgency`, `language`, `summary`, `replyDraft`). Le modèle s'en tient au contenu du message et choisit la note la plus prudente en cas de doute.

## Conséquences

- Chaque nœud suivant lit des champs typés au lieu d'analyser du texte libre.
- Un petit modèle rapide garde un coût par prospect bas.
- Le modèle est isolé dans un seul nœud : changer de fournisseur est prévu en v2, sans tout réécrire.
