# Sécurité

*Mise à jour : 14/12/2026.*

## Qui est l'étudiant ? (identité)

```text
Étudiant → Open WebUI ──► MCP ──(jeton + JWT d'identité)──► Backend ──► PostgreSQL
```

1. Open WebUI signe l'identité de l'utilisateur connecté dans un **JWT** (HS256, valable 5 min) et l'envoie au MCP dans l'en-tête `X-OpenWebUI-User-Jwt`.
2. Le MCP le transmet **tel quel**. Il ne demande jamais l'identifiant au LLM : sinon un étudiant pourrait dire « je suis l'étudiant n° 2 » et lire ses données.
3. Le backend **vérifie la signature** et en déduit l'étudiant. L'`{id}` d'une URL n'est pas cru sur parole.

| Réponse | Signification |
|---|---|
| **401** | Jeton incorrect, ou JWT absent / falsifié / expiré |
| **403** | Identité connue, mais accès interdit (ex. les données d'un autre étudiant) |

## Trois secrets différents

| Secret | Qui l'a | Sert à |
|---|---|---|
| `BACKEND_TOKEN` | backend + MCP | Appels faits au nom d'un étudiant (toujours avec son JWT) |
| `BACKEND_SERVICE_TOKEN` | backend + MCP | Boucle automatique du MCP : seulement `/agendas` et les rappels |
| `OPENWEBUI_JWT_SECRET` | backend + Open WebUI | Vérifier / signer le JWT. Le MCP n'en a **pas** besoin |

**Pourquoi trois secrets ?** Si l'un fuit, les autres protègent encore. Le backend refuse de démarrer si un secret manque, est trop court ou est identique à un autre.

Les secrets sont dans des fichiers `.env` **jamais commités** (`.env.example` montre le format).

## Liens signés (dashboard, atelier électronique)

Le backend fabrique un lien qui contient un jeton signé et **temporaire** (30 min pour l'atelier). Le navigateur de l'étudiant peut ouvrir la page sans compte, et le lien devient inutile une fois expiré.

## Autres protections

| Protection | Détail |
|---|---|
| HTTPS | Caddy chiffre l'accès à Open WebUI (port 3443) |
| SSRF | Le MCP n'accepte que des URL de calendrier sur `moodle.ephec.be` (`AGENDA_HOTE_AUTORISE`) |
| URL Moodle | Traitée comme un secret : l'assistant ne la répète jamais |
| Base de données | PostgreSQL n'écoute que sur `127.0.0.1` |
| RGPD | Aucun nom ni matricule demandé |

## Points à améliorer

- Les logs `httpx` du MCP affichent l'URL Moodle complète, jeton compris : passer le logger `httpx` en `WARNING`.
- Certificat auto-signé : la station doit désactiver la vérification (`OPENWEBUI_VERIF_SSL=0`).
