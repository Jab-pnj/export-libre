# Format du paquet export-libre (version 1)

Ce fichier décrit le paquet. Il sert aussi de spécification pour un outil maison : un programme qui sait lire ce format peut reprendre le projet sans rien d'autre.

## Arborescence

```
<projet>/
├── paquet.json              # manifeste (ci-dessous)
├── LISEZMOI.md              # pour un humain : contenu, comment reprendre, historique des exports
├── AGENTS.md                # consignes pour l'agent, 150 lignes max (format ouvert AGENTS.md)
├── ETAT.md                  # état du travail, prochaine étape, blocages
├── INVENTAIRE.md            # tableau de l'inventaire : exporté, adapté, perdu (et pourquoi)
├── SECRETS-A-REMPLIR.md     # noms des variables secrètes à définir, jamais leurs valeurs
├── memoire/
│   ├── index.md             # une ligne par fichier de mémoire
│   ├── decisions.md         # décisions prises, datées, avec la raison
│   ├── <sujet>.md           # une note par sujet
│   └── notes-locales.md     # réservé aux notes ajoutées hors de Claude ; jamais écrasé
├── .agents/skills/<nom>/    # skills au format SKILL.md (Agent Skills), lus par opencode et d'autres
├── mcp/serveurs.json        # serveurs MCP locaux, format neutre (ci-dessous)
├── hooks/HOOKS.md           # ce que faisaient les hooks Claude Code, en clair
├── documents/               # artefacts et documents exportés (.md, .html, images)
├── projet/                  # copie des fichiers de travail, ou projet.md avec l'adresse du dépôt Git
└── adaptateurs/<outil>/     # fichiers propres à un outil (opencode.jsonc, LANCER.md…)
```

Seuls `paquet.json`, `LISEZMOI.md`, `AGENTS.md` et `ETAT.md` sont obligatoires. Les autres n'existent que s'ils ont du contenu.

## paquet.json

```json
{
  "format": "export-libre/1",
  "projet": "<nom>",
  "exporte_le": "AAAA-MM-JJ",
  "source": "claude.ai | claude-code",
  "consignes": "AGENTS.md",
  "etat": "ETAT.md",
  "memoire": "memoire/index.md",
  "skills": ".agents/skills",
  "mcp": "mcp/serveurs.json",
  "projet_fichiers": "projet/",
  "adaptateurs": ["opencode"],
  "teste_avec": [
    {"outil": "opencode", "version": "", "modele": "ollama/<modele>", "contexte": 64000, "hors_ligne": true, "date": "AAAA-MM-JJ"}
  ]
}
```

## mcp/serveurs.json

Format neutre, converti par chaque adaptateur :

```json
{
  "serveurs": [
    {
      "nom": "<nom>",
      "description": "<à quoi il sert>",
      "commande": ["<exécutable>", "<argument>"],
      "env": {"NOM_VARIABLE": "${NOM_VARIABLE}"},
      "local": true
    }
  ]
}
```

Seuls les serveurs qui tournent sur la machine (stdio ou localhost) vont ici. Les serveurs distants vont dans `INVENTAIRE.md`, rubrique « perdu ».

## Ce qu'un outil maison doit faire pour lire le paquet

1. Lire `paquet.json`.
2. Envoyer `AGENTS.md` comme consigne système, puis `ETAT.md`.
3. Lister les skills (`name` et `description` du frontmatter de chaque `SKILL.md`) et ne charger le texte complet que quand la tâche en a besoin.
4. Donner au modèle au moins ces outils : lire un fichier, écrire un fichier, lister un dossier, lancer une commande (avec confirmation de l'utilisateur).
5. Facultatif : démarrer les serveurs de `mcp/serveurs.json` et exposer leurs outils.
6. Parler au modèle par l'API locale d'Ollama (`http://localhost:11434`), sans service en ligne.
