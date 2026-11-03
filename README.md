# Plugins Nerira

Place de marché des plugins officiels de [Nerira](https://nerira.com), la gestion des commandes professionnelles et des réservations de boutique en ligne pour les artisans boulangers.

## Plugin `nerira` pour Claude

Connecte Claude à votre espace Nerira avec votre compte : commandes, production, clients, catalogue, réservations, bons de livraison et relevés, avec vos droits. Offres Pro et Business.

Dans Claude Code :

```
/plugin marketplace add nerirahq/nerira-plugins
/plugin install nerira@nerira
```

Puis `/mcp`, **nerira**, **Authenticate**, et connexion avec votre compte Nerira. Mode d'emploi, compétences incluses et données envoyées : [claude/README.md](claude/README.md).

Dans claude.ai ou Claude Desktop, ajoutez simplement le connecteur `https://mcp.nerira.com/mcp`. Guide complet : [nerira.com/ai-assistants](https://nerira.com/ai-assistants).

## Plugin `nerira` pour ChatGPT et Codex

Dossier [chatgpt/](chatgpt/) : le même accès à Nerira (serveur `https://mcp.nerira.com/mcp`, connexion OAuth avec votre compte Nerira) et les mêmes compétences, au format des plugins OpenAI (`plugin.json`, `mcp.json`, `skills/`, `assets/`). Dans ChatGPT ou Codex, vous pouvez aussi ajouter directement le serveur `https://mcp.nerira.com/mcp`.

## Organisation du dépôt

- `.claude-plugin/marketplace.json` : place de marché Claude (`/plugin marketplace add nerirahq/nerira-plugins`).
- `claude/` : plugin Claude.
- `chatgpt/` : plugin ChatGPT et Codex.

## Licence et contact

Fichiers sous licence MIT ([LICENSE](LICENSE)). Le service Nerira est soumis à ses [conditions générales](https://nerira.com/terms). Contact : contact@nerira.com.
