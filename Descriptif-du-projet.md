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