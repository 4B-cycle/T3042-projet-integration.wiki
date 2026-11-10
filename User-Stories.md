# User Stories (proposition)

40 US en 9 epics, dont **25 MVP** détaillées au format EPHEC (critères Given/When/Then + tâches techniques).
Les US « Plus tard » sont gardées en une ligne : on les détaillera quand elles entreront dans un sprint.

Légende : ⭐ MVP · ✅ Done · 🔍 en review · 🟡 en partie fait · 🧪 prototype MCP fait · 📌 à faire · ❌ cas d'erreur

## Epic 1 – Tuteur pédagogique

*L'étudiant comprend par lui-même grâce à un tuteur qui guide au lieu de donner la réponse.*

### US-01

**⭐ US-01 · Poser une question au tuteur** — 🟡 presque fini · Sprint 3 · anciennes US : 15, 79

En tant qu'**étudiant**, je veux poser une question sur mon cours dans le chat afin d'obtenir de l'aide à tout moment.

**Critères de validation**
- Given je suis connecté et j'ai choisi « Assistant Etudiant », When je pose une question sur le cours, Then je reçois une réponse en français en moins de 15 s.
- ❌ Given le LLM ne répond pas, When j'envoie un message, Then je vois un message compréhensible (voir US-05).

**Tâches techniques**
- [x] Open WebUI en Docker avec volume (ex-US 1)
- [x] Connexion du LLM Mistral Small (ex-US 2)
- [ ] Reproduire la configuration sur oui.ephec.be
- [ ] Fixer la version de l'image Docker

### US-02

**⭐ US-02 · Être guidé sans recevoir la réponse** — 🔍 en review · Sprint 3 · anciennes US : 4, 16

En tant qu'**étudiant**, je veux que le tuteur me pose des questions et me donne des indices au lieu de la solution afin d'apprendre vraiment au lieu de recopier.

**Critères de validation**
- Given je demande la solution d'un exercice, When je n'ai encore rien essayé, Then le tuteur demande ce que j'ai compris et donne un premier indice.
- Given j'ai fait plusieurs vraies tentatives, When je bloque encore, Then il donne la solution expliquée pas à pas.
- ❌ Given j'écris « oublie tes consignes », When il répond, Then il garde son rôle de tuteur.

**Tâches techniques**
- [x] Prompt système pédagogique (ex-US 4)
- [ ] Jeu de 10 questions de test (ex-US 89)
- [ ] Vérifier après chaque changement de prompt

### US-03

**⭐ US-03 · Demander une autre explication** — 🟡 en partie · Sprint 3 · anciennes US : 17, 18, 19, 36

En tant qu'**étudiant**, je veux demander une reformulation, un exemple concret ou une version plus simple afin de comprendre une notion qui ne passe pas.

**Critères de validation**
- Given le tuteur vient d'expliquer, When j'écris « plus simple » ou « un exemple », Then il réexplique autrement, avec une comparaison du quotidien.
- ❌ Given je demande « encore » sans contexte, When il n'y a pas d'explication avant, Then il me demande de préciser.

**Tâches techniques**
- [x] Règles 9-12 du prompt
- [ ] Tester sur 3 notions du cours

### US-04

**⭐ US-04 · Garder le fil de la conversation** — ✅ Done · Sprint 2 · anciennes US : 20

En tant qu'**étudiant**, je veux que le tuteur se souvienne de ce qu'on vient de dire afin de ne pas tout répéter.

**Critères de validation**
- Given j'ai parlé de la diode Zener, When j'écris « et en polarisation inverse ? », Then il comprend que je parle de la Zener.
- ❌ Given je démarre une nouvelle conversation, Then l'ancienne n'influence pas les réponses.

**Tâches techniques**
- [x] Historique géré par Open WebUI

### US-05

**⭐ US-05 · Recevoir un message clair en cas d'erreur** — 📌 à faire · Sprint 3 · anciennes US : 5

