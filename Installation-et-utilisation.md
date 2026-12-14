# Installation et utilisation

*Mise à jour : 14/12/2026.*

## Prérequis

- Docker Desktop
- Node.js 20.6 ou plus récent (backend)
- Python 3.12 ou plus récent (serveur MCP)
- Une clé pour le LLM (à demander au groupe ; **jamais** dans Git)

Dans la suite, `BACKEND` = `MCP-Backend/mcp-server/mcp-server/backend-test/backend-tutorat` et `MCP` = `MCP-Backend/mcp-server/mcp-server`.

## Ordre de démarrage

**Docker → base de données → backend → serveur MCP**, parce que chacun a besoin du précédent.

## 1. Base de données (PostgreSQL)

```bash
cd BACKEND
docker compose up -d
```

## 2. Backend API

```bash
cd BACKEND
npm install
cp .env.example .env          # puis remplacer les 3 secrets (voir « Sécurité »)
npx prisma migrate dev        # crée les tables ET régénère le client Prisma
npm run db:seed               # cours et exercices de test
npm run seed:circuits         # exercices de l'atelier électronique
npm run dev                   # http://localhost:8001  (Swagger : /docs)
```

- **`DASHBOARD_URL_PUBLIQUE`** : l'adresse du backend que le **navigateur** de l'étudiant peut joindre, par exemple `http://<IP Tailscale du PC>:8001`. Les liens de l'atelier et du dashboard sont construits avec elle. Sans elle, ils pointent vers `http://localhost:8001` et ne marchent que sur le PC du backend.
- **Dans `.env`, écrire `127.0.0.1` et pas `localhost` dans `DATABASE_URL`.** Pourquoi : `localhost` peut être traduit en IPv6 (`::1`), alors que Docker n'ouvre PostgreSQL qu'en IPv4 → « Can't reach database server ».
- Après un pull qui modifie `prisma/schema.prisma` : relancer `npx prisma migrate dev` **puis redémarrer** `npm run dev` (il ne recharge pas le client Prisma tout seul).

## 3. Serveur MCP

```bash
cd MCP
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
.venv\Scripts\Activate.ps1
.\lancer-mcp.ps1 -EnvFile .\backend-test\backend-tutorat\.env
```

Il écoute sur `http://localhost:8200/mcp`. Le script lit `BACKEND_TOKEN` et `BACKEND_SERVICE_TOKEN` dans le `.env` du backend (les mêmes valeurs des deux côtés).

- **Pourquoi `-EnvFile` ?** Le chemin par défaut du script (`..\backend-tutorat\.env`) n'existe pas.
- **Pourquoi 8200 et pas 8000 ?** Windows réserve la plage de ports 7918-8017 sur certains PC.
- Après un pull qui modifie `server.py` : **redémarrer** le MCP (Python ne lit le fichier qu'au démarrage).

Variables utiles (facultatives) :

| Variable | Défaut | Rôle |
|---|---|---|
| `BACKEND_URL` | `http://localhost:8001` | Adresse du backend vue par le MCP |
| `AGENDA_SYNC_MINUTES` | `15` | Fréquence de la synchronisation Moodle |
| `RAPPEL_PALIERS_HEURES` | `72,24,2` | Quand envoyer les notifications |
| `NTFY_URL` | `https://ntfy.sh` | Serveur de notifications |

### Tester sans le vrai backend

```bash
.venv\Scripts\python faux_backend.py
set BACKEND_URL=http://localhost:9001
.venv\Scripts\python server.py
```

## 4. Open WebUI

```bash
docker run -d -p 3000:8080 -v open-webui:/app/backend/data --name open-webui ^
  -e ENABLE_FORWARD_USER_INFO_HEADERS=true ^
  -e FORWARD_USER_INFO_HEADER_JWT_SECRET=<même valeur que OPENWEBUI_JWT_SECRET du backend> ^
  ghcr.io/open-webui/open-webui:main
```

- **Pourquoi le volume `-v` ?** Sans lui, les conversations et réglages sont perdus quand on supprime le conteneur.
- **Pourquoi les deux variables ?** Elles font signer et envoyer l'identité de l'étudiant au MCP. Sans elles, les outils répondent qu'ils ne savent pas qui est l'étudiant.

Ouvrir http://localhost:3000 et créer le compte admin.

### Brancher le serveur MCP

*Réglages admin → Outils → +* :
- URL : `http://host.docker.internal:8200/mcp` ;
- type : MCP.

**Pourquoi `host.docker.internal` ?** Open WebUI tourne dans Docker : pour lui, `localhost`, c'est le conteneur lui-même.

### Modèle « Assistant Etudiant »

*Espace de travail → Modèles → +* :
- modèle de base : Mistral Small 2503 ;
- prompt système : celui du dépôt, **avec la section « Atelier électronique »** (voir [[Atelier électronique|Atelier-electronique]]) ;
- connaissances : les PDF du cours ;
- outils : « Outils Assistant Etudiant » ;
- appel de fonctions : **natif**.

## 5. HTTPS avec Caddy (facultatif)

Caddy se place devant Open WebUI et chiffre l'accès sur le port 3443 avec un certificat auto-signé (`tls internal`). Le `Caddyfile` liste les adresses acceptées (localhost, IP Tailscale, IP Wi-Fi) : **à mettre à jour si l'IP change**.

## 6. Station Raspberry Pi

Voir [[Station Raspberry Pi|Station-Raspberry-Pi]].

## Utilisation (côté étudiant)

| Je veux… | Exemple de message |
|---|---|
| Comprendre une notion | « Explique-moi la diode Zener » |
| M'entraîner | « Propose-moi un exercice sur les transistors » |
| Câbler un circuit | « Je veux m'entraîner sur un circuit électronique » → lien vers l'atelier |
| Ajouter un rappel | « Rappelle-moi le labo vendredi à 14 h » |
| Voir mes deadlines | « Quelles sont mes prochaines deadlines ? » |
| Connecter Moodle | « Je veux connecter mon calendrier Moodle » : l'assistant explique où trouver l'URL |
| Voir ma progression | « Montre-moi mon dashboard » |
| Recevoir les notifications | Installer l'application **ntfy** et s'abonner au sujet donné par l'assistant |

**Si une conversation renvoie une erreur** (par exemple après avoir appuyé sur stop pendant une réponse) : ouvrir une **nouvelle conversation**.
