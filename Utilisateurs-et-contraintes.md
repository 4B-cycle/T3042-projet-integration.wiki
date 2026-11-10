# Utilisateurs et contraintes

## Personas

| Persona | Profil | Besoin principal | Ce que l'assistant lui apporte |
|---|---|---|---|
| **Léa, étudiante de bachelier** | 1re année, découvre l'électronique, se décourage vite | Comprendre sans se sentir jugée | Explications pas à pas, indices progressifs, exercices de son niveau |
| **Yanis, étudiant débordé** | Travaille à côté de ses études, oublie des remises | Ne plus rater de deadline | Import Moodle automatique, notifications 72 h / 24 h / 2 h avant |
| **Le professeur du cours** | Veut que les étudiants travaillent eux-mêmes | Un outil qui ne fait pas les devoirs à leur place | Mode professeur, réponses basées sur **ses** supports |
| **Administrateur (le groupe)** | Configure la plateforme | Ajouter un cours, changer de modèle | Configuration via l'interface Open WebUI |

## Contraintes

| Type | Contrainte | Conséquence |
|---|---|---|
| Pédagogique | Ne jamais donner directement la réponse à un exercice, un test ou un labo | Règles du *prompt système* + tests dédiés |
| Infrastructure | Pas de serveur Linux dédié dans le projet | Tout tourne en **Docker** sur nos PC, puis sur `oui.ephec.be` |
| Infrastructure | Open WebUI de l'EPHEC : pas de droits admin au départ | On teste en local, puis on reproduit la configuration sur `oui.ephec.be` |
| Budget | Gratuit ou presque | LLM fourni par le professeur / offres gratuites ; ntfy gratuit |
| Données | Données d'étudiants (RGPD) | Aucun nom ni matricule demandé ; URL Moodle traitée comme un secret |
| Matériel | Raspberry Pi + composants simples | Le robot appelle le serveur par le réseau ; il ne fait pas tourner le LLM |