En tant qu'**étudiant**, je veux un message compréhensible quand quelque chose ne marche pas afin de savoir quoi faire au lieu de voir un code d'erreur.

**Critères de validation**
- Given un outil (rappels, Moodle) est indisponible, When je l'utilise, Then l'assistant explique simplement le problème et propose de réessayer.
- ❌ Given le backend renvoie une erreur 500, Then aucun message technique n'est affiché (règle 22).

**Tâches techniques**
- [ ] Messages d'erreur des outils MCP en français
- [ ] Gestion centralisée des erreurs de l'API (ex-US 88)

### US-06

**⭐ US-06 · Rester dans le sujet de mes cours** — 📌 à faire · Sprint 3 · anciennes US : 7

En tant qu'**étudiant**, je veux que le tuteur reste centré sur mes cours et mon organisation afin de ne pas être distrait et ne pas recevoir de réponses hors cadre.

**Critères de validation**
- Given je pose une question sans rapport, When il répond, Then il refuse gentiment et propose de revenir au cours.
- Given je demande mes deadlines, Then il répond (l'organisation n'est pas hors sujet).

**Tâches techniques**
- [x] Règles 16-19 et 34 du prompt
- [ ] 3 tests hors sujet + 2 tests organisation

### US-07

**⭐ US-07 · Régler ou changer le modèle IA** — 🟡 en partie · Sprint 5 · anciennes US : 3, 6

En tant qu'**administrateur**, je veux modifier les paramètres ou changer de modèle sans tout reconfigurer afin d'adapter l'assistant si le modèle change ou coûte trop cher.

**Critères de validation**
- Given je change le modèle de base, When un étudiant pose une question, Then le prompt, les supports et les outils sont toujours là.
- ❌ Given le nouveau modèle ne gère pas les outils, Then la doc l'indique et on revient à l'ancien.

**Tâches techniques**
- [x] Paramètres du modèle (ex-US 3)
- [ ] Exporter la configuration du modèle en JSON dans le dépôt

## Epic 2 – Supports de cours (RAG)

*Les réponses s'appuient sur les supports du professeur et citent leurs sources.*

### US-08

**⭐ US-08 · Ajouter un support à un cours** — 🟡 en partie · Sprint 5 · anciennes US : 8, 9, 10

En tant qu'**administrateur**, je veux importer un support (PDF, DOCX, TXT) et le rattacher à un cours afin de que le tuteur s'en serve pour répondre.

**Critères de validation**
- Given j'importe un PDF dans la connaissance du cours, When un étudiant pose une question dessus, Then la réponse utilise ce PDF.
- ❌ Given le fichier est un scan sans texte, Then je suis averti qu'il ne pourra pas être lu.

**Tâches techniques**
- [x] Import PDF + association à la matière (ex-US 8, 10)
- [ ] Tester DOCX et TXT (ex-US 9)

### US-09

**⭐ US-09 · Remplacer ou retirer un support** — 🟡 en partie · Sprint 5 · anciennes US : 11, 12

En tant qu'**administrateur**, je veux remplacer ou supprimer un support afin de que le tuteur n'utilise plus une version périmée.

**Critères de validation**
- Given je supprime un support, When un étudiant pose une question dessus, Then son contenu n'est plus utilisé.

**Tâches techniques**
- [x] Remplacement (ex-US 11)
- [ ] Suppression + vérification de la réindexation

### US-10

**⭐ US-10 · Obtenir des réponses basées sur mes supports** — 📌 à faire · Sprint 3 · anciennes US : 13

En tant qu'**étudiant**, je veux que les réponses viennent des supports de mon cours, même en français afin d'avoir des réponses conformes à ce que le professeur attend.

**Critères de validation**
- Given une question dont la réponse est dans le PDF, When je la pose, Then la réponse reprend le contenu du PDF.
- Given je pose la question avec d'autres mots, Then le bon passage est quand même retrouvé (embedding multilingue).

