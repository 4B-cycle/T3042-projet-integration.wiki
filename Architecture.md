# Architecture

*Mise à jour : 14/12/2026.*

![Fonctionnement du projet](https://raw.githubusercontent.com/wiki/4B-cycle/T3042-projet-integration/images/fonctionnement.svg)

L'architecture suit la proposition du professeur :
- un **orchestrateur avec interface web** (option b) : Open WebUI ;
- un **LLM distant** : Mistral Small 2503 sur Azure ;
- des **outils MCP** sur un serveur séparé, écrits par nous ;
- le RAG intégré à l'orchestrateur.

```text
   Étudiant (navigateur)        Station Raspberry Pi
            │                          │
            └───────────┬──────────────┘
                        ▼ HTTPS
              ┌───────────────────┐
              │ Caddy  (port 3443)│  reverse proxy HTTPS
              └─────────┬─────────┘
                        ▼
              ┌───────────────────┐        ┌───────────────────────────┐
              │ Open WebUI        │───────▶│ LLM : Mistral Small 2503  │
              │ (port 3000)       │        │ (Azure)                   │
              │ modèle « Assistant│        └───────────────────────────┘
              │ Etudiant » + RAG  │
              └─────────┬─────────┘
                        │ MCP (HTTP) + JWT d'identité de l'étudiant
                        ▼
              ┌───────────────────┐──────▶ moodle.ephec.be (calendrier iCal)
              │ Serveur MCP Python│──────▶ ntfy.sh ──▶ téléphone
              │ (port 8200)       │
              └─────────┬─────────┘
                        │ HTTP + jeton + JWT
                        ▼
              ┌───────────────────┐        ┌───────────────────────────┐
              │ Backend API       │───────▶│ PostgreSQL (port 5432)    │
              │ Fastify (8001)    │        │ 11 tables                 │
              │ + atelier, dashboard        └───────────────────────────┘
              └───────────────────┘
                        ▲
                        │ lien signé (30 min)
              Navigateur de l'étudiant : atelier électronique, dashboard
```

**Pourquoi le serveur MCP ne touche-t-il jamais la base ?** Il passe toujours par le backend. C'est le backend qui vérifie l'identité de l'étudiant : un seul endroit à sécuriser.

## Composants

| Composant | Rôle | Techno | État |
|---|---|---|---|
| **Caddy** | Chiffre l'accès à Open WebUI (certificat auto-signé) | Docker, port 3443 | En place |
| **Open WebUI** | Chat, modèles, RAG, voix, appel des outils | Docker, port 3000 | En local ; à reproduire sur `oui.ephec.be` |
| **Modèle « Assistant Etudiant »** | Prompt pédagogique (mode professeur), PDF du cours, outils MCP | Open WebUI | En place |
| **LLM** | Génère les réponses | Mistral Small 2503 (Azure) | En place |
| **Serveur MCP** | Les outils appelés par le modèle + boucle Moodle / notifications toutes les 15 min | Python (`server.py`) | En place |
| **Backend API** | Données des étudiants, vérification de l'identité, atelier électronique, dashboard | TypeScript : Fastify + Zod + Prisma | En place : 25 routes, 234 tests |
| **Base de données** | Persistance | PostgreSQL 16 (Docker) | En place |
| **Station** | Interface vocale et visuelle accessible | Raspberry Pi 5 | `demo4.py` (voir [[Station Raspberry Pi|Station-Raspberry-Pi]]) |

## Outils MCP exposés (16)

| Famille | Outils | Ce que ça permet |
|---|---|---|
| Rappels et agenda | `creer_rappel`, `lister_rappels`, `supprimer_rappel`, `connecter_moodle`, `synchroniser_agenda_maintenant` | Gérer ses deadlines, importer Moodle |
| Apprentissage | `proposer_exercice`, `enregistrer_difficulte`, `lister_difficultes`, `enregistrer_resultat`, `voir_progression` | S'entraîner, suivre ses lacunes |
| Cours | `chercher_cours` | Retrouver une notion |
| Électronique | `lister_exercices_electronique`, `ouvrir_atelier_electronique` | Exercices de schémas (voir [[Atelier électronique|Atelier-electronique]]) |
| Suivi | `voir_dashboard`, `diagnostic_identite` | Lien vers le dashboard, test de l'identité |

> Les 2 outils « Électronique » sont sur la branche `schema-electro`, pas encore fusionnée dans `main`.

## Routes du backend (25)

Documentation complète et testable : **Swagger** sur `http://localhost:8001/docs`.

| Groupe | Routes principales |
|---|---|
| Rappels | `GET/POST /etudiants/{id}/rappels`, `PATCH/DELETE /etudiants/{id}/rappels/{idRappel}` |
| Agenda | `GET/PUT /etudiants/{id}/agenda`, `GET /agendas` (boucle du MCP) |
| Tutorat | exercices, difficultés, cours (`GET /cours?recherche=&matiere=`) |
| Résultats | `POST /etudiants/{id}/resultats`, `GET /etudiants/{id}/progression` |
| Examens | routes `examens` |
| Dashboard | lien signé + page du dashboard |
| Atelier électronique | `GET /circuits`, `POST /etudiants/{id}/circuits/{idExercice}/lien`, `GET /atelier/circuit`, `POST /atelier/circuit/verifier`… |

## Base de données (11 tables)

`Etudiant`, `Rappel`, `Agenda`, `Matiere`, `Document`, `Cours`, `Exercice`, `Examen`, `Difficulte`, `Resultat`, `SchemaCircuit`.

Le schéma est dans `prisma/schema.prisma` ; chaque changement est une migration dans `prisma/migrations/`.

## Identité de l'étudiant

Voir [[Sécurité|Securite]]. En bref : Open WebUI signe l'identité de l'utilisateur connecté (JWT) ; le MCP la transmet ; le backend vérifie la signature et n'autorise que les données de cet étudiant.
