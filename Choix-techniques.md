# Choix techniques

Pour chaque choix, on note **le pourquoi** et les alternatives écartées (format « ADR » simplifié).

| # | Décision | Pourquoi | Alternatives écartées | Statut |
|---|---|---|---|---|
| 1 | **Open WebUI** comme orchestrateur | Conseillé par le professeur, disponible sur `oui.ephec.be`, RAG + voix + outils intégrés sans code | Harness sur Raspberry Pi (plus puissant mais plus de travail), AnythingLLM |  validé |
| 2 | **Mistral Small 2503 via Azure** | Modèle « moyen » disponible, bon en français, gratuit pour nous | DeepSeek (prévu au départ dans l'ancienne US-02), Groq |  en place ·  renommer l'ancienne US-02 |
| 3 | **Serveur MCP en Python** | Un outil par fonctionnalité, accessible en HTTP, travail facile à répartir | Outils Python internes à Open WebUI (moins réutilisables, inaccessibles au robot) |  |
| 4 | **Backend FastAPI + PostgreSQL** | Python comme le MCP ; documentation de l'API générée automatiquement (Swagger) | Node.js, SQLite |  à confirmer |
| 5 | **Docker** pour tout | Même environnement chez chacun, sans serveur Linux | Installation manuelle |  |
| 6 | **Import Moodle par iCal** | Moodle EPHEC propose « Exporter le calendrier » : une URL par étudiant, sans mot de passe | API Moodle (droits admin nécessaires), saisie manuelle |  prototype |
| 7 | **Notifications ntfy** | Gratuit, application mobile, aucun compte, un simple POST HTTP | E-mail, Telegram, Discord | ❓ à valider par le groupe |
| 8 | **Paliers 72 h / 24 h / 2 h** | Un message par tâche et par palier, sans doublon | Un seul rappel | ❓ à valider |
| 9 | **Cours pilote : Électronique 1** | Supports déjà importés et prompt déjà écrit | Cours de réseau (cité dans l'ancienne page Intégration) | ❓ **à trancher** (voir [[Améliorations proposées|Améliorations-proposées]]) |
| 10 | **Embedding multilingue** pour le RAG | Le modèle par défaut (`all-MiniLM-L6-v2`) est entraîné en anglais ; nos cours sont en français | Garder celui par défaut | ❓ à valider |
| 11 | **Identité transmise au MCP** (`ENABLE_FORWARD_USER_INFO_HEADERS`) | Sinon tous les étudiants partagent les mêmes rappels | — | ❓ à valider |