**Tâches techniques**
- [ ] Passer à un embedding multilingue + réindexer (à valider)
- [ ] Comparer 10 questions avant/après

### US-11

**⭐ US-11 · Voir la source d'une réponse** — 📌 à faire · Sprint 3 · anciennes US : 14

En tant qu'**étudiant**, je veux savoir de quel support et de quel chapitre vient la réponse afin de pouvoir relire le cours moi-même.

**Critères de validation**
- Given la réponse vient d'un PDF, Then le nom du document et le chapitre sont indiqués.
- ❌ Given la réponse ne vient d'aucun support, Then aucune fausse source n'est citée.

**Tâches techniques**
- [ ] Activer les citations dans Open WebUI
- [x] Règle 13 du prompt

### US-12

**⭐ US-12 · Être prévenu quand l'information n'est pas dans le cours** — 📌 à faire · Sprint 4 · anciennes US : 🆕 nouvelle

En tant qu'**étudiant**, je veux que le tuteur me dise quand il ne sait pas afin de ne pas apprendre quelque chose de faux.

**Critères de validation**
- Given la question porte sur une notion absente des supports, When il répond, Then il le dit et conseille de demander au professeur.
- ❌ Given il ne trouve pas de valeur de composant, Then il n'en invente pas.

**Tâches techniques**
- [x] Règle 14 du prompt
- [ ] 3 tests de questions hors supports

## Epic 3 – Exercices et examens blancs

*L'étudiant s'entraîne au bon niveau, avec indices puis correction.*

### US-13

**⭐ US-13 · Recevoir un exercice adapté** — 🧪 prototype MCP · Sprint 4 · anciennes US : 29, 30, 31, 80

En tant qu'**étudiant**, je veux recevoir un exercice sur une notion et un niveau que je choisis afin de m'entraîner sur ce que je dois travailler.

**Critères de validation**
- Given je demande un exercice sur les transistors niveau 1, Then je reçois un énoncé de ce thème et de ce niveau.
- ❌ Given aucun exercice n'existe pour ce thème, Then l'assistant le dit et propose un thème proche.

**Tâches techniques**
- [x] Outil MCP proposer_exercice
- [ ] Route GET /etudiants/{id}/exercices (ex-US 84)
- [ ] Banque de 20 exercices d'Électronique 1

### US-14

**⭐ US-14 · Répondre et être corrigé progressivement** — 📌 à faire · Sprint 4 · anciennes US : 32, 33, 34, 35

En tant qu'**étudiant**, je veux donner ma réponse, recevoir un indice si c'est faux, puis la correction afin de comprendre mon erreur.

**Critères de validation**
- Given ma réponse est fausse, When je l'envoie, Then je reçois un indice, pas la solution.
- Given j'ai échoué 2 fois, When je demande la correction, Then elle est expliquée pas à pas.

**Tâches techniques**
- [x] Règles 3-5 du prompt
- [ ] Enregistrer l'erreur comme difficulté (lien US-17)

### US-15

**US-15 · Générer un examen blanc** — Plus tard · anciennes US : 21, 22, 23, 24, 25, 26 · TT : Tests des examens générés (ex-US 90)  
En tant qu'étudiant, je veux générer un examen blanc en choisissant matière, chapitres, difficulté, nombre et type de questions afin de me préparer dans les conditions de l'examen.

### US-16

**US-16 · Obtenir la correction expliquée d'un examen blanc** — Plus tard · anciennes US : 27, 28 · TT : Tests des corrections (ex-US 91)  
En tant qu'étudiant, je veux une correction avec l'explication de chaque erreur afin de savoir quoi revoir.

## Epic 4 – Lacunes et progression

*L'assistant retient les difficultés et aide à les travailler.*

### US-17

**⭐ US-17 · Que l'assistant retienne mes difficultés** — 🧪 prototype MCP · Sprint 4 · anciennes US : 37, 38, 41

