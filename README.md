# Lode Runner — jeu de plates-formes multijoueur en réseau

[![Compilation](https://github.com/Majinzizou/L2-Info4B-LodeRunner/actions/workflows/ci.yml/badge.svg)](https://github.com/Majinzizou/L2-Info4B-LodeRunner/actions/workflows/ci.yml)

Projet d'**Info4B — Principes des Systèmes d'Exploitation**
(Licence 2 Informatique, Université de Bourgogne, 2025-2026), en **Java 17** avec
Swing pour l'affichage et des sockets TCP pour le réseau. Projet réalisé en binôme.

<p align="center">
  <img src="docs/captures/solo.png" width="640" alt="Partie solo : le joueur vient de ramasser un lingot, un garde arrive">
</p>

## Le jeu

Le joueur doit ramasser tous les lingots d'or d'un tableau fait de murs, d'échelles et de
passerelles, puis atteindre la sortie en haut de l'échelle principale. Des gardes le
poursuivent ; pour se défendre, il peut creuser les briques à côté de lui.

| Règle | Détail |
| --- | --- |
| Vies | 5 au départ ; un garde qui touche le joueur lui en fait perdre une, et les positions de départ sont rétablies |
| Score | +10 par lingot, +100 en atteignant la sortie |
| Sortie | elle ne s'ouvre qu'une fois **tous** les lingots ramassés |
| Creuser | **Espace** creuse la brique en bas à gauche ou en bas à droite, selon la direction |
| Trous | ils se rebouchent au bout de 80 ticks (4 secondes) ; un garde tombé dedans est bloqué, puis renvoyé à son point de départ |
| Physique | gravité à chaque tick ; on peut se déplacer en tombant ; les passerelles portent sans bloquer |

<p align="center">
  <img src="docs/captures/partie.gif" width="560" alt="Animation : le joueur ramasse des lingots pendant qu'un garde le poursuit">
</p>

### Modes de jeu

- **Solo** : un joueur contre les gardes pilotés par l'IA ;
- **Coopératif en réseau** (jusqu'à 4 clients) : les joueurs ramassent les lingots ensemble, avec un nom d'équipe et des scores cumulés par équipe ;
- **Combat en réseau** : un ou plusieurs joueurs humains prennent le rôle des gardes.

<p align="center">
  <img src="docs/captures/menu.png" width="300" alt="Menu principal">
</p>

En réseau, chaque client voit la même partie. À gauche, la vue d'un joueur de l'équipe « Bleus » ;
à droite, celle du joueur qui contrôle le garde (mode combat) :

<p align="center">
  <img src="docs/captures/reseau.png" width="860" alt="Vue joueur et vue garde d'une même partie en réseau">
</p>

### Commandes

Flèches pour se déplacer et grimper, **Espace** pour creuser.

## Lancer le projet

**Sans rien compiler** : télécharger `LodeRunner.zip` dans les [Releases](https://github.com/Majinzizou/L2-Info4B-LodeRunner/releases/latest),
le décompresser, puis dans un terminal ouvert dans le dossier `LodeRunner` (Java 17 ou plus récent) :

```bash
java -jar LodeRunner.jar
```

**Depuis les sources** : les ressources (images, niveaux, classement) sont lues depuis `src/main/ressources/` :
il faut donc lancer les commandes **depuis la racine du dépôt**.

```bash
mvn compile

# menu principal (solo, créer une partie, rejoindre une partie)
mvn exec:java

# serveur seul en terminal (port 12345 par défaut, Entrée pour lancer la partie)
mvn exec:java -Dexec.mainClass=loderunner.network.Serveur

# client (hôte et port optionnels)
mvn exec:java -Dexec.mainClass=loderunner.network.Client -Dexec.args="localhost 12345"
```

Depuis le menu, « Créer une partie » démarre le serveur ; les autres joueurs cliquent sur
« Rejoindre une partie » et saisissent l'adresse IP de la machine qui héberge (l'adresse proposée
par défaut est la constante `Main.IP_SERVEUR`, à adapter).

## Comment ça marche

### Boucle de jeu

Le moteur (`Moteur`) tourne dans son propre thread à **20 images par seconde** (une image toutes
les 50 ms). À chaque image il fait avancer la régénération des trous, applique la gravité et
déplace les entités. Le joueur avance d'une case toutes les 3 images et les gardes toutes les 6,
ils sont donc deux fois plus lents.

### IA des gardes

Chaque garde cherche le plus court chemin vers le joueur avec un **parcours en largeur (BFS)**
sur la grille (`IA.bfs`). Les cases visitées et le premier pas qui y mène sont mémorisés ; dès
qu'on atteint la case du joueur, le garde joue ce premier pas. Le BFS ne traverse pas les murs,
ne monte que par les échelles et ne se déplace horizontalement que s'il a un support sous les pieds.

### Niveaux

Les niveaux sont des fichiers texte de 20 × 15 cases dans `src/main/ressources/level/`,
chargés par `LevelLoader` :

| Caractère | Case |
| :---: | --- |
| `#` | mur (creusable) |
| `H` | échelle |
| `-` | passerelle |
| `£` | lingot d'or |
| `S` | sortie |
| `P` / `G` | départ du joueur / d'un garde |

`GestionnaireNiveaux.genererNiveau()` sait aussi créer un niveau aléatoire (étages, échelles,
lingots et gardes) en garantissant une grande échelle qui mène toujours à la sortie.

### Réseau

L'architecture est **client-serveur avec serveur autoritaire** : c'est le serveur qui calcule
la physique, l'IA et les scores ; les clients ne font qu'envoyer leurs touches et afficher l'état
reçu. Les messages sont des objets Java sérialisés (`ObjectOutputStream`) sur des sockets TCP,
avec un thread par client connecté (`GestionnaireClient`).

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Serveur
    C->>S: MessageConnexion (rôle JOUEUR ou GARDE, nom d'équipe)
    S->>C: MessageAssignation (entité contrôlée)
    loop 20 fois par seconde
        C->>S: MessageInput (direction, creuser)
        S->>C: EtatJeu (plateau, entités, scores)
    end
    S->>C: MessageLeaderboard (classement individuel et par équipe)
```

Le classement est sauvegardé par le serveur dans `src/main/ressources/leaderboard.txt`.

## Architecture

Le code est organisé en couches, sur le modèle d'un système d'exploitation :

| Paquet | Rôle |
| --- | --- |
| `loderunner.utils` | chargement des niveaux et des images, directions |
| `loderunner.model` | plateau, cases, entités (joueur, gardes) |
| `loderunner.game` | moteur, physique, IA des gardes, régénération des trous, niveaux |
| `loderunner.network` | serveur, clients, protocole de messages |
| `loderunner.ui` | fenêtres Swing, rendu du jeu, clavier, classement |
