# Plugin Claude Nerira

Ce plugin connecte Claude à votre espace Nerira, avec votre compte et vos droits : commandes, production, clients, catalogue, réservations, bons de livraison, relevés et grilles tarifaires. Claude peut répondre à des questions comme « fais le point du jour », « combien de baguettes demain ? », « qui n'a pas encore commandé pour demain ? » ou « retrouve le bon de livraison de vendredi », et préparer une commande reçue par téléphone.

## Ce que les outils du serveur peuvent faire

Le plugin déclare le serveur MCP de Nerira. Avec l'accès en lecture seule, ses outils ne font que lire. Avec l'accès en lecture et écriture, que vous choisissez pour chaque organisation, ils peuvent aussi modifier vos données, dans la limite de votre rôle. Le serveur demande à Claude de vous faire confirmer chaque modification avant de l'envoyer, et lui signale ces outils comme des outils qui modifient des données ; si vous autorisez un outil une fois pour toutes dans Claude, il ne vous redemande plus.

Commandes des professionnels :

- créer une commande en brouillon pour un client, y ajouter des articles, en changer les quantités ou en **supprimer** des lignes, y compris sur une commande déjà envoyée tant que la boulangerie ne l'a pas confirmée et que l'heure limite n'est pas passée (après l'heure limite, seulement si votre rôle permet d'y déroger) ; une commande confirmée ne peut être ni modifiée ni rouverte depuis Claude ;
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
- créer un établissement, le modifier ou le **désactiver** : identité, coordonnées, horaires d'ouverture et règles de commande des professionnels (heure limite, délai minimal, jours de livraison, dates bloquées). Le téléphone, l'e-mail et les horaires de l'établissement sont **affichés dans la boutique en ligne**, sur la fiche de ses points de retrait qui n'ont pas les leurs : les modifier ou les effacer change aussitôt ce que voient les clients. Désactiver un établissement **désactive aussi ses points de retrait**, qui ne sont plus proposés dans la boutique en ligne et ne reviennent pas si vous le réactivez ; il ne reçoit plus de nouvelles commandes et ses commandes récurrentes n'en génèrent plus. Le serveur refuse cette désactivation tant que la demande ne la confirme pas, et indique d'abord à Claude ce qui reste rattaché à l'établissement.

Aucun outil ne gère l'équipe ni les droits de ses membres, l'abonnement ou les remboursements : cela reste dans Nerira.

## Connexion avec votre compte Nerira (par défaut)

Le plugin se connecte à `https://mcp.nerira.com/mcp` sans clé : la connexion se fait avec votre compte Nerira.

1. Dans Claude Code, ajoutez la place de marché Nerira puis installez le plugin :

   ```
   /plugin marketplace add nerirahq/nerira-plugins
   /plugin install nerira@nerira
   ```

2. Tapez `/mcp`, choisissez **nerira** puis **Authenticate** : votre navigateur ouvre la page de connexion Nerira.
3. Connectez-vous, saisissez votre code de vérification, cochez une ou plusieurs organisations, choisissez le niveau d'accès de chacune (lecture seule, ou lecture et écriture) et l'organisation par défaut, puis cliquez sur **Autoriser**.
4. Demandez « fais le point du jour sur Nerira ».

Claude agit ensuite avec vos droits dans chaque organisation. Il utilise l'organisation par défaut, sauf si vous en nommez une autre (« et pour la boutique de Rochefort ? ») ; l'outil `organizations_list` lui donne la liste. Autoriser une application demande la vérification en deux étapes de votre compte.

Dans claude.ai ou Claude Desktop, sans plugin, ajoutez la même adresse comme **connecteur personnalisé** (Réglages > Connecteurs) : la connexion se fait de la même façon.

### Ce qu'il faut

- Une organisation Nerira avec l'offre Pro ou Business.
- Être membre de l'équipe de l'organisation (les accès suivent votre rôle).
- La vérification en deux étapes activée sur votre compte (Sécurité du compte).

### Avec une clé à la place du compte

Pour un script ou un outil sans OAuth : le propriétaire crée une connexion dans **Paramètres > Intégrations** (clé `nr_live_…`, lecture seule, une seule organisation), puis l'ajoute à la main, sans le plugin :

```bash
claude mcp add --transport http nerira https://mcp.nerira.com/mcp --header "Authorization: Bearer nr_live_…"
```

## Compétences incluses

- **point-du-jour** : commandes à valider ou en retard, production du jour et du lendemain, réservations à remettre, bons de livraison du jour.
- **suivi-commandes** : commandes d'un client, d'une date ou d'une période, avec le détail des articles ; une commande précise par sa référence « CMD-… », quel que soit son âge.
- **documents-clients** : bons de livraison, relevés mensuels et grilles tarifaires d'un client.
- **prendre-commande** : prépare une commande à partir d'une demande en langage courant (« Café Horizon, vendredi : 20 baguettes »), montre le récapitulatif, puis la crée et l'envoie seulement après votre confirmation. Demande l'accès en lecture et écriture.
- **production** : quantités à produire par article pour une date ou une période, commandes des professionnels et réservations de la boutique réunies.
- **clients-sans-commande** : clients habituels qui n'ont pas encore commandé pour demain et brouillons non envoyés, à relancer avant l'heure limite.

## Sécurité

- Claude ne fait que ce que votre rôle permet, dans les organisations et avec le niveau d'accès que vous avez choisis ; il ne peut jamais gérer l'équipe ni les droits de ses membres, l'abonnement ou les remboursements.
- Vous pouvez retirer une organisation ou déconnecter l'application à tout moment dans **Sécurité du compte** ; le propriétaire d'une organisation peut aussi la retirer dans **Paramètres > Intégrations**. Dans Claude Code, `/mcp` > **Clear authentication** efface aussi la connexion de votre côté.
- Une clé `nr_live_…` donne accès aux données de son organisation : ne la partagez jamais, révoquez-la dans **Paramètres > Intégrations**.

## Données envoyées

- Le plugin ne contient aucun programme : il déclare le serveur MCP de Nerira (`https://mcp.nerira.com/mcp`) et six compétences, qui sont des instructions en français pour Claude.
- Claude n'envoie à Nerira que les arguments des outils qu'il appelle (par exemple une date, un client, les lignes d'une commande ou, pour une réservation, le nom, l'e-mail et le téléphone du client particulier), pour les organisations que vous avez autorisées. Nerira ne reçoit pas vos conversations.
- Nerira conserve un journal technique des appels et des connexions (date, outil, organisation, empreinte de l'adresse IP) pour la sécurité et les limites de votre offre.
- Détails : [nerira.com/ai-assistants](https://nerira.com/ai-assistants), [politique de confidentialité](https://nerira.com/privacy). Contact : contact@nerira.com.

## Licence

Les fichiers de ce plugin sont publiés sous licence MIT (fichier `LICENSE`). Le service Nerira lui-même est soumis à ses [conditions générales](https://nerira.com/terms).

## Adresse du serveur

`https://mcp.nerira.com/mcp` (protocole MCP en HTTP). Toute application compatible avec l'autorisation OAuth de MCP peut s'y connecter avec un compte Nerira ; les autres utilisent l'en-tête `Authorization: Bearer <clé>`.