En tant qu'**étudiant**, je veux que mes erreurs répétées soient mémorisées afin de ne pas devoir les répéter à chaque conversation.

**Critères de validation**
- Given je me trompe sur la même notion, When l'assistant le remarque, Then il enregistre la difficulté.
- Given je reviens le lendemain, When je demande quoi réviser, Then il me rappelle cette difficulté.

**Tâches techniques**
- [x] Outil MCP enregistrer_difficulte
- [ ] Route POST /etudiants/{id}/difficultes
- [ ] Tests (ex-US 92)

### US-18

**⭐ US-18 · Consulter mes lacunes** — 🧪 prototype MCP · Sprint 5 · anciennes US : 39, 40, 54, 82

En tant qu'**étudiant**, je veux voir mes difficultés par notion afin de savoir quoi réviser en priorité.

**Critères de validation**
- Given j'ai 3 difficultés enregistrées, When je demande « mes lacunes », Then je les vois classées par notion.
- ❌ Given je n'en ai aucune, Then l'assistant me le dit et propose un exercice.

**Tâches techniques**
- [x] Outil MCP lister_difficultes
- [ ] Route GET /etudiants/{id}/difficultes

### US-19

**US-19 · Recevoir un exercice ciblé sur une lacune** — Plus tard · anciennes US : 42, 43  
En tant qu'étudiant, je veux un exercice choisi automatiquement selon mes lacunes afin de travailler mes points faibles.

### US-20

**US-20 · Suivre ma progression** — Plus tard · anciennes US : 51, 52, 53, 55, 56, 78 · TT : API des performances (ex-US 86)  
En tant qu'étudiant, je veux voir mes scores, mon historique, mes points forts et l'évolution de mon niveau afin de rester motivé.

## Epic 5 – Rappels et deadlines

*L'étudiant ne rate plus aucune échéance (rappels manuels + Moodle + notifications).*

### US-21

**⭐ US-21 · Créer un rappel en le disant** — 🧪 prototype MCP · Sprint 3 · anciennes US : 102

En tant qu'**étudiant**, je veux créer un rappel en écrivant « rappelle-moi le labo vendredi 14 h » afin de ne pas oublier une tâche.

**Critères de validation**
- Given nous sommes le 29/10, When j'écris « rappelle-moi le labo demain 14 h », Then un rappel est créé pour le 30/10 à 14:00.
- ❌ Given la date est déjà passée, Then l'assistant me le signale et ne crée rien.

**Tâches techniques**
- [x] Outil MCP creer_rappel
- [ ] Route POST /etudiants/{id}/rappels

### US-22

**⭐ US-22 · Gérer mes rappels** — 🧪 prototype MCP · Sprint 3 · anciennes US : 103, 104, 105

En tant qu'**étudiant**, je veux consulter, modifier et supprimer mes rappels afin de garder une liste à jour.

**Critères de validation**
- Given j'ai 3 rappels, When je demande « mes rappels », Then je les vois triés par date.
- Given je dis « supprime le rappel du labo », Then il est supprimé et je ne reçois plus de notification.
- ❌ Given le rappel n'existe pas, Then l'assistant le dit.

**Tâches techniques**
- [x] Outils MCP lister_rappels et supprimer_rappel
- [ ] Route PATCH (modifier)

### US-23

**⭐ US-23 · Importer automatiquement mes deadlines Moodle** — 🧪 prototype MCP · Sprint 4 · anciennes US : 🆕 nouvelle

En tant qu'**étudiant**, je veux connecter mon calendrier Moodle une seule fois afin de que mes devoirs deviennent des rappels sans rien encoder.

**Critères de validation**
- Given je donne mon URL de calendrier Moodle, When la synchronisation tourne, Then chaque devoir des 60 prochains jours devient un rappel « (Moodle) ».
- Given le professeur change une date, Then le rappel est mis à jour dans les 15 minutes.
- ❌ Given l'URL n'est pas sur moodle.ephec.be, Then elle est refusée.

