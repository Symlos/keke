# 09 — Plan de développement de A à Z

Ce plan est l'ordre de travail recommandé. Une étape n'est validée que lorsque son résultat fonctionne et a été testé. Les durées dépendront du temps disponible et de l'expérience : aucune date n'est garantie.

## Phase A — Définir le projet
1. Confirmer le nom de travail SYMLOS.
2. Écrire la vision du jeu en une page.
3. Définir les plateformes prioritaires.
4. Lister les fonctionnalités indispensables et celles qui attendront.
5. Choisir une première mission prototype.
**Livrable :** concept validé et périmètre limité.

## Phase B — Préparer les outils
1. Installer Godot.
2. Choisir et noter une version stable.
3. Créer un projet 2D.
4. Configurer la résolution de référence et le mode d'affichage.
5. Créer le dépôt Git local ou cloner le dépôt GitHub.
6. Ajouter le .gitignore adapté.
7. Faire un premier commit.
**Livrable :** projet vide qui s'ouvre sans erreur.

## Phase C — Créer une arène grise
1. Créer une scène de niveau.
2. Ajouter un sol et quelques plateformes.
3. Ajouter les collisions.
4. Définir les limites de caméra.
5. Ajouter un point de départ.
**Livrable :** une arène simple sans graphismes définitifs.

## Phase D — Programmer le héros
1. Créer la scène du personnage.
2. Ajouter le corps physique adapté au contrôleur choisi.
3. Programmer gauche/droite.
4. Programmer le saut.
5. Ajouter les animations provisoires.
6. Tester les collisions et les bords.
**Livrable :** héros contrôlable au clavier.

## Phase E — Ajouter le tactile
1. Créer un joystick virtuel.
2. Ajouter les boutons de saut et d'attaque.
3. Relier les commandes tactiles au même système d'entrée que le clavier.
4. Tester les appuis simultanés.
5. Tester plusieurs tailles d'écran.
**Livrable :** commandes tactiles utilisables.

## Phase F — Construire le combat
1. Ajouter une attaque simple.
2. Définir portée, durée et récupération.
3. Créer une cible de test avec points de vie.
4. Ajouter les dégâts et retours d'impact.
5. Ajouter une barre de vie.
6. Vérifier qu'une attaque ne touche pas plusieurs fois par erreur.
**Livrable :** boucle de combat basique.

## Phase G — Créer un boss de test
1. Créer ses états : attente, approche, attaque, récupération.
2. Ajouter une attaque annoncée.
3. Ajouter ses points de vie.
4. Ajouter la barre de vie commune.
5. Définir la condition de victoire.
**Livrable :** boss testable du début à la fin.

## Phase H — Ajouter les civils
1. Créer une scène de civil.
2. Définir ses états.
3. Ajouter une interaction de sauvetage.
4. Ajouter un compteur.
5. Définir le seuil de réussite ou d'échec.
6. Tester les cas limites.
**Livrable :** objectif de sauvetage fonctionnel.

## Phase I — Créer une mission complète
1. Relier héros, boss et civils.
2. Ajouter un écran de briefing.
3. Ajouter les objectifs à l'écran.
4. Ajouter les conditions de victoire et d'échec.
5. Ajouter un écran de résultats.
**Livrable :** une mission solo jouable.

## Phase J — Ajouter les capacités
1. Définir un premier héros original.
2. Créer une capacité spéciale simple.
3. Ajouter sa recharge.
4. Ajouter les effets et sons.
5. Vérifier l'équilibrage.
**Livrable :** un héros avec une identité de jeu.

## Phase K — Ajouter un deuxième héros
1. Choisir un rôle différent.
2. Réutiliser les systèmes communs.
3. Créer une capacité distincte.
4. Comparer les deux héros dans la même mission.
**Livrable :** deux héros viables.

## Phase L — Ajouter le décor interactif
1. Identifier les objets réellement utiles au gameplay.
2. Ajouter un objet déplaçable.
3. Ajouter un élément cassable prédéfini.
4. Limiter le nombre de débris.
5. Tester les performances.
**Livrable :** interaction avec le décor sans instabilité.

