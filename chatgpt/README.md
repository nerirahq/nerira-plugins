# Plugin Nerira pour ChatGPT et Codex

Connecte ChatGPT ou Codex à votre espace Nerira avec votre compte : commandes, production, clients, catalogue, réservations, bons de livraison et relevés, dans une ou plusieurs organisations, avec vos droits. Offres Pro et Business.

- `plugin.json` : présentation du plugin (format Agent Plugins, extension `com.openai`).
- `mcp.json` : serveur MCP `https://mcp.nerira.com/mcp`, connexion OAuth avec enregistrement dynamique du client.
- `skills/` : premiers pas, point du jour, production, clients sans commande, prise de commande, suivi des commandes et documents clients (mêmes compétences que le plugin Claude).
- `assets/` : icônes.

À la connexion, vous vous identifiez avec votre compte Nerira, saisissez votre code de vérification, puis choisissez les organisations et le niveau d'accès de chacune (lecture seule, ou lecture et écriture).

## Ce que les outils du serveur peuvent faire

Le plugin déclare le serveur MCP de Nerira. Avec l'accès en lecture seule, ses outils ne font que lire. Avec l'accès en lecture et écriture, que vous choisissez pour chaque organisation, ils peuvent aussi modifier vos données, dans la limite de votre rôle. Le serveur demande à l'assistant de vous faire confirmer chaque modification avant de l'envoyer, et lui signale ces outils comme des outils qui modifient des données ; si vous autorisez un outil une fois pour toutes dans votre assistant, il peut ne plus vous redemander.

Commandes des professionnels :

