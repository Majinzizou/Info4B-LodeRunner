# Lode Runner — jeu de plates-formes multijoueur en réseau

Projet d'**Info4B — Principes des Systèmes d'Exploitation**
(Licence 2 Informatique, Université de Bourgogne, 2025-2026), en **Java 17** avec
Swing pour l'affichage et des sockets TCP pour le réseau. Projet réalisé en binôme.

## Le jeu

Le joueur doit ramasser tous les lingots d'or d'un tableau fait de murs, d'échelles et de
passerelles, puis atteindre la sortie. Des gardes le poursuivent ; il peut creuser les
briques à côté de lui pour les piéger, et les trous se rebouchent au bout de quelques secondes.

- 5 vies, 10 points par lingot, 100 points en atteignant la sortie ;
- gravité, chute libre, gardes pilotés par une IA ;
- 3 niveaux et un classement (leaderboard) sauvegardé par le serveur.

### Modes de jeu

- **Solo** : un joueur contre les gardes de l'IA ;
- **Coopératif en réseau** : plusieurs joueurs ramassent les lingots ensemble, scores cumulés par équipe ;
- **Combat en réseau** : des joueurs humains contrôlent les gardes.

### Commandes

Flèches pour se déplacer, **Espace** pour creuser.

## Lancer le projet

Les ressources (images, niveaux, classement) sont lues depuis `src/main/ressources/`,
il faut donc lancer les commandes **depuis la racine du dépôt**.

```bash
mvn compile

# menu principal (solo, créer une partie, rejoindre une partie)
mvn exec:java

# serveur seul en terminal (port 12345 par défaut)
mvn exec:java -Dexec.mainClass=loderunner.network.Serveur

# client (hôte et port optionnels)
mvn exec:java -Dexec.mainClass=loderunner.network.Client -Dexec.args="localhost 12345"
```

## Architecture

Le code est organisé en couches, sur le modèle d'un système d'exploitation :

| Paquet | Rôle |
| --- | --- |
| `loderunner.utils` | chargement des niveaux et des images, directions |
| `loderunner.model` | plateau, cases, entités (joueur, gardes) |
| `loderunner.game` | moteur, physique, IA des gardes, régénération des trous, niveaux |
| `loderunner.network` | serveur, clients, protocole de messages |
| `loderunner.ui` | fenêtres Swing, rendu du jeu, clavier, classement |

## Documents

- [Sujet du projet](docs/Sujet.pdf)
- [Rapport](docs/Rapport_LodeRunner.pdf)
