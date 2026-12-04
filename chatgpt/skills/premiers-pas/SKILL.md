---
name: premiers-pas
description: >-
  Premiers pas avec Nerira dans la conversation : vérifier la connexion, choisir l'organisation, puis proposer le point du jour, le suivi des commandes ou les documents clients. À utiliser juste après la connexion de Nerira, ou quand l'utilisateur demande « que peux-tu faire avec Nerira ? ».
---

# Premiers pas avec Nerira

Aide la personne à démarrer, à partir des outils MCP de Nerira. Lecture seule : ne modifie rien.

## Étapes

1. `organizations_list` : nomme les organisations accessibles, leur niveau d'accès (lecture seule, ou lecture et écriture) et celle utilisée par défaut. Si l'une n'est plus accessible, indique qu'il faut reconnecter Nerira pour elle.
2. `system_health` sur l'organisation par défaut : confirme que Nerira répond.
3. Propose les usages, en une phrase chacun : le point du jour (compétence `point-du-jour`), les quantités à produire (`production`), les clients à relancer (`clients-sans-commande`), le suivi des commandes d'un client ou d'une période (`suivi-commandes`), les bons de livraison et relevés d'un client (`documents-clients`).
4. Si l'accès est en lecture et écriture, précise que tu peux aussi prendre une commande et l'envoyer (`prendre-commande`), mettre à jour une fiche client ou article, gérer les réservations de la boutique en ligne et changer ses réglages, et que tu demanderas une confirmation avant chaque modification.

## À ne pas faire

- Ne crée, ne modifie et n'envoie rien pendant ces premiers pas.
- N'affiche pas d'identifiant technique : noms d'organisations, de clients et de produits seulement.
