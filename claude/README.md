# Plugin Claude Nerira

Ce plugin connecte Claude à votre espace Nerira, avec votre compte et vos droits : commandes, production, clients, catalogue, réservations, bons de livraison, relevés et grilles tarifaires. Claude peut répondre à des questions comme « fais le point du jour », « combien de baguettes demain ? », « qui n'a pas encore commandé pour demain ? » ou « retrouve le bon de livraison de vendredi », et préparer une commande reçue par téléphone.

## Ce que les outils du serveur peuvent faire

Le plugin déclare le serveur MCP de Nerira. Avec l'accès en lecture seule, ses outils ne font que lire. Avec l'accès en lecture et écriture, que vous choisissez pour chaque organisation, ils peuvent aussi, après votre confirmation à chaque fois :

- **envoyer** une commande à la boulangerie, la rouvrir, en changer ou en **supprimer** des lignes ;
- créer ou modifier un client ou un article (prix, TVA, visibilité), ou le **désactiver** ;
- créer, modifier, **annuler** ou **refuser** une réservation de la boutique en ligne ; ces actions **envoient un e-mail** au client particulier, et une notification ou un SMS si la boutique les a activés ;
- **enregistrer un paiement** déjà reçu en boutique (espèces ou carte au comptoir) sur une réservation ; le client reçoit un e-mail de confirmation. Aucun outil n'effectue de paiement ni ne déplace d'argent ;
- modifier la boutique en ligne publique : la **publier** ou la **retirer** d'internet, changer ses réglages, ses points de retrait et leurs horaires.

Aucun outil ne change les accès : la gestion de l'équipe, des droits, de l'abonnement et des remboursements reste dans Nerira.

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

Pour un script ou un outil sans OAuth : le propriétaire crée une connexion dans **Réglages > Intégrations** (clé `nr_live_…`, lecture seule, une seule organisation), puis l'ajoute à la main, sans le plugin :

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

- Claude ne fait que ce que votre rôle permet, dans les organisations et avec le niveau d'accès que vous avez choisis ; il ne peut jamais gérer l'équipe, les accès, l'abonnement ni les remboursements.
- Vous pouvez retirer une organisation ou déconnecter l'application à tout moment dans **Sécurité du compte** ; le propriétaire d'une organisation peut aussi la retirer dans **Réglages > Intégrations**. Dans Claude Code, `/mcp` > **Clear authentication** efface aussi la connexion de votre côté.
- Une clé `nr_live_…` donne accès aux données de son organisation : ne la partagez jamais, révoquez-la dans **Réglages > Intégrations**.

## Données envoyées

- Le plugin ne contient aucun programme : il déclare le serveur MCP de Nerira (`https://mcp.nerira.com/mcp`) et six compétences, qui sont des instructions en français pour Claude.
- Claude n'envoie à Nerira que les arguments des outils qu'il appelle (par exemple une date, un client ou les lignes d'une commande), pour les organisations que vous avez autorisées. Nerira ne reçoit pas vos conversations.
- Nerira conserve un journal technique des appels et des connexions (date, outil, organisation, empreinte de l'adresse IP) pour la sécurité et les limites de votre offre.
- Détails : [nerira.com/ai-assistants](https://nerira.com/ai-assistants), [politique de confidentialité](https://nerira.com/privacy). Contact : contact@nerira.com.

## Licence

Les fichiers de ce plugin sont publiés sous licence MIT (fichier `LICENSE`). Le service Nerira lui-même est soumis à ses [conditions générales](https://nerira.com/terms).

## Adresse du serveur

`https://mcp.nerira.com/mcp` (protocole MCP en HTTP). Toute application compatible avec l'autorisation OAuth de MCP peut s'y connecter avec un compte Nerira ; les autres utilisent l'en-tête `Authorization: Bearer <clé>`.
