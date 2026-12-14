# Station Raspberry Pi

*Mise à jour : 14/12/2026 · code dans `station/`.*

La station est l'interface physique de l'assistant. Elle ne fait pas tourner le LLM : elle envoie la question au serveur par le réseau.

## Principe : une station accessible

Chaque information passe par **au moins deux sens** (la vue, l'ouïe, le toucher) :

| Pour… | La station… |
|---|---|
| les personnes aveugles ou malvoyantes | annonce chaque étape à voix haute |
| les personnes daltoniennes | utilise une LED avec une couleur **et** un rythme |
| les personnes sourdes | remplace le bip par un flash blanc |
| tout le monde | écrit la réponse page par page ; c'est l'utilisateur qui tourne les pages |

## Déroulement d'un tour

1. Bouton **PARLER** : le micro écoute ; 2e appui : la question part.
2. L'enregistrement est envoyé à Open WebUI, qui le transforme en texte.
3. Le texte est envoyé au modèle « Assistant Etudiant », qui répond.
4. La réponse s'affiche sur l'écran LCD et est lue sur le haut-parleur.

## Matériel et branchements (`demo4.py`)

| Élément | GPIO | Broche |
|---|---|---|
| Bouton MARCHE | 27 | 13 |
| Bouton PARLER | 10 | 19 |
| Bouton SUIVANT | 6 | 31 |
| Bouton PRÉCÉDENT | 13 | 33 |
| Bouton RÉPÉTER (poussoir vers GND) | 26 | 37 |
| LED RGB (rouge, vert, bleu) | 22, 23, 24 | 15, 16, 18 |
| LED blanche (flash) | 9 | 21 |
| Buzzer passif | 5 | 29 |
| Détecteur de présence PIR (`demo3.py`) | 4 | 7 |
| Écran LCD I2C (HD44780 + PCF8574) | I2C | — |
| ADS1115 (potentiomètre sur A1, LDR sur A0) | I2C, adresse `0x4B` | — |
| Micro INMP441 | PIO du Pi 5 (`micro_pio`) | — |
| Haut-parleur USB | — | — |

## États de la LED

| Couleur | Signification |
|---|---|
| Vert fixe | Prête |
| Bleu fixe | Le micro écoute |
| Violet, clignote lentement | Je réfléchis |
| Orange fixe | Je parle |
| Rouge, clignote vite | Un problème |
| Rouge fixe | Station éteinte |

## Les versions

| Fichier | Ce qu'il ajoute |
|---|---|
| `station.py` | Version de base, au clavier (Entrée pour parler) |
| `demo.py` | Premier tour complet avec bouton : écouter, répondre, parler |
| `demo2.py` | Version accessible : flash, pages, RÉPÉTER, potentiomètre (volume), LDR (luminosité des LED) |
| `demo3.py` | Détection de présence (PIR) pour accueillir l'utilisateur |
| `demo4.py` | Connexion au serveur en **HTTPS** (port 3443) |
| `demo_sans_micro.py`, `demo_api_publique.py` | Variantes de test |

Organisation : les modules (écran, micro, voix, tuteur…) sont dans `station/modules/`, les scripts de test de chaque composant dans `station/tests/`.

## Installation

1. Configuration : créer `~/station/station.env` :

   ```text
   OPENWEBUI_URL=https://<adresse du serveur>:3443
   OPENWEBUI_CLE=<clé API Open WebUI>
   MODELE=assistant-etudiant
   OPENWEBUI_VERIF_SSL=0
   ```

   `OPENWEBUI_VERIF_SSL=0` car le certificat de Caddy est auto-signé.

2. Micro : `bash station/modules/installer_micro_pio.sh` (compile `micro_pio`).
3. Voix : `pip install --break-system-packages piper-tts` et une voix `.onnx` dans `~/piper-voix` (sinon la station utilise espeak-ng).
4. Lancer : `cd station && python3 demo4.py`.

Pour tester un composant seul : les scripts de `station/tests/` (`test_lcd.py`, `test_boutons.py`, `test_buzzer.py`…).
