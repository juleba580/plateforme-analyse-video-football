# Plateforme web d'analyse vidéo de football

Application web **Flask** qui analyse une vidéo de match de football. L'utilisateur se connecte, téléverse une vidéo, choisit les couleurs des équipes et les paramètres de détection, puis suit l'analyse **image par image** directement dans le navigateur :

- détection des joueurs, des arbitres et du ballon avec **YOLOv8** ;
- prédiction de l'équipe de chaque joueur d'après la couleur du maillot ;
- projection des positions sur une **carte tactique** du terrain (homographie) ;
- suivi du ballon, **possession** par équipe, **distance parcourue** et **vitesse** des joueurs.

> Projet réalisé en équipe dans le cours *8INF804 — Vision artificielle et traitement des images* (maîtrise en informatique, UQAC).

![Conception de la solution](static/imgs/conception.jpg)

## Ce que j'ai réalisé

- **Application web Flask complète** : routes, sessions, téléversement des vidéos et diffusion de la vidéo annotée en continu dans le navigateur (`multipart/x-mixed-replace`).
- **Intégration d'un pipeline de vision artificielle** : deux modèles YOLOv8 (joueurs et repères du terrain), homographie vers une carte tactique, prédiction d'équipe par la couleur, suivi du ballon, possession, distance et vitesse.
- **Interface web** (HTML, CSS, JavaScript) : choix des couleurs des équipes, réglage des seuils de détection, options d'annotation.
- **Gestion des comptes sécurisée** : inscription, connexion, sessions, mots de passe hachés, contrôle d'accès aux pages.

![Fonctionnement du moteur d'analyse](docs/workflow_moteur_analyse.png)

## Fonctionnement de l'application

1. **Connexion** : l'utilisateur crée un compte puis se connecte.
2. **Paramètres du match** : noms des équipes, couleurs des maillots des joueurs et des gardiens.
3. **Hyperparamètres** : seuils de confiance de la détection des joueurs et des repères du terrain, nombre de couleurs de la palette, tolérance de déplacement des repères, suivi du ballon.
4. **Analyse** : la vidéo est traitée image par image et le résultat s'affiche en direct : boîtes de détection, carte tactique, tableau des distances et des vitesses, possession.

## Installation

```bash
git clone https://github.com/juleba580/plateforme-analyse-video-football.git
cd plateforme-analyse-video-football
python -m venv .venv
source .venv/bin/activate        # Windows : .venv\Scripts\activate
pip install -r requirements.txt
```

### Modèles YOLOv8

Les poids des modèles (environ 140 Mo) ne sont pas inclus dans ce dépôt. Récupérez-les depuis le [projet d'origine](https://github.com/Hmzbo/Football-Analytics-with-Deep-Learning-and-Computer-Vision) et placez-les ainsi :

```
video_analysis/models/
├── Yolo8L Players/weights/best.pt
└── Yolo8M Field Keypoints/weights/best.pt
```

Vous pouvez aussi indiquer un autre dossier avec la variable d'environnement `MODELS_DIR`.

### Lancement

```bash
export SECRET_KEY="une-longue-chaine-aleatoire"   # Windows : set SECRET_KEY=...
python app.py
```

Ouvrez ensuite http://127.0.0.1:5000, créez un compte, connectez-vous puis choisissez **Video Analysis**. L'analyse fonctionne avec des vidéos filmées par une **caméra tactique** (vue large du terrain).

## Structure du projet

```
app.py                     Application Flask et moteur d'analyse
templates/                 Pages HTML (connexion, inscription, accueil, analyse)
static/                    CSS, JavaScript et images de l'interface
video_analysis/data/       Carte tactique et positions des repères du terrain
docs/                      Schémas
```

## Technologies

Python · Flask · YOLOv8 (Ultralytics) · OpenCV · scikit-image · pandas · HTML · CSS · JavaScript · Bootstrap

## Crédits

Les modèles YOLOv8 entraînés et la base du moteur d'analyse proviennent du projet open source [Football Analytics with Deep Learning and Computer Vision](https://github.com/Hmzbo/Football-Analytics-with-Deep-Learning-and-Computer-Vision), d'où vient aussi le schéma du moteur ci-dessus.