## Phase M — Construire une deuxième mission
1. Créer un thème visuel original.
2. Réutiliser les systèmes existants.
3. Ajouter une nouvelle difficulté.
4. Tester la lisibilité et le rythme.
**Livrable :** deux missions distinctes.

## Phase N — Tester le réseau à deux joueurs
1. Faire une scène réseau indépendante.
2. Connecter deux appareils sur le même réseau.
3. Synchroniser les identifiants et positions.
4. Synchroniser une attaque et les points de vie.
5. Tester les déconnexions.
**Livrable :** prototype coop à deux joueurs.

## Phase O — Étendre la coopération
1. Corriger les problèmes du prototype à deux.
2. Tester trois joueurs.
3. Tester quatre joueurs.
4. Tester cinq joueurs.
5. Vérifier la latence et la charge.
6. Décider de l'architecture d'hébergement.
**Livrable :** capacité réelle mesurée, ou périmètre coop ajusté.

## Phase P — Construire les menus
1. Menu principal.
2. Sélection de mode.
3. Sélection de personnage.
4. Paramètres.
5. Navigation retour et pause.
**Livrable :** parcours complet entre menu et mission.

## Phase Q — Direction artistique
1. Définir palette et silhouettes.
2. Créer un personnage final.
3. Créer un boss final.
4. Créer les décors.
5. Créer les animations et effets.
6. Vérifier la lisibilité sur mobile.
**Livrable :** identité visuelle cohérente.

## Phase R — Audio
1. Choisir une ambiance musicale originale ou correctement licenciée.
2. Ajouter sons de déplacement et impacts.
3. Ajouter signaux de danger.
4. Ajouter sons de menu.
5. Ajouter réglages de volume.
**Livrable :** audio complet et réglable.

## Phase S — Optimisation
1. Profiler sur appareil réel.
2. Réduire les coûts physiques excessifs.
3. Limiter les effets simultanés.
4. Vérifier mémoire et chargements.
5. Tester les appareils moins puissants.
**Livrable :** performances mesurées et stables.

## Phase T — Tests et corrections
1. Tester chaque mission du début à la fin.
2. Tester toutes les commandes.
3. Tester victoire et échec.
4. Tester les civils et le boss.
5. Tester les déconnexions réseau.
6. Corriger les bugs bloquants.
**Livrable :** version candidate stable.

## Phase U — Sauvegarde et progression
1. Définir les données à sauvegarder.
2. Ajouter sauvegarde locale.
3. Tester fermeture et relance.
4. Prévoir les migrations si le format change.
**Livrable :** progression fiable.

## Phase V — Préparer la distribution
1. Vérifier droits des graphismes, sons et polices.
2. Préparer icône et captures d'écran.
3. Rédiger description et politique de confidentialité si nécessaire.
4. Tester le paquet final sur appareil.
5. Vérifier les règles de la plateforme choisie.
**Livrable :** build prêt pour une phase de test externe.

## Phase W — Bêta
1. Faire tester par un petit groupe.
2. Recueillir les problèmes sans données personnelles inutiles.
3. Prioriser les bugs.
4. Corriger et publier une nouvelle version de test.
**Livrable :** retour utilisateur exploitable.

## Phase X — Version de lancement
1. Geler les fonctionnalités.
2. Corriger les bugs critiques.
3. Vérifier les crédits et licences.
4. Vérifier les paramètres et sauvegardes.
5. Préparer la version finale.
**Livrable :** version publiable.

## Phase Y — Suivi
1. Surveiller les bugs remontés.
2. Corriger les problèmes importants.
3. Améliorer les performances.
4. Équilibrer les personnages.
**Livrable :** mises à jour maîtrisées.

## Phase Z — Évolution
1. Étudier les retours.
2. Définir une nouvelle mission.
3. Ajouter du contenu seulement si la base reste stable.
4. Mettre à jour la documentation à chaque changement important.
**Livrable :** feuille de route de la suite.

## Règle de progression

Ne passe pas à la phase suivante parce que le code existe : passe à la phase suivante quand le résultat est jouable, compréhensible et testé.
