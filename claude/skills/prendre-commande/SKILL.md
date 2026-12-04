---
name: prendre-commande
description: >-
  Prépare puis envoie une commande Nerira pour un client professionnel à partir d'une demande en langage courant (client, date de livraison, articles et quantités), après confirmation. À utiliser quand l'utilisateur dit « commande pour le Café Horizon vendredi : 20 baguettes et 10 croissants », « ajoute 5 brioches à la commande de l'hôtel », ou recopie une commande reçue par téléphone, SMS ou e-mail.
---

# Prendre une commande Nerira

Écriture, avec les outils MCP « nerira ». Rien n'est créé, modifié ni envoyé sans la confirmation explicite de l'utilisateur.

## Organisation

Une connexion peut couvrir plusieurs organisations. Si l'utilisateur nomme une boutique ou une organisation, appelle `organizations_list`, retrouve son `id` et passe `organizationId` à chaque outil. Sinon, n'en passe pas : l'organisation par défaut est utilisée. Si l'organisation visée est en lecture seule (`access_level` : `read`), dis-le tout de suite : la commande se passe alors dans Nerira.

## Comprendre la demande

1. **Client** : `search` avec le nom donné, ou `customers_list` (`activeOnly: true`, toutes les pages : `offset` = `next_offset` tant que `has_more` est vrai). En cas de doute entre plusieurs clients, demande lequel ; n'en choisis jamais un au hasard.
2. **Date de livraison** : convertis « vendredi », « demain » ou « le 12 » en date AAAA-MM-JJ (fuseau Europe/Paris) et répète-la en toutes lettres dans le récapitulatif.
3. **Articles** : `catalog_list` (`clientVisibleOnly: true`, toutes les pages) et rapproche chaque article demandé d'un article du catalogue par son nom. Si un article est introuvable ou ambigu (« pain » : baguette ou pain au levain ?), demande. Les quantités sont des nombres entiers positifs.
4. **Commande existante** : `orders_list` avec `customerId`, `deliveryDateFrom` et `deliveryDateTo` = la date, `includeItems: true`.
   - L'utilisateur désigne la commande par sa référence (« CMD-… ») : `orders_list` avec `reference` la retrouve directement, quel que soit son âge.
   - Un brouillon existe : propose de le compléter plutôt que d'en créer un second.
   - Une commande envoyée existe : indique-le et propose de la rouvrir (`orders_reopen`) pour la modifier, si l'heure limite n'est pas passée.
   - Une commande confirmée existe : la modification se fait dans Nerira ; ne crée pas de doublon.
5. **Ajouter ou remplacer** : sur une commande existante, pars de ses lignes (`items`, quantité par `catalog_item_id`). « Ajoute 5 brioches » à une ligne de 10 donne 15 ; « mets 5 brioches » ou « 5 au lieu de 10 » donne 5. Si la demande ne dit pas clairement s'il faut ajouter ou remplacer, demande.

## Confirmer avant d'écrire

Jour de la semaine : calcule-le à partir de la date (calendrier grégorien, fuseau Europe/Paris), ne le devine jamais ; en cas de doute, n'écris que la date.

Montre un récapitulatif court et attends un « oui » explicite :

- client, date de livraison en toutes lettres, établissement s'il y en a plusieurs ;
- une ligne par article avec sa quantité finale, et l'ancienne si la ligne existait déjà (« brioche : 10 → 15 ») ;
- ce qui va se passer : brouillon créé (ou complété), puis envoyé à la boutique seulement si l'utilisateur le demande.

N'annonce pas de prix : Nerira applique les prix de ce client (grille tarifaire, prix particulier) au moment de la commande.

## Écrire

1. Nouveau brouillon : `orders_create_draft` avec `customerId` et `deliveryDate` (et `establishmentId` si un établissement est demandé).
2. Chaque ligne, toujours avec la quantité finale confirmée, jamais l'écart : `orders_add_item` pour un article absent de la commande, `orders_set_item_quantity` pour une ligne qui existe déjà. `orders_add_item` remplace la quantité d'une ligne existante : ne lui passe jamais un « +5 ».
3. Envoi : demande « je l'envoie à la boutique maintenant ? », puis `orders_submit` seulement sur un oui.

Si une écriture ne répond pas ou que son résultat est incertain (délai dépassé, erreur réseau), ne la relance pas : relis la commande avec `orders_list` (`customerId`, la date, `includeItems: true`) et repars de son état réel. Une création relancée à l'aveugle ferait un brouillon en double.

Si un outil refuse (heure limite passée, article non disponible pour ce client, jour de livraison fermé), répète le motif en clair, propose une solution (autre date, autre article) et n'insiste pas.

## Réponse

Une phrase de résultat : « Commande du vendredi 6 novembre pour le Café Horizon : brouillon créé, 2 articles » ou « … envoyée à la boutique ». Donne la référence de la commande (champ `reference` rendu par l'outil, « CMD-… ») : c'est elle que l'utilisateur retrouvera dans Nerira. Rappelle ce qui reste à faire (envoi, validation par la boutique).
