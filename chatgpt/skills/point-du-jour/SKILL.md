---
name: point-du-jour
description: Fait le point de la journée dans Nerira (commandes à valider ou en retard, production du jour et du lendemain, réservations à remettre, bons de livraison du jour). À utiliser quand l'utilisateur demande « le point du jour », « qu'est-ce que j'ai aujourd'hui », « où en est la journée » ou un résumé avant l'ouverture.
---

# Point du jour Nerira

Donne en une minute ce qui demande une action aujourd'hui, à partir des outils MCP « nerira ». Lecture seule : ne modifie rien.

## Étapes

Pagination : `orders_list` renvoie `has_more` et `next_cursor` (rappelle l'outil avec `cursor`) ; les autres listes renvoient `has_more` et `next_offset` (rappelle-les avec `offset`). Lis toutes les pages avant de compter ; si tu t'arrêtes avant la fin, dis que la liste est incomplète, ne la présente jamais comme exhaustive.

0. Organisation : si l'utilisateur en nomme une, `organizations_list` puis `organizationId` à chaque appel ci-dessous ; sinon l'organisation par défaut. S'il demande « toutes mes boutiques », fais le point organisation par organisation, avec un titre pour chacune.
1. `system_health` : vérifie que la connexion répond. Si elle échoue, dis-le simplement (connexion expirée, organisation non autorisée ou offre sans l'assistant) et arrête-toi.
2. `operations_agent_brief` sans objectif : récupère les actions prioritaires et les points bloquants.
3. `orders_list` avec `deliveryDateFrom` et `deliveryDateTo` = aujourd'hui (fuseau Europe/Paris), `limit` 100 :
   - commandes `submitted` (envoyées) : à valider ;
   - commandes `confirmed` : à produire et livrer ;
   - recommence avec `status: "submitted"` et `deliveryDateTo` = hier pour les envoyées en retard.
4. Demain : `orders_list` sur la date de demain, statut `confirmed`, pour la production à préparer.
5. Si l'organisation vend aux particuliers : `b2c_reservations_list` avec la date du jour (ignore l'outil s'il n'existe pas).
6. `delivery_notes_list` avec `deliveryDate` = aujourd'hui pour les bons déjà émis.

## Réponse

Jour de la semaine : calcule-le à partir de la date (calendrier grégorien, fuseau Europe/Paris), ne le devine jamais ; en cas de doute, n'écris que la date.

En français, court, dans cet ordre, en sautant ce qui est vide :

- **À valider** : nombre, puis les clients (et l'heure limite si elle est connue).
- **En retard** : commandes envoyées dont la date est passée.
- **Production** : aujourd'hui puis demain, en nombre de commandes (et d'articles si `includeItems` les donne).
- **Réservations** : à remettre aujourd'hui.
- **Bons de livraison** : émis ou manquants pour les commandes confirmées du jour.

Quand tu cites une commande précise, donne sa référence (champ `reference`, « CMD-… »), jamais son identifiant.

Termine par la première action à faire. N'invente jamais de chiffre : si un outil renvoie une erreur, dis quelle partie n'a pas pu être lue.