- créer une commande en brouillon pour un client, y ajouter des articles, en changer les quantités ou en **supprimer** des lignes, y compris sur une commande déjà envoyée tant que la boulangerie ne l'a pas confirmée et que l'heure limite n'est pas passée (après l'heure limite, seulement si votre rôle permet d'y déroger) ; une commande confirmée ne peut être ni modifiée ni rouverte depuis l'assistant ;
- **envoyer** la commande, qui entre alors dans le circuit de validation de la boulangerie, ou la **rouvrir** (elle repasse en brouillon) ; après l'heure limite, l'envoyer ou la rouvrir n'est possible que si votre rôle permet d'y déroger ; l'envoyer pour un jour fermé ou sans livraison n'est possible que si votre rôle le permet, avec un motif qui est journalisé ;
- envoyer une commande **prévient l'équipe**, comme un envoi fait dans Nerira : au premier envoi, les membres de l'équipe qui reçoivent les avis de nouvelle commande (propriétaire ou droit de confirmer les commandes, sur le site de la commande, selon les réglages de l'organisation) reçoivent, selon leurs préférences, l'e-mail (actif par défaut) ou la notification sur téléphone (coupée par défaut), avec un avis dans l'application ; vous n'êtes pas prévenu de votre propre envoi. Les comptes du client ne sont prévenus que si l'avis de commande envoyée est activé pour eux ; il est coupé par défaut. Renvoyer une commande après l'avoir rouverte ne prévient en principe pas de nouveau, et la rouvrir ne prévient ni l'équipe ni le client ;
- chacune de ces écritures **prévient les intégrations** (webhooks) que votre organisation a abonnées à l'événement.

Clients et catalogue :

- créer ou modifier un client, ou le **désactiver** : ses comptes perdent alors l'accès à leur espace client, ses invitations en attente sont désactivées (réactiver le client ne rétablit pas ces invitations) et ses commandes récurrentes ne génèrent plus de commande tant qu'il est désactivé ;
- créer ou modifier un article (nom, description, image, catégorie, allergènes, prix, TVA, visibilité, vente aux professionnels ou dans la boutique en ligne), ou le **désactiver**. Une modification du nom, de la description, de l'image, de la catégorie, des allergènes, de la TVA ou du prix s'applique aussitôt aux produits de la boutique en ligne publique reliés à cet article (le prix, sauf pour un produit qui a son propre prix dans la boutique) ; désactiver l'article ou arrêter sa vente en ligne les **retire** de la boutique, et le réactiver ne les y remet pas.

Réservations de la boutique en ligne :

- créer ou modifier une réservation pour un client particulier, et changer son statut : confirmée (demande acceptée ou acompte reçu), prête, retirée, **annulée**, **refusée**, expirée ou non retirée ; changer les articles ou le créneau d'une réservation prête la repasse à confirmée ;
- si le client particulier a donné son adresse e-mail, ces actions peuvent lui **envoyer un e-mail** : à la création si vous le demandez ; à la modification, quand un paiement est enregistré séparément et quand la réservation est confirmée, prête, retirée, annulée ou refusée, si la boutique est publiée et selon votre offre. Dans ces mêmes cas, une notification ou un **SMS** partent aussi si la boutique les a activés et si le client les a acceptés ;
- le billet de la réservation dans Apple Wallet ou Google Wallet, si le client l'a ajouté, est mis à jour à chaque modification, paiement ou changement de statut ;
- **enregistrer un paiement** déjà reçu en boutique (son montant), à la création de la réservation, à sa modification ou après ; si la réservation attendait un acompte et que l'acompte demandé est atteint, elle passe à confirmée. Aucun outil n'effectue de paiement, ne rembourse ni ne déplace d'argent ;
- marquer une réservation retirée crédite les points de fidélité du client qui a un compte, calculés sur le montant enregistré comme payé, si la boutique a un programme de fidélité actif, et peut lui émettre un bon d'achat ; l'annuler ou la refuser recrédite le bon d'achat qu'il avait utilisé ; si elle expire ou n'est pas retirée, le bon reste débité ;
- passer une réservation à prête prévient aussi les intégrations (webhooks) abonnées à cet événement, si le client a donné son adresse e-mail.

Boutique en ligne publique et établissements :

- créer la boutique en ligne ou changer ses réglages, notamment sa description, ses consignes de retrait, son message de confirmation, les mentions légales du vendeur, les conditions de vente et la politique de confidentialité, l'acompte et les moyens de paiement affichés, les délais de préparation, de modification et d'annulation, les limites de commande, l'information sur les allergènes, l'activation des **SMS** et des notifications envoyés aux clients particuliers ; la **publier** ou la **retirer** d'internet (la retirer déconnecte aussi les clients connectés sur son domaine personnalisé) ;
- créer ou modifier un point de retrait et ses horaires (une nouvelle liste d'horaires remplace l'ancienne ; les réservations déjà prises sont conservées), le choisir par défaut (ce qui le réactive), le déplacer dans la liste, l'activer ou le **désactiver** ; le premier point de retrait peut aussi créer l'établissement principal, ou lui donner son adresse s'il n'en a pas ;
- activer ou couper la livraison à domicile, créer ou modifier une zone de livraison et ses frais, la **désactiver** ou la **supprimer** : une zone supprimée ne peut plus être modifiée ni réactivée (les réservations qui y renvoient sont conservées) ;
- créer un établissement, le modifier ou le **désactiver** : identité, coordonnées, horaires d'ouverture et règles de commande des professionnels (heure limite, délai minimal, jours de livraison, dates bloquées). Le téléphone, l'e-mail et les horaires de l'établissement sont **affichés dans la boutique en ligne**, sur la fiche de ses points de retrait qui n'ont pas les leurs : les modifier ou les effacer change aussitôt ce que voient les clients. Désactiver un établissement **désactive aussi ses points de retrait**, qui ne sont plus proposés dans la boutique en ligne et ne reviennent pas si vous le réactivez ; il ne reçoit plus de nouvelles commandes et ses commandes récurrentes n'en génèrent plus. Le serveur refuse cette désactivation tant que la demande ne la confirme pas, et indique d'abord à l'assistant ce qui reste rattaché à l'établissement.

Aucun outil ne gère l'équipe ni les droits de ses membres, l'abonnement ou les remboursements : cela reste dans Nerira.

## Données envoyées

Le plugin ne contient aucun programme. L'assistant n'envoie à Nerira que les arguments des outils qu'il appelle, pour les organisations que vous avez autorisées ; Nerira ne reçoit pas vos conversations. Détails : [nerira.com/ai-assistants](https://nerira.com/ai-assistants), [politique de confidentialité](https://nerira.com/privacy). Contact : contact@nerira.com.

Licence MIT (`LICENSE`).
