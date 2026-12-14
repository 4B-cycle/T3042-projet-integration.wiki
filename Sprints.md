# Sprints

*Mise à jour : 14/12/2026.*

| Sprint | Dates | Objectif | État |
|---|---|---|---|
| Sprint 1 | jusqu'au 05/10 | Analyse : description, backlog, epics | Terminé |
| Sprint 2 | 06/10 au 19/10 | Socle IA : Open WebUI, LLM, comportement pédagogique, supports | Terminé |
| Sprint 3 | 20/10 au 11/11 | Un tuteur fiable qui cite ses sources + rappels manuels | Terminé |
| Sprint 4 | 11/11 au 25/11 | Exercices, difficultés, Moodle + notifications, station qui parle, une identité par étudiant | Terminé |
| Sprint 5 | 25/11 au 09/12 | Lacunes, station (écran + LEDs), finitions et démo | Terminé |
| Après le sprint 5 | 10/12 au 14/12 | Atelier électronique (schémas corrigés) | En cours (branche `schema-electro`) |

---

## Sprint 2 — bilan

**Objectif :** un assistant pédagogique utilisable dans Open WebUI avec les supports du cours.

| Résultat | Anciennes US | Dans le backlog proposé |
|---|---|---|
|  Done (9) | 1, 2, 3, 4, 8, 10, 11, 19, 20 | US-01 (TT), US-02, US-03, US-04, US-07, US-08, US-09 |
|  Done hors sprint | 97 (Raspberry Pi configuré) | TT de US-31 |
|  In review (2) | 15, 16 | US-01, US-02 |
|  Non terminées (20) | 5, 6, 7, 9, 12, 13, 14, 17, 18, 78 à 88 | Réparties dans les Sprints 3 à 5 ou en « Plus tard » |

**Rétrospective proposée**
-  Le socle fonctionne : Open WebUI, le LLM et le prompt pédagogique sont en place.
-  Trop d'US engagées (31) pour 2 semaines, et 14 d'entre elles n'avaient pas de responsable.
-  Action : n'engager que des US **assignées **.

---

## Plan proposé pour les Sprints 3 à 5

| Sprint | US | Pourquoi dans cet ordre |
|---|---|---|
| **Sprint 3** | [US-01](User-Stories#us-01), [US-02](User-Stories#us-02), [US-03](User-Stories#us-03), [US-05](User-Stories#us-05), [US-06](User-Stories#us-06), [US-10](User-Stories#us-10), [US-11](User-Stories#us-11), [US-21](User-Stories#us-21), [US-22](User-Stories#us-22) | D'abord un tuteur fiable : c'est le cœur du projet. Les rappels manuels sont déjà prototypés. |
| **Sprint 4** | [US-12](User-Stories#us-12), [US-13](User-Stories#us-13), [US-14](User-Stories#us-14), [US-17](User-Stories#us-17), [US-23](User-Stories#us-23), [US-24](User-Stories#us-24), [US-31](User-Stories#us-31), [US-37](User-Stories#us-37), [US-38](User-Stories#us-38) | US-37/38 sont nécessaires avant d'ouvrir Moodle à plusieurs étudiants. Le robot commence tôt, car le matériel prend du temps. |
| **Sprint 5** | [US-07](User-Stories#us-07), [US-08](User-Stories#us-08), [US-09](User-Stories#us-09), [US-18](User-Stories#us-18), [US-32](User-Stories#us-32), [US-33](User-Stories#us-33) | Finitions plus légères, pour garder du temps pour la démo. |


---

## Sprints 3 à 5 : ce qui a été livré

D'après l'historique Git du dépôt. La rétrospective de chaque sprint est à compléter par le groupe.

| Période | Livré |
|---|---|
| Sprint 3 (20/10 au 11/11) | Serveur MCP (rappels, Moodle, ntfy) ; backend avec Swagger et premiers tests ; route des examens |
| Sprint 4 (11/11 au 25/11) | Liaison MCP et backend (12/11) ; station : `demo.py` à `demo4.py` (voix, accessibilité, potentiomètre, LDR, présence PIR, HTTPS) |
| Sprint 5 (25/11 au 09/12) | Identité par JWT et Moodle par jeton (28/11) ; dashboard de progression (03/12 au 05/12) ; bouton RÉPÉTER (08/12) |
| Après (10/12 au 14/12) | Station rangée en `modules/` et `tests/`, écran (11/12) ; atelier électronique : modèle, moteur, évaluateur, interface, Swagger, outils MCP (12/12 au 14/12) |

**Rétrospective sprints 3 à 5 :** à compléter.
