# Installation et utilisation

## Prérequis

- Docker Desktop
- Python 3.12 ou plus récent (pour le serveur MCP)
- Une clé pour le LLM (à demander au groupe ; **jamais** dans Git)

## 1. Open WebUI

```bash
docker run -d -p 3000:8080 -v open-webui:/app/backend/data --name open-webui ghcr.io/open-webui/open-webui:main
```

Ouvrir http://localhost:3000 et créer le compte admin.

**Pourquoi le volume `-v` ?** Sans lui, les conversations et réglages sont perdus quand on supprime le conteneur.

## 2. Modèle « Assistant Etudiant »

*Espace de travail → Modèles → +* :
- modèle de base : Mistral Small 2503 ;
- prompt système : celui du dépôt ;
- connaissances : les PDF du cours ;
- outils : « Outils Assistant Etudiant ».

## 3. Serveur MCP

```bash
cd mcp-server
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
.venv\Scripts\python server.py
```

Il écoute sur `http://localhost:8200/mcp`.

**Pourquoi 8200 et pas 8000 ?** Windows réserve la plage de ports 7918-8017 sur certains PC.

Dans Open WebUI, aller dans *Réglages admin → Outils → +* :
- URL : `http://host.docker.internal:8200/mcp` ;
- type : MCP.

**Pourquoi `host.docker.internal` ?** Open WebUI tourne dans Docker : pour lui, `localhost`, c'est le conteneur lui-même.

### Tester sans le vrai backend

```bash
.venv\Scripts\python faux_backend.py
set BACKEND_URL=http://localhost:9001
.venv\Scripts\python server.py
```

## 4. Utilisation (côté étudiant)

| Je veux… | Exemple de message |
|---|---|
| Comprendre une notion | « Explique-moi la diode Zener » |
| M'entraîner | « Propose-moi un exercice sur les transistors » |
| Ajouter un rappel | « Rappelle-moi le labo vendredi à 14 h » |
| Voir mes deadlines | « Quelles sont mes prochaines deadlines ? » |
| Connecter Moodle | « Je veux connecter mon calendrier Moodle » : l'assistant explique où trouver l'URL |
| Recevoir les notifications | Installer l'application **ntfy** et s'abonner au sujet donné par l'assistant |
