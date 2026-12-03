# ADR-0002 : des règles simples avant tout appel au modèle

[English](0002-rules-before-model.md) · **Français**

- Statut : acceptée
- Date : 2026-11-19

## Contexte

Les formulaires publics attirent des robots, du spam de liens et des messages vides. Les envoyer tous à un modèle de langage coûte à chaque appel et expose le modèle à des contenus hostiles.

## Options étudiées

Modèle sur chaque message · règles seules · règles d'abord, puis le modèle

## Décision

Filtrer d'abord avec des règles déterministes (e-mail valide, message d'au moins 10 caractères, moins de 3 liens, protection anti-robots du formulaire), puis laisser le modèle signaler le spam restant comme une `intent`.

## Conséquences

- Les déchets évidents n'atteignent jamais le modèle : moins de coût, moins de surface d'attaque.
- Les règles sont lisibles et testables sans clé d'API.
- Un message légitime avec 3 liens ou plus est rejeté ; le seuil se règle selon le client.
