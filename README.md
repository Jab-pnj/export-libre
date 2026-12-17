# export-libre

Un skill pour Claude et Claude Code qui exporte tes projets et ton environnement de travail dans des **formats ouverts**, pour pouvoir continuer **sans Claude** : sans abonnement, sans compte et sans Internet, avec des outils libres comme [opencode](https://opencode.ai) et tes modèles locaux [Ollama](https://ollama.com), ou avec un outil que tu conçois toi-même.

C'est ton plan de secours : si tu perds l'accès à Claude, ton projet, tes consignes, ta mémoire et tes skills restent dans un dossier que n'importe quel outil peut lire.

## Ce qu'il fait

1. **Inventaire.** Il relève ce qui compose ton projet : fichiers, consignes, mémoire, décisions, skills, serveurs MCP, hooks, documents. Il dit ce qui se transporte, ce qui doit être adapté, et ce qui est perdu hors ligne (connecteurs cloud, recherche web).
2. **Export.** Il écrit un paquet portable : `AGENTS.md` (le format ouvert de consignes pour agents), `ETAT.md` (où tu en es et la prochaine étape), la mémoire en Markdown, les skills au format standard `SKILL.md`, les serveurs MCP locaux dans un format neutre. Aucun secret n'est copié.
3. **Adaptateur.** Il ajoute ce dont l'outil choisi a besoin. opencode est prévu d'origine ; le format du paquet est documenté pour que n'importe quel outil, y compris un outil maison, puisse le lire.
4. **Test de reprise.** Il t'aide à vérifier que l'outil cible reprend bien le travail, **réseau coupé**.

## Le paquet

```
<projet>/
├── paquet.json            manifeste
├── LISEZMOI.md            comment reprendre
├── AGENTS.md              consignes pour l'agent
├── ETAT.md                où en est le travail
├── INVENTAIRE.md          exporté / adapté / perdu
├── memoire/               mémoire, décisions, notes
├── .agents/skills/        tes skills
├── mcp/serveurs.json      serveurs MCP locaux
├── documents/             artefacts et documents exportés
├── projet/                tes fichiers de travail
└── adaptateurs/opencode/  configuration opencode
```

Le format complet est décrit dans [`skills/export-libre/references/format-paquet.md`](skills/export-libre/references/format-paquet.md).

## Installation

**Comme plugin**, avec Claude Code en terminal :

```
/plugin marketplace add Jab-pnj/export-libre
/plugin install export-libre@export-libre
```

**Comme skill personnel**, sans plugin : copie le dossier `skills/export-libre` dans `~/.claude/skills/` (sous Windows : `%USERPROFILE%\.claude\skills\`), puis ouvre une nouvelle session.

Dans un projet claude.ai, ajoute le skill depuis les réglages de Claude : c'est le seul endroit où Claude peut lire les instructions et la mémoire de tes projets en ligne.

## Utilisation

> exporte ce projet pour pouvoir le continuer avec opencode

> fais juste l'inventaire de ce qui passerait sans Claude

> mets à jour le paquet d'export de ce projet

## Garde-fous

- Il copie, il ne déplace rien : ton projet et ton environnement Claude restent intacts.
- Il montre la liste des fichiers avant d'écrire, et n'installe rien.
- Aucune clé, aucun jeton dans le paquet : seulement les noms des variables à remplir.
- Il écarte les modèles `:cloud` d'Ollama, qui tournent sur Internet.

## Tes données restent chez toi

Le skill ne contient que des instructions en texte. Pas de hook, pas de serveur, pas de programme, aucun envoi de données.

## Licence

MIT
