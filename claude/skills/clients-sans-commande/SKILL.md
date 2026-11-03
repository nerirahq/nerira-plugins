---
name: clients-sans-commande
description: Repère dans Nerira les clients professionnels habituels qui n'ont pas encore commandé pour une date (demain par défaut), et ceux dont la commande est restée en brouillon, pour les relancer avant l'heure limite. À utiliser quand l'utilisateur demande « qui n'a pas encore commandé pour demain », « qui dois-je relancer », ou avant la clôture des commandes.
---

# Clients sans commande

Lecture seule, avec les outils MCP « nerira ». Ne modifie rien et ne contacte personne : propose seulement une liste à relancer.

## Organisation

Une connexion peut couvrir plusieurs organisations. Si l'utilisateur nomme une boutique ou une organisation, appelle `organizations_list`, retrouve son `id` et passe `organizationId` à chaque outil. Sinon, n'en passe pas : l'organisation par défaut est utilisée.

## Étapes

1. **Date visée** : demain par défaut (AAAA-MM-JJ, fuseau Europe/Paris) ; note son jour de la semaine.
2. **Clients actifs** : `customers_list` avec `activeOnly: true` (pagination avec `offset` / `next_offset`).
3. **Habitudes** : `orders_list` sur les quatre semaines précédentes (`deliveryDateFrom` = date visée moins 28 jours, `deliveryDateTo` = la veille de la date visée), `limit` 100, pagination avec `cursor` = `next_cursor` tant que `has_more` est vrai. Un client est **habituel ce jour-là** s'il a commandé au moins deux fois le même jour de la semaine sur cette période (statuts `submitted` ou `confirmed`).
4. **Commandes de la date visée** : `orders_list` avec `deliveryDateFrom` et `deliveryDateTo` = la date visée, toutes les pages.
   - Une commande `submitted` ou `confirmed` : le client a commandé.
   - Une commande `draft` seule : brouillon pas envoyé, à relancer.
5. **Heure limite** : reprends `cutoff_at` des commandes de cette date s'il y en a (heure de Paris) ; sinon, dis que l'heure limite n'est pas connue des outils.

## Réponse

Jour de la semaine : calcule-le à partir de la date (calendrier grégorien, fuseau Europe/Paris), ne le devine jamais ; en cas de doute, n'écris que la date.

- **À relancer** : clients habituels sans commande, avec leur dernière commande ce jour-là (date et nombre d'articles).
- **Brouillons non envoyés** : client et contenu.
- **Ont déjà commandé** : nombre seulement.
- L'heure limite si elle est connue, et le temps qui reste.

Si une liste n'a pas pu être lue en entier, dis-le : la liste à relancer serait incomplète.

Si aucun client n'est habituel ce jour-là (historique trop court), dis-le et liste plutôt les clients qui ont commandé au moins une fois sur la période sans commande pour la date visée.
