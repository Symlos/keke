# 10 — Tests, qualité et performances

## 1. Pourquoi tester tôt

Un jeu mobile avec physique et réseau peut devenir difficile à corriger si les problèmes sont découverts à la fin. Chaque système doit être testé dans une scène réduite avant d'être intégré à toutes les missions.

## 2. Tests fonctionnels

- le héros se déplace dans les deux directions ;
- le saut répond correctement ;
- le personnage ne traverse pas les plateformes ;
- les attaques touchent dans la bonne zone ;
- les points de vie ne deviennent pas incohérents ;
- le boss peut être vaincu ;
- les civils changent d'état correctement ;
- les conditions de victoire et d'échec sont fiables ;
- les menus permettent de revenir en arrière ;
- la sauvegarde résiste à une fermeture normale.

## 3. Tests tactiles

Tester :
- différentes tailles d'écran ;
- orientation prise en charge ;
- appuis simultanés ;
- doigts qui glissent hors des boutons ;
- commandes près des bords ;
- lisibilité en plein combat.

## 4. Tests de mission

Pour chaque mission, vérifier :
- départ correct ;
- objectifs visibles ;
- boss présent ;
- civils accessibles ;
- absence de blocage définitif ;
- victoire possible ;
- défaite possible ;
- écran de résultat correct.

## 5. Tests réseau

Tester sur appareils distincts :
- connexion ;
- synchronisation des positions ;
- attaques simultanées ;
- latence ;
- perte temporaire de connexion ;
- départ d'un joueur ;
- retour dans le salon si prévu ;
- cohérence des résultats.

## 6. Performance

Mesurer sur des appareils réels :
- fluidité ;
- temps de chargement ;
- mémoire utilisée ;
- nombre d'objets physiques ;
- nombre de particules ;
- chauffe et consommation ;
- stabilité de longues sessions.

Ne pas promettre un nombre d'images par seconde avant d'avoir des mesures sur les appareils cibles.

## 7. Fiche de bug

Pour chaque bug, noter :
- titre court ;
- appareil et version du jeu ;
- étapes pour reproduire ;
- résultat attendu ;
- résultat obtenu ;
- fréquence ;
- capture ou vidéo si utile ;
- priorité : bloquant, élevé, normal ou faible.

Ne jamais joindre de mots de passe, jetons ou informations privées dans un rapport de bug.

## 8. Critères avant une version de test

- aucun bug bloquant connu ;
- menu et mission démarrent ;
- commandes principales fonctionnent ;
- conditions de victoire et d'échec testées ;
- performances vérifiées sur au moins un appareil réel ;
- version et changements documentés.
