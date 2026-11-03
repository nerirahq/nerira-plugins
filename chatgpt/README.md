# Plugin Nerira pour ChatGPT et Codex

Connecte ChatGPT ou Codex à votre espace Nerira avec votre compte : commandes, production, clients, catalogue, réservations, bons de livraison et relevés, dans une ou plusieurs organisations, avec vos droits. Offres Pro et Business.

- `plugin.json` : présentation du plugin (format Agent Plugins, extension `com.openai`).
- `mcp.json` : serveur MCP `https://mcp.nerira.com/mcp`, connexion OAuth avec enregistrement dynamique du client.
- `skills/` : premiers pas, point du jour, production, clients sans commande, prise de commande, suivi des commandes et documents clients (mêmes compétences que le plugin Claude).
- `assets/` : icônes.

À la connexion, vous vous identifiez avec votre compte Nerira, saisissez votre code de vérification, puis choisissez les organisations et le niveau d'accès de chacune (lecture seule, ou lecture et écriture). L'assistant demande une confirmation avant chaque modification.

## Données envoyées

Le plugin ne contient aucun programme. L'assistant n'envoie à Nerira que les arguments des outils qu'il appelle, pour les organisations que vous avez autorisées ; Nerira ne reçoit pas vos conversations. Détails : [nerira.com/ai-assistants](https://nerira.com/ai-assistants), [politique de confidentialité](https://nerira.com/privacy). Contact : contact@nerira.com.

Licence MIT (`LICENSE`).
