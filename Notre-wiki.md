# AI Student Assistant

Compagnon d'étude intelligent intégré dans un **mini-robot physique**, qui accompagne l'étudiant dans son apprentissage et son organisation.

## Objectif

Aller plus loin qu'un simple chatbot : un assistant IA personnalisé qui comprend le contexte de l'étudiant, l'aide à réviser, organise son travail et interagit avec lui par la voix et un objet physique.

## Fonctionnalités

- **Assistant IA** : conversation en langage naturel, mémoire du profil, explications adaptées au niveau, mode professeur (guide sans donner directement la réponse).
- **Apprentissage** : import de cours et PDF, recherche dans les documents (RAG), résumés, fiches, quiz, examens blancs, exercices adaptés aux difficultés détectées.
- **Organisation** : tâches, deadlines, planning d'étude adaptatif, rappels.
- **Mini-robot** : commandes vocales, réponses parlées, affichage des rappels, détection de présence, LEDs pour représenter l'état de l'agent.

## Architecture

Robot → Wi-Fi → réseau local → serveur central (agent IA, base de données, API), avec un LLM et un RAG côté serveur.


## Vision

> Une IA qui ne se contente pas de répondre aux questions, mais qui accompagne l'étudiant dans son parcours.

# Partie 3 Backlog

[lien vers le GitHub Project](https://github.com/users/4B-cycle/projects/1/settings)


## Vue d'ensemble

| # | Epic | User Stories |
|---|---|---:|
| 1 | Gestion des cours | 5 |
| 2 | Recherche documentaire / RAG | 5 |
| 3 | Agent IA | 6 |
| 4 | Génération de questions d'examen | 7 |
| 5 | Entraînement et progression | 5 |
| 6 | Gestion des utilisateurs | 5 |
| 7 | Interface utilisateur | 6 |
| 8 | Authentification et sécurité | 4 |
| 9 | Backend / API | 5 |
| 10 | Base de données | 5 |
| 11 | Tests et qualité | 5 |
| 12 | Déploiement et infrastructure | 4 |
| 13 | Documentation | 4 |
| 14 | Gestion du projet | 2 |

**Total : 68 User Stories**

---

## 1. Gestion des cours

- **US-01** — Importer un support de cours
- **US-02** — Consulter les supports disponibles
- **US-03** — Supprimer un support de cours
- **US-04** — Organiser les supports par cours
- **US-05** — Mettre à jour un support

## 2. Recherche documentaire / RAG

- **US-06** — Indexer les supports de cours
- **US-07** — Rechercher des informations dans les cours
- **US-08** — Utiliser le contexte pertinent dans une réponse
- **US-09** — Afficher les sources utilisées
- **US-10** — Indiquer lorsqu'une information est absente

## 3. Agent IA

- **US-11** — Poser une question à l'agent
- **US-12** — Recevoir une réponse compréhensible
- **US-13** — Demander une explication supplémentaire
- **US-14** — Maintenir le contexte d'une conversation
- **US-15** — Réinitialiser une conversation
- **US-16** — Éviter les réponses hors contexte

## 4. Génération de questions d'examen

- **US-17** — Générer une question d'examen
- **US-18** — Choisir le niveau de difficulté
- **US-19** — Choisir le type de question
- **US-20** — Générer plusieurs questions
- **US-21** — Générer un examen blanc
- **US-22** — Afficher la correction
- **US-23** — Obtenir une explication de la correction

## 5. Entraînement et progression

- **US-24** — Répondre à une question générée
- **US-25** — Obtenir un score
- **US-26** — Consulter mon historique d'entraînement
- **US-27** — Identifier mes difficultés
- **US-28** — Générer un entraînement personnalisé

## 6. Gestion des utilisateurs

- **US-29** — Créer un compte
- **US-30** — Se connecter
- **US-31** — Se déconnecter
- **US-32** — Gérer son profil
- **US-33** — Gérer les rôles

## 7. Interface utilisateur

- **US-34** — Accéder à une interface de chat
- **US-35** — Consulter mes conversations
- **US-36** — Sélectionner un cours
- **US-37** — Accéder à la génération d'exercices
- **US-38** — Afficher les réponses de manière lisible
- **US-39** — Afficher les sources

## 8. Authentification et sécurité

- **US-40** — Protéger les données des étudiants
- **US-41** — Contrôler l'accès aux fonctionnalités
- **US-42** — Protéger l'accès aux supports
- **US-43** — Gérer les erreurs d'authentification

## 9. Backend / API

- **US-44** — Exposer une API de questions
- **US-45** — Exposer une API de génération de questions
- **US-46** — Exposer une API de gestion des cours
- **US-47** — Gérer les erreurs API
- **US-48** — Documenter l'API

## 10. Base de données

- **US-49** — Stocker les utilisateurs
- **US-50** — Stocker les cours
- **US-51** — Stocker les supports
- **US-52** — Stocker les conversations
- **US-53** — Stocker les résultats d'entraînement

## 11. Tests et qualité

- **US-54** — Tester les fonctionnalités du backend
- **US-55** — Tester la génération de réponses
- **US-56** — Tester la recherche documentaire
- **US-57** — Tester la génération de questions
- **US-58** — Tester les cas d'erreur

## 12. Déploiement et infrastructure

- **US-59** — Conteneuriser l'application
- **US-60** — Configurer l'environnement de production
- **US-61** — Automatiser les tests
- **US-62** — Mettre en place un pipeline CI/CD

## 13. Documentation

- **US-63** — Documenter l'architecture
- **US-64** — Documenter l'installation
- **US-65** — Documenter l'utilisation
- **US-66** — Documenter les choix techniques

## 14. Gestion du projet

- **US-67** — Créer et structurer le backlog
- **US-68** — Créer et maintenir le Wiki du projet