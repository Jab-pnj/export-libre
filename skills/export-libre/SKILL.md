---
name: export-libre
description: Exporte un projet et l'environnement Claude (consignes, mémoire, skills, MCP, décisions) dans des formats ouverts, pour continuer sans Claude, sans abonnement et hors ligne avec des outils libres (opencode, ou un outil maison) et des modèles locaux Ollama. Utiliser quand l'utilisateur dit « exporte mon projet », « je veux pouvoir continuer sans Claude », « prépare un paquet pour opencode », « plan de secours si je perds Claude ».
---

# Export libre

Ce skill produit un **paquet portable** : un dossier de fichiers texte, dans des formats ouverts, qui contient tout ce qu'il faut pour reprendre un projet **sans Claude** : ni abonnement, ni compte, ni Internet. Le paquet ne dépend d'aucun outil précis. Il se lit avec opencode, avec tout outil qui comprend `AGENTS.md`, ou avec un outil maison.

Répondre dans la langue de l'utilisateur.

## Principes

- **Formats ouverts d'abord.** Markdown, JSON, `AGENTS.md`, skills au format `SKILL.md` (Agent Skills). Rien de propre à Claude dans le cœur du paquet.
- **Le paquet suffit à lui seul.** Quelqu'un (ou un modèle) qui n'a jamais vu la conversation doit pouvoir reprendre le travail en lisant le paquet.
- **Copier, jamais déplacer.** Le projet d'origine et l'environnement Claude restent intacts.
- **Rien sans accord.** Montrer le dossier cible et la liste des fichiers avant d'écrire. Ne rien installer, ne télécharger aucun modèle. Si l'utilisateur a une règle d'audit avant installation, la respecter pour opencode et Ollama.
- **Aucun secret.** Jamais de clé, jeton ou mot de passe dans le paquet : les remplacer par `${NOM_DE_VARIABLE}` et les lister dans `SECRETS-A-REMPLIR.md` (noms seulement).
- **Générique.** Ce SKILL.md ne contient aucune donnée d'utilisateur.

## Étapes

1. **Inventaire** de ce qui compose le projet et son environnement.
2. **Export** dans le paquet, au format décrit dans `references/format-paquet.md`.
3. **Adaptateur** pour l'outil cible (opencode par défaut, voir `references/opencode.md`).
4. **Test de reprise**, idéalement réseau coupé.

Chaque étape finit par un résumé court et une question avant la suivante. L'utilisateur peut ne demander qu'une étape.

## 1. Inventaire

Relever, sans rien modifier :

**Dans un projet claude.ai** (seul endroit où ces éléments se lisent) : instructions du projet, notes de mémoire, fichiers du projet, fils de discussion utiles (décisions prises, état d'avancement), connecteurs utilisés, artefacts et documents produits.

**Dans Claude Code sur la machine** (Windows : `%USERPROFILE%` au lieu de `~`) : `~/.claude/CLAUDE.md`, `CLAUDE.md` du projet, `~/.claude/skills/` et `.claude/skills/`, plugins installés, `settings.json` (hooks, permissions), serveurs MCP (`~/.claude.json` clé `mcpServers`, `.mcp.json`), mémoire automatique (`~/.claude/projects/<projet>/memory/` s'il existe).

Classer chaque élément :

| élément | portable ? | traitement |
|---|---|---|
| fichiers du projet, dépôt Git | ✅ | copier, ou noter l'adresse du dépôt |
| consignes, mémoire, décisions | ✅ | réécrire en Markdown neutre |
| skills en texte | ✅ | copier tels quels (format ouvert) |
| skills avec scripts | ✅ si les outils existent | copier, lister les prérequis |
| serveur MCP local (stdio) | ✅ | exporter la déclaration |
| hooks Claude Code | ⚠️ propres à Claude Code | décrire en clair ce qu'ils font, pour les refaire ailleurs |
| connecteurs cloud (Notion, Drive, M365…), MCP distants | ❌ en ligne | exporter les données utiles en fichiers, sinon noter la perte |
| artefacts, documents claude.ai | ❌ en ligne | exporter en `.md` ou `.html` dans le paquet |
| recherche web | ❌ hors ligne | noter la perte |

## 2. Export

Proposer le dossier `export-libre/<projet>/` (ou un dossier choisi par l'utilisateur, idéalement synchronisé ou sur clé USB), puis écrire le paquet selon `references/format-paquet.md`. Lire ce fichier avant d'écrire.

Sans accès au disque (chat claude.ai sans dossier) : écrire les fichiers dans les fichiers du projet, ou les donner en blocs prêts à copier avec leur chemin.

### Écrire pour un modèle plus petit

Le paquet sera lu par des modèles locaux, moins capables et avec moins de contexte :

- `AGENTS.md` : **150 lignes maximum**, consignes courtes et numérotées, commandes exactes. Le détail va dans `memoire/`, cité par chemin.
- `ETAT.md` : où en est le travail, prochaine étape concrète, ce qui est bloqué.
- Retirer toute mention d'outils absents (connecteurs, artefacts, recherche web, sous-agents).
- Terminer `AGENTS.md` par « Vérifier avant de dire que c'est fini », avec les commandes de test du projet.

### Trier les skills

Garder, alléger ou écarter chaque skill. Écarter ceux qui dépendent d'un service en ligne. Alléger ceux qui lancent des sous-agents ou des boucles longues. Ne garder que le format standard dans le frontmatter (`name`, `description`) ; noter à part les champs propres à Claude (`allowed-tools`…).

## 3. Adaptateur

Le cœur du paquet ne change pas. L'adaptateur ajoute seulement ce dont l'outil cible a besoin, dans `adaptateurs/<outil>/`.

- **opencode** (libre, MIT) : suivre `references/opencode.md`.
- **Autre outil** qui lit `AGENTS.md` : vérifier dans sa documentation officielle où il cherche les consignes, les skills et les MCP, et écrire l'adaptateur. Ne pas inventer d'options.
- **Outil maison** : `references/format-paquet.md` sert de spécification. Proposer de le concevoir dans un autre temps, sans l'écrire d'office.

## 4. Test de reprise

Avec l'accord de l'utilisateur, sur sa machine :

1. Ouvrir l'outil cible dans la copie du projet, avec un modèle local Ollama (pas de modèle `:cloud`).
2. Demander : « Lis AGENTS.md et ETAT.md, puis dis-moi où en est le projet et la prochaine étape. » La réponse doit correspondre à `ETAT.md`.
3. Faire une petite tâche réelle et lancer les vérifications d'`AGENTS.md`.
4. **Couper le réseau** et refaire l'étape 2. Si ça échoue, chercher ce qui sort sur Internet.

Noter le résultat dans `LISEZMOI.md` : outil, version, modèle, contexte, date, ce qui marche ou non.

## Mise à jour

Le paquet vieillit. Proposer de le régénérer après une étape importante du projet. Chaque export écrase les fichiers générés mais **jamais** `memoire/notes-locales.md`, réservé aux notes ajoutées hors de Claude. Dater chaque export dans `LISEZMOI.md`.

## Bilan à rendre

Le chemin du paquet, la liste de ce qui est exporté, ce qui est perdu (avec la raison), la commande pour reprendre avec l'outil cible, et le résultat du test hors ligne s'il a eu lieu.
