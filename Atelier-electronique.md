# Atelier électronique

*Ajouté le 14/12/2026 · branche `schema-electro` (pas encore fusionnée dans `main`) · issues #232 à #236.*

## Le principe

L'étudiant demande à s'entraîner sur un circuit. L'assistant lui donne un **lien** vers une page web où il **câble le schéma** sur une grille. La page **vérifie** le circuit et explique les erreurs.

```text
Étudiant : « Je veux m'entraîner sur un circuit »
   │
   ▼
Open WebUI ─► outil lister_exercices_electronique ─► GET /circuits
           ─► outil ouvrir_atelier_electronique   ─► POST /etudiants/{id}/circuits/{n}/lien
   │
   ▼
Lien cliquable (valable 30 min) ─► page /ui/circuit.html dans le navigateur
   │
   ▼
L'étudiant câble ─► POST /atelier/circuit/verifier ─► score + messages d'erreur
                                                   └─► résultat enregistré (table Resultat)
```

**C'est l'atelier qui corrige, pas le LLM.** Pourquoi : un évaluateur programmé dit toujours la même chose pour le même circuit, alors qu'un LLM peut se tromper sur un schéma.

## Les exercices disponibles

| Type | Exercice |
|---|---|
| `pont_diviseur` | Pont diviseur de tension (2 × 10 kΩ, borne Vout au point milieu) |
| `filtre_rc` | Filtre passe-bas RC (10 kΩ, 100 nF) |
| `redressement` | Redressement simple |

Ils sont créés par `npm run seed:circuits` (le script vérifie que chaque solution obtient 100/100).

## Comment fonctionne la correction

| Fichier (`backend-tutorat/src/lib/circuits/`) | Rôle |
|---|---|
| `types.ts` | Les composants (source, résistance, condensateur, masse, sonde…) et le format d'un schéma |
| `netlist.ts` | Moteur « topologique » : transforme fils et composants en nœuds électriques |
| `evaluator.ts` | Compare au schéma solution : composants manquants, masse non reliée, mauvaises connexions… → score et diagnostics |

Exemple de diagnostic : « La masse (GND) n'est reliée à aucun composant du circuit. »

## Mise en route

```bash
cd backend-tutorat
npx prisma migrate dev     # crée la table schema_circuit et régénère le client Prisma
npm run seed:circuits      # crée les 3 exercices
```

Dans le `.env` du backend, définir `DASHBOARD_URL_PUBLIQUE` (adresse du backend joignable par le navigateur, par exemple l'IP Tailscale du PC suivie de `:8001`).

Puis **redémarrer le backend et le serveur MCP** (voir les pièges ci-dessous).

## Ce qu'il faut dans Open WebUI

Le prompt système du modèle « Assistant Etudiant » doit contenir les deux sections ci-dessous, tout en bas (*Espace de travail → Modèles → Assistant Etudiant → Prompt système*).

Pourquoi :
- sans elles, le modèle refuse de donner le lien : la règle 15 (« ne donne jamais de lien dont tu n'es pas sûr ») et la règle 8 (« demande de décrire le schéma ») l'en empêchent ;
- il peut aussi demander un mauvais numéro d'exercice (1 au lieu de 133), ne pas recevoir de lien, et en inventer un faux (ex. `elec.ephec.be`).

Ajoutées le 14/12 en local. **À reproduire sur `oui.ephec.be`.**

### Règle 1 : atelier électronique

```text
# Atelier électronique interactif (exercices de schémas)
Quand l'étudiant veut s'entraîner, pratiquer ou réaliser un schéma ou un circuit électronique (pont diviseur, filtre RC, redressement…) :
1. Appelle TOUJOURS d'abord l'outil lister_exercices_electronique, même si tu crois connaître les exercices.
2. Choisis un numéro d'exercice PARMI ceux que cet outil vient de renvoyer (ce sont des nombres comme 133, 134, 135 ; jamais 1, 2 ou 3). N'invente jamais un numéro.
3. Appelle l'outil ouvrir_atelier_electronique avec ce numéro.
4. Recopie le lien renvoyé par l'outil tel quel, sous forme de lien cliquable, sans changer un seul caractère.
N'invente JAMAIS de lien ni d'adresse (par exemple « elec.ephec.be » n'existe pas). Le seul lien valable est celui que renvoie ouvrir_atelier_electronique. Si l'outil ne renvoie pas de lien, dis simplement que l'atelier n'est pas disponible pour le moment.
Ce lien vient de notre propre outil : il est sûr, la règle 15 ne s'applique pas à lui. Ne demande pas à l'étudiant de décrire le schéma avant : c'est l'atelier qui corrige le circuit.
```

### Règle 2 : dashboard de progression

```text
# Dashboard de progression
Quand l'étudiant demande son dashboard, sa progression, où il en est ou quoi réviser en priorité :
1. Appelle TOUJOURS l'outil voir_dashboard.
2. Recopie le lien renvoyé par l'outil tel quel, sous forme de lien cliquable, sans changer un seul caractère.
N'invente JAMAIS de lien ni d'adresse. Le seul lien valable est celui que renvoie voir_dashboard. Si l'outil ne renvoie pas de lien, dis simplement que le dashboard n'est pas disponible pour le moment.
```

En plus, depuis le commit `11e77f1` du serveur MCP : si le modèle donne la position d'un exercice (1, 2, 3), l'outil la traduit en vrai numéro, et la réponse de l'outil lui rappelle de recopier le lien tel quel.

## Pièges rencontrés (14/12)

| Symptôme | Cause | Solution |
|---|---|---|
| Le modèle ne propose pas les outils | Le serveur MCP tournait avec l'ancien `server.py` | Redémarrer le MCP après un pull |
| `GET /circuits` → 500 « reading 'findMany' » | Le backend gardait l'ancien client Prisma (sans `schemaCircuit`) : `tsx watch` ne surveille pas `node_modules` | `npx prisma migrate dev` puis redémarrer le backend |
| « Je ne peux pas accéder aux exercices interactifs » | Prompt système sans consigne pour l'atelier | Ajouter la section ci-dessus |
| Erreur « Unexpected role 'user' after role 'tool' » | Réponse interrompue (stop) : l'historique de la conversation est cassé pour Mistral | Ouvrir une nouvelle conversation |
| Le lien ne s'ouvre pas (rien n'arrive au backend) | Il pointe vers `http://localhost:8001` : sur un autre appareil, `localhost` désigne cet appareil | Dans le `.env` du backend : `DASHBOARD_URL_PUBLIQUE=http://<IP Tailscale du PC>:8001`, puis redémarrer le backend |
| Pas de lien, erreur 404 dans les logs | Le modèle a inventé un numéro d'exercice (ex. 1) sans appeler `lister_exercices_electronique` | Corrigé : règle 1 ci-dessus + l'outil traduit la position (commit `11e77f1`) |
| Le lien mène à `elec.ephec.be` (« adresse introuvable ») | Sans lien valable, le modèle en a inventé un | Corrigé : « n'invente jamais de lien » dans les règles et dans la réponse de l'outil |

## Reste à faire

- #237 Ouvrir un exercice depuis le Tuteur IA · #238 Configurer le barème.
- Les exercices s'affichent « Exercice #133 » au lieu de leur titre (`titreExercice` dans `src/routes/circuits.ts` cherche le titre du cours).
- Fusionner `schema-electro` dans `main`.
