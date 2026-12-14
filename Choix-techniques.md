# Choix techniques

*Mise à jour : 14/12/2026.*

Pour chaque choix, on note le pourquoi et les alternatives écartées.

| # | Décision | Pourquoi | Alternatives écartées | Statut |
|---|---|---|---|---|
| 1 | **Open WebUI** comme orchestrateur | Conseillé par le professeur, disponible sur `oui.ephec.be`, RAG + voix + outils intégrés sans code | Harness sur Raspberry Pi (plus puissant mais plus de travail), AnythingLLM | Validé |
| 2 | **Mistral Small 2503 via Azure** | Modèle « moyen » fourni, bon en français, gratuit pour nous | DeepSeek (prévu au départ), Groq | En place |
| 3 | **Serveur MCP en Python** | Un outil par fonctionnalité, accessible en HTTP, travail facile à répartir | Outils Python internes à Open WebUI (moins réutilisables, inaccessibles à la station) | En place |
| 4 | **Backend Fastify + Zod + Prisma (TypeScript) + PostgreSQL** | Schéma de la base et migrations gérés par Prisma, données vérifiées par Zod, documentation Swagger générée, tests rapides avec Vitest | FastAPI (prévu au départ), SQLite | En place |
| 5 | **Docker** pour la base, Open WebUI et Caddy | Même environnement chez chacun, sans serveur Linux | Installation manuelle | En place |
| 6 | **Import Moodle par iCal** | Moodle EPHEC propose « Exporter le calendrier » : une URL par étudiant, sans mot de passe | API Moodle (droits admin nécessaires), saisie manuelle | En place |
| 7 | **Notifications ntfy** | Gratuit, application mobile, aucun compte, un simple POST HTTP | E-mail, Telegram, Discord | En place |
| 8 | **Paliers 72 h / 24 h / 2 h** | Un message par tâche et par palier, sans doublon | Un seul rappel | En place (modifiable avec `RAPPEL_PALIERS_HEURES`) |
| 9 | **Cours pilote : Électronique 1** | Supports déjà importés, prompt déjà écrit, atelier de schémas | Cours de réseau | Décidé |
| 10 | **Embedding multilingue** pour le RAG | Le modèle par défaut (`all-MiniLM-L6-v2`) est entraîné en anglais ; nos cours sont en français | Garder celui par défaut | À valider |
| 11 | **Identité transmise par JWT** (`ENABLE_FORWARD_USER_INFO_HEADERS`) | Sinon tous les étudiants partagent les mêmes données | Demander l'identifiant au LLM (pas sûr) | En place (voir [[Sécurité|Securite]]) |
| 12 | **Caddy** pour le HTTPS | Chiffre l'accès en une ligne de configuration, certificat automatique | Nginx (plus de configuration) | En place |
| 13 | **Correction des schémas par un évaluateur programmé** | Même circuit, même résultat, à chaque fois ; le LLM peut se tromper sur un schéma | Faire corriger par le LLM | En place (voir [[Atelier électronique|Atelier-electronique]]) |
| 14 | **Liens signés et temporaires** (dashboard, atelier) | L'étudiant ouvre la page sans compte ; le lien expire | Page publique, connexion séparée | En place |