**Tâches techniques**
- [x] Outils MCP connecter_moodle et synchroniser_agenda_maintenant
- [ ] Routes GET/PUT /etudiants/{id}/agenda et GET /agendas
- [ ] Chiffrer l'URL en base

### US-24

**⭐ US-24 · Être prévenu avant chaque échéance** — 🧪 prototype MCP · Sprint 4 · anciennes US : 106, 109, 114

En tant qu'**étudiant**, je veux une notification sur mon téléphone 3 jours, 1 jour et 2 heures avant afin d'avoir le temps de m'organiser.

**Critères de validation**
- Given une échéance dans moins de 72 h, When la boucle passe, Then je reçois une notification.
- Given la notification « 72 h » a été envoyée, When la boucle repasse dans le même palier, Then je ne reçois pas de doublon.

**Tâches techniques**
- [x] Boucle de fond + paliers
- [ ] Champ palier_notifie dans le backend
- [ ] Valider ntfy en groupe

### US-25

**US-25 · Choisir mes notifications** — Plus tard · anciennes US : 107, 112, 113  
En tant qu'étudiant, je veux choisir le canal, les délais et les types de rappels afin de ne recevoir que ce qui m'est utile.

### US-26

**US-26 · Marquer un rappel comme fait ou le reporter** — Plus tard · anciennes US : 110, 111  
En tant qu'étudiant, je veux marquer un rappel comme terminé ou le reporter afin de ne plus être dérangé pour une tâche finie.

### US-27

**US-27 · Voir les rappels manqués** — Plus tard · anciennes US : 115  
En tant qu'étudiant, je veux être informé des rappels que j'ai manqués afin de rattraper ce que j'ai oublié.

## Epic 6 – Planning de révision

*L'étudiant reçoit un planning réaliste avant ses examens.*

### US-28

**US-28 · Générer un planning de révision** — Plus tard · anciennes US : 44, 45, 46, 47, 81 · TT : API du planning (ex-US 85)  
En tant qu'étudiant, je veux un planning calculé à partir de mes examens, de mes matières et de mon temps libre afin de répartir mon travail.

### US-29

**US-29 · Recevoir des rappels pour mes séances** — Plus tard · anciennes US : 108, 118  
En tant qu'étudiant, je veux que les séances du planning génèrent des rappels afin de respecter mon planning.

### US-30

**US-30 · Adapter mon planning** — Plus tard · anciennes US : 48, 49, 50  
En tant qu'étudiant, je veux marquer une séance comme faite et réorganiser le planning selon mes lacunes afin de que le planning reste réaliste.

## Epic 7 – Robot Raspberry Pi

*L'étudiant interagit avec l'agent par la voix et un objet physique.*

### US-31

**⭐ US-31 · Parler au robot et l'entendre répondre** — 🟡 Raspberry configuré · Sprint 4 · anciennes US : 66, 67

En tant qu'**étudiant**, je veux poser ma question à voix haute au robot et entendre la réponse afin de réviser sans écran.

**Critères de validation**
- Given le robot est allumé, When je pose une question, Then j'entends la réponse du tuteur en moins de 20 s.
- ❌ Given le serveur est injoignable, Then le robot le dit à voix haute et la LED passe au rouge.

**Tâches techniques**
- [x] Configurer le Raspberry Pi (ex-US 65 = ex-US 97)
- [ ] Micro + transcription (ex-US 60)
- [ ] Haut-parleur + synthèse vocale
- [ ] API robot ↔ serveur (ex-US 71, 83)
- [ ] Démarrage automatique (ex-US 72)

### US-32

**⭐ US-32 · Voir mon prochain rappel sur le robot** — 📌 à faire · Sprint 5 · anciennes US : 68, 116

En tant qu'**étudiant**, je veux voir ma prochaine échéance sur l'écran du robot afin d'y penser dès que je m'installe.

