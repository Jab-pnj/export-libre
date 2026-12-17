# Adaptateur opencode

opencode est un agent de code libre (licence MIT) qui fonctionne avec Ollama sans compte. Avant d'écrire l'adaptateur, vérifier la documentation officielle (https://opencode.ai/docs) : le format de configuration a changé entre les versions 1 et 2. Ce qui suit correspond à la version 2.

## Ce qu'opencode lit déjà sans adaptateur

- `AGENTS.md` à la racine du projet (et, à défaut, `CLAUDE.md`).
- Les skills dans `.agents/skills/`, `.claude/skills/` ou `.opencode/skills/`.
- Ollama : il interroge `http://127.0.0.1:11434` au démarrage et propose les modèles installés dans `/models`, sans connexion de compte.

Donc ouvrir opencode à la racine du paquet suffit souvent pour les consignes et les skills.

## Fichiers à écrire dans adaptateurs/opencode/

`opencode.jsonc`, à copier à la racine du paquet :

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  // Modèle local par défaut ; jamais un modèle « :cloud » pour du hors ligne.
  "model": "ollama/<modele>",
  "mcp": {
    "servers": {
      // Un bloc par serveur de mcp/serveurs.json
      "<nom>": {
        "type": "local",
        "command": ["<exécutable>", "<argument>"]
      }
    }
  }
}
```

Ajouter `"providers": {"ollama": {"settings": {"baseURL": "http://<machine>:11434/v1"}}}` seulement si Ollama tourne sur une autre machine que opencode.

`LANCER.md` : les commandes pour reprendre, par exemple :

```
cd <chemin du paquet>
opencode
```

puis, dans opencode : `/models` pour choisir le modèle local, et le message de reprise « Lis AGENTS.md et ETAT.md, puis dis-moi où en est le projet et la prochaine étape. »

## Points à vérifier

- Contexte du modèle : au moins 64 000 jetons pour un agent de code (`OLLAMA_CONTEXT_LENGTH=64000` ou le curseur de l'appli Ollama), à contrôler avec `ollama ps`.
- Le modèle doit gérer l'appel d'outils (filtre « tools » sur ollama.com/search).
- Si une configuration globale d'opencode existe déjà, ne pas la modifier : tout passe par `opencode.jsonc` du projet.
- `~/.claude/CLAUDE.md` est lu par opencode s'il n'existe pas de `~/.config/opencode/AGENTS.md`. Si ce fichier contient des consignes propres à Claude, le signaler à l'utilisateur (la variable `OPENCODE_DISABLE_CLAUDE_CODE_PROMPT=1` le désactive).
