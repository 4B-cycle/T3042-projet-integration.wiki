# Architecture

L'architecture suit la proposition du professeur :
- un **orchestrateur avec interface web** (option b) ;
- un **LLM distant** ;
- des **outils MCP** sur un serveur séparé ;
- le RAG intégré à l'orchestrateur.

```text
         Étudiant
   (navigateur  / robot)
              │
              ▼
   ┌──────────────────────┐       ┌────────────────────────────┐
   │  Open WebUI          │──────▶│  LLM : Mistral Small 2503   │
   │  (orchestrateur)     │       │  (Azure)                    │
   │  - modèle « Assistant│       └────────────────────────────┘
   │    Etudiant »        │
   │  - RAG : PDF du cours│
   └─────────┬────────────┘
             │ MCP (HTTP)
             ▼
   ┌──────────────────────┐       ┌────────────────────────────┐
   │  Serveur MCP Python  │──────▶│  Backend API (FastAPI)      │
   │  port 8200           │       │  + PostgreSQL               │
   │  outils : rappels,   │       └────────────────────────────┘
   │  Moodle, exercices,  │──────▶ moodle.ephec.be (iCal, lecture seule)
   │  difficultés, cours  │──────▶ ntfy.sh ──▶ 📱 notification
   └──────────────────────┘
             ▲
             │ Wi-Fi
   ┌──────────────────────┐
   │  Robot Raspberry Pi│  micro · haut-parleur · écran · LEDs
   └──────────────────────┘
```

## Composants

| Composant | Rôle | État |
|---|---|---|
| **Open WebUI** (Docker, port 3000) | Chat, gestion des modèles, RAG, appel des outils |  local ·  `oui.ephec.be` |
| **Modèle « Assistant Etudiant »** | Prompt pédagogique (38 règles), 2 PDF du cours, outils MCP |  |
| **LLM** Mistral Small 2503 | Génère les réponses |  |
| **Serveur MCP** (`mcp-server/server.py`) | Fournit les outils appelés par le modèle. Une boucle de fond synchronise Moodle toutes les 15 min et envoie les notifications. |  prototype |
| **Backend API** | Stocke rappels, agendas, difficultés, exercices |  |
| **Base de données** PostgreSQL | Persistance |  |
| **Robot** Raspberry Pi | Interface vocale et visuelle |  Raspberry configuré (ancienne US-97) |

## Outils MCP exposés

| Outil | Ce qu'il fait |
|---|---|
| `creer_rappel`, `lister_rappels`, `supprimer_rappel` | Rappels manuels |
| `connecter_moodle`, `synchroniser_agenda_maintenant` | Import des deadlines Moodle |
| `proposer_exercice` | Exercice adapté à la matière et au niveau |
| `enregistrer_difficulte`, `lister_difficultes` | Mémorise les lacunes |
| `chercher_cours` | Recherche dans les cours du backend |

## Routes du backend attendues par le serveur MCP (proposition)

| Méthode | Route | Usage |
|---|---|---|
| GET / POST | `/etudiants/{id}/rappels` | Lister / créer |
| PATCH / DELETE | `/etudiants/{id}/rappels/{id_rappel}` | Modifier / supprimer |
| GET / PUT | `/etudiants/{id}/agenda` | URL iCal + sujet ntfy de l'étudiant |
| GET | `/agendas` | Tous les agendas (boucle de fond) |
| GET | `/etudiants/{id}/exercices?matiere=&niveau=` | Exercices |
| GET / POST | `/etudiants/{id}/difficultes` | Difficultés |
| GET | `/cours?q=` | Recherche de cours |

Format d'un rappel : `{"id", "titre", "date_heure", "uid_externe", "palier_notifie"}`.
