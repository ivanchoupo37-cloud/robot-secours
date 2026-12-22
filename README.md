# 🤖 Robot de secours

Simulation d’un robot qui explore un bâtiment inconnu, détecte des victimes et adapte son parcours lorsque des effondrements créent de nouveaux obstacles.

Projet réalisé en **Python**, avec une interface graphique **Tkinter**, dans le cadre d’une formation en robotique et instrumentation.

## Objectif

Le robot dispose au départ d’une connaissance limitée du bâtiment. Il observe ses alentours, complète progressivement sa carte et choisit les zones à explorer. À la fin de l’exploration, il cherche à rejoindre sa position de départ lorsqu’un chemin reste disponible.

## Fonctionnalités

- Génération aléatoire du bâtiment et placement de victimes.
- Observation locale et mise à jour de la carte connue.
- Affichage côte à côte de la carte réelle et de la carte connue du robot.
- Exploration guidée par les frontières entre les zones connues et inconnues.
- Calcul des distances et des plus courts chemins avec le BFS.
- Effondrements aléatoires et adaptation du parcours.
- Visualisation du trajet et coloration du chemin de retour.

## Principes de fonctionnement

### Deux cartes

La **carte réelle** représente l’environnement complet de la simulation. La **carte connue** contient uniquement les informations découvertes par le robot. La planification utilise cette seconde carte.

| Symbole | Signification |
| --- | --- |
| `#` | Mur ou obstacle |
| `.` | Case libre |
| `V` | Victime |
| `?` | Case inconnue |

### Représentation par un graphe

Chaque case connue et traversable devient un sommet. Les cases voisines sont reliées dans les quatre directions : haut, bas, gauche et droite. Chaque déplacement coûte un pas.

### Pourquoi le BFS ?

Le **BFS (Breadth-First Search, ou parcours en largeur)** visite les cases par distance croissante. Comme tous les déplacements ont le même coût, il permet de trouver un chemin avec le minimum de pas vers une cible accessible sur la carte connue.

Sa complexité est de **O(V + E)**, où V est le nombre de sommets et E le nombre d’arêtes du graphe parcouru.

### Choix des zones à explorer

Une frontière se situe à la limite du connu et de l’inconnu. La stratégie par score met en balance le gain estimé de découverte et la distance à parcourir :

```text
score = gain estimé − λ × distance
```

Une valeur plus élevée de λ pénalise davantage les destinations éloignées.

## Organisation du code

| Fichier | Rôle |
| --- | --- |
| `main.py` | Initialise les données et lance l’application |
| `environnement.py` | Génère le bâtiment et gère les effondrements |
| `robot.py` | Observe l’environnement et actualise les informations connues |
| `graphe.py` | Construit le graphe des cases traversables connues |
| `exploration.py` | Calcule les chemins et choisit les destinations d’exploration |
| `interface.py` | Gère l’affichage Tkinter et les étapes de la simulation |

## Installation et lancement

### Prérequis

- Python 3.
- Tkinter installé et un environnement graphique disponible.
- Git pour cloner le dépôt, ou téléchargement de son archive ZIP.

Pour vérifier que Tkinter fonctionne :

```bash
python -m tkinter
```

Une petite fenêtre de démonstration doit s’ouvrir.

### Récupérer le projet

```bash
git clone https://github.com/ivanchoupo37-cloud/robot-secours.git
cd robot-secours
```

### Démarrer la simulation

```bash
python main.py
```

Selon votre installation, utilisez `python3` à la place de `python`.

## Personnalisation

Les paramètres du programme permettent notamment de modifier les dimensions du bâtiment, le nombre de victimes, la graine aléatoire, la taille des cases et le délai entre les déplacements. Les réglages graphiques se trouvent dans `interface.py` ; les paramètres transmis à la génération du bâtiment se trouvent dans `main.py`.

Une graine fixe permet de reproduire la génération du bâtiment. Reproduire une mission complète nécessite aussi de contrôler les autres événements aléatoires, notamment les effondrements.

## Limites et perspectives

Il s’agit d’une simulation pédagogique sur grille. Le BFS garantit un plus court chemin vers une cible dans le graphe connu au moment du calcul ; il ne garantit pas un nombre minimal de déplacements pour l’ensemble de la mission.

Un effondrement peut rendre une zone ou le départ inaccessible. Le retour et la détection de toutes les victimes dépendent donc des passages qui restent disponibles.

Pistes d’amélioration : intégration de capteurs plus réalistes, prise en compte de la batterie, comparaison de stratégies d’exploration et mise à jour incrémentale du graphe.

## Équipe

- **Ivan Choupo** — [GitHub](https://github.com/ivanchoupo37-cloud)
- **Christoph Tchonang**

Encadrement : **David Fofi**.

## Retours

Les remarques, signalements de problèmes et suggestions d’amélioration sont les bienvenus dans les issues du dépôt.
