---
name: documents-clients
description: Retrouve les bons de livraison, les relevés mensuels et les grilles tarifaires d'un client dans Nerira. À utiliser quand l'utilisateur demande un bon de livraison, ce qui a été livré à un client, le relevé du mois, ou le prix appliqué à un client.
---

# Documents clients Nerira

Lecture seule, avec les outils MCP « nerira ». Commence par identifier le client avec `search` ou `customers_list`, dans la bonne organisation.

## Organisation

Une connexion peut couvrir plusieurs organisations. Si l'utilisateur nomme une boutique ou une organisation, appelle `organizations_list`, retrouve son `id` et passe `organizationId` à chaque outil. Sinon, n'en passe pas : l'organisation par défaut est utilisée. Si plusieurs organisations sont possibles et que la demande est ambiguë, demande laquelle. Ne mélange jamais les résultats de plusieurs organisations sans dire d'où vient chacun.

## Pagination

Les listes (`customers_list`, `delivery_notes_list`, `statements_list`, `price_grids_list`) renvoient `has_more` et `next_offset` : tant que `has_more` est vrai, rappelle l'outil avec `offset` = `next_offset`. Si tu t'arrêtes avant la fin, dis que la liste est incomplète.

## Bons de livraison

- `delivery_notes_list` avec `customerId`, et `deliveryDate` (un jour) ou `deliveryDateFrom` / `deliveryDateTo` (une période). Statuts : `draft` brouillon, `issued` émis, `voided` annulé.
- `delivery_notes_get` avec `deliveryNoteId` pour le détail (lignes livrées, écarts, réception).

## Relevés mensuels

- `statements_list` avec `customerId` et `periodMonth` (AAAA-MM).
- `statements_get` pour le détail d'un relevé (bons inclus, montants).

## Grilles tarifaires

- `price_grids_list` puis `price_grids_get` pour les prix d'une grille.

## Réponse

En français : numéro du document, date, client, statut, montants avec la devise. Si un outil est absent ou refusé, c'est que l'offre, la clé ou l'organisation choisie ne le permet pas : dis-le sans insister. N'invente aucun montant.
