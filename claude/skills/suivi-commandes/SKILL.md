---
name: suivi-commandes
description: Retrouve et résume les commandes Nerira d'un client, d'une date ou d'une période (statut, articles, site), ou une commande précise par sa référence « CMD-… ». À utiliser quand l'utilisateur demande « les commandes de tel client », « ce qui part mardi », « la commande de l'hôtel », « retrouve la commande CMD-… », ou compare des quantités d'une semaine à l'autre.
---

# Suivi des commandes Nerira

Lecture seule, avec les outils MCP « nerira ».

## Organisation

Une connexion peut couvrir plusieurs organisations. Si l'utilisateur nomme une boutique ou une organisation, appelle `organizations_list`, retrouve son `id` et passe `organizationId` à chaque outil. Sinon, n'en passe pas : l'organisation par défaut est utilisée. Si plusieurs organisations sont possibles et que la demande est ambiguë, demande laquelle. Ne mélange jamais les résultats de plusieurs organisations sans dire d'où vient chacun.

## Retrouver le client

- Si l'utilisateur donne un nom, utilise `search` avec ce nom, puis garde l'identifiant `customer:<id>` du résultat.
- Sinon `customers_list` (`activeOnly: true`, toutes les pages : `offset` = `next_offset` tant que `has_more` est vrai) et choisis le client par son nom. En cas de doute entre plusieurs clients, demande lequel.

## Lire les commandes

- Une commande précise : si l'utilisateur donne sa référence (« CMD- » suivi de 12 caractères, celle qu'il lit dans Nerira), `orders_list` avec `reference` la retrouve, quel que soit son âge. Avec le début d'une référence (au moins 4 caractères après « CMD- »), l'outil rend les commandes dont la référence commence ainsi, page par page comme le reste de la liste.
- `orders_list` avec `customerId` et/ou `deliveryDateFrom` / `deliveryDateTo` (dates au format AAAA-MM-JJ, fuseau Europe/Paris), `includeItems: true` pour le détail des articles.
- Pagination : tant que `has_more` est vrai, rappelle l'outil avec `cursor` = `next_cursor`. Si tu t'arrêtes avant la fin, dis que la liste est incomplète.
- Statuts : `draft` brouillon, `submitted` envoyée (à valider), `confirmed` confirmée, `cancelled` annulée.

## Réponse

Jour de la semaine : calcule-le à partir de la date (calendrier grégorien, fuseau Europe/Paris), ne le devine jamais ; en cas de doute, n'écris que la date.

- Une ligne par commande : référence (champ `reference`, « CMD-… » ; jamais l'identifiant), date de livraison, client, statut en français, nombre d'articles.
- Pour une comparaison, un petit tableau par article (quantité par semaine ou par jour).
- Signale les commandes envoyées dont la date est passée.

Ce suivi ne modifie rien. Si l'utilisateur veut corriger, envoyer ou valider une commande et que la connexion a l'accès en lecture et écriture, propose de préparer la modification avec les outils d'écriture de Nerira, puis demande sa confirmation avant de l'envoyer ; en lecture seule, indique qu'il peut le faire dans Nerira.
