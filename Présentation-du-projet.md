# Présentation du projet

## Le problème

Un étudiant jongle entre plusieurs cours, des dizaines de deadlines sur Moodle et des notions difficiles à revoir seul. Un chatbot classique **donne la réponse** : l'étudiant recopie, mais n'apprend pas.

## Notre solution

**AI Student Assistant** est un agent IA qui :

1. **Accompagne l'apprentissage** : il guide avec des questions et des indices (mode professeur), s'appuie sur les supports du cours (RAG) et propose des exercices adaptés aux difficultés détectées.
2. **Organise les études** : il gère les rappels, importe automatiquement les deadlines Moodle et prévient l'étudiant sur son téléphone avant chaque échéance.
3. **Existe physiquement** : une mini-station Raspberry Pi (micro, haut-parleur, écran, LEDs) sert d'interface vocale.

> *Une IA qui ne se contente pas de répondre aux questions, mais qui accompagne l'étudiant dans son parcours.*

## Périmètre (MVP pour la fin du quadrimestre)

| Dans le MVP | Plus tard (si le temps le permet) |
|---|---|
| Chat pédagogique dans Open WebUI | Examens blancs complets |
| Un cours pilote avec ses supports (RAG) | Plusieurs cours, avec un profil par cours |
| Rappels manuels + import Moodle + notification | Planning de révision adaptatif |
| Exercices et mémorisation des difficultés (outils MCP) | Tableau de bord de progression |
| Robot : écoute, réponse vocale, affichage d'un rappel | Détection de présence, mouvements |***

## Fonctionnalités par epic

| Domaine | Epics |
|---|---|
|  Assistant IA | 1 Plateforme IA · 3 Assistant conversationnel |
|  Apprentissage | 2 Cours et connaissances · 4 Examens · 5 Exercices · 6 Lacunes · 8 Progression · 9 Entraînement oral |
|  Organisation | 7 Planificateur · 16 Rappels |
|  Robot | 10 Station Raspberry Pi |
|  Socle | 11 Utilisateurs · 12 Interface · 13 Backend / API · 14 Tests · 15 Déploiement et documentation |

