# 02 — Boucle de jeu et gameplay

## 1. Boucle principale

**Observer → se déplacer → choisir une priorité → agir → protéger → évaluer le résultat.**

Le joueur observe le boss, les civils et le terrain. Il choisit s'il doit attaquer, éviter une zone dangereuse, secourir un civil ou aider un coéquipier. Les actions modifient l'état de l'arène.

## 2. Déplacement

Commandes envisagées :
- joystick virtuel à gauche/droite ;
- bouton de saut ;
- bouton d'attaque ;
- commande de visée ou direction d'attaque ;
- bouton de capacité spéciale.

Le déplacement doit être réactif. Prévoir une accélération et une décélération limitées, sans inertie excessive. Les valeurs de vitesse, accélération et gravité doivent être réglables dans l'inspecteur ou dans des ressources de configuration.

### Saut à hauteur variable

Le concept initial prévoit que la durée d'appui influence le saut. Pour une première version, utiliser une impulsion au début du saut, puis réduire la gravité pendant une courte fenêtre si le bouton reste appuyé. Relâcher le bouton met fin au bonus de hauteur. Ajouter ensuite une limite de durée et une hauteur maximale afin de garder un contrôle prévisible.

Tester cette mécanique sur téléphone : un bouton tactile ne doit pas rester bloqué si le doigt glisse hors de sa zone.

## 3. Combat

Chaque héros possède au minimum :
- attaque principale ;
- attaque de contact ou coup rapproché ;
- capacité spéciale avec temps de recharge ;
- possibilité d'esquiver ou de se repositionner, si le design le permet.

Chaque attaque doit définir :
- dégâts de base ;
- portée ;
- durée d'activation ;
- temps de récupération ;
- éventuel recul ;
- coût ou recharge ;
- effets visuels et sonores.

Les dégâts doivent être calculés dans un système commun afin d'éviter que chaque personnage gère sa propre logique de manière incompatible.

## 4. Visée et attaques à distance

La visée peut utiliser un joystick droit ou une commande directionnelle. Pour les petits écrans, tester une solution simple : le joueur choisit une direction, puis appuie sur le bouton d'attaque.

L'aide à la visée doit rester modérée. Elle peut faciliter la sélection d'une cible proche, mais ne doit pas jouer à la place du joueur.

## 5. Santé et état du personnage

Chaque héros dispose de points de vie. Lorsque ceux-ci atteignent zéro, le personnage passe dans un état défini par le mode :
- temporairement indisponible avec possibilité d'aide ;
- ou hors combat jusqu'à la fin de la mission.

Pour le prototype, choisir une seule règle simple. Éviter d'ajouter immédiatement des systèmes de réanimation, d'armure, de résistance et de statuts.

## 6. Physique et retours d'impact

Utiliser la physique pour les collisions, les objets mobiles et les réactions du décor. Les personnages contrôlés par les joueurs doivent garder une commande fiable : ne pas appliquer une force physique incontrôlée à chaque image.

Les impacts peuvent produire :
- recul limité ;
- secousse de caméra légère ;
- effet visuel ;
- son adapté ;
- réaction du boss ou de l'objet touché.

Les effets doivent être désactivables ou réduits sur les appareils modestes.

## 7. Sauvetage des civils

Un civil peut avoir plusieurs états :
- en sécurité ;
- en danger ;
- coincé ;
- en cours de sauvetage ;
- sauvé ;
- perdu.

Le joueur peut devoir atteindre le civil, interagir ou dégager un obstacle prévu à cet effet. Pour commencer, utiliser une interaction simple et une jauge de progression. Le système doit éviter que le civil soit perdu sans avertissement compréhensible.

## 8. Difficulté et équilibrage

La difficulté peut évoluer avec :
- points de vie et comportements du boss ;
- nombre et emplacement des civils ;
- fréquence des dangers ;
- complexité du terrain ;
- temps disponible.

Augmenter un seul paramètre à la fois lors des tests. La difficulté ne doit pas simplement augmenter les points de vie : de nouveaux comportements et choix tactiques sont plus intéressants.

## 9. Récompenses

Après la mission, afficher un bilan compréhensible : mission réussie, boss vaincu, civils sauvés, durée et objectifs secondaires. Les récompenses et déblocages seront définis après la validation de la boucle de jeu.
