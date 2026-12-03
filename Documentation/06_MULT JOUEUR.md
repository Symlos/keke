# 06 — Multijoueur coopératif

## 1. Vision

Le mode coopératif vise une équipe de un à cinq joueurs, chacun contrôlant son héros depuis son propre appareil. La coopération doit permettre de gérer plusieurs priorités : attaquer le boss, protéger les civils et aider les alliés.

**Important :** cinq joueurs connectés en temps réel est une fonctionnalité ambitieuse. Elle doit être expérimentée dans une scène de test avant d'être annoncée comme disponible.

## 2. Décisions à prendre avant le développement réseau

- connexion via Internet ou réseau local ;
- création de salon privé ;
- code d'invitation ;
- hébergement par un joueur ou serveur dédié ;
- gestion des déconnexions ;
- région et latence ;
- règles d'autorité sur les actions et la simulation.

Pour un premier prototype, tester deux appareils sur un réseau local. Ne pas commencer directement par cinq joueurs sur Internet.

## 3. Architecture réseau recommandée à étudier

Choisir une autorité de simulation clairement définie. Une architecture serveur faisant autorité peut réduire les désaccords sur les dégâts, les civils et l'état du boss, mais elle demande un hébergement et une infrastructure. Un hôte joueur peut être plus simple pour un prototype, mais il faut gérer son départ et les différences de connexion.

Ne pas faire confiance au client pour décider seul des résultats importants : dégâts, victoire, récompenses et état des civils doivent être validés par l'autorité choisie.

## 4. Données à synchroniser

- identifiant du joueur ;
- personnage sélectionné ;
- position et état de mouvement ;
- actions et capacités déclenchées ;
- points de vie ;
- état du boss ;
- état des civils ;
- événements de mission.

Éviter d'envoyer chaque détail visuel. Synchroniser les états nécessaires, puis laisser chaque appareil afficher les effets localement.

## 5. Interface coopérative

Prévoir :
- liste des joueurs ;
- indicateurs de santé ;
- flèches ou marqueurs pour localiser les alliés hors écran ;
- état de connexion ;
- indicateurs de civils en danger ;
- barre de vie du boss partagée.

## 6. Déconnexions et erreurs

Définir ce qui arrive si un joueur perd sa connexion :
- son personnage reste-t-il immobile ?
- quitte-t-il la mission ?
- peut-il rejoindre à nouveau ?
- que se passe-t-il si l'hôte se déconnecte ?

Le prototype doit au minimum afficher clairement une perte de connexion et éviter de bloquer toute l'application.

## 7. Étapes de validation

1. Deux joueurs sur le même réseau.
2. Synchroniser les positions.
3. Synchroniser une attaque simple.
4. Synchroniser les points de vie.
5. Synchroniser boss et civils.
6. Tester une déconnexion.
7. Tester plusieurs conditions de latence.
8. Passer à trois joueurs, puis quatre et cinq.
9. Mesurer les performances et corriger les désynchronisations.

Ne pas ajouter le multijoueur tant que le mode solo ne fonctionne pas correctement.