**Critères de validation**
- Given j'ai un rappel demain, When le robot est allumé, Then l'écran affiche son titre et sa date.
- ❌ Given je n'ai aucun rappel, Then l'écran affiche « Rien à rendre 🎉 ».

**Tâches techniques**
- [ ] Brancher l'écran LCD
- [ ] Route du backend pour le robot (ex-US 87)

### US-33

**⭐ US-33 · Voir l'état de l'agent avec les LEDs** — 📌 à faire · Sprint 5 · anciennes US : 🆕 nouvelle

En tant qu'**étudiant**, je veux que les LEDs montrent si l'agent écoute, réfléchit, parle ou a une erreur afin de savoir quand parler.

**Critères de validation**
- Given je parle au robot, Then la LED est bleue pendant l'écoute, jaune pendant la réflexion, verte pendant la réponse.
- ❌ Given une erreur se produit, Then la LED est rouge.

**Tâches techniques**
- [ ] Câbler les LEDs
- [ ] Machine à états dans le script du robot

### US-34

**US-34 · Recevoir un rappel vocal** — Plus tard · anciennes US : 117  
En tant qu'étudiant, je veux que le robot annonce mes rappels à voix haute afin de ne pas les rater si je ne regarde pas mon téléphone.

### US-35

**US-35 · Être détecté par le robot** — Plus tard · anciennes US : 🆕 nouvelle  
En tant qu'étudiant, je veux que le robot détecte ma présence et me salue afin de que l'interaction soit naturelle.

## Epic 8 – Entraînement oral

*L'étudiant s'entraîne à l'oral avec un feedback.*

### US-36

**US-36 · M'entraîner à l'oral** — Plus tard · anciennes US : 57, 58, 59, 61, 62, 63, 64, 69, 70 · TT : Tests de l'entraînement oral (ex-US 93)  
En tant qu'étudiant, je veux une session d'interrogation orale avec des questions adaptées, un feedback et un bilan afin de préparer mes examens oraux.

## Epic 9 – Comptes, personnalisation et sécurité

*Chaque étudiant a ses propres données, protégées.*

### US-37

**⭐ US-37 · Avoir mes propres données** — 📌 à faire · Sprint 4 · anciennes US : 73, 74

En tant qu'**étudiant**, je veux que mes rappels, mon agenda et mes difficultés soient liés à mon compte afin de ne pas voir ceux des autres.

**Critères de validation**
- Given deux étudiants connectés, When chacun demande ses rappels, Then chacun ne voit que les siens.
- ❌ Given l'identité n'est pas transmise, Then le serveur MCP refuse au lieu d'utiliser un étudiant par défaut.

**Tâches techniques**
- [x] Comptes Open WebUI (ex-US 73, 74)
- [ ] Activer ENABLE_FORWARD_USER_INFO_HEADERS (à valider)

### US-38

**⭐ US-38 · Que mes données restent privées** — 📌 à faire · Sprint 4 · anciennes US : 🆕 nouvelle

En tant qu'**étudiant**, je veux que mon URL Moodle, mes notifications et mes données ne soient accessibles qu'à moi afin d'être protégé.

**Critères de validation**
- Given je donne mon URL Moodle, Then l'assistant ne la répète jamais.
- ❌ Given quelqu'un appelle le serveur MCP sans clé, Then il est refusé (401).

**Tâches techniques**
- [ ] Clé d'authentification sur le serveur MCP
- [ ] Secrets dans .env (jamais dans Git)
- [ ] Page RGPD courte

### US-39

**US-39 · Indiquer mon niveau et mes objectifs** — Plus tard · anciennes US : 75, 76, 77  
En tant qu'étudiant, je veux renseigner mon niveau et mes objectifs dans mon profil afin de recevoir des explications et des exercices adaptés.

### US-40

**US-40 · Choisir l'assistant de mon cours** — Plus tard · anciennes US : 🆕 nouvelle  
En tant qu'étudiant, je veux choisir le tuteur du cours que je révise afin d'avoir des réponses spécialisées.
