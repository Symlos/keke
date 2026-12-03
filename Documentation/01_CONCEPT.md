# 01 — Concept général de SYMLOS

## 1. Vision

SYMLOS est un jeu d'action en 2D qui associe combats de boss, physique expressive, exploration d'arènes et sauvetage de civils. Le joueur contrôle un héros. En coopération, plusieurs joueurs peuvent unir leurs capacités pour gérer simultanément le boss et les urgences de la carte.

L'objectif est de créer un jeu spectaculaire mais lisible : le joueur doit comprendre ce qui se passe, savoir pourquoi il subit un impact et pouvoir réagir avec des commandes tactiles simples.

## 2. Promesse du jeu

« Incarne un héros, affronte une menace gigantesque et protège la ville avec ton équipe. »

Le plaisir recherché repose sur quatre sensations :
- se sentir réactif et maître de son personnage ;
- découvrir des pouvoirs qui changent réellement le style de jeu ;
- voir l'environnement réagir aux affrontements ;
- gagner grâce à une bonne coopération et pas seulement en infligeant des dégâts.

## 3. Public et plateformes

La priorité de conception est le mobile. L'interface doit être lisible sur petits écrans, les boutons assez grands et les performances régulières. Une version PC pourra être envisagée plus tard si les commandes et l'architecture le permettent.

La coopération jusqu'à cinq joueurs est une ambition à valider par un prototype réseau. Elle ne doit pas retarder la création d'un mode solo solide.

## 4. Piliers de conception

### Combat clair
Les attaques ont une animation, une zone d'effet et un retour visuel/sonore. Les avertissements d'attaques de boss doivent être compréhensibles.

### Physique contrôlée
La physique donne du poids aux impacts et rend les décors vivants. Elle ne doit pas rendre les déplacements aléatoires ni empêcher de contrôler le héros.

### Sauvetage significatif
Les civils, les débris et les zones dangereuses créent des priorités. Les sauver doit avoir une conséquence visible sur le résultat de mission.

### Héros différenciés
Les héros partagent une base de commandes, mais leurs capacités créent des stratégies différentes.

### Progression
Les premières missions enseignent les bases. Les suivantes ajoutent de nouveaux dangers, sans empiler toutes les mécaniques dès le début.

## 5. Modes envisagés

- **Entraînement :** apprendre les commandes sans pression.
- **Mission solo :** jouer avec un seul héros.
- **Mission coop :** accomplir un objectif avec plusieurs joueurs.
- **Défis :** variantes de missions avec des contraintes particulières, à envisager après le prototype.

## 6. Structure type d'une mission

1. Écran de briefing : lieu, menace et objectifs.
2. Cinématique courte ou introduction jouable.
3. Arrivée du héros ou de l'équipe.
4. Début de l'affrontement.
5. Apparition ou activation des objectifs de sauvetage.
6. Combat, déplacement et protection des civils.
7. Victoire, défaite ou extraction.
8. Résultats : boss, civils sauvés, temps et récompenses éventuelles.

## 7. Conditions de réussite et d'échec

Une mission peut demander de vaincre le boss et de sauver au moins un nombre défini de civils. Les règles exactes sont configurées par mission.

Échec possible :
- tous les joueurs sont mis hors combat ;
- trop de civils sont perdus ;
- un objectif critique est détruit ;
- un délai expire si la mission en utilise un.

Les règles doivent être affichées avant le lancement. Éviter les échecs surprises dus à une règle non expliquée.

## 8. Périmètre du premier prototype

Le premier prototype doit rester minuscule :
- une arène rectangulaire ;
- un héros temporaire ;
- déplacement horizontal et saut ;
- une attaque simple ;
- un ennemi avec points de vie ;
- un civil à secourir ;
- une condition de victoire et une condition d'échec.

Pas de boutique, de cinématique complexe, de destruction avancée ni de multijoueur dans cette première étape. Le but est de prouver que le cœur du jeu est amusant.
