---
name: production
description: Calcule les quantités à produire dans Nerira pour une date ou une période, par article, en additionnant les commandes des professionnels et les réservations de la boutique en ligne. À utiliser quand l'utilisateur demande « combien de baguettes demain », « la production de samedi », « les quantités de la semaine prochaine » ou la production d'un établissement.
---

# Production Nerira

Lecture seule, avec les outils MCP « nerira ». Ne modifie rien.

## Organisation

Une connexion peut couvrir plusieurs organisations. Si l'utilisateur nomme une boutique ou une organisation, appelle `organizations_list`, retrouve son `id` et passe `organizationId` à chaque outil. Sinon, n'en passe pas : l'organisation par défaut est utilisée. Ne mélange jamais les quantités de plusieurs organisations.

## Période et établissement

- Date unique ou période (AAAA-MM-JJ, fuseau Europe/Paris) ; sans précision, le lendemain.
- Si un établissement est nommé, passe son `establishmentId` (lu dans les commandes ou les réservations) ; sinon, tous les établissements, avec un sous-total par établissement s'il y en a plusieurs.

## Commandes des professionnels

`orders_list` avec `deliveryDateFrom` et `deliveryDateTo`, `includeItems: true`, `limit` 100. Tant que `has_more` est vrai, rappelle l'outil avec `cursor` = `next_cursor`.

- `confirmed` : à produire.
- `submitted` : envoyées mais pas encore validées par la boutique ; compte-les à part.
- `draft` : pas envoyées ; ne les compte pas, signale seulement leur nombre.
- `cancelled` : ignore.

## Réservations de la boutique en ligne

Si l'organisation vend aux particuliers : `b2c_reservations_list` avec `pickupDateFrom` et `pickupDateTo`, `limit` 200 (si l'outil n'existe pas, l'organisation ne vend pas aux particuliers : n'en parle pas ; s'il refuse l'accès ou échoue, dis que les réservations ne sont pas comptées). Tant que `next_offset` n'est pas nul, rappelle l'outil avec `offset`.

- Comptent : `confirmed`, `preparing`, `ready`, `awaiting_deposit` (acompte attendu) et `pending_confirmation` (à valider par la boutique), ces deux derniers à signaler à part.
- Ignore : `cancelled`, `rejected`, `expired`, `collected`, `no_show`.

## Réponse

Jour de la semaine : calcule-le à partir de la date (calendrier grégorien, fuseau Europe/Paris), ne le devine jamais ; en cas de doute, n'écris que la date.

Un tableau par date : article, quantité professionnels (confirmées), quantité boutique, total. Sous le tableau :

- commandes envoyées non validées, avec les quantités qu'elles ajouteraient ;
- brouillons non envoyés (nombre et clients) ;
- réservations en attente d'acompte ou de validation par la boutique.

Regroupe par identifiant d'article : `catalog_item_id` des lignes de commande (nom : `catalog_item_name`) et des lignes de réservation (nom : `name_snapshot`). N'additionne jamais deux lignes sur la seule ressemblance du nom ; une ligne de réservation sans `catalog_item_id` reste à part, sous son nom. Ignore les lignes de réservation où `is_order_extra` est vrai (sac, carte : pas un produit à préparer). Ne déduis aucune recette ni quantité de matière première.

Si une source n'a pas pu être lue en entier (outil refusé, erreur, pages non lues), dis-le en tête de réponse : le total ne couvre alors que ce qui a été lu.
